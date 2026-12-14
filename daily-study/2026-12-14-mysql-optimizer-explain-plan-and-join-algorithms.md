# [2026-12-14] MySQL 옵티마이저와 실행 계획(EXPLAIN) 읽기 — 비용 기반 선택, 통계와 카디널리티, 조인 알고리즘(NL·해시), filesort

> **한 줄 핵심 요약**: `EXPLAIN`은 "쿼리가 어떻게 실행될지"가 아니라 **옵티마이저가 통계를 근거로 내린 추정**을 보여줍니다. 그래서 읽는 순서가 정해져 있습니다 — ① 어떤 접근 방법을 골랐나(`type`·`key`·`key_len`) ② 몇 행을 읽는다고 **믿는가**(`rows` × `filtered`) ③ 그 믿음이 어디서 왔나(카디널리티·히스토그램) ④ 조인을 어떤 **순서와 알고리즘**으로 하는가(Nested Loop vs 해시 조인) ⑤ 정렬·임시 테이블이 붙었나(`Extra`). 플랜이 틀렸을 때 고칠 대상은 대개 인덱스가 아니라 **통계이거나 쿼리 형태(인덱스를 쓸 수 있는 조건인가)** 입니다. 그리고 MySQL 8.0.20부터 조인 실행은 사실상 **해시 조인**이 기본이라, "조인 컬럼에는 반드시 인덱스"라는 5.7 시절 규칙은 조건부 규칙이 됐습니다. (인덱스 구조 자체는 11-07 B+Tree·커버링 인덱스, 격리 수준은 11-09 MVCC, 깊은 페이징의 실행 계획은 12-03 노트와 이어집니다. 이 노트는 MySQL 8.0.18 이후(8.4 LTS 기준)를 전제로 하며, 수치는 서버 기본값 기준입니다.)

---

## 1. 개념 및 동작 원리

### 1.1 옵티마이저가 정하는 네 가지

쿼리는 파싱·전처리(뷰 병합, 서브쿼리 변환)를 거친 뒤 **비용 기반 옵티마이저**가 실행 계획을 만듭니다. 이때 결정하는 것은 딱 네 가지이고, `EXPLAIN`의 각 칸이 이 네 가지에 대응합니다.

| 결정 | 질문 | EXPLAIN에서 보이는 곳 |
| --- | --- | --- |
| **접근 방법(access path)** | 각 테이블의 행을 어떻게 찾을 것인가 | `type`, `possible_keys`, `key`, `key_len`, `ref` |
| **조인 순서** | 어느 테이블을 먼저 읽을 것인가 | 행의 나열 순서(전통 포맷), TREE의 중첩 구조 |
| **조인 알고리즘** | 바깥 행 하나마다 안쪽을 어떻게 찾을 것인가 | `Extra: Using join buffer (hash join)` / TREE의 `Inner hash join` |
| **부가 작업** | 정렬·임시 테이블·필터를 어디에 둘 것인가 | `Extra: Using where / Using filesort / Using temporary`, `filtered` |

핵심은 **"비용"이 시간이 아니라 환산 점수**라는 점입니다. 옵티마이저는 후보 플랜마다 "디스크 페이지를 몇 번 읽고, 행을 몇 번 평가하는가"를 추정해 점수를 매기고 가장 낮은 것을 고릅니다. 그래서 비용 모델과 통계가 틀리면 **실행은 빠른데 플랜은 나쁜**, 혹은 그 반대의 결과가 나옵니다.

### 1.2 비용 모델 — `read_cost`와 `eval_cost`

`EXPLAIN FORMAT=JSON`은 비용을 항목별로 보여줍니다.

```json
{
  "table_name": "orders",
  "access_type": "ref",
  "key": "idx_orders_member",
  "rows_examined_per_scan": 18,
  "rows_produced_per_join": 6,
  "filtered": "33.33",
  "cost_info": {
    "read_cost": "12.35",
    "eval_cost": "0.60",
    "prefix_cost": "48.90",
    "data_read_per_join": "1K"
  }
}
```

- **`read_cost`**: 페이지(블록)를 읽는 비용. InnoDB는 보조 인덱스로 행을 찾을 때 **리프 페이지 + 클러스터드 인덱스(PK) 페이지**를 읽으므로, 보조 인덱스 조회는 인덱스 스캔보다 페이지 비용이 큽니다.
- **`eval_cost`**: 읽은 행에 조건을 평가하는 비용. `rows_examined_per_scan`에 비례합니다.
- **`prefix_cost`**: **여기까지 조인을 진행했을 때의 누적 비용**. 조인 순서를 바꾸면 이 값이 달라지고, 옵티마이저는 누적 비용이 커지는 순서를 가지치기합니다.
- **`filtered`**: 읽은 행 중 조건을 통과할 비율의 추정치. 실제 조인에 쓰이는 행 수는 `rows × filtered/100`입니다.

비용 상수는 `mysql.server_cost`(행 평가, 임시 테이블 등)와 `mysql.engine_cost`(페이지 읽기 — 메모리/디스크 구분)에 있고, `ENGINE=InnoDB`의 `default` 디바이스 값이 기준입니다. 스토리지가 SSD/NVMe인데 디스크 읽기 비용이 HDD 기준으로 남아 있으면 인덱스 대신 풀 스캔을 고르는 쪽으로 기울 수 있습니다. 다만 이 값은 옵티마이저 튜닝의 마지막 수단이고, 대부분의 문제는 통계나 쿼리 형태에서 나옵니다.

### 1.3 통계 — 옵티마이저가 믿는 값의 출처

| 통계 | 저장 위치 | 갱신 시점 | 관련 변수 |
| --- | --- | --- | --- |
| 인덱스 **카디널리티**(컬럼별 서로 다른 값 개수) | `mysql.innodb_index_stats`, `SHOW INDEX`의 `Cardinality` | `ANALYZE TABLE`, 또는 10% 이상 변경 시 InnoDB 백그라운드 재계산 | `innodb_stats_persistent=ON`, `innodb_stats_persistent_sample_pages=20`, `innodb_stats_auto_recalc=ON` |
| 비영속 통계 | 메모리(재시작 시 사라짐) | 테이블 접근·재시작 | `innodb_stats_transient_sample_pages=8` |
| **히스토그램**(값 분포) | 데이터 딕셔너리 → `INFORMATION_SCHEMA.COLUMN_STATISTICS` | 수동 `ANALYZE TABLE ... UPDATE HISTOGRAM`, 또는 `AUTO UPDATE` 지정 시 | 버킷 기본 100, 1~1024 |
| 인덱스 범위 예상 | 실행 시 **인덱스 다이브**(양 끝 탐색) | 매 쿼리 | `eq_range_index_dive_limit=200` |

중요한 성질 세 가지입니다.

1. **카디널리티는 "샘플링 추정"입니다.** 기본 20페이지를 무작위로 골라 세므로, 편향된 데이터(예: 90%가 `status='ACTIVE'`)에서는 추정이 크게 틀릴 수 있습니다. `innodb_stats_persistent_sample_pages`를 올리면 정확해지지만 `ANALYZE TABLE`이 느려집니다(복잡도 ≈ 샘플 페이지 × 인덱스 컬럼 수 × 파티션 수).
2. **히스토그램은 인덱스가 없는 컬럼에도 쓸 수 있습니다.** 값 분포가 치우친 컬럼(예: `status`, `region`)을 `WHERE`나 조인 조건으로 쓸 때 카디널리티만으로는 선택도를 못 맞추므로, `ANALYZE TABLE ... UPDATE HISTOGRAM`으로 분포를 넣어줍니다. 서로 다른 값 개수가 버킷 수 이하면 `singleton`, 넘으면 `equi-height` 히스토그램이 만들어집니다.
3. **통계는 "지금" 데이터가 아니라 "마지막 ANALYZE 시점" 데이터입니다.** 대량 배치로 데이터가 바뀐 직후 플랜이 갑자기 나빠지는 전형적인 원인입니다.

### 1.4 `EXPLAIN` 12칸이 각각 답하는 질문

| 칸 | 답하는 질문 | 읽는 요령 |
| --- | --- | --- |
| `id` | 어떤 SELECT 블록인가 | 큰 번호가 먼저 실행(서브쿼리·UNION 구분) |
| `select_type` | SIMPLE/PRIMARY/DERIVED/MATERIALIZED… | `DEPENDENT`가 붙으면 상관 서브쿼리 = 행마다 재평가 |
| `table` | 어느 테이블(또는 파생 테이블)인가 | `<derived2>`, `<subquery2>`는 임시 결과 |
| `partitions` | 어느 파티션을 읽는가 | 파티션 프루닝이 되는지 확인 |
| `type` | **접근 방법의 등급** | 1.5의 계층으로 판단 |
| `possible_keys` | 후보 인덱스 | 여기 없으면 인덱스 자체를 못 쓰는 형태 |
| `key` | 실제 선택된 인덱스 | `possible_keys`에 없는데 `key`에 있으면 "커버링 목적 스캔" |
| `key_len` | **인덱스 몇 바이트까지 썼는가** | 복합 인덱스의 어느 컬럼까지 동작하는지 판별 |
| `ref` | 어떤 값과 비교했는가 | `const`, `func`, 다른 테이블 컬럼 |
| `rows` | 스캔할 행 **추정** | 루프마다의 값(조인 시 곱해짐) |
| `filtered` | 그중 조건 통과 비율 **추정** | 100%인데 실제 결과가 적으면 통계 의심 |
| `Extra` | 부가 작업 | `Using filesort`·`Using temporary`·`hash join` |

`key_len`은 바이트 단위라서 타입 크기를 알아야 읽힙니다. `INT NOT NULL`은 4바이트, `BIGINT`는 8바이트, `DATETIME(6)`은 8바이트(5+3), `VARCHAR(n)`은 `4n + 2`(utf8mb4)에 `NULL` 허용이면 +1입니다.

```sql
-- KEY idx_orders_member (member_id BIGINT NOT NULL, ordered_at DATETIME(6) NOT NULL)
-- 둘 다 쓰면: 8 + 8 = 16
WHERE member_id = 42 AND ordered_at >= '2026-12-01'
-- 선두만 쓰면: 8  → ordered_at은 인덱스로 범위를 좁히지 못하고 필터로만 동작
WHERE member_id = 42 AND status = 'PAID'
```

### 1.5 `type` 계층 — 대체로 위에서 아래로 나쁘다

| `type` | 의미 | 전형적인 상황 |
| --- | --- | --- |
| `system` | 1행짜리 테이블 | 설정 테이블 |
| `const` | PK/UNIQUE 등가 조회로 **최대 1행** | `WHERE id = 1` |
| `eq_ref` | 조인에서 **UNIQUE/PK 등가**로 정확히 1행 | 1:N 조인의 1쪽을 PK로 찾기 |
| `ref` | 비유니크 인덱스 등가 조회(여러 행) | `WHERE member_id = ?` |
| `fulltext` | FULLTEXT 인덱스 | 전문 검색 |
| `ref_or_null` | `ref` + `IS NULL` | nullable 컬럼의 `= ? OR IS NULL` |
| `index_merge` | 인덱스 두 개를 합침(교집합·합집합) | 서로 다른 컬럼의 `OR` |
| `unique_subquery` / `index_subquery` | `IN (SELECT …)`를 인덱스로 해결 | 단순 서브쿼리 |
| `range` | 인덱스 **범위 스캔** | `BETWEEN`, `>`, `IN`, `LIKE 'ab%'` |
| `index` | 인덱스 **전체 스캔** | 커버링이면 나쁘지 않고, 아니면 거의 최악 |
| `ALL` | 테이블 풀 스캔 | 인덱스를 못 쓰거나, 안 쓰는 게 낫다고 판단 |

두 가지를 같이 기억해야 합니다.

- **`ALL`이 항상 나쁜 것은 아닙니다.** 조건이 테이블의 대부분 행을 반환하면(선택도 낮으면) 풀 스캔이 랜덤 I/O를 반복하는 인덱스 조회보다 쌉니다. 문제는 "대부분을 반환하지 않는데도 `ALL`"인 경우입니다.
- **`index`는 `ALL`보다 항상 좋지 않습니다.** 인덱스 전체를 훑는 것은 리프 페이지를 끝까지 읽는 일이라, 커버링이 아니면 본문 조회까지 붙어 `ALL`보다 느릴 수 있습니다.

### 1.6 `Extra`가 알려주는 것

| 표시 | 의미 | 조치 |
| --- | --- | --- |
| `Using index` | **커버링 인덱스** — 본문(PK 클러스터드) 접근 없이 인덱스만 읽음 | 좋은 상태. `key`가 `possible_keys`에 없어도 이 경우가 있음 |
| `Using index condition` | **ICP**(Index Condition Pushdown) — 인덱스 컬럼 조건을 스토리지 엔진에서 먼저 평가 | 좋은 상태. `Handler_read_next` 감소 |
| `Using where` | 스토리지 엔진에서 못 거른 조건을 서버가 평가 | 나쁘지 않음. 단 `rows`가 큰데 `filtered`가 낮으면 인덱스 설계 재검토 |
| `Using filesort` | 인덱스 순서로 정렬을 못 맞춰 **별도 정렬** | 1.9 참고 |
| `Using temporary` | 중간 결과용 **임시 테이블** | `GROUP BY`·`DISTINCT`·`UNION`·정렬 혼용 |
| `Using join buffer (hash join)` | 인덱스 없이 **해시 조인** | 1.7 참고. 대량이면 유리, 소량 루프면 손해 |
| `Using index for skip scan` | 복합 인덱스 선두 컬럼 조건 없이 **Skip Scan** | 8.0.13+. 선두 컬럼 종류가 적을 때 유효 |
| `Using MRR` | Multi-Range Read — 보조 인덱스 결과를 PK 순으로 모아 읽음 | 좋은 상태 |
| `Backward index scan` | 인덱스를 **역방향**으로 읽어 `DESC` 정렬 해결 | 8.0+. `ORDER BY … DESC`에서 filesort 대체 |
| `Impossible WHERE` | 조건이 항상 거짓 | 쿼리 로직 확인 |

`Using index`와 `Using index condition`은 이름이 비슷하지만 완전히 다릅니다. 전자는 **본문을 아예 안 읽는다**는 뜻이고, 후자는 **본문을 읽기 전에 인덱스에서 조건을 먼저 평가**한다는 뜻입니다.

### 1.7 조인 알고리즘 — 8.0.20 이후의 기본값은 해시 조인

#### Nested Loop Join (NLJ)

바깥(driving) 테이블의 행마다 안쪽 테이블을 인덱스로 찾는 방식입니다. 조인 컬럼에 인덱스가 있고 바깥 행 수가 적을 때 가장 빠릅니다. TREE 포맷에서는 `Nested loop inner join` + `Index lookup on …`으로 보입니다.

#### BNL → 해시 조인 (8.0.18 도입, 8.0.20 전면 대체)

- **8.0.18**: 인덱스를 못 쓰는 등가 조인에 **해시 조인**을 도입했습니다.
- **8.0.20**: BNL(Block Nested Loop)을 **모든 조인 형태에서 해시 조인으로 대체**했습니다. 내부(세미·안티·아우터 조인 포함)와 비등가 조인, 심지어 조인 조건이 없는 카티션 곱까지 해시 조인으로 실행됩니다. 이때부터 `EXPLAIN`의 `Using join buffer (Block Nested Loop)` 표기가 `Using join buffer (hash join)`으로 바뀌었습니다.

원리는 단순합니다. **한쪽(빌드 입력)을 읽어 조인 키로 해시 테이블을 만들고, 다른 쪽(프로브 입력)을 스캔하며 해시를 조회**합니다. TREE 포맷에서 `Hash` 아래에 있는 쪽이 빌드 입력입니다.

```text
mysql> EXPLAIN FORMAT=TREE
    -> SELECT o.id, m.email FROM orders o JOIN members m ON m.id = o.member_id\G
EXPLAIN: -> Inner hash join (m.id = o.member_id)  (cost=... rows=...)
    -> Table scan on o  (cost=... rows=...)
    -> Hash
        -> Table scan on m  (cost=... rows=...)
```

**해시 조인의 대가**는 메모리입니다. `join_buffer_size`(기본 256KiB)를 넘으면 디스크 파일로 **스필(spill)** 하고, 파일 수가 `open_files_limit`를 넘으면 조인이 실패할 수 있습니다. 또 해시 테이블을 만드는 비용 때문에 **바깥 행이 아주 적은 조인**(예: 회원 1명의 주문 20건)에서는 NLJ가 더 쌉니다. 그래서 "조인 컬럼 인덱스를 다 만들었는데 해시 조인이 선택됐다"는 것은 이상이 아니라 **인덱스를 안 쓰는 쪽이 더 싸다고 판단한 결과**입니다.

세미 조인(`IN (SELECT …)`)과 안티 조인(`NOT EXISTS`)은 서브쿼리 **구체화(materialization)** 로 처리되기도 하고, 그 경우에도 내부적으로 임시 테이블에 해시 인덱스를 만듭니다. 그래서 "해시 조인이 안 보인다"는 것이 "느린 방식"이라는 뜻은 아닙니다.

#### BKA(Batched Key Access)와 MRR

안쪽 테이블 인덱스 조회를 **키 묶음 단위**로 모아 MRR 인터페이스에 넘겨, PK 순으로 정렬된 순차 읽기를 하게 하는 방식입니다. 기본값은 꺼져 있고, 켜려면 세 플래그가 함께 필요합니다.

```sql
SET optimizer_switch='mrr=on,mrr_cost_based=off,batched_key_access=on';
```

`mrr_cost_based=off`가 조건인 이유는 MRR 비용 추정이 실제보다 비관적이어서, 비용 기반으로 두면 BKA가 선택되지 않기 때문입니다.

### 1.8 조인 순서는 어떻게 정해지나

- **이너 조인**은 순서를 자유롭게 바꿉니다. 옵티마이저는 `optimizer_search_depth`(기본 62) 깊이로 그리디 탐색을 하면서 `optimizer_prune_level=1`(기본)로 유망하지 않은 순열을 가지치기합니다. 테이블이 10개를 넘으면 완전 탐색은 불가능하므로 휴리스틱이 개입하고, **그 지점에서 옵티마이저가 틀릴 여지가 생깁니다.**
- **아우터 조인(`LEFT JOIN`)** 은 순서가 고정됩니다(오른쪽 조인은 왼쪽으로 재작성되므로 `RIGHT JOIN`도 마찬가지). 순서를 바꾸고 싶으면 `STRAIGHT_JOIN`이나 힌트를 씁니다.
- **드라이빙 테이블 선택의 기준**은 "행 수가 적은 쪽"이 아니라 **"결과 행이 적게 남는 쪽"** 입니다. `WHERE`로 강하게 필터되는 테이블을 먼저 읽어야 안쪽 루프 횟수가 줄어듭니다.

```sql
-- 8.0.20+ 조인 순서·인덱스 힌트
SELECT /*+ JOIN_ORDER(o, m) INDEX(o idx_orders_status) NO_INDEX(m) */
       o.id, m.email
FROM orders o JOIN members m ON m.id = o.member_id
WHERE o.status = 'PAID' AND m.status = 'ACTIVE';
```

`SET_VAR` 힌트를 쓰면 세션 변수를 문장 단위로 바꿀 수 있습니다(8.0.3+). 운영 세션 전체를 건드리지 않고 실험할 때 유용합니다.

```sql
SELECT /*+ SET_VAR(optimizer_switch='prefer_ordering_index=off') */ id, total_amount
FROM orders WHERE member_id = 42 ORDER BY id DESC LIMIT 20;
```

### 1.9 `Using filesort`와 `Using temporary`

- **`Using filesort`** 는 "디스크 정렬"이 아니라 **"인덱스 순서로 정렬을 해결하지 못해 정렬 단계를 따로 수행"** 이라는 뜻입니다. `sort_buffer_size`(기본 256KiB) 안에서 끝나면 메모리 정렬이고, 넘으면 임시 파일을 만들어 병합 정렬합니다(`Sort_merge_passes` 상태 변수로 디스크까지 갔는지 확인). `LIMIT`이 붙으면 상위 N개만 유지하는 우선순위 큐 방식으로 메모리를 아낍니다.
- **`Using temporary`** 는 `GROUP BY`·`DISTINCT`·`UNION`·서브쿼리 구체화에서 중간 결과를 담을 임시 테이블을 만든다는 뜻입니다. 인덱스로 `GROUP BY` 순서를 맞출 수 있으면 임시 테이블이 사라지고(`Using index for group-by`, loose index scan), 정렬 키와 그룹 키가 다르면 `Using temporary; Using filesort`가 함께 붙습니다.
- **`ORDER BY … DESC`도 인덱스로 해결됩니다.** 8.0에서는 인덱스를 역방향으로 읽는 `Backward index scan`이 있어, `(created_at)` 오름차순 인덱스로 `ORDER BY created_at DESC`를 커버할 수 있습니다. 다만 **컬럼마다 방향이 섞이면**(`a ASC, b DESC`) 8.0의 ascending index로는 맞출 수 없어 filesort나 descending index가 필요합니다.

### 1.10 추정과 실측 — `EXPLAIN ANALYZE`

`EXPLAIN`은 추정만 보여주고, `EXPLAIN ANALYZE`(8.0.18+)는 **실제로 실행**해서 추정과 실측을 나란히 보여줍니다. 항상 `TREE` 포맷입니다(SELECT, 8.4에서는 다중 테이블 UPDATE/DELETE·TABLE도 지원).

```text
mysql> EXPLAIN ANALYZE
    -> SELECT o.id FROM orders o JOIN members m ON m.id = o.member_id
    -> WHERE m.status = 'ACTIVE' AND o.ordered_at >= '2026-12-01'
    -> ORDER BY o.ordered_at DESC LIMIT 20\G
EXPLAIN: -> Limit: 20 row(s)  (cost=...) (actual time=1250.4..1250.7 rows=20 loops=1)
    -> Sort: o.ordered_at DESC, limit input to 20 per chunk  (actual time=1250.4..1250.5 rows=20 loops=1)
        -> Nested loop inner join  (cost=... rows=1200) (actual time=0.9..1190.2 rows=41233 loops=1)
            -> Index lookup on m using idx_members_status_created (status='ACTIVE')
                 (actual time=0.03..210.5 rows=1080000 loops=1)
            -> Filter: (o.ordered_at >= '2026-12-01')
                 (actual time=0.004..0.006 rows=0.038 loops=1080000)
                -> Index lookup on o using idx_orders_member (member_id=m.id)
                     (actual time=0.002..0.005 rows=0.25 loops=1080000)
```

읽는 법:

- **`actual time=첫행..끝행`은 밀리초**이고, **`loops`가 1보다 크면 그 노드가 반복 실행**된 것입니다. 위 예에서 안쪽 인덱스 조회는 1,080,000번(활성 회원 수) 반복됐고, `rows=0.25`는 **1회당 평균** 값입니다(총 약 27만 행 스캔).
- **추정과 실측이 크게 벌어진 노드**가 문제 지점입니다. 위 예에서 조인 노드는 `rows=1200`으로 추정됐는데 실제로는 `rows=41233`을 냈습니다(34배). 이런 벌어짐은 통계가 낡았거나 `filtered` 추정이 빗나갔다는 신호입니다.
- `EXPLAIN ANALYZE`는 **실제로 실행**하므로 쓰기 쿼리에서 주의해야 하고(`UPDATE`/`DELETE`는 다중 테이블 형태만), 실행 중 `KILL QUERY`로 중단할 수 있습니다.

`EXPLAIN`은 포맷이 세 가지입니다. `TRADITIONAL`(기본 표), `TREE`(해시 조인을 유일하게 보여줌), `JSON`(비용 항목 분해). 8.4에서는 `EXPLAIN FORMAT=JSON INTO @var`로 결과를 변수에 담을 수 있고, `explain_format` 변수로 기본 포맷을 바꿀 수 있습니다. 포맷별 존재 이유가 다르므로 **현상 파악은 TREE, 비용 분석은 JSON, 습관적 빠른 확인은 TRADITIONAL**이 실용적입니다.

### 1.11 왜 그 플랜을 골랐는가 — 옵티마이저 트레이스

`EXPLAIN`은 결과만 보여줍니다. "후보가 여럿인데 왜 이걸 골랐나"는 트레이스에서 확인합니다.

```sql
SET optimizer_trace='enabled=on';
SELECT o.id FROM orders o WHERE o.member_id IN (1,2,3) AND o.status = 'PAID';
SELECT TRACE FROM information_schema.OPTIMIZER_TRACE\G
SET optimizer_trace='enabled=off';
```

트레이스에는 `rows_estimation`(인덱스별 예상 행), `considered_execution_plans`(후보별 비용), `chosen_range_access_summary`, `best_access_path` 등이 JSON으로 남습니다. JSON이 잘리면 `optimizer_trace_max_mem_size`를 확인합니다. 트레이스 포맷은 버전 간에 예고 없이 바뀔 수 있으므로 **디버깅용**으로만 씁니다.

---

## 2. 실무 적용 및 주의사항 (Edge Cases)

아래 예시는 재현용 최소 스키마입니다(외래키는 생략).

```sql
CREATE TABLE members (
  id          BIGINT       NOT NULL AUTO_INCREMENT PRIMARY KEY,
  email       VARCHAR(100) NOT NULL,
  status      VARCHAR(20)  NOT NULL,   -- ACTIVE / DORMANT / WITHDRAWN
  grade       VARCHAR(20)  NOT NULL,   -- BASIC / VIP
  created_at  DATETIME(6)  NOT NULL,
  UNIQUE KEY uk_members_email (email),
  KEY idx_members_status_created (status, created_at)
) ENGINE=InnoDB;

CREATE TABLE orders (
  id           BIGINT        NOT NULL AUTO_INCREMENT PRIMARY KEY,
  member_id    BIGINT        NOT NULL,
  status       VARCHAR(20)   NOT NULL,
  total_amount DECIMAL(12,2) NOT NULL,
  ordered_at   DATETIME(6)   NOT NULL,
  KEY idx_orders_member (member_id, ordered_at),
  KEY idx_orders_status (status)
) ENGINE=InnoDB;

CREATE TABLE order_items (
  id         BIGINT NOT NULL AUTO_INCREMENT PRIMARY KEY,
  order_id   BIGINT NOT NULL,
  product_id BIGINT NOT NULL,
  qty        INT    NOT NULL,
  KEY idx_items_order (order_id)
) ENGINE=InnoDB;
```

`members` 120만 행(`ACTIVE` 90%), `orders` 1,800만 행, `order_items` 5,000만 행 정도를 가정합니다. 아래 수치는 재현 환경의 예시이므로 **데이터 분포와 통계에 따라 달라집니다.**
### 2.1 "인덱스가 있는데 `type=ALL`"이 나오는 형태들

| 쿼리 형태 | 왜 인덱스를 못 쓰나 | 대안 |
| --- | --- | --- |
| `WHERE DATE(ordered_at) = '2026-12-01'` | 컬럼을 **함수로 감쌈** → 인덱스 값과 비교 불가 | `ordered_at >= '2026-12-01' AND ordered_at < '2026-12-02'` |
| `WHERE member_id = '42'` (컬럼은 BIGINT) | **암묵적 형변환**(문자→숫자)이 컬럼 쪽에 적용 | 타입을 맞춘다. JPA에서는 파라미터 타입까지 확인 |
| `WHERE email LIKE '%naver.com'` | **선행 와일드카드** → B+Tree 범위를 못 만듦 | 접두 검색으로 바꾸거나 FULLTEXT·검색 엔진 |
| `WHERE status = 'PAID' OR member_id = 42` | **서로 다른 컬럼의 OR** → 단일 인덱스 범위 불가 | `UNION ALL`로 분리하거나 `index_merge` 유도 |
| `WHERE status <> 'PAID'` | **부정 조건**은 대부분 행 → 풀 스캔이 합리적 | 다른 조건으로 좁히거나 부분 인덱스 설계 |
| `WHERE a.member_id = b.id` (조인 조건 외 컬럼 간 비교) | 양쪽 모두 상수가 아님 | 조인 조건으로 재작성 |
| `WHERE name = 'Kim'` (테이블 콜레이션과 문자셋 불일치) | 비교 시 **콜레이션 변환** 발생 | 스키마·파라미터 문자셋 통일 |
| `WHERE status = 'ACTIVE'` (90%가 ACTIVE) | **선택도가 낮아** 인덱스가 손해 | 인덱스 유지하되 다른 조건과 결합, 또는 커버링 검토 |

`possible_keys`가 비어 있으면 인덱스를 **쓸 수 없는 형태**이고, `possible_keys`에 있는데 `key`가 다른 것이면 **비용상 안 쓰기로 한 것**입니다. 두 경우의 대응이 다릅니다.

### 2.2 시나리오 1 — 정렬을 인덱스가 받쳐주지 못하는 목록 API

"특정 회원의 최근 주문 20건"은 흔한 화면입니다. 회원 한 명의 주문은 많아야 수십 건이라 정렬 비용이 작지만, 같은 형태가 **전체 최근 주문 목록**으로 확장되면 정렬 대상이 수십만 행이 되어 `LIMIT`의 이점이 사라집니다. 그래서 "정렬 키에 인덱스를 둔다"는 원칙을 처음부터 적용하는 편이 좋습니다.

```sql
-- 개선 전: member_id 단일 인덱스만 있다고 가정 → 회원의 주문을 모두 읽은 뒤 정렬한다
SELECT id, total_amount, ordered_at
FROM orders
WHERE member_id = 42
ORDER BY ordered_at DESC
LIMIT 20;
```

`idx_orders_member (member_id, ordered_at)`처럼 **등가 조건 뒤에 정렬 키를 붙이면** `member_id` 등가 → `ordered_at` 역방향 범위로 **바로 20건**을 읽고 끝납니다. `Extra`에 `Backward index scan`이 뜨고 `Using filesort`가 사라집니다.

```text
-- 개선 후 플랜 (전통 포맷)
+----+-------------+--------+------+-------------------+---------+-------+------+---------------------+
| id | select_type | table  | type | key               | key_len | ref   | rows | Extra               |
+----+-------------+--------+------+-------------------+---------+-------+------+---------------------+
|  1 | SIMPLE      | orders | ref  | idx_orders_member | 8       | const |   18 | Backward index scan |
+----+-------------+--------+------+-------------------+---------+-------+------+---------------------+
```

주의할 점은 **`ORDER BY` 방향과 인덱스 방향의 일치**입니다. `ORDER BY ordered_at DESC, id DESC`처럼 tie-breaker를 붙이면 인덱스도 `(member_id, ordered_at, id)`로 맞춰야 하고, 방향이 섞이면(`ordered_at DESC, id ASC`) 역방향 스캔 하나로는 해결되지 않습니다.

### 2.3 시나리오 2 — 조인 드라이빙 선택과 해시 조인

"활성 회원의 12월 주문" 같은 조인은 어느 쪽을 먼저 읽느냐로 비용이 크게 갈립니다.

```sql
-- 개선 전: orders를 먼저 읽고 회원 상태로 거르는 형태
SELECT o.id, o.total_amount
FROM orders o
JOIN members m ON m.id = o.member_id
WHERE m.status = 'ACTIVE'
  AND o.ordered_at >= '2026-12-01' AND o.ordered_at < '2027-01-01';
```

- `members`를 먼저 읽으면: `idx_members_status_created`로 108만 행(ACTIVE)을 읽고, 각 회원마다 `idx_orders_member`로 12월 주문을 찾습니다 → 조인 루프 108만 회.
- `orders`를 먼저 읽으면: 12월 주문이 30만 건이라면 30만 행을 읽고, 각 주문마다 PK로 `members`를 1행씩(`eq_ref`) 찾아 `status`를 확인합니다 → 30만 회.

두 번째가 훨씬 쌉니다. 옵티마이저는 보통 이 방향을 고르지만, `filtered` 추정이 틀리면(예: `status='ACTIVE'`를 10%로 추정) 첫 번째를 고를 수 있습니다. 이때가 통계·히스토그램 문제입니다.

```sql
-- 통계 보정
ANALYZE TABLE members UPDATE HISTOGRAM ON status WITH 8 BUCKETS;
ANALYZE TABLE orders;
```

조인 컬럼에 인덱스가 아예 없으면 어떻게 될까요? 8.0.20+에서는 해시 조인이 선택됩니다. **대량 조인은 오히려 이득**이지만(순차 스캔 2회 + 해시 1회), `join_buffer_size`를 넘으면 디스크로 스필합니다.

```sql
-- 해시 조인이 선택됐는지, 디스크 임시 파일이 늘었는지 확인
EXPLAIN FORMAT=TREE SELECT ...;
SHOW GLOBAL STATUS LIKE 'Created_tmp_disk_tables';
SHOW GLOBAL STATUS LIKE 'Created_tmp_files';
```

해시 조인의 디스크 스필은 전용 상태 변수로 노출되지 않으므로, 디스크 임시 파일 증가(`Created_tmp_files`)나 `performance_schema`의 파일 I/O 계측으로 간접 확인합니다.

`join_buffer_size`는 세션 단위로도 올릴 수 있지만, **동시 접속 수 × 조인 수만큼 할당**될 수 있으므로 전역으로 크게 올리는 것은 위험합니다. 배치 잡처럼 동시성이 낮은 세션에서만 올리는 편이 안전합니다.

### 2.4 시나리오 3 — `IN` 리스트가 길어질 때 (`eq_range_index_dive_limit`)

`IN` 목록이 짧으면 옵티마이저는 **인덱스 다이브**(범위 양 끝을 실제로 탐색)로 정확한 행 수를 구합니다. 그런데 등가 범위 개수가 `eq_range_index_dive_limit`(기본 **200**) 이상이면 다이브를 건너뛰고 **인덱스 통계**로 추정합니다.

```sql
-- 값 500개: 다이브를 건너뛰고 통계로 추정 → rows·filtered가 부정확해질 수 있음
SELECT id FROM orders WHERE member_id IN (/* 500개 */);
```

값이 편향돼 있으면(대부분 1~2건인데 몇몇 회원은 수만 건) 추정이 크게 틀려 플랜이 뒤집힙니다. 해결은 세 가지입니다.

1. `SET_VAR(eq_range_index_dive_limit=1000)`으로 세션 한정 상향(대신 최적화 시간이 늘어남).
2. 애플리케이션에서 리스트를 **200개 이하 청크로 분할**해 여러 번 조회하고 합친다(가장 예측 가능).
3. 임시 테이블에 값을 넣고 조인한다(대량일 때 정석).

### 2.5 시나리오 4 — range 최적화 메모리 초과(경고 3170)

`OR`/`AND`/`IN`이 많으면 range 최적화기가 메모리를 많이 씁니다. `range_optimizer_max_mem_size`(기본 **8MiB**)를 넘으면 range 접근을 **포기하고 풀 스캔**으로 갈 수 있습니다.

```text
Warning    3170    Memory capacity of 8388608 bytes for 'range_optimizer_max_mem_size'
                   exceeded. Range optimization was not done for this query.
```

추정치는 대략 `OR` 조건당 230바이트, `AND` 조건당 125바이트이고, `IN` 목록 두 개를 조합하면 **값 개수의 곱**만큼 OR 조건이 생깁니다(`a IN (M개) AND b IN (N개)` → M×N). 8MiB면 OR 기준 약 36,000개까지 커버합니다. 경고가 보이면 쿼리를 청크로 나누거나 `SET_VAR(range_optimizer_max_mem_size=...)`로 늘립니다. 단, `UPDATE`/`DELETE`에서 풀 스캔으로 떨어지고 `sql_safe_updates`가 켜져 있으면 **경고가 아니라 오류**가 납니다.

### 2.6 시나리오 5 — 통계가 낡아 플랜이 흔들릴 때

증상: 어제까지 잘 돌던 쿼리가 오늘 아침부터 느려졌고, 쿼리는 바뀌지 않았다. 대개 대량 배치·삭제 직후 통계가 실제와 어긋난 경우입니다.

```sql
-- 1) 추정치와 실제 카디널리티 비교
SELECT TABLE_NAME, INDEX_NAME, STAT_NAME, STAT_VALUE
FROM mysql.innodb_index_stats
WHERE TABLE_NAME = 'orders' AND STAT_NAME = 'n_diff_pfx02';

SELECT COUNT(DISTINCT member_id, ordered_at) FROM orders;  -- 실제값

-- 2) 갱신
ANALYZE TABLE orders;

-- 3) 편향 컬럼은 히스토그램으로 보강
ANALYZE TABLE orders UPDATE HISTOGRAM ON status WITH 16 BUCKETS;
TABLE INFORMATION_SCHEMA.COLUMN_STATISTICS;
```

주의할 점입니다.

- `innodb_stats_auto_recalc=ON`은 **10% 이상 변경**됐을 때만 재계산합니다. 5%씩 여러 번 바뀌면 오랫동안 낡은 통계로 돕니다.
- 히스토그램은 **인덱스가 없는 컬럼**이나 **조인·필터 조건의 편향**에 효과가 있고, 모든 컬럼에 만들면 `ANALYZE` 비용만 늘어납니다. 기본은 `MANUAL UPDATE`라 자동 갱신되지 않습니다.
- `ANALYZE TABLE`은 통계만 갱신하지 **테이블 통계(행 수) 캐시**도 함께 갱신합니다. 파티션 테이블은 파티션별 통계도 확인해야 합니다.

### 2.7 시나리오 6 — `prefer_ordering_index` 함정

`ORDER BY` + `LIMIT` 조합에서 옵티마이저는 정렬 컬럼의 인덱스를 선호하는 경향이 있습니다(`prefer_ordering_index=on`, 기본). 조건이 아주 선택적인데 정렬 인덱스를 고르면, 조건에 맞는 몇 건을 찾으려고 인덱스를 끝까지 훑는 플랜이 나옵니다.

```sql
-- member_id = 42 는 18건인데, id 역순으로 훑으며 member_id를 필터링하는 플랜이 나올 수 있음
SELECT id, total_amount FROM orders
WHERE member_id = 42 AND status = 'PAID'
ORDER BY id DESC LIMIT 5;

-- 세션/문장 한정으로 정렬 인덱스 선호를 끄고 비교
SELECT /*+ SET_VAR(optimizer_switch='prefer_ordering_index=off') */
       id, total_amount FROM orders
WHERE member_id = 42 AND status = 'PAID'
ORDER BY id DESC LIMIT 5;
```

두 플랜의 `rows`와 `EXPLAIN ANALYZE`의 `actual rows`를 비교해 선택합니다. 전역으로 끄는 것은 다른 쿼리에 부작용이 있으므로 문장 힌트나 인덱스 설계로 해결하는 편이 낫습니다.

### 2.8 Spring Data JPA에서 플랜 확인하기

JPA는 SQL을 대신 만들어 주기 때문에 **실제 SQL을 먼저 봐야** 합니다.

```yaml
# application.yml — 개발 환경에서만
spring:
  jpa:
    properties:
      hibernate:
        format_sql: true
logging:
  level:
    org.hibernate.SQL: debug
    org.hibernate.orm.jdbc.bind: trace   # 바인딩 값까지 확인
```

```java
// 실행 계획까지 확인하고 싶을 때: 리포지토리에서 네이티브 쿼리로 EXPLAIN을 직접 던진다
public interface OrderQueryRepository extends Repository<Order, Long> {

    @Query(value = """
            EXPLAIN ANALYZE
            SELECT o.id, o.total_amount
            FROM orders o
            WHERE o.member_id = :memberId
            ORDER BY o.ordered_at DESC
            LIMIT 20
            """, nativeQuery = true)
    List<String> explainRecentOrders(@Param("memberId") Long memberId);
}
```

JPA 특유의 함정입니다.

- **`@OneToMany` 컬렉션 페치 조인 + 페이징**은 메모리 페이징으로 떨어져 전체를 읽습니다(11-05 노트). 플랜상 `rows`가 작아 보여도 실제로는 전부 읽습니다.
- **`findAll()` + `Pageable`** 의 `count` 쿼리는 별도 실행됩니다. 목록 쿼리 플랜만 보면 전체 비용을 놓칩니다.
- **JPQL `LIKE %:kw%`** 는 인덱스를 못 쓰고, 대소문자 무시 비교(`LOWER()`·`UPPER()`)는 함수 인덱스가 없는 MySQL에서 인덱스를 무력화합니다.
- **OSIV(Open Session In View)** 가 켜져 있으면 트랜잭션 밖 지연 로딩이 커넥션을 오래 잡아, 개별 쿼리가 빨라도 풀 고갈로 이어집니다(11-29 HikariCP 노트).

### 2.9 운영에서 느린 쿼리를 찾는 순서

1. **슬로우 로그**: `slow_query_log=ON`, `long_query_time=0.5`, `log_slow_extra=ON`(8.0.14+, `Rows_examined`·`Rows_sent` 등이 함께 기록). `Rows_examined`가 `Rows_sent`보다 수백 배 크면 인덱스 문제의 신호입니다.
2. **다이제스트 집계**: `performance_schema.events_statements_summary_by_digest`에서 총 실행 시간·평균 지연·`SUM_ROWS_EXAMINED`로 상위 쿼리를 뽑습니다. 빈도가 높은 쿼리의 1ms 개선이 총량에서 더 큽니다.
3. **풀 스캔 목록**: `sys.statements_with_full_table_scans`, `sys.schema_tables_with_full_table_scans`.
4. **플랜 확인**: 대상 쿼리를 `EXPLAIN ANALYZE`로 재현. 운영 데이터와 같은 분포에서 봐야 의미가 있습니다(개발 DB에서는 통계가 달라 플랜이 다를 수 있음).
5. **고치기**: 인덱스 추가/변경 → 쿼리 형태 변경 → 청크 분할/비정규화 순. 인덱스 추가는 쓰기 비용과 디스크를 함께 늘리므로 `EXPLAIN`과 쓰기 지연을 같이 봅니다.

### 2.10 자주 하는 실수 정리

- `type=ALL`만 보고 인덱스를 추가한다 → 이미 `filtered`가 100%에 가깝고 대부분 행을 반환한다면 풀 스캔이 정답이다.
- `rows` 하나만 본다 → 조인 안쪽의 `rows`는 **루프당** 값이다. `rows × loops`가 총 스캔량이다.
- `filtered` 100%를 신뢰한다 → 통계가 낡으면 100%로 표시되기도 한다. 실측(`EXPLAIN ANALYZE`)과 비교한다.
- `Using where`를 문제로 오해한다 → 인덱스를 타고 남은 조건을 평가하는 정상 동작인 경우가 많다.
- 조인 컬럼 인덱스를 무조건 만든다 → 작은 결과셋을 자주 조인한다면 이득이지만, 대량 스캔 조인에서는 해시 조인이 더 쌀 수 있다. 쓰기 비용도 같이 늘어난다.
- `ORDER BY`에만 인덱스를 맞춘다 → `WHERE` 등가 조건이 인덱스 선두에 있어야 정렬까지 함께 해결된다.
- `LIMIT`이 있으면 빠르다고 생각한다 → 정렬이 붙으면 `LIMIT` 전에 정렬할 행을 다 만들어야 한다(filesort). 예외는 우선순위 큐 최적화.
- 운영에서 `ANALYZE TABLE`을 습관적으로 돌린다 → 대형 테이블에서는 I/O와 메타데이터 락 영향이 있다. 배치 창구에서 실행한다.
- `STRAIGHT_JOIN`을 남용한다 → 데이터가 커지면 고정 순서가 오히려 독이 된다. 원인(통계·인덱스)을 먼저 고친다.
- 개발 DB의 플랜을 운영의 근거로 쓴다 → 행 수·분포가 다르면 플랜도 다르다.

---

## 3. 기술 면접 / 실전 예상 질문 & 답변 팁

- **Q. `EXPLAIN`에서 어떤 칸부터 보나요?**
  - **A.** `type` → `key`·`key_len` → `rows`·`filtered` → `Extra` 순으로 봅니다. 접근 방법이 무엇이고(인덱스를 탔는지, 어느 컬럼까지 썼는지), 몇 행을 읽는다고 추정하는지, 그리고 정렬·임시 테이블이 붙었는지를 확인합니다. 여기에 `EXPLAIN ANALYZE`로 실측을 겹쳐 추정이 틀린 지점을 찾습니다.

- **Q. `const`, `eq_ref`, `ref`, `range`의 차이를 설명해 보세요.**
  - **A.** `const`는 PK/UNIQUE 등가 조건으로 최대 1행을 읽는 경우로 최적화 단계에서 상수화됩니다. `eq_ref`는 조인에서 UNIQUE/PK 등가로 정확히 1행을 찾는 경우입니다. `ref`는 비유니크 인덱스 등가 조회로 여러 행이 나올 수 있고, `range`는 인덱스 범위 스캔입니다. 위쪽일수록 읽는 행이 적고 아래로 갈수록 스캔량이 많습니다.

- **Q. 인덱스가 있는데 `type=ALL`이 나오는 이유를 세 가지 이상 말해 보세요.**
  - **A.** 첫째, 컬럼을 함수나 연산으로 감싼 경우(`DATE(col)=?`, `col+1=?`)입니다. 둘째, 타입이 달라 암묵적 형변환이 일어나는 경우입니다. 셋째, 선행 와일드카드 `LIKE '%…'`나 서로 다른 컬럼의 `OR`, 부정 조건처럼 B+Tree 범위를 만들 수 없는 형태입니다. 넷째, 조건의 선택도가 낮아 옵티마이저가 풀 스캔을 더 싸다고 판단한 경우이고, 다섯째, 통계가 낡아 잘못 판단한 경우입니다. 앞의 셋은 쿼리 형태, 뒤의 둘은 비용·통계 문제라 대응이 다릅니다.

- **Q. `rows`와 `filtered`는 어떻게 읽나요?**
  - **A.** `rows`는 그 테이블에서 스캔할 행 수의 추정이고, `filtered`는 그중 조건을 통과할 비율의 추정입니다. 실제 조인에 넘어가는 행은 `rows × filtered/100`입니다. 조인 안쪽에 있으면 값이 **루프 한 번당** 추정치이므로 바깥 행 수를 곱해야 총량이 됩니다.

- **Q. MySQL의 조인 알고리즘을 설명해 보세요.**
  - **A.** 기본은 Nested Loop Join으로, 바깥 행마다 안쪽 테이블을 인덱스로 찾습니다. 인덱스를 못 쓰면 8.0.18 이전에는 Block Nested Loop가 조인 버퍼를 써서 블록 단위로 비교했고, 8.0.20부터는 이 자리를 **해시 조인**이 완전히 대체했습니다. 해시 조인은 빌드 입력으로 해시 테이블을 만들고 프로브 입력을 스캔하며 조회하므로, 조인 컬럼에 인덱스가 없어도 되고 대량 조인에 유리합니다. 대신 `join_buffer_size`를 넘으면 디스크로 스필합니다. 인덱스 조회를 묶어 순차 읽기로 바꾸는 BKA+MRR은 기본적으로 꺼져 있습니다.

- **Q. 그럼 조인 컬럼 인덱스는 이제 필요 없나요?**
  - **A.** 아닙니다. 조건에 따라 다릅니다. 바깥 행이 적고 안쪽이 큰 테이블이면 인덱스 조회(NLJ)가 압도적으로 유리하고, 양쪽 다 크고 조건이 넓으면 해시 조인이 유리합니다. 인덱스는 조인뿐 아니라 `WHERE`·`ORDER BY`·유니크 제약에도 쓰이므로 조인 알고리즘 하나로 판단하지 않습니다.

- **Q. `Using filesort`는 무조건 나쁜가요?**
  - **A.** "디스크 정렬"이 아니라 "인덱스 순서로 정렬을 해결하지 못했다"는 뜻입니다. 결과가 수십 건이면 무시할 수 있고, 수십만 건이면 문제입니다. 없애려면 `WHERE` 등가 조건 → 정렬 키 순서로 복합 인덱스를 만들고, `ORDER BY` 방향까지 인덱스와 맞춥니다. 8.0은 역방향 스캔이 있어 단일 방향 `DESC`는 인덱스로 해결되지만, 컬럼별 방향이 섞이면 별도 인덱스가 필요합니다.

- **Q. `EXPLAIN`과 `EXPLAIN ANALYZE`의 차이는?**
  - **A.** `EXPLAIN`은 옵티마이저의 추정만 보여주고 쿼리를 실행하지 않습니다. `EXPLAIN ANALYZE`는 실제로 실행해서 추정 비용·행 수와 실측 시간(밀리초)·행 수·`loops`를 함께 보여줍니다. 추정과 실측이 크게 벌어진 노드가 문제 지점이고, 대개 통계 부정확이나 조건 추정 실패를 뜻합니다.

- **Q. 통계가 낡으면 어떤 일이 생기고 어떻게 대응하나요?**
  - **A.** 카디널리티·`filtered` 추정이 실제와 어긋나 조인 순서나 인덱스 선택이 뒤집힙니다. `mysql.innodb_index_stats`의 값과 `COUNT(DISTINCT …)` 실제값을 비교해 확인하고, `ANALYZE TABLE`로 갱신합니다. 값 분포가 편향된 컬럼은 `UPDATE HISTOGRAM`으로 보강하고, 샘플 페이지 수(`innodb_stats_persistent_sample_pages`, 기본 20)를 올려 정확도를 높입니다. 대량 배치 후에는 통계 갱신을 배치의 마지막 단계로 넣는 것이 안전합니다.

- **Q. 히스토그램은 언제 쓰나요?**
  - **A.** 인덱스가 없거나 있어도 분포가 심하게 치우친 컬럼의 선택도 추정을 개선할 때 씁니다. 예를 들어 90%가 한 값인 상태 컬럼, 지역 코드, 이벤트 타입 같은 컬럼입니다. 버킷은 기본 100이고 최대 1024이며, 서로 다른 값 수가 버킷 이하면 `singleton`, 넘으면 `equi-height`로 만들어집니다. 무분별하게 만들면 `ANALYZE` 비용만 늘어납니다.

- **Q. `IN` 목록이 수백 개일 때 무슨 일이 생기나요?**
  - **A.** `eq_range_index_dive_limit`(기본 200) 때문에 등가 범위가 200개 이상이면 인덱스 다이브 대신 통계로 행 수를 추정합니다. 값 분포가 고르지 않으면 추정이 크게 틀려 플랜이 나빠질 수 있습니다. 청크로 나눠 조회하거나, `SET_VAR`로 한도를 올리거나, 임시 테이블 조인으로 바꾸는 방법이 있습니다. `range_optimizer_max_mem_size`(8MiB)를 넘으면 range 자체를 포기하고 풀 스캔하며 경고 3170이 남습니다.

- **Q. 플랜이 운영 중에 바뀌는 것을 어떻게 막나요?**
  - **A.** 첫째, 통계를 안정적으로 유지합니다(영속 통계는 기본 켜져 있고 재시작에도 유지됩니다). 둘째, 인덱스와 쿼리를 함께 고정해 후보를 줄입니다. 셋째, 필요하면 `JOIN_ORDER`·`INDEX`·`SET_VAR` 같은 옵티마이저 힌트로 문장 단위로 고정합니다. `STRAIGHT_JOIN`은 최후 수단이고, 근본 원인(통계·인덱스)을 먼저 고칩니다. 넷째, 배포 전에 대표 쿼리의 `EXPLAIN`을 비교하는 검증 단계를 둡니다.

- **Q. 슬로우 쿼리를 어떻게 찾고 어떤 순서로 개선하나요?**
  - **A.** 슬로우 로그(`log_slow_extra`로 `Rows_examined`·`Rows_sent` 확인)와 `performance_schema` 다이제스트로 총 시간 상위를 뽑고, `sys.statements_with_full_table_scans`로 풀 스캔 후보를 좁힙니다. 개선은 인덱스 추가·변경 → 쿼리 형태(함수 제거, `OR` 분리, 청크 분할) → 구조 변경(집계 테이블·비정규화) 순으로, 각 단계마다 `EXPLAIN ANALYZE`로 검증합니다.

---

## 참고

- MySQL 8.4 Reference Manual — Hash Join Optimization(기본 활성, `BNL`/`NO_BNL` 힌트, `block_nested_loop`, `join_buffer_size` 상한과 디스크 스필·`open_files_limit`): https://dev.mysql.com/doc/refman/8.4/en/hash-joins.html
- MySQL 8.4 Reference Manual — EXPLAIN Output Format(12개 칸, `type` 계층, `Extra` 항목): https://dev.mysql.com/doc/refman/8.4/en/explain-output.html
- MySQL 8.4 Reference Manual — EXPLAIN Statement(`FORMAT=TREE`만 해시 조인 표시, `EXPLAIN ANALYZE`는 항상 TREE·actual time은 밀리초·`loops`, `EXPLAIN ... INTO`(8.4), `FOR SCHEMA`(8.4)): https://dev.mysql.com/doc/refman/8.4/en/explain.html
- MySQL 8.4 Reference Manual — Range Optimization(`eq_range_index_dive_limit`, Skip Scan과 `Using index for skip scan`, `range_optimizer_max_mem_size`와 경고 3170, OR 230B·AND 125B 추정): https://dev.mysql.com/doc/refman/8.4/en/range-optimization.html
- MySQL 8.4 Reference Manual — Block Nested-Loop and Batched Key Access Joins(BKA 조건 `mrr=on, mrr_cost_based=off`, `batched_key_access=on`): https://dev.mysql.com/doc/refman/8.4/en/bnl-bka-optimization.html
- MySQL 8.4 Reference Manual — Switchable Optimizations(기본 `optimizer_switch` 값, `prefer_ordering_index`, `skip_scan`, `hash_join`, `hypergraph_optimizer=off`): https://dev.mysql.com/doc/refman/8.4/en/switchable-optimizations.html
- MySQL 8.4 Reference Manual — Optimizer Hints(`JOIN_ORDER`/`JOIN_PREFIX`/`JOIN_SUFFIX`, `SET_VAR`, `BNL`/`NO_BNL`): https://dev.mysql.com/doc/refman/8.4/en/optimizer-hints.html
- MySQL 8.4 Reference Manual — ANALYZE TABLE Statement(`UPDATE HISTOGRAM`, 버킷 1~1024·기본 100, `MANUAL`/`AUTO UPDATE`): https://dev.mysql.com/doc/refman/8.4/en/analyze-table.html
- MySQL 8.4 Reference Manual — Optimizer Statistics(`COLUMN_STATISTICS`, singleton/equi-height 구조): https://dev.mysql.com/doc/refman/8.4/en/optimizer-statistics.html
- MySQL 8.4 Reference Manual — Configuring Persistent Optimizer Statistics(`innodb_stats_persistent`, 10% 자동 재계산, 샘플 페이지 기본 20): https://dev.mysql.com/doc/refman/8.4/en/innodb-persistent-stats.html
- MySQL 8.4 Reference Manual — InnoDB Startup Options and System Variables(`innodb_stats_persistent_sample_pages=20`, `innodb_stats_transient_sample_pages=8`): https://dev.mysql.com/doc/refman/8.4/en/innodb-parameters.html
- MySQL 8.4 Reference Manual — Tracing the Optimizer(`optimizer_trace`, `OPTIMIZER_TRACE` 테이블, 포맷 변경 주의): https://dev.mysql.com/doc/refman/8.4/en/optimizer-tracing.html
- MySQL 8.0 Release Notes — Changes in MySQL 8.0.20(BNL을 해시 조인으로 전면 대체, EXPLAIN 표기 변경): https://dev.mysql.com/doc/relnotes/mysql/8.0/en/news-8-0-20.html
- MySQL Worklog WL#13377 — Add support for hash outer, anti and semi join(해시 세미·안티·아우터 조인과 빌드/프로브 입력): https://dev.mysql.com/worklog/task/?id=13377

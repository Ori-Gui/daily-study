# [2026-12-03] 깊은 페이지네이션 — OFFSET의 선형 비용과 커서(Keyset) 설계: MySQL 실행 계획·복합 인덱스 정합·정렬 키 중복과 동시 삽입 대비

> **한 줄 핵심 요약**: `LIMIT 20 OFFSET 100000`은 20건을 "가져오는" 게 아니라 100,020건을 **읽고 100,000건을 버리는** 쿼리이고, 정렬까지 인덱스로 해결되지 않으면 그 전에 전체 행 정렬(`Using filesort`)이 붙는다. 깊은 페이지의 지연을 offset과 분리하려면 정렬 키를 그대로 담은 복합 인덱스 `(board_id, deleted_at, created_at DESC, id DESC)`와 `WHERE (created_at < ? OR (created_at = ? AND id < ?))` 형태의 커서(Keyset) 페이지네이션이 필요하다. 대신 임의 페이지 점프·총 건수·"3/120 페이지" 표시를 포기하고, **정렬 키의 유일성(PK tie-breaker)** 과 **정렬 키가 바뀌는 데이터에서의 누락/중복**을 설계로 다뤄야 한다. MySQL에서는 `(created_at, id) < (?, ?)` 같은 row constructor 부등호가 인덱스를 온전히 쓰지 못하는 사례가 매뉴얼·버그 리포트에 명시돼 있어 전개식으로 써야 한다.

---

## 1. 개념 및 동작 원리

### 1.1 페이지네이션이 느려지는 지점은 정렬이 아니라 "버리는 행"이다

- 페이지네이션 쿼리는 `ORDER BY <정렬 키> LIMIT <size> OFFSET <offset>` 구조다. 실행 계획이 인덱스 순서를 그대로 쓸 수 있으면 DB는 인덱스를 앞에서부터 훑으며 `offset`건을 **읽고 버린 뒤** `size`건을 반환한다.
- 즉 스캔 행 수는 `offset + size`다. offset이 1만이면 10,020행, 100만이면 1,000,020행. 반환 행 수는 20건으로 같다. **네트워크로 나가는 양은 일정한데 DB가 읽는 양만 선형으로 늘어나는** 구조라, 애플리케이션 로그의 응답 시간만 봐서는 원인이 잘 드러나지 않는다.
- 인덱스가 정렬을 받쳐주지 못하면 순서가 뒤집힌다. DB는 조건에 맞는 **모든 행을 읽어 정렬한 뒤** 앞부분을 버린다. 깊은 페이지든 첫 페이지든 매번 같은 비용이 들고, 페이지를 넘길 때마다 그 비용을 반복한다.
- 그래서 "페이지네이션 최적화"는 두 개의 서로 다른 문제를 푸는 일이다.
  1. **정렬 비용**: `ORDER BY` 컬럼 순서·방향과 인덱스 컬럼 순서·방향을 일치시켜 filesort를 없앤다.
  2. **offset 비용**: 버릴 행을 읽지 않도록, "몇 번째 행" 대신 "마지막으로 본 키"를 조건으로 넘긴다(Keyset).

### 1.2 실행 계획에서 확인해야 하는 신호

| 신호 | 확인 방법 | 의미 |
| --- | --- | --- |
| `type` | `EXPLAIN` | `range`(원하는 구간만), `ref`(동등 조건), `index`(인덱스 풀 스캔), `ALL`(테이블 풀 스캔) |
| `key`, `key_len` | `EXPLAIN` | 실제 사용한 인덱스와 **몇 번째 컬럼까지** 범위 조건으로 썼는지. `key_len`이 짧으면 뒤 컬럼은 필터로만 쓰인다 |
| `Extra` | `EXPLAIN` | `Using filesort`(정렬 비용 발생), `Using temporary`(임시 테이블), `Using index`(커버링), `Backward index scan`(8.0 역방향 인덱스 스캔) |
| 실제 스캔 행 수 | `EXPLAIN ANALYZE`(8.0.18+) | 추정이 아닌 **실제 rows·실행 시간**. `EXPLAIN`의 `rows`는 추정치이고 LIMIT/OFFSET 반영 방식이 버전·플랜에 따라 달라 수치만으로 단정하지 않는다 |
| 인덱스에서 읽은 행 수 | `SHOW SESSION STATUS LIKE 'Handler_read%'` | `Handler_read_next`가 offset+size 근처면 "버리려고 읽은" 것이 확인된다 |

```sql
-- 파일 경로: docs/sql/pagination-explain.sql
FLUSH STATUS;

EXPLAIN ANALYZE
SELECT id, board_id, title, created_at
FROM post
WHERE board_id = 1
  AND deleted_at IS NULL
ORDER BY created_at DESC, id DESC
LIMIT 20 OFFSET 100000;

SHOW SESSION STATUS LIKE 'Handler_read%';
-- Handler_read_next : 인덱스 순서로 다음 행을 읽은 횟수 → offset+size 규모면 offset 스캔이 실재
-- Handler_read_key  : 키로 클러스터드 인덱스를 찾은 횟수 → 지연 조인으로 바꾸면 페이지 크기 수준으로 줄어든다
```

- 지연 조인(deferred join)으로 바꾼 뒤 `Handler_read_next`(보조 인덱스 스캔)는 그대로인데 `Handler_read_key`(실제 행 접근)만 줄어드는 모습이 관찰되면, "인덱스는 정상인데 행 접근이 낭비"였다는 뜻이다.
- 반대로 `Extra`에 `Using filesort`가 남아 있으면 offset 튜닝보다 **인덱스 정합**이 먼저다. 이 상태에서 커서를 도입하면 필터 조건만 늘고 정렬 비용은 그대로 남는다.

### 1.3 filesort가 붙으면 LIMIT이 구해주지 못한다

- `Using filesort`는 이름과 달리 항상 디스크를 쓰지는 않는다. 정렬 대상이 `sort_buffer_size`에 들어가면 메모리 정렬이고, 넘으면 청크 단위로 정렬해 임시 파일에 쓰고 다시 병합(merge pass)한다. 확인 지표는 `Sort_merge_passes`, `Created_tmp_disk_tables`, `Created_tmp_files`다.
- MySQL 8.0은 `ORDER BY ... LIMIT n`에서 정렬 버퍼가 부족하면 limit 크기만 유지하는 priority queue를 써서 메모리 사용을 줄인다. 하지만 **비교 대상은 여전히 전체 행**이다. "메모리는 작게, CPU는 전체"라서 깊은 페이지의 총비용은 줄지 않는다.
- 그래서 정렬 키에 인덱스를 맞추는 것이 1차 조건이다. 인덱스가 정렬을 보장하면 DB는 정렬을 하지 않고, 커서 조건이 있으면 버릴 행도 읽지 않는다. **인덱스 정합 + 커서**가 함께여야 offset이 사라진다.

### 1.4 커서(Keyset) 페이지네이션의 원리

- 발상은 단순하다. "몇 번째 행부터"가 아니라 "이 키보다 뒤"를 조건으로 준다. 정렬 결과에서 위치를 특정하는 데 필요한 것은 순번이 아니라 **정렬 키의 값**이기 때문이다.
- 단일 키로 정렬할 수 있으면 가장 단순하다. `id`가 단조 증가하고 최신순 정렬이 `id` 역순과 같다면 `WHERE id < :lastId ORDER BY id DESC LIMIT 21` 하나로 끝난다.
- 문제는 정렬 키가 시간이고 동시에 여러 행이 같은 시각을 가질 수 있을 때다. 이때는 **정렬 키 + 유일 키(PK)** 를 사전식(lexicographic)으로 비교해야 한다.

```text
정렬: created_at DESC, id DESC
커서 이후 조건: created_at < :t  OR  (created_at = :t AND id < :id)
```

- 이 조건이 인덱스 `(created_at, id)`의 **선두부터 범위**로 해석되면, DB는 인덱스에서 해당 지점을 바로 찾아 뒤로 `size`건만 읽는다. 앞쪽 행은 읽지 않는다. 즉 비용이 offset과 무관해진다.

#### MySQL의 row constructor 함정

- SQL 표준에는 행 단위 비교가 있다. `WHERE (created_at, id) < (:t, :id)`는 전개식과 의미가 같다. 그런데 **MySQL 옵티마이저가 이 형태를 똑같이 최적화하지는 않는다.**
MySQL 8.0/8.4 매뉴얼 "Row Constructor Expression Optimization"(10.2.1.22)은 PK가 `(c1, c2, c3)`인 테이블에서 두 조건의 플랜이 다르다는 예를 든다.

```sql
-- row constructor: c1까지만 인덱스 범위로 사용 (type: ref, key_len: 4)
WHERE c1 = 1 AND (c2, c3) > (1, 1);

-- 전개식: 세 컬럼 모두 인덱스 범위로 사용 (type: range, key_len: 12)
WHERE c1 = 1 AND (c2 > 1 OR ((c2 = 1) AND (c3 > 1)));
```

매뉴얼은 "row constructor를 `AND`/`OR` 식과 섞지 말고 하나만 쓰라"고 정리한다. 또한 MySQL 버그 #111952(8.0·8.4 계열)는 PK에 대한 row constructor **부등호** 비교가 풀 테이블 스캔으로 떨어지는 사례를 보고한다.
- 결론: **MySQL에서는 커서 조건을 전개식으로 쓴다.** `(a, b) < (?, ?)`는 읽기 좋지만 플랜이 흔들릴 수 있으므로, 쓰더라도 `EXPLAIN`의 `key_len`과 `type=range`를 확인해야 한다.
- DB를 바꾸면 다시 봐야 한다. PostgreSQL은 행 비교식에 대해 복합 B-tree 인덱스를 쓰는 플랜이 자연스럽게 나오고, 같은 SQL이 MySQL과 다르게 동작한다. **"커서 조건은 DB 옵티마이저에 종속된 구현"** 이라고 기억하는 편이 정확하다.

#### 정렬 방향과 인덱스 방향

- `ORDER BY created_at DESC, id DESC` + 인덱스 `(created_at, id)` → 인덱스를 뒤에서 앞으로 읽으면 된다(`Backward index scan`). filesort 없음.
- `ORDER BY created_at DESC, id ASC`처럼 **방향이 섞이면** 단순 역방향 스캔으로 해결되지 않는다. MySQL 8.0은 인덱스 정의에 `DESC`를 실제로 반영하므로 `(created_at DESC, id ASC)` 인덱스를 따로 만들면 정렬을 없앨 수 있다. 5.7에서는 `DESC` 키워드가 무시되므로 이 형태를 인덱스로 해결할 수 없다.
- 실무에서는 방향을 섞지 않는 것이 가장 싸다. "최신순"과 "오래된순"은 같은 인덱스의 정·역방향 스캔으로 모두 커버된다.

### 1.5 인덱스 정합: WHERE 상수 → 정렬 키 → tie-breaker

복합 인덱스는 **선두 컬럼부터** 조건으로 고정해야 뒤 컬럼이 범위로 쓰인다. 페이지네이션 인덱스의 일반형은 다음과 같다.

```text
(항상 동등(=)으로 고정되는 필터 컬럼들) → (정렬 키) → (PK)
```

| 조회 패턴 | 권장 인덱스 | 비고 |
| --- | --- | --- |
| 전체 최신순 | `(created_at DESC, id DESC)` | 가장 단순한 형태 |
| 게시판별 최신순 | `(board_id, created_at DESC, id DESC)` | `board_id = ?`가 선두 동등 조건 |
| 삭제 제외 + 게시판별 | `(board_id, deleted_at, created_at DESC, id DESC)` | MySQL은 **부분 인덱스가 없다**. `deleted_at IS NULL`도 인덱스 선두에 두어야 커버링·범위가 된다 |
| 카테고리 + 최신순 | `(category_id, created_at DESC, id DESC)` | 필터 조합마다 인덱스가 필요하다 |
| 인기순(좋아요 수) | `(like_count DESC, id DESC)` | 정렬 키가 자주 갱신되면 커서가 흔들린다(2.6) |
| 아이디 역순(단조 증가) | PK `(id)` | 가장 빠르고 단순. `created_at`과 순서가 어긋날 수 있음 |

- `WHERE deleted_at IS NULL`만 있고 인덱스에 `deleted_at`이 없으면, 인덱스 스캔으로 후보를 훑은 뒤 테이블에서 삭제 여부를 확인하는 rows_examined 증가가 생긴다. 커서로 바꿔도 이 낭비는 사라지지 않는다.
- 정렬 키가 `NULL` 허용이면 커서 비교가 미묘해진다. Spring Data의 Keyset 지원도 "정렬 키는 non-nullable이어야 한다"는 제약을 문서에 명시한다. `created_at`은 `NOT NULL`로 두는 것이 안전하다.

### 1.6 커서가 포기하는 것

커서 페이지네이션은 공짜가 아니다. 다음은 **구조적으로 불가능하거나 비싸진다.**

- **임의 페이지 점프**: "37페이지로"를 지원할 수 없다. 이전 페이지들을 순서대로 지나온 커서가 있어야 한다. 페이지 번호 UI만 필요하면 offset을 남겨야 한다.
- **총 페이지 수·현재 위치 표시**: `3 / 120`은 총 건수가 있어야 한다. 커서 응답에는 총 건수가 없다(2.7에서 별도 설계).
- **뒤로 가기**: "이전 페이지"는 브라우저 히스토리처럼 클라이언트가 커서 스택을 들고 있어야 한다. 서버는 뒤로 가는 커서를 만들 수 없다.
- **정렬 키 불변성**: 정렬 키가 갱신되면(좋아요 수, 조회수, 수정 시각) 항목이 페이지 사이를 이동하며 중복·누락이 생긴다.
- **총 건수 기반 UI와의 결합**: "마지막 페이지" 링크, 특정 페이지로 이동하는 검색 결과 UI와 잘 맞지 않는다.

### 1.7 OFFSET vs 커서 비교

| 항목 | OFFSET | 커서(Keyset) |
| --- | --- | --- |
| 깊은 페이지 지연 | offset에 비례해 증가 | 마지막 위치와 무관하게 거의 일정(인덱스 정합 시) |
| 스캔 행 수 | `offset + size` | 대략 `size`(+ 필터 선택도만큼) |
| 임의 페이지 점프 | 가능 | 불가 |
| 총 건수 | `COUNT(*)` 필요 | 불필요(별도 API로 분리 가능) |
| 동시 삽입 시 | 앞쪽 삽입 → 다음 페이지에서 **중복 노출** | 영향 없음 |
| 동시 삭제 시 | **건너뛰는 행** 발생 | 영향 없음(마지막 키 이후부터 계속) |
| 정렬 키 갱신 | 페이지 사이 이동으로 중복·누락 | 동일한 문제(1.6) |
| 구현 난이도 | 낮음 (`Pageable` 그대로) | 중간(커서 인코딩·검증·인덱스 설계) |
| 캐시 적합성 | 페이지 단위 캐시 쉬움 | 첫 페이지만 캐시 효과 큼 |
| 어울리는 UI | 페이지 번호, 검색 결과, 관리자 목록 | 무한 스크롤, 피드, "더 보기", 배치 청크 |

- 판단 기준은 하나다. **사용자가 "몇 번째 페이지"를 요구하는가.** 요구하지 않으면 커서가 거의 항상 낫고, 요구하면 offset을 유지하되 깊은 페이지 제한(예: 최대 100페이지)이나 지연 조인·총 건수 캐시로 비용을 눌러야 한다.

---

## 2. 실무 적용 및 주의사항 (Edge Cases)

### 2.1 스키마와 인덱스

```sql
-- 파일 경로: docs/sql/pagination-schema.sql
CREATE TABLE post (
    id         BIGINT       NOT NULL AUTO_INCREMENT,
    board_id   BIGINT       NOT NULL,
    title      VARCHAR(200) NOT NULL,
    created_at DATETIME(6)  NOT NULL,          -- 마이크로초까지. 초 단위면 같은 값이 대량으로 생긴다
    deleted_at DATETIME(6)  NULL,
    PRIMARY KEY (id),
    KEY idx_post_board_alive_created (board_id, deleted_at, created_at DESC, id DESC)
) ENGINE = InnoDB;
```

- `created_at`은 `DATETIME(6)`을 쓴다. `DATETIME`(초 단위)이면 배치 삽입에서 같은 값이 수천 건 생기고, tie-breaker가 없을 때 순서가 비결정적이 된다.
- 인덱스 이름에 컬럼 순서를 드러내 두면, 나중에 다른 정렬이 추가될 때 "이 인덱스로는 안 된다"를 리뷰에서 바로 판단할 수 있다.
- 인덱스를 추가할 때는 쓰기 비용도 같이 본다. 게시글이 초당 수백 건 들어오는 테이블에 정렬 조합 4개를 인덱스로 만들면 INSERT·UPDATE가 느려진다. 실제로 쓰는 정렬만 인덱스로 만든다.

### 2.2 OFFSET 페이지: 지연 조인으로 행 접근만 줄이기

```sql
-- 파일 경로: docs/sql/pagination-offset.sql

-- (1) 그대로: offset 구간에서 인덱스 스캔 + 행 접근이 함께 발생
SELECT id, board_id, title, created_at
FROM post
WHERE board_id = 1
  AND deleted_at IS NULL
ORDER BY created_at DESC, id DESC
LIMIT 20 OFFSET 100000;

-- (2) 지연 조인: offset 구간은 커버링 인덱스에서만 훑고, 실제 행은 20건만 조인
SELECT p.id, p.board_id, p.title, p.created_at
FROM (
    SELECT id
    FROM post
    WHERE board_id = 1
      AND deleted_at IS NULL
    ORDER BY created_at DESC, id DESC
    LIMIT 20 OFFSET 100000
) d
JOIN post p ON p.id = d.id
ORDER BY p.created_at DESC, p.id DESC;
```

- (2)의 내부 서브쿼리는 `SELECT id`만 하므로 `(board_id, deleted_at, created_at, id)` 인덱스만으로 처리된다(커버링). 외부 조인은 20건에 대해서만 일어난다.
- **한계**: offset 스캔 자체는 남는다. offset이 100만이면 여전히 인덱스 100만 행을 읽는다. 인덱스 페이지를 읽는 비용은 테이블 행 접근보다 싸지만 0이 아니다. 지연 조인은 "증상 완화"이고, 근본 해결은 커서다.
- 주의: 외부 쿼리에 `ORDER BY`를 다시 적지 않으면 조인 순서에 따라 결과 순서가 달라질 수 있다.

### 2.3 커서 페이지 쿼리

```sql
-- 파일 경로: docs/sql/pagination-keyset.sql

-- 첫 페이지: 커서 없음
SELECT id, board_id, title, created_at
FROM post
WHERE board_id = 1
  AND deleted_at IS NULL
ORDER BY created_at DESC, id DESC
LIMIT 21;                       -- size + 1

-- 다음 페이지: 마지막으로 본 (created_at, id) 이후
SELECT id, board_id, title, created_at
FROM post
WHERE board_id = 1
  AND deleted_at IS NULL
  AND (created_at < '2026-12-03T09:41:02.123456'
       OR (created_at = '2026-12-03T09:41:02.123456' AND id < 98213))
ORDER BY created_at DESC, id DESC
LIMIT 21;
```

- `LIMIT 21`은 `size + 1`이다. 21건이 오면 `hasNext = true`, 20건만 오면 마지막 페이지다. 별도 `COUNT(*)` 없이 "더 있음"을 알 수 있는 것이 커서 페이지네이션의 실무적 장점이다.
- `created_at` 문자열은 **마이크로초까지** 그대로 넘긴다. 초 단위로 잘라 넘기면 같은 초에 여러 건이 있을 때 1.6의 중복/누락 문제가 바로 발생한다.
- `EXPLAIN`에서 `type=range`, `key=idx_post_board_alive_created`, `Extra`에 `Backward index scan`(또는 `Using index condition`)이 보이는지 확인한다. `Using filesort`가 보이면 인덱스 컬럼 순서가 쿼리와 어긋난 것이다.

### 2.4 JPA 구현: `Page` 대신 `Slice`, 커서는 QueryDSL로

Spring Data JPA에서 반환 타입이 `Page`면 count 쿼리가 함께 실행되고, `Slice`면 실행되지 않는다. 커서 페이지네이션은 총 건수를 모르므로 `Slice` 또는 직접 구현이 맞다.

```java
// 파일 경로: src/main/java/com/example/study/post/PostCursor.java
package com.example.study.post;

import java.time.LocalDateTime;

/**
 * 커서 페이지네이션의 위치 값.
 * 정렬 키(createdAt)와 유일 키(id)를 함께 가진다.
 */
public record PostCursor(LocalDateTime createdAt, long id) {
}
```

```java
// 파일 경로: src/main/java/com/example/study/post/PostRepositoryCustom.java
package com.example.study.post;

import java.util.List;

public interface PostRepositoryCustom {

    /** size + 1건을 조회해 hasNext 판정에 사용한다. */
    List<Post> findPage(long boardId, PostCursor cursor, int sizePlusOne);
}
```

```java
// 파일 경로: src/main/java/com/example/study/post/PostRepositoryCustomImpl.java
package com.example.study.post;

import com.querydsl.core.types.dsl.BooleanExpression;
import com.querydsl.jpa.impl.JPAQueryFactory;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Repository;

import java.util.List;

import static com.example.study.post.QPost.post;

@Repository
@RequiredArgsConstructor
public class PostRepositoryCustomImpl implements PostRepositoryCustom {

    private final JPAQueryFactory queryFactory;

    @Override
    public List<Post> findPage(long boardId, PostCursor cursor, int sizePlusOne) {
        return queryFactory
                .selectFrom(post)
                .where(
                        post.boardId.eq(boardId),
                        post.deletedAt.isNull(),
                        after(cursor)          // 첫 페이지면 null → 조건 없음
                )
                .orderBy(post.createdAt.desc(), post.id.desc())
                .limit(sizePlusOne)
                .fetch();
    }

    /**
     * (created_at < t) OR (created_at = t AND id < lastId)
     * row constructor 대신 전개식을 써서 MySQL이 복합 인덱스 범위를 온전히 쓰게 한다.
     */
    private BooleanExpression after(PostCursor cursor) {
        if (cursor == null) {
            return null;
        }
        return post.createdAt.lt(cursor.createdAt())
                .or(post.createdAt.eq(cursor.createdAt())
                        .and(post.id.lt(cursor.id())));
    }
}
```

```java
// 파일 경로: src/main/java/com/example/study/post/CursorCodec.java
package com.example.study.post;

import org.springframework.stereotype.Component;

import java.nio.charset.StandardCharsets;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;
import java.util.Base64;

/**
 * 커서를 클라이언트에 노출 가능한 불투명 토큰으로 변환한다.
 * - URL-safe Base64, 패딩 제거
 * - 값은 (createdAt|id) 두 개뿐이라 서명은 두지 않고, 파싱 실패 시 400으로 변환한다.
 */
@Component
public class CursorCodec {

    private static final DateTimeFormatter FORMATTER = DateTimeFormatter.ISO_LOCAL_DATE_TIME;
    private static final String SEPARATOR = "|";

    public String encode(Post post) {
        String raw = post.getCreatedAt().format(FORMATTER) + SEPARATOR + post.getId();
        return Base64.getUrlEncoder().withoutPadding()
                .encodeToString(raw.getBytes(StandardCharsets.UTF_8));
    }

    public PostCursor decode(String token) {
        if (token == null || token.isBlank()) {
            return null;                       // 첫 페이지
        }
        try {
            String raw = new String(Base64.getUrlDecoder().decode(token), StandardCharsets.UTF_8);
            String[] parts = raw.split("\\" + SEPARATOR, 2);
            return new PostCursor(
                    LocalDateTime.parse(parts[0], FORMATTER),
                    Long.parseLong(parts[1])
            );
        } catch (RuntimeException e) {         // 잘못된 Base64·날짜·숫자
            throw new IllegalArgumentException("유효하지 않은 커서입니다.", e);
        }
    }
}
```

```java
// 파일 경로: src/main/java/com/example/study/post/PostPageResponse.java
package com.example.study.post;

import java.util.List;

public record PostPageResponse(List<Item> items, String nextCursor, boolean hasNext) {

    public record Item(long id, String title, String createdAt) {
    }

    public static PostPageResponse of(List<Post> posts, String nextCursor, boolean hasNext) {
        List<Item> items = posts.stream()
                .map(p -> new Item(p.getId(), p.getTitle(), p.getCreatedAt().toString()))
                .toList();
        return new PostPageResponse(items, nextCursor, hasNext);
    }
}
```

```java
// 파일 경로: src/main/java/com/example/study/post/PostService.java
package com.example.study.post;

import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;

@Service
@RequiredArgsConstructor
@Transactional(readOnly = true)
public class PostService {

    private static final int DEFAULT_SIZE = 20;
    private static final int MAX_SIZE = 100;

    private final PostRepositoryCustom postRepository;
    private final CursorCodec cursorCodec;

    public PostPageResponse getPosts(long boardId, String cursorToken, Integer requestedSize) {
        int size = normalizeSize(requestedSize);
        PostCursor cursor = cursorCodec.decode(cursorToken);

        List<Post> rows = postRepository.findPage(boardId, cursor, size + 1);
        boolean hasNext = rows.size() > size;
        List<Post> page = hasNext ? rows.subList(0, size) : rows;

        // nextCursor는 "이번 페이지의 마지막 항목"에서 만든다. size+1번째(버린 항목)가 아니다.
        String nextCursor = hasNext
                ? cursorCodec.encode(page.get(page.size() - 1))
                : null;

        return PostPageResponse.of(page, nextCursor, hasNext);
    }

    private int normalizeSize(Integer requestedSize) {
        if (requestedSize == null) {
            return DEFAULT_SIZE;
        }
        return Math.min(Math.max(requestedSize, 1), MAX_SIZE);   // 0·음수·과대값 방어
    }
}
```

- `nextCursor`를 `size+1`번째 행에서 만들면 **한 행을 건너뛰게** 된다. 실수하기 쉬운 지점이다.
- `size` 상한이 없으면 클라이언트가 `size=100000`으로 요청해 한 번에 큰 결과를 받아갈 수 있다. 1 이상 100 이하로 제한한다.
- 잘못된 커서는 500이 아니라 400으로 응답한다. `IllegalArgumentException`을 `@RestControllerAdvice`에서 매핑한다.

#### Spring Data의 Keyset 스크롤을 쓸 수도 있다

- Spring Data Commons 3.1(Spring Boot 3.1)부터 `ScrollPosition`·`KeysetScrollPosition`과 `Window<T>`가 들어왔다. `Window<User> findFirst10ByLastnameOrderByFirstname(String lastname, KeysetScrollPosition position)`처럼 선언하면 프레임워크가 정렬 키 + PK로 `WHERE`를 재작성하고 `limit + 1` 조회를 만든다.
- 장점은 보일러플레이트 제거, 단점은 **동적 필터 조합이 많은 목록 API에서는 쿼리 파생이 복잡해진다**는 점이다. 게시판·카테고리·검색어·기간 필터가 붙는 화면이라면 QueryDSL로 직접 쓰는 편이 읽기 쉽다.
- 문서에 명시된 제약: 정렬 키는 nullable이면 안 되고, keyset 추출을 위해 **정렬에 쓴 프로퍼티가 결과에 반드시 포함**되어야 한다(DTO projection에서 빠지면 실패).

### 2.5 동시성: 삽입·삭제·갱신이 페이지 경계를 흔든다

| 상황 | OFFSET | 커서 |
| --- | --- | --- |
| 첫 페이지를 본 뒤 **새 글이 맨 앞에 등록** | 다음 페이지가 한 칸 밀려 **같은 글이 다시 보인다** | 영향 없음 |
| 첫 페이지를 본 뒤 **과거 글이 뒤늦게 등록** | 마지막 페이지 이후라 이번 스크롤에서는 안 보인다 | 마지막 키 이후면 보인다 |
| 목록 중간의 글 **삭제** | 다음 페이지에서 **한 건을 건너뛴다** | 영향 없음(마지막 키 이후 계속) |
| 마지막으로 본 글 자체가 **삭제** | 무관 | 그 키 이후를 읽으므로 정상 진행 |
| 정렬 키(좋아요 수) **갱신** | 페이지 사이 이동 → 중복·누락 | **동일하게 발생** |
| 같은 시각 값 **다수** | 정렬이 비결정적 → 중복·누락 | PK tie-breaker가 있으면 안정 |
| 같은 커서를 **재요청** | 페이지 내용이 바뀔 수 있음 | 같은 결과(읽기 멱등) |

- 커서가 해결하는 것은 **"앞에서 삽입/삭제되어 순번이 밀리는 문제"** 다. 정렬 키 자체가 바뀌는 문제는 커서로도 해결되지 않는다.
- 무한 스크롤에서 사용자가 아래로 내려가는 동안 새 글이 계속 올라오는 피드라면, 커서는 "내가 본 지점 이후"를 계속 이어가므로 중복이 생기지 않는다. 이 동작이 피드 UI에 자연스러운 이유다.
- 반대로 "최신 글이 위에 즉시 보여야" 하는 화면은 첫 페이지를 주기적으로 다시 받아 최상단에 병합하고, 병합 시 `id` 기준으로 중복을 제거한다.

### 2.6 정렬 키가 자주 바뀌는 경우(인기순·조회수순)

- `like_count DESC, id DESC` 커서는 좋아요가 늘어난 글의 순위가 바뀌면서 페이지 경계에서 중복·누락을 만든다. 트래픽이 몰리는 인기순 목록에서 흔한 문제다.
- 선택지는 세 가지다.
  1. **스냅샷 고정**: `WHERE like_count <= :asOfLikeCount` 같은 상한을 함께 넘겨, 스크롤 시작 시점의 순위표를 유지한다. 값 갱신은 다음 스크롤부터 반영.
  2. **Redis ZSET 랭킹**: 정렬 자체를 Redis에 맡긴다. `ZREVRANGEBYSCORE ranking <max> <min> LIMIT 0 20`에서 max를 `(`로 열어 직전 score를 제외하는 형태로 다음 페이지를 이어간다(예: `ZREVRANGEBYSCORE ranking (1000 -inf LIMIT 0 20`). 원본 테이블 정렬보다 빠르고, 순위 변동은 ZSET이 흡수한다.
  3. **주기적 집계 테이블**: 5분 단위로 순위를 확정해 별도 테이블에 적재하고, 그 테이블을 `(rank)`로 페이지네이션한다. "실시간성"을 포기하는 대신 정합과 성능이 단순해진다.
- 실무 판단: **좋아요·조회수·평점처럼 자주 바뀌는 값으로 정렬하는 목록은 "정확한 페이지 경계"를 보장하지 않는다**고 먼저 선언하고, 제품 요구가 허용하는 수준(스냅샷·집계 주기)을 정하는 편이 안전하다.

### 2.7 총 건수는 페이지 응답에서 분리한다

- InnoDB는 테이블의 행 수를 내부 카운터로 유지하지 않는다. `SELECT COUNT(*)`는 **가장 작은 보조 인덱스를 처음부터 끝까지 읽는** 풀 스캔이다. `WHERE` 조건이 붙으면 그 인덱스 범위를 스캔한다.
- 목록 API마다 `COUNT(*)`를 붙이면 페이지 조회보다 count가 더 비싼 경우가 흔하다. 특히 필터가 많은 검색 목록에서 그렇다.
- 실무 패턴:
  - **정확한 총 건수가 필요 없으면** 응답에서 빼고 `hasNext`만 준다(무한 스크롤).
  - **"10,000+" 정도면 충분하면** 상한 카운트를 쓴다(아래 SQL).
  - **근사치로 충분하면** 옵티마이저 통계를 쓴다. `information_schema.TABLES.TABLE_ROWS`는 InnoDB에서 **근사값**이고 `ANALYZE TABLE` 이후 갱신되므로 정확한 값으로 쓰면 안 된다.
  - **정확한 값이 자주 필요하면** Redis 카운터나 집계 테이블로 분리하고, 증분 갱신 + 주기 재계산으로 드리프트를 보정한다.

```sql
-- 파일 경로: docs/sql/pagination-count.sql
-- 10,000건까지만 세고 멈춘다(그 이상은 '10000+'로 표시)
SELECT COUNT(*) AS counted
FROM (
    SELECT 1
    FROM post
    WHERE board_id = 1
      AND deleted_at IS NULL
    LIMIT 10001
) t;
```

- 총 건수와 페이지 데이터는 서로 다른 시점에 읽히므로, 삽입이 많은 시간대에는 "총 1,234건인데 다음 페이지가 없음" 같은 불일치가 생길 수 있다. UI에서 이를 오류로 취급하지 않도록 한다.

### 2.8 API 계약에서 정해야 할 것

- **커서에 정렬·필터 정보를 묶는다.** 커서는 `created_at|id`만 담고 있는데 클라이언트가 `sort=likeCount`로 바꿔 보내면, 서버는 엉뚱한 위치에서 목록을 이어간다. 토큰에 정렬 키 종류·방향·필터 해시를 함께 넣고, 요청 파라미터와 불일치하면 400으로 거절한다.
- **커서를 노출 가능한 값으로 취급한다.** Base64url은 암호화가 아니다. 사용자에게 보여주면 안 되는 정보(이메일, 내부 PK 노출이 민감한 경우)를 담지 않는다.
- **페이지 크기 상한**을 둔다. `size`가 없으면 기본값, 초과하면 상한으로 클램프한다(400으로 거절할지 클램프할지는 팀 규칙).
- **빈 결과와 마지막 페이지를 구분한다.** `items=[]`, `hasNext=false`, `nextCursor=null`이면 끝. `hasNext=true`인데 `nextCursor=null`인 응답은 계약 위반이다.
- **커서는 읽기 멱등**이다. 같은 커서를 두 번 보내면 같은 페이지가 나와야 한다(그 사이 데이터가 바뀌지 않았다면). 클라이언트 재시도에 안전하다.

### 2.9 다른 DB에서의 표기

| DB | 페이지네이션 문법 | 커서 관련 주의 |
| --- | --- | --- |
| MySQL | `LIMIT size OFFSET offset` | row constructor 부등호의 인덱스 사용 제약(1.4) |
| PostgreSQL | `LIMIT size OFFSET offset` | 행 비교식에 복합 인덱스를 쓰는 플랜이 일반적이지만 `EXPLAIN` 확인은 필수 |
| Oracle 12c+ | `OFFSET n ROWS FETCH NEXT m ROWS ONLY` | `ORDER BY` 필수, 실행 계획에 `WINDOW NOSORT` 여부 확인 |
| SQL Server | `ORDER BY ... OFFSET n ROWS FETCH NEXT m ROWS ONLY` | `ORDER BY` 필수. 인덱스 순서와 일치해야 sort 연산자 제거 |
| MongoDB | `skip(n).limit(m)` | skip도 n건을 건너뛰는 비용. `_id >` 범위 쿼리가 Keyset에 해당 |

- 원리는 DB와 무관하게 같다. **정렬을 인덱스로 보장하고, 위치를 키 값으로 넘긴다.**

### 2.10 재현과 측정

```sql
-- 파일 경로: docs/sql/pagination-benchmark.sql
-- 100만 건 더미 생성 (세션 한정으로 재귀 깊이 상향)
SET SESSION cte_max_recursion_depth = 1000000;

INSERT INTO post (board_id, title, created_at)
WITH RECURSIVE seq (n) AS (
    SELECT 1
    UNION ALL
    SELECT n + 1 FROM seq WHERE n < 1000000
)
SELECT 1, CONCAT('title-', n), TIMESTAMPADD(SECOND, -n, '2026-12-03 00:00:00')
FROM seq;
```

- 측정은 다음 순서로 한다.
  1. `EXPLAIN ANALYZE`로 offset 0 / 1만 / 100만의 actual rows·actual time을 비교한다.
  2. `Handler_read_next`로 "버린 행"이 실제로 읽혔는지 확인한다.
  3. 같은 조건에서 커서 쿼리로 바꿔 actual rows가 페이지 크기 수준으로 떨어지는지 확인한다.
  4. 결과가 기대와 다르면 `SHOW INDEX FROM post`로 실제 인덱스 컬럼 순서·방향을 먼저 확인한다(인덱스가 의도와 다르게 만들어져 있는 경우가 흔하다).
- 주의: 로컬 단일 인스턴스 측정값을 운영 성능으로 일반화하지 않는다. 버퍼 풀 크기, 데이터 분포, 동시 부하에 따라 절대값은 크게 달라진다. **확인해야 할 것은 "offset에 비례해 스캔 행이 늘어나는가, 커서에서 일정한가"라는 형태**다.

### 2.11 자주 하는 실수 정리

- `nextCursor`를 `size+1`번째 행에서 만든다 → 한 건 누락.
- `created_at`을 초 단위로 잘라 커서에 담는다 → 같은 초 구간에서 중복·누락.
- tie-breaker 없이 `created_at`만으로 커서를 만든다 → 같은 시각 다수일 때 무한 루프.
- `ORDER BY`에 `id DESC`를 넣었는데 인덱스는 `(created_at)`만 → filesort.
- 인덱스를 `(id, created_at)` 순서로 만든다 → `WHERE created_at < ?` 범위를 못 쓰고 정렬도 못 맞춘다.
- `deleted_at IS NULL` 조건을 인덱스 선두에 두지 않는다 → 커서로 바꿔도 rows_examined가 줄지 않는다.
- 커서를 URL에 그대로 넣으면서 `+`, `/`, `=`가 섞인 Base64를 쓴다 → 쿼리 파라미터에서 깨진다(Base64url + 패딩 제거).
- `size` 상한이 없어 한 요청에 수만 건을 내려준다.
- 총 건수를 매 요청 `COUNT(*)`로 계산한다.

---

## 3. 기술 면접 / 실전 예상 질문 & 답변 팁

- **Q. `LIMIT 20 OFFSET 100000`이 느린 이유를 설명해 보세요.**
  - **A.** 반환은 20건이지만 DB는 정렬 순서대로 앞의 100,000건을 읽고 버린 뒤 20건을 반환한다. 인덱스가 정렬을 보장하면 인덱스 100,020행 스캔, 아니면 전체 행 정렬(filesort)까지 붙는다. 반환량은 일정한데 스캔량만 선형으로 늘어나는 구조라 응답 시간이 offset에 비례한다. `EXPLAIN ANALYZE`의 actual rows와 `Handler_read_next`로 확인할 수 있다.

- **Q. 어떻게 개선하나요? 두 가지 이상 말해 보세요.**
  - **A.** 첫째, 정렬 키를 그대로 담은 복합 인덱스로 filesort를 없앤다. 둘째, 지연 조인으로 offset 구간은 커버링 인덱스에서만 훑고 실제 행 접근을 페이지 크기만큼 줄인다. 셋째, 근본적으로는 커서(Keyset) 페이지네이션으로 offset을 제거한다. 지연 조인은 여전히 offset만큼 인덱스를 읽으므로 완화책이고, 커서가 해결책이다.

- **Q. 커서 페이지네이션의 단점은?**
  - **A.** 임의 페이지 점프와 총 페이지 수 표시가 불가능하고, 총 건수를 알려면 별도 count가 필요하다. 뒤로 가기는 클라이언트가 커서 스택을 들고 있어야 한다. 또 정렬 키가 갱신되는 데이터(좋아요순)에서는 페이지 경계가 흔들린다. 그래서 무한 스크롤·피드에는 커서, 페이지 번호가 필요한 관리자 목록·검색 결과에는 offset을 쓰는 식으로 화면 특성에 맞춰 선택한다.

- **Q. 정렬 키가 중복되면(같은 시각의 글이 여러 개) 어떻게 되나요?**
  - **A.** 정렬 순서가 비결정적이 되어 페이지 경계에서 같은 행이 다시 나오거나 빠진다. 정렬 키 뒤에 PK를 붙여 `(created_at, id)` 사전식 비교를 하고, 인덱스도 같은 순서로 만든다. 시간 컬럼은 마이크로초 정밀도(`DATETIME(6)`)를 쓰고 커서에도 그 정밀도로 담는다.

- **Q. MySQL에서 `(created_at, id) < (?, ?)`로 쓰면 되나요?**
  - **A.** 의미는 같지만 옵티마이저가 인덱스를 온전히 쓰지 못할 수 있다. MySQL 매뉴얼은 row constructor와 `AND`/`OR`를 섞지 말라고 하고, `(c2, c3) > (1, 1)` 형태가 인덱스 선두 컬럼만 쓰는(`key_len`이 첫 컬럼 크기) 예를 보여준다. 동등한 전개식 `created_at < ? OR (created_at = ? AND id < ?)`로 쓰면 `type=range`에 전체 `key_len`을 쓰는 플랜이 나온다. 실제로는 항상 `EXPLAIN`으로 확인한다.

- **Q. 커서 페이지네이션에서 새 글이 등록되면 중복이 생기나요?**
  - **A.** 생기지 않는다. 커서는 "마지막으로 본 키 이후"를 요청하므로 앞쪽 삽입은 결과에 영향을 주지 않는다. 반면 offset은 앞쪽 삽입만큼 순번이 밀려 다음 페이지에 이전 페이지의 마지막 글이 다시 나온다. 대신 과거 시각으로 뒤늦게 등록된 글은 커서에서는 다음 페이지에 나타나고 offset에서는 마지막 페이지 이후로 밀린다는 차이가 있다.

- **Q. 좋아요 수 같은 값으로 정렬한 목록은 어떻게 페이지네이션하나요?**
  - **A.** 정렬 키가 계속 바뀌므로 어떤 방식도 완벽한 경계를 보장하지 않는다. 스크롤 시작 시점의 값을 상한으로 고정하거나, Redis ZSET으로 순위를 관리하거나, 주기적 집계 테이블로 순위를 확정한다. 제품 요구의 실시간성 수준에 맞춰 선택하고, "페이지 경계가 정확하지 않을 수 있다"를 먼저 합의하는 편이 실무적이다.

- **Q. InnoDB에서 `COUNT(*)`가 느린 이유는?**
  - **A.** InnoDB는 행 수를 내부 카운터로 유지하지 않아 매번 인덱스를 스캔해 세야 한다(가장 작은 보조 인덱스 사용). MVCC 때문에 트랜잭션 시점마다 보이는 행이 달라 정확한 상수를 둘 수 없는 구조적 이유도 있다. 그래서 총 건수는 캐시·집계 테이블·상한 카운트로 분리하고, 무한 스크롤에서는 아예 세지 않고 `hasNext`만 준다.

- **Q. `Page`와 `Slice`의 차이는?**
  - **A.** Spring Data JPA에서 `Page`는 전체 건수와 총 페이지 수를 담기 위해 count 쿼리를 추가 실행하고, `Slice`는 다음 페이지 존재 여부만 알면 되므로 count 쿼리를 실행하지 않는다. 커서 페이지네이션은 `size+1` 조회로 `hasNext`를 판단하므로 `Slice` 또는 직접 구현이 맞다.

- **Q. 인덱스 컬럼 순서는 어떻게 정하나요?**
  - **A.** 등호로 고정되는 필터 컬럼을 선두에, 그다음 정렬 키를 쿼리의 정렬 순서·방향대로, 마지막에 PK를 둔다. 예: 게시판별 최신순이면 `(board_id, deleted_at, created_at DESC, id DESC)`. 등호 조건 뒤에 오는 컬럼만 범위로 쓸 수 있다는 규칙 때문에 순서가 바뀌면 인덱스가 절반만 동작한다. `EXPLAIN`의 `key_len`으로 몇 컬럼까지 쓰였는지 확인한다.

- **Q. 커서 페이지네이션도 느려질 수 있나요?**
  - **A.** 느려질 수 있다. 정렬을 인덱스가 받쳐주지 못하면 여전히 filesort가 붙고, 정렬 키가 아닌 컬럼으로 필터링하면 페이지가 뒤로 갈수록 스캔량이 늘어난다. 또 인덱스 뒤쪽 페이지는 버퍼 풀에 없어 디스크 I/O가 발생할 수 있다. 커서는 "offset만큼 버리는 비용"을 없애는 기법이지, 인덱스 설계와 선택도를 대신해 주지 않는다.

- **Q. 실무에서 페이징 방식을 어떻게 결정하나요?**
  - **A.** 화면이 "몇 번째 페이지"를 요구하는지로 먼저 나눈다. 무한 스크롤·피드·더 보기는 커서, 페이지 번호·총 건수가 필요한 목록은 offset을 쓰되 깊은 페이지 상한과 count 캐시를 둔다. 그리고 목록 API는 대부분 정렬 조합이 몇 개로 고정되므로, 실제 사용하는 정렬마다 인덱스를 하나씩 만들고 `EXPLAIN`으로 검증하는 것이 가장 확실하다.

- **Q. 커서를 클라이언트에 어떻게 전달하나요?**
  - **A.** 정렬 키와 PK를 URL-safe Base64로 감싼 불투명 토큰으로 전달한다. 토큰에 정렬·필터 정보를 함께 넣어 요청 파라미터와 불일치하면 400으로 거절하고, 파싱 실패도 400으로 처리한다. 값 자체는 비밀이 아니므로 암호화는 하지 않지만, 민감 정보는 담지 않는다.

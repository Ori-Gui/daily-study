# [2026-12-01] 교착상태(Deadlock) — 4대 필요조건과 자원 할당 그래프, 은행원 알고리즘 안전 순서 계산, InnoDB·JVM 실무 탐지와 재시도 설계

> **한 줄 핵심 요약**: 교착상태는 "프로세스 집합이 서로가 가진 자원을 기다리며 아무도 진행하지 못하는 상태"이고, 발생에는 **상호배제·점유대기·비선점·순환대기** 네 조건이 **동시에** 성립해야 합니다(필요조건이며 충분조건은 아닙니다 — 실제 대기 사이클이 형성되지 않으면 교착이 아닙니다). 처리 전략은 **예방(조건을 구조적으로 부정)·회피(은행원 알고리즘, 안전 상태 유지)·탐지 후 회복(사이클/타임아웃)·무시** 네 가지로 나뉘고, 공기업 전산직·정보처리기사에서는 **자원 할당 그래프 판독과 은행원 알고리즘 안전 순서 계산**으로, 실무에서는 **InnoDB의 `1213 Deadlock` 자동 탐지·victim 롤백과 `SHOW ENGINE INNODB STATUS`, JVM `jstack`의 monitor 교착**으로 같은 개념이 등장합니다. 실무에서 살아남는 한 줄은 "**교착은 없애는 것이 아니라 짧게 만들고, 재시도 가능한 실패로 다루고, 락 획득 순서를 코드로 강제한다**"입니다.

---

## 1. 개념 및 동작 원리

### 1.1 교착상태의 정의 — "진행 불가능한 대기 관계"

정확한 정의는 이렇습니다. 프로세스 집합 `{P0, P1, …, Pn}`에서 **각 프로세스가 그 집합의 다른 프로세스만이 해제할 수 있는 사건(자원 해제)을 기다리고 있을 때**, 그 집합은 교착상태입니다. 핵심은 "기다린다"가 아니라 **"기다리는 대상이 그 집합 안에 갇혀 있다"** 는 점입니다.

같이 나오는 세 개념을 구분해 두면 시험에서도 실무에서도 헷갈리지 않습니다.

| 상태 | 정의 | 프로세스는 진행 중인가 | 전형적 원인 | 실무 예 |
| --- | --- | --- | --- | --- |
| **교착상태(deadlock)** | 대기 관계가 순환해 어떤 프로세스도 상태를 바꿀 수 없음 | ❌ 전부 정지 | 락 획득 순서 불일치, 자원 부족 | A→B, B→A 순서로 row 락 |
| **기아(starvation)** | 특정 프로세스가 계속 **다른 프로세스에 밀려** 자원을 못 받음 | ✅ 나머지는 진행 | 우선순위 편향, victim 선택 편향 | 낮은 우선순위 트랜잭션이 계속 victim으로 롤백 |
| **라이브락(livelock)** | 상태는 계속 바뀌지만 유용한 진전이 없음 | ✅ (바쁘게 움직임) | 재시도 충돌, 양보만 반복 | 두 요청이 서로 "당신 먼저" 하며 계속 재시도 |

- **교착은 정지, 기아는 굶주림, 라이브락은 헛바퀴**입니다. 진단 지표도 다릅니다. 교착은 "대기 중인 스레드가 영원히 안 풀린다"(wait 상태 고정), 라이브락은 "CPU·재시도 카운터가 오르는데 성공률이 0"으로 잡힙니다.
- 교착은 **반드시 두 개 이상** 필요합니다(자기 자신을 기다리는 것은 재귀 락 오용 같은 별개 버그). 한 스레드가 `synchronized` 재진입이 아닌 다른 객체의 monitor 두 개를 잡는 순서를 바꾸는 것만으로도 두 스레드 교착이 됩니다.

### 1.2 교착상태 발생의 4대 필요조건 (Coffman Conditions)

| 조건 | 의미 | 부정(제거)하는 방법 | 제거 비용·한계 |
| --- | --- | --- | --- |
| **상호배제(Mutual Exclusion)** | 자원은 한 번에 한 프로세스만 점유 | 자원을 공유 가능하게 만든다 — 읽기 전용, 불변 객체, spooling(프린터 가상화), COW | 원본 자원의 성질상 불가능한 경우가 대부분(파일 쓰기, 락 자체) |
| **점유대기(Hold and Wait)** | 자원을 가진 채 다른 자원을 기다림 | 필요한 자원을 **전부 한 번에** 요청(전부 아니면 전무), 또는 **아무것도 안 가진 상태에서만** 요청 | 자원 이용률 급락, 기아 가능, 요구량을 미리 알아야 함 |
| **비선점(No Preemption)** | 점유한 자원을 강제로 빼앗을 수 없음 | 선점 가능 자원이면 강제 회수(CPU·페이지 프레임·메모리) | 락·파일·DB row는 중간 상태가 깨져 선점 불가(그래서 DB는 **롤백**으로 처리) |
| **순환대기(Circular Wait)** | 대기 관계가 닫힌 사슬을 이룸 | **모든 자원에 전역 순서를 부여**하고 항상 증가하는 방향으로만 획득 | 순서를 전 시스템에서 지켜야 함(문서화·코드 강제 필요) |

- **네 조건은 "필요조건"이지 "충분조건"이 아닙니다.** 네 조건이 모두 성립하는 시스템(모든 락은 상호배제적이고, 락을 쥔 채 다른 락을 기다리고, 선점 불가)에서도 **대기 사슬이 순환하지 않으면** 교착은 발생하지 않습니다. 그래서 "락 획득 순서를 한 방향으로 통일"하는 것만으로도 대부분의 교착이 사라집니다 — 예방에서 가장 값싼 카드입니다.
- 시험에서는 "4조건을 모두 나열하고 각각의 부정 방법을 쓰시오"가 정형 문제입니다. 실무 관점의 답은 **상호배제·비선점은 자원의 본질이라 못 건드리고, 점유대기(락 범위 축소·선요청)와 순환대기(순서화)에서 손댄다**입니다.

### 1.3 자원 할당 그래프(RAG)와 wait-for 그래프

교착을 판독하는 표준 도구가 **자원 할당 그래프**입니다.

```text
        자원 타입 R1 (인스턴스 2개: ● ●)      프로세스 P1, P2

   [R1]──●──▶(P1)          ──▶ : 할당(assignment) 엣지 (자원 → 프로세스)
    │  └──●──▶(P2)
    ▲
    │  ◀── : 요청(request) 엣지 (프로세스 → 자원)
   (P3)

  ● = 자원 인스턴스. 요청 엣지는 "인스턴스 하나를 아무거나"를 뜻하므로
     인스턴스가 2개 이상이면 어느 것을 기다리는지 그래프만으로는 알 수 없다.
```

| 판독 규칙 | 결론 | 비고 |
| --- | --- | --- |
| 사이클 없음 | 교착 아님 (확정) | 사이클은 교착의 **필요조건** |
| 사이클 있음 + **모든 자원 타입의 인스턴스 1개** | 교착 (확정) | 필요충분조건 |
| 사이클 있음 + 다중 인스턴스 | 교착일 수도, 아닐 수도 | 사이클만으로 단정 불가 → 축소(reduction) 알고리즘 필요 |

- **wait-for 그래프**는 프로세스 노드만 남기고 `Pi → Pj`(Pi가 Pj가 가진 자원을 기다림)로 축약한 그래프입니다. 단일 인스턴스 환경에서는 **사이클 ⇔ 교착**이므로 `O(n²)`(각 프로세스에서 DFS)으로 탐지합니다. InnoDB처럼 락 하나하나가 특정 레코드에 대한 배타적 소유인 경우가 사실상 단일 인스턴스에 가까워, 실무 DB는 이 축약 그래프에서 사이클을 찾는 방식으로 동작합니다.
- 리눅스 커널의 **lockdep**은 조금 다른 접근입니다. 실제로 교착이 날 때까지 기다리지 않고, **락 클래스 간 획득 순서를 런타임에 학습해 "역방향 순서가 존재할 수 있다"는 사실 자체**를 경고합니다(`possible circular locking dependency detected`). 실행 중 교착을 탐지하는 게 아니라 **순환대기 가능성(잠재 교착)을 사전에 차단**하는 예방 도구입니다. 시험의 "예방 vs 탐지" 구분이 실제 커널 설계에도 그대로 나타나는 셈입니다.

### 1.4 교착 처리 전략 네 가지 — 무엇을 포기하는가

| 전략 | 시점 | 하는 일 | 포기하는 것 | 실제 사용처 |
| --- | --- | --- | --- | --- |
| **예방(Prevention)** | 실행 전(설계) | 4조건 중 하나를 구조적으로 부정 | 자원 이용률, 유연성 | 락 순서화(대부분의 백엔드 코드), DB 격리수준 조정 |
| **회피(Avoidance)** | 요청 시(런타임) | 요청을 받아들일지 **안전 상태**인지 검사해 결정 | 최대 요구량 사전 정보, 검사 오버헤드 | 이론(은행원), 실무의 admission control·bulkhead·connection pool 상한 |
| **탐지+회복(Detection & Recovery)** | 주기적/즉시 | 사이클을 찾아 하나를 롤백·종료 | 탐지 오버헤드, 일부 작업 손실 | **InnoDB, PostgreSQL, Oracle, SQL Server, JVM(진단만)** |
| **무시(Ostrich)** | — | 발생 확률이 매우 낮다고 보고 방치 | 장애 시 대응 | 일반 애플리케이션 코드(대신 타임아웃·재시도로 완충) |

- 실무 시스템은 **예방(순서화·짧은 트랜잭션) + 탐지/회복(DB 엔진 위임) + 재시도(애플리케이션)** 의 3단 조합입니다. 은행원 알고리즘은 "회피"의 원리를 설명하는 교과서 모델로, 실제 OS·DB가 쓰지 않습니다(이유는 1.6).

### 1.5 예방 — 조건을 부정하는 구체적 수단

**(1) 순환대기 제거: 전역 락 순서(lock ordering).** 가장 실무적이고 비용이 낮습니다. "A를 잡았으면 B만 잡을 수 있다"는 방향을 정하고 코드 전체가 지킵니다.

```java
// ❌ 순서 불일치: 스레드1은 (A → B), 스레드2는 (B → A) → 고전적 교착
// ✅ 항상 작은 id 먼저: 어떤 두 계좌든 잠금 순서가 같아진다
public void transfer(Long fromId, Long toId, long amount) {
    Long first  = Math.min(fromId, toId);
    Long second = Math.max(fromId, toId);

    Account firstAcc  = accountRepository.findByIdForUpdate(first).orElseThrow();   // PESSIMISTIC_WRITE
    Account secondAcc = accountRepository.findByIdForUpdate(second).orElseThrow();

    Account from = fromId.equals(first) ? firstAcc : secondAcc;
    Account to   = fromId.equals(first) ? secondAcc : firstAcc;
    from.withdraw(amount);
    to.deposit(amount);
}
```

- **정렬 기준은 "도메인상 유일하고 안정적"이어야 합니다.** PK id, 또는 복합키면 (타입, id) 튜플. `hashCode()`·`System.identityHashCode()`는 재시작·GC에 따라 달라질 수 있고 충돌 시 다시 순서가 꼬이므로 부적합합니다.
- 다중 락 대상(예: 여러 상품 재고 차감)은 **수집 → 정렬 → 일괄 락** 순서로 처리합니다. 스트림 안에서 락을 잡으면 순서가 입력 순서에 좌우됩니다.

**(2) 점유대기 제거: 락 범위·보유 시간 최소화.**

| 기법 | 효과 | 주의 |
| --- | --- | --- |
| 필요한 행만 조건에 맞춰 잠그기(인덱스 활용) | 락 집합 자체를 축소 | 인덱스 없으면 스캔한 전 행이 잠김(2.4) |
| 트랜잭션 안에서 외부 API·파일 I/O 제거 | 락 보유 시간 단축 | 실패 시 보상 순서 재설계 |
| `SELECT … FOR UPDATE` → 조건부 `UPDATE … WHERE version` | 락 대기 자체를 회피(낙관) | 충돌 시 재시도 필요 |
| 배치를 청크 단위 트랜잭션으로 분할 | 한 번에 잡는 락 수 감소 | 청크 간 원자성 포기 |

**(3) 비선점 제거의 실무적 변형: 시간 제한(tryLock/timeout).** 락을 "빼앗는" 대신 **기다리지 않겠다**고 선언하는 방식입니다. 엄밀히는 예방이 아니라 회피·탐지 쪽에 가깝지만, 대기 사이클을 **시간적으로 끊는다**는 점에서 실무에서 가장 많이 쓰입니다.

```java
// 두 락을 순서대로 잡되, 실패하면 잡은 것을 모두 반납하고 재시도한다
if (lockA.tryLock(100, TimeUnit.MILLISECONDS)) {
    try {
        if (lockB.tryLock(100, TimeUnit.MILLISECONDS)) {
            try { doWork(); }
            finally { lockB.unlock(); }
        } else {
            throw new RetryableConflictException("lockB timeout");
        }
    } finally { lockA.unlock(); }
} else {
    throw new RetryableConflictException("lockA timeout");
}
```

- `synchronized`는 인터럽트·타임아웃이 없는 **비선점의 전형**이고, `ReentrantLock.tryLock(timeout)`은 대기를 포기할 수 있는 지점을 만듭니다. 교착 위험이 있는 코드에서 `synchronized` 대신 `ReentrantLock`을 쓰는 이유가 여기 있습니다.
- **DB의 `innodb_lock_wait_timeout`도 같은 사상**입니다. 다만 DB는 "선점"이 아니라 **트랜잭션 롤백**(중간 상태 폐기)으로 처리하므로, 애플리케이션은 반드시 **재시도 가능한 실패**로 받아야 합니다(2.1).

### 1.6 회피 — 은행원 알고리즘(Banker's Algorithm)

**정의.** 시스템이 **안전 상태(safe state)** 에 있는 동안에만 자원을 할당합니다. 안전 상태란 "모든 프로세스가 최대 요구량까지 자원을 받아 **어떤 순서로든** 완료할 수 있는 순서(안전 순서, safe sequence)가 최소 하나 존재하는" 상태입니다. 은행원 알고리즘은 **자원 요청이 들어올 때 가상으로 할당해 보고, 안전 상태가 유지될 때만 실제로 승인**합니다.

**자료 구조.**

| 기호 | 의미 | 크기 |
| --- | --- | --- |
| `Available[j]` | 자원 타입 j의 현재 여유 인스턴스 수 | m |
| `Max[i][j]` | 프로세스 i가 j를 최대 얼마나 요구하는지 (**사전에 알아야 함**) | n×m |
| `Allocation[i][j]` | 현재 할당량 | n×m |
| `Need[i][j]` | `Max[i][j] − Allocation[i][j]` — 앞으로 더 필요한 양 | n×m |

**안전성 검사 알고리즘(의사코드).** `Work = Available`, `Finish[i] = false`로 시작해, `Need[i] ≤ Work`인 프로세스를 하나씩 "완료"시키며 `Work += Allocation[i]` 합니다. 모두 완료되면 안전, 진행 가능한 프로세스가 없는데 남아 있으면 불안전입니다.

```text
Work ← Available
Finish[0..n-1] ← false
while (Need[i] ≤ Work 이고 Finish[i] = false 인 i 가 존재):
    Work ← Work + Allocation[i]
    Finish[i] ← true
if (모든 Finish[i] = true) → 안전 (그 순서가 안전 순서)
else                      → 불안전
```

**계산 예제 (Silberschatz 표준 예제).** 자원 3종 A·B·C, 총량 `(10, 5, 7)`.

| 프로세스 | Allocation (A B C) | Max (A B C) | Need (A B C) |
| --- | --- | --- | --- |
| P0 | 0 1 0 | 7 5 3 | **7 4 3** |
| P1 | 2 0 0 | 3 2 2 | **1 2 2** |
| P2 | 3 0 2 | 9 0 2 | **6 0 0** |
| P3 | 2 1 1 | 2 2 2 | **0 1 1** |
| P4 | 0 0 2 | 4 3 3 | **4 3 1** |

`Available = (10,5,7) − (7,2,5) = (3, 3, 2)`.

| 단계 | Work (전) | 검사 | 선택 | Work (후) |
| --- | --- | --- | --- | --- |
| 1 | 3 3 2 | P1(1,2,2) ✓, P3(0,1,1) ✓ | P1 | 5 3 2 |
| 2 | 5 3 2 | P3(0,1,1) ✓ | P3 | 7 4 3 |
| 3 | 7 4 3 | P4(4,3,1) ✓, P0(7,4,3) ✓ | P4 | 7 4 5 |
| 4 | 7 4 5 | P0(7,4,3) ✓ | P0 | 7 5 5 |
| 5 | 7 5 5 | P2(6,0,0) ✓ | P2 | 10 5 7 |

**안전 순서: `<P1, P3, P4, P0, P2>`** (유일하지 않습니다 — P1과 P3를 바꿔도 성립).

**요청 수락 판단 절차.** `Request_i`가 들어오면 세 단계를 통과해야 승인합니다.

```text
① Request_i ≤ Need_i     (최대 요구량을 넘는 요청은 오류)
② Request_i ≤ Available  (없으면 대기)
③ 가상 할당 후 안전성 검사 → 안전하면 승인, 불안전하면 대기(롤백)
```

- **예: P1이 `(1,0,2)` 요청.** ① `(1,0,2) ≤ (1,2,2)` ✓, ② `≤ (3,3,2)` ✓. 가상 할당하면 `Available=(2,3,0)`, `Allocation[P1]=(3,0,2)`, `Need[P1]=(0,2,0)`. 안전성 검사: P1(0,2,0)→Work(5,3,2)→P3→(7,4,3)→P4→(7,4,5)→P0→(7,5,5)→P2 ✓. **안전하므로 승인.**
- **예: P4가 `(3,3,0)` 요청.** ① `≤ (4,3,1)` ✓, ② `≤ (3,3,2)` ✓. 가상 할당하면 `Available=(0,0,2)`, `Need[P4]=(1,0,1)`. 어떤 프로세스도 `Need ≤ (0,0,2)`를 만족하지 못함(P3도 `(0,1,1)`로 불가) → **불안전 → 대기시킨다.**
- **복잡도는 안전성 검사 1회에 `O(n²m)`**(프로세스 n개 × 자원 m종, 최악의 경우 n번 스캔)입니다. 트랜잭션마다 이 검사를 하면 실제 처리량이 무너집니다.

**실제 OS·DB가 은행원 알고리즘을 쓰지 않는 이유 (면접 단골).**

1. **`Max`를 사전에 알 수 없습니다.** 일반 애플리케이션은 다음 요청이 얼마나 필요할지 모릅니다. DB 트랜잭션은 SQL을 실행하기 전에 잠글 행 집합을 확정할 수 없습니다.
2. **프로세스 수·자원 수가 동적**입니다(요청마다 프로세스가 생기고 사라짐). 배열 기반 검사의 전제가 무너집니다.
3. **보수적 판단으로 처리량이 급락**합니다. 안전성만 보고 대기시키면 자원이 놀고, 실제로는 교착이 안 났을 요청까지 막습니다.
4. **분산 환경에서는 전역 상태(`Available`)를 한 곳에서 알 수 없습니다.**

대신 실무는 **탐지+회복(DB 엔진) + 재시도(애플리케이션)** 를 씁니다. 회피 사상이 남아 있는 곳은 "요청을 미리 거절해 상한을 지키는" 장치들입니다 — 서킷 브레이커의 동시 호출 상한, `Resilience4j Bulkhead`, HikariCP `maximumPoolSize`, Kubernetes 리소스 requests/limits, API rate limit. 모두 "필요량을 미리 예약하고 초과분은 대기·거절"이라는 점에서 은행원 알고리즘과 같은 뼈대입니다.

### 1.7 탐지와 회복 — 사이클을 찾고 하나를 버린다

**탐지 시점 설계.**

| 방식 | 비용 | 지연 | 사용처 |
| --- | --- | --- | --- |
| 요청마다 즉시 검사 | 최대(매 대기마다 그래프 갱신·탐색) | 교착 즉시 발견 | InnoDB `innodb_deadlock_detect=ON`(기본) |
| 주기적 검사 | 중간(배치) | 최대 주기만큼 지연 | 일부 OS, 모니터링 도구 |
| **타임아웃 기반** | 최소 | 타임아웃만큼 지연 | PostgreSQL(`deadlock_timeout` 기본 **1초** 뒤 검사), MySQL 대안 설정, 애플리케이션 락 |

- PostgreSQL은 락 대기가 `deadlock_timeout`(1초)을 넘으면 그때 wait-for 그래프 사이클을 검사합니다. "교착이 드물다"는 가정 아래 **평상시 비용 0**을 택한 설계입니다.
- 반대로 InnoDB는 기본적으로 **즉시 탐지**해서 대기하자마자 사이클을 확인하고 victim을 롤백합니다. 대신 교착이 매우 잦은 워크로드에서는 탐지 비용이 커져 `innodb_deadlock_detect=OFF` + `innodb_lock_wait_timeout`으로 타임아웃 탐지로 전환하기도 합니다(교착이 드물고 경합이 심한 경우의 튜닝).

**다중 인스턴스 탐지 알고리즘.** wait-for 그래프로는 부족할 때(자원 타입에 인스턴스가 여러 개) 다음과 같이 **축소(reduction)** 합니다.

```text
Work ← Available,  Finish[i] ← (Allocation[i] == 0)
while (Request[i] ≤ Work 이고 Finish[i] = false 인 i 가 존재):
    Work ← Work + Allocation[i];  Finish[i] ← true
교착 = (Finish[i] = false 인 i 가 존재)   // 끝까지 완료 못 한 프로세스가 교착 집합
```

예: `Available=(0,0,0)`, `Allocation` = P0(0,1,0) P1(2,0,0) P2(3,0,3) P3(2,1,1) P4(0,0,2), `Request` = P0(0,0,0) P1(2,0,2) P2(0,0,0) P3(1,0,0) P4(0,0,2). P0·P2는 요청이 0이라 완료 가능 → `Work=(3,1,3)` → P3(1,0,0) 완료 → `Work=(5,2,4)` → P1(2,0,2) 완료 → `Work=(7,2,4)` → P4(0,0,2) 완료. **모두 완료 → 교착 없음.** 안전성 검사와 코드 모양이 거의 같고, 다른 점은 `Max` 대신 **현재 `Request`** 를 쓴다는 것뿐입니다(안전성 = 미래 요구 기준, 탐지 = 현재 요청 기준).

**회복(recovery) 방법.**

| 방법 | 내용 | 비용·부작용 |
| --- | --- | --- |
| **프로세스 종료** | 교착 집합의 프로세스를 전부 또는 하나씩 종료하며 확인 | 작업 손실, 재계산. "하나씩"은 탐지 반복 비용 |
| **자원 선점** | victim의 자원을 회수해 다른 프로세스에 할당 | victim은 **체크포인트로 롤백**해야 함, 같은 victim이 계속 뽑히면 **기아** |
| **victim 선택 기준** | 롤백 비용(수정량) 최소, 우선순위, 남은 실행 시간, **지금까지 재시도 횟수** | 재시도 횟수를 가중하면 기아 완화 |

- 실무에서는 **victim 선택 = "롤백 비용이 가장 작은 트랜잭션"** 이 관례입니다. InnoDB도 수정·잠금한 행이 적은 쪽을 victim으로 고릅니다(2.2).
- 회복까지 포함하면 "탐지 후 회복"의 총비용은 **탐지 비용 + 손실 작업 재실행 비용**입니다. 그래서 업계는 "교착을 0으로 만들기"보다 **"교착 1건의 비용을 작게(짧은 트랜잭션·멱등·재시도)"** 쪽에 투자합니다.

### 1.8 실무 ① — InnoDB 교착상태: 자동 탐지와 victim 롤백

MySQL InnoDB는 **행 단위 락**을 쓰고, 교착을 **엔진이 직접 탐지해 한 트랜잭션을 롤백**합니다. 애플리케이션은 예외를 받아 재시도합니다.

```sql
-- 세션 A                                    -- 세션 B
BEGIN;                                        BEGIN;
UPDATE account SET balance = balance - 100    UPDATE account SET balance = balance - 100
  WHERE id = 1;                                 WHERE id = 2;
-- (id=1 X 락 보유)
                                              UPDATE account SET balance = balance + 100
                                                WHERE id = 1;   -- id=1 대기
UPDATE account SET balance = balance + 100
  WHERE id = 2;   -- ← 사이클 완성. 여기서 즉시 1213 발생
-- ERROR 1213 (40001): Deadlock found when trying to get lock;
--                    try restarting transaction
```

- **에러 코드 구분이 실무의 첫 단추입니다.** `1213`(ER_LOCK_DEADLOCK, SQLSTATE 40001)은 **교착으로 victim이 되어 롤백된 것**이라 **재시도 대상**이고, `1205`(ER_LOCK_WAIT_TIMEOUT, SQLSTATE HY000)은 **상대를 기다리다 시간 초과**(`innodb_lock_wait_timeout`, 기본 **50초**)라 원인이 다릅니다(락 누수·긴 트랜잭션 의심).

| 확인 항목 | 명령·설정 | 보는 것 |
| --- | --- | --- |
| 가장 최근 교착 | `SHOW ENGINE INNODB STATUS\G` → `LATEST DETECTED DEADLOCK` | 두 트랜잭션의 SQL·보유/대기 락·victim 선택 이유 |
| 모든 교착 로그 | `SET GLOBAL innodb_print_all_deadlocks = ON;` | error log에 전 교착 누적(운영 필수) |
| 현재 락·대기 관계 | `performance_schema.data_locks`, `data_lock_waits` (8.0) | 어떤 행에 어떤 락이 걸렸는지, 누가 누구를 기다리는지 |
| 자동 탐지 on/off | `innodb_deadlock_detect` (기본 ON) | OFF면 타임아웃 기반 탐지로 전환 |
| 대기 한도 | `innodb_lock_wait_timeout` (기본 50초) | 짧게(예: 3~5초) 두고 재시도하는 편이 사용자 체감에 유리 |

- **격리수준과 락 범위.** REPEATABLE READ(MySQL 기본)에서는 범위 조건 조회 시 **gap lock / next-key lock**이 붙어 "존재하지 않는 행 사이 공간"까지 잠깁니다. 같은 범위에 `INSERT`를 하는 두 트랜잭션이 서로의 gap을 기다리면 **행이 겹치지 않는데도 교착**이 납니다. READ COMMITTED로 내리면 gap lock이 사실상 사라져(외래키·중복키 검사 제외) 교착이 크게 줄지만, 같은 트랜잭션 내 반복 읽기의 일관성이 약해집니다.
- **인덱스가 없으면 락이 폭발합니다.** `UPDATE … WHERE status = 'READY'`에 인덱스가 없으면 풀 스캔하며 스캔한 모든 행에 락을 걸고, InnoDB는 여기에 **모든 행을 잠그는 것을 방지하기 위해 스캔 중 만난 행의 락을 유지**합니다. 결과적으로 무관한 행끼리 교착이 납니다. 실행 계획(`EXPLAIN`)에서 `type=ALL`이 보이면 락 범위부터 의심해야 합니다.
- **교착은 "버그"가 아니라 "정상 동작"입니다.** 문서도 "교착은 트랜잭션 시스템에서 정상이며, 애플리케이션은 재시도를 준비해야 한다"고 명시합니다. 목표는 0건이 아니라 **짧고 드물게, 재시도로 흡수**입니다.

### 1.9 실무 ② — JVM monitor 교착과 진단

```java
public class DeadlockDemo {
    private static final Object A = new Object();
    private static final Object B = new Object();

    public static void main(String[] args) {
        new Thread(() -> {                 // T1: A → B
            synchronized (A) { sleep(50); synchronized (B) { work(); } }
        }, "worker-1").start();

        new Thread(() -> {                 // T2: B → A  → 순환대기 완성
            synchronized (B) { sleep(50); synchronized (A) { work(); } }
        }, "worker-2").start();
    }
}
```

```text
$ jcmd <pid> Thread.print -l        # 또는 jstack <pid>
Found one Java-level deadlock:
=============================
"worker-1":
  waiting to lock monitor 0x00007f... (object 0x00000007..., a java.lang.Object),
  which is held by "worker-2"
"worker-2":
  waiting to lock monitor 0x00007f... (object 0x00000007..., a java.lang.Object),
  which is held by "worker-1"
Java stack information for the threads listed above: ...
```

- JVM은 **교착을 자동으로 풀어주지 않습니다.** 진단 도구만 제공합니다 — `jstack`/`jcmd Thread.print -l`은 monitor(`synchronized`)와 **소유 가능 동기화자(ownable synchronizer: `ReentrantLock`, `Semaphore` 등)** 교착을 보고하고, 코드에서는 `ThreadMXBean.findDeadlockedThreads()`로 프로그램적으로 감시·알림할 수 있습니다.
- **힙 덤프·스레드 덤프 자동 수집**을 장애 대응 런북에 넣어 두면 "서비스가 멈췄는데 로그가 없다" 상황에서 원인을 바로 잡습니다. `-XX:+HeapDumpOnOutOfMemoryError`처럼 스레드 덤프도 주기 수집(`jcmd Thread.print`)을 걸어 둡니다.
- **회피 패턴**: 락 순서 통일, `tryLock(timeout)`, 락 안에서 외부 호출·콜백 금지(콜백이 다른 락을 잡으면 순서 예측 불가), 그리고 **락 하나로 끝나는 설계**(불변 스냅샷 교체, `ConcurrentHashMap.compute`, 원자 클래스).
- **분산 락은 교착의 성질이 다릅니다.** 여러 키를 잡는 Redisson `MultiLock`은 키를 정렬해 잡으므로 순서 문제는 줄지만, **leaseTime 미지정 시 watchdog이 30초마다 갱신**해 프로세스가 멈추면 락이 오래 유지됩니다. 명시적 `leaseTime` + **펜싱 토큰**으로 "락 만료 후 늦게 도착한 쓰기"를 막는 것이 정석입니다(자세한 설계는 11-06 노트 참고).

---

## 2. 실무 적용 및 주의사항 (Edge Cases)

### 2.1 교착은 "재시도 가능한 실패"로 계약화한다

DB가 victim을 롤백하면 그 트랜잭션의 **모든 변경이 사라집니다**. 애플리케이션은 이 실패를 삼키지 말고 **명시적으로 재시도**해야 합니다. 이때 스프링 트랜잭션 경계가 함정입니다.

```java
@Service
public class TransferService {

    private final TransferTxService txService;

    // ① 바깥: 재시도만 담당 (트랜잭션 없음)
    @Retryable(
        retryFor = { DeadlockLoserDataAccessException.class,      // MySQL 1213
                     CannotAcquireLockException.class },          // MySQL 1205
        maxAttempts = 3,
        backoff = @Backoff(delay = 50, multiplier = 2.0, random = true)  // 지수 + 지터
    )
    public void transfer(Long fromId, Long toId, long amount) {
        txService.transferInNewTx(fromId, toId, amount);
    }

    @Recover
    public void recover(Exception e, Long fromId, Long toId, long amount) {
        throw new TransferFailedException("동시성 충돌로 이체 실패, 잠시 후 다시 시도해 주세요", e);
    }
}

@Service
class TransferTxService {
    // ② 안쪽: 매 시도가 새 트랜잭션. REQUIRES_NEW 라야 재시도마다 깨끗한 트랜잭션이 열린다
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void transferInNewTx(Long fromId, Long toId, long amount) {
        // 1.5의 정렬된 락 획득 로직
    }
}
```

| 함정 | 왜 문제인가 | 대응 |
| --- | --- | --- |
| 재시도를 **같은 트랜잭션 안에서** 반복 | 1213 이후 트랜잭션이 rollback-only로 표시돼 다음 작업이 `UnexpectedRollbackException` | 재시도는 트랜잭션 **바깥**에서, 시도마다 새 트랜잭션 |
| `@Retryable`과 `@Transactional`을 같은 메서드에 | 프록시 순서에 따라 재시도가 트랜잭션 안/밖 어디서 도는지 불명확 | 재시도(바깥) / 트랜잭션(안쪽) **클래스 분리** |
| `@Retryable` **자가 호출** | 프록시를 안 거쳐 재시도가 아예 동작하지 않음 | 별도 빈으로 분리(11-08 노트의 self-invocation과 동일 원리) |
| 예외를 `catch`해서 삼킴 | 재투입 없이 "성공" 응답 → **돈만 사라진다** | 잡았으면 반드시 재던지기 또는 보상 기록 |
| 재시도에 **멱등성 없음** | 클라이언트 재전송 + 서버 재시도가 겹치면 이중 이체 | 요청 키 기반 멱등 처리(11-19 노트), `@Retryable`은 서버 내부 재시도임을 구분 |
| 재시도 폭주 | 교착 다발 시 전원이 동시에 재시도 → 라이브락 | **지터** 필수, 동시 재시도 수 제한(bulkhead) |

### 2.2 victim이 되어도 되는 트랜잭션인지 설계 단계에서 정한다

InnoDB는 "가장 적게 수정한 트랜잭션"을 victim으로 고르는 경향이 있어, **대량 배치가 짧은 결제 트랜잭션과 경합하면 결제 쪽이 victim이 될 수 있습니다.** 원인은 단순히 코드가 아니라 **한 트랜잭션에 너무 많은 작업을 넣은 배치**입니다.

- 배치는 **청크 단위로 커밋**하고, 온라인 트랜잭션과 경합하는 시간대를 피합니다.
- 오래 걸리는 조회·집계는 `SELECT … FOR UPDATE` 없이 MVCC 스냅샷 읽기로 처리합니다(잠금 읽기가 아니면 교착 상대가 되지 않음).
- 교착 로그(`LATEST DETECTED DEADLOCK`)의 **victim 선택 이유**를 매번 읽어, "어느 트랜잭션이 구조적으로 희생되는가"를 관찰합니다.

### 2.3 락 순서를 문서가 아니라 코드로 강제한다

- **락 대상 식별자를 정렬하는 헬퍼**를 팀 공통 유틸로 두고, 락 획득은 반드시 그 헬퍼를 통해서만 하도록 규칙화합니다(코드 리뷰 체크리스트 항목).
- 계층적 락(상위 → 하위)이 있는 도메인은 **락 레벨 enum**으로 순서를 정의하고, 획득 시 현재 레벨보다 낮은 레벨을 요청하면 예외를 던지는 **개발 프로파일 전용 검사기**를 둡니다(커널 lockdep의 축소판).
- 분산 락도 같은 원칙입니다. `MultiLock`에 넘기는 키를 **항상 정렬**하고, 락 키 네이밍(`lock:order:{id}`)에 순서 규칙을 문서화합니다.

### 2.4 격리수준·인덱스·트랜잭션 길이 — 교착 확률을 낮추는 3대 레버

| 레버 | 효과 | 부작용 |
| --- | --- | --- |
| READ COMMITTED로 하향 | gap lock 제거 → 갭 교착 대폭 감소 | 반복 읽기 비일관(팬텀), 바이너리 로그 형식 확인 필요 |
| 조건절 인덱스 정비 | 락 범위 축소(전 행 → 소수 행) | 인덱스 유지 비용·쓰기 증폭 |
| 트랜잭션 축소(외부 호출 제거·청크) | 락 보유 시간 감소, victim 손실 최소 | 원자성·일관성 설계 재검토 |

- **`FOR UPDATE`를 남용하지 않습니다.** 화면 표시용 조회는 MVCC 읽기로 충분하고, 잠금 읽기는 "읽은 값을 반드시 이 트랜잭션에서 변경할 때"만 씁니다.
- **교착이 특정 API에 몰리면 그 API의 트랜잭션 길이부터 봅니다.** 대개 트랜잭션 안의 외부 API 호출이나 N+1 쿼리가 락 보유 시간을 늘린 것이 원인입니다.

### 2.5 엔진·벤더별 교착 동작 비교 (운영 중 에러 코드 대응)

| 시스템 | 탐지 방식 | 에러/로그 | 롤백 범위 |
| --- | --- | --- | --- |
| **MySQL InnoDB** | 즉시(`innodb_deadlock_detect`) 또는 타임아웃 | `1213` (40001), `LATEST DETECTED DEADLOCK` | victim **트랜잭션 전체** |
| **PostgreSQL** | 대기 1초(`deadlock_timeout`) 후 검사 | SQLSTATE **`40P01`** `deadlock_detected` | 트랜잭션 전체(서브트랜잭션은 부분 롤백 가능) |
| **Oracle** | 주기 탐지 | **`ORA-00060`** deadlock detected, trace 파일 | 문장(statement) 레벨 롤백 후 트랜잭션은 유지되는 경우가 일반적 |
| **SQL Server** | 즉시(주기 검사) | **에러 1205** "deadlock victim" | victim 트랜잭션 전체 |
| **JVM** | 진단만(`jstack`) | `Found one Java-level deadlock` | 없음(수동 종료) |
| **Linux 커널** | lockdep로 **잠재** 순서 위반 경고 | `possible circular locking dependency` | 없음(경고) |

- **Oracle이 문장 단위로 롤백한다는 차이**는 재시도 코드를 벤더 중립으로 짤 때 중요합니다. "교착 시 트랜잭션이 통째로 사라진다"를 가정하면 Oracle에서 부분 상태가 남습니다. 벤더 중립 코드는 **재시도 단위 = 트랜잭션 단위**로 맞추고, 실패 시 그 트랜잭션을 버리는 쪽이 안전합니다.
- PostgreSQL은 `deadlock_timeout`을 너무 낮추면 탐지 비용이, 너무 높이면 대기 지연이 커집니다. 기본 1초는 "교착은 드물다"는 경험적 값입니다.

### 2.6 판독·계산에서 자주 틀리는 지점 (시험·실무 공통)

| 실수 | 올바른 처리 |
| --- | --- |
| `Need` 대신 `Max`로 안전성 검사 | `Need = Max − Allocation`을 먼저 계산 |
| `Work`를 갱신하지 않고 같은 값으로 계속 검사 | 프로세스 완료 시 `Work += Allocation[i]` **즉시** 반영 |
| 안전 순서가 하나뿐이라고 단정 | 여러 개 존재 가능. "하나라도 있으면 안전" |
| 사이클이 있으면 무조건 교착이라 단정 | **다중 인스턴스**면 축소 알고리즘으로 확인 |
| 교착 여부를 "대기 중인 프로세스가 있다"로 판단 | 대기 중이어도 곧 풀리면 교착 아님 — **순환** 여부가 기준 |
| 타임아웃을 교착이라고 기록 | 타임아웃은 "교착일 수도"일 뿐(원인은 락 누수·긴 트랜잭션일 수도) |

### 2.7 실무 관측: "교착이 났다"를 어떻게 알리는가

- **애플리케이션**: 교착 예외 발생 건수·재시도 성공률·최종 실패율을 **메트릭**으로 분리합니다(`db.deadlock.total`, `db.retry.exhausted`). 재시도 성공은 정상 트래픽이므로 알림 대상이 아니고, **최종 실패·재시도 소진**만 알립니다.
- **DB**: `innodb_print_all_deadlocks=ON` + 로그 수집, 시간대별 교착 건수 추이로 "어느 배포 이후 늘었는지"를 봅니다. 배포 직후 교착 급증은 대개 **인덱스 누락이나 락 순서 변경**입니다.
- **경보 기준은 "건수"가 아니라 "사용자 영향"** 입니다. 재시도로 흡수되는 교착 100건보다, 재시도 소진으로 실패한 1건이 중요합니다.

---

## 3. 기술 면접 / 실전 예상 질문 & 답변 팁

- **Q. 교착상태의 발생 4조건을 설명하고, 각각을 어떻게 깰 수 있나요?**
  - **A.** "상호배제, 점유대기, 비선점, 순환대기입니다. 상호배제는 자원을 공유 가능하게 만들어 깨고(읽기 전용·spooling), 점유대기는 필요한 자원을 한 번에 요청하거나 아무것도 안 가진 상태에서만 요청하게 해서, 비선점은 선점 가능한 자원(CPU·페이지)에 한해 강제 회수해서 깹니다. 순환대기는 자원에 전역 순서를 부여해 항상 같은 방향으로만 획득하게 해서 깹니다. 실무에서는 상호배제와 비선점이 자원의 본질이라 건드리기 어렵고, **순환대기 제거(락 순서화)** 가 가장 값싸고 효과적입니다."

- **Q. 네 조건이 모두 성립하면 반드시 교착인가요?**
  - **A.** "아닙니다. 네 조건은 **필요조건**입니다. 실제로 대기 사슬이 순환해야 교착이 됩니다. 예를 들어 모든 락이 상호배제적이고 비선점적이며 락을 쥔 채 다른 락을 기다리는 시스템이라도, 모든 스레드가 같은 순서로만 락을 잡으면 순환이 생기지 않습니다. 그래서 조건 충족만으로 판정하지 않고 자원 할당 그래프의 **사이클**을 봅니다."

- **Q. 자원 할당 그래프에서 사이클이 있으면 항상 교착인가요?**
  - **A.** "자원 타입마다 인스턴스가 하나뿐이면 사이클은 교착의 **필요충분조건**입니다. 인스턴스가 여러 개면 사이클은 필요조건일 뿐이고, 교착 여부는 `Available`·`Allocation`·`Request`로 축소(reduction)를 돌려 완료 불가능한 프로세스가 남는지로 판정합니다. 즉 단일 인스턴스면 wait-for 그래프 사이클 탐지로 충분하고, 다중 인스턴스면 별도 알고리즘이 필요합니다."

- **Q. 예방과 회피의 차이를 설명해 보세요.**
  - **A.** "예방은 실행 전에 4조건 중 하나를 **구조적으로 부정**해 교착이 발생할 수 없게 만드는 것이고, 회피는 교착을 허용하되 요청이 들어올 때 **안전 상태가 유지되는지 검사해 승인 여부를 결정**하는 것입니다. 예방은 자원 이용률을 희생하고, 회피는 최대 요구량을 미리 알아야 하고 검사 오버헤드가 있습니다. 은행원 알고리즘이 회피의 대표이고, 리눅스의 lockdep은 실제 교착 전에 순서 위반 가능성을 경고한다는 점에서 예방에 가깝습니다."

- **Q. 은행원 알고리즘의 안전 순서를 구해 보세요. (표를 주고)**
  - **A.** "`Need = Max − Allocation`을 먼저 만들고, `Work = Available`에서 `Need ≤ Work`인 프로세스를 하나 골라 완료시킨 뒤 `Work += Allocation`을 반영합니다. 이 표에서는 `Available=(3,3,2)`에서 P1이 가능해 `Work=(5,3,2)`, 이어 P3→(7,4,3), P4→(7,4,5), P0→(7,5,5), P2→(10,5,7)로 전부 완료되므로 안전 순서는 **P1, P3, P4, P0, P2**입니다. 순서는 유일하지 않습니다."

- **Q. 그럼 실제 OS는 왜 은행원 알고리즘을 쓰지 않나요?**
  - **A.** "세 가지 이유입니다. 첫째, 각 프로세스의 **최대 요구량을 미리 알 수 없습니다**. 둘째, 프로세스와 자원 수가 동적으로 변해 배열 기반 검사의 전제가 깨집니다. 셋째, 보수적으로 대기시키면 자원이 놀아 **처리량이 급락**합니다. 그래서 실무는 DB 엔진의 탐지·롤백과 애플리케이션 재시도 조합을 쓰고, 회피 사상은 bulkhead·커넥션 풀 상한·rate limit처럼 '요청을 미리 거절해 상한을 지키는' 장치로 남아 있습니다."

- **Q. InnoDB는 교착을 어떻게 처리하나요? 애플리케이션은 무엇을 해야 하나요?**
  - **A.** "InnoDB는 기본 설정(`innodb_deadlock_detect=ON`)에서 대기 시 즉시 wait-for 사이클을 확인하고, 수정량이 적은 쪽을 victim으로 골라 **트랜잭션 전체를 롤백**한 뒤 `1213 (40001) Deadlock found`를 반환합니다. 애플리케이션은 이를 **재시도 가능한 실패**로 보고, 트랜잭션 바깥에서 지수 백오프·지터로 2~3회 재시도해야 합니다. 재시도를 같은 트랜잭션 안에서 하면 rollback-only 때문에 `UnexpectedRollbackException`이 나므로, 재시도와 트랜잭션을 별도 빈으로 분리합니다."

- **Q. 1213과 1205의 차이는 무엇이고, 각각 어떻게 대응하나요?**
  - **A.** "1213은 **교착 victim으로 롤백된 것**이고, 1205는 `innodb_lock_wait_timeout`(기본 50초)을 넘겨 **기다리다 포기한 것**입니다. 1213은 재시도로 흡수되지만, 1205가 반복되면 락을 오래 잡는 트랜잭션이나 커넥션 반환 누수, 인덱스 누락을 의심해야 합니다. 운영에서는 타임아웃을 3~5초로 줄여 빠르게 실패시키고 재시도하는 편이 사용자 체감에 낫습니다."

- **Q. 인덱스가 없는 컬럼으로 UPDATE하면 왜 교착이 늘어나나요?**
  - **A.** "조건을 만족하는 행을 찾을 때까지 풀 스캔하면서 **스캔한 모든 행에 락**을 걸고, InnoDB는 스캔 중 만난 행의 락을 유지합니다. 그래서 논리적으로 무관한 행끼리 서로 잠그게 되어 두 트랜잭션이 반대 순서로 만나면 교착이 납니다. 실행 계획에서 `type=ALL`이 보이면 인덱스부터 만들고, 격리수준을 READ COMMITTED로 내리면 갭 락이 줄어 완화됩니다."

- **Q. 자바에서 교착을 어떻게 찾나요?**
  - **A.** "`jstack <pid>` 또는 `jcmd <pid> Thread.print -l`로 스레드 덤프를 떠서 `Found one Java-level deadlock` 블록을 봅니다. `-l` 옵션이 있어야 `ReentrantLock` 같은 소유 가능 동기화자 교착까지 나옵니다. 프로그램적으로는 `ThreadMXBean.findDeadlockedThreads()`로 감시해 알림을 걸 수 있습니다. 다만 JVM은 자동으로 풀지 않으므로, 예방은 락 순서 통일과 `tryLock(timeout)`, 그리고 락 안에서 콜백·외부 호출을 하지 않는 것입니다."

- **Q. 교착과 기아, 라이브락을 구분해 설명해 보세요.**
  - **A.** "교착은 대기 관계가 순환해 **아무도 진행하지 못하는 정지 상태**, 기아는 다른 프로세스에 계속 밀려 특정 프로세스만 자원을 못 받는 상태로 **나머지는 진행합니다**. 라이브락은 상태는 계속 바뀌지만 유용한 진전이 없는 헛바퀴 상태입니다. 회복 시 victim을 항상 같은 기준으로 고르면 기아가 생기므로, 재시도 횟수를 가중하거나 우선순위를 오래 기다린 쪽에 유리하게 조정합니다."

- **Q. 분산 환경의 교착은 어떻게 다루나요?**
  - **A.** "단일 DB가 전역 락 상태를 알 수 없으므로 wait-for 그래프를 만들 수 없습니다. 그래서 ① **락 키를 정렬해 획득**(MultiLock)하고 ② **leaseTime과 watchdog**으로 락 수명을 제한하며 ③ **펜싱 토큰**으로 만료 후 늦게 도착한 쓰기를 거부합니다. 교착 자체보다 **락 만료와 처리 지연의 경합**이 더 큰 문제이고, 이는 펜싱으로 해결합니다."

- **Q. 교착을 '없애는' 것과 '감당하는' 것 중 무엇을 목표로 해야 하나요?**
  - **A.** "실무 목표는 감당입니다. 교착 0건은 트랜잭션을 극단적으로 짧게 만들거나 락을 포기해야 해서 처리량·정합성을 잃습니다. 대신 트랜잭션을 짧게, 락 범위를 좁게, 순서를 통일해 **발생률과 1건당 비용을 낮추고**, 재시도·멱등으로 **사용자에게는 성공으로 보이게** 만듭니다. 알림은 재시도 소진 건수에만 걸어야 노이즈가 없습니다."

---

## 참고

- Silberschatz et al., *Operating System Concepts* — Chapter 8 Deadlocks (4 conditions, RAG, Banker's algorithm, detection/recovery)
- OSTEP — Concurrency: Common Bugs (deadlock, lock ordering, livelock): https://pages.cs.wisc.edu/~remzi/OSTEP/threads-bugs.pdf
- MySQL 8.0 Reference — Deadlocks in InnoDB: https://dev.mysql.com/doc/refman/8.0/en/innodb-deadlocks.html
- MySQL 8.0 Reference — Deadlock Detection: https://dev.mysql.com/doc/refman/8.0/en/innodb-deadlock-detection.html
- MySQL 8.0 Reference — InnoDB Locking (record/gap/next-key lock): https://dev.mysql.com/doc/refman/8.0/en/innodb-locking.html
- MySQL 8.0 Reference — `innodb_deadlock_detect`, `innodb_lock_wait_timeout`, `innodb_print_all_deadlocks`: https://dev.mysql.com/doc/refman/8.0/en/innodb-parameters.html
- PostgreSQL Docs — Explicit Locking / Deadlocks (`deadlock_timeout`): https://www.postgresql.org/docs/current/explicit-locking.html#LOCKING-DEADLOCKS
- Oracle Database Error Help — ORA-00060: https://docs.oracle.com/en/error-help/db/ora-00060/
- Java SE 21 API — `ThreadMXBean#findDeadlockedThreads`: https://docs.oracle.com/en/java/javase/21/docs/api/java.management/java/lang/management/ThreadMXBean.html
- Java SE 21 Tools — `jstack`: https://docs.oracle.com/en/java/javase/21/docs/specs/man/jstack.html
- Linux Kernel Docs — Runtime locking correctness validator (lockdep): https://docs.kernel.org/locking/lockdep-design.html
- Spring Framework — `DeadlockLoserDataAccessException` / `ConcurrencyFailureException`: https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/dao/DeadlockLoserDataAccessException.html
- Spring Retry — `@Retryable` / `@Backoff`: https://github.com/spring-projects/spring-retry

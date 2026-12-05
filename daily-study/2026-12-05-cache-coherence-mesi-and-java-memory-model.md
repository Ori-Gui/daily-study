# [2026-12-05] 캐시 일관성과 자바 메모리 모델 — MESI 상태 전이·스토어 버퍼 재배치부터 volatile/happens-before 안전 출판, false sharing과 @Contended·LongAdder 성능 설계까지

> **한 줄 핵심 요약**: 멀티코어 CPU는 코어마다 L1/L2 캐시를 두므로 "같은 변수"가 물리적으로 여러 사본이 되고, **캐시 일관성(coherence) 프로토콜(MESI)** 이 사본을 맞추지만 그것만으로는 **명령 순서(ordering)** 가 보장되지 않습니다 — 스토어 버퍼·무효화 큐가 읽기/쓰기를 재배치하기 때문입니다. 자바는 이 하드웨어를 **JMM(Java Memory Model)의 happens-before** 로 추상화하고, `volatile`·`synchronized`·`final`·`java.util.concurrent` 가 그 관계를 만드는 도구입니다. 공기업 전산직·정보처리기사에서는 **캐시 사상 방식·쓰기 정책·AMAT 계산과 MESI 상태 전이**가, 실무 면접에서는 **volatile의 두 가지 보장과 보장하지 않는 것, DCL 싱글턴이 깨지는 이유, false sharing과 LongAdder** 가 단골입니다. 실무에서 살아남는 한 줄은 "**공유 가변 상태는 락이나 원자 클래스로 감싸고, 락프리는 측정해서 이득이 증명될 때만**"입니다.

---

## 1. 개념 및 동작 원리

### 1.1 문제 설정 — 코어마다 캐시를 두는 순간 "같은 변수"가 여러 개가 된다

CPU가 DRAM까지 기다리면 수백 사이클을 놀아야 하므로, 코어는 데이터를 캐시 라인 단위로 끌어와 재사용합니다. 문제는 코어가 8개면 그 사본도 8개라는 점입니다.

| 계층 | 대략적 크기 | 접근 지연(사이클) | 접근 지연(시간) | 공유 범위 |
| --- | --- | --- | --- | --- |
| 레지스터 | 수십 개 | 0~1 | < 0.3ns | 스레드(코어) 전용 |
| L1 (I/D 분리) | 32~64KB | 4~5 | ~1ns | 코어 전용 |
| L2 | 256KB~2MB | 10~15 | ~4ns | 코어 전용(최근은 공유형도 있음) |
| L3 (LLC) | 8~32MB(서버는 100MB+) | 30~50 | ~15ns | 소켓 내 코어 공유 |
| DRAM | GB 단위 | 200~400 | ~80ns | 전체 |
| NVMe SSD | TB 단위 | 수십만 | ~100µs | 전체 |

- **이동 단위는 캐시 라인(보통 64바이트)** 입니다. `int` 하나를 읽어도 64바이트가 함께 옵니다(공간 지역성). 그래서 "서로 다른 변수"가 **같은 라인에 있으면 하드웨어 입장에서는 같은 데이터**이고, 이 사실이 1.8의 false sharing을 만듭니다.
- 두 개념을 먼저 구분해야 면접에서 말이 꼬이지 않습니다.

| 구분 | 캐시 일관성 (Coherence) | 메모리 일관성 (Consistency / ordering) |
| --- | --- | --- |
| 대상 | **하나의 메모리 위치**에 대한 읽기/쓰기 값 | **여러 위치 사이의 순서** |
| 질문 | "코어1이 쓴 값을 코어0이 언젠가 같은 값으로 보는가" | "A를 쓰고 B를 쓴 것이 다른 코어에서 A→B 순서로 보이는가" |
| 보장 주체 | 캐시 일관성 프로토콜(MESI/MOESI) | 메모리 모델(TSO, weak, **JMM**) + 배리어 |
| 깨지는 증상 | 영원히 다른 값을 봄 (실제로는 거의 발생 안 함) | **재배치**로 인한 순서 역전 (흔함) |

- 즉 **일관성은 "값"을 맞추고, 일관성만으로 "순서"는 맞지 않습니다.** 이 글의 절반은 이 문장의 증명입니다.

### 1.2 MESI 프로토콜 — 4개 상태로 사본의 역할을 나눈다

가장 널리 쓰이는 스누핑(snooping) 기반 프로토콜입니다. 모든 코어가 버스(또는 링/메시)를 엿듣고(snoop), 라인의 상태를 4개로 관리합니다.

| 상태 | 의미 | 메모리와 같은가 | 다른 캐시에 사본이 있나 | 쓰기 가능(독점) |
| --- | --- | --- | --- | --- |
| **M** (Modified) | 이 캐시만 최신, 메모리는 구버전 | ❌ (dirty) | ❌ | ✅ |
| **E** (Exclusive) | 이 캐시만 가지고 있고 메모리와 동일 | ✅ (clean) | ❌ | ✅ (버스 트랜잭션 없이 바로 M) |
| **S** (Shared) | 여러 캐시가 공유, 모두 clean | ✅ | ✅ | ❌ (먼저 무효화 필요) |
| **I** (Invalid) | 사본이 무효(없거나 버려짐) | — | — | ❌ |

**상태 전이표** (PrRd = 코어의 읽기 요청, PrWr = 코어의 쓰기 요청, BusRd/BusRdX/BusUpgr = 버스 트랜잭션, Flush = dirty 라인 writeback):

| 현재 | PrRd (읽기) | PrWr (쓰기) | 타 코어 BusRd (읽기 엿들음) | 타 코어 BusRdX (쓰기 엿들음) |
| --- | --- | --- | --- | --- |
| **M** | M (hit) | M (hit) | **S** + Flush(메모리 갱신·공유) | **I** + Flush |
| **E** | E (hit) | **M** (hit, 버스 없음) | **S** | **I** |
| **S** | S (hit) | **M** (BusUpgr 발행) | S | **I** |
| **I** | **S 또는 E** (BusRd) | **M** (BusRdX) | I | I |

- **BusRd**: "이 라인 주세요" → 다른 캐시가 dirty(M)면 Flush하고 S로 내려감. 아무도 없으면 **E**로 응답(독점 획득) — 이게 E 상태의 존재 이유입니다. E가 있으면 다음 쓰기가 **버스 트랜잭션 0회**로 끝납니다.
- **BusRdX**: "이 라인 주세요, 그리고 다른 사본은 버리세요" → 쓰기 전 필수. S 상태에서 쓰기로 넘어갈 때는 데이터 없이 무효화만 하는 **BusUpgr**를 씁니다.
- **S 상태에서의 쓰기 = upgrade miss**: 데이터는 이미 있는데 소유권이 없어서 버스 왕복이 필요합니다. "읽기 많고 쓰기 드문" 공유 데이터(설정값, 라우팅 테이블)는 이 비용이 반복되므로, 읽기 전용으로 만들거나 스레드 로컬 복사본을 쓰는 편이 낫습니다.
- **M 상태의 dirty 라인을 다른 코어가 읽으면 반드시 writeback** 해야 합니다. 그래서 "많이 쓰는 카운터를 여러 코어가 공유"하면 캐시→캐시 이동(또는 LLC writeback)이 계속 발생합니다.

**정확한 시퀀스 예 — 두 코어가 같은 변수를 읽고 하나가 씀:**

```text
초기: 주소 X, 두 캐시 모두 I, 메모리 = 0

코어0: read X   → BusRd 발행, 다른 캐시 없음 → 메모리 0 로드 → [E]
코어1: read X   → BusRd 발행, 코어0이 snoop 응답 → 둘 다 [S]
코어0: write 1  → S라서 버스 트랜잭션 필요 → BusUpgr 발행
                → 코어1 [S]→[I], 코어0 [S]→[M] (메모리는 아직 0, dirty)
코어1: read X   → BusRd, 코어0이 dirty [M] → Flush(writeback) 후
                → 코어0 [M]→[S], 코어1 [I]→[S], 메모리 = 1
```

- 여기서 확인할 것: 코어1이 값을 "결국" 보는 것은 **일관성 프로토콜 덕분**입니다. 그러나 코어1이 **언제** 보는지, 그리고 다른 주소에 대한 연산과 **어떤 순서로** 보는지는 프로토콜이 정해주지 않습니다.

**변형들**

| 프로토콜 | 추가 상태 | 특징 | 사용처 |
| --- | --- | --- | --- |
| **MESI** | — | 표준. 무효화 기반(invalidation-based) | Intel 다수 |
| **MESIF** | F (Forward) | 공유자 중 하나를 응답자로 지정 → 멀티소켓에서 버스/링 트래픽 감소 | Intel (Nehalem 이후) |
| **MOESI** | O (Owned) | dirty 라인을 공유하면서 소유자는 유지 → writeback 지연, 캐시 간 직접 전달 | AMD |
| **디렉터리 기반** | — | 브로드캐스트 대신 디렉터리에 공유자 목록 → 확장성 | 대형 NUMA 서버, ARM 서버 SoC |

### 1.3 일관성만으로 부족한 이유 — 스토어 버퍼와 무효화 큐

코어가 매번 버스 응답을 기다리면 성능이 무너지므로, 하드웨어는 **비동기 버퍼**를 둡니다.

- **스토어 버퍼(store buffer)**: 쓰기를 버퍼에 넣고 코어는 다음 명령을 계속 진행. → **내 쓰기가 다른 코어에 보이기 전에 내 다음 읽기가 실행**될 수 있음.
- **무효화 큐(invalidate queue)**: "이 라인 버려" 메시지를 큐에 쌓고 나중에 처리. → **다른 코어의 최신 쓰기를 놓친 채 내 읽기가 먼저 실행**될 수 있음.

이 둘이 만드는 대표적 결과가 **리트머스 테스트(litmus test)** 입니다.

```java
// 두 스레드가 동시에 실행 (x, y는 평범한 공유 변수, 초기값 0)
// T1:                      // T2:
x = 1;                      y = 1;
int r1 = y;                 int r2 = x;

// 질문: (r1 == 0 && r2 == 0) 이 가능한가?
// 하드웨어(스토어 버퍼) 기준: 가능하다.
//   T1의 x=1이 버퍼에 있는 동안 y를 읽어 0을 보고,
//   T2의 y=1이 버퍼에 있는 동안 x를 읽어 0을 본다.
```

- 이 조합이 관측되면 두 스레드가 서로의 쓰기를 "동시에 못 본" 것이고, 프로그램 순서(x=1 → r1=y)만으로는 아무것도 보장되지 않는다는 증거입니다. **Java에서는 JMM이 이 조합을 허용**합니다(둘 다 data race이므로).
- 실제 순서 보장 수준은 ISA마다 다릅니다.

| 재배치 유형 | 의미 | x86/TSO | ARM64 / POWER (weak) |
| --- | --- | --- | --- |
| LoadLoad | 읽기 → 읽기 순서 뒤집힘 | ❌ 금지 | ✅ 허용 |
| StoreStore | 쓰기 → 쓰기 순서 뒤집힘 | ❌ 금지 | ✅ 허용 |
| LoadStore | 읽기 → 쓰기 순서 뒤집힘 | ❌ 금지 | ✅ 허용 |
| **StoreLoad** | 쓰기 → 읽기 순서 뒤집힘 | ✅ **허용**(스토어 버퍼) | ✅ 허용 |

- **x86은 TSO(Total Store Order)** 라서 "내 쓰기는 프로그램 순서대로, 읽기도 대체로 순서대로"지만 **StoreLoad 하나는 뒤집힙니다**. 그래서 1.3의 리트머스 테스트가 x86에서도 재현됩니다.
- ARM64는 더 약해서 **네 가지가 다 허용**됩니다. 같은 자바 코드가 Intel 노트북에서는 통과하고 Graviton·Apple Silicon 서버에서만 깨지는 버그가 나오는 이유가 여기 있습니다. JMM은 **가장 약한 하드웨어에서도 성립하도록** 정의되어 있으니, "내 PC에서 잘 되니까"는 근거가 되지 못합니다.

### 1.4 메모리 배리어 — 순서를 강제하는 명령

| 배리어 | 막는 재배치 | 대표 명령 |
| --- | --- | --- |
| LoadLoad | 앞 읽기 ↔ 뒤 읽기 | ARM `dmb ishld` |
| StoreStore | 앞 쓰기 ↔ 뒤 쓰기 | ARM `dmb ishst` |
| LoadStore | 앞 읽기 ↔ 뒤 쓰기 | ARM `dmb ish` |
| **StoreLoad** | 앞 쓰기 ↔ 뒤 읽기 | x86 `mfence` / `lock` 접두 명령, ARM `dmb ish` |

- **StoreLoad이 가장 비쌉니다.** 스토어 버퍼를 비워야 하므로 수십 사이클이 듭니다. x86에서 `volatile` 쓰기가 `lock addl $0, (%rsp)` 같은 **lock 접두 명령(사실상 full fence)** 으로 컴파일되는 이유입니다.
- ARM64(JDK 9+)는 full fence 대신 **`stlr`(store-release) / `ldar`(load-acquire)** 를 씁니다. release/acquire는 "한 방향"만 막으므로 더 쌉니다. 이게 Apple Silicon·ARM 서버에서 `volatile` 비용이 상대적으로 낮은 이유입니다.
- **컴파일러 배리어**도 필요합니다. CPU 배리어만 넣고 JIT가 명령을 옮기면 소용없으므로, 자바에서는 `volatile`·`VarHandle`·`Unsafe` API가 **컴파일러 재배치 금지 + 하드웨어 배리어**를 함께 보장합니다.

> **실무/시험 포인트**: "캐시 일관성 프로토콜이 있는데 왜 배리어가 필요한가?"의 정답은 **"일관성은 한 주소의 값만 맞추고, 순서는 맞추지 않기 때문"** 입니다. 이 한 문장이 1.3~1.4 전체의 요약입니다.

### 1.5 JMM — 하드웨어를 happens-before로 추상화한다

JMM은 "메모리가 어떻게 생겼는지"가 아니라 **"어떤 실행 결과가 허용되는지"** 를 정의합니다(Java 5, JSR-133에서 재정의). 중심 개념이 **happens-before(HB)** 입니다.

> `A happens-before B` ≡ A의 결과(쓰기)가 B에서 **반드시 보인다**. 시간적 선후가 아니라 **가시성 보장 관계**입니다.

| # | 규칙 | 내용 |
| --- | --- | --- |
| 1 | **프로그램 순서** | 한 스레드 안에서 앞 문장 → 뒤 문장 |
| 2 | **모니터 락** | 같은 락의 `unlock` → 이후 `lock` |
| 3 | **volatile** | 같은 volatile 필드의 `write` → 이후 `read` |
| 4 | **스레드 시작** | `Thread.start()` 호출 → 새 스레드의 첫 문장 |
| 5 | **스레드 종료** | 스레드의 모든 문장 → `join()`이 반환된 뒤의 문장 |
| 6 | **인터럽트** | `interrupt()` → 인터럽트된 스레드가 `isInterrupted()`/`InterruptedException`을 관측 |
| 7 | **final 필드** | 생성자에서의 final 필드 초기화 → 그 객체 참조를 얻은 뒤의 읽기 (생성자 종료 시 freeze) |
| 8 | **전이성(transitivity)** | A→B, B→C 이면 A→C |

- **data race의 정의**: 두 스레드가 같은 변수에 접근하고, **최소 하나가 쓰기**이며, **HB로 순서가 정해지지 않은** 경우. JMM은 data race가 있는 프로그램의 결과를 **"각 읽기가 어떤 쓰기의 값이든 볼 수 있다"** 수준으로만 보장합니다(즉 사실상 예측 불가). 반대로 **모든 data race가 제거된 프로그램은 순차 일관성(SC)처럼 동작**한다고 보장합니다 — 이게 "제대로 동기화하면 머리가 아플 필요 없다"는 JMM의 약속입니다.
- **HB는 "최신 값"을 뜻하지 않습니다.** HB가 없으면 오래된 값·새 값·중간값 어느 것이든 허용되고, HB가 있으면 **그 쓰기의 값**이 보입니다. "volatile이면 항상 최신"이라는 말은 편의상 표현일 뿐, 정확히는 **동기화 순서(synchronization order)상 그 변수의 마지막 쓰기**를 봅니다.

**HB 판독 예제 — 이 코드는 무엇을 출력할 수 있는가?**

```java
class Publisher {
    private int data = 0;
    private volatile boolean ready = false;

    void writer() {
        data = 42;        // (1)
        ready = true;     // (2) volatile write
    }

    void reader() {
        if (ready) {              // (3) volatile read
            System.out.println(data);   // (4)
        }
    }
}
```

- `(3)`이 `true`를 봤다면: `(2)` → `(3)`이 HB(규칙 3), `(1)` → `(2)`가 HB(규칙 1), 전이성으로 **`(1)` → `(4)`가 HB** → **`42`가 반드시 출력**됩니다.
- 반대로 `(3)`이 `false`를 보면 아무것도 출력되지 않으며, 그 사실로 `data`에 대해 추론할 수 없습니다.
- **함정**: 순서를 바꿔 `ready = true; data = 42;` 로 쓰면 HB가 `(1)→(2)`가 아니라 `(2)→(1)` 방향이라 아무것도 보장되지 않습니다. **release 저장은 "앞선 쓰기"만 밀어 올려줍니다.** 그래서 "데이터 먼저, 깃발 나중"이 규칙입니다.

**같은 코드, volatile 제거 버전:**

```java
private int data = 0;
private boolean ready = false;   // 평범한 boolean
```

- `ready` 읽기가 `true`를 봐도 `data`는 `0`일 수 있습니다(재배치 + 캐시 사본). 심지어 `ready`가 영원히 `false`로 보일 수도 있습니다(JIT가 루프 안에서 hoisting). **data race가 있으면 JMM은 아무것도 약속하지 않습니다.**

### 1.6 volatile의 정확한 의미 — 두 가지 보장, 세 가지 비보장

| 구분 | 내용 |
| --- | --- |
| ✅ 보장 1 — **가시성** | volatile write → 이후 같은 필드의 volatile read 에 HB. 캐시를 우회/플러시해서 최신값을 읽게 함 |
| ✅ 보장 2 — **재배치 금지** | volatile write는 **release**(앞선 읽기·쓰기를 뒤로 못 보냄), volatile read는 **acquire**(뒤의 읽기·쓰기를 앞으로 못 당김) |
| ❌ 비보장 1 — **원자성** | `count++`, `check-then-act`는 read-modify-write 3단계 → 여전히 race |
| ❌ 비보장 2 — **복합 불변식** | 여러 volatile 필드 사이의 일관된 스냅샷은 보장되지 않음(하나씩 읽으면 서로 다른 시점 값 가능) |
| ❌ 비보장 3 — **순차 일관성(SC)** | "프로그램에 쓴 순서 그대로 모든 코어가 본다"는 보장은 없음(전체 순서는 있으나 실시간 순서와 다를 수 있음) |

- **구현 매핑**:

| 동작 | x86 | ARM64 (JDK 9+) | JMM 의미 |
| --- | --- | --- | --- |
| volatile read | 일반 `mov` (TSO가 이미 막아줌) | `ldar` (load-acquire) | acquire |
| volatile write | `mov` + `lock addl $0,(%rsp)` (full fence) | `stlr` (store-release) | release |
| CAS(`compareAndSet`) | `lock cmpxchg` | `ldaxr/stlxr` 루프 + 배리어 | full barrier |
| `getAcquire`/`setRelease`(VarHandle) | 일반 load / locked store | `ldar`/`stlr` | acquire / release |
| `getOpaque`/`setOpaque` | 일반 load/store | 일반 load/store(+컴파일러 제약) | coherence만, 순서 보장 없음 |

- **읽기는 사실상 무료, 쓰기가 비싸다**는 비대칭을 기억해야 합니다(x86). "volatile이 느리다"는 말은 대개 **쓰기** 이야기이고, 읽기 hot loop에 volatile 읽기를 넣는 것은 대체로 문제가 되지 않습니다. 다만 **쓰기가 잦은 공유 카운터**는 volatile이 곧 캐시 라인 왕복이라 진짜 느립니다(1.8).
- `VarHandle`(Java 9+)은 이 스펙트럼을 직접 고를 수 있게 해줍니다. Java 21 기준으로 `AtomicInteger`·`LongAdder` 내부도 이 계열 API로 구현되어 있습니다.

> **실무/시험 포인트**: 면접에서 "volatile은 원자성을 보장하나요?"라는 질문은 **거의 반드시** 나옵니다. 정답은 "**가시성과 재배치 금지 두 가지만 보장하고, 복합 연산의 원자성은 보장하지 않는다**"입니다. `i++` 예시를 바로 붙이면 신뢰를 얻습니다.

### 1.7 안전한 출판(safe publication) — 객체가 "완성된 모습"으로 보이게 하기

생성 중인 객체를 다른 스레드가 보면, **필드는 기본값인데 참조는 이미 보이는** 상태가 가능합니다(부분 생성 객체). 이걸 막는 것이 안전한 출판입니다.

```java
// ❌ 고전적 double-checked locking (Java 1.4 이하에서 깨짐)
public class Singleton {
    private static Singleton instance;          // volatile 아님

    public static Singleton getInstance() {
        if (instance == null) {
            synchronized (Singleton.class) {
                if (instance == null) {
                    instance = new Singleton(); // ① 메모리 할당 → ② 생성자 실행 → ③ 참조 대입
                }                               //    ②③이 뒤집히면 '미완성 객체'가 노출
            }
        }
        return instance;
    }
}
```

- 원인: `instance = new Singleton()`은 **할당 → 필드 초기화 → 참조 저장** 3단계인데, 참조 저장이 필드 초기화보다 먼저 보일 수 있습니다. 다른 스레드는 `instance != null`을 보고 **필드가 0/null인 객체**를 사용합니다.
- **Java 5(JSR-133) 이후 `volatile`을 붙이면 해결**됩니다. volatile write의 release가 앞선 필드 초기화를 밀어 올리고, volatile read의 acquire가 뒤의 필드 읽기를 막습니다.

```java
// ✅ 방법 1: volatile + DCL (Java 5+)
private static volatile Singleton instance;

// ✅ 방법 2: holder idiom — 클래스 초기화 락이 HB를 만들어 줌(가장 간결, 지연 초기화)
private static class Holder { static final Singleton INSTANCE = new Singleton(); }
public static Singleton getInstance() { return Holder.INSTANCE; }

// ✅ 방법 3: enum — 직렬화·리플렉션 공격까지 방어
public enum Singleton { INSTANCE; }
```

| 출판 방법 | 안전한가 | 근거 |
| --- | --- | --- |
| `static final` 필드(클래스 초기화 시) | ✅ | 클래스 초기화의 HB |
| `volatile` 필드 대입 | ✅ | volatile write→read HB |
| `final` 필드 + 생성자에서 `this` 미노출 | ✅ | final 필드 freeze (규칙 7) |
| `synchronized` 블록 안에서 대입/조회 | ✅ | 모니터 HB |
| `AtomicReference.set` / `ConcurrentHashMap.put` | ✅ | 내부적으로 volatile/락 사용 |
| 일반 필드 대입 후 다른 스레드가 폴링 | ❌ | HB 없음 |

- **`final` 필드의 조건**: 생성자 안에서 `this`를 **밖으로 내보내지 않아야** freeze가 유효합니다. 생성자에서 스레드를 `start()`하거나, 리스너/콜백을 등록하거나, `static` 필드에 `this`를 넣으면 그 순간 부분 생성 객체가 새어 나갑니다.

```java
// ❌ this escape — 생성자에서 스레드에 자신을 넘김
public class Worker {
    private final int limit;
    public Worker(int limit) {
        this.limit = limit;
        new Thread(this::run).start();   // 다른 스레드가 limit=0인 상태를 볼 수 있음
    }
    void run() { /* limit 사용 */ }
}
```

### 1.8 false sharing — 일관성 프로토콜이 성능을 갉아먹는 지점

두 스레드가 **서로 다른 변수**를 쓰는데 그 변수들이 **같은 캐시 라인**에 있으면, 하드웨어는 그것을 "같은 데이터에 대한 경쟁"으로 봅니다. 한 코어가 쓰면 다른 코어의 라인 전체가 무효화되고, 다시 읽을 때 라인 전체를 가져옵니다. **논리적으로는 독립인데 물리적으로는 공유** — 이것이 false sharing입니다.

```java
// ❌ a, b가 같은 64B 라인에 들어감 → 두 코어가 라인 소유권을 계속 뺏는다
final class Counters {
    volatile long a;   // offset 0
    volatile long b;   // offset 8 — 같은 라인
}

// ✅ 패딩으로 서로 다른 라인에 배치 (Java 8 이전의 고전적 회피법)
final class PaddedCounter {
    volatile long value;                 // 8B
    long p1, p2, p3, p4, p5, p6, p7;     // 56B → 총 64B, 다음 객체는 다음 라인
}
```

- **Java 8+에서는 `@Contended`** 를 씁니다. JDK 내부(`LongAdder.Cell`, `Thread`, `Striped64`)는 이미 이 애노테이션이 붙어 있습니다.

```java
// 사용자 클래스에 적용하려면: 컴파일 시 --add-exports java.base/jdk.internal.vm.annotation=ALL-UNNAMED
//                            실행 시 -XX:-RestrictContended 필요
import jdk.internal.vm.annotation.Contended;

@Contended
final class HotCounter {
    volatile long value;
}
```

- **측정 예시(JMH)**: 두 스레드가 1억 번씩 증가할 때, 같은 라인이면 수 초~수십 초, 분리하면 수백 ms 수준으로 갈립니다(플랫폼·코어 수에 따라 편차 큼). **반드시 JMH로 측정**하고, `-prof perfasm`으로 무효화 트래픽을 확인하는 것이 정석입니다.

**LongAdder와 AtomicLong — 같은 "카운터"인데 왜 다른가**

```java
// AtomicLong: 모든 스레드가 CAS로 '하나의 값'을 갱신 → 실패 시 재시도, 같은 라인 경쟁
private final AtomicLong seq = new AtomicLong();

// LongAdder: 스레드별로 분산된 Cell에 갱신, 합계는 조회 시 합산
private final LongAdder hits = new LongAdder();
hits.increment();          // 내부적으로 스레드에 매핑된 Cell에 CAS (경쟁 분산)
long total = hits.sum();   // base + Σ cells — '스냅샷'은 아님
```

| 항목 | `AtomicLong` | `LongAdder` |
| --- | --- | --- |
| 쓰기 경쟁 | 단일 변수 CAS → 경쟁 심하면 재시도 폭발 | Cell 배열로 분산(`Striped64`) → 거의 선형 확장 |
| 읽기(`get`/`sum`) | O(1), 정확한 현재값 | O(cells), **동시 갱신 중에는 근사치** |
| 정확성 | 모든 시점에 정확한 값 | 각 `increment()`는 원자적이나 `sum()`은 원자적 스냅샷 아님 |
| 적합한 곳 | 값이 정확히 일치해야 하는 곳(재고, 시퀀스, ID) | 통계·모니터링 카운터(초당 요청 수, 히트 수) |
| 부적합 | 고경쟁 카운터 | 읽기가 잦고 쓰기가 드문 값, 정확한 합계가 필요한 정산 |

> **실무/시험 포인트**: "처리량 카운터를 왜 `LongAdder`로 바꿨나?"는 좋은 성능 개선 스토리입니다. **답의 구조**는 ① 증상(고경쟁에서 `AtomicLong` CAS 재시도로 CPU 상승) → ② 원인(단일 캐시 라인 경쟁) → ③ 조치(`LongAdder`의 Cell 분산) → ④ 검증(JMH/APM 지표) → ⑤ 트레이드오프(`sum()`의 근사성 때문에 정산용으로는 안 씀)입니다.

### 1.9 하드웨어 시험 포인트 — 캐시 구조와 AMAT 계산

공기업 전산직·정보처리기사에서 MESI보다 자주 나오는 것은 **캐시 구조·성능 계산**입니다. 같이 정리해 둡니다.

**(1) 사상 방식(mapping)**

| 방식 | 구조 | 장점 | 단점 |
| --- | --- | --- | --- |
| 직접 사상(direct mapped) | 블록 → 정확히 1개 라인 | 비교 1회, 가장 빠름·저렴 | **충돌 미스** 많음 |
| 집합 연관(set associative, N-way) | 블록 → N개 중 아무 곳 | 충돌 미스 감소 | 비교 N회, 회로 복잡 |
| 완전 연관(fully associative) | 아무 라인이나 | 충돌 미스 없음 | 비교 전 라인, 고비용(TLB·victim cache에 사용) |

- **집합 수 계산**: `32KB`, 라인 `64B`, 4-way → 총 라인 `32768/64 = 512` → 집합 수 `512/4 = 128` → 인덱스 7비트, 오프셋 6비트, 나머지는 태그.

**(2) 쓰기 정책**

| 정책 | 동작 | 특징 |
| --- | --- | --- |
| write-through | 캐시와 메모리에 동시 기록 | 단순, 일관성 쉬움, 메모리 트래픽 큼 |
| **write-back** | 캐시만 기록, 교체 시 writeback | 트래픽 적음, dirty 관리 필요(MESI의 M 상태) |
| write-allocate | 쓰기 미스 시 라인 먼저 로드 | 이후 같은 라인 쓰기에 유리 |
| no-write-allocate | 쓰기 미스 시 메모리에 바로 씀 | write-through와 결합 |

**(3) AMAT(Average Memory Access Time)**

```text
AMAT = 히트 시간 + 미스율 × 미스 패널티
다단계: AMAT = L1_hit + m1 × (L2_hit + m2 × (L3_hit + m3 × Memory)) + ...
```

- 예제: L1 히트 4사이클, L1 미스율 5%, L2 히트 12사이클, L1 미스 중 L2 미스율 20%, 메모리 200사이클.
  - `AMAT = 4 + 0.05 × (12 + 0.20 × 200) = 4 + 0.05 × 52 = 4 + 2.6 = **6.6사이클**`
- **직관**: 미스율을 절반으로 줄이는 것과 미스 패널티를 절반으로 줄이는 것이 동일한 효과를 냅니다. 그래서 "L1 미스율 1%p 감소"가 큰 개선이 되는 경우가 많습니다.
- **지역성**: 시간 지역성(같은 데이터 재사용) + 공간 지역성(인접 데이터). 배열 순회 순서를 바꾸는 것만으로 성능이 2~10배 달라지는 이유(행 우선 vs 열 우선)입니다.

> **실무 연결**: JPA에서 `List<Order>`를 순회하며 각 `Order`의 `items`를 lazy 로딩하면 N+1로 **메모리 접근이 아니라 네트워크/DB 접근**이 반복됩니다. 캐시 지역성과 계층 구조는 CPU를 넘어 **DB 버퍼 풀·Redis·CDN**까지 같은 원리로 반복됩니다.

---

## 2. 실무 적용 및 주의사항 (Edge Cases)

### 2.1 `volatile`로 `count++` 하지 말 것

```java
private volatile int count = 0;
void inc() { count++; }   // ❌ read → add → write 3단계, 원자성 없음
```

- 두 스레드가 동시에 `0`을 읽고 각각 `1`을 쓰면 최종값은 `1`입니다. **volatile은 "값이 보인다"만 보장**합니다.
- 해결: `AtomicInteger.incrementAndGet()`, `LongAdder.increment()`, 또는 `synchronized`. 재고·잔액처럼 **정확성**이 필요하면 CAS 실패 시 재시도 정책까지 설계합니다.

### 2.2 `volatile` 배열·컬렉션은 "참조"만 보호한다

```java
private volatile int[] arr = new int[10];
arr[0] = 1;    // ❌ 원소 쓰기는 volatile 의미 없음
int v = arr[0]; // ❌ 마찬가지
```

- `volatile`은 **배열 참조 필드**의 읽기/쓰기에만 적용됩니다. 원소 단위 가시성이 필요하면 `AtomicIntegerArray`, `VarHandle.arrayElementVarHandle(...)`, 또는 불변 배열을 통째로 교체(`volatile` 참조 재할당) 방식을 씁니다.
- 같은 이유로 `Collections.synchronizedMap`은 **개별 연산만** 동기화하며, 순회 중 변경은 여전히 위험합니다(→ `ConcurrentHashMap` + `computeIfAbsent`).

### 2.3 `long`/`double`의 비원자성 (JLS 17.7)

- JLS는 **non-volatile `long`/`double`의 읽기·쓰기가 분할(torn)될 수 있다**고 규정합니다. 64비트 JVM에서는 실제로 원자적이지만 **스펙상 보장이 아니므로**, 다른 스레드와 공유하는 64비트 값은 `volatile`이나 `AtomicLong`으로 다뤄야 합니다. (금융권 면접에서 은근히 나오는 포인트)

### 2.4 락을 잡고 쓴 값을 락 없이 읽으면 최신 보장이 없다

```java
private int balance;                       // guarded by this

synchronized void deposit(int amount) { balance += amount; }
int unsafeBalance() { return balance; }    // ❌ 락 없이 읽음 → stale 가능
```

- `synchronized`의 HB는 **같은 락을 잡은 스레드 사이**에만 성립합니다. 읽기 쪽도 락을 잡거나, 필드를 `volatile`로 하거나, `AtomicInteger`로 바꿔야 합니다.
- 실무에서는 "쓰기는 락, 읽기는 그냥" 패턴이 캐시·모니터링 코드에서 자주 나오는데, **정확한 값이 필요 없는 지표**라면 의도적 허용으로 문서화하고, 정산·과금이라면 반드시 락을 통일합니다.

### 2.5 `this` escape와 생성자 안에서의 스레드 시작

- 생성자에서 `Thread.start()`, `Executor.submit()`, 이벤트 리스너 등록, `static` 레지스트리 등록을 하면 **부분 생성 객체**가 노출됩니다. `final` 필드조차 freeze 전에 새어 나가면 무효입니다.
- 해결: 생성은 "조립"만 하고, **별도 `start()`/`init()` 메서드**에서 외부에 공개한 뒤 시작합니다(Spring이라면 `@PostConstruct`나 `ApplicationRunner`).

### 2.6 `@Contended`의 실제 적용 조건

- `jdk.internal.vm.annotation.Contended`는 **컴파일 시 `--add-exports`, 실행 시 `-XX:-RestrictContended`** 가 모두 필요합니다. 하나라도 빠지면 조용히 무시되어 "패딩했는데 왜 안 빨라지지"가 됩니다.
- JDK 내부 클래스(`LongAdder.Cell`, `Thread`)는 이미 적용되어 있으므로, **직접 패딩 클래스를 만들기 전에 표준 라이브러리로 해결되는지** 먼저 확인합니다.
- 캐시 라인 크기는 플랫폼마다 다릅니다(x86·대부분 ARM 64B, Apple Silicon 성능 코어는 128B). 하드코딩한 64B 패딩은 **이식성이 없습니다**.

### 2.7 `LongAdder.sum()`의 시점성

- `sum()`은 `base`와 모든 `Cell`을 순회하며 더합니다. 그 사이 다른 스레드가 갱신하면 **정확한 순간값이 아닌 근사치**입니다. 정산·재고·순번 발급에는 쓰지 않습니다.
- 반대로 `AtomicLong`은 고경쟁에서 CAS 재시도가 폭발해 CPU가 치솟습니다. **"정확성 vs 처리량"** 으로 선택지를 나누는 것이 면접 답변의 뼈대입니다.

### 2.8 JIT가 만드는 함정 — 측정 없이 최적화하지 말 것

- 빈 루프 최적화(dead code elimination), 상수 폴딩, 락 coarsening/elimination 때문에 **마이크로벤치마크가 거짓말**을 합니다. JMH의 `Blackhole`, `@Fork`, `@Warmup`을 쓰고, 가능하면 **실제 서비스 지표(p99, CPU, 캐시 미스)** 로 검증합니다.
- `volatile`을 뺐더니 빨라졌다는 결과가 **JIT가 루프를 통째로 없앤 결과**인 경우가 흔합니다.

### 2.9 "캐시 일관성"과 "내구성(durability)"은 다른 문제

- 캐시 일관성은 **실행 중인 코어들 사이의 가시성**입니다. 전원이 꺼지면 캐시는 사라지고 **디스크에 flush된 것만** 남습니다. DB의 `WAL fsync`, `commit`이 필요한 이유이고, `volatile`이나 MESI와는 무관합니다.
- 비슷하게 **복제 지연(replication lag)** 도 "가시성 지연"이지만 원인이 네트워크·비동기 복제이지 캐시가 아닙니다. 같은 단어("일관성")를 쓰지만 층이 다르므로 답변에서 섞지 않습니다.

### 2.10 락프리는 기본값이 아니다

- `AtomicLong` → `LongAdder` → `@Contended` → 락프리 큐(Disruptor)로 갈수록 **가독성·검증 난이도**가 급격히 올라갑니다. 대부분의 비즈니스 코드에서는 `synchronized`/`ReentrantLock` + 짧은 임계영역이 더 안전하고 충분히 빠릅니다.
- 락프리를 도입할 때는 ① 경쟁이 실제로 병목인지 확인 ② ABA·메모리 재사용 문제 검토 ③ **스트레스 테스트(수십 스레드 × 수백만 회)** 로 검증이 필수입니다.

---

## 3. 기술 면접 / 실전 예상 질문 & 답변 팁

### Q1. MESI 프로토콜을 설명해 보세요. 왜 4개 상태인가요?

- **A.** 캐시 라인의 상태를 Modified/Exclusive/Shared/Invalid로 나눠 사본 간 일관성을 유지하는 스누핑 프로토콜입니다. **M**은 이 캐시만 최신이고 메모리는 구버전(dirty), **E**는 유일한 사본이며 메모리와 동일, **S**는 여러 캐시가 공유하는 clean 상태, **I**는 무효입니다. 4개가 필요한 이유는 **"쓰기 가능 여부"와 "dirty 여부"를 분리**하기 위해서입니다. E가 있으면 다음 쓰기를 버스 트랜잭션 없이 수행할 수 있고, M이 있으면 다른 코어의 읽기 요청에 writeback을 해야 한다는 것을 알 수 있습니다.
- **팁**: 상태 표를 외우기보다 **"E는 쓰기 최적화, M은 writeback 필요 표시"** 라는 역할로 기억하면 전이표가 저절로 나옵니다. 이어서 "S 상태에서 쓰면 BusUpgr로 upgrade miss가 난다"를 덧붙이면 실무 이해도가 드러납니다.

### Q2. 캐시 일관성 프로토콜이 있는데 왜 메모리 배리어가 필요한가요?

- **A.** 일관성 프로토콜은 **하나의 메모리 위치**에 대한 값의 일치만 보장합니다. 명령의 **순서**는 스토어 버퍼와 무효화 큐 때문에 재배치될 수 있고, 특히 x86 TSO도 StoreLoad는 허용하며 ARM은 네 가지 재배치가 모두 가능합니다. 그래서 "A를 쓴 뒤 B를 썼다"를 다른 코어가 같은 순서로 보게 하려면 **배리어(또는 acquire/release)** 가 필요합니다. 자바에서는 JMM의 happens-before가 이 역할을 하고, `volatile`·`synchronized`·`VarHandle`이 하드웨어 배리어로 컴파일됩니다.
- **팁**: "coherence ≠ consistency"를 첫 문장에 두면 감점이 없습니다. 리트머스 테스트(`x=1; r1=y;` / `y=1; r2=x;`)를 말로 재현하면 설득력이 크게 올라갑니다.

### Q3. `volatile`은 무엇을 보장하고 무엇을 보장하지 않나요?

- **A.** ① **가시성**: volatile write 이후의 volatile read는 그 값을 봅니다(HB). ② **재배치 금지**: write는 release, read는 acquire로 앞뒤 접근의 이동을 막습니다. 보장하지 않는 것은 ③ **원자성**(`count++`는 여전히 race), ④ 여러 volatile 필드의 **일관된 스냅샷**, ⑤ **순차 일관성**. 구현은 x86에서 읽기는 일반 로드, 쓰기는 `lock` 접두 명령이고, ARM64에서는 `ldar`/`stlr`입니다.
- **팁**: "두 개 보장, 세 개 비보장"으로 번호를 붙여 말하면 구조가 명확합니다. 마지막에 "그래서 카운터는 `AtomicInteger`/`LongAdder`를 씁니다"로 실무 연결을 붙입니다.

### Q4. 다음 코드에서 `reader`가 `0`을 출력할 수 있나요?

```java
private int data = 0;
private volatile boolean ready = false;

void writer() { data = 42; ready = true; }
void reader() { if (ready) System.out.println(data); }
```

- **A.** `42`만 출력됩니다. `ready`가 `true`로 관측되면 volatile write→read HB가 성립하고, 프로그램 순서로 `data = 42` → `ready = true`가 HB이므로 전이성에 의해 `data = 42` → `data` 읽기가 HB입니다. 단, **순서를 뒤집어 `ready = true; data = 42;`로 쓰면 보장이 사라집니다** — release는 앞선 쓰기만 밀어 올리기 때문입니다.
- **팁**: 면접관이 순서를 바꿔 다시 물으면 이때 "release/acquire의 방향성"을 설명할 기회입니다. 이 꼬리질문이 나오면 답변의 절반은 이미 맞힌 것입니다.

### Q5. double-checked locking은 왜 깨지고, 어떻게 고치나요?

- **A.** `instance = new Singleton()`이 **할당 → 생성자 실행 → 참조 대입**으로 나뉘는데, 참조 대입이 생성자 실행보다 먼저 보이면 다른 스레드가 **필드가 초기화되지 않은 객체**를 사용합니다. Java 5 이전에는 `volatile`의 의미가 재정의 전이라 이 문제를 막을 수 없었고, JSR-133 이후 `volatile`을 붙이면 해결됩니다. 대안은 **holder idiom**(클래스 초기화 락의 HB)이나 **enum 싱글턴**입니다.
- **팁**: "Java 5 이전에는 volatile로도 못 막았다"는 사실을 넣으면 깊이가 드러납니다. 이어서 "실무에서는 Spring 빈 컨테이너가 싱글턴을 관리하므로 직접 DCL을 쓸 일은 드물다"로 마무리하면 실무 감각도 전달됩니다.

### Q6. `synchronized`, `volatile`, `AtomicInteger`, `LongAdder`를 언제 각각 쓰나요?

- **A.** **volatile**: 상태 플래그·설정값처럼 **단일 쓰기/다수 읽기**이고 복합 연산이 없는 경우. **synchronized**: 여러 필드의 **불변식**을 함께 지켜야 하거나 임계영역이 짧고 경쟁이 크지 않은 경우. **AtomicInteger**: 단일 변수 read-modify-write가 필요하고 **정확한 값**이 중요한 경우(재고, 시퀀스). **LongAdder**: **고경쟁 통계 카운터**로 처리량이 중요하고 `sum()`의 근사성을 허용할 수 있는 경우.
- **팁**: 표로 답하면 속도가 붙습니다. 마지막에 "락프리는 측정으로 이득이 증명될 때만"이라는 원칙을 붙이면 시니어 관점이 됩니다.

### Q7. false sharing이 무엇이고, 어떻게 줄이나요?

- **A.** 서로 다른 변수가 같은 캐시 라인에 있어, 한 코어의 쓰기가 다른 코어의 라인 전체를 무효화하는 현상입니다. 논리적으로 독립인데 물리적으로 공유되어 캐시 라인 소유권 이동이 반복됩니다. 줄이는 방법은 **패딩으로 다른 라인에 배치**, `@Contended`, **스레드별 분산 구조(`LongAdder`의 Cell striping)** 입니다. 측정은 JMH로 하고, `perfasm`으로 무효화 트래픽을 확인합니다.
- **팁**: "캐시 라인 64B"라는 숫자와 "Apple Silicon은 128B"라는 이식성 이슈를 붙이면 실제로 다뤄본 사람의 답이 됩니다.

### Q8. x86과 ARM의 메모리 모델 차이가 실무에 어떤 영향을 주나요?

- **A.** x86은 TSO라 StoreLoad만 재배치되고, ARM64는 네 가지 재배치가 모두 허용되는 weak 모델입니다. 따라서 **x86에서 통과하던 data race 코드가 ARM 서버·Apple Silicon에서만 깨질 수 있습니다**. JMM은 가장 약한 하드웨어에서도 성립하도록 정의되어 있어, **JMM을 지키면 이식성 문제가 없습니다.** 반대로 `Unsafe`나 무동기화 공유 상태를 쓰면 플랫폼 종속 버그가 됩니다.
- **팁**: "내 PC에서 되니까"가 왜 위험한지 한 줄로 정리해 두면 좋습니다. 최근 ARM 서버(Graviton) 전환이 늘어난 점을 언급하면 시의성도 있습니다.

### Q9. (공기업 전산직) 32KB 4-way 캐시, 라인 64B일 때 집합 수와 AMAT를 계산해 보세요.

- **A.** 총 라인 수 = `32KB / 64B = 512`, 집합 수 = `512 / 4 = 128`개, 인덱스 7비트·오프셋 6비트. AMAT는 `히트 시간 + 미스율 × 미스 패널티`이고, 다단계는 `L1_hit + m1 × (L2_hit + m2 × 메모리)`로 계산합니다. L1 4사이클·미스 5%, L2 12사이클·(L1 미스 중) 미스 20%, 메모리 200사이클이면 `4 + 0.05 × (12 + 0.2 × 200) = 6.6사이클`입니다.
- **팁**: 계산 문제는 **단위와 "누구의 미스율인지"** 를 먼저 표시하고 풀면 실수가 줄어듭니다. 답을 쓴 뒤 "미스율과 미스 패널티 중 어느 쪽을 줄이는 게 효과적인가"를 한 줄 덧붙이면 서술형에서 차이가 납니다.

### Q10. 안전한 출판(safe publication) 방법을 아는 대로 말해 보세요.

- **A.** ① `static final`(클래스 초기화 HB) ② `volatile` 필드 대입 ③ `final` 필드 + 생성자에서 `this` 미노출(freeze) ④ `synchronized` 블록 안 대입/조회 ⑤ `AtomicReference.set`·`ConcurrentHashMap.put` 같은 `java.util.concurrent` 수단입니다. 반대로 일반 필드에 대입하고 다른 스레드가 폴링하는 방식은 HB가 없어 부분 생성 객체를 볼 수 있습니다.
- **팁**: "생성자에서 `this`를 새게 하면 `final`도 무력해진다"는 예외를 붙이면 암기 답변과 구분됩니다.

---

## 4. 한 장 요약

| 계층 | 질문 | 답 | 자바에서의 대응 |
| --- | --- | --- | --- |
| 하드웨어 | 사본 값이 왜 갈라지나 | 코어별 캐시 | — |
| 프로토콜 | 값을 어떻게 맞추나 | MESI/MOESI, 스누핑/디렉터리 | — |
| 순서 | 왜 순서가 뒤집히나 | 스토어 버퍼·무효화 큐 | JMM happens-before |
| 언어 | 순서를 어떻게 강제하나 | 배리어(`mfence`, `ldar/stlr`) | `volatile`, `synchronized`, `VarHandle`(acquire/release) |
| 출판 | 객체가 왜 미완성으로 보이나 | 재배치 | `final`, `volatile`, holder, j.u.c |
| 성능 | 왜 독립 변수인데 느린가 | 캐시 라인 공유 | 패딩, `@Contended`, `LongAdder` |
| 내구성 | 재시작하면 왜 사라지나 | 캐시 ≠ 디스크 | WAL/fsync(별개 계층) |

> **마지막 한 줄**: "**일관성은 값을 맞추고, 메모리 모델은 순서를 맞춘다. 공유 가변 상태는 동기화로 감싸고, 최적화는 측정으로 증명한다.**"

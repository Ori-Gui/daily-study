# [2026-12-07] 최단경로 알고리즘 3종 — 다익스트라·벨만-포드·플로이드-워셜: 음수 간선에서 갈리는 이유, 우선순위 큐 지연 삭제, INF 오버플로와 경로 복원

> **한 줄 핵심 요약**: 세 알고리즘의 차이는 "무엇을 확정하고 언제 확정하는가"에서 나온다. 다익스트라는 **가장 가까운 노드를 확정하고 다시 보지 않으므로** 음수 간선이 하나라도 있으면 틀리고(반례가 존재), 벨만-포드는 **모든 간선을 V-1번 완화**해 음수 간선을 허용하며 V번째 완화가 성공하면 음수 사이클로 판정한다. 플로이드-워셜은 **경유지 k를 최외곽 루프**에 두는 DP로 모든 쌍을 O(V³)에 구한다. 실무·코딩테스트에서 실제로 틀리는 지점은 알고리즘 선택보다 `INF` 값 오버플로, 우선순위 큐의 지연 삭제(stale entry) 미처리, 플로이드-워셜의 루프 순서, `d[i][i] = 0` 초기화 누락이다.

---

## 1. 개념 및 동작 원리

### 1.1 세 알고리즘은 같은 문제를 푸는 대안이 아니다

| 항목 | 다익스트라 | 벨만-포드 | 플로이드-워셜 |
| --- | --- | --- | --- |
| 구하는 것 | 단일 출발점 → 모든 노드 | 단일 출발점 → 모든 노드 | 모든 쌍 (i → j) |
| 음수 간선 | **불가**(결과가 틀림) | 허용 | 허용 |
| 음수 사이클 | 감지 불가 | **감지 가능** | `d[i][i] < 0`으로 감지 |
| 시간 복잡도 | `O((V+E) log V)` (이진 힙) | `O(V·E)` | `O(V³)` |
| 공간 복잡도 | `O(V+E)` | `O(V+E)` | `O(V²)` |
| 유리한 그래프 | 희소 그래프, 가중치 ≥ 0 | 희소 + 음수 간선 | 밀집 그래프, 전 쌍 필요 |
| 핵심 아이디어 | 그리디(확정 노드의 거리는 최종값) | 완화의 반복(V-1회) | DP(경유지 집합 확장) |

- 선택 기준은 두 축뿐이다. **가중치가 음수인가**, **한 출발점인가 모든 쌍인가**.
- 음수 간선이 없고 한 출발점이면 다익스트라다. 음수 간선이 있으면 벨만-포드다. 전 쌍이 필요하면 `V`가 작을 때만 플로이드-워셜이고, `V`가 크면 희소 그래프에서는 출발점마다 다익스트라(`O(V·E log V)`)나 존슨 알고리즘이 낫다.

```text
가중치에 음수가 있는가?
├─ 아니오 → 출발점이 하나인가?
│          ├─ 예  → 다익스트라 O((V+E) log V)
│          └─ 아니오 → V ≤ 400 정도면 플로이드-워셜 O(V³)
│                     아니면 출발점마다 다익스트라
└─ 예    → 음수 사이클을 찾아야 하는가?
           ├─ 예  → 벨만-포드 (또는 전 쌍이면 플로이드-워셜 d[i][i])
           └─ 아니오(단순 최단거리) → 벨만-포드, 또는 존슨(재가중 후 다익스트라)
```

- `V ≤ 400`이라는 숫자는 감이 아니라 계산이다. `V³`이 1초 안에 도는 규모가 대략 1억 회 전후이고, `400³ = 6.4×10⁷`이다. `V = 1000`이면 `10⁹`이라 사실상 불가능하다.

### 1.2 다익스트라: 확정한 노드는 다시 보지 않는다

동작은 세 줄로 요약된다.

1. 아직 확정되지 않은 노드 중 `dist`가 가장 작은 노드 `u`를 꺼낸다.
2. `u`를 **확정**한다(더 짧아질 수 없다고 선언).
3. `u`의 모든 간선 `(u, v, w)`에 대해 `dist[u] + w < dist[v]`이면 갱신(완화)한다.

핵심은 2번이다. `u`를 확정하는 근거는 **아직 남은 모든 경로가 `u`까지의 거리보다 길거나 같다**는 것이다. 남은 경로는 "지금까지의 거리 + 가중치"인데, 가중치가 모두 0 이상이면 뒤로 갈수록 거리가 줄어들 수 없다. 그래서 "가장 짧은 미확정 노드"를 꺼내면 그 값이 최종값이 된다.

#### 음수 간선에서 왜 깨지는가

반례 하나면 충분하다.

```text
A --1--> B
A --2--> C
C --(-2)--> B
```

- 시작 `A`. `dist = [A:0, B:1, C:2]`.
- 가장 작은 미확정 노드는 `B(1)`. **확정**하고 다시 보지 않는다.
- 다음은 `C(2)`. `C → B` 완화를 시도하면 `2 + (-2) = 0 < 1`이지만, `B`는 이미 확정이라 갱신하지 않는다(구현에 따라 갱신해도 확정 표시 때문에 재전파되지 않는다).
- 정답은 `A → C → B = 0`인데 결과는 `1`. **확정 시점의 근거("가중치가 음수일 수 없다")가 무너졌기 때문**이다.

즉 다익스트라의 전제는 "간선 가중치가 비음수"이며, 이는 구현 세부가 아니라 **정당성의 조건**이다. 면접에서 "다익스트라에 음수 간선이 있으면?"이라고 물으면 "무한 루프"가 아니라 **"그리디 확정이 성립하지 않아 오답이 나온다"** 가 정확한 답이다. 무한 루프는 음수 **사이클**이 있을 때 벨만-포드 계열에서 생기는 현상이다.

### 1.3 벨만-포드: V-1번 완화와 음수 사이클 판정

- 최단경로는 **사이클을 포함하지 않는다**(음수 사이클이 없고 양수·0 사이클은 빼는 게 이득). 따라서 최단경로의 간선 수는 최대 `V-1`개다.
- 벨만-포드는 "간선 `k`개를 써서 갈 수 있는 최단거리"를 `k = 1 … V-1`까지 순서대로 구한다. 한 라운드에서 **모든 간선**을 완화하면, 그 라운드가 끝날 때 `dist`는 "간선 `k`개 이하로 갈 수 있는 최단거리"가 된다.
- `V-1` 라운드 후에도 완화가 성공한다면, 최단경로가 `V`개 이상의 간선을 쓴다는 뜻이고, 이는 **음수 사이클이 존재해 돌수록 짧아지는 경로가 있다**는 뜻이다. 이것이 음수 사이클 판정의 원리다.

```text
for k in 1..V-1:
    changed = false
    for (u, v, w) in edges:
        if dist[u] != INF and dist[u] + w < dist[v]:
            dist[v] = dist[u] + w
            changed = true
    if not changed: break          # 조기 종료(최적화)

# 음수 사이클 판정: 한 번 더 완화
for (u, v, w) in edges:
    if dist[u] != INF and dist[u] + w < dist[v]:
        → 음수 사이클 존재
```

- 조기 종료는 정답에 영향이 없고, `changed == false`인 라운드 이후는 상태가 변하지 않으므로 안전하다.
- **음수 사이클에서 "도달 가능한" 노드만 문제가 된다.** 출발점에서 갈 수 없는 노드(`dist == INF`)의 음수 사이클은 최단거리에 영향을 주지 않으므로 `dist[u] != INF` 조건이 필수다.
- 벨만-포드의 변형인 SPFA(큐 기반)는 평균적으로 빠르지만 최악은 여전히 `O(V·E)`이고, 음수 사이클 판정을 위해 "노드가 큐에 들어간 횟수 ≥ V"를 세는 방식이라 구현 실수가 잦다. 코딩테스트에서는 정직한 `O(V·E)` 루프가 안전하다.

### 1.4 플로이드-워셜: 경유지 k가 최외곽 루프여야 하는 이유

점화식은 다음과 같다.

```text
d[i][j] = min( d[i][j], d[i][k] + d[k][j] )
```

여기서 `k`는 "경유를 허용하는 노드의 집합을 `{1..k}`로 확장한다"는 의미다. 즉 `d[i][j]`는 k번째 라운드가 끝날 때 "경유지로 `1..k`만 쓰는 최단거리"다. 그래야 `d[i][k]`와 `d[k][j]`가 **이미 k-1 라운드까지 반영된 값**을 쓸 수 있다.

- 만약 `k`를 최외곽이 아니라 안쪽에 두면(`for i, for j, for k`), `d[i][k] + d[k][j]`를 계산하는 시점의 값이 이번 라운드에서 막 갱신된 값일 수도, 아닐 수도 있어 **같은 경유지를 여러 번 쓰는 경로**가 섞인다. 결과가 입력 순서에 의존하는 오답이 된다. 세 루프가 모두 `V`번 도는 것은 같아서 **시간복잡도는 그대로 `O(V³)`인데 답만 틀리는** 형태라, 테스트에서 조용히 틀리기 쉽다.

#### 음수 사이클 감지

- `V`가 최외곽까지 다 돈 뒤 `d[i][i] < 0`인 `i`가 있으면 음수 사이클이 있다(자기 자신으로 돌아오는 비용이 음수).
- 추가로 `d[i][k] + d[k][j]`가 음수가 되는 쌍은 "음수 사이클을 지나는 경로"이므로, 그 쌍의 최단거리는 정의되지 않는다. 실무에서는 `-INF` 같은 별도 표시로 구분한다.

### 1.5 우선순위 큐 다익스트라의 실제 비용

- 이진 힙 기준 `O((V+E) log V)`다. 배열 스캔으로 최소값을 찾는 구현은 `O(V² + E)`이고, **간선이 `V²`에 가까운 밀집 그래프에서는 배열 구현이 더 빠를 수 있다**(힙 연산 오버헤드가 큼). "다익스트라는 무조건 힙"이 아니다.
- 자바의 `PriorityQueue`에는 `decrease-key`가 없다. 그래서 관례적으로 **갱신할 때마다 새 항목을 넣고, 꺼낼 때 이미 지난 값이면 버리는 지연 삭제(lazy deletion)** 를 쓴다. 항목이 최대 `E`번 들어갈 수 있으므로 엄밀히는 `O(E log E)`지만, `log E ≤ 2 log V`라 실무 표기는 `O(E log V)`로 통용된다.
- 지연 삭제 구현에서 흔한 착각: **`visited` 배열로 "처리 완료"만 표시하는 것으로는 부족하다.** 스테일 항목을 거르는 조건(`cur.dist > dist[cur.node]`)이 있어야 한다. 둘 다 넣으면 더 확실하지만, 스테일 검사만으로도 정확성은 유지된다.

---

## 2. 실무 적용 및 주의사항 (Edge Cases)

### 2.1 자바 구현: 다익스트라 (우선순위 큐 + 경로 복원)

```java
// 파일 경로: src/main/java/com/example/study/graph/Edge.java
package com.example.study.graph;

/** 인접 리스트의 간선. 가중치는 음수를 허용하지 않지만, 타입은 재사용을 위해 long으로 둔다. */
public record Edge(int to, long weight) {
}
```

```java
// 파일 경로: src/main/java/com/example/study/graph/Dijkstra.java
package com.example.study.graph;

import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;
import java.util.PriorityQueue;

/**
 * 음수 간선이 없는 그래프의 단일 출발점 최단경로.
 * - dist: long[] (int로 두면 가중치 합에서 오버플로가 난다)
 * - prev: 경로 복원용 직전 노드
 */
public final class Dijkstra {

    /** INF는 "더해도 넘치지 않는" 값이어야 한다. Long.MAX_VALUE를 쓰면 완화 조건에서 오버플로가 난다. */
    private static final long INF = Long.MAX_VALUE / 4;

    private record State(long dist, int node) implements Comparable<State> {
        @Override
        public int compareTo(State other) {
            return Long.compare(this.dist, other.dist);   // dist - other.dist 로 쓰면 오버플로 위험
        }
    }

    private final List<List<Edge>> graph;
    private final long[] dist;
    private final int[] prev;

    public Dijkstra(int nodeCount, List<List<Edge>> graph) {
        this.graph = graph;
        this.dist = new long[nodeCount];
        this.prev = new int[nodeCount];
        Arrays.fill(dist, INF);
        Arrays.fill(prev, -1);
    }

    public void run(int start) {
        dist[start] = 0L;
        PriorityQueue<State> pq = new PriorityQueue<>();
        pq.offer(new State(0L, start));

        while (!pq.isEmpty()) {
            State cur = pq.poll();

            // 지연 삭제: 이미 더 짧은 값으로 갱신된 노드의 스테일 항목은 버린다.
            if (cur.dist() > dist[cur.node()]) {
                continue;
            }

            for (Edge edge : graph.get(cur.node())) {
                long next = cur.dist() + edge.weight();
                if (next < dist[edge.to()]) {
                    dist[edge.to()] = next;
                    prev[edge.to()] = cur.node();
                    pq.offer(new State(next, edge.to()));   // decrease-key 대신 새 항목 삽입
                }
            }
        }
    }

    /** 도달 불가면 빈 리스트. 경로는 start → ... → target 순서. */
    public List<Integer> path(int start, int target) {
        if (dist[target] == INF) {
            return List.of();
        }
        List<Integer> reversed = new ArrayList<>();
        for (int node = target; node != -1; node = prev[node]) {
            reversed.add(node);
        }
        List<Integer> path = new ArrayList<>(reversed.size());
        for (int i = reversed.size() - 1; i >= 0; i--) {
            path.add(reversed.get(i));
        }
        return path;
    }

    public long distance(int target) {
        return dist[target];
    }
}
```

- `INF = Long.MAX_VALUE`로 두고 `dist[u] + w`를 계산하면 **음수로 넘어가** 모든 완화 조건이 참이 되고, 거리·경로가 전부 망가진다. `Long.MAX_VALUE / 4`(약 2.3×10¹⁸)처럼 "최대 가중치 합보다 크고, 두 번 더해도 넘치지 않는" 값을 쓴다. `int` 그래프라도 `long` 거리를 쓰는 이유가 여기에 있다(가중치 10⁹ × 200,000 간선 = 2×10¹⁴).
- `compareTo`를 `(int)(this.dist - other.dist)`로 쓰는 것도 같은 함정이다. `Long.compare`를 쓴다.
- 자기 자신으로 가는 간선(self-loop)은 `next = dist[u] + w ≥ dist[u]`라 자연히 무시된다(가중치 음수면 무한 개선이 되지만, 다익스트라에서는 음수 자체가 전제 위반).

### 2.2 자바 구현: 벨만-포드 (음수 사이클 검출 포함)

```java
// 파일 경로: src/main/java/com/example/study/graph/BellmanFord.java
package com.example.study.graph;

import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;

/**
 * 음수 간선을 허용하는 단일 출발점 최단경로 + 음수 사이클 검출.
 * edges는 (from, to, weight) 방향 간선 목록이다.
 */
public final class BellmanFord {

    private static final long INF = Long.MAX_VALUE / 4;

    public record DirectedEdge(int from, int to, long weight) {
    }

    public record Result(long[] dist, int[] prev, boolean hasNegativeCycle, int cycleNode) {
    }

    public static Result solve(int nodeCount, List<DirectedEdge> edges, int start) {
        long[] dist = new long[nodeCount];
        int[] prev = new int[nodeCount];
        Arrays.fill(dist, INF);
        Arrays.fill(prev, -1);
        dist[start] = 0L;

        int lastUpdated = -1;
        for (int round = 0; round < nodeCount - 1; round++) {
            lastUpdated = -1;
            for (DirectedEdge edge : edges) {
                // dist[from] == INF 인 간선을 완화하면 INF + w 가 INF 보다 작아지는 경우가 생긴다
                if (dist[edge.from()] == INF) {
                    continue;
                }
                long candidate = dist[edge.from()] + edge.weight();
                if (candidate < dist[edge.to()]) {
                    dist[edge.to()] = candidate;
                    prev[edge.to()] = edge.from();
                    lastUpdated = edge.to();
                }
            }
            if (lastUpdated == -1) {
                break;                     // 더 이상 개선 없음 → 조기 종료
            }
        }

        // V번째 완화가 성공하면 음수 사이클이 있다. 그 노드에서 prev를 V번 따라가면 사이클 위의 노드에 닿는다.
        int cycleNode = -1;
        for (DirectedEdge edge : edges) {
            if (dist[edge.from()] == INF) {
                continue;
            }
            if (dist[edge.from()] + edge.weight() < dist[edge.to()]) {
                cycleNode = edge.to();
                break;
            }
        }

        if (cycleNode == -1) {
            return new Result(dist, prev, false, -1);
        }

        // prev를 V번 거슬러 올라가면 반드시 사이클 안으로 들어간다(경로 길이 상한이 V-1이므로).
        int node = cycleNode;
        for (int i = 0; i < nodeCount; i++) {
            node = prev[node];
        }
        return new Result(dist, prev, true, node);
    }

    /** 사이클 위 노드를 시작으로 prev를 따라가며 사이클을 복원한다(디버깅·리포트용). */
    public static List<Integer> cycle(int nodeCount, int[] prev, int cycleNode) {
        List<Integer> cycle = new ArrayList<>();
        int node = cycleNode;
        do {
            cycle.add(node);
            node = prev[node];
        } while (node != cycleNode && cycle.size() <= nodeCount);
        cycle.add(cycleNode);
        return cycle;
    }
}
```

- `dist[from] == INF` 검사를 빼면, `INF + (-5) < INF`가 참이라 **도달 불가능한 노드까지 거리값이 채워지고** 음수 사이클 판정이 오탐한다. 벨만-포드에서 가장 흔한 버그다.
- 무방향 그래프에 음수 간선이 하나라도 있으면 `u→v`와 `v→u`가 모두 존재해 **항상 음수 사이클**이 된다. "무방향 + 음수 가중치"는 문제 설정 자체가 모순이다.

### 2.3 자바 구현: 플로이드-워셜 (경로 복원 포함)

```java
// 파일 경로: src/main/java/com/example/study/graph/FloydWarshall.java
package com.example.study.graph;

import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;

/**
 * 모든 쌍 최단경로. 노드 수 V가 작을 때(대략 400 이하)만 쓴다.
 * next[i][j]는 i→j 경로에서 i 다음에 오는 노드다.
 */
public final class FloydWarshall {

    private static final long INF = Long.MAX_VALUE / 4;

    private final long[][] dist;
    private final int[][] next;

    public FloydWarshall(int nodeCount) {
        this.dist = new long[nodeCount][nodeCount];
        this.next = new int[nodeCount][nodeCount];
        for (int i = 0; i < nodeCount; i++) {
            Arrays.fill(dist[i], INF);
            Arrays.fill(next[i], -1);
            dist[i][i] = 0L;              // 자기 자신은 0. 이 초기화를 빼면 d[i][i]가 INF로 남는다
            next[i][i] = i;
        }
    }

    /** 같은 쌍에 간선이 여러 개면 최소값만 남긴다. */
    public void addEdge(int from, int to, long weight) {
        if (weight < dist[from][to]) {
            dist[from][to] = weight;
            next[from][to] = to;
        }
    }

    public void run() {
        int n = dist.length;
        for (int k = 0; k < n; k++) {                 // 경유지가 최외곽이어야 한다
            for (int i = 0; i < n; i++) {
                if (dist[i][k] == INF) {
                    continue;                          // i → k 불가면 k를 경유할 수 없다
                }
                for (int j = 0; j < n; j++) {
                    if (dist[k][j] == INF) {
                        continue;
                    }
                    long candidate = dist[i][k] + dist[k][j];
                    if (candidate < dist[i][j]) {
                        dist[i][j] = candidate;
                        next[i][j] = next[i][k];       // i에서 k로 가는 첫 걸음을 물려받는다
                    }
                }
            }
        }
    }

    public boolean hasNegativeCycle() {
        for (int i = 0; i < dist.length; i++) {
            if (dist[i][i] < 0) {
                return true;
            }
        }
        return false;
    }

    public long distance(int from, int to) {
        return dist[from][to];
    }

    /** 도달 불가면 빈 리스트. next[i][j] == -1 이면 경로가 없다. */
    public List<Integer> path(int from, int to) {
        if (next[from][to] == -1) {
            return List.of();
        }
        List<Integer> path = new ArrayList<>();
        path.add(from);
        int cur = from;
        while (cur != to) {
            cur = next[cur][to];
            path.add(cur);
        }
        return path;
    }
}
```

- `d[i][i] = 0`을 빼면 "경유 없이 자기 자신"이 `INF`로 남아, `i → j`의 최단경로가 `i`를 경유하는 형태로만 갱신되거나 아예 갱신되지 않는다.
- 메모리는 `V² × 8바이트`(long) + `V² × 4바이트`(int next)다. `V = 500`이면 약 3MB, `V = 5000`이면 약 300MB로 실패한다. `next` 배열은 경로 복원이 필요 없으면 빼야 한다.
- `next[i][j] = next[i][k]`가 경로 복원의 핵심이다. `i→k`의 첫 걸음이 곧 `i→j`(k 경유)의 첫 걸음이다.

### 2.4 0-1 BFS, A*, DAG 최단경로 — 다익스트라의 대체재

| 상황 | 선택 | 복잡도 | 비고 |
| --- | --- | --- | --- |
| 가중치가 0 또는 1뿐 | 0-1 BFS (`ArrayDeque`) | `O(V+E)` | 힙 대신 덱의 앞/뒤에 넣는 것으로 정렬 유지 |
| 음수 없음 + 정점이 DAG | 위상정렬 후 완화 | `O(V+E)` | 위상 순서 1회 통과로 종료 |
| 격자/게임 길찾기, 목적지 방향 편향 | A* | 평균적으로 다익스트라보다 빠름 | 휴리스틱이 **허용적(admissible)** 이어야 최적 |
| 간선 수가 적고 음수 있음 | 벨만-포드 | `O(V·E)` | |
| 전 쌍, 희소, 음수 있음 | 존슨(벨만-포드 재가중 + 다익스트라) | `O(V·E + V·E log V)` | 신규 간선 가중치 `w + h(u) - h(v) ≥ 0` |

- **DAG 최단경로**는 실무에서 자주 놓친다. 작업 의존 그래프(빌드 스테이지, 워크플로 DAG)는 사이클이 없으므로 위상정렬만 하면 `O(V+E)`다. `N`이 큰 파이프라인에서 힙 다익스트라를 돌릴 이유가 없다.
- **A\*의 허용성**: 휴리스틱 `h(n)`이 "실제 남은 거리"를 과대평가하지 않아야(admissible) 최적 경로를 보장한다. 유클리드 거리는 허용적, 맨해튼 거리는 4방향 이동에서 허용적이지만 대각 이동이 허용되면 과대평가가 되어 최적이 깨진다.

### 2.5 실무 사례 1: 환율 차익거래 — 음수 사이클의 실제 용도

- 환율 `rate(A→B)`를 가중치 `w = -log(rate)`로 변환하면, 환전을 반복해 이득을 보는 경로는 `Σ w < 0`, 즉 **음수 사이클**이 된다. 벨만-포드로 탐지하는 것이 교과서적 응용이다.
- 주의: 부동소수점 오차 때문에 `-1e-12` 수준의 가짜 음수 사이클이 생긴다. 실무에서는 통화별 로그 환율을 `long` 마이크로 단위로 스케일링하거나, 판정 임계값(`sum < -1e-9`)을 둔다.
- 같은 구조가 "수수료 포함 최소 비용 경로", "포인트 전환 최적 경로"에도 그대로 쓰인다.

### 2.6 실무 사례 2: 배차·경로 탐색에서 가중치가 시간에 따라 변할 때

- 도로망에서 간선 가중치가 실시간 교통 상황으로 바뀌면 **시간 의존(time-dependent) 그래프**가 된다. 다익스트라를 그대로 쓰려면 **비추월(non-overtaking, FIFO) 조건**이 필요하다. "더 늦게 출발하면 더 늦게 도착한다"가 성립해야 그리디 확정이 유지된다.
- 대중교통처럼 "다음 배차 시각까지 대기" 모델은 FIFO가 성립하지만, "정체가 풀려서 나중 출발이 더 빨리 도착"하는 모델은 FIFO가 깨진다. 이때는 단순 다익스트라가 최적을 보장하지 않으므로, 시간 확장 그래프(time-expanded network)나 라벨 설정(label-setting) 알고리즘을 쓴다.
- **동시성 주의**: 경로 탐색 중에 간선 가중치 테이블이 갱신되면, 한 번의 탐색이 서로 다른 시점의 가중치를 섞어 읽어 **존재하지 않는 경로**를 만들 수 있다. 실무에서는 (1) 요청 시작 시점의 가중치 스냅샷(버전 번호나 `asOf` 타임스탬프)을 고정해 읽거나, (2) 읽기 전용 복제본/인메모리 그래프 사본을 만들어 계산하고, (3) 결과 캐시는 `graphVersion`을 키에 포함해 갱신 시 자연히 무효화한다. 경로 결과 자체는 시간에 따라 바뀌는 것이 정상이므로 멱등성을 요구하지 않는다.
- **캐시 설계**: "한 출발지 → 모든 목적지" 최단경로 트리(SSSP tree)를 캐시하면 목적지별 요청을 `O(1)` 조회로 처리할 수 있다. 대신 그래프가 바뀌면 트리 전체가 무효이므로, 갱신 빈도가 높은 그래프에서는 부분 무효화가 불가능해 TTL이 짧아진다. 이 트레이드오프가 실시간 배차 시스템의 핵심 설계 포인트다.

### 2.7 실무 사례 3: 마이크로서비스 호출 지연 최단경로의 함정

- "호출 그래프에서 p99 지연이 최소인 경로"를 다익스트라로 구하는 발상을 하기 쉽다. 그러나 **지연은 합으로 더해지지 않는다.** 서비스 A의 p99와 B의 p99를 동시에 만족할 확률은 0.01 × 0.01이고, 전체 p99는 각 구간 p99의 합보다 작다(독립 가정 시).
- 또 재시도·타임아웃·서킷브레이커가 있는 실제 호출은 간선 가중치가 고정값이 아니고, **데드라인 예산 배분** 문제에 가깝다. 최단경로 알고리즘보다 호출 예산·재시도 상한·폴백 설계가 우선이다. 면접에서 이 주제가 나오면 "그래프 알고리즘으로 접근하기 전에 지연이 합성 가능한지부터 따진다"고 답하는 편이 정확하다.

### 2.8 코딩테스트에서 실제로 틀리는 지점

- **`INF` 오버플로**: `int INF = Integer.MAX_VALUE`에 `dist[u] + w` → 음수. `long` 거리 + `Long.MAX_VALUE / 4`.
- **도달 불가 검사 누락**: 결과 출력 시 `dist[i] == INF`를 `0`으로 찍거나 `-1`로 찍어야 하는데 그대로 출력한다. 문제에서 요구하는 표기를 먼저 확인한다.
- **플로이드-워셜 루프 순서**: `k`가 최외곽이 아니면 시간은 같고 답만 틀린다(1.4).
- **`d[i][i] = 0` 초기화 누락**.
- **다중 간선**: 같은 `(u, v)`에 가중치가 다른 간선이 여러 개면 최소값만 남긴다. 인접 행렬이면 `Math.min`으로, 인접 리스트면 그대로 넣어도 알고리즘은 맞지만 메모리가 커진다.
- **1-indexed / 0-indexed 혼용**: 문제 입력이 1번부터면 배열 크기를 `V+1`로 잡고 시작 노드를 그대로 쓴다.
- **우선순위 큐 스테일 미처리**: `visited`만 두고 `cur.dist > dist[cur.node]` 검사를 빼면, 오래된(더 긴) 값으로 완화를 시도해 **정답보다 큰 값이 남을 수 있다**. 특히 동일 노드에 대해 더 짧은 경로가 나중에 발견되는 그래프에서 발생한다.
- **음수 간선인데 다익스트라 사용**: 문제 조건을 읽지 않고 습관적으로 다익스트라를 쓰는 것이 가장 흔한 감점 요인이다.
- **간선 완화 시 `prev` 갱신 누락**: 거리만 맞고 경로 복원이 깨진다.
- **재귀 DFS 깊이**: `V = 200,000`에서 재귀 DFS는 `StackOverflowError`. 반복문이나 명시적 스택을 쓴다.

### 2.9 입력 규모별 판단 예시

| V | E | 가중치 | 선택 | 근거 |
| --- | --- | --- | --- | --- |
| 200,000 | 300,000 | ≥ 0 | 다익스트라(힙) | `E log V ≈ 5.4×10⁶` |
| 500 | 100,000 | 음수 포함 | 벨만-포드 | `V·E = 5×10⁷`, `V³ = 1.25×10⁸`는 아슬아슬 |
| 300 | 90,000 | 음수 포함, 전 쌍 | 플로이드-워셜 | `V³ = 2.7×10⁷` |
| 2,000 | 5,000 | 음수 포함, 전 쌍 | 출발점마다 벨만-포드보다 **존슨** | `V²` 메모리(4MB long×2천²=32MB)는 가능하지만 `V³ = 8×10⁹` 불가 |
| 10,000 | 20,000 | 0/1 | 0-1 BFS | `O(V+E)` |

- 실무 판단: 면접에서 "왜 이 알고리즘을 골랐나"를 물으면 **V·E 규모와 음수 여부를 숫자로 말하는 것**이 가장 설득력 있다. "유명해서"는 답이 아니다.

---

## 3. 기술 면접 / 실전 예상 질문 & 답변 팁

- **Q. 다익스트라와 벨만-포드의 결정적 차이는?**
  - **A.** 노드의 거리를 "언제 확정하는가"다. 다익스트라는 미확정 노드 중 최소 거리를 꺼내 **즉시 확정**하고 다시 보지 않는다. 이 정당성은 모든 가중치가 비음수라는 전제에 의존한다. 벨만-포드는 확정 없이 모든 간선을 V-1번 반복 완화하며, "최단경로의 간선 수는 V-1 이하"라는 사실만 쓴다. 그래서 음수 간선을 허용하고, V번째 완화 성공으로 음수 사이클까지 판정한다.

- **Q. 다익스트라에 음수 간선이 있으면 왜 틀리나요? 무한 루프인가요?**
  - **A.** 무한 루프가 아니라 오답이다. `A→B(1)`, `A→C(2)`, `C→B(-2)`에서 다익스트라는 `B`를 1로 확정한 뒤 `A→C→B = 0`을 반영하지 못한다. 확정 시점에 "남은 경로는 더 짧을 수 없다"는 근거가 음수 가중치에서 무너지기 때문이다. 무한 루프는 음수 **사이클**에서 벨만-포드 계열이 거리 갱신을 끝없이 반복할 때 생기는 현상으로 구분해야 한다.

- **Q. 음수 사이클은 어떻게 찾나요?**
  - **A.** 벨만-포드에서 V-1 라운드 뒤에도 완화가 성공하면 음수 사이클이 있다. 최단경로가 V개 이상의 간선을 쓴다는 뜻이고, 그 경로는 반드시 사이클을 포함하며 그 사이클이 음수다. 플로이드-워셜에서는 `d[i][i] < 0`인 i가 있는지로 판정한다. 단, 출발점에서 도달 불가능한 음수 사이클은 최단거리에 영향을 주지 않으므로 `dist != INF` 조건을 반드시 붙인다.

- **Q. 플로이드-워셜에서 k 루프를 왜 최외곽에 두나요?**
  - **A.** `d[i][j]`의 의미를 "경유지로 1..k만 쓰는 최단거리"로 정의하기 때문이다. k를 최외곽에 두면 k번째 라운드에서 `d[i][k]`, `d[k][j]`가 k-1 라운드까지 반영된 값임이 보장된다. 안쪽에 두면 같은 라운드의 갱신값이 섞여 경유지 사용 규칙이 깨진다. 세 루프 모두 V번이라 시간복잡도는 똑같이 O(V³)이므로, 성능 문제가 아니라 정답 문제다.

- **Q. 다익스트라의 시간복잡도를 정확히 말해 보세요.**
  - **A.** 이진 힙이면 `O((V+E) log V)`다. 자바 `PriorityQueue`처럼 decrease-key 없이 지연 삭제를 쓰면 항목이 최대 E번 삽입되어 엄밀히는 `O(E log E)`지만 `log E ≤ 2 log V`라 통상 `O(E log V)`로 표기한다. 배열에서 최소값을 선형 탐색하면 `O(V² + E)`이고, 간선이 V²에 가까운 밀집 그래프에서는 이쪽이 더 빠를 수 있다. 피보나치 힙은 `O(E + V log V)`지만 상수와 구현 복잡도 때문에 실무에서 잘 쓰지 않는다.

- **Q. 우선순위 큐에 같은 노드가 여러 번 들어가면 어떻게 처리하나요?**
  - **A.** 꺼낼 때 `if (poppedDist > dist[node]) continue;`로 버린다. 이미 더 짧은 값으로 갱신되었기 때문이다. 이 검사가 없으면 스테일 값으로 완화를 시도해 결과가 부정확해질 수 있고, `visited` 배열만으로는 "확정"만 표시될 뿐 이미 큐에 들어간 중복 항목이 걸러지지 않는다.

- **Q. 모든 쌍 최단경로가 필요한데 V가 2000이면 어떻게 하나요?**
  - **A.** 플로이드-워셜은 `O(V³) = 8×10⁹`이라 불가능하다. 음수 간선이 없으면 출발점마다 다익스트라로 `O(V·E log V)`다. 음수 간선이 있으면 존슨 알고리즘을 쓴다. 벨만-포드로 잠재값 `h(v)`를 구해 모든 간선을 `w + h(u) - h(v) ≥ 0`으로 재가중한 뒤, 각 출발점에 다익스트라를 돌리고 결과에서 `h`를 되돌린다. 음수 사이클이 있으면 재가중 자체가 불가능하므로 먼저 검출한다.

- **Q. A\*는 다익스트라와 무엇이 다른가요?**
  - **A.** 우선순위를 `dist`가 아니라 `dist + h(n)`(목적지까지의 추정 남은 거리)으로 매긴다. `h`가 실제 남은 거리를 과대평가하지 않으면(admissible) 최적 경로를 보장한다. 목적지 방향으로 탐색이 편향되어 열리는 노드 수가 줄어든다. `h = 0`이면 다익스트라와 같다. 과대평가하는 휴리스틱을 쓰면 빨라지지만 최적은 보장되지 않는다.

- **Q. 음수 간선이 있는데 음수 사이클은 없다는 걸 알고 있습니다. 최단거리만 필요하면 벨만-포드가 유일한 선택인가요?**
  - **A.** 아니다. DAG라면 위상정렬 후 `O(V+E)`로 끝난다. 일반 그래프라도 벨만-포드의 조기 종료와 SPFA 변형을 쓸 수 있고, 음수 사이클이 없다는 것을 이미 알고 있으면 V-1 라운드 뒤의 판정 루프는 생략 가능하다. 다만 SPFA 최악은 `O(V·E)`라 코딩테스트에서는 정직한 구현이 안전하다.

- **Q. 최단경로 알고리즘의 "경로 복원"은 어떻게 하나요?**
  - **A.** 완화가 성공할 때마다 `prev[v] = u`를 갱신하고, 목적지에서 `prev`를 따라 출발점까지 거슬러 올라간 뒤 뒤집는다. 플로이드-워셜은 `next[i][j] = next[i][k]`를 저장해 `i`에서 한 걸음씩 따라간다. `prev[v] = u` 갱신을 거리 갱신과 분리하면(예: 조건을 중복 작성하다 한쪽만 빠뜨림) 거리는 맞고 경로만 틀리는 버그가 된다.

- **Q. 실무에서 이 알고리즘을 어디에 쓰나요?**
  - **A.** 물류·배차의 최소 비용 경로, 게임·지도의 길찾기(A*), 빌드·워크플로 DAG의 임계 경로(위상정렬 + 최장경로), 환율·포인트 전환의 차익거래 탐지(음수 사이클), 회로·네트워크의 지연 최소 경로 등이다. 다만 가중치가 실시간으로 바뀌면 시간 의존 그래프가 되어 FIFO 조건이 필요하고, 지연처럼 합성 불가능한 값은 최단경로 모델로 접근하면 안 된다는 점을 함께 말하면 실무 이해도가 드러난다.

- **Q. 다익스트라 구현에서 가장 흔한 버그는 무엇인가요?**
  - **A.** 세 가지다. 첫째, `INF`를 `Integer.MAX_VALUE`로 두고 `INF + w`에서 오버플로가 나는 것. 둘째, 우선순위 큐의 스테일 항목을 거르지 않는 것. 셋째, 무방향 간선을 양방향으로 넣지 않거나, 반대로 양방향 그래프에 음수 간선을 넣어 항상 음수 사이클이 되는 것. 앞의 두 개는 `long` 거리와 `poppedDist > dist[node]` 검사로 막고, 세 번째는 문제의 방향성 설정을 입력 단계에서 확인한다.

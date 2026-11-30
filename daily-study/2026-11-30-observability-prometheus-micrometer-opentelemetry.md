# [2026-11-30] 관측성(Observability) 3축과 OpenTelemetry — Prometheus pull 모델·PromQL 함정부터 Spring Boot Micrometer 계측, W3C traceparent 전파, SLI/SLO 기반 알림 설계까지

> **한 줄 핵심 요약**: 관측성은 "대시보드 예쁘게 만들기"가 아니라 **메트릭(집계·알림) / 로그(원인 상세) / 트레이스(요청 경로)** 세 축을 **같은 식별자(traceId·태그)로 연결해 두는 설계**이고, 실무에서 실제로 문제를 만드는 지점은 계측 코드가 아니라 **① 라벨 카디널리티 폭발**, **② PromQL의 `rate`·백분위 오용**, **③ 알림을 원인(cause)에 걸어 피로를 만드는 것**입니다. 알림은 **증상(symptom)과 SLO 에러버짓 소진율**에 걸고, 그 알림에서 **exemplar → trace → log**로 내려가는 경로를 미리 뚫어 두어야 장애 때 쓸 수 있습니다. (Kubernetes 배포·프로브는 11-26, 커넥션 풀 고갈 진단은 11-29 노트와 이어집니다.)

---

## 1. 개념 및 동작 원리

### 1.1 모니터링과 관측성은 다른 질문에 답한다

| 구분 | 질문 | 전제 | 대표 도구 |
| --- | --- | --- | --- |
| 모니터링 | "정해 둔 지표가 임계치를 넘었나?" | **무엇이 깨질지 이미 알고 있다** | Prometheus 알림, Zabbix, CloudWatch Alarm |
| 관측성 | "처음 보는 증상인데, 어디서 왜 그런가?" | **모르는 것을 물어볼 수 있어야 한다** | 분산 추적, 구조화 로그, 고카디널리티 쿼리 |

모니터링은 "알려진 실패(known known)"를 감시하고, 관측성은 "예상 못 한 실패(unknown unknown)"를 **데이터를 새로 조합해서** 추적할 수 있는 능력입니다. 그래서 관측성의 핵심은 도구 목록이 아니라 **임의의 축(uri, status, 고객사, 파드, 배포 버전)으로 나눠 볼 수 있게 데이터를 남겨 두는 것**입니다.

### 1.2 무엇부터 볼 것인가 — Golden Signals / RED / USE

세 가지 프레임은 대상이 다릅니다. 셋 다 외우기보다 "서비스는 RED, 자원은 USE"로 나누면 됩니다.

| 프레임 | 대상 | 지표 |
| --- | --- | --- |
| **RED** | 요청을 받는 서비스 | **R**ate(초당 요청), **E**rrors(실패율), **D**uration(지연) |
| **Golden Signals** | 서비스(구글 SRE) | Latency, Traffic, Errors, **Saturation** |
| **USE** | 자원(CPU·디스크·네트워크·풀) | **U**tilization, **S**aturation, **E**rrors |

실무 우선순위는 보통 이 순서입니다.

1. **가용성**: 5xx 비율(= 에러율). "지금 사용자가 실패하고 있나?"
2. **지연**: p50/p95/p99. 평균은 절대 보지 않습니다(꼬리가 사용자 경험과 SLA를 결정).
3. **포화**: 커넥션 풀 사용률, 스레드풀 큐 길이, GC pause, 디스크 여유.
4. **처리량**: RPS, 컨슈머 lag. 트래픽 급감은 장애의 신호이기도 합니다(라우팅 오류·LB 이탈).

### 1.3 Prometheus 데이터 모델 — 이름 + 라벨 = 시계열

Prometheus는 RDB가 아니라 **시계열(time series) 저장소**입니다.

```text
metric_name{label1="v1", label2="v2"}  →  [(t0, v0), (t1, v1), ...]

http_server_requests_seconds_count{application="order-api", method="GET", uri="/api/orders/{id}", status="200", outcome="SUCCESS"}  →  42 @ t
```

- **시계열의 정체성 = 메트릭 이름 + 라벨 집합**. 라벨 값이 하나 늘 때마다 시계열이 하나 늘어납니다.
- 샘플은 `(float64 값, 밀리초 타임스탬프)` 쌍입니다. 문자열 값은 저장할 수 없습니다(로그·트레이스가 담당).
- 저장 구조: 최근 샘플은 **WAL**(재시작 복구), 이후 **2시간 블록**으로 TSDB에 기록되고 백그라운드에서 병합(compaction)됩니다. 보관은 `--storage.tsdb.retention.time=15d` 같은 플래그로 정합니다.
- 그래서 **"Prometheus는 최근 며칠을 빠르게 보는 도구"**, 장기 보관·다중 클러스터 집계는 **remote write → Thanos / Grafana Mimir / VictoriaMetrics**로 넘깁니다.

### 1.4 pull 모델과 push 모델 — 왜 Prometheus는 가져오는가

```text
[Prometheus]  --GET /actuator/prometheus (15s)-->  [Spring Boot 인스턴스 A]
              --GET /actuator/prometheus (15s)-->  [Spring Boot 인스턴스 B]
              --GET ... (서비스 디스커버리로 타깃 자동 갱신)--> [파드 C]
```

| 항목 | pull (Prometheus) | push (StatsD, CloudWatch, InfluxDB line protocol) |
| --- | --- | --- |
| 타깃 생존 확인 | 스크레이프 실패 = `up == 0`으로 **자동 감지** | 별도 heartbeat 필요 |
| 설정 위치 | 서버 한 곳(타깃 목록) | 애플리케이션마다 전송 설정 |
| 방화벽/NAT | 모니터링 서버가 수집 대상에 접근 가능해야 함 | 대상이 밖으로 나가면 됨 |
| 짧게 사는 작업(배치·크론) | 스크레이프 타이밍을 못 맞춤 → **Pushgateway** | 자연스러움 |
| 부하 | 수집 주기를 **서버가 통제**(일괄 스크레이프 폭주 주의) | 클라이언트가 조절 |

pull 모델의 실무 이점은 **"타깃이 죽었다는 사실 자체가 지표"** 라는 점입니다. 파드가 스크레이프 대상에서 사라지면 `up` 시계열과 `absent()`로 잡을 수 있습니다. 반대로 30초짜리 크론 잡을 pull로 긁는 건 불가능하므로 **Pushgateway**(또는 OTLP push)에 마지막 결과를 밀어 넣습니다. Pushgateway는 값을 **덮어쓰기만 하고 만료시키지 않으므로**, 잡이 사라져도 옛 값이 남습니다 → 잡 라벨에 인스턴스 ID를 넣거나 `push_time_seconds`로 신선도를 검사해야 합니다.

### 1.5 메트릭 타입 — counter / gauge / histogram / summary

| 타입 | 의미 | 예 | 주의 |
| --- | --- | --- | --- |
| **Counter** | 누적 증가만 (재시작 시 0) | `http_server_requests_seconds_count` | 감소를 기대하면 안 됨. 재시작 리셋은 `rate()`가 처리 |
| **Gauge** | 오르내리는 현재 값 | `hikaricp_connections_active`, `jvm_memory_used_bytes` | `rate()`를 걸면 의미 없음. `max_over_time`·`avg_over_time` |
| **Histogram** | 버킷별 누적 카운트 + `_sum` + `_count` | 응답 시간, 요청 크기 | **버킷 경계 설계가 곧 정확도**. 서버에서 집계 가능 |
| **Summary** | 클라이언트가 계산한 분위수(quantile) | `http_server_requests_seconds{quantile="0.95"}` | **인스턴스 간 합산 불가** |

핵심 차이는 **분위수를 어디서 계산하느냐**입니다.

- **Histogram**: 각 인스턴스가 버킷 카운트를 내보내고, 서버가 `histogram_quantile()`로 계산합니다. **여러 인스턴스의 p99를 합쳐서** 볼 수 있습니다(버킷 선형 보간이라 근사값).
- **Summary**: 이미 계산된 분위수라서 **합칠 수 없습니다**. A 인스턴스 p99=100ms, B 인스턴스 p99=100ms라고 전체 p99가 100ms라는 보장이 없습니다(요청 수가 다르면 왜곡). 게다가 분위수는 시간 구간 이동 평균이라 **스크레이프 시점 값만 남아** 정밀도가 떨어집니다.

그래서 "p99 알림"은 **히스토그램 + `histogram_quantile`** 이 표준이고, Spring Boot/Micrometer 기본값도 히스토그램(백분위 히스토그램 옵션)입니다.

```promql
# uri별 p95 응답 시간 (합쳐서 계산 — histogram_quantile의 올바른 사용)
histogram_quantile(
  0.95,
  sum by (uri, le) (
    rate(http_server_requests_seconds_bucket{application="order-api"}[5m])
  )
)
```

`sum by (le)`를 **먼저** 하고 `histogram_quantile`을 **나중에** 적용해야 합니다. 순서를 뒤집으면 인스턴스별 분위수의 평균이 되어 틀린 값이 나옵니다.

### 1.6 Micrometer + Actuator — Spring Boot 계측 파이프라인

```text
애플리케이션 코드
   └─ Observation / @Timed / MeterRegistry
        └─ Micrometer (벤더 중립 파사드)
             ├─ PrometheusMeterRegistry → GET /actuator/prometheus (텍스트 노출)
             └─ OtlpMeterRegistry       → OTLP push (선택)
```

의존성은 두 개면 충분합니다.

```gradle
// build.gradle
implementation 'org.springframework.boot:spring-boot-starter-actuator'
implementation 'io.micrometer:micrometer-registry-prometheus'   // /actuator/prometheus 엔드포인트 활성화
```

```yaml
# application.yml
management:
  server:
    port: 9090                    # 액추에이터를 서비스 포트와 분리 (LB로 공개되지 않게)
  endpoints:
    web:
      exposure:
        include: health,info,prometheus
  endpoint:
    health:
      show-details: never         # 상세 정보는 인증된 경로로만
      probes:
        enabled: true
  metrics:
    tags:
      application: order-api      # 모든 미터에 공통 태그 (대시보드·알림의 1차 필터)
      env: prod
    distribution:
      percentiles-histogram:
        http.server.requests: true          # p99를 서버에서 집계하려면 필수
      slo:
        http.server.requests: 100ms,300ms,1s # SLO 경계를 버킷 경계로 고정
```

- **HTTP 서버 계측은 자동**: `http.server.requests` 타이머가 `method`, `uri`(템플릿화된 경로), `status`, `outcome`, `exception` 태그로 생성됩니다. 직접 만들 필요가 없습니다.
- **`uri` 태그가 `/api/orders/{id}`처럼 템플릿으로 남는 것**이 카디널리티 방어의 핵심입니다(1.2절 주의사항 참고).

커스텀 계측은 `Observation` API를 쓰는 것이 표준입니다. 타이머·스팬·로그 상관관계를 한 번에 붙여 줍니다.

```java
import io.micrometer.observation.Observation;
import io.micrometer.observation.ObservationRegistry;

@Service
public class OrderService {

    private final ObservationRegistry registry;
    private final OrderRepository repository;

    public OrderService(ObservationRegistry registry, OrderRepository repository) {
        this.registry = registry;
        this.repository = repository;
    }

    public OrderResult place(OrderCommand command) {
        return Observation.createNotStarted("order.place", registry)
                // 메트릭 태그에도 들어감 → 값 종류가 유한해야 함 (채널, 결제수단)
                .lowCardinalityKeyValue("channel", command.channel())
                // 스팬 속성에만 들어감 → 메트릭 태그로는 절대 승격되지 않음 (주문번호, 사용자ID)
                .highCardinalityKeyValue("orderId", command.orderId())
                .observe(() -> doPlace(command));
    }
}
```

`lowCardinalityKeyValue` / `highCardinalityKeyValue` 구분이 곧 카디널리티 안전장치입니다. **"이 값이 대시보드 드롭다운에 100개 넘게 뜰 수 있나?"** 라는 질문에 "예"면 고카디널리티입니다.

### 1.7 PromQL 최소 문법 — 벡터 종류와 `rate`

| 표현 | 종류 | 의미 |
| --- | --- | --- |
| `http_server_requests_seconds_count` | instant vector | **현재 시점** 각 시계열의 마지막 샘플 |
| `http_server_requests_seconds_count[5m]` | range vector | 최근 5분 **샘플 묶음** (그래프로 바로 못 그림) |
| `rate(x[5m])` | instant vector | 5분 구간의 **초당 평균 증가율** |
| `sum by (uri) (rate(...))` | instant vector | 라벨별로 합산 |
| `increase(x[1h])` | instant vector | 1시간 동안의 **총 증가량**(근사, 외삽 포함) |

```promql
# 1) 초당 요청 수 (RPS)
sum by (uri) (rate(http_server_requests_seconds_count{application="order-api"}[5m]))

# 2) 5xx 비율
sum(rate(http_server_requests_seconds_count{outcome="SERVER_ERROR"}[5m]))
  / sum(rate(http_server_requests_seconds_count[5m]))

# 3) 커넥션 풀 사용률 (gauge → rate 금지)
max by (pool) (hikaricp_connections_active{application="order-api"})
  / max by (pool) (hikaricp_connections_max{application="order-api"})
```

`rate()`의 동작을 정확히 알아야 쿼리를 잘못 쓰지 않습니다.

- **최소 2개 샘플이 필요**합니다. 15초 스크레이프에 `[30s]`를 주면 샘플이 2~3개뿐이라 값이 들쭉날쭉합니다. 관례적으로 **스크레이프 간격의 4배 이상**(15s → `[1m]` 이상, 보통 `[5m]`)을 씁니다.
- **카운터 리셋을 자동 처리**합니다(값이 줄면 리셋으로 보고 그 구간을 버림). 그래서 재배포 직후 `rate`가 잠깐 0에 가깝게 나오는 것은 정상입니다.
- **구간 경계 외삽** 때문에 `rate(x[5m]) * 300`과 `increase(x[5m])`가 정확히 같지 않습니다. 표시용으로는 문제 없고, 정산·과금 같은 정확한 합산에는 쓰면 안 됩니다.
- `irate()`는 **마지막 두 샘플**만 봅니다. 급격한 변화를 민감하게 보여줘 그래프에는 좋지만, **알림에 쓰면 스파이크 하나에 울리고 놓칩니다**. 알림은 `rate` + `for:`입니다.

### 1.8 로그 — 구조화하고, 라벨은 최소로

로그는 "왜"를 설명하는 축입니다. 관측성 관점에서 요구사항은 세 가지입니다.

1. **구조화(JSON)**: `grep` 가능한 문자열이 아니라 필드로 꺼낼 수 있어야 합니다.
2. **상관관계 키 포함**: `traceId`, `spanId`, `requestId`가 모든 로그 라인에 있어야 메트릭 → 로그로 이동할 수 있습니다.
3. **표준출력(stdout)으로**: 파일 로테이션은 플랫폼(수집기)이 담당합니다. 컨테이너에서는 stdout이 정답입니다.

```text
[앱] --stdout(JSON)--> [Fluent Bit / Promtail / Vector, DaemonSet] --> [Loki 또는 Elasticsearch]
```

| 스택 | 인덱싱 방식 | 강점 | 약점 |
| --- | --- | --- | --- |
| **Loki** (Grafana) | **라벨만** 인덱싱, 본문은 압축 저장 | 저렴, 대량 로그, Grafana와 통합 | 라벨 설계 실패 시 성능·비용 폭발, 본문 검색은 상대적으로 느림 |
| **ELK** (Elasticsearch) | 전문(full-text) 인덱싱 | 강력한 검색·집계 | 저장·운영 비용, 클러스터 관리 부담 |

Loki의 함정은 **"라벨은 적게, 필터는 본문으로"** 입니다. `traceId`, `userId`, `path`를 라벨로 올리면 시계열이 폭발합니다. 라벨은 `namespace`, `app`, `level` 정도로 두고 `traceId`는 본문 필드로 넣어 `{app="order-api"} |= "traceId=4bf92f..."`처럼 질의합니다.

### 1.9 트레이스 — 요청 하나가 여러 서비스를 지나는 경로

```text
traceId = 4bf92f3577b34da6a3ce929d0e0e4736   (요청 전체, 모든 스팬이 공유)

[API Gateway]  span A ──────────────────────────────┐
   [order-api]    span B (parent=A) ────────┐       │
      [MySQL]        span C (parent=B)      │       │
      [payment-api]  span D (parent=B) ─────┴──┐    │
         [PG사 HTTP]   span E (parent=D)       │    │
```

- **Span**: 시작·끝 시각, 이름, 속성(attribute), 상태, 부모 ID를 가진 작업 단위. `duration`이 곧 그 구간의 지연입니다.
- **Trace**: 같은 `traceId`를 가진 스팬 트리 = 요청 하나의 전체 경로.
- **전파(propagation)** 가 핵심: 서비스 경계를 넘을 때 `traceparent` 헤더로 컨텍스트를 넘깁니다.

W3C Trace Context의 `traceparent` 형식(정확히 55자):

```text
00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
│  │                                │                │
│  │                                │                └─ flags (01 = sampled)
│  │                                └─ parent-id (호출자 스팬, 16 hex)
│  └─ trace-id (32 hex, 전체 요청 공유)
└─ version (00)
```

`baggage`는 별도 헤더로 임의의 key-value를 전파합니다. 편리하지만 **외부로 나가는 헤더**이므로 사용자 ID·토큰 같은 값을 넣으면 안 됩니다.

**샘플링**은 비용과 직결됩니다.

| 방식 | 결정 시점 | 장점 | 단점 |
| --- | --- | --- | --- |
| **Head-based** | 요청 시작 시(확률) | 구현 간단, 오버헤드 낮음 | **느린 요청·에러 트레이스를 놓칠 수 있음** |
| **Tail-based** | 트레이스 완료 후(Collector) | 에러·지연 트레이스는 100% 보존 | Collector 버퍼 필요, 운영 복잡, 비용 |

면접·실무에서 자주 나오는 정리: **"추적은 샘플링해도 되지만, 에러율·지연 같은 판단은 메트릭(전수 집계)으로 한다."** 샘플링된 트레이스로 5xx 비율을 계산하면 통계적으로 틀립니다.

### 1.10 Spring Boot 3에서 OpenTelemetry로 연결하기

Boot 3는 Micrometer Tracing을 통해 OTel을 씁니다(브리지 방식). API는 Micrometer, 실제 span 생성·전파는 OTel SDK가 담당합니다.

```gradle
// build.gradle
implementation 'io.micrometer:micrometer-tracing-bridge-otel'
implementation 'io.opentelemetry:opentelemetry-exporter-otlp'
```

```yaml
# application.yml
management:
  tracing:
    sampling:
      probability: 0.1          # 운영 10% 샘플링 (개발은 1.0)
    propagation:
      type: W3C                 # traceparent + baggage
  otlp:
    tracing:
      endpoint: http://otel-collector:4318/v1/traces   # HTTP/protobuf
```

Collector는 파이프라인으로 설정합니다.

```yaml
# otel-collector-config.yaml
receivers:
  otlp:
    protocols:
      http: { endpoint: 0.0.0.0:4318 }
      grpc: { endpoint: 0.0.0.0:4317 }

processors:
  batch: {}
  memory_limiter: { check_interval: 1s, limit_percentage: 75 }
  # 꼬리 기반 샘플링: 에러·느린 트레이스는 남기고 나머지는 줄임
  tail_sampling:
    decision_wait: 10s
    policies:
      - name: keep-errors
        type: status_code
        status_code: { status_codes: [ERROR] }
      - name: keep-slow
        type: latency
        latency: { threshold_ms: 1000 }
      - name: baseline
        type: probabilistic
        probabilistic: { sampling_percentage: 5 }

exporters:
  otlphttp/tempo:
    endpoint: http://tempo:4318

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter, tail_sampling, batch]
      exporters: [otlphttp/tempo]
```

비동기 경계에서는 **컨텍스트가 자동으로 넘어가지 않습니다**. 여기가 "트레이스가 중간에 끊기는" 가장 흔한 원인입니다.

```java
// 1) @Async / ThreadPoolTaskExecutor
@Bean
ThreadPoolTaskExecutor applicationTaskExecutor() {
    ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
    // micrometer context-propagation이 ThreadLocal 컨텍스트를 작업 스레드로 복사
    executor.setTaskDecorator(new ContextPropagatingTaskDecorator());
    executor.setCorePoolSize(8);
    return executor;
}

// 2) Reactor
static {
    Hooks.enableAutomaticContextPropagation();
}
```

```yaml
# 3) Kafka: 헤더로 전파하려면 observation을 켜야 함
spring:
  kafka:
    template:
      observation-enabled: true
    listener:
      observation-enabled: true
```

### 1.11 세 축을 잇는 링크 — exemplar와 traceId

이 연결이 없으면 관측성은 "탭 세 개"입니다. 연결이 있어야 "알림 → 대시보드 → 트레이스 → 로그"로 내려갑니다.

| 경로 | 방법 |
| --- | --- |
| 메트릭 → 트레이스 | **exemplar**: 히스토그램 버킷 샘플에 `trace_id`를 붙임 (Grafana에서 점 클릭 → 트레이스) |
| 트레이스 → 로그 | 로그 패턴에 `%X{traceId}` / OTel MDC(`trace_id`) 포함 |
| 알림 → 대시보드 | Alertmanager 알림 템플릿에 `runbook_url`, Grafana 패널 링크 |
| 배포 → 지표 | 커밋 SHA·버전을 공통 태그 또는 annotation으로 주입(12-1 배포 마커) |

exemplar는 OpenMetrics 형식으로 스크레이프해야 실려 나갑니다. Micrometer·Prometheus 버전에 따라 지원 범위가 다르므로, 도입 전에 사용 중인 Boot/Micrometer 버전 문서에서 exemplar 지원 여부를 확인해야 합니다. 지원이 안 되면 **traceId를 로그에 남기고, 같은 시간대의 느린 스팬을 트레이스 UI에서 조회**하는 방식으로 대체합니다.

---

## 2. 실무 적용 및 주의사항 (Edge Cases)

### 2.1 계측 대상 정리 — "무엇을 남길 것인가" 표

| 계층 | 남길 것 | 도구 | 금지 |
| --- | --- | --- | --- |
| 진입(HTTP) | `http.server.requests`(자동), 상태코드, uri 템플릿 | Micrometer 자동 계측 | 원본 URL(`/orders/12345`)을 태그로 |
| 비즈니스 | 주문 성공/실패 건수, 금액 분포 | Counter + DistributionSummary | 사용자ID·주문번호 태그 |
| 외부 의존 | RestClient/WebClient 호출 지연·실패 | Observation(자동 계측) | 외부 응답 본문 저장 |
| 자원 | 커넥션 풀, 스레드풀 큐, JVM 힙·GC | Micrometer 바인더(자동) | — |
| 배치/스케줄 | 실행 시간, 처리 건수, 마지막 성공 시각 | Gauge(`push_time_seconds` 유사) | 실행 안 됐을 때 값이 남는 구조 |

### 2.2 카디널리티 폭발 — 1순위 장애 원인

**증상**: Prometheus 메모리 급증, 스크레이프 타임아웃, 쿼리 지연, 결국 OOM. 대시보드 드롭다운에 값이 수만 개.

**원인과 방어**

| 원인 | 예 | 방어 |
| --- | --- | --- |
| 경로 변수를 그대로 태그 | `/orders/88123`, `/users/abc@x.com` | 라우팅 템플릿(`/orders/{id}`) 사용. Boot 3 자동 계측은 이미 템플릿이지만 **커스텀 서블릿·프록시·게이트웨이 계측은 직접 확인** |
| 예외 메시지를 태그로 | `exception="OrderNotFoundException: order 88123..."` | 예외 **클래스명**만, 메시지는 로그로 |
| 사용자·세션·주문 ID | `userId="u_123"` | 고카디널리티는 스팬 속성/로그로만 |
| 상태 코드 세분화 남발 | `status="404_ORDER"` | `status="404"` + `outcome` |
| 동적 라벨 추가 배포 | `tenant` 태그를 3만 고객사에 | 라벨이 아니라 로그 필드, 필요하면 상위 20개만 태그 |

**측정**: 현재 시계열 수를 먼저 본다.

```promql
# 메트릭 이름별 시계열 개수 상위 20개
topk(20, count by (__name__) ({__name__=~".+"}))
```

Prometheus 자체의 `prometheus_tsdb_head_series`, `scrape_samples_scraped`도 함께 봅니다. **한 미터에 시계열이 1만 개를 넘으면 설계를 의심**해야 합니다.

### 2.3 PromQL 함정 모음

| 함정 | 틀린 예 | 올바른 예 / 이유 |
| --- | --- | --- |
| 합산 후 `rate` | `rate(sum(x_count)[5m])` | **`sum(rate(x_count[5m]))`**. 합계는 다시 카운터가 아님 |
| gauge에 `rate` | `rate(hikaricp_connections_active[5m])` | `avg_over_time`/`max_over_time` |
| 분위수 평균 | `avg(http_server_requests_seconds{quantile="0.99"})` | 히스토그램 + `histogram_quantile` |
| `irate`로 알림 | `irate(...) > 0.05` | `rate(...)` + `for: 5m` (스파이크 방지) |
| 짧은 구간 | `rate(x[30s])` (15s 스크레이프) | `[1m]` 이상, 보통 `[5m]` |
| 데이터 없음 = 정상 | `sum(rate(...)) > 0.01` | `absent(up{job="order-api"})` 별도 알림 |
| `+Inf` 버킷 누락 | `histogram_quantile` 결과가 NaN | `le="+Inf"` 버킷이 있어야 함(Micrometer는 자동 포함) |
| 시간 구간 오해 | `[5m]`을 "5분마다 집계"로 착각 | `[5m]`은 **매 평가 시점마다 최근 5분**을 다시 계산(슬라이딩) |

### 2.4 히스토그램 버킷은 SLO에 맞춘다

기본 버킷(`1ms, 5ms, 10ms, ... 10s`)으로는 "p95 < 300ms" 같은 SLO를 정확히 판정할 수 없습니다. 관심 임계값이 **버킷 경계에 정확히 있어야** 카운트를 그대로 알림 조건으로 쓸 수 있습니다.

```yaml
management:
  metrics:
    distribution:
      percentiles-histogram:
        http.server.requests: true
      slo:
        http.server.requests: 100ms,300ms,1s   # SLO 경계 = 버킷 경계
```

```promql
# "300ms 초과 요청 비율" — 버킷 카운트를 직접 쓰면 근사 오차가 없음
sum(rate(http_server_requests_seconds_bucket{le="+Inf"}[5m]))
  - sum(rate(http_server_requests_seconds_bucket{le="0.3"}[5m]))
/
sum(rate(http_server_requests_seconds_bucket{le="+Inf"}[5m]))
```

버킷을 늘리면 정확해지지만 **시계열 수 = 버킷 수 × 라벨 조합** 이므로 비용이 선형으로 늘어납니다. 보통 8~12개면 충분합니다.

### 2.5 스크레이프가 장애를 만들지 않게

- **`/actuator/prometheus`는 모든 미터를 직렬화**합니다. 미터가 수천 개면 응답이 수백 ms~수 초 걸리고, 그동안 톰캣 스레드를 하나 점유합니다. 미터 폭발 + 15초 스크레이프 = 간헐적 스레드 고갈.
- 액추에이터를 **별도 포트(`management.server.port`)** 로 분리하면 사용자 트래픽 스레드풀과 경쟁하지 않고, 외부 LB로 노출되지 않습니다.
- **health의 상세 검사(DB ping 등)를 매 스크레이프마다 돌리지 않습니다.** readiness/liveness는 가벼운 경로로 분리(11-26 노트 참고).
- 보안: `/actuator/**`는 내부 네트워크 또는 인증으로 제한합니다. `env`, `heapdump` 같은 민감 엔드포인트는 기본 비노출(`include` 최소화).
- 스크레이프 타임아웃(`scrape_timeout`) < `scrape_interval`을 지킵니다(예: 15s 주기, 10s 타임아웃).

### 2.6 알림 설계 — 원인이 아니라 증상에 건다

```yaml
# prometheus-rules.yaml
groups:
  - name: order-api-slo
    interval: 30s
    rules:
      # 1) recording rule로 SLO 지표를 미리 계산 (대시보드·알림이 같은 식을 쓰게)
      - record: slo:http_error_ratio:rate5m
        expr: |
          sum by (application) (
            rate(http_server_requests_seconds_count{outcome="SERVER_ERROR", uri!~"/actuator.*"}[5m])
          )
          /
          sum by (application) (
            rate(http_server_requests_seconds_count{uri!~"/actuator.*"}[5m])
          )

      # 2) 빠른 소진(fast burn): 1시간에 월 예산의 2% 소진 → 즉시 호출
      - alert: OrderApiErrorBudgetBurnFast
        expr: slo:http_error_ratio:rate5m{application="order-api"} > (14.4 * 0.001)
        for: 2m
        labels:
          severity: page
          runbook: https://github.com/Ori-Gui/daily-study
        annotations:
          summary: "order-api 5xx 비율이 SLO 예산을 빠르게 소진 중"
          description: "5분 에러율 {{ $value | humanizePercentage }} (목표 99.9%)"

      # 3) 느린 소진(slow burn): 6시간에 5% 소진 → 업무 시간 티켓
      - alert: OrderApiErrorBudgetBurnSlow
        expr: |
          sum(rate(http_server_requests_seconds_count{outcome="SERVER_ERROR"}[1h]))
            / sum(rate(http_server_requests_seconds_count[1h])) > (6 * 0.001)
        for: 30m
        labels:
          severity: ticket
```

멀티윈도우·멀티번레이트 표준(SRE Workbook 기준, 99.9% SLO):

| 소진 속도 | 긴 윈도우 | 짧은 윈도우 | 의미 | 대응 |
| --- | --- | --- | --- | --- |
| 14.4× | 1h | 5m | 1시간에 월 예산 2% | **page**(즉시) |
| 6× | 6h | 30m | 6시간에 5% | **page** |
| 1× | 3d | 6h | 3일에 10% | **ticket**(근무 시간) |

**원인 기반 알림이 나쁜 이유**: "CPU 90%" 알림은 CPU가 높아도 사용자 영향이 없으면 소음이고, 정작 사용자가 느린 진짜 원인(느린 쿼리 1건)은 놓칩니다. **원인 지표는 대시보드 패널로, 알림은 사용자 영향(에러율·지연·SLO 소진)** 으로 나눕니다.

**소음 줄이는 장치**

- `for:` — 순간 스파이크 무시(2~5분).
- `keep_firing_for` — 짧은 회복으로 알림이 꺼졌다 켜지는 flapping 방지.
- Alertmanager **grouping**(`group_by: [alertname, application]`), **inhibition**(상위 장애가 있으면 하위 알림 억제), **route**(severity별 채널).
- 같은 원인의 알림은 하나로 합치고, **runbook 링크 없는 알림은 만들지 않습니다**.

### 2.7 SLO 수치 감각 (30일 기준)

| SLO | 허용 다운타임(월) | 대략 |
| --- | --- | --- |
| 99% | 432분 | 7시간 12분 |
| 99.5% | 216분 | 3시간 36분 |
| 99.9% | 43.2분 | 43분 |
| 99.95% | 21.6분 | 21분 |
| 99.99% | 4.32분 | 4분 |

에러버짓은 "장애 나면 혼나는 기준"이 아니라 **릴리스 속도를 정하는 예산**입니다. 예산이 남으면 배포를 더 하고, 다 쓰면 안정화에 집중합니다.

### 2.8 트레이스가 끊기는 지점 체크리스트

| 지점 | 증상 | 대응 |
| --- | --- | --- |
| `@Async` / 스레드풀 | 새 스레드에서 traceId가 새로 생김 | `ContextPropagatingTaskDecorator` |
| Reactor | 체인이 끊기고 컨텍스트 소실 | `Hooks.enableAutomaticContextPropagation()` |
| Kafka/RabbitMQ | 컨슈머 스팬이 별도 트레이스 | observation-enabled + 헤더 전파 |
| 게이트웨이/Nginx | 각 구간이 별도 trace | 게이트웨이에서 `traceparent` 전달(헤더 통과 허용) |
| 외부 PG·API | 원거리 호출 구간 안 보임 | 클라이언트 자동 계측 확인 + 타임아웃 지표 |
| 비동기 콜백 | 부모를 못 찾아 orphan span | 명시적 `Span.current()` 캡처 후 전달 |
| 샘플링 | 특정 요청만 보임 | 에러 트레이스 보존(tail sampling) + `--force-sampling` 헤더(스테이징) |

### 2.9 보안·개인정보 — 텔레메트리도 데이터다

- **스팬 속성·로그에 PII 금지**: 이메일, 전화번호, 주민번호, 토큰, 카드번호. 마스킹은 수집 단계(Collector processor)에서도 한 번 더.
- **`baggage`는 외부로 전파**됩니다. 신뢰 경계를 넘는 값(권한 플래그 등)을 넣으면 다운스트림에서 신뢰하지 않도록 설계해야 합니다(전파 ≠ 인증).
- **`traceparent` 헤더 주입 공격**: 외부에서 들어온 `traceparent`를 그대로 이어받으면 공격자가 traceId를 조작해 추적을 오염시킬 수 있습니다. 신뢰 경계(공개 엔드포인트)에서는 **새 trace를 시작**하는 것이 안전합니다.
- 액추에이터·트레이스 UI 접근 제어, Loki 로그 보관 정책(개인정보 보관 기간)도 함께 정합니다.

### 2.10 보관·비용

| 데이터 | 대표 보관 | 비용 절감 |
| --- | --- | --- |
| 메트릭 | Prometheus 로컬 15일 + 장기 저장소 | recording rule로 원본 대신 집계 저장, 라벨 정리, 다운샘플링 |
| 로그 | Loki 30일(핫) / 오브젝트 스토리지 장기 | 라벨 최소화, INFO ↑ 레벨만 운영 수집, 요청 로그 샘플링 |
| 트레이스 | Tempo/Jaeger 7~14일 | head 10% + tail 유지, 속성 최소화, 대형 본문 비저장 |

트래픽이 아니라 **카디널리티·보관량**이 비용을 결정합니다. "메트릭 요금이 갑자기 올랐다"는 대부분 라벨 추가 배포가 원인입니다 → **배포 전 시계열 수 비교**를 릴리스 체크리스트에 넣습니다.

### 2.11 로컬에서 최소 스택으로 재현하기

```yaml
# docker-compose.yml — 앱 + Prometheus + Grafana
services:
  app:
    build: .
    ports: ["8080:8080", "9090:9090"]      # 9090 = management.server.port
  prometheus:
    image: prom/prometheus:v3.5.0
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro
    ports: ["9091:9090"]
  grafana:
    image: grafana/grafana:12.1.0
    environment:
      GF_AUTH_ANONYMOUS_ENABLED: "true"
    ports: ["3000:3000"]
```

```yaml
# prometheus.yml
global:
  scrape_interval: 15s
  scrape_timeout: 10s
scrape_configs:
  - job_name: spring-boot
    metrics_path: /actuator/prometheus
    static_configs:
      - targets: ["app:9090"]
```

검증 순서(이 순서를 지키면 삽질이 줄어듭니다).

1. `curl -s localhost:9090/actuator/prometheus | grep http_server_requests_seconds_count` — 미터가 실제로 나오는지.
2. `curl -s localhost:9091/api/v1/targets` — `health: up`인지.
3. Grafana Explore에서 `up{job="spring-boot"}` → 1. 그다음 `rate(http_server_requests_seconds_count[5m])`.
4. 알림 규칙은 `promtool check rules prometheus-rules.yaml`로 문법 검증, `promtool test rules`로 단위 테스트.

### 2.12 도입 순서(우선순위)

1. **모든 서비스에 `application`·`env` 공통 태그 + 자동 HTTP 계측**(거의 무료, 효과 최대).
2. **가용성·지연 대시보드 + 5xx율 알림 1개**(피로 없이 시작).
3. **traceId를 로그에**(MDC) → 트레이스 없이도 로그 상관관계 확보.
4. **OTel 트레이스(샘플링 10%) + Collector**, 에러·느린 트레이스 보존.
5. **SLO 정의와 멀티윈도우 알림**, runbook 링크.
6. 카디널리티·비용 리뷰를 릴리스 절차에 포함.

### 2.13 자주 하는 실수 요약

- 대시보드부터 만든다 → **무엇을 판단할지(SLO) 먼저**.
- 알림을 CPU·메모리에 건다 → 소음 + 진짜 장애 놓침.
- `avg` 지연을 본다 → 사용자 경험과 무관.
- 샘플링된 트레이스로 에러율을 센다 → 통계 오류.
- 태그에 ID를 넣는다 → 3개월 뒤 Prometheus OOM.
- 로그를 문자열로만 남긴다 → 장애 때 `grep` 지옥.
- 알림에 runbook이 없다 → 새벽에 아무도 대응 못 함.

---

## 3. 기술 면접 / 실전 예상 질문 & 답변 팁

- **Q. 모니터링과 관측성의 차이는?**
  - **A.** "모니터링은 미리 정한 지표가 임계치를 넘는지 보는 것이고, 관측성은 정해 두지 않은 질문도 데이터를 조합해 답할 수 있는 능력입니다. 실무에서는 메트릭으로 '지금 문제인가'를 판단하고, 트레이스와 로그로 '어디서 왜'를 좁힙니다. 그래서 태그·traceId 같은 상관관계 키를 처음부터 심어 두는 게 핵심입니다."

- **Q. Prometheus는 왜 pull 방식인가요? push가 더 편하지 않나요?**
  - **A.** "pull은 타깃 생존을 `up` 지표로 자동 감지하고, 수집 주기와 타깃 목록을 서버 한 곳에서 통제할 수 있습니다. 애플리케이션은 엔드포인트만 노출하면 되니 전송 실패·재시도·버퍼링을 구현할 필요가 없습니다. 대신 짧게 사는 배치·크론은 스크레이프 타이밍을 맞출 수 없어 Pushgateway를 쓰고, 방화벽·NAT 환경에서는 수집 서버가 접근 가능해야 한다는 제약이 있습니다."

- **Q. Counter와 Gauge의 차이, 그리고 각각에 어떤 함수를 쓰나요?**
  - **A.** "Counter는 누적 증가만 하고 재시작 시 0으로 돌아가므로 `rate`/`increase`로 변화율을 봅니다. Gauge는 현재 값이라 `avg_over_time`·`max_over_time`으로 봅니다. Gauge에 `rate`를 걸면 물리적으로 의미가 없고, Counter를 그대로 보면 '누적값'이라 장애 판단이 안 됩니다."

- **Q. Histogram과 Summary는 무엇이 다른가요?**
  - **A.** "Histogram은 버킷별 카운트를 내보내 서버에서 `histogram_quantile`로 분위수를 계산하므로 여러 인스턴스를 합쳐 p99를 볼 수 있습니다. Summary는 클라이언트가 분위수를 계산해 보내서 합산이 불가능하고, 요청 수가 다른 인스턴스들을 평균 내면 왜곡됩니다. 그래서 분산 환경의 지연 알림은 히스토그램이 표준입니다. 대신 버킷 설계와 카디널리티 비용을 감수해야 합니다."

- **Q. `rate`와 `irate`의 차이, 알림에는 무엇을 쓰나요?**
  - **A.** "`rate`는 구간 전체의 평균 증가율이라 안정적이고, `irate`는 마지막 두 샘플만 봐서 급변에 민감합니다. `irate`는 그래프에서는 유용하지만 알림에 쓰면 스파이크 하나에 울리고 정작 지속적인 증가는 놓칠 수 있어, 알림은 `rate`에 `for:`를 붙입니다. 또 `rate`는 최소 두 샘플이 필요하므로 스크레이프 간격의 4배 정도 구간을 씁니다."

- **Q. p99 지연이 튀는데 어떻게 원인을 찾겠습니까?**
  - **A.** "먼저 `histogram_quantile`로 uri·인스턴스별로 쪼개 어디서 튀는지 봅니다. 특정 파드면 그 파드의 자원·GC·커넥션 풀 포화를 보고, 전체면 외부 의존(DB·외부 API) 지연 지표를 봅니다. 같은 시간대의 느린 트레이스를 열어 어느 스팬이 시간을 먹는지 확인하고, 그 스팬의 로그를 traceId로 조회합니다. 메트릭 → 트레이스 → 로그 순서로 좁히는 게 정석입니다."

- **Q. 트레이스에서 컨텍스트 전파는 어떻게 하나요?**
  - **A.** "W3C `traceparent` 헤더로 traceId·부모 spanId·샘플링 플래그를 넘깁니다. 동기 HTTP 호출은 클라이언트 자동 계측이 처리하지만, 스레드풀이나 `@Async`로 넘어가면 ThreadLocal이 복사되지 않아 새 트레이스가 생깁니다. 그래서 TaskDecorator로 컨텍스트를 전파하고, Reactor는 `Hooks.enableAutomaticContextPropagation`, Kafka는 observation을 켜서 메시지 헤더로 전파합니다."

- **Q. head-based 샘플링과 tail-based 샘플링 중 무엇을 쓰겠습니까?**
  - **A.** "비용과 단순함이 중요하면 head-based 10%로 시작하고, 에러·느린 요청은 절대 놓치면 안 되면 Collector에서 tail-based로 상태코드·지연 기준 보존 정책을 둡니다. tail-based는 Collector가 트레이스 완료까지 버퍼링해야 해서 메모리와 운영 복잡도가 늘어납니다. 어느 쪽이든 에러율 같은 판단은 샘플링되지 않는 메트릭으로 합니다."

- **Q. 알림이 너무 많이 옵니다. 어떻게 줄이나요?**
  - **A.** "원인 지표 알림을 증상 알림으로 바꾸는 게 먼저입니다. 5xx 비율·SLO 에러버짓 소진율에 걸고, 원인 지표는 대시보드로 내립니다. 그다음 `for:`로 스파이크를 무시하고, Alertmanager grouping·inhibition으로 같은 원인의 중복 알림을 합칩니다. 마지막으로 모든 알림에 runbook을 붙여 받은 사람이 바로 행동할 수 있게 합니다. 행동이 없는 알림은 삭제합니다."

- **Q. SLO 99.9%는 무슨 뜻이고 어떻게 알림에 연결하나요?**
  - **A.** "30일 중 43분 정도까지 실패를 허용한다는 뜻입니다. 알림은 '임계치 초과'가 아니라 '예산 소진 속도(burn rate)'에 겁니다. 99.9%면 1시간에 예산 2%를 쓰는 14.4배 속도를 page, 6시간에 5%를 쓰는 6배를 page, 3일에 10%를 쓰는 1배를 티켓으로 두는 멀티윈도우 방식이 표준입니다. 짧은 윈도우를 함께 보는 이유는 회복 후 알림이 안 꺼지는 것을 막기 위해서입니다."

- **Q. 라벨 카디널리티 폭발은 어떻게 예방하나요?**
  - **A.** "메트릭 태그에는 값 종류가 유한한 것만 넣습니다. 경로는 템플릿(`/orders/{id}`), 상태는 코드나 `outcome`, 예외는 클래스명만 남기고 메시지·사용자ID·주문번호는 스팬 속성이나 로그로 보냅니다. Micrometer의 `lowCardinalityKeyValue`와 `highCardinalityKeyValue`를 구분해 쓰고, 배포 전에 `count by (__name__)`으로 시계열 수를 비교합니다. 사후에는 `prometheus_tsdb_head_series`와 `scrape_samples_scraped`로 감시합니다."

- **Q. 로그와 메트릭과 트레이스, 셋 중 하나만 쓸 수 있다면?**
  - **A.** "메트릭입니다. 전수 집계라 알림과 SLO 판단이 가능하고 비용이 가장 낮습니다. 다만 원인 파악은 불가능해서, 실제 운영에서는 메트릭으로 감지하고 traceId를 로그에 심어 상세를 따라가는 최소 조합을 먼저 만듭니다. 트레이스는 서비스가 늘어나 병목 구간을 특정해야 할 때 투자 대비 효과가 큽니다."

- **Q. 액추에이터 엔드포인트를 그대로 공개하면 어떤 문제가 있나요?**
  - **A.** "`/actuator/prometheus`는 미터 수만큼 직렬화 비용이 들어 트래픽 스레드를 점유하고, 미터가 많으면 스크레이프 자체가 부하가 됩니다. `env`, `heapdump`, `loggers` 같은 엔드포인트는 설정·환경 변수 노출로 이어질 수 있습니다. 그래서 액추에이터는 별도 포트에 두고 내부망·인증으로 제한하며, `include`를 최소화하는 게 기본입니다."

- **Q. 배포 직후 에러율이 올라갔습니다. 관측성 관점에서 무엇을 먼저 보나요?**
  - **A.** "배포 시각을 기준으로 버전 태그가 붙은 지표를 비교합니다. `http.server.requests`를 `status`·`exception` 태그로 쪼개 새로 등장한 예외가 있는지 보고, 해당 시간대 트레이스에서 실패한 스팬의 하위 구간(DB·외부 API)을 확인합니다. 동시에 커넥션 풀·GC·재시작 횟수로 자원 문제인지 코드 문제인지 가릅니다. 롤백 판단 기준은 SLO 에러버짓 소진 속도로 잡습니다."

---

## 참고

- Prometheus Docs — Data model (메트릭 이름·라벨·시계열): https://prometheus.io/docs/concepts/data_model/
- Prometheus Docs — Metric types (counter/gauge/histogram/summary): https://prometheus.io/docs/concepts/metric_types/
- Prometheus Docs — Histograms and summaries: https://prometheus.io/docs/practices/histograms/
- Prometheus Docs — Query functions (`rate`, `irate`, `increase`, `histogram_quantile`, `absent`): https://prometheus.io/docs/prometheus/latest/querying/functions/
- Prometheus Docs — Storage (TSDB, WAL, 보관 기간, remote write): https://prometheus.io/docs/prometheus/latest/storage/
- Prometheus Docs — Alerting rules (`for`, `keep_firing_for`): https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/
- Prometheus Docs — Pushgateway: https://prometheus.io/docs/instrumenting/pushing/
- Micrometer Docs — Observation API와 low/high cardinality key values: https://docs.micrometer.io/micrometer/reference/observation.html
- Spring Boot Reference — Actuator metrics (`management.metrics.distribution.*`): https://docs.spring.io/spring-boot/reference/actuator/metrics.html
- Spring Boot Reference — Tracing (Micrometer Tracing, OTLP, sampling): https://docs.spring.io/spring-boot/reference/actuator/tracing.html
- OpenTelemetry — Trace Context (W3C `traceparent`/`baggage`): https://www.w3.org/TR/trace-context/
- OpenTelemetry Docs — Collector (receivers/processors/exporters, tail sampling): https://opentelemetry.io/docs/collector/
- Google SRE Workbook — Alerting on SLOs (멀티윈도우·번레이트): https://sre.google/workbook/alerting-on-slos/
- Grafana Docs — Loki label best practices: https://grafana.com/docs/loki/latest/get-started/labels/

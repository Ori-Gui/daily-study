# [2026-11-29] HikariCP 커넥션 풀 — 풀 사이징 공식과 커넥션 고갈 진단, 트랜잭션 경계·`maxLifetime`·MySQL `wait_timeout` 정합

> **한 줄 핵심 요약**: 커넥션 풀은 "DB가 동시에 처리할 수 있는 만큼만" 작게 유지하고 나머지 요청을 대기시키는 보호 장치이며, 실무 장애의 대부분은 풀 크기가 아니라 **커넥션을 오래 쥐는 코드**(트랜잭션 안 외부 API 호출·락 대기·OSIV·풀 크기 1에서의 중첩 트랜잭션)와 **풀·DB 타임아웃 불일치**(`maxLifetime` vs MySQL `wait_timeout`, 프록시 idle timeout)에서 발생한다. HikariCP 기본값은 `maximumPoolSize=10`, `connectionTimeout=30000ms`, `maxLifetime=1800000ms`, `leakDetectionThreshold=0`이고, 고갈은 `Connection is not available, request timed out after 30000ms` 로그와 `hikaricp.connections.pending` 메트릭으로 먼저 드러난다.

---

## 1. 개념 및 동작 원리

### 1.1 커넥션이 비싼 자원인 이유

- 물리 커넥션 하나를 여는 비용: TCP 3-way handshake → MySQL 인증 핸드셰이크(`caching_sha2_password` 등) → 필요하면 TLS 협상. 여기에 최초 쿼리 시 세션 초기화(타임존·문자셋·`sql_mode`)가 붙는다.
- DB 쪽 비용은 더 크다. MySQL 8.0은 기본 `thread_handling=one-thread-per-connection`이라 **커넥션마다 서버 스레드 하나**가 붙고, `thread_stack` 기본값이 286720바이트(약 280KB)다. 여기에 쿼리 단위로 정렬 버퍼·조인 버퍼가 추가되므로, 커넥션 수는 곧 서버 메모리와 스케줄링 부담이다.
- 그래서 요청마다 연결을 열고 닫지 않고 재사용한다. 풀은 두 가지 일을 동시에 한다.
  1. **재사용**: 연결 수립 비용을 요청 경로에서 제거한다.
  2. **상한 설정**: 애플리케이션이 DB를 동시에 두드리는 수를 제한해 DB를 보호한다.
- 2번이 실무에서 더 중요하다. 풀을 키우면 애플리케이션은 빨라 보이지만 DB는 느려지고, 결국 전체 응답 시간이 나빠진다. HikariCP의 풀 사이징 문서는 "10,000명이 동시에 접속해도 풀은 수십 개면 충분하고, 그보다 큰 풀은 과잉"이라고 못 박는다. Oracle Real-World Performance 그룹의 실측(문서에서 인용)에서는 풀을 2048개에서 96개로 줄였을 때, 다른 변경 없이 응답 시간이 약 100ms → 2ms로 좋아졌다.

### 1.2 HikariCP 구성 요소

| 구성 | 역할 |
| --- | --- |
| `HikariDataSource` | `javax.sql.DataSource` 구현. 설정 보관, `HikariPool` 생성·소유 |
| `HikariPool` | 실제 풀. `ConcurrentBag<PoolEntry>`로 커넥션 대여/반납, housekeeping 스케줄러 운영 |
| `PoolEntry` | 물리 `Connection` + 마지막 사용 시각·상태·열린 `Statement` 목록(`FastList`) |
| `ProxyConnection` | 애플리케이션에 주는 프록시. `close()`를 "물리 커넥션 닫기"가 아니라 "풀에 반납"으로 바꾼다 |
| `ConcurrentBag` | 대여 경로의 핵심. 스레드 로컬 리스트 + 공유 리스트 + handoff 큐로 경합을 낮춘 락 없는 구조 |

- `ProxyConnection` 덕분에 `try-with-resources`로 `close()`를 호출해도 커넥션은 풀로 돌아간다. 반대로 **반납을 빠뜨리면** 풀에서 커넥션이 사라진 채 남는다(누수).
- housekeeping 스레드는 주기적으로 네 가지를 한다.
  1. `connectionTimeout`을 넘긴 대기자에게 타임아웃 통지
  2. `maxLifetime`을 넘긴 커넥션 폐기(대량 동시 폐기를 피하려 커넥션별로 약간씩 음의 감쇠를 준다)
  3. `idleTimeout`을 넘긴 유휴 커넥션 정리 — **`minimumIdle`을 초과하는 유휴 커넥션만** 대상
  4. `keepaliveTime`마다 유휴 커넥션에 `isValid()` ping
- 중요한 성질: `maxLifetime`에 도달한 커넥션도 **사용 중이면 닫지 않는다.** 반납되는 시점에 폐기된다. 즉 `maxLifetime`은 "정확한 교체 주기"가 아니라 "최대 수명 상한"이고, 이 때문에 DB가 먼저 끊는 상황을 100% 막아주지는 못한다(1.6 참고).

### 1.3 `getConnection()` 호출 한 번의 경로

1. **유휴 커넥션 있음** → 즉시 반환. 핫패스이며 마이크로초 단위다.
2. **없고 총 커넥션 < `maximumPoolSize`** → `PoolEntryCreator`를 `addConnectionExecutor`에 제출해 **백그라운드에서** 새 커넥션을 만든다. 요청 스레드는 handoff 큐에서 기다린다(연결 수립을 직접 하지 않는다).
3. **없고 총 커넥션 == `maximumPoolSize`** → handoff 큐에서 `connectionTimeout`까지 대기한다. 초과하면 `SQLException`과 함께 아래 로그가 남는다.

```
HikariPool-1 - Connection is not available, request timed out after 30000ms.
```

- 3번의 대기 시간은 그대로 **응답 지연**이 된다. 커넥션을 못 받은 요청은 DB를 만나보지도 못하고 기본 30초를 기다린 뒤 실패한다. 사용자 입장에서는 "서버가 죽은 것"과 구분되지 않는다.
- 그래서 `connectionTimeout`은 "DB가 이 정도 늦으면 차라리 빨리 실패시키겠다"는 SLA 선언으로 본다. 기본 30초는 배치·내부 API에는 맞을 수 있지만, 사용자 요청 경로에는 대개 너무 길다.

### 1.4 사이징: 공식보다 리틀의 법칙(Little's Law)

- 동시에 필요한 커넥션 수의 이론적 하한은 리틀의 법칙으로 구할 수 있다.

```
필요 동시 커넥션 ≈ 피크 TPS × 트랜잭션 평균 커넥션 점유 시간(초)
```

| 항목 | 예시 값 | 비고 |
| --- | --- | --- |
| 피크 TPS | 200 | 평균이 아니라 피크 기준 |
| 평균 트랜잭션 점유 시간 | 25ms | 커넥션을 빌린 시점 ~ 반납 시점 |
| 계산값 | 5 | 200 × 0.025 |
| 여유 계수 2배 | 10 | p99 지연·순간 버스트 흡수 |

- 시작점 공식(PostgreSQL 진영 제안, HikariCP 문서가 인용)은 다음과 같다.

```
connections = (core_count × 2) + effective_spindle_count
```

  - 코어 수에 하이퍼스레딩 스레드는 포함하지 않는다.
  - `effective_spindle_count`는 데이터셋이 모두 캐시되면 0에 가깝고, 캐시 적중률이 떨어질수록 실제 디스크 수에 가까워진다. **SSD는 탐색·회전 지연이 없어 블로킹이 줄므로 스핀들을 0으로 보고, 코어 수준(또는 그 이하)에서 시작**하는 편이 맞다.
  - 4코어 + HDD 1개 → 9(반올림해 10). 이 값이 HikariCP 기본값 10과 우연히 일치한다.
- 왜 작은 풀이 더 빠른가: 커넥션 수가 DB 코어 수를 크게 넘으면 DB 내부에서도 컨텍스트 스위칭, 버퍼 풀 래치 경합, InnoDB 내부 락 경합이 늘어난다. 처리량은 정체되고 대기 시간만 길어진다.
- 결론: **풀은 DB가 감당하는 동시성에 맞추고, 나머지 요청은 애플리케이션에서 대기·거절·대기열로 흡수**한다. 풀 크기는 부하 테스트로 TPS·p99가 꺾이는 지점을 찾아 정하고, 공식은 그 시작점으로만 쓴다.

### 1.5 DB 쪽 한도와 전체 합산

- MySQL 8.0의 `max_connections` 기본값은 **151**, `back_log` 기본값도 151이다. 커넥션을 받아주는 큐까지 합쳐 151 규모에서 시작한다는 뜻이다.
- 애플리케이션 인스턴스가 늘면 곱해진다. 인스턴스 3대 × 풀 10 = 30이면 여유가 있지만, 20대 × 50 = 1000이면 서버 한도를 넘어 `ERROR 1040 (HY000): Too many connections`가 난다.
- 커넥션은 애플리케이션만 쓰지 않는다. 합산 대상은 다음과 같다.
  - 애플리케이션 인스턴스 수 × `maximumPoolSize`
  - 배치·스케줄러 프로세스
  - 모니터링 exporter, 헬스체크
  - 마이그레이션 도구(Flyway/Liquibase), 운영자 세션
- 계정 단위 상한이 필요하면 `max_user_connections`(기본 0 = 무제한)를 쓴다. 읽기 전용 계정과 리플리카를 분리할 때 계정별로 상한을 걸면 한쪽 폭주가 다른 쪽을 막지 않는다.
- 실제 한도가 의심되면 서버에서 바로 확인한다.

```sql
-- 파일 경로: docs/sql/pool-diagnostics.sql
SHOW VARIABLES LIKE 'max_connections';                  -- 기본 151
SHOW VARIABLES LIKE 'wait_timeout';                     -- 기본 28800 (초)
SHOW STATUS LIKE 'Threads_connected';                   -- 현재 연결 수
SHOW STATUS LIKE 'Threads_running';                     -- 실제로 일하는 스레드 수
SHOW STATUS LIKE 'Max_used_connections';                -- 기동 후 최대 동시 연결
SHOW STATUS LIKE 'Connection_errors_max_connections';   -- 한도 초과로 거절된 횟수
SHOW PROCESSLIST;                                       -- Time이 큰 커넥션 = 오래 점유 중
```

- `Threads_connected`는 많고 `Threads_running`은 적으면 "커넥션은 잡혀 있는데 DB는 노는" 상태다. 즉 원인은 DB가 아니라 **애플리케이션이 커넥션을 쥐고 있는 코드**다(2.3).

### 1.6 타임아웃 정합: `maxLifetime` < DB·네트워크 idle timeout

- 기본값끼리는 충돌하지 않는다. HikariCP `maxLifetime` 기본 **30분**, MySQL `wait_timeout`·`interactive_timeout` 기본 **28800초(8시간)**.
- 문제는 값을 바꿀 때 생긴다. 다음 중 하나라도 `maxLifetime`보다 짧으면, 이미 끊긴 커넥션을 풀이 살아 있다고 믿고 대여한다.
  - MySQL `wait_timeout`을 짧게 조정(예: 60초, 600초)
  - 로드밸런서·NAT·방화벽의 idle timeout(AWS NLB 기본 350초)
  - RDS Proxy·PgBouncer·Aurora 커넥션 관리 계층의 유휴 정리
- 증상은 첫 쿼리에서 터진다.

```
Communications link failure
The last packet successfully received from the server was 30,001 milliseconds ago...
No operations allowed after connection closed.
```

- 규칙: **`maxLifetime`을 DB·프록시의 idle timeout보다 몇 초 짧게** 잡는다. `keepaliveTime`으로 유휴 커넥션을 주기적으로 ping하면 조기 만료를 한 번 더 막을 수 있다. HikariCP README는 드물게 "풀이 0으로 떨어져 회복하지 않는" 상황을 막기 위해 TCP keepalive(JDBC 드라이버 옵션 또는 OS 설정)도 권장한다.
- 반대로 `leakDetectionThreshold`는 대여 시점마다 스택을 캡처하므로 비용이 있다. 운영 평시에는 0(비활성), 누수가 의심되는 기간에만 수 초~수십 초로 켠다.

### 1.7 트랜잭션 경계가 곧 커넥션 점유 시간

- `DataSourceTransactionManager`는 트랜잭션 시작 시점에 커넥션을 획득하고 커밋/롤백 후 반납한다. `JpaTransactionManager`는 첫 SQL 시점까지 물리 커넥션 획득을 미루지만(지연 획득), **트랜잭션이 열려 있는 동안 커넥션은 동기화 자원으로 묶여 반납되지 않는다.**
- 따라서 `@Transactional` 메서드의 길이가 곧 커넥션 점유 시간이다. 그 안에 HTTP 호출, 파일 업로드, 메일 발송, 외부 PG 승인 대기, `Thread.sleep`이 들어가면 그 시간만큼 풀에서 커넥션이 사라진다. 트랜잭션 안에서 `SELECT ... FOR UPDATE`로 락을 기다리는 시간도 똑같이 커넥션을 태운다.
- 반대로 트랜잭션 밖의 단순 조회는 SQL 한 번 동안만 커넥션을 빌렸다 반납한다. 즉 **긴 점유는 거의 항상 트랜잭션에서 온다.**
- OSIV(`spring.jpa.open-in-view`, Spring Boot 기본값 `true`)는 요청 전체 동안 `EntityManager`를 열어 둔다. 뷰 렌더링 중 지연 로딩이 일어나면 트랜잭션 경계 밖에서 추가 SQL이 나가고, 그 시점에 커넥션을 다시 잡는다. 쿼리 시점이 예측되지 않고 커넥션 점유가 요청 길이에 끌려가므로, API 서버에서는 `false`가 기본값이어야 한다.

---

## 2. 실무 적용 및 주의사항 (Edge Cases)

### 2.1 권장 설정 (application.yml)

```yaml
# 파일 경로: src/main/resources/application.yml
spring:
  datasource:
    url: jdbc:mysql://db:3306/study?characterEncoding=UTF-8&serverTimezone=Asia/Seoul&rewriteBatchedStatements=true
    username: ${DB_USERNAME}
    password: ${DB_PASSWORD}
    hikari:
      pool-name: study-pool
      maximum-pool-size: 10        # 인스턴스 수 × 이 값이 MySQL max_connections(기본 151) 안에 들어와야 한다
      minimum-idle: 10             # HikariCP 기본은 maximum-pool-size와 동일(고정 크기 풀). 스파이크에 유리
      connection-timeout: 3000     # 기본 30000ms는 사용자 요청 경로에 너무 길다. DB 지연 SLA에 맞춰 축소
      validation-timeout: 2000     # connectionTimeout보다 작아야 한다(최소 250ms)
      max-lifetime: 1740000        # 29분. DB·프록시 idle timeout보다 몇 초 짧게 (MySQL wait_timeout 기본 28800초)
      keepalive-time: 120000       # 유휴 커넥션 ping 주기. 기본값은 버전에 따라 다르므로 명시하는 편이 안전
      leak-detection-threshold: 0  # 평시 0, 누수 진단 기간에만 5000~10000
  jpa:
    open-in-view: false            # 뷰 렌더링까지 영속성 컨텍스트를 열어 두지 않는다
    properties:
      hibernate.jdbc.batch_size: 100   # 배치 INSERT/UPDATE로 왕복을 줄여 점유 시간 자체를 줄인다
```

- `minimum-idle`을 `maximum-pool-size`와 같게 두면 고정 크기 풀로 동작한다. HikariCP 문서도 스파이크 대응과 예측 가능성을 위해 이 설정을 권장한다.
- `validation-timeout`은 `connectionTimeout`보다 반드시 작아야 한다. 크면 검증 대기 중에 대여 타임아웃이 먼저 걸려 원인 파악이 어려워진다.

### 2.2 사이징 계산을 코드로 남기기 (programmatic 설정)

설정 파일만으로는 "왜 10인가"가 남지 않는다. 인스턴스 수와 DB 코어 수를 입력으로 풀 크기를 계산하면 운영 중 인스턴스를 늘릴 때 함께 조정된다.

```java
// 파일 경로: src/main/java/study/pool/config/DataSourceConfig.java
package study.pool.config;

import com.zaxxer.hikari.HikariConfig;
import com.zaxxer.hikari.HikariDataSource;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import javax.sql.DataSource;

@Configuration
public class DataSourceConfig {

    /**
     * yml의 spring.datasource.hikari를 쓰는 경우 이 빈은 필요 없다.
     * 인스턴스 수·DB 코어 수에 따라 풀 크기를 계산해야 할 때만 사용한다.
     */
    @Bean
    public DataSource dataSource(
            @Value("${spring.datasource.url}") String url,
            @Value("${spring.datasource.username}") String username,
            @Value("${spring.datasource.password}") String password,
            @Value("${db.pool.db-core-count:4}") int dbCoreCount,
            @Value("${db.pool.instances:1}") int instances,
            @Value("${db.pool.max-connections:151}") int dbMaxConnections) {

        // 시작점 공식: (코어 수 × 2) + 스핀들 수. SSD면 스핀들을 0으로 본다.
        int recommended = dbCoreCount * 2;

        // 인스턴스가 여러 대면 DB 한도를 나눠 갖는다. 모니터링·배치·마이그레이션 몫으로 10%를 남긴다.
        int headroom = Math.max(1, dbMaxConnections / 10);
        int perInstanceLimit = Math.max(1, (dbMaxConnections - headroom) / instances);

        // 둘 중 작은 값을 쓰고, 최소 2개는 보장한다(1개는 중첩 트랜잭션에서 자기 자신과 교착한다 — 2.5).
        int poolSize = Math.max(2, Math.min(recommended, perInstanceLimit));

        HikariConfig config = new HikariConfig();
        config.setJdbcUrl(url);
        config.setUsername(username);
        config.setPassword(password);
        config.setPoolName("study-pool");
        config.setMaximumPoolSize(poolSize);
        config.setMinimumIdle(poolSize);
        config.setConnectionTimeout(3_000);
        config.setValidationTimeout(2_000);
        config.setMaxLifetime(1_740_000);          // 29분
        config.setKeepaliveTime(120_000);
        config.setLeakDetectionThreshold(0);
        return new HikariDataSource(config);
    }
}
```

### 2.3 가장 흔한 고갈 원인: 트랜잭션 안의 외부 호출

외부 PG 승인(평균 800ms, p99 3초)을 트랜잭션 안에서 호출하는 코드를 보자.

```java
// 파일 경로: src/main/java/study/pool/order/OrderService.java
package study.pool.order;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
public class OrderService {

    private final OrderRepository orderRepository;
    private final OrderTxService orderTxService;
    private final PaymentClient paymentClient;

    public OrderService(OrderRepository orderRepository,
                        OrderTxService orderTxService,
                        PaymentClient paymentClient) {
        this.orderRepository = orderRepository;
        this.orderTxService = orderTxService;
        this.paymentClient = paymentClient;
    }

    // (X) 트랜잭션 안에서 외부 승인을 기다린다.
    //     커넥션 + row lock을 승인 응답 시간(p99 3초)만큼 함께 점유한다.
    //     동시 주문 20건이면 풀 10개가 전부 이 대기에 묶여 다른 API까지 마비된다.
    @Transactional
    public void payWrong(Long orderId) {
        Order order = orderRepository.findByIdForUpdate(orderId).orElseThrow();
        PaymentResult result = paymentClient.approve(order);   // ← 여기서 최대 3초
        order.markPaid(result.transactionId());
    }

    // (O) 외부 호출은 트랜잭션 밖에서, 상태 전이는 짧은 트랜잭션으로.
    public void payRight(Long orderId, String idempotencyKey) {
        Order order = orderRepository.findById(orderId).orElseThrow();   // 짧은 조회
        if (order.isPaid()) {
            return;                                                      // 멱등: 이미 처리된 요청
        }
        // 커넥션을 잡지 않은 상태에서 외부 호출. 재시도는 멱등 키로 안전하게 만든다.
        PaymentResult result = paymentClient.approve(order, idempotencyKey);
        // 짧은 쓰기 트랜잭션. 별도 빈이어야 @Transactional 프록시가 적용된다(자가 호출 회피).
        orderTxService.markPaid(orderId, result.transactionId());
    }
}
```

```java
// 파일 경로: src/main/java/study/pool/order/OrderTxService.java
package study.pool.order;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
public class OrderTxService {

    private final OrderRepository orderRepository;

    public OrderTxService(OrderRepository orderRepository) {
        this.orderRepository = orderRepository;
    }

    /** 외부 I/O가 없는 짧은 쓰기 트랜잭션. 여기에 HTTP 호출을 넣지 않는다. */
    @Transactional
    public boolean markPaid(Long orderId, String pgTransactionId) {
        int updated = orderRepository.markPaid(
                orderId, pgTransactionId, OrderStatus.PAID, OrderStatus.READY);
        // 0건이면 이미 다른 요청이 결제 완료 처리한 것 → 중복 승인 방어
        return updated == 1;
    }
}
```

```java
// 파일 경로: src/main/java/study/pool/order/OrderRepository.java
package study.pool.order;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Modifying;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;

public interface OrderRepository extends JpaRepository<Order, Long> {

    // 조건부 UPDATE: 상태가 READY일 때만 PAID로 바꾼다. 영향 행 수로 성공을 판정하므로
    // 중복 결제 콜백·재시도에도 안전하다(멱등).
    @Modifying(clearAutomatically = true, flushAutomatically = true)
    @Query("update Order o set o.status = :paid, o.pgTransactionId = :pgTxId " +
           "where o.id = :id and o.status = :ready")
    int markPaid(@Param("id") Long id,
                 @Param("pgTxId") String pgTxId,
                 @Param("paid") OrderStatus paid,
                 @Param("ready") OrderStatus ready);
}
```

- 개선안의 트레이드오프: 결제는 승인됐는데 `markPaid`가 실패하면 "PG는 승인, 우리 DB는 미결제" 상태가 남는다. 이건 트랜잭션으로 풀 수 없는 문제이므로 **상태 머신(READY → PAYING → PAID/FAILED) + 재조회(reconciliation) 배치 + 멱등 키**로 다룬다. 커넥션을 오래 잡는 것보다 이 방식이 장애 범위가 훨씬 작다.
- 코드 리뷰에서 실제로 자주 나오는 변형: 트랜잭션 안 파일 업로드(S3), 트랜잭션 안 메일 발송, 트랜잭션 안 `RestTemplate`/`WebClient` 동기 호출, 트랜잭션 안 분산락 대기. 모두 같은 처방(경계 분리)을 쓴다.

### 2.4 커넥션 고갈 진단 절차

증상이 나타나면 "풀을 늘린다"로 시작하지 말고, **누가 오래 쥐고 있는지**를 먼저 본다.

```java
// 파일 경로: src/main/java/study/pool/diagnostics/PoolMetricsLogger.java
package study.pool.diagnostics;

import com.zaxxer.hikari.HikariDataSource;
import com.zaxxer.hikari.HikariPoolMXBean;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.scheduling.annotation.Scheduled;
import org.springframework.stereotype.Component;

import javax.sql.DataSource;

@Component
public class PoolMetricsLogger {

    private static final Logger log = LoggerFactory.getLogger(PoolMetricsLogger.class);

    private final String poolName;
    private final HikariPoolMXBean pool;

    public PoolMetricsLogger(DataSource dataSource) {
        HikariDataSource hikari = dataSource.unwrap(HikariDataSource.class);
        this.poolName = hikari.getPoolName();
        this.pool = hikari.getHikariPoolMXBean();
    }

    /** 대기 스레드가 생겼을 때만 경고를 남긴다. 평시에는 조용해야 로그가 신호가 된다. */
    @Scheduled(fixedDelay = 10_000)
    public void logPoolState() {
        int awaiting = pool.getThreadsAwaitingConnection();
        if (awaiting == 0) {
            return;
        }
        log.warn("hikari pool={} total={} active={} idle={} awaiting={}",
                poolName,
                pool.getTotalConnections(),
                pool.getActiveConnections(),
                pool.getIdleConnections(),
                awaiting);
    }
}
```

진단 순서는 다음과 같다.

| 단계 | 확인 | 판정 기준 |
| --- | --- | --- |
| 1. 로그 | `Connection is not available, request timed out after N ms` | 풀 이름·대기 시간 확인. N이 `connectionTimeout`과 같으면 순수 고갈 |
| 2. 메트릭 | `hikaricp.connections.pending`, `hikaricp.connections.active`, `hikaricp.connections.timeout` | `pending`이 지속적으로 0 초과, `active`가 `maximumPoolSize`에 붙어 있으면 고갈 |
| 3. 스레드 덤프 | `jstack <pid>`에서 `HikariPool.getConnection` 대기 스레드의 호출 스택 | 어떤 서비스 메서드가 커넥션을 잡고 있는지 특정 |
| 4. DB | `SHOW PROCESSLIST`, `Threads_connected`/`Threads_running` | 연결은 많은데 실행 중이 적으면 애플리케이션 측 점유 문제 |
| 5. 코드 | 트랜잭션 안 외부 I/O·락 대기·대량 배치, OSIV, 풀 크기 1 여부 | 2.3·2.5의 패턴 확인 |

- 3단계가 가장 결정적이다. `http-nio-8080-exec-*` 스레드가 `HikariPool.getConnection`에서 멈춰 있고, 그 아래 스택에 `PaymentClient.approve`가 있으면 원인이 바로 드러난다.
- Micrometer를 쓰면 Spring Boot Actuator가 `hikaricp.*` 메트릭을 자동 등록한다. 알림은 `pending > 0`이 1분 지속, 또는 `timeout` 카운터 증가율 기준으로 건다. `active`만 보고 알리면 순간 버스트마다 울린다.
- 로그에 풀 상태를 남길 때 `active`/`idle`/`awaiting`을 함께 남기는 이유: `active=10, idle=0, awaiting=0`은 "정상 포화", `active=10, idle=0, awaiting=30`은 "고갈", `active=2, idle=8, awaiting=0`은 "여유"다. 숫자 하나로는 구분되지 않는다.

### 2.5 풀 크기 1 + 중첩 트랜잭션 = 자기 자신과의 교착 (pool-locking)

- HikariCP 문서의 자원 할당 공식은 다음과 같다.

```
pool size = Tn × (Cm − 1) + 1     (Tn: 최대 스레드 수, Cm: 한 스레드가 동시에 쥐는 최대 커넥션 수)
```

  - 스레드 3개가 각각 커넥션 2개를 필요로 하면 `3 × (2 − 1) + 1 = 4`가 필요하다.
- 실무에서 만나는 형태:
  - `maximumPoolSize=1`인 테스트/로컬 설정에서 바깥 트랜잭션이 커넥션을 잡은 채 `REQUIRES_NEW` 내부 메서드를 호출 → 두 번째 커넥션을 영원히 못 얻고 `connectionTimeout`까지 대기 후 실패. 로그만 보면 "고갈"이지만 실제로는 **자기 자신이 잡은 커넥션 때문에** 생긴 교착이다.
  - 쓰기 DataSource와 읽기 DataSource를 한 트랜잭션에서 섞어 쓰는 경우, 스레드당 커넥션 2개를 잡는다. 두 풀의 크기를 각각 사이징해야 한다.
- 방어: 풀 크기를 최소 2 이상으로 두고(2.2의 `Math.max(2, ...)`), 한 트랜잭션 안에서 두 개의 DataSource를 넘나들지 않는다. 불가피하면 위 공식으로 최소 크기를 계산한다.

### 2.6 읽기/쓰기 분리와 `AbstractRoutingDataSource`

- 라우팅 DataSource는 기본적으로 **트랜잭션 시작 시점**에 어떤 DataSource를 쓸지 결정한다. 그래서 `@Transactional(readOnly = true)`로 들어온 요청도 트랜잭션 시작 시 라우팅 키가 정해져 리플리카로 가지 않는다.
- 해결은 `LazyConnectionDataSourceProxy`로 실제 커넥션 획득을 첫 SQL 시점까지 미루는 것이다. 이때 커넥션은 첫 쿼리에서 잡히므로 트랜잭션 시작 비용이 줄고, 읽기 전용 트랜잭션이 리플리카 풀을 점유한다.
- 주의: 풀이 2개가 되면 DB 한도도 2배로 계산해야 하고, 한 트랜잭션에서 읽기와 쓰기를 섞으면 커넥션 2개를 잡는다. 리플리카 지연(replication lag) 때문에 "쓰고 바로 읽기"는 프라이머리로 보내야 한다.

### 2.7 PreparedStatement 캐시는 드라이버에서

- HikariCP는 statement 캐시를 제공하지 않는다. 설계 철학이다. 풀 계층 캐시는 커넥션 수 × 쿼리 수만큼 실행 계획을 중복 보관하게 되어(예: 쿼리 250개 × 커넥션 20개 = 계획 5000개) 메모리와 서버 자원을 낭비한다.
- 대신 MySQL Connector/J 옵션을 쓴다.

```yaml
# 파일 경로: src/main/resources/application.yml (datasource.url에 붙이는 형태)
# jdbc:mysql://db:3306/study
#   ?cachePrepStmts=true                # 기본 false. 이게 꺼져 있으면 아래 두 옵션은 무효
#   &prepStmtCacheSize=250              # 커넥션당 캐시 개수. 드라이버 기본 25, 권장 250~500
#   &prepStmtCacheSqlLimit=2048         # 캐시할 SQL 최대 길이. ORM이 만드는 SQL은 기본값을 넘기 쉽다
#   &useServerPrepStmts=true            # 서버 측 prepared statement 사용
#   &rewriteBatchedStatements=true      # 배치 INSERT를 멀티 밸류 INSERT로 변환
```

- `useServerPrepStmts=true`는 서버의 prepared statement 슬롯을 소비한다. 커넥션 수 × `prepStmtCacheSize`가 서버 한도(`max_prepared_stmt_count`)에 닿지 않는지 확인한다.
- 배치가 실제로 묶이려면 Hibernate `jdbc.batch_size`와 `rewriteBatchedStatements`가 함께 필요하다. 그리고 `GenerationType.IDENTITY`는 INSERT 후 키를 즉시 받아야 해서 JDBC 배치를 무효화한다. 대량 INSERT에는 `SEQUENCE`/`TABLE` 전략을 쓴다.

### 2.8 가상 스레드(Java 21)와 커넥션 풀

- 가상 스레드는 **스레드 대기 비용**을 낮추는 기술이지, DB 커넥션을 늘려주는 기술이 아니다. 톰캣 스레드를 가상 스레드로 바꿔도 풀 크기를 늘릴 근거가 되지 않는다. 오히려 동시 요청 수가 늘어나 `pending`만 커지고 DB는 그대로다.
- JDK 21에서는 `synchronized` 블록에서 대기하는 가상 스레드가 캐리어 스레드에 고정(pinning)된다. JDBC 드라이버나 라이브러리가 내부적으로 `synchronized`를 쓰는 구간이 있으면 스레드만 늘고 처리량이 오르지 않을 수 있다. 이 문제는 JDK 24의 JEP 491에서 해소됐다.
- HikariCP는 대여 핫패스에서 `synchronized`를 쓰지 않는 `ConcurrentBag` 구조라 가상 스레드 환경에서 병목이 되기 어렵다. 다만 풀 크기는 그대로 두고 `connectionTimeout`과 요청 타임아웃을 함께 조정해야 한다. 스레드가 무한정 늘어나는데 커넥션이 10개면, 10개 뒤에 수백 개가 줄을 서는 그림이 된다.

### 2.9 증상별 체크리스트

| 증상 | 1차 의심 | 확인 | 조치 |
| --- | --- | --- | --- |
| `Connection is not available ... 30000ms` | 커넥션 고갈 | `awaiting`, 트랜잭션 안 외부 I/O | 경계 분리, `connectionTimeout` 축소, 필요하면 풀 증설 |
| `Communications link failure` | DB/프록시가 먼저 끊음 | `wait_timeout`, LB idle timeout, `maxLifetime` | `maxLifetime`을 더 짧게, `keepaliveTime` 설정 |
| `Too many connections` (1040) | DB 한도 초과 | 인스턴스 수 × 풀 크기 합계 | 풀 축소, `max_connections` 조정, 계정별 상한 |
| `No operations allowed after connection closed` | 만료 커넥션 재사용 | 1.6과 동일 | 1.6과 동일 |
| 응답 시간만 증가, DB는 한가 | 대기열이 애플리케이션에 쌓임 | 톰캣 스레드 수 vs 풀 크기 | 벌크헤드·레이트 리미터·비동기화 |
| 특정 API만 느려짐 | 그 API의 긴 트랜잭션 | p99 트랜잭션 시간, `hikaricp.connections.usage` | 쿼리·호출 분리 |

- 톰캣 `server.tomcat.threads.max` 기본값은 200이다. 풀이 10이면 최대 190개 스레드가 커넥션을 기다린다. 이 구조 자체는 정상이지만, 대기 시간이 요청 타임아웃을 넘으면 사용자는 504를 본다. 풀 크기와 톰캣 스레드 수, 게이트웨이 타임아웃을 한 세트로 보고 조정한다.

---

## 3. 기술 면접 / 실전 예상 질문 & 답변 팁

**Q. 커넥션 풀 크기는 어떻게 결정하나요?**
- **A.** 먼저 DB가 감당하는 동시성에서 출발합니다. 리틀의 법칙으로 `피크 TPS × 트랜잭션 평균 점유 시간`을 구해 하한을 잡고, `(코어 수 × 2) + 스핀들 수` 공식을 시작점으로 부하 테스트를 하며 TPS와 p99가 꺾이는 지점을 찾습니다. 그다음 인스턴스 수를 곱해 MySQL `max_connections`(기본 151)와 배치·모니터링 커넥션까지 합산해 한도 안에 들어오는지 확인합니다. HikariCP 기본값이 10인 것은 이 규모의 시작점으로 합리적이기 때문입니다.

**Q. 풀 크기를 늘리면 왜 오히려 느려질 수 있나요?**
- **A.** 커넥션 수가 DB 코어 수를 크게 넘으면 DB 내부에서 컨텍스트 스위칭, 버퍼 풀 래치 경합, InnoDB 내부 락 경합이 늘어납니다. 처리량은 정체되고 각 쿼리의 대기 시간만 길어지죠. HikariCP 문서가 인용한 Oracle 실측에서도 풀을 2048개에서 96개로 줄였을 때 응답 시간이 약 100ms에서 2ms로 개선됐습니다. 즉 풀은 크게 잡는 것이 아니라 DB 처리 능력에 맞춰 작게 잡고, 남는 요청은 대기·거절·대기열로 흡수하는 것이 맞습니다.

**Q. `Connection is not available, request timed out after 30000ms`가 발생했습니다. 어떻게 진단하나요?**
- **A.** 먼저 풀을 늘리지 않고 누가 오래 쥐고 있는지 봅니다. (1) 로그에서 대기 시간이 `connectionTimeout`과 같은지 확인해 순수 고갈인지 판단하고, (2) `hikaricp.connections.pending`이 지속되는지와 `active`가 최대치에 붙어 있는지 확인하고, (3) `jstack`으로 `HikariPool.getConnection`에서 대기 중인 스레드의 호출 스택을 보고 어떤 서비스가 커넥션을 잡고 있는지 특정하고, (4) DB에서 `Threads_connected`는 많은데 `Threads_running`이 적으면 애플리케이션 점유 문제로 확정합니다. 가장 흔한 원인은 트랜잭션 안의 외부 API 호출이나 락 대기입니다.

**Q. `maxLifetime`과 MySQL `wait_timeout`은 어떤 관계인가요?**
- **A.** `maxLifetime`은 풀이 커넥션을 폐기하는 최대 수명이고, `wait_timeout`은 MySQL이 유휴 세션을 끊는 시간입니다. 기본값은 각각 30분과 28800초(8시간)라 충돌하지 않지만, DB나 로드밸런서의 idle timeout을 `maxLifetime`보다 짧게 바꾸면 이미 끊긴 커넥션을 풀이 대여해 `Communications link failure`가 납니다. 그래서 `maxLifetime`을 DB·프록시 timeout보다 몇 초 짧게 잡고, `keepaliveTime`으로 유휴 커넥션을 주기적으로 ping합니다. 참고로 `maxLifetime`에 도달한 커넥션도 사용 중이면 닫지 않고 반납 시점에 폐기하므로, 이 값이 만료를 완전히 보장하지는 않습니다.

**Q. 트랜잭션 안에서 외부 API를 호출하면 왜 위험한가요? 대안은?**
- **A.** 트랜잭션이 열려 있는 동안 커넥션이 반납되지 않으므로, 외부 응답 시간만큼 커넥션과 row lock을 함께 점유합니다. p99가 3초인 PG 승인을 트랜잭션 안에서 호출하면 동시 요청 수만큼 풀이 순식간에 고갈되고, 무관한 API까지 대기하게 됩니다. 대안은 외부 호출을 트랜잭션 밖으로 빼고, 상태 전이를 짧은 트랜잭션으로 처리하며, 재시도를 멱등 키와 조건부 UPDATE(`WHERE status = 'READY'`)로 안전하게 만드는 것입니다. 외부 호출과 DB 쓰기 사이의 불일치는 상태 머신과 재조회 배치로 다룹니다.

**Q. 풀 크기가 1일 때 `REQUIRES_NEW`를 호출하면 왜 멈추나요?**
- **A.** 바깥 트랜잭션이 유일한 커넥션을 잡고 있는 상태에서 `REQUIRES_NEW`는 새 커넥션을 요구합니다. 풀에 여유가 없으니 자기 자신이 반납하기를 기다리는 교착이 되고, `connectionTimeout` 후 예외로 끝납니다. 자원 할당 공식으로 필요한 최소 크기를 계산할 수 있습니다. `pool size = Tn × (Cm − 1) + 1`이고, 한 스레드가 커넥션 2개를 쓰면 최소 2개가 필요합니다. 실무에서는 이런 교착을 피하려 풀을 1로 두지 않고, 한 트랜잭션에서 DataSource 두 개를 넘나들지 않습니다.

**Q. HikariCP가 다른 커넥션 풀보다 빠른 이유는 무엇인가요?**
- **A.** 대여/반납 경로를 `ConcurrentBag`이라는 락 없는 구조로 처리합니다. 스레드 로컬 리스트에서 먼저 찾고, 없으면 공유 리스트와 handoff 큐를 거치므로 경합이 적습니다. 여기에 `ProxyConnection`으로 반납을 가볍게 만들고, `PoolEntry`가 연 `Statement`를 `FastList`로 추적해 정리 비용을 줄입니다. 또 statement 캐시를 풀에 두지 않아 메모리 사용이 예측 가능합니다. 즉 구조적 단순함과 낮은 경합이 속도의 근거입니다.

**Q. OSIV(`open-in-view`)를 켜 두면 어떤 문제가 생기나요?**
- **A.** 요청 전체 동안 `EntityManager`가 열려 있어 뷰 렌더링 중 지연 로딩이 가능해집니다. 편해 보이지만 트랜잭션 경계 밖에서 추가 SQL이 나가므로 쿼리 시점이 예측되지 않고, 커넥션 점유가 요청 길이에 끌려가며, 읽기 전용 트랜잭션의 이점도 사라집니다. API 서버에서는 `spring.jpa.open-in-view=false`가 기본값이어야 하고, 필요한 연관 데이터는 트랜잭션 안에서 fetch join이나 DTO 조회로 명시적으로 가져와야 합니다.

---

## 참고

- HikariCP README — Configuration(`connectionTimeout`, `maxLifetime`, `minimumIdle`, `maximumPoolSize`, `leakDetectionThreshold` 기본값): https://github.com/brettwooldridge/HikariCP
- HikariCP Wiki — About Pool Sizing(리틀의 법칙, `(core × 2) + spindle`, pool-locking 공식): https://github.com/brettwooldridge/HikariCP/wiki/About-Pool-Sizing
- HikariCP Wiki — MySQL Configuration(`cachePrepStmts`, `prepStmtCacheSize`, `useServerPrepStmts`): https://github.com/brettwooldridge/HikariCP/wiki/MySQL-Configuration
- MySQL 8.0 Reference Manual — Server System Variables(`max_connections` 151, `wait_timeout` 28800): https://dev.mysql.com/doc/refman/8.0/en/server-system-variables.html
- MySQL 8.0 Reference Manual — `SHOW VARIABLES`(`thread_handling=one-thread-per-connection`, `thread_stack` 286720): https://dev.mysql.com/doc/refman/8.0/en/show-variables.html
- Spring Boot Reference — DataSource 설정과 `spring.jpa.open-in-view` 기본값
- Micrometer — HikariCP 메트릭(`hikaricp.connections.pending`, `hikaricp.connections.timeout` 등)
- JEP 491 — Synchronize Virtual Threads without Pinning(JDK 24)

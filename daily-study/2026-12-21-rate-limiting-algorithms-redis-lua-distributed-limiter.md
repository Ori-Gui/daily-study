# [2026-12-21] Rate Limiting — 토큰 버킷·누수 버킷·슬라이딩 윈도우·GCRA와 Redis Lua 분산 레이트 리미터

> **한 줄 핵심 요약**: Rate Limiting은 "누구의 요청을 단위 시간에 몇 건까지 통과시킬 것인가"를 정하는 앞단 제어이고, 고정 윈도우의 경계 버스트(최대 2×)·토큰 버킷의 리필 수식·슬라이딩 윈도우 카운터의 가중 평균·GCRA의 단일 키 TAT를 구분해 이해해야 하며, 분산 환경에서는 **Redis Lua 원자 실행**(`INCR`+`EXPIRE` race 제거, 클러스터 해시 태그, 시계 소스 통일)과 **429·`Retry-After` 계약**, **fail-open vs fail-closed**를 함께 설계해야 입사 지원 면접과 실무 양쪽에서 통합니다.

---

## 1. 개념 및 동작 원리

### 1.1 Rate Limit의 경계 — 처리율 제한 vs 동시성 제한 vs 쿼터

| 구분 | 질문 | 저장 상태 | 대표 구현 |
| --- | --- | --- | --- |
| **처리율 제한 (Rate Limit)** | "단위 시간에 몇 건까지?" | 토큰 수·카운터 | 이 노트의 주제. Redis 토큰 버킷, Nginx `limit_req`, Spring Cloud Gateway `RequestRateLimiter` |
| **동시성 제한 (Concurrency Limit / Bulkhead)** | "동시에 몇 건까지 처리 중?" | 진행 중 요청 수·세마포어 | Resilience4j Bulkhead, `Semaphore`, Tomcat `maxThreads`, HikariCP 풀 크기(11-29 노트) |
| **쿼터 (Quota)** | "기간 동안 총 몇 건?" | 누적 사용량 | 월간 API 호출 한도, LLM 토큰 예산, 빌링 |

- Rate limit은 **유입 속도**를 제한한다. 이미 처리 중인 느린 요청이 스레드·DB 커넥션을 잡고 있는 상황은 동시성 제한이 더 직접적으로 막는다. Stripe도 요청 rate limiter, 동시성 limiter, 부하 차단(load shedder)을 역할별로 함께 사용한다.
- **어디에 두는가**: CDN/WAF → API Gateway → 웹 계층 Filter/Interceptor → 하위 서비스. 앞단에서 거를수록 뒤 자원(스레드, DB 커넥션, 외부 API 호출)을 아낀다. 반면 `userId`처럼 세밀한 키는 인증이 끝난 뒤에야 알 수 있으므로, 애플리케이션 Filter는 **Spring Security 필터 체인(-100) 뒤**에 둔다.
- 이 노트는 알고리즘·분산 저장소·앱 구현에 집중한다. 게이트웨이 계층의 Nginx `limit_req`(누수 버킷, `burst`·`nodelay`·기본 503→`limit_req_status 429`) 설정은 12-04 Nginx 노트에서 다뤘다.

### 1.2 알고리즘 6종 — 상태와 경계 버그

#### ① 고정 윈도우 (Fixed Window Counter)

가장 단순하다. `now`를 윈도우 크기로 나눈 구간 번호를 키에 붙여 `INCR`하고, 첫 요청이면 `EXPIRE`를 건다.

```text
key = rl:fw:{user:42}:orders:29485300   (60초 윈도우 번호)
count = INCR key
if count == 1: EXPIRE key 60
허용 조건: count <= limit
```

- 장점: O(1) 메모리·O(1) 연산, 구현이 쉽다.
- 단점: **윈도우 경계 버스트** — 1분 100건 한도라면 12:00:59에 100건, 12:01:00에 100건을 보내 **약 1초 사이에 200건(2×)** 이 통과한다.
- `INCR`과 `EXPIRE`를 따로 호출하면 그 사이 프로세스가 죽었을 때 TTL 없는 키가 남아 한도가 영원히 리셋되지 않는다(→ 1.3, 2.2).

#### ② 슬라이딩 윈도우 로그 (Sliding Window Log)

요청마다 타임스탬프를 기록하고, "지금부터 정확히 W초 전까지"의 개수를 센다. Redis에서는 ZSET을 쓴다.

```text
ZREMRANGEBYSCORE key 0 (now - window)     -- 윈도우 밖 제거
count = ZCARD key
if count + cost > limit: reject
ZADD key now (now + ":" + uuid)           -- member는 반드시 유일하게
EXPIRE key window
```

- 정확도는 **정확(exact)** 하다. 경계 버스트도 없다.
- 메모리가 **O(limit)** — 한도가 큰 API(예: 1만 건/분/user)에는 부적합하다. `ZREMRANGEBYSCORE`·`ZCARD`·`ZADD`를 한 번에 묶어야 원자적이다.
- `ZADD` member를 `now`(밀리초)로만 쓰면 **같은 밀리초에 들어온 여러 요청이 하나의 member로 덮여** 과소 집계된다. UUID나 시퀀스를 붙인다.

#### ③ 슬라이딩 윈도우 카운터 (Sliding Window Counter)

이전 윈도우와 현재 윈도우 **두 카운터**만 두고, 현재 윈도우 안에서 얼마나 지났는지로 이전 윈도우를 가중 평균한다.

```text
windowStart = floor(now / W) * W
elapsed = now - windowStart
estimate = prevCount * (1 - elapsed / W) + currCount
허용 조건: estimate + cost <= limit   → 통과하면 currCount++
TTL: 현재 키와 이전 키 모두 2W 이상 (이전 키를 다음 윈도우에서도 읽어야 함)
```

- Cloudflare 예시: 1분 50건 한도, 현재 분이 15초 지났고 현재 18건, 이전 분 42건 →
  `42 × (60-15)/60 + 18 = 42 × 0.75 + 18 = 49.5` → 다음 1건은 50.5로 초과해 거부.
- Cloudflare가 4억 건(270,000개 출처)을 분석한 결과 오판율 **0.003%**, 실제 처리율과의 평균 차이 6%, 한도 아래인데 막힌 사례(false positive)는 0이었다.
- 메모리는 O(1)(정수 2개). 다만 "이전 윈도우 요청이 균등하게 분포했다"는 가정 때문에, 윈도우 끝에 몰아 보내고 다음 윈도우를 이어 보내는 극단적 트래픽에서는 **최대 ~2×** 까지 허용될 수 있다.

#### ④ 토큰 버킷 (Token Bucket)

`capacity`(버킷 용량 = 버스트 상한)와 `refillPerSec`(초당 보충량 = 지속 처리율) 두 파라미터를 가진다. 요청이 오면 경과 시간만큼 토큰을 보충한 뒤 `cost`만큼 차감한다.

```text
tokens = min(capacity, tokens + elapsedSec * refillPerSec)
if tokens >= cost: tokens -= cost; allow
else: reject, retryAfterMs = ceil((cost - tokens) / refillPerSec * 1000)
```

- **버스트를 허용하면서 장기 평균 속도를 제한**한다. 유휴 후에는 `capacity`만큼 즉시 통과하고, 이후에는 `refillPerSec` 속도로만 통과한다.
- 요청마다 비용을 다르게 줄 수 있다(예: 조회 1토큰, AI 요약 10토큰). Spring Cloud Gateway `redis-rate-limiter`(`replenishRate`·`burstCapacity`·`requestedTokens`)와 AWS API Gateway, Stripe가 이 방식이다.
- 예: `capacity=10`, `refill=2/s`, 유휴 상태에서 10건 버스트 → 10건 모두 통과. 3초 뒤 토큰 6개 보충. `tokens=0.5`에서 1토큰 요청이 거부되면 `retryAfter = (1-0.5)/2 = 250ms`.

#### ⑤ 누수 버킷 (Leaky Bucket)

요청을 큐(버킷)에 넣고 **일정한 속도로 유출**한다. 버킷이 가득 차면 새 요청을 버리거나 대기시킨다.

- 출력 속도가 평탄해진다. 버스트는 큐 대기(지연) 또는 즉시 거부로 흡수한다.
- Nginx `limit_req`: `rate=10r/s`가 유출 속도, `burst=5`는 버킷 용량, `nodelay`는 버스트를 지연 없이 즉시 처리(없으면 지연 처리). 기본 초과 응답은 503이라 `limit_req_status 429;`로 바꿔야 한다.

#### ⑥ GCRA (Generic Cell Rate Algorithm)

누수 버킷을 "다음에 요청이 허용될 예정 시각"인 **TAT(Theoretical Arrival Time)** 하나로 표현한 알고리즘이다. ATM(Asynchronous Transfer Mode) 셀 스케줄러에서 왔고, Redis `redis-cell` 모듈과 Redis 소스의 `GCRA` 구현이 이 방식이다.

```text
T   = period / limit          -- 방출 간격 (예: 1초 10건 → 100ms)
τ   = burst * T               -- 버스트 허용 폭
newTAT = max(TAT, now) + cost * T
allow if now >= newTAT - τ
  → 통과: TAT = newTAT (키 TTL도 함께 갱신)
  → 거부: retryAfter = (newTAT - τ) - now
```

- **키 하나에 숫자(TAT) 하나** — O(1) 메모리·정확한 속도 제한·버스트 허용을 모두 만족한다. 용량(burst)만큼은 순간에 통과하고, 그 뒤에는 T 간격으로만 통과한다.
- 예: 1초 10건, burst 5 → T=100ms, τ=500ms. 유휴 후 5건까지 즉시 통과하고 6번째부터는 100ms마다 1건.
- 시계가 핵심이라 여러 서버가 같은 기준 시각을 써야 한다. 서버 간 시계 오차가 크면 오탐/오허용이 난다.

#### 알고리즘 비교

| 알고리즘 | 키당 상태 | 버스트 허용 | 경계 정확도 | 메모리 | 대표 구현 |
| --- | --- | --- | --- | --- | --- |
| 고정 윈도우 | 카운터 1개 | 윈도우 경계에서 최대 2× | 경계 버그 | O(1) | 단순 `INCR` |
| 슬라이딩 로그 | 요청별 타임스탬프(ZSET) | 없음(정확) | 정확 | O(한도) | Redis ZSET + Lua |
| 슬라이딩 카운터 | 카운터 2개 | 경계 완화(극단 시 ~2×) | 근사(오차 0.003%) | O(1) | Cloudflare, Kong |
| 토큰 버킷 | 토큰·타임스탬프 2필드 | `capacity`만큼 | 지속 속도 정확 | O(1) | Spring Cloud Gateway, AWS API GW, Stripe |
| 누수 버킷 | 카운터/큐 | 큐 대기 또는 거부 | 유출 속도 정확 | O(1)~O(큐) | Nginx `limit_req` |
| GCRA | TAT 1개 | `burst`만큼 | 정확 | O(1) | `redis-cell`, Redis `GCRA` |

- 실무 기본값: **사용자 API는 토큰 버킷**(버스트를 정상 트래픽으로 인정), **단순 저비용 보호는 슬라이딩 카운터나 고정 윈도우**, **정확한 저빈도 제한(로그인 실패 횟수 등)은 슬라이딩 로그**가 무난하다.
- 참고로 토큰 버킷과 GCRA는 버스트 파라미터의 관점만 다를 뿐 수학적으로 동등하게 버스트 허용을 표현한다.

### 1.3 분산 환경 — 왜 Redis + Lua인가

#### ① 인스턴스 로컬 카운터의 한계

Resilience4j `RateLimiter`(기본 `AtomicRateLimiter`)는 `AtomicReference` 기반 **인메모리**다. 인스턴스가 N대면 전체 한도는 N×limit이 되고, 오토스케일링으로 대수가 바뀌면 제한이 흔들린다. 전역 사용자 한도라면 중앙 저장소(Redis)가 필요하다.

#### ② `INCR` + `EXPIRE` race — 원자성이 필요한 이유

```text
INCR  rl:fw:user:42      -- 1 (첫 요청)
(여기서 프로세스 다운 / 네트워크 오류)
EXPIRE rl:fw:user:42 60  -- 실행되지 않음
→ TTL 없는 키가 남아 영구 차단
```

`WATCH`/`MULTI`는 경합이 크면 재시도가 폭증한다. Redis는 **Lua 스크립트를 단일 원자 실행**으로 처리하므로, 읽기→계산→쓰기를 한 번에 묶을 수 있다. `EVALSHA`로 스크립트를 캐시해 호출하고, `NOSCRIPT`(스크립트 캐시 유실·재시작)면 `EVAL`로 폴백한다(Spring Data Redis `DefaultRedisScript`가 처리).

#### ③ Redis Cluster — 해시 태그

멀티 키 스크립트는 **모든 키가 같은 해시 슬롯**에 있어야 한다. 슬라이딩 카운터의 이전·현재 키를

```text
rl:swc:orders:{user:42}:29485300
rl:swc:orders:{user:42}:29485299
```

처럼 `{...}` 해시 태그로 묶으면 같은 슬롯에 저장된다. Spring Cloud Gateway도 `request_rate_limiter.{routeId.id}.tokens` / `.timestamp` 형태로 `{}`를 사용한다.

#### ④ 시계 소스 — `TIME` vs 애플리케이션 시계

- **Redis `TIME`**: 스크립트 안에서 `redis.call('TIME')`을 쓰면 모든 인스턴스가 같은 서버 시계를 사용한다. Redis 5.0+ 기본 효과 복제(effects replication)에서는 비결정적 명령(`TIME`)이 허용된다.
- **함정**: AWS ElastiCache Serverless Redis Cluster 등 일부 관리형 환경은 스크립트 안의 `TIME`을 거부한다(2024년 Elasticache Serverless에서 `TIME is not allowed from script` 사례 보고).
- **애플리케이션 시계(ARGV)**: `nowMillis`를 요청 파라미터로 넘기면 관리형 환경에서도 안전하고 테스트에서 시계를 주입하기 쉽다. 대신 서버 간 NTP 동기화가 전제이고, 오차 범위를 감안해야 한다. Spring Cloud Gateway의 스크립트도 원래 `now`를 인자로 받는 구조였다.
- 여기서는 실무 호환성이 좋은 **애플리케이션 시계 주입**으로 구현하고, 자체 운영 Redis라면 `TIME`으로 바꿔도 된다는 점만 기억한다.

### 1.4 Spring Boot 구현 — Redis Lua 토큰 버킷

#### 디렉토리 구조

```text
src/main/
├── resources/
│   ├── application.yml
│   └── scripts/token_bucket.lua
└── java/com/example/ratelimit/
    ├── config/RateLimitProperties.java
    ├── config/RateLimitConfig.java
    ├── domain/RateLimitResult.java
    ├── application/RedisTokenBucketRateLimiter.java
    └── web/RateLimitFilter.java
```

#### ① Lua 스크립트 — `src/main/resources/scripts/token_bucket.lua`

```lua
-- 토큰 버킷 레이트 리미터 (Redis Lua: 읽기→계산→쓰기를 원자 실행)
-- KEYS[1] = 버킷 해시 키. 예) rl:tb:orders:{user:42}
--   Hash fields: tokens(float, 문자열), ts(마지막 보충 시각 ms)
-- ARGV[1] = capacity      (버킷 최대 토큰 = 허용 버스트)
-- ARGV[2] = refillPerSec  (초당 보충 토큰 = 지속 처리율, > 0)
-- ARGV[3] = cost          (이번 요청이 소비할 토큰, 보통 1)
-- ARGV[4] = nowMillis     (애플리케이션 시계. NTP 동기화 전제)
-- ARGV[5] = ttlSeconds    (유휴 키 만료. capacity/refill 보다 충분히 크게)
-- 반환: { allowed(0|1), remainingTokens, retryAfterMs }

local capacity = tonumber(ARGV[1])
local refill   = tonumber(ARGV[2])
local cost     = tonumber(ARGV[3])
local now      = tonumber(ARGV[4])
local ttl      = tonumber(ARGV[5])

local state    = redis.call('HMGET', KEYS[1], 'tokens', 'ts')
local tokens   = tonumber(state[1])
local lastTs   = tonumber(state[2])
if tokens == nil or lastTs == nil then
    tokens = capacity          -- 새 버킷은 가득 찬 상태로 시작
    lastTs = now
end

-- 경과 시간만큼 보충하되 capacity를 넘지 않는다.
local elapsedSec = math.max(0, now - lastTs) / 1000
tokens = math.min(capacity, tokens + elapsedSec * refill)

local allowed = 0
local retryAfterMs = 0
if tokens >= cost then
    tokens = tokens - cost
    allowed = 1
else
    retryAfterMs = math.ceil(((cost - tokens) / refill) * 1000)
end

redis.call('HSET', KEYS[1], 'tokens', string.format('%.6f', tokens), 'ts', tostring(now))
redis.call('EXPIRE', KEYS[1], ttl)

return { allowed, math.floor(tokens), retryAfterMs }
```

- `refill`이 0이면 0으로 나누는 오류가 나므로 설정 검증에서 `refillPerSec > 0`을 강제한다.
- TTL은 `max(60, ceil(capacity / refill * 2))`초로 잡는다. **TTL이 버킷을 가득 채우는 시간보다 짧으면**, 차단된 사용자가 키 만료로 버킷을 통째로 되돌려 받아 한도를 우회한다. Spring Cloud Gateway도 `ttl = floor(capacity/rate * 2)`를 쓴다.

#### ② 설정 프로퍼티 — `config/RateLimitProperties.java`

```java
// src/main/java/com/example/ratelimit/config/RateLimitProperties.java
package com.example.ratelimit.config;

import org.springframework.boot.context.properties.ConfigurationProperties;

import java.util.List;

@ConfigurationProperties(prefix = "rate-limit")
public record RateLimitProperties(List<Policy> policies) {

    public record Policy(
            String name,          // 정책 이름 (키·메트릭 라벨에 사용, 예: orders-create)
            String pathPattern,   // Ant 패턴 (예: /api/orders/**)
            long capacity,        // 버킷 최대 토큰 = 허용 버스트
            double refillPerSec,  // 초당 보충 토큰 = 지속 처리율 (> 0)
            int cost,             // 요청 1건당 토큰 비용
            String key,           // user | apiKey | ip | global
            boolean failOpen      // Redis 장애 시 통과 여부
    ) {
    }
}
```

```java
// src/main/java/com/example/ratelimit/config/RateLimitConfig.java
package com.example.ratelimit.config;

import org.springframework.boot.context.properties.EnableConfigurationProperties;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import java.time.Clock;

@Configuration
@EnableConfigurationProperties(RateLimitProperties.class)
public class RateLimitConfig {

    @Bean
    public Clock rateLimitClock() {
        return Clock.systemUTC();   // 테스트에서는 Clock.fixed(...) 주입
    }
}
```

#### ③ 결과 DTO — `domain/RateLimitResult.java`

```java
// src/main/java/com/example/ratelimit/domain/RateLimitResult.java
package com.example.ratelimit.domain;

public record RateLimitResult(
        boolean allowed,
        long remainingTokens,
        long retryAfterMillis,
        long capacity,
        double refillPerSec
) {
    public long retryAfterSeconds() {
        return Math.max(1L, (retryAfterMillis + 999L) / 1000L);
    }
}
```

#### ④ 리미터 서비스 — `application/RedisTokenBucketRateLimiter.java`

```java
// src/main/java/com/example/ratelimit/application/RedisTokenBucketRateLimiter.java
package com.example.ratelimit.application;

import com.example.ratelimit.config.RateLimitProperties.Policy;
import com.example.ratelimit.domain.RateLimitResult;
import org.springframework.core.io.ClassPathResource;
import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.data.redis.core.script.DefaultRedisScript;
import org.springframework.stereotype.Component;

import java.time.Clock;
import java.util.List;

@Component
public class RedisTokenBucketRateLimiter {

    private static final DefaultRedisScript<List> TOKEN_BUCKET_SCRIPT = new DefaultRedisScript<>();

    static {
        TOKEN_BUCKET_SCRIPT.setLocation(new ClassPathResource("scripts/token_bucket.lua"));
        TOKEN_BUCKET_SCRIPT.setResultType(List.class);
    }

    private final StringRedisTemplate redisTemplate;
    private final Clock clock;

    public RedisTokenBucketRateLimiter(StringRedisTemplate redisTemplate, Clock clock) {
        this.redisTemplate = redisTemplate;
        this.clock = clock;
    }

    @SuppressWarnings({"unchecked", "rawtypes"})
    public RateLimitResult tryAcquire(String bucketKey, Policy policy) {
        long ttlSeconds = Math.max(60L,
                (long) Math.ceil(policy.capacity() / policy.refillPerSec() * 2));

        List<Long> result = (List<Long>) (List) redisTemplate.execute(
                TOKEN_BUCKET_SCRIPT,
                List.of(bucketKey),
                String.valueOf(policy.capacity()),
                String.valueOf(policy.refillPerSec()),
                String.valueOf(policy.cost()),
                String.valueOf(clock.millis()),
                String.valueOf(ttlSeconds)
        );

        if (result == null || result.size() < 3) {
            throw new IllegalStateException("Unexpected rate limiter script result: " + result);
        }

        boolean allowed = result.get(0) == 1L;
        long remaining = result.get(1);
        long retryAfterMs = result.get(2);
        return new RateLimitResult(allowed, remaining, retryAfterMs,
                policy.capacity(), policy.refillPerSec());
    }
}
```

- `StringRedisTemplate`은 Spring Boot 자동 설정이 `spring.data.redis.*`로 만들어 준다. 레이트 리미터가 모든 요청 앞단에 있으므로 Redis 지연이 곧 전체 지연이 된다. `spring.data.redis.timeout: 200ms`처럼 짧게 잡는다.
- `EVALSHA` 실패(`NOSCRIPT`) 시 폴백은 `DefaultRedisScript` + `RedisTemplate.execute(script, ...)`가 내부에서 처리한다.

#### ⑤ 필터 — `web/RateLimitFilter.java`

```java
// src/main/java/com/example/ratelimit/web/RateLimitFilter.java
package com.example.ratelimit.web;

import com.example.ratelimit.application.RedisTokenBucketRateLimiter;
import com.example.ratelimit.config.RateLimitProperties;
import com.example.ratelimit.config.RateLimitProperties.Policy;
import com.example.ratelimit.domain.RateLimitResult;
import com.fasterxml.jackson.databind.ObjectMapper;
import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.core.Ordered;
import org.springframework.core.annotation.Order;
import org.springframework.http.HttpStatus;
import org.springframework.http.MediaType;
import org.springframework.security.core.Authentication;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.stereotype.Component;
import org.springframework.util.AntPathMatcher;
import org.springframework.web.filter.OncePerRequestFilter;

import java.io.IOException;
import java.util.LinkedHashMap;
import java.util.Map;

@Component
@Order(Ordered.LOWEST_PRECEDENCE - 10)   // Security 필터 체인(-100) 뒤, DispatcherServlet 앞
public class RateLimitFilter extends OncePerRequestFilter {

    private static final Logger log = LoggerFactory.getLogger(RateLimitFilter.class);
    private static final AntPathMatcher PATH_MATCHER = new AntPathMatcher();

    private final RateLimitProperties properties;
    private final RedisTokenBucketRateLimiter rateLimiter;
    private final ObjectMapper objectMapper;

    public RateLimitFilter(RateLimitProperties properties,
                           RedisTokenBucketRateLimiter rateLimiter,
                           ObjectMapper objectMapper) {
        this.properties = properties;
        this.rateLimiter = rateLimiter;
        this.objectMapper = objectMapper;
    }

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain filterChain) throws ServletException, IOException {
        Policy policy = resolvePolicy(request);
        if (policy == null) {
            filterChain.doFilter(request, response);
            return;
        }

        String bucketKey = "rl:tb:" + policy.name() + ":" + resolveSubject(request, policy);

        RateLimitResult result;
        try {
            result = rateLimiter.tryAcquire(bucketKey, policy);
        } catch (RuntimeException e) {
            // Redis 장애: 정책별로 통과(fail-open) 또는 차단(fail-closed)
            log.error("Rate limiter unavailable. policy={}, failOpen={}",
                    policy.name(), policy.failOpen(), e);
            if (policy.failOpen()) {
                filterChain.doFilter(request, response);
                return;
            }
            writeTooManyRequests(response,
                    new RateLimitResult(false, 0, 1_000, policy.capacity(), policy.refillPerSec()));
            return;
        }

        response.setHeader("X-RateLimit-Limit", String.valueOf(policy.capacity()));
        response.setHeader("X-RateLimit-Remaining",
                String.valueOf(Math.max(0, result.remainingTokens())));

        if (!result.allowed()) {
            writeTooManyRequests(response, result);
            return;
        }
        filterChain.doFilter(request, response);
    }

    private Policy resolvePolicy(HttpServletRequest request) {
        String uri = request.getRequestURI();
        for (Policy policy : properties.policies()) {
            if (PATH_MATCHER.match(policy.pathPattern(), uri)) {
                return policy;
            }
        }
        return null;
    }

    private String resolveSubject(HttpServletRequest request, Policy policy) {
        return switch (policy.key()) {
            case "user" -> currentUserId();
            case "apiKey" -> {
                String apiKey = request.getHeader("X-API-Key");
                yield (apiKey == null || apiKey.isBlank())
                        ? "anonymous:" + clientIp(request)
                        // 실서비스에서는 API 키 원문을 Redis 키에 넣지 말 것.
                        // 내부 keyId 또는 SHA-256 해시로 매핑한다.
                        : "key:" + Integer.toUnsignedString(apiKey.hashCode(), 16);
            }
            case "ip" -> clientIp(request);
            default -> "global";
        };
    }

    private String currentUserId() {
        Authentication auth = SecurityContextHolder.getContext().getAuthentication();
        if (auth == null || !auth.isAuthenticated() || "anonymousUser".equals(auth.getPrincipal())) {
            return "anonymous";
        }
        return auth.getName();
    }

    private String clientIp(HttpServletRequest request) {
        // 신뢰하는 프록시가 정리한 remoteAddr만 쓴다.
        // server.forward-headers-strategy=native(Tomcat RemoteIpValve)로 XFF를 검증해야 한다.
        return request.getRemoteAddr();
    }

    private void writeTooManyRequests(HttpServletResponse response,
                                      RateLimitResult result) throws IOException {
        long retryAfterSeconds = result.retryAfterSeconds();
        response.setStatus(HttpStatus.TOO_MANY_REQUESTS.value());   // 429
        response.setHeader("Retry-After", String.valueOf(retryAfterSeconds));
        response.setContentType(MediaType.APPLICATION_PROBLEM_JSON_VALUE);

        Map<String, Object> body = new LinkedHashMap<>();
        body.put("type", "about:blank");
        body.put("title", "Too Many Requests");
        body.put("status", 429);
        body.put("detail", "요청 한도를 초과했습니다. " + retryAfterSeconds + "초 후 다시 시도하세요.");
        objectMapper.writeValue(response.getWriter(), body);
    }
}
```

#### ⑥ 설정 — `src/main/resources/application.yml`

```yaml
spring:
  data:
    redis:
      host: localhost
      port: 6379
      timeout: 200ms        # 리미터가 앞단이라 Redis 지연이 전체 지연으로 전파되면 안 된다

rate-limit:
  policies:
    - name: orders-create
      path-pattern: /api/orders/**
      capacity: 20           # 순간 20건 버스트 허용
      refill-per-sec: 5      # 지속 초당 5건
      cost: 1
      key: user
      fail-open: true
    - name: auth-login
      path-pattern: /api/auth/login
      capacity: 5
      refill-per-sec: 0.1    # 분당 6건 수준 (브루트포스 완화)
      cost: 1
      key: ip
      fail-open: true
```

### 1.5 HTTP 계약 — 429·`Retry-After`·레이트 리밋 헤더

| 항목 | 규격·권장 | 실무 포인트 |
| --- | --- | --- |
| **429 Too Many Requests** | RFC 6585 | 한도 초과는 429다. Nginx `limit_req` 기본 503, Spring Cloud Gateway 기본 429 — 503은 "서비스 불능"이라 구분한다 |
| **`Retry-After`** | RFC 9110 (초 또는 HTTP-date) | 429에는 필수처럼 보내고, 클라이언트가 지킬 수 있는 초 값을 준다. 토큰 버킷은 `retryAfterMs`에서 계산 |
| **`X-RateLimit-Limit/Remaining/Reset`** | 사실상 관행(de facto) | `Reset` 의미가 구현마다 제각각(남은 초, epoch초, ms, 날짜)이라 API 문서에 명시한다 |
| **`RateLimit` / `RateLimit-Policy`** | IETF draft-ietf-httpapi-ratelimit-headers (2026-11 기준 draft-12) | `RateLimit: "default";a=50;w=30` 같은 구조화 헤더. 표준 확정 전이라 `X-*`와 병행하거나 문서화 |
| **응답 본문** | RFC 9457 Problem Details (`application/problem+json`) | `status`·`detail`·`retryAfter`를 담으면 클라이언트가 처리하기 쉽다 |
| **클라이언트 재시도** | 지수 백오프 + 지터, `Retry-After` 준수 | 재시도 폭주(재시도 스톰)를 막는다. 멱등성은 `Idempotency-Key`와 함께 설계(11-19 노트) |

### 1.6 라이브러리·도구 비교

| 도구 | 알고리즘 | 저장소 | 분산 지원 | 특징 |
| --- | --- | --- | --- | --- |
| **Resilience4j `RateLimiter`** | 사이클 기반 권한(사이클마다 `limitForPeriod` 재충전) | 인메모리 `AtomicReference` | ✗ (인스턴스별) | 기본값 `limitForPeriod=50`, `limitRefreshPeriod=500ns`, `timeoutDuration=5s`. 인스턴스 N대면 `한도/N`으로 나눠 설정하지만 오토스케일링엔 부적합 |
| **Bucket4j 8.x** | 토큰 버킷(다중 Bandwidth 가능) | `bucket4j_jdk17-lettuce` + Redis | ✓ | Redis는 CAS(compare-and-swap) Lua로 동시성 제어. 8.23 기준 `Bucket4jLettuce.casBasedBuilder(connection)` / `Bucket.builder().addLimit(l -> l.capacity(...).refillGreedy(...))`. 이전 8.x는 `LettuceBasedProxyManager.builderFor(...)` |
| **Spring Cloud Gateway `RequestRateLimiter`** | 토큰 버킷 Lua | Redis (`spring-boot-starter-data-redis-reactive`) | ✓ | `replenishRate`·`burstCapacity`·`requestedTokens`; 헤더 `X-RateLimit-Remaining/Replenish-Rate/Burst-Capacity/Requested-Tokens`; **Redis 오류 시 기본 fail-open**(스크립트 오류에서 `allowed=1`로 통과) |
| **Nginx `limit_req`** | 누수 버킷 | 공유 메모리 zone | ✗ (호스트 단위) | 가볍고 빠르지만 서버 여러 대를 합친 전역 한도는 못 만든다. `burst`·`nodelay`, `limit_req_status 429` |
| **`redis-cell` 모듈** | GCRA | Redis 모듈 | ✓ | 키 하나로 정확한 버스트+속도 제한. 관리형 Redis에서 모듈 설치가 안 되면 쓸 수 없다 |

---

## 2. 실무 적용 및 주의사항 (Edge Cases)

### 2.1 키 설계 — "누구를 제한하는가"

- **인증 사용자**: `userId`(내부 ID). API는 API Key/테넌트, 비인증·로그인 전은 IP. 정책마다 다르게 잡는다.
- **IP 제한의 함정**:
  - NAT/프록시 뒤 다수 사용자가 한 IP를 공유 → 한 명이 한도에 걸리면 같은 IP 전체가 429(12-04 Nginx 노트의 `$binary_remote_addr` 함정과 동일).
  - IPv6 프라이버시 주소는 회전한다.
  - `X-Forwarded-For`를 그대로 읽으면 클라이언트가 헤더를 위조해 키를 바꿔 우회한다. `server.forward-headers-strategy=native` (Tomcat `RemoteIpValve`)처럼 신뢰할 프록시 홉만 반영한 `remoteAddr`를 쓴다.
- **다차원 정책**: `userId` 한도와 `tenant` 한도, `global` 한도를 모두 두고 **하나라도 초과하면 거부**한다. 이때 "먼저 모두 검사 후 통과할 때만 차감"하도록 설계하거나, 부분 소비를 감수할지 정한다(여러 키를 한 스크립트에서 다루려면 해시 태그를 맞춰야 한다).
- **키에 PII를 넣지 않는다**: 이메일·전화번호를 키에 쓰지 말고 내부 ID나 해시를 쓴다. Redis `KEYS *`·모니터링·백업에 개인정보가 남는다.
- **로그인 전 엔드포인트**: 순수 IP보다 "IP + 계정" 조합으로 크리덴셜 스터핑을 완화하고, 성공/실패에 다른 정책을 둘 수 있다.

### 2.2 원자성·동시성 함정

| 함정 | 내용 | 대응 |
| --- | --- | --- |
| `INCR` + `EXPIRE` 분리 | 사이에 프로세스가 죽으면 TTL 없는 키 → 영구 차단 | Lua 스크립트로 묶기. Redis 7의 `EXPIRE ... NX`도 도움 되지만 원자적 조합이 최선 |
| read-modify-write | 토큰 수를 앱에서 읽고 계산해 쓰면 동시 요청의 갱신 손실(lost update) | Lua 안에서 읽기·계산·쓰기. `WATCH`는 경합 시 재시도 폭증 |
| Redis Cluster `CROSSSLOT` | 멀티 키 스크립트의 키가 다른 슬롯이면 오류 | 해시 태그 `{user:42}`로 묶기 |
| TTL이 너무 짧음 | 버킷이 덜 찼는데 키가 만료 → 가득 찬 상태로 리셋되어 차단 우회 | TTL ≥ `capacity/refill`의 2배. `capacity/refill`보다 양수 여부 검증 |
| 슬라이딩 로그 member 충돌 | `ZADD key now member`에서 같은 ms 요청이 덮여 과소 카운트 | member = `now + ":" + UUID` |
| 스크립트의 `TIME` | 관리형 Redis(ElastiCache Serverless 등)에서 거부될 수 있음 | 애플리케이션 `now`를 ARGV로 전달(NTP 필요). 자체 Redis면 `redis.call('TIME')` 선택 |
| `refill=0` | Lua에서 0 나눗셈 → 오류 | 설정 검증으로 `refillPerSec > 0` 강제. 차단 정책이면 차라리 429 반환 정책으로 |
| 스크립트 결과 타입 | Lua의 숫자·문자열이 Java에서 `Long`·`String`으로 매핑됨 | `List<?>`에서 `Number.longValue()`로 꺼내기. 결과 길이 검증 |

### 2.3 Redis 장애 — fail-open vs fail-closed

- 레이트 리미터는 **보조 제어**다. Redis 장애로 전체 API가 멈추는 게 더 큰 장애다. Stripe는 미들웨어에서 catch하여 **fail-open**을 기본으로 하고, 오류를 알림으로 잡도록 권고한다. Spring Cloud Gateway `RedisRateLimiter`도 Redis 오류 시 `allowed=1`로 통과한다.
- **fail-closed**가 맞는 경우: 한 번 통과되면 비용·보상이 큰 엔드포인트(쿠폰 발급, 대량 발송, 고가 외부 AI 호출), 어뷰징 방어가 최우선인 경로. 대신 Redis 장애가 서비스 장애로 직결된다는 대가를 인정하고 운영 알림·복구 절차를 둔다.
- **완충 장치**: Redis 지연·오류 시 circuit breaker로 빠르게 끊고, 인스턴스 로컬 토큰 버킷(Resilience4j)으로 임시 방어한다. 로컬 한도는 인스턴스당 `전체 한도 / 기대 인스턴스 수` 수준으로 보수적으로 잡는다.
- **타임아웃**: 리미터가 요청 앞단에 있으므로 Redis 명령 타임아웃을 50~200ms로 짧게 잡는다. `spring.data.redis.timeout` 외에 커넥션 풀(lettuce) 대기도 점검한다.

### 2.4 핫키·확장성·성능

- **전역 한도(global)** 는 키 하나에 모든 요청이 몰려 Redis 단일 샤드 병목이 된다. 초당 수십만 요청 규모라면 버킷을 N개로 샤딩하거나 근사치(예: 로컬 버킷 + 주기 동기화)를 허용한다.
- 슬라이딩 로그는 고빈도 한도에 쓰지 않는다. ZSET 멤버 수만큼 메모리와 명령 비용이 커진다.
- 매 요청 Lua 1회 RTT가 추가된다. 1차는 CDN·게이트웨이에서 넓게 거르고, 앱 계층은 사용자·비즈니스 정책에 집중한다.
- 멀티 리전·멀티 AZ: 리전 간 Redis 동기화는 지연·정합이 어렵다. 보통 리전별 로컬 한도 + 전역 한도는 느슨하게 근사한다.
- 스크립트는 짧게 유지한다(O(1)~O(log N)). Lua 안에서 대량 루프·`KEYS`·`SMEMBERS`를 쓰면 Redis 전체가 블로킹된다.

### 2.5 정책·모니터링·비즈니스 판단

- **정책은 코드가 아니라 설정으로**: 경로 패턴·용량·리필·키 타입을 설정 파일(또는 DB/중앙 설정)로 빼서 배포 없이 조정한다. 정책 이름을 키와 메트릭 라벨에 일관되게 쓴다.
- **관측성**: 정책별 거부 수(`ratelimit_rejected_total{policy=...}`), 통과 수, Redis 명령 지연, fail-open 발생 수를 Micrometer로 노출하고 알림을 건다. 거부율 급증은 한도 오설정·어뷰징·정상 사용자 유입 증가를 구분해 본다.
- **오탐 줄이기**: 출시 전에는 dark launch(관찰만 하고 차단하지 않음)로 실제 차단 예정 트래픽을 보고 튜닝한다(Stripe 권고). 무료/유료 사용자, 내부 IP·헬스체크 경로는 정책에서 제외하거나 별도 정책을 둔다.
- **킬 스위치**: 오설정으로 정상 사용자가 막히면 기능 플래그로 즉시 해제할 수 있게 한다.
- **Rate Limit ≠ 보안 전체**: IP 회전·다중 계정으로 우회할 수 있다. WAF, 봇 탐지, 계정 잠금, 멱등성(11-19 노트)과 역할을 나눈다.
- **푸시·배치·웹훅**: 내부 배치가 외부 API 한도를 맞춰야 하면 클라이언트 측 리미터(토큰 버킷)로 호출 속도를 조절하고 `Retry-After`를 존중한다.

### 2.6 테스트·검증

- **Lua는 실제 Redis에서 검증**: Testcontainers `redis:7.4-alpine`로 통합 테스트를 돌린다(11-21 노트의 Testcontainers 전략과 동일). 임베디드 Redis나 mock으로는 Lua 실행·자료형 매핑을 확인하기 어렵다.
- **동시성 테스트**: 스레드 100개가 동시에 `capacity=10` 버킷에 요청 → 정확히 10건만 통과해야 한다.
- **경계 테스트**: `Clock.fixed(...)`로 시간을 주입해 리필(0.5초 후 1토큰)과 TTL 만료, `retryAfter` 계산을 결정적으로 검증한다.
- **부하 테스트**: k6/Gatling으로 초당 계획 대비 실제 통과율과 거부율, Redis 지연(p99)을 확인한다.

```java
// src/test/java/com/example/ratelimit/RedisTokenBucketRateLimiterTest.java
package com.example.ratelimit;

import com.example.ratelimit.application.RedisTokenBucketRateLimiter;
import com.example.ratelimit.config.RateLimitProperties.Policy;
import com.example.ratelimit.domain.RateLimitResult;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.springframework.data.redis.connection.lettuce.LettuceConnectionFactory;
import org.springframework.data.redis.core.StringRedisTemplate;
import org.testcontainers.containers.GenericContainer;
import org.testcontainers.junit.jupiter.Container;
import org.testcontainers.junit.jupiter.Testcontainers;
import org.testcontainers.utility.DockerImageName;

import java.time.Clock;
import java.time.Instant;
import java.time.ZoneOffset;
import java.util.concurrent.CountDownLatch;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.TimeUnit;
import java.util.concurrent.atomic.AtomicInteger;

import static org.assertj.core.api.Assertions.assertThat;

@Testcontainers
class RedisTokenBucketRateLimiterTest {

    @Container
    static GenericContainer<?> redis =
            new GenericContainer<>(DockerImageName.parse("redis:7.4-alpine")).withExposedPorts(6379);

    private StringRedisTemplate redisTemplate;
    private final Policy policy = new Policy("test", "/api/**", 10, 2.0, 1, "user", true);
    private final Instant t0 = Instant.parse("2026-12-21T04:00:00Z");

    @BeforeEach
    void setUp() {
        LettuceConnectionFactory factory =
                new LettuceConnectionFactory(redis.getHost(), redis.getMappedPort(6379));
        factory.afterPropertiesSet();
        redisTemplate = new StringRedisTemplate(factory);
        redisTemplate.afterPropertiesSet();
    }

    @Test
    void 버스트_직후에는_정확히_capacity만큼만_통과한다() throws Exception {
        RedisTokenBucketRateLimiter limiter =
                new RedisTokenBucketRateLimiter(redisTemplate, Clock.fixed(t0, ZoneOffset.UTC));

        ExecutorService pool = Executors.newFixedThreadPool(16);
        CountDownLatch start = new CountDownLatch(1);
        AtomicInteger allowed = new AtomicInteger();
        for (int i = 0; i < 100; i++) {
            pool.submit(() -> {
                start.await();
                if (limiter.tryAcquire("rl:tb:test:user:1", policy).allowed()) {
                    allowed.incrementAndGet();
                }
                return null;
            });
        }
        start.countDown();
        pool.shutdown();
        pool.awaitTermination(10, TimeUnit.SECONDS);

        assertThat(allowed.get()).isEqualTo(10);   // capacity=10, cost=1
    }

    @Test
    void 리필_속도만큼_시간이_지나면_다시_통과한다() {
        RedisTokenBucketRateLimiter atT0 =
                new RedisTokenBucketRateLimiter(redisTemplate, Clock.fixed(t0, ZoneOffset.UTC));
        for (int i = 0; i < 10; i++) {
            assertThat(atT0.tryAcquire("rl:tb:test:user:2", policy).allowed()).isTrue();
        }
        assertThat(atT0.tryAcquire("rl:tb:test:user:2", policy).allowed()).isFalse();

        RedisTokenBucketRateLimiter after500ms = new RedisTokenBucketRateLimiter(redisTemplate,
                Clock.fixed(t0.plusMillis(500), ZoneOffset.UTC));   // 2토큰/초 → 1토큰 충전
        RateLimitResult result = after500ms.tryAcquire("rl:tb:test:user:2", policy);
        assertThat(result.allowed()).isTrue();
    }
}
```

### 2.7 빠른 트러블슈팅

| 증상 | 유력 원인 | 대응 |
| --- | --- | --- |
| 한도보다 2배 통과 | 고정 윈도우 경계 / 인스턴스별 인메모리 리미터 / 키 불일치 | 슬라이딩·토큰 버킷으로 전환, Redis 전역 키로 통일 |
| 특정 사용자 무한 차단 | TTL 없는 키 / `refill=0` / TTL < 리필 시간 | Lua로 `INCR`·`EXPIRE` 묶기, TTL 산식 확인 |
| 모든 사용자가 함께 429 | 키가 프록시 IP / `keyResolver`가 null로 공용 키 | 프록시 뒤 IP 처리, 키 null 시 거부/익명 처리 분리 |
| Lua에서 `CROSSSLOT` | 멀티 키에 해시 태그 누락 | `{user:42}` 형태로 묶기 |
| 같은 밀리초 요청이 덜 카운트 | 슬라이딩 로그 ZSET member 충돌 | member에 UUID·시퀀스 |
| Redis 장애 시 트래픽 폭주 | fail-open 기본 + 로컬 완충 없음 | 엔드포인트별 fail-open/closed 정책, 로컬 버킷, 알림 |
| 429 대신 503 | Nginx `limit_req` 기본 상태 코드 | `limit_req_status 429;` |
| 429인데 `Retry-After`가 0 | ms→초 반올림 누락 | `ceil(ms/1000)`, 최소 1초 보장 |

---

## 3. 기술 면접 / 실전 예상 질문 & 답변 팁

- **Q. Rate Limiting 알고리즘을 비교해 설명하라.**
  - **A.** "고정 윈도우는 카운터 하나로 O(1)이지만 윈도우 경계에서 최대 2배 bursts가 통과합니다. 슬라이딩 윈도우 로그는 타임스탬프를 모두 저장해 정확하지만 메모리가 O(한도)이고, 슬라이딩 카운터는 이전·현재 두 카운터를 가중 평균해 O(1) 메모리로 경계 버스트를 완화합니다(Cloudflare 실측 오판율 0.003%). 토큰 버킷은 capacity(버스트)와 refill rate(지속율)로 정상 트래픽의 버스트를 허용하고, 누수 버킷은 일정 속도로 유출해 트래픽을 평탄화합니다. GCRA는 누수 버킷을 도착 예정 시각(TAT) 하나로 표현해 키 하나로 정확도와 버스트 허용을 모두 얻습니다."

- **Q. 고정 윈도우가 한도보다 2배를 허용하는 예를 들어 보라.**
  - **A.** "1분 100건 한도에서 12:00:59에 100건이 들어오면 통과하고, 윈도우가 리셋된 12:01:00에 또 100건이 통과해 약 1초 사이에 200건이 허용됩니다. 슬라이딩 로그라면 정확히 막히고, 슬라이딩 카운터는 이전 윈도우를 75% 가중해 대부분 막지만 이론상 경계에 몰린 트래픽은 최대 2배까지 허용될 수 있습니다."

- **Q. 토큰 버킷을 분산 환경에서 원자적으로 구현하려면?**
  - **A.** "토큰 수와 마지막 보충 시각을 Redis 해시에 두고, 경과 시간 계산·보충·차감·TTL 갱신을 Lua 스크립트 한 번으로 실행합니다. Redis가 Lua를 단일 원자 실행으로 처리해서 동시 요청 간 갱신 손실이 없습니다. `INCR`과 `EXPIRE`를 따로 호출하면 그 사이 장애로 TTL 없는 키가 남으므로 피해야 하고, Redis Cluster에서는 두 키를 쓸 때 해시 태그로 같은 슬롯에 묶습니다. 시계는 `redis.call('TIME')`을 쓰거나, 관리형 환경 제약이 있으면 서버 간 NTP 동기화를 전제로 `now`를 ARGV로 넘깁니다."

- **Q. Redis 장애 때 Rate Limiter는 어떻게 동작해야 할까?**
  - **A.** "레이트 리미터는 보조 제어이므로 기본은 fail-open입니다. Redis가 느려지거나 장애여도 정상 요청이 막히면 안 됩니다. Stripe도 미들웨어에서 예외를 catch해 통과시키고 알림을 거는 방식을 권고합니다. 대신 쿠폰 발급·대량 발송처럼 한 번 통과하면 비용이 큰 경로는 fail-closed를 선택할 수 있고, 이때는 가용성 손실을 감수한다는 점을 명시합니다. Redis 타임아웃을 짧게 잡고, 장애 시 인스턴스 로컬 토큰 버킷으로 임시 완충하며, fail-open 발생 횟수를 메트릭으로 알립니다."

- **Q. 인메모리 리미터(Resilience4j)와 Redis 리미터는 언제 각각 쓰나?**
  - **A.** "단일 인스턴스이거나 '인스턴스당 하류 자원 보호'가 목적이면 인메모리가 지연 없고 단순합니다. 사용자·테넌트 단위의 전역 한도라면 Redis가 필요합니다. 인메모리 리미터를 N대에 두면 전체 한도가 N배가 되므로 인스턴스 수가 고정일 때만 `한도/N`으로 나눠 쓸 수 있고, 오토스케일링 환경에서는 부적합합니다."

- **Q. 슬라이딩 윈도우 카운터 계산식을 설명하라.**
  - **A.** "이전 윈도우 카운트에 남은 겹침 비율 `(1 - 경과시간/윈도우)`을 곱하고 현재 윈도우 카운트를 더합니다. 1분 50건 한도에서 15초 경과, 현재 18건, 이전 42건이면 `42×45/60 + 18 = 49.5`라 다음 1건은 50.5로 거부됩니다. 이전 키는 다음 윈도우에서 읽어야 하므로 TTL을 2×윈도우로 잡습니다."

- **Q. GCRA란? 토큰 버킷과 무엇이 다른가?**
  - **A.** "GCRA는 누수 버킷을 '(다음 도착 예정 시각 TAT)' 하나로 표현한 알고리즘입니다. 방출 간격 `T = period/limit`, 버스트 허용 폭 `τ = burst×T`로 두고 `now >= newTAT - τ`이면 허용한 뒤 TAT를 갱신합니다. 키당 숫자 하나만 저장해 O(1) 메모리로 정확하게 속도와 버스트를 제한합니다. 토큰 버킷과 버스트 허용 관점에서 수학적으로 동등하고, 구현 상태가 TAT 하나라는 점이 차이입니다."

- **Q. 429 응답을 어떻게 설계하나?**
  - **A.** "RFC 6585의 429를 쓰고 `Retry-After`(RFC 9110, 초 또는 HTTP-date)로 재시도 가능 시각을 알려줍니다. `X-RateLimit-Limit/Remaining/Reset`은 관행이지만 `Reset`의 의미가 구현마다 달라 문서화가 필요하고, IETF `RateLimit` 헤더는 아직 draft입니다. 본문은 Problem Details(application/problem+json)로 detail·retryAfter를 담고, 클라이언트에는 지수 백오프와 지터, `Retry-After` 준수를 요구합니다. 한도 초과는 503이 아니라 429로 구분합니다."

- **Q. 키를 IP로 잡을 때 함정은?**
  - **A.** "NAT나 프록시 뒤 여러 사용자가 한 IP를 공유해 한 명 때문에 전체가 막힐 수 있고, IPv6 프라이버시 주소는 회전하며, `X-Forwarded-For`를 그대로 믿으면 클라이언트가 헤더를 위조해 우회합니다. 신뢰할 프록시 홉만 반영한 `remoteAddr`를 써야 합니다. 인증된 API는 사용자 ID나 API 키를 기준으로 하고, IP는 로그인 전 보조 키로 씁니다."

- **Q. Rate Limit과 Idempotency(멱등성)는 어떻게 다른가?**
  - **A.** "Rate limit은 유입 속도를 제한해 자원과 공정성을 보호하고, 멱등성은 같은 요청이 재시도로 중복 도착해도 부작용이 한 번만 일어나게 합니다. 429로 거부된 클라이언트가 재시도할 때 중복 결제·중복 주문을 막으려면 `Idempotency-Key`와 저장된 응답 재사용을 함께 설계해야 합니다(11-19 노트)."

- **Q. 선착순 이벤트를 Rate Limit으로 막을 수 있나?**
  - **A.** "Rate limit은 유입 속도를 제한하는 것이고, 선착순 재고 차감의 동시성·정합성은 별개입니다. 이벤트에는 대기열(순번 발급)로 유입을 조절하고, 재고 차감은 DB 비관적/낙관적 락·Redis 분산 락·원자적 차감(11-06 노트)으로 처리해야 합니다. Rate limit은 대기열 앞단에서 폭주를 완화하는 보조 수단입니다."

- **Q. 레이트 리미터를 어디에 두는 것이 좋나?**
  - **A.** "CDN·WAF·API Gateway처럼 앞단에서 넓게 거를수록 뒤 자원(스레드·DB 커넥션·외부 API 비용)을 아끼고, 인증 이후 앱 계층에서는 사용자·테넌트 단위의 세밀한 정책을 겁니다. 앱 Filter로 구현할 때는 Spring Security 필터 체인(-100) 뒤에 두어야 `SecurityContext`의 사용자 ID를 키로 쓸 수 있습니다. 전역 한도는 Redis로 집계하고, 게이트웨이 계층의 Nginx `limit_req`는 호스트 단위라 전역 한도에는 부족합니다."

---

## 참고

- Redis Docs — Scripting with Lua (EVAL, 원자성, 효과 복제, 클러스터 키 규칙): https://redis.io/docs/latest/develop/programmability/eval-intro/
- Redis Docs — Lua API (`redis.call`, `TIME` 제약): https://redis.io/docs/latest/develop/programmability/lua-api/
- Redis Tutorials — Build 5 Rate Limiters with Redis: https://redis.io/tutorials/howtos/ratelimiting/
- Cloudflare Blog — How we built rate limiting capable of scaling to millions of domains (슬라이딩 윈도우 카운터, 4억 요청 분석): https://blog.cloudflare.com/counting-things-a-lot-of-different-things/
- Stripe Blog — Scaling your API with rate limiters (토큰 버킷, 동시성 limiter, fail-open): https://stripe.com/blog/rate-limiters
- Spring Cloud Gateway — `RequestRateLimiter` GatewayFilter Factory: https://docs.spring.io/spring-cloud-gateway/reference/spring-cloud-gateway-server-webflux/gatewayfilter-factories/requestratelimiter-factory.html
- Spring Cloud Gateway — RedisRateLimiter 소스(v4.3.0, 해시 태그 키·fail-open): https://github.com/spring-cloud/spring-cloud-gateway/blob/v4.3.0/spring-cloud-gateway-server/src/main/java/org/springframework/cloud/gateway/filter/ratelimit/RedisRateLimiter.java
- Bucket4j 8.23 Reference (Bucket/Bandwidth, Redis Lettuce ProxyManager, CAS): https://bucket4j.com/8.23.0/toc.html
- Resilience4j — RateLimiter 문서(AtomicRateLimiter, 기본값): https://resilience4j.readme.io/docs/ratelimiter
- Nginx Docs — `ngx_http_limit_req_module` (누수 버킷, burst/nodelay): https://nginx.org/en/docs/http/ngx_http_limit_req_module.html
- redis-cell — GCRA 기반 Redis 모듈: https://github.com/brandur/redis-cell
- RFC 6585 — 429 Too Many Requests: https://datatracker.ietf.org/doc/html/rfc6585
- RFC 9110 — HTTP Semantics (`Retry-After`): https://datatracker.ietf.org/doc/html/rfc9110#section-10.2.3
- IETF draft-ietf-httpapi-ratelimit-headers (`RateLimit`, `RateLimit-Policy`): https://datatracker.ietf.org/doc/html/draft-ietf-httpapi-ratelimit-headers

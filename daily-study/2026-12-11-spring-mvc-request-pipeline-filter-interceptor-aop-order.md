# [2026-12-11] Spring MVC 요청 처리 파이프라인 — Filter · Interceptor · AOP · ArgumentResolver 실행 순서와 각 계층이 할 수 있는 일

> **한 줄 핵심 요약**: 요청 하나는 **서블릿 필터 체인 → DispatcherServlet → HandlerMapping(핸들러+인터셉터 결정) → `preHandle` → 인자 해석(`@RequestBody` 역직렬화·`@Valid`) → AOP 프록시(트랜잭션·보안·로깅) → 컨트롤러 메서드 → 반환값 직렬화 → `postHandle`(역순) → 뷰 렌더링 → `afterCompletion`(역순)** 순서로 흐르고, 각 계층은 **볼 수 있는 정보와 예외 처리 범위가 다릅니다.** 필터는 서블릿 스펙 레벨이라 요청/응답 객체를 **교체**할 수 있지만 MVC 예외 처리(`@ControllerAdvice`) 밖이고, 인터셉터는 **핸들러 메서드 정보**를 알지만 바디는 못 읽으며, AOP는 **메서드 인자·반환값**까지 보지만 DispatcherServlet이 이미 컨트롤러를 고른 뒤입니다. 실무 사고는 대부분 ① 인증·인가를 인터셉터에 넣어 **경로 매칭이 어긋나는 것**, ② `@Valid` 실패가 `MethodArgumentNotValidException`과 `HandlerMethodValidationException` **두 가지**로 갈리는 걸 모르고 하나만 잡는 것, ③ 비동기(SSE·`DeferredResult`)에서 `postHandle`·MDC가 **다시 호출되거나 사라지는 것**, ④ 필터에서 `getInputStream()`을 읽어 **컨트롤러의 `@RequestBody`가 비어 버리는 것**에서 납니다. (동시성 제어는 11-06, 트랜잭션 전파는 11-08, AOP 프록시 원리는 11-12, 인증은 11-11 노트와 이어집니다. 기준: Spring Framework 7.1 / Spring Boot 3.5·4.x — **필터 기본 순서와 설정 프로퍼티는 버전에 따라 바뀌므로** 적용 전 해당 버전 문서로 재확인해야 합니다.)

---

## 1. 개념 및 동작 원리

### 1.1 전체 실행 순서 한 장

```text
[WAS 워커 스레드 진입]
FilterChain (서블릿 스펙 — 스프링 MVC 밖)
 ├ CharacterEncodingFilter        order = Integer.MIN_VALUE      (Boot 자동)
 ├ (커스텀 필터: 인증·traceId·압축… @Order / FilterRegistrationBean)
 ├ springSecurityFilterChain      order = -100                    (Security 내부 필터 다수)
 ├ RequestContextFilter           order = -105                    (Boot 자동)
 ├ FormContentFilter              order = -9900                   (Boot 자동)
 └ DispatcherServlet
     ├ doDispatch
     │  ├ checkMultipart()               → multipart면 요청 래핑
     │  ├ getHandler()                   → HandlerMapping 순회, HandlerExecutionChain(핸들러 + 인터셉터[])
     │  │                                  · CORS 설정이 있으면 체인 0번에 CorsInterceptor 삽입
     │  ├ applyPreHandle()               → 정순(0→n), false면 즉시 종료(이미 통과한 것만 afterCompletion)
     │  ├ HandlerAdapter.handle()
     │  │  ├ ArgumentResolver            → @RequestBody 역직렬화(Jackson), @Valid 검증,
     │  │  │                                @RequestParam·@PathVariable 바인딩
     │  │  ├ [컨트롤러 빈은 AOP 프록시]  → @Transactional·@PreAuthorize·@Aspect 어드바이스
     │  │  ├ 컨트롤러 메서드 실행
     │  │  └ ReturnValueHandler          → @ResponseBody 직렬화(Jackson), ResponseEntity 상태 반영
     │  ├ applyPostHandle()              → 역순(n→0), **핸들러가 정상 반환했을 때만**
     │  ├ render()                       → 뷰 렌더링(JSON이면 사실상 생략)
     │  └ triggerAfterCompletion()       → 역순, ex는 보통 null(예외는 이미 리졸버가 처리)
     └ [예외 경로] processHandlerException()
         ├ ExceptionHandlerExceptionResolver  → @ExceptionHandler / @ControllerAdvice
         ├ ResponseStatusExceptionResolver    → @ResponseStatus, ResponseStatusException
         └ DefaultHandlerExceptionResolver    → 표준 예외 → 400/405/415 등
[응답 커밋 → 필터 체인 역순으로 복귀]
```

- **두 개의 경계**만 기억하면 나머지는 따라옵니다.
  1. **필터 ↔ DispatcherServlet**: 필터는 `HttpServletRequest/Response`를 다른 객체로 **감쌀 수 있고**, MVC의 예외·인자 해석·인터셉터를 전혀 모릅니다.
  2. **Interceptor ↔ AOP**: 인터셉터는 "어떤 핸들러가 선택됐는지"는 알지만 **메서드 인자 값**은 모릅니다. AOP는 인자와 반환값을 보지만 **컨트롤러 메서드 안쪽**입니다.
- **예외가 나면 `postHandle`은 호출되지 않습니다.** `DispatcherServlet.doDispatch`는 `ha.handle(...)` → `applyPostHandle(...)`을 같은 `try` 블록에 두고, 예외는 `catch`에서 `dispatchException`으로 넘겨 `processDispatchResult`로 보냅니다. 그래서 "`postHandle`에서 응답 시간을 재려 했는데 에러 요청은 집계가 안 된다"는 현상이 생깁니다.
- **`afterCompletion`의 `ex`는 대부분 `null`입니다.** 핸들러 예외는 이미 `HandlerExceptionResolver`가 해소한 뒤이고, `processDispatchResult`는 `triggerAfterCompletion(request, response, null)`을 호출합니다. 처리되지 않은 예외(렌더링 실패 등)만 바깥 `catch`에서 `ex`를 실어 보냅니다.
- **인터셉터는 `preHandle`이 `true`를 반환한 것만 `afterCompletion`을 받습니다.** `applyPreHandle`이 `false`를 만나면 그때까지 통과한 인터셉터만 역순으로 정리 콜백을 받습니다(자원 해제 짝 맞추기).

### 1.2 계층별로 "무엇을 할 수 있나" 비교

| 항목 | Filter | HandlerInterceptor | AOP(Spring AOP 프록시) | ArgumentResolver / ReturnValueHandler |
| --- | --- | --- | --- | --- |
| 실행 위치 | 서블릿 컨테이너 | DispatcherServlet 내부, 핸들러 결정 후 | 빈 메서드 호출 경계 | 핸들러 호출 **직전/직후** |
| 요청/응답 객체 교체 | **가능**(래퍼) | 불가 | 불가 | 불가 |
| 컨트롤러 메서드 정보 | 모름 | **앎**(`handler instanceof HandlerMethod`) | 앎(조인포인트) | 앎 |
| 메서드 인자 값 | 모름 | 모름 | **앎**(`joinPoint.getArgs()`) | **앎**(자기가 만든 값) |
| 바디 읽기 | 가능(단, 소비하면 뒤가 비어 버림) | 불가(이미 래핑된 스트림) | 가능(인자로 받은 DTO) | **담당**(`@RequestBody`) |
| MVC 예외 처리(`@ControllerAdvice`) | **적용 안 됨** | 적용됨 | 적용됨 | 적용됨 |
| 주요 용도 | 인코딩·CORS·보안 필터체인·요청 래핑·traceId | 인증/권한(세밀), 공통 헤더 검사, 컨트롤러 단위 로깅 | 트랜잭션·캐시·분산락·메서드 보안 | 요청 값 변환·검증·직렬화 규칙 |

- **"인터셉터는 바디를 못 읽는다"** 는 정확히는 "컨트롤러가 읽을 스트림을 먼저 소비하면 안 된다"입니다. 인터셉터에서 `request.getInputStream()`을 읽으면 `@RequestBody`가 빈 값이 되어 `HttpMessageNotReadableException`(400)이 납니다. 필터도 마찬가지이며, 읽어야 한다면 **래핑**이 답입니다(2.2절).
- **AOP는 컨트롤러에도 걸립니다.** 컨트롤러는 평범한 스프링 빈이고, `RequestMappingHandlerAdapter`는 **프록시 객체의 메서드**를 리플렉션으로 호출합니다. 다만 컨트롤러에 `@Transactional`을 거는 것은 뒤에서 보듯 권장되지 않습니다(2.5절).

### 1.3 Filter 순서는 누가 정하는가

필터 순서는 **스프링 MVC가 아니라 서블릿 컨테이너**가 `FilterRegistrationBean`의 order로 정렬해 결정합니다.

| 지정 방법 | 우선순위에 미치는 값 | 비고 |
| --- | --- | --- |
| `@Component` + `@Order(n)` | `n` (작을수록 먼저) | `@Order`를 안 붙이면 `Ordered.LOWEST_PRECEDENCE`(맨 뒤) |
| `FilterRegistrationBean.setOrder(n)` | `n` | URL 패턴·dispatcher type·이름까지 제어. **운영 환경 권장** |
| `OncePerRequestFilter implements Ordered` | `getOrder()` | Boot 자동 필터들이 쓰는 방식 |
| `SecurityFilterChain`의 `@Order(n)` | **다른 축** | 서블릿 필터 순서가 아니라 **Security 필터체인 선택 순서** |

```java
// src/main/java/com/example/config/FilterConfig.java
package com.example.config;

import com.example.web.TraceIdFilter;
import org.springframework.boot.web.servlet.FilterRegistrationBean;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class FilterConfig {

    @Bean
    public FilterRegistrationBean<TraceIdFilter> traceIdFilter() {
        var registration = new FilterRegistrationBean<>(new TraceIdFilter());
        registration.setOrder(-50);                    // 보안(-100) 뒤, RequestContext(-105) 앞
        registration.addUrlPatterns("/api/*");         // 필요한 경로만
        registration.setName("traceIdFilter");
        return registration;
    }
}
```

- **`OncePerRequestFilter`의 "once"는 디스패치 타입별입니다.** 기본값은 `shouldNotFilterAsyncDispatch() = true`, `shouldNotFilterErrorDispatch() = true`라서 **최초 REQUEST 디스패치에서 한 번만** 실행됩니다. 비동기 스레드에서도 ThreadLocal(MDC·SecurityContext)을 세팅해야 하면 `false`로 바꿔야 하고, 그러면 그 스레드에서 각각 한 번씩 실행됩니다.
- **`sendError`로 중첩 ERROR 디스패치가 일어나는 컨테이너**에서는 `doFilterNestedErrorDispatch`가 호출됩니다(5.1.9+). 래퍼를 다시 씌워야 하는 필터라면 이 지점을 고려해야 합니다.
- **요청을 감싸는 필터는 order를 0 이하로** 두어야 합니다. Boot의 `OrderedFilter.REQUEST_WRAPPER_FILTER_MAX_ORDER = 0`이 "요청을 래핑하는 필터는 이 값 이하로 정렬하라"는 규약입니다. 이보다 뒤에 있는 필터(예: `FormContentFilter` -9900)는 이미 래퍼를 통과한 요청을 봅니다.
- **`@Order` 기본값 함정**: `@Order`를 빠뜨린 커스텀 필터는 **거의 맨 마지막**에 실행됩니다. "인증 필터를 만들었는데 인코딩·보안 뒤에서 돈다"는 대부분 이 문제입니다.

### 1.4 Boot이 자동 등록하는 필터의 실제 순서

| 필터 | order | 근거(버전 기준) |
| --- | --- | --- |
| `CharacterEncodingFilter` | `Integer.MIN_VALUE` (`Ordered.HIGHEST_PRECEDENCE`) | `OrderedCharacterEncodingFilter` 기본값 |
| `SessionRepositoryFilter` (Spring Session) | `Integer.MIN_VALUE + 50` | `SessionRepositoryFilter.DEFAULT_ORDER` |
| **`springSecurityFilterChain`** | **-100** | `SecurityProperties.DEFAULT_FILTER_ORDER` (Boot 3.x) / `SecurityFilterProperties.DEFAULT_FILTER_ORDER` (Boot 4.x) |
| `RequestContextFilter` | **-105** | `REQUEST_WRAPPER_FILTER_MAX_ORDER(0) - 105` |
| `FormContentFilter` | **-9900** | `OrderedFormContentFilter.DEFAULT_ORDER` (기본 등록, `spring.mvc.formcontent.filter.enabled` 기본 true) |
| `HiddenHttpMethodFilter` | -10000 | `OrderedHiddenHttpMethodFilter.DEFAULT_ORDER` (**기본 미등록**, `spring.mvc.hiddenmethod.filter.enabled=true`일 때만) |
| `@Order` 없는 커스텀 필터 | `Integer.MAX_VALUE` | `Ordered.LOWEST_PRECEDENCE` |

- **`RequestContextFilter`는 `WebMvcAutoConfiguration`이 등록**하며, order가 `REQUEST_WRAPPER_FILTER_MAX_ORDER - 105`로 고정되어 있습니다.
- **`RequestContextFilter`(-105)가 Security(-100)보다 뒤**입니다. 즉 **Security 내부 필터에서 `RequestContextHolder`로 현재 요청을 꺼내는 것은 신뢰할 수 없습니다.** Security 커스텀 필터에서 요청 정보가 필요하면 파라미터로 받은 `HttpServletRequest`를 그대로 쓰세요.
- **CORS 필터는 Security 필터체인보다 앞**에 있어야 프리플라이트가 인증에 막히지 않습니다. Security를 쓴다면 `http.cors(Customizer.withDefaults())`로 Security가 관리하게 두는 편이 안전합니다(2.6절).
- **Boot 4.x에서는 패키지와 프로퍼티가 재편**되었습니다(예: `spring.security.filter.order`가 `SecurityFilterProperties`로 분리). 블로그의 `spring.security.filter.order` / `SecurityProperties` 예제를 그대로 붙일 때 버전을 확인해야 합니다.

### 1.5 DispatcherServlet: 핸들러 선택 → 인터셉터 → 인자 해석 → AOP

**① `getHandler()` — HandlerMapping을 순서대로 조회**
- `RequestMappingHandlerMapping`이 `@RequestMapping` 핸들러를 찾고, 선택된 핸들러에 대해 **인터셉터 목록을 체인으로 구성**합니다. 인터셉터는 `Ordered`/`@Order`로 정렬되고, `MappedInterceptor`는 경로 패턴이 맞을 때만 추가됩니다.
- **CORS 설정이 있으면 체인의 0번에 인터셉터가 삽입**됩니다. 프리플라이트(`OPTIONS` + `Access-Control-Request-Method`)는 컨트롤러 대신 `PreFlightHttpRequestHandler`가 처리하고 **끝납니다**(컨트롤러·`preHandle` 뒤쪽 로직까지 가지 않음).

**② `applyPreHandle()` — 정순**
- `preHandle`이 `false`를 반환하면 "이 인터셉터가 응답을 직접 처리했다"는 뜻입니다. 이때 **이미 통과한 인터셉터만** 역순으로 `afterCompletion`을 받습니다.

**③ `HandlerAdapter.handle()` — 인자 해석과 AOP**
- `@RequestBody`는 `RequestResponseBodyMethodProcessor`가 `HttpMessageConverter`(Jackson)로 역직렬화하고, 이 단계에서 **`@Valid` 검증까지** 수행합니다. 검증 실패 시 `MethodArgumentNotValidException`.
- `@RequestParam`/`@PathVariable`은 각각의 `HandlerMethodArgumentResolver`가 변환·검증합니다. 여기서 타입 변환 실패는 `MethodArgumentTypeMismatchException`(→400)입니다.
- **컨트롤러 호출은 프록시를 통해** 이루어지므로 `@Transactional`·`@PreAuthorize`·`@Aspect` 어드바이스가 이 지점에서 실행됩니다.
- 반환값은 `RequestResponseBodyMethodProcessor`가 직렬화하고, `ResponseEntity`면 상태 코드·헤더가 반영됩니다.

**④ `applyPostHandle()` → `render()` → `triggerAfterCompletion()`**
- `postHandle`은 **역순**이며, 정상 반환 시에만 호출됩니다. `ModelAndView`를 조작할 수 있지만 **JSON API에서는 사실상 쓸 일이 거의 없습니다**(뷰가 없으므로).
- `afterCompletion`은 렌더링까지 끝난 뒤 역순으로 호출됩니다. 응답이 이미 커밋된 상태이므로 **여기서 응답을 바꾸려 하면 `IllegalStateException`** 입니다. 로그·정리·메트릭 마감에만 쓰세요.

### 1.6 예외 처리 경로 — MVC 안과 밖

```text
컨트롤러/서비스 예외
  └ DispatcherServlet.processHandlerException
      ├ 1) ExceptionHandlerExceptionResolver   @ExceptionHandler / @RestControllerAdvice
      ├ 2) ResponseStatusExceptionResolver     @ResponseStatus, ResponseStatusException
      └ 3) DefaultHandlerExceptionResolver     표준 예외 → 400/405/415/406
           (셋 다 처리 못 하면 서블릿 컨테이너로 전파 → /error → BasicErrorController)

필터에서 던진 예외
  └ DispatcherServlet에 도달하지 않음 → 컨테이너 에러 처리 → /error
     (@ControllerAdvice가 잡지 못한다)
```

- **인터셉터 `preHandle`에서 던진 예외는 `@ControllerAdvice`가 잡습니다.** DispatcherServlet 안이기 때문입니다. 반면 **필터에서 던진 예외는 잡지 못합니다** — 이 차이가 "인증 실패 응답 형식이 경로마다 달라지는" 원인입니다.
- **`ResponseEntityExceptionHandler`를 상속하면 표준 예외를 한 곳에서 커스터마이즈**할 수 있습니다. Spring 6.1+ 기준으로 `MethodArgumentNotValidException`, `HandlerMethodValidationException`, `NoResourceFoundException`(정적 리소스 404), `HttpRequestMethodNotSupportedException` 등이 처리 목록에 들어 있습니다.
- **응답이 커밋된 뒤의 예외**는 상태 코드를 바꿀 수 없습니다. 스트리밍(SSE)·대용량 응답에서는 예외를 **응답 시작 전에** 검증하는 것이 원칙입니다.

### 1.7 `@Valid` 실패가 두 가지 예외로 갈리는 이유

| 상황 | 발생 예외 | 발생 지점 |
| --- | --- | --- |
| `@Valid @RequestBody Foo foo` (파라미터에 `@Valid`만) | `MethodArgumentNotValidException` | **ArgumentResolver** (개별 객체 검증) |
| 파라미터에 `@NotNull`, `@Min` 같은 **제약 애노테이션을 직접** 선언 | `HandlerMethodValidationException` | **메서드 검증**(Spring 6.1+ 내장) |
| 클래스에 `@Validated`를 붙임 | AOP 프록시 기반 메서드 검증 → `ConstraintViolationException` | 메서드 검증 인터셉터 |

- **6.1 이후 내장 메서드 검증을 쓰려면 클래스 레벨 `@Validated`를 제거**해야 합니다. 남아 있으면 AOP 검증이 먼저 걸려 예외 종류가 달라집니다.
- **둘 다 처리해야 합니다.** 실무에서는 `@ExceptionHandler({MethodArgumentNotValidException.class, HandlerMethodValidationException.class})`로 묶거나 `ResponseEntityExceptionHandler`에서 각각 오버라이드합니다.
- **`@Valid`는 제약 애노테이션이 아닙니다**(중첩 객체 검증 지시자). `@Valid`만 있고 파라미터에 제약이 없으면 메서드 검증으로 승격되지 않습니다.

### 1.8 AOP는 어디에 끼는가 — 인터셉터와의 순서

```text
preHandle  →  [AOP: @Around 시작]  →  컨트롤러 본문  →  [AOP: @Around 종료]  →  postHandle
              └ 여기서 @Transactional이 열리면 컨트롤러 메서드 전체가 한 트랜잭션
```

- **컨트롤러 어드바이스는 `preHandle` 뒤, `postHandle` 앞**입니다. 따라서 인터셉터에서 연 트랜잭션(비권장)과 컨트롤러 트랜잭션은 **별개**입니다.
- **`@Transactional`은 프록시 기반**이므로 같은 클래스 내부 호출(자가 호출)에서는 적용되지 않습니다(11-08 노트).
- **메서드 보안(`@PreAuthorize`)도 AOP**입니다. URL 단위 인가는 Security 필터, 데이터 단위 인가는 메서드 보안으로 나누는 것이 일반적입니다.

---

## 2. 실무 적용 및 주의사항 (Edge Cases)

### 2.1 인증·인가는 필터에, 세밀한 규칙은 안쪽에

- **Spring 공식 가이드라인**: `HandlerInterceptor` javadoc은 인터셉터를 **보안 계층으로 쓰지 말 것**을 명시합니다. 이유는 "애노테이션 기반 컨트롤러 경로 매칭과 **불일치 가능성**"입니다. 예를 들어 인터셉터의 `addPathPatterns`는 MVC 패턴 매처(PathPattern/AntPathMatcher) 기준이고, Security는 별도 매처를 쓰므로 **한쪽만 수정되어 보호가 비는** 사고가 납니다.
- **권장 배치**

| 요구 | 두는 곳 |
| --- | --- |
| 로그인 여부, 토큰 검증, CSRF/CORS, 세션 정책 | **Security 필터 체인** |
| URL·메서드 단위 역할 제한 | Security `authorizeHttpRequests` |
| 도메인 데이터 소유자 검사(내 주문인가) | **서비스 계층** 또는 메서드 보안(`@PreAuthorize`) |
| 컨트롤러 단위 공통 헤더 검사·API 버전 확인 | `HandlerInterceptor` |
| 메서드 인자·반환값 가공, 감사 로그 | AOP / `ArgumentResolver` |

- **인터셉터로 인증을 구현할 때의 함정**
  - `addPathPatterns("/api/**")`에 **정적 리소스·`/error`·헬스체크가 포함**되어 401이 나거나, 반대로 `excludePathPatterns`에 넣은 경로가 실제 공개 API와 어긋나 보호가 뚫립니다.
  - 프리플라이트(`OPTIONS`) 요청이 인터셉터에 도달하지 않으므로 브라우저 사전 요청은 통과합니다. **실제 요청은 인증**되므로 문제는 없지만, "프리플라이트는 200인데 본 요청은 401"이라는 CS 문의가 자주 옵니다(2.6절).
  - `handler instanceof HandlerMethod`가 아닌 경우(정적 리소스 핸들러 등)를 **분기하지 않으면 NPE**가 납니다.

```java
// src/main/java/com/example/web/RoleInterceptor.java
package com.example.web;

import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import org.springframework.stereotype.Component;
import org.springframework.web.method.HandlerMethod;
import org.springframework.web.servlet.HandlerInterceptor;

@Component
public class RoleInterceptor implements HandlerInterceptor {

    private final SessionUserResolver userResolver;

    public RoleInterceptor(SessionUserResolver userResolver) {
        this.userResolver = userResolver;
    }

    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler)
            throws Exception {

        // 정적 리소스·기본 핸들러는 대상이 아니다
        if (!(handler instanceof HandlerMethod handlerMethod)) {
            return true;
        }

        RequireRole role = handlerMethod.getMethodAnnotation(RequireRole.class);
        if (role == null) {
            role = handlerMethod.getBeanType().getAnnotation(RequireRole.class);  // 클래스 레벨 폴백
        }
        if (role == null) {
            return true;                       // 애노테이션 없으면 통과(Security가 1차 방어)
        }

        SessionUser user = userResolver.current();
        if (user == null || !user.hasRole(role.value())) {
            // MVC 안이므로 이 응답 형식을 통일하려면 예외를 던지는 편이 낫다
            response.sendError(HttpServletResponse.SC_FORBIDDEN);
            return false;                      // 이미 통과한 인터셉터만 afterCompletion 호출됨
        }
        return true;
    }
}
```

- **`sendError` 대신 예외를 던지면** `@ControllerAdvice`가 일관된 JSON 에러를 만들 수 있습니다. 다만 `preHandle`에서 던진 예외도 `ExceptionHandlerExceptionResolver`가 처리하므로 **`@ExceptionHandler`가 없는 커스텀 예외는 500**이 됩니다.

```java
// src/main/java/com/example/config/WebConfig.java
package com.example.config;

import com.example.web.RoleInterceptor;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.config.annotation.InterceptorRegistry;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;

@Configuration
public class WebConfig implements WebMvcConfigurer {

    private final RoleInterceptor roleInterceptor;

    public WebConfig(RoleInterceptor roleInterceptor) {
        this.roleInterceptor = roleInterceptor;
    }

    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(roleInterceptor)
                .addPathPatterns("/api/**")
                .excludePathPatterns("/api/auth/**", "/api/public/**")
                .order(1);                 // 여러 인터셉터의 상대 순서
    }
}
```

### 2.2 요청/응답 바디 로깅 — `ContentCachingRequestWrapper`의 함정

바디를 로깅하려면 **래퍼로 감싸 캐시**해야 합니다. 원본 스트림을 그냥 읽으면 컨트롤러가 빈 바디를 받습니다.

```java
// src/main/java/com/example/web/BodyLoggingFilter.java
package com.example.web;

import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Component;
import org.springframework.web.filter.OncePerRequestFilter;
import org.springframework.web.util.ContentCachingRequestWrapper;
import org.springframework.web.util.ContentCachingResponseWrapper;

import java.io.IOException;
import java.nio.charset.StandardCharsets;

@Component
public class BodyLoggingFilter extends OncePerRequestFilter {

    private static final Logger log = LoggerFactory.getLogger(BodyLoggingFilter.class);
    private static final int MAX_BYTES = 2_000;          // 로그 폭발 방지
    private static final String[] SENSITIVE = {"/api/auth/login", "/api/payments"};

    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response,
                                    FilterChain chain) throws ServletException, IOException {

        // 스트림을 다시 읽을 수 있게 감싼다(원본을 직접 읽으면 뒤에서 빈 바디가 된다)
        var wrappedRequest = new ContentCachingRequestWrapper(request, MAX_BYTES);
        var wrappedResponse = new ContentCachingResponseWrapper(response);

        try {
            chain.doFilter(wrappedRequest, wrappedResponse);
        } finally {
            // ★ 중요: 캐시는 '다운스트림이 실제로 읽은 만큼'만 채워진다.
            //    컨트롤러가 바디를 읽지 않았으면(예: 파라미터 바인딩 실패) 비어 있다.
            byte[] reqBody = wrappedRequest.getContentAsByteArray();
            byte[] resBody = wrappedResponse.getContentAsByteArray();
            if (!isSensitive(request)) {
                log.info("body req={} res={}", snippet(reqBody), snippet(resBody));
            }
            // 이걸 빼먹으면 응답 본문이 클라이언트에 전달되지 않는다
            wrappedResponse.copyBodyToResponse();
        }
    }

    private boolean isSensitive(HttpServletRequest request) {
        for (String path : SENSITIVE) {
            if (request.getRequestURI().startsWith(path)) {
                return true;
            }
        }
        return false;
    }

    private String snippet(byte[] body) {
        if (body.length == 0) {
            return "-";
        }
        String text = new String(body, StandardCharsets.UTF_8);
        return text.length() > 200 ? text.substring(0, 200) + "…(truncated)" : text;
    }
}
```

- **`ContentCachingResponseWrapper`는 `copyBodyToResponse()`를 반드시 호출**해야 합니다. 빠뜨리면 응답이 빈 채로 나갑니다(운영에서 가장 흔한 사고).
- **요청 캐시는 "다운스트림이 읽은 만큼"만 채워집니다.** `@RequestBody`가 아닌 `@RequestParam` 기반 엔드포인트는 바디를 읽지 않아 로그가 비어 보입니다.
- **멀티파트·대용량 업로드에는 바디 로깅을 끄세요.** `MAX_BYTES`를 지정해도 래퍼가 버퍼링하는 비용이 있고, 파일 업로드는 메모리·디스크에 영향을 줍니다. `shouldNotFilter`로 제외하는 편이 안전합니다.
- **민감정보 마스킹**은 필수입니다. 비밀번호·카드·주민번호가 본문 로그에 남으면 그 자체가 개인정보 유출입니다.
- **대안**: 바디 전체가 필요 없다면 `AbstractRequestLoggingFilter`(스프링 제공)나 액세스 로그(Nginx) + 파라미터 로깅으로 충분한 경우가 많습니다.

### 2.3 `@Valid` 예외를 한 곳에서 처리하기

```java
// src/main/java/com/example/web/ApiExceptionHandler.java
package com.example.web;

import org.springframework.context.support.DefaultMessageSourceResolvable;
import org.springframework.http.*;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;
import org.springframework.web.context.request.WebRequest;
import org.springframework.web.method.annotation.HandlerMethodValidationException;
import org.springframework.web.servlet.mvc.method.annotation.ResponseEntityExceptionHandler;

import java.util.List;
import java.util.Map;

@RestControllerAdvice
public class ApiExceptionHandler extends ResponseEntityExceptionHandler {

    // @Valid @RequestBody 단일 객체 검증 실패
    @Override
    protected ResponseEntity<Object> handleMethodArgumentNotValid(
            MethodArgumentNotValidException ex, HttpHeaders headers, HttpStatusCode status, WebRequest request) {

        List<Map<String, String>> errors = ex.getBindingResult().getFieldErrors().stream()
                .map(error -> Map.of("field", error.getField(),
                        "reason", error.getDefaultMessage() == null ? "" : error.getDefaultMessage()))
                .toList();
        return ResponseEntity.badRequest().body(Map.of("code", "VALIDATION_FAILED", "errors", errors));
    }

    // 파라미터에 제약 애노테이션을 직접 붙인 경우(Spring 6.1+ 내장 메서드 검증)
    @ExceptionHandler(HandlerMethodValidationException.class)
    public ResponseEntity<Object> handleMethodValidation(HandlerMethodValidationException ex) {

        List<String> messages = ex.getParameterValidationResults().stream()
                .flatMap(result -> result.getResolvableErrors().stream())
                .map(DefaultMessageSourceResolvable::getDefaultMessage)
                .toList();
        return ResponseEntity.badRequest().body(Map.of("code", "PARAM_INVALID", "errors", messages));
    }
}
```

- **`HandlerMethodValidationException`은 `ResponseStatusException`의 하위 타입**이고 `ErrorResponse`를 구현합니다. 즉 상태 코드가 이미 400으로 정해져 있고 `ProblemDetail` 본문도 만들 수 있으므로, 커스텀 형식이 필요 없다면 **핸들러를 따로 쓰지 않아도** 됩니다.
- **부트 3.x에는 `spring.mvc.problemdetails.enabled=true`** 로 RFC 9457 `ProblemDetail` 형식을 켤 수 있습니다. 팀 표준이 `ProblemDetail`이라면 위 핸들러는 `ProblemDetail.forStatusAndDetail(...)`로 통일하세요.
- **`ResponseEntityExceptionHandler`의 기본 처리는 `ProblemDetail`을 반환**하며, 커스텀 형식을 원하면 `handleExceptionInternal`을 오버라이드하는 방법이 가장 적은 코드로 전체 예외를 통일합니다.
- **`@ExceptionHandler`가 없는 커스텀 예외는 500**이 됩니다. 필터·인터셉터에서 던지는 예외도 같은 규칙이므로, 공통 예외 타입 하나를 만들어 두는 편이 좋습니다.

### 2.4 비동기 요청(`DeferredResult`·`Callable`·SSE)에서 순서가 달라진다

| 시점 | 무슨 일이 일어나나 |
| --- | --- |
| 최초 디스패치 | `preHandle` → 컨트롤러가 async 시작 → **`postHandle`·`afterCompletion`은 호출되지 않음**(`applyAfterConcurrentHandlingStarted`만) |
| 결과 도착 | 컨테이너가 **ASYNC 디스패치**로 재진입 → 인터셉터들이 **다시** 호출됨 → 렌더링 → `afterCompletion` |
| 예외 | ASYNC 디스패치에서 `dispatchException`으로 처리 → 그때 `@ExceptionHandler` |

- **`OncePerRequestFilter`는 기본적으로 ASYNC 디스패치에서 실행되지 않습니다.** 비동기 스레드에 MDC·SecurityContext를 세팅해야 한다면 `shouldNotFilterAsyncDispatch()`를 `false`로 두거나, `TaskDecorator`(=`@Async`)·`DelegatingSecurityContextExecutor`로 컨텍스트를 복사하세요.
- **MDC는 스레드 로컬**입니다. 비동기 스레드로 넘어가면 traceId가 사라져 로그가 끊깁니다. Micrometer Tracing·OpenTelemetry를 쓴다면 자동 전파되지만, 직접 구현했다면 **명시적 전파**가 필요합니다.
- **`postHandle`이 두 번 실행될 거라 가정하면 중복 집계**가 납니다. 인터셉터에서 시간 측정을 한다면 "최초 디스패치에서 시작 시각 기록 → `afterCompletion`에서 한 번만 집계"로 설계하세요.
- **SSE에서 응답 커밋 후 예외**는 클라이언트에 전달할 방법이 없습니다. 이벤트 스트림 안에 에러 이벤트를 넣거나 연결을 끊는 방식으로 처리합니다.

### 2.5 트랜잭션 경계를 어디에 두는가

- **원칙: 트랜잭션은 서비스 계층.** 컨트롤러(`@Transactional` on controller)는 다음 문제를 만듭니다.
  - OSIV가 켜져 있으면 뷰 렌더링/직렬화까지 영속성 컨텍스트가 열려 **커넥션 점유가 길어집니다**(11-29 HikariCP 노트의 고갈 원인).
  - 예외가 MVC 밖(필터)에서 나면 롤백 경계가 어긋납니다.
  - 컨트롤러 단위 트랜잭션은 **여러 서비스 호출을 하나로 묶어** 락 범위를 불필요하게 넓힙니다.
- **필터·인터셉터에서 DB 접근은 피하세요.** `preHandle`은 `@Transactional` 서비스보다 앞이라 **트랜잭션 없이 리포지토리를 호출**하게 되고, JPA는 `TransactionRequiredException`이나 지연 로딩 실패로 이어집니다. 꼭 필요하면 **별도 트랜잭션 빈**(`REQUIRES_NEW` 서비스)을 주입해 호출하세요.
- **`@Transactional` 안에서 외부 API 호출 금지.** 커넥션·락을 잡은 채 네트워크를 기다리면 풀 고갈로 번집니다. 외부 호출은 트랜잭션 밖으로 빼고, 필요하면 Outbox 패턴(11-25 노트)을 씁니다.
- **응답 커밋 후 예외**는 롤백이 이미 불가능합니다. 스트리밍 응답은 "검증 → 커밋" 순서를 강제하세요.

### 2.6 CORS 프리플라이트와 인증 필터

- 브라우저는 `Authorization` 헤더를 붙인 실제 요청 전에 **`OPTIONS` 프리플라이트**를 보냅니다. 프리플라이트에는 인증 헤더가 없습니다.
- **CORS 처리가 인증 필터보다 뒤에 있으면** 프리플라이트가 401로 막히고, 브라우저 콘솔에는 CORS 오류로만 보입니다(원인 파악이 어려운 대표 사례).
- **Security 사용 시**: `http.cors(Customizer.withDefaults())` + `CorsConfigurationSource` 빈. Security가 프리플라이트를 인증 전에 통과시킵니다.
- **Security 미사용 시**: `WebMvcConfigurer.addCorsMappings`는 DispatcherServlet 안(핸들러 매핑 단계)에서 동작하므로 **필터 단계의 인증이 앞서면 소용없습니다.** 필터 기반 인증을 쓴다면 `CorsFilter`를 그 앞에 등록하세요.

### 2.7 커스텀 `ArgumentResolver` vs 인터셉터 vs AOP — 선택 기준

| 하고 싶은 일 | 선택 | 이유 |
| --- | --- | --- |
| 로그인 사용자 객체를 컨트롤러 인자로 주입 | **`HandlerMethodArgumentResolver`** | 인자 타입을 보고 값을 만들어 주는 것이 역할 |
| 모든 API 응답에 공통 헤더·버전 검사 | 인터셉터 | 핸들러 단위, 응답 조작 가능 |
| 서비스 메서드 실행 시간·분산락·재시도 | AOP | 메서드 경계, 인자·반환값 접근 |
| 요청/응답 바디 로깅, 압축, 암호화 | 필터 | 스트림 수준, 요청 래핑 필요 |
| 인증·인가 | Security 필터 | 경로 매칭 일관성, 표준 |

```java
// src/main/java/com/example/web/LoginUserArgumentResolver.java
package com.example.web;

import org.springframework.core.MethodParameter;
import org.springframework.stereotype.Component;
import org.springframework.web.bind.support.WebDataBinderFactory;
import org.springframework.web.context.request.NativeWebRequest;
import org.springframework.web.method.support.HandlerMethodArgumentResolver;
import org.springframework.web.method.support.ModelAndViewContainer;

@Component
public class LoginUserArgumentResolver implements HandlerMethodArgumentResolver {

    private final SessionUserResolver userResolver;

    public LoginUserArgumentResolver(SessionUserResolver userResolver) {
        this.userResolver = userResolver;
    }

    @Override
    public boolean supportsParameter(MethodParameter parameter) {
        return parameter.hasParameterAnnotation(LoginUser.class)
                && SessionUser.class.isAssignableFrom(parameter.getParameterType());
    }

    @Override
    public Object resolveArgument(MethodParameter parameter, ModelAndViewContainer mavContainer,
                                  NativeWebRequest webRequest, WebDataBinderFactory binderFactory) {

        SessionUser user = userResolver.current();
        if (user == null) {
            // MVC 안이므로 @ControllerAdvice가 잡는다 — 401 매핑은 핸들러에서
            throw new UnauthorizedException("로그인이 필요합니다");
        }
        return user;
    }
}
```

- 커스텀 리졸버는 `WebMvcConfigurer.addArgumentResolvers(...)`에 등록합니다. **기본 리졸버보다 뒤에 추가**되므로, 같은 타입을 기본 리졸버가 먼저 처리하지 않는지 확인하세요.

### 2.8 점검 체크리스트

- [ ] 인증·인가는 **Security 필터 체인**에 있고, 인터셉터 경로 패턴과 어긋나지 않는가
- [ ] 커스텀 필터에 `@Order`/`setOrder`를 **명시**했는가(기본값은 맨 뒤)
- [ ] 요청을 래핑하는 필터의 order가 **0 이하**인가
- [ ] `ContentCachingResponseWrapper`에 **`copyBodyToResponse()`** 를 호출하는가
- [ ] 바디 로깅에서 **민감정보 마스킹·용량 제한·멀티파트 제외**를 했는가
- [ ] `MethodArgumentNotValidException`과 `HandlerMethodValidationException`을 **둘 다** 처리하는가
- [ ] 필터에서 던진 예외가 **`@ControllerAdvice`에 안 잡힌다**는 것을 알고 있는가
- [ ] 비동기 요청에서 `postHandle` 미호출·재디스패치·MDC 유실을 고려했는가
- [ ] `@Transactional`이 **서비스 계층**에 있고, 외부 API 호출이 트랜잭션 밖인가
- [ ] CORS 처리가 **인증보다 앞**에 있는가(프리플라이트 401 방지)
- [ ] `sendError` 기반 에러 응답과 예외 기반 에러 응답의 **형식이 통일**되어 있는가

---

## 3. 기술 면접 / 실전 예상 질문 & 답변 팁

- **Q. Filter와 Interceptor의 차이를 설명해 보세요.**
  - **A.** "Filter는 서블릿 스펙(Jakarta Servlet) 소속으로 DispatcherServlet 밖에서 동작합니다. 요청·응답 객체를 다른 객체로 감쌀 수 있어 인코딩·CORS·보안처럼 스트림 수준 처리가 필요한 곳에 씁니다. Interceptor는 Spring MVC 내부에서 HandlerMapping이 핸들러를 고른 뒤 실행되어 어떤 핸들러 메서드가 선택됐는지 알 수 있고, `preHandle`로 실행을 중단할 수 있습니다. 대신 이미 래핑된 요청이라 바디를 새로 읽을 수 없고, MVC 예외 처리 안에 있으므로 `@ControllerAdvice`가 예외를 잡습니다."

- **Q. 인터셉터로 인증을 구현하면 왜 위험한가요?**
  - **A.** "인터셉터의 경로 패턴은 컨트롤러 매핑 기준이고, 보안 매처는 별도라서 둘이 어긋나면 보호가 비는 경로가 생깁니다. Spring 문서도 경로 매칭 불일치 가능성 때문에 인터셉터를 보안 계층으로 쓰지 말고 서블릿 필터 체인 기반(Spring Security)을 쓰라고 권고합니다. 인터셉터는 컨트롤러 단위의 부가 검사나 공통 헤더 검증에 쓰고, 인증·인가는 필터에 두는 것이 안전합니다."

- **Q. 요청 하나의 실행 순서를 말해 보세요.**
  - **A.** "컨테이너 필터 체인(인코딩 → 보안 → …) → DispatcherServlet `doDispatch` → HandlerMapping으로 핸들러와 인터셉터 체인 결정 → `preHandle` 정순 → HandlerAdapter가 인자 해석(`@RequestBody` 역직렬화·`@Valid`) → 컨트롤러 빈의 AOP 프록시를 통해 어드바이스 실행 후 컨트롤러 메서드 → 반환값 직렬화 → `postHandle` 역순 → 뷰 렌더링 → `afterCompletion` 역순입니다. 예외가 나면 `postHandle`은 호출되지 않고, `HandlerExceptionResolver` 3종이 순서대로 처리한 뒤 `afterCompletion`이 `null` 예외로 호출됩니다."

- **Q. `@Valid` 검증 실패 시 어떤 예외가 나나요?**
  - **A.** "`@Valid @RequestBody`처럼 객체 하나에 검증을 걸면 ArgumentResolver 단계에서 `MethodArgumentNotValidException`이 납니다. 반대로 파라미터에 `@NotNull` 같은 제약 애노테이션을 직접 붙이면 Spring 6.1의 내장 메서드 검증이 적용되어 `HandlerMethodValidationException`이 납니다. 두 경우 모두 처리해야 하고, 6.1 내장 검증을 쓰려면 클래스 레벨 `@Validated`를 제거해야 AOP 검증과 중복되지 않습니다."

- **Q. 필터에서 요청 바디를 로깅하려면 어떻게 해야 하나요?**
  - **A.** "`ContentCachingRequestWrapper`로 감싸서 체인을 넘기고, 체인이 끝난 뒤 캐시된 바이트를 읽습니다. 원본 `getInputStream()`을 직접 읽으면 다운스트림 컨트롤러가 빈 바디를 받아 400이 납니다. 응답은 `ContentCachingResponseWrapper`를 쓰고 반드시 `copyBodyToResponse()`를 호출해야 하며, 멀티파트나 대용량 요청은 제외하고 민감정보는 마스킹합니다."

- **Q. 비동기 요청(SSE, `DeferredResult`)에서 인터셉터는 어떻게 동작하나요?**
  - **A.** "최초 디스패치에서 async가 시작되면 `postHandle`과 `afterCompletion`은 호출되지 않고 `afterConcurrentHandlingStarted`만 불립니다. 결과가 준비되면 컨테이너가 ASYNC 디스패치로 다시 들어와 인터셉터들이 재호출되고 그때 렌더링과 `afterCompletion`이 수행됩니다. 그래서 시간 측정을 `postHandle`에 넣으면 비동기 요청이 누락되거나 중복 집계됩니다. `OncePerRequestFilter`도 기본적으로 ASYNC 디스패치에서 실행되지 않아 MDC가 끊깁니다."

- **Q. 응답이 나간 뒤 예외가 발생하면 어떻게 되나요?**
  - **A.** "응답이 커밋된 뒤에는 상태 코드나 헤더를 바꿀 수 없어 예외를 클라이언트에 전달할 수 없습니다. 그래서 스트리밍 응답은 응답 시작 전에 검증을 끝내고, 스트림 안에서 오류를 알려야 하면 별도 에러 이벤트나 연결 종료로 처리합니다. 서버 로그에는 남기되 `afterCompletion`에서 응답을 수정하려 하면 `IllegalStateException`이 납니다."

- **Q. `@Transactional`을 컨트롤러에 걸면 어떤 문제가 있나요?**
  - **A.** "트랜잭션이 컨트롤러 메서드 전체를 감싸면서 OSIV와 결합해 커넥션 점유 시간이 길어지고, 여러 서비스 호출이 하나의 트랜잭션으로 묶여 락 범위가 넓어집니다. 또한 예외가 MVC 밖(필터)에서 발생하면 롤백 경계가 어긋납니다. 트랜잭션은 서비스 계층에 두고, 외부 API 호출은 트랜잭션 밖으로 빼는 것이 원칙입니다."

---

## 참고

- Spring Framework API — `HandlerInterceptor`(preHandle/postHandle/afterCompletion 계약, 인터셉터를 보안 계층으로 쓰지 말라는 권고): https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/servlet/HandlerInterceptor.html
- Spring Framework 소스 — `DispatcherServlet.doDispatch`(postHandle은 성공 시에만, `triggerAfterCompletion(..., null)`): https://github.com/spring-projects/spring-framework/blob/main/spring-webmvc/src/main/java/org/springframework/web/servlet/DispatcherServlet.java
- Spring Framework 소스 — `HandlerExecutionChain.applyPreHandle`/`applyPostHandle`/`triggerAfterCompletion`(정순·역순, preHandle 성공분만): https://github.com/spring-projects/spring-framework/blob/main/spring-webmvc/src/main/java/org/springframework/web/servlet/HandlerExecutionChain.java
- Spring Framework 소스 — `AbstractHandlerMapping.getCorsHandlerExecutionChain`(CORS 인터셉터를 체인 0번에 삽입, preflight 전용 핸들러): https://github.com/spring-projects/spring-framework/blob/main/spring-webmvc/src/main/java/org/springframework/web/servlet/handler/AbstractHandlerMapping.java
- Spring Framework 소스 — `DispatcherServlet.properties`(기본 예외 리졸버 3종 순서): https://github.com/spring-projects/spring-framework/blob/main/spring-webmvc/src/main/resources/org/springframework/web/servlet/DispatcherServlet.properties
- Spring Framework 소스 — `ResponseEntityExceptionHandler`(`HandlerMethodValidationException`·`NoResourceFoundException` 포함): https://github.com/spring-projects/spring-framework/blob/main/spring-webmvc/src/main/java/org/springframework/web/servlet/mvc/method/annotation/ResponseEntityExceptionHandler.java
- Spring Framework API — `OncePerRequestFilter`(ASYNC/ERROR 디스패치 기본 제외, `shouldNotFilterAsyncDispatch` 기본 true): https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/filter/OncePerRequestFilter.html
- Spring Framework 레퍼런스 — Validation(개별 객체 검증 vs 내장 메서드 검증, `MethodArgumentNotValidException`/`HandlerMethodValidationException`, 클래스 `@Validated` 제거 요구): https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-validation.html
- Spring Framework 6.1 릴리스 노트 — 내장 메서드 검증 도입: https://github.com/spring-projects/spring-framework/wiki/Spring-Framework-6.1-Release-Notes
- Spring Boot API — `SecurityProperties`(`DEFAULT_FILTER_ORDER = -100`, `BASIC_AUTH_ORDER = 2147483642` = `Integer.MAX_VALUE - 5`): https://docs.spring.io/spring-boot/3.5/api/java/org/springframework/boot/autoconfigure/security/SecurityProperties.html
- Spring Framework API — `HandlerMethodValidationException`(`ResponseStatusException`·`ErrorResponse` 구현, `getParameterValidationResults()`), `ParameterValidationResult`(`getResolvableErrors()`): https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/method/annotation/HandlerMethodValidationException.html
- Spring Boot 4.x API — `SecurityFilterProperties`(`spring.security.filter.order`, `DEFAULT_FILTER_ORDER = -100`): https://docs.spring.io/spring-boot/api/java/org/springframework/boot/security/autoconfigure/web/servlet/SecurityFilterProperties.html
- Spring Boot API — `OrderedFilter.REQUEST_WRAPPER_FILTER_MAX_ORDER = 0`("요청을 래핑하는 필터는 이 값 이하로"): https://docs.spring.io/spring-boot/3.5/api/java/org/springframework/boot/web/servlet/filter/OrderedFilter.html
- Spring Boot 소스 — `OrderedCharacterEncodingFilter`(order = `Ordered.HIGHEST_PRECEDENCE`), `OrderedRequestContextFilter`(order = `REQUEST_WRAPPER_FILTER_MAX_ORDER - 105`): https://github.com/spring-projects/spring-boot/blob/3.5.x/spring-boot-project/spring-boot/src/main/java/org/springframework/boot/web/servlet/filter/
- Spring Boot `constant-values`(3.5.x·4.x) — `OrderedFormContentFilter.DEFAULT_ORDER = -9900`, `OrderedHiddenHttpMethodFilter.DEFAULT_ORDER = -10000`: https://docs.spring.io/spring-boot/3.5/api/java/constant-values.html
- Spring Session 소스 — `SessionRepositoryFilter.DEFAULT_ORDER = Integer.MIN_VALUE + 50`: https://github.com/spring-projects/spring-session/blob/main/spring-session-core/src/main/java/org/springframework/session/web/http/SessionRepositoryFilter.java

# [2026-12-12] 웹 애플리케이션 보안 — OWASP Top 10:2025와 SQL Injection · XSS · CSRF · SSRF 방어 계층

> **한 줄 핵심 요약**: 웹 취약점의 대부분은 **"데이터가 해석기(interpreter)로 들어가 코드·구조로 재해석되는 경계"** 하나로 설명되고, 방어도 두 축으로 갈립니다 — **① 구조와 데이터를 분리**(PreparedStatement 바인딩, DTO 바인딩, 화이트리스트) **② 출력 문맥에 맞춰 인코딩**(HTML·속성·URL·JS·CSS별 이스케이프). 여기에 인증의 **ambient authority(브라우저가 쿠키를 자동 전송)** 를 다루는 CSRF, **서버가 대신 요청해 주는** SSRF, **URL만 보고 권한을 가정하는** IDOR가 실무 사고의 4대 축입니다. 2025 개정판에서 SSRF는 **A01 Broken Access Control로 흡수**되고, **A03 Software Supply Chain Failures**와 **A10 Mishandling of Exceptional Conditions**가 새로 들어왔습니다. 실무 사고는 대부분 ① MyBatis `${}`·JPA 문자열 결합으로 **정렬·컬럼만 뚫리는 것**, ② Thymeleaf `th:utext`·React `dangerouslySetInnerHTML`로 **저장형 XSS**를 만드는 것, ③ CSRF 토큰을 켰는데 **SPA에서 BREACH 보호(XOR)와 쿠키 원문 토큰이 어긋나 전부 403**이 나는 것, ④ SSRF allowlist를 문자열 host로만 검사해 **DNS rebinding·리다이렉트로 우회**되는 것에서 납니다. (인증은 11-11, MVC 파이프라인은 12-11, PKI·전자서명은 12-09 노트와 이어집니다. 기준: OWASP Top 10:2025 정식판, Spring Security 6.5·7.x / Spring Boot 3.5·4.x — **헤더 기본값과 DSL은 버전에 따라 바뀌므로** 적용 전 해당 버전 문서를 확인해야 합니다.)

---

## 1. 개념 및 동작 원리

### 1.1 OWASP Top 10:2025 — 무엇이 바뀌었나

2025년 정식판(8번째 개정)은 데이터와 커뮤니티 설문을 함께 반영했고, **2개 신규 + 1개 통합**이 있었습니다.

| 순위 | 카테고리 | 대표 CWE | 백엔드 개발자가 실제로 하는 일 |
| --- | --- | --- | --- |
| A01 | **Broken Access Control** (SSRF 흡수) | CWE-200, -284, -639, **-918(SSRF)** | 소유자 검사, 메서드 보안, URL 외부 요청 allowlist |
| A02 | **Security Misconfiguration** (5위→2위) | CWE-16, -611, -942 | Actuator 노출, 기본 계정, CORS, 불필요 메서드 정리 |
| A03 | **Software Supply Chain Failures** (A06:2021 확장) | CWE-1104, -1395 | 의존성 스캔, lockfile, SBOM, 서명·출처 검증 |
| A04 | Cryptographic Failures (2위→4위) | CWE-327, -328, -330 | TLS 강제, 약한 해시·ECB 금지, 키 관리 |
| A05 | **Injection** (3위→5위, XSS 포함) | CWE-89(SQLi), -79(XSS), -78(OS), -94 | 파라미터 바인딩, 문맥별 출력 인코딩 |
| A06 | Insecure Design | CWE-209, -256, -501 | 위협 모델링, 비밀번호 재설정·결제 흐름 설계 |
| A07 | Authentication Failures (명칭 변경) | CWE-287, -384, -307 | 세션 고정, 무차별 대입, MFA |
| A08 | Software or Data Integrity Failures | CWE-502(역직렬화), -345 | 신뢰할 수 없는 역직렬화 금지, 무결성 검증 |
| A09 | **Security Logging & Alerting Failures** | CWE-117, -223, -778 | 인증·인가 실패 로깅, 알림 임계치 |
| A10 | **Mishandling of Exceptional Conditions** (신규) | CWE-209, -248, -703 | fail-open 금지, 예외 시 권한·자원 정리 |

- **A05 Injection이 3위에서 5위로 내려간 것은 "덜 중요해져서"가 아닙니다.** 테스트 성숙도가 가장 높아 발견·완화가 많이 된 카테고리이고, **CVE 수는 여전히 가장 많습니다**. XSS(빈도 높음·영향 낮음)와 SQLi(빈도 낮음·영향 높음)가 같은 카테고리에 묶여 있다는 점도 기억할 만합니다.
- **A03은 A06:2021(Vulnerable and Outdated Components)의 확장**입니다. "취약한 라이브러리"를 넘어 **빌드 시스템·배포 인프라·레지스트리 침해**까지 포함합니다(예: Log4Shell, 악성 npm postinstall, CI 시크릿 유출). 데이터상 발생 건수는 적지만 **CVE 평균 exploit·impact 점수가 가장 높습니다.**
- **A10은 신규**입니다. 예외 상황에서 **fail-open**(인증 필터에서 예외가 나면 통과), 자원 반납 누락, 에러 메시지로 내부 구조 노출, 논리 오류가 다 들어갑니다. "예외 처리도 보안 기능"이라는 뜻입니다.

### 1.2 공통 구조 — 신뢰 경계와 해석기

취약점을 외우는 대신 **"어떤 값이 어느 해석기로 들어가는가"** 로 보면 재현이 됩니다.

| 계층 | 해석기 | 데이터가 코드·구조가 되는 순간 | 방어 |
| --- | --- | --- | --- |
| DB | SQL 파서 | 문자열 결합으로 쿼리 구조가 바뀜 | 파라미터 바인딩, 식별자 화이트리스트 |
| 브라우저 | HTML 파서 → JS 엔진 | 사용자 입력이 태그·스크립트로 파싱됨 | 문맥별 출력 인코딩, CSP |
| 셸 | `/bin/sh` | `Runtime.exec("sh -c " + cmd)` | 배열 인자(`ProcessBuilder`)로 셸 제거 |
| 역직렬화 | `ObjectInputStream`·Jackson 다형성 | 클래스명·타입 정보로 임의 객체 생성 | allowlist, 다형성 타입 비활성 |
| 템플릿 | SpEL·OGNL·EL | `#{...}`·`${...}` 평가 | 사용자 입력을 표현식으로 평가하지 않기 |
| HTTP 클라이언트 | 대상 서버 | 서버가 내부망으로 요청을 대신 보냄 | 목적지 allowlist + IP 검증 |

- **"입력 검증"만으로는 부족합니다.** 같은 값이 HTML 본문에서는 안전하게 이스케이프되어야 하고, SQL 값 위치에서는 바인딩되어야 하며, URL 경로에서는 퍼센트 인코딩되어야 합니다. **검증은 화이트리스트로 좁히는 보조 수단, 근본은 출력 지점에서의 처리**입니다.
- **블랙리스트는 거의 항상 우회됩니다.** `<script>`를 지우는 필터는 `<img onerror>`, `<svg onload>`, `javascript:`, 대소문자·유니코드·중첩 태그(`<scr<script>ipt>`)에 뚫립니다.

### 1.3 SQL Injection — 파싱과 바인딩의 순서가 답

**공격 원리**

```java
// 취약: 값이 쿼리 구조에 섞인다
String sql = "SELECT * FROM member WHERE login_id = '" + loginId + "' AND password = '" + pw + "'";
```

`loginId`에 `' OR '1'='1' -- ` 를 넣으면 WHERE 절 전체가 참이 되고, `' UNION SELECT ...` 로 다른 테이블을 읽고, `'; DROP TABLE ...` 로 파괴할 수 있습니다. 데이터가 없어도 참/거짓·지연으로 정보를 빼내는 **Blind / Time-based**(`AND SLEEP(5)`) 기법도 있습니다.

**PreparedStatement가 막는 이유는 "이스케이프를 잘해서"가 아니라 순서 때문입니다.**

```text
Statement(문자열 결합)
  [클라이언트] "SELECT ... WHERE id = '1' OR '1'='1'"  ──►  [DB] 파싱 ──► 구조 확정(이미 오염)

PreparedStatement(바인딩)
  1) [DB] "SELECT ... WHERE id = ?"  파싱 → 구조 확정, 실행 계획 준비
  2) [DB] 값 '1 OR 1=1'을 파라미터 슬롯에만 대입 → 구조는 바뀌지 않음
```

- **값 위치는 어떤 DB든 바인딩할 수 있지만, 식별자(테이블·컬럼·정렬 방향·함수명)는 바인딩할 수 없습니다.** 파서가 구조를 확정한 뒤에는 식별자를 값으로 바꿀 수 없기 때문입니다. 그래서 **동적 정렬·동적 검색 조건은 화이트리스트 매핑**이 유일한 정답입니다.
- **MySQL은 `LIMIT ?` 바인딩을 허용**합니다(서버 사이드 준비 기준). 반면 `ORDER BY ?`는 값으로 처리되어 정렬이 되지 않거나 오류가 납니다.
- **Connector/J 기본값은 `useServerPrepStmts=false`** 입니다. 이때 드라이버가 값을 클라이언트에서 이스케이프해 리터럴로 보내므로 **주입은 여전히 막히지만**, 서버 측 준비(실행 계획 재사용, `LIMIT ?` 등)의 이점은 없습니다.
- **2차 인젝션(Second-order)**: 가입 시 닉네임에 `' OR 1=1 --` 를 저장해 두고, 나중에 그 값을 **문자열 결합으로 다시 쓰는** 배치·관리자 화면에서 터집니다. "저장 시점에 검증했으니 안전하다"가 통하지 않는 이유입니다.
- **NoSQL 인젝션**: `{"loginId": {"$ne": null}}` 처럼 **타입을 객체로 바꿔 연산자를 주입**합니다. DTO 필드를 `String`으로 고정하고 Jackson에서 `Object`로 받지 않으면 차단됩니다.

### 1.4 XSS — 세 종류, 그리고 "문맥"이 전부

| 종류 | 저장 위치 | 흐름 | 전형적 지점 |
| --- | --- | --- | --- |
| **Stored(저장형)** | DB·파일 | 저장 → 다른 사용자 화면에서 렌더링 | 게시글 본문, 닉네임, 프로필, 댓글 |
| **Reflected(반사형)** | 없음 | 요청 파라미터가 응답에 그대로 반사 | 검색 결과 "…에 대한 결과", 에러 메시지, `redirect` 파라미터 |
| **DOM-based** | 브라우저 | 클라이언트 JS가 `location.hash` 등을 `innerHTML`·`eval`로 주입 | SPA 라우터, `document.write`, `dangerouslySetInnerHTML` |

**문맥별로 필요한 처리가 다릅니다.**

| 출력 위치 | 예 | 필요한 처리 | 흔한 실수 |
| --- | --- | --- | --- |
| HTML 본문 | `<p>${nickname}</p>` | HTML 엔티티 이스케이프(`< > & " '`) | `th:utext`, `<c:out>` 미사용 |
| HTML 속성(따옴표 있음) | `<div title="${v}">` | HTML 속성 이스케이프 | 따옴표 없는 속성(`title=${v}`) |
| URL 경로·쿼리 | `<a href="/u/${id}">` | **퍼센트 인코딩** | `javascript:` 스킴 허용 |
| JS 문자열 | `var n = "${v}"` | JS 문자열 이스케이프(`\x3c` 등) | 인라인 스크립트에 값 직접 삽입 |
| CSS | `style="color:${v}"` | CSS 이스케이프 + 값 화이트리스트 | `expression()`, `url()` 주입 |

**템플릿·직렬화 기본값을 정확히 알아야 합니다.**

| 도구 | 안전한 기본 | 위험한 탈출구 |
| --- | --- | --- |
| Thymeleaf | `th:text` (HTML 이스케이프) | `th:utext`(비이스케이프), `th:onclick` 인라인 JS |
| JSP / JSTL | `<c:out value>`·`fn:escapeXml()` | **`${param.q}`는 기본 이스케이프 없음** |
| Mustache | `{{v}}` | `{{{v}}}`(비이스케이프) |
| React | JSX 텍스트·속성 자동 이스케이프 | `dangerouslySetInnerHTML`, `href={userInput}` |
| Jackson(JSON) | JSON 문자열로만 직렬화(HTML 이스케이프 안 함) | `text/html`로 내보내면 브라우저가 파싱 |

- **Jackson이 HTML을 이스케이프하지 않는 것은 결함이 아닙니다.** `Content-Type: application/json` + `X-Content-Type-Options: nosniff` 가 전제입니다. 이 전제가 깨지면(예: JSON을 `text/html`로 반환, 브라우저 MIME 스니핑) **JSON 값 안의 `<script>`가 실행**될 수 있습니다.
- **`Content-Type`을 사용자 입력으로 정하게 두면 안 됩니다.** 업로드 파일을 같은 오리진에서 `inline`으로 서빙하면 그 자체가 저장형 XSS 경로가 됩니다(2.6절).
- **`HttpOnly`는 XSS를 막지 못합니다.** 세션 탈취만 막을 뿐, 스크립트는 이미 그 페이지 권한으로 API를 호출할 수 있습니다. **XSS가 뚫리면 CSRF 토큰도 읽혀 CSRF 방어가 함께 무력화**됩니다.
- **CSP는 완화(defense in depth)이지 대체가 아닙니다.** `script-src 'self'`는 외부 스크립트 로딩과 인라인 핸들러를 막지만, `'unsafe-inline'`이 붙으면 효과가 크게 줄고, same-origin에 업로드된 JS가 있으면 그대로 실행됩니다.

### 1.5 CSRF — 브라우저가 쿠키를 "알아서" 붙여 주기 때문에 성립한다

```text
1) 사용자가 bank.com에 로그인 → 세션 쿠키 저장
2) 공격자 페이지 evil.com 방문
3) evil.com이 자동 제출 폼을 렌더
   <form action="https://bank.com/transfer" method="POST">
     <input name="to" value="attacker"> <input name="amount" value="1000000">
   </form><script>document.forms[0].submit()</script>
4) 브라우저는 bank.com으로 가는 요청에 세션 쿠키를 자동 첨부
5) bank.com은 "로그인한 사용자의 정상 요청"으로 처리 → 이체 실행
```

**성립 조건 3가지** — 하나라도 없으면 CSRF가 성립하지 않습니다.

1. **ambient authority**: 쿠키·Basic 인증처럼 브라우저가 자동으로 붙이는 자격 증명
2. **예측 가능한 요청 형식**: 파라미터 이름·경로를 공격자가 알 수 있음(HTML 폼으로 보낼 수 있는 `application/x-www-form-urlencoded`·`multipart`·`text/plain`)
3. **부작용 있는 엔드포인트**: 상태를 바꾸는 요청

**토큰이 막는 원리는 "비밀 값"이 아니라 "읽을 수 없음"입니다.** 공격자는 폼을 보낼 수는 있어도 **Same-Origin Policy 때문에 bank.com의 응답을 읽을 수 없어** 토큰 값을 모릅니다. 그래서 토큰은 ① 예측 불가 ② 사용자 세션에 묶임 ③ **헤더나 히든 필드로 요구**되면 충분합니다.

**SameSite는 1차 방어지만 만능이 아닙니다.**

| 값 | 크로스 사이트 전송 | 비고 |
| --- | --- | --- |
| `Strict` | 전혀 안 됨 | 외부 링크로 들어올 때도 로그아웃 상태처럼 보임 |
| `Lax` (미지정 시 기본) | **최상위 GET 내비게이션만** | 외부 링크 이동은 로그인 유지, 크로스 사이트 POST 폼은 차단 |
| `None` | 항상 (`Secure` 필수) | 서드파티 임베드·SSO 콜백에 필요 |

- **Chrome의 "Lax+POST" 예외**가 있습니다. `SameSite`를 **명시하지 않은** 쿠키는 생성 후 **2분 이내**에는 최상위 크로스 사이트 POST에도 전송됩니다(SSO 호환용 임시 조치). 즉 **로그인 직후 2분 안에 CSRF가 가능**하고, 이 예외는 없어질 예정입니다. **SameSite에만 의존하지 말고 토큰을 함께 쓰는 이유**입니다.
- **"사이트(site)"는 오리진이 아니라 등록 도메인(eTLD+1)** 기준입니다. `a.example.com`과 `b.example.com`은 **same-site**이므로 SameSite로 막히지 않습니다. 서브도메인 하나가 XSS·테이크오버되면 같은 사이트 전체가 위험합니다.
- **`GET`에 부작용을 두면 토큰도 SameSite도 무의미**해집니다(최상위 GET은 Lax에서도 전송). 상태 변경은 `POST/PUT/PATCH/DELETE`로만.
- **Login CSRF**도 존재합니다. 공격자 계정으로 피해자를 로그인시켜 이후 행동을 공격자 계정에 기록시키는 것으로, 로그인 폼에도 토큰이 필요합니다.

**Spring Security 6의 기본값 두 가지가 실무 함정입니다.**

1. **`CsrfToken` 로딩이 지연(deferred)** — 세션을 매 요청 읽지 않도록 바뀌었습니다. 토큰을 **실제로 참조해야** 쿠키/세션이 생성되므로, SPA에서 "쿠키가 안 생긴다"면 토큰을 한 번 읽는 엔드포인트가 필요합니다.
2. **`XorCsrfTokenRequestAttributeHandler`가 기본** — BREACH 보호를 위해 **매 요청 토큰 문자열이 달라집니다**(원문을 XOR 인코딩). 그래서 **쿠키에 담긴 원문 토큰을 그대로 헤더에 넣으면 403**이 납니다. SPA에서는 문서가 안내하는 전용 핸들러(`SpaCsrfTokenRequestHandler` 패턴)로 "헤더는 원문, 응답 렌더링은 인코딩" 을 나눠야 합니다.

### 1.6 SSRF — 서버가 방화벽 안쪽으로 요청을 대신 보내 준다

**왜 위험한가**: 서버는 보통 DMZ·프라이빗 서브넷에 있고, **내부 서비스에 접근할 수 있는 위치**에 있습니다. 사용자가 URL만 넣으면 서버가 그 URL로 요청합니다.

| 표적 | 예 | 결과 |
| --- | --- | --- |
| 클라우드 메타데이터 | `http://169.254.169.254/latest/meta-data/iam/security-credentials/` | **임시 자격 증명 탈취** |
| 내부 관리 API | `http://admin.internal:8080/actuator/env` | 설정·시크릿 노출 |
| 내부 저장소 | `http://redis:6379`, `http://elasticsearch:9200/_search` | 데이터 탈취·조작 |
| 로컬 파일 | `file:///etc/passwd`, `gopher://`, `dict://` | 파일 읽기·프로토콜 악용 |
| 포트 스캔 | 응답 시간·에러 메시지 차이 | 내부 네트워크 지도화 |

**필터 우회 기법을 알아야 방어가 됩니다.**

- **리다이렉트**: `https://allowed.com/redirect?to=http://169.254.169.254/` — allowlist를 통과한 뒤 302로 내부망에 도달. **자동 리다이렉트 추적을 끄거나 홉마다 재검증**해야 합니다.
- **DNS rebinding**: 검증 시점에는 공인 IP를 주고, 실제 연결 시점에는 `127.0.0.1`로 바꿉니다(TTL 0). **검증한 IP로 고정(pin)해서 연결**해야 막힙니다.
- **IP 표기 변형**: `http://2130706433/`(=127.0.0.1), `http://0177.0.0.1/`, `http://127.1/`, IPv4-mapped IPv6 `http://[::ffff:127.0.0.1]/`. **문자열 host를 검사하면 전부 통과**합니다.
- **URL 파서 불일치**: `http://allowed.com@evil.com/`(userinfo), `http://evil.com#@allowed.com`, 역슬래시·유니코드 정규화. **검증 라이브러리와 실제 연결 라이브러리가 같은 파서를 쓰는지** 확인해야 합니다.
- **2025 개정판에서는 SSRF가 A01 Broken Access Control로 통합**되었습니다. "서버가 대신 접근할 수 있는 자원에 대한 접근 통제 실패"라는 관점이 더 정확합니다.

### 1.7 접근통제 실패(IDOR) — 1위 카테고리

- **수평적 권한 상승**: `/api/orders/1001` → `/api/orders/1002` 로 바꿔 **남의 주문**을 조회. 인증은 했지만 **소유자 검사**가 없어서 발생합니다.
- **수직적 권한 상승**: `/admin/**` 를 화면에서만 숨기고 서버에서 검사하지 않음(function-level access control 누락).
- **API가 늘면서 악화**됩니다. 화면 단위로 권한을 설계하면, 화면 없이 직접 호출되는 API에서 검사가 빠집니다.
- **URL 패턴 기반 인가는 "경로가 곧 권한"이라는 가정**입니다. 리소스 ID가 들어오는 순간 그 가정은 깨지므로 **서비스 계층의 소유자 검사**가 필요합니다.

### 1.8 그 밖에 실무에서 자주 만나는 것

- **A08 역직렬화**: `ObjectInputStream`에 신뢰할 수 없는 바이트를 넣으면 gadget chain으로 RCE가 가능합니다(Commons-Collections 계열). Jackson의 **다형성 타입 활성화(`enableDefaultTyping`, `@JsonTypeInfo`)** 도 같은 위험을 만듭니다. JSON은 "데이터"로만 역직렬화하고, 타입 정보가 필요하면 **허용 클래스 검증기**를 붙입니다.
- **A03 공급망**: 취약한 라이브러리뿐 아니라 **빌드 스크립트·CI 시크릿·레지스트리**까지. `npm install`의 postinstall, Gradle 플러그인 포털, 타이포스쿼팅(`spring-boot-stater-web`)이 대표 벡터입니다.
- **A02 설정 오류**: 운영에 `management.endpoints.web.exposure.include=*` + 공개 접근, `spring.h2.console.enabled=true`, 기본 계정(`admin/admin`), 상세 에러 페이지, `TRACE` 허용, **CORS `allowedOriginPatterns("*")` + `allowCredentials(true)`**(모든 사이트가 응답을 읽을 수 있어 사실상 XSS와 같은 데이터 탈취).
- **A10 예외 처리**: 인증 필터에서 `catch (Exception e) { return true; }` 같은 **fail-open**, `finally` 없는 락·커넥션 반납 누락, 예외 메시지에 SQL·경로·내부 IP 노출.

---

## 2. 실무 적용 및 주의사항 (Edge Cases)

### 2.1 원칙 — 검증은 좁히고, 처리는 출력 지점에서

| 하고 싶은 것 | 올바른 수단 | 하면 안 되는 것 |
| --- | --- | --- |
| SQL 값 안전하게 넣기 | 파라미터 바인딩 | 값 이스케이프 함수 직접 작성 |
| 정렬·컬럼 동적 선택 | **화이트리스트 Map** | `${column}` 문자열 치환 |
| HTML에 값 표시 | 템플릿 엔진의 이스케이프 기본값 | 정규식으로 `<script>` 제거 |
| 리치 텍스트(에디터) | 서버 측 HTML sanitizer(allowlist 태그·속성) | 이스케이프 없이 그대로 저장 |
| 외부 URL 호출 | 스킴·호스트 allowlist + IP 검증 | 정규식 `^https?://` 만 검사 |
| 파일 경로 | `normalize()` 후 기준 경로 `startsWith` 검사 | `..` 문자열 치환 |

### 2.2 SQL — 바인딩과 화이트리스트

```java
// src/main/java/com/example/member/MemberRepository.java
package com.example.member;

import org.springframework.jdbc.core.namedparam.MapSqlParameterSource;
import org.springframework.jdbc.core.namedparam.NamedParameterJdbcTemplate;
import org.springframework.stereotype.Repository;

import java.util.List;
import java.util.Map;

@Repository
public class MemberRepository {

    // 정렬 키 → 실제 컬럼. 화이트리스트에 없는 값은 기본값으로 떨어진다.
    private static final Map<String, String> SORTABLE = Map.of(
            "createdAt", "m.created_at",
            "name", "m.name",
            "loginId", "m.login_id"
    );

    private final NamedParameterJdbcTemplate jdbc;

    public MemberRepository(NamedParameterJdbcTemplate jdbc) {
        this.jdbc = jdbc;
    }

    public List<MemberRow> search(String keyword, String sortKey, String direction) {
        // 1) 식별자는 '바인딩'이 아니라 '선택'으로 처리한다
        String column = SORTABLE.getOrDefault(sortKey, "m.created_at");
        String order = "asc".equalsIgnoreCase(direction) ? "ASC" : "DESC";

        // 2) LIKE 와일드카드는 사용자가 넣은 % _ 를 이스케이프한다
        String escaped = keyword
                .replace("\\", "\\\\")
                .replace("%", "\\%")
                .replace("_", "\\_");

        String sql = """
                SELECT m.id, m.login_id, m.name, m.created_at
                  FROM member m
                 WHERE m.name LIKE :kw ESCAPE '\\'
                 ORDER BY %s %s
                 LIMIT :limit OFFSET :offset
                """.formatted(column, order);

        var params = new MapSqlParameterSource()
                .addValue("kw", "%" + escaped + "%")
                .addValue("limit", 20)          // MySQL 은 LIMIT ? 바인딩을 허용한다
                .addValue("offset", 0);

        return jdbc.query(sql, params, (rs, i) -> new MemberRow(
                rs.getLong("id"), rs.getString("login_id"),
                rs.getString("name"), rs.getTimestamp("created_at").toInstant()));
    }

    public record MemberRow(Long id, String loginId, String name, java.time.Instant createdAt) {
    }
}
```

- **`ESCAPE '\\'` 를 명시**하세요. MySQL 기본 이스케이프 문자는 백슬래시지만 `NO_BACKSLASH_ESCAPES` sql_mode에서는 달라집니다.
- **`String.formatted`에 들어가는 값은 `SORTABLE`에서만 나옵니다.** `sortKey`를 사용자 입력 그대로 넣으면 그 순간 취약해집니다. 코드 리뷰에서 **`ORDER BY` 뒤에 변수가 보이면 무조건 화이트리스트 확인**을 습관으로 두면 좋습니다.
- **JPA에서도 문자열 결합은 그대로 취약**합니다.

```java
// src/main/java/com/example/member/MemberJpaRepository.java
package com.example.member;

import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;

import java.util.List;

public interface MemberJpaRepository extends JpaRepository<Member, Long> {

    // 좋은 예: JPQL 바인딩 + 정렬은 Pageable(Sort) — Sort 속성은 화이트리스트로 검증해서 넘긴다
    @Query("select m from Member m where m.name like concat('%', :kw, '%')")
    List<Member> search(@Param("kw") String keyword, Pageable pageable);

    // 나쁜 예(리뷰에서 반드시 잡는다): + keyword + "
    // @Query("select m from Member m where m.name like '%" + keyword + "%'")
}
```

- **Spring Data `Sort`도 안전하지 않습니다.** `Sort.by(userInput)` 은 정렬 식별자로 그대로 들어가므로, **허용 속성 집합으로 검증한 뒤** 생성해야 합니다.
- **MyBatis는 `#{}`(바인딩)와 `${}`(문자열 치환)를 구분**합니다. `${}`는 정렬·컬럼에만 쓰고, 그 값은 **반드시 화이트리스트를 거친 서버 값**이어야 합니다.
- **`IN` 절**은 바인딩으로 처리하세요(`IN (:ids)` + 리스트 파라미터). 문자열로 `"1,2,3"`을 붙이면 그 자체가 주입 지점입니다.

### 2.3 XSS — 이스케이프 기본값을 신뢰하고, 탈출구를 통제하기

```html
<!-- src/main/resources/templates/board/detail.html -->
<!-- 안전: th:text 는 HTML 엔티티 이스케이프 -->
<h1 th:text="${post.title}">제목</h1>
<p th:text="${post.content}">본문</p>

<!-- 위험: th:utext 는 이스케이프하지 않는다 — 리치 텍스트가 아니라면 쓰지 않는다 -->
<!-- <div th:utext="${post.content}"></div> -->

<!-- 속성: 따옴표를 반드시 쓰고 th:attr/th:href 로 처리 -->
<a th:href="@{/members/{id}(id=${post.authorId})}" th:text="${post.authorName}">작성자</a>

<!-- 인라인 JS 에 값을 넣지 않는다. 넣어야 하면 data 속성으로 넘기고 JS 에서 textContent 로 읽는다 -->
<div id="post" th:attr="data-post-id=${post.id}"></div>
```

- **리치 텍스트(에디터)를 허용해야 한다면 서버에서 sanitize**합니다(allowlist 기반, 예: OWASP Java HTML Sanitizer). 저장 시점과 출력 시점 중 **최소한 한 곳**에서 반드시 수행하고, 가능하면 출력 시점에도 한 번 더 합니다.
- **URL을 사용자 입력으로 만들 때 스킴을 검사**하세요. `href`에 `javascript:`가 들어가면 클릭 한 번으로 실행됩니다.

```java
// src/main/java/com/example/web/SafeUrl.java
package com.example.web;

import java.net.URI;
import java.util.Set;

public final class SafeUrl {

    private static final Set<String> ALLOWED_SCHEMES = Set.of("http", "https");

    private SafeUrl() {
    }

    /** 외부 링크·이미지 URL 로 쓸 수 있는 값인지 검사한다. 상대 경로는 허용하지 않는다. */
    public static boolean isSafeExternal(String raw) {
        if (raw == null || raw.isBlank()) {
            return false;
        }
        try {
            URI uri = URI.create(raw.trim());
            return uri.isAbsolute()
                    && ALLOWED_SCHEMES.contains(uri.getScheme().toLowerCase())
                    && uri.getHost() != null
                    && uri.getUserInfo() == null;       // http://allowed.com@evil.com 차단
        } catch (IllegalArgumentException e) {
            return false;
        }
    }
}
```

- **응답 헤더로 피해를 줄입니다.** Spring Security를 쓴다면 기본 헤더가 이미 붙고, CSP는 DSL로 추가합니다.

```java
// src/main/java/com/example/config/SecurityConfig.java
package com.example.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.web.SecurityFilterChain;

@Configuration
public class SecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
                // ... 인가 규칙
                .headers(headers -> headers
                        .contentSecurityPolicy(csp -> csp.policyDirectives(
                                "default-src 'self'; "
                                        + "script-src 'self'; "          // 인라인 스크립트 금지
                                        + "style-src 'self'; "
                                        + "img-src 'self' data:; "
                                        + "object-src 'none'; "
                                        + "base-uri 'none'; "
                                        + "frame-ancestors 'none'"))     // 클릭재킹
                );
        return http.build();
    }
}
```

- **`contentSecurityPolicy(Customizer)` DSL은 Spring Security 6.1+** 입니다(문자열 인자 버전은 4.1부터 있었고 7.0에서 제거 예정). nonce 자리표시자(`'nonce-{nonce}'`)와 nonce 생성 필터는 최신 버전에서 지원되므로 **버전별 문서를 확인**해야 합니다.
- **CSP를 바로 조이면 프런트가 깨집니다.** `Content-Security-Policy-Report-Only`(`csp.reportOnly()`)로 위반을 수집한 뒤 적용하는 순서가 안전합니다.
- **`X-XSS-Protection`은 방어 수단이 아닙니다.** 브라우저 XSS Auditor는 폐기되었고, Spring Security 기본값도 **`X-XSS-Protection: 0`**(감사기 비활성)입니다. OWASP도 0을 권장합니다.

### 2.4 CSRF — 쿠키 인증이면 켜고, SPA면 핸들러를 맞춘다

```java
// src/main/java/com/example/config/SecurityConfig.java (CSRF 부분)
import org.springframework.security.web.csrf.CookieCsrfTokenRepository;
import org.springframework.security.web.csrf.CsrfTokenRequestAttributeHandler;

http.csrf(csrf -> csrf
        // SPA 가 XSRF-TOKEN 쿠키를 읽어 X-XSRF-TOKEN 헤더로 보내는 전통적 패턴
        .csrfTokenRepository(CookieCsrfTokenRepository.withHttpOnlyFalse())
        // 기본 XorCsrfTokenRequestAttributeHandler 는 매 요청 토큰이 바뀌어
        // 쿠키의 원문 토큰을 그대로 헤더에 넣으면 403 이 난다.
        .csrfTokenRequestHandler(new CsrfTokenRequestAttributeHandler())
);
```

- **`CsrfTokenRequestAttributeHandler`는 BREACH 보호를 포기하는 선택**입니다. 보안 요구가 높다면 문서의 SPA 가이드(`SpaCsrfTokenRequestHandler`)대로 **응답 렌더링은 XOR 인코딩, 헤더 검증은 원문**으로 나누세요.
- **Spring Security 6는 토큰 로딩이 지연**되므로, SPA는 **토큰을 한 번 읽어 쿠키를 받는 엔드포인트**(예: `GET /api/csrf`)가 필요합니다. 로그인·로그아웃 시 토큰이 **회전·삭제**되므로 그 뒤에 다시 받아야 합니다.
- **무상태 API에 JWT를 `Authorization` 헤더로만 쓴다면 CSRF는 성립하지 않습니다**(ambient authority가 없음). 이때는 `csrf.disable()`이 정당합니다. **토큰을 쿠키에 저장하는 순간 CSRF 보호가 다시 필요**해집니다.
- **CSRF 토큰을 쿠키에 둘 때 `HttpOnly=false`가 필요**하지만, 그 쿠키에는 인증 정보가 없어야 합니다(토큰만). 세션 쿠키는 반드시 `HttpOnly`.
- **인증 후 세션 ID를 교체**하세요(세션 고정 방지). Spring Security는 기본으로 처리합니다.
- **`multipart/form-data` 업로드**는 토큰을 쿼리 파라미터나 헤더로 보내야 할 수 있습니다. `MultipartFilter`를 Security 필터보다 앞에 두는 구성도 함께 검토하세요.

### 2.5 SSRF — allowlist + IP 검증 + 리다이렉트 차단

```java
// src/main/java/com/example/outbound/OutboundUrlValidator.java
package com.example.outbound;

import java.net.InetAddress;
import java.net.URI;
import java.net.UnknownHostException;
import java.util.Set;

public class OutboundUrlValidator {

    private static final Set<String> ALLOWED_SCHEMES = Set.of("http", "https");
    private static final Set<String> ALLOWED_HOSTS = Set.of("api.partner.com", "images.partner.com");

    public InetAddress validateAndResolve(String raw) {
        URI uri;
        try {
            uri = URI.create(raw.trim());
        } catch (IllegalArgumentException e) {
            throw new BadRequestException("잘못된 URL 입니다");
        }

        if (uri.getScheme() == null || !ALLOWED_SCHEMES.contains(uri.getScheme().toLowerCase())) {
            throw new BadRequestException("허용되지 않은 스킴입니다");
        }
        String host = uri.getHost();
        if (host == null || !ALLOWED_HOSTS.contains(host.toLowerCase())) {
            throw new BadRequestException("허용되지 않은 호스트입니다");
        }

        try {
            // 1) 모든 A/AAAA 레코드를 검사한다(하나라도 사설이면 거부)
            InetAddress[] addresses = InetAddress.getAllByName(host);
            for (InetAddress address : addresses) {
                if (isBlocked(address)) {
                    throw new BadRequestException("내부 주소로의 요청은 허용되지 않습니다");
                }
            }
            // 2) 검증한 주소를 그대로 반환해 '연결 시 재조회'로 인한 DNS rebinding 을 막는다
            return addresses[0];
        } catch (UnknownHostException e) {
            throw new BadRequestException("해석할 수 없는 호스트입니다");
        }
    }

    private boolean isBlocked(InetAddress address) {
        if (address.isAnyLocalAddress()          // 0.0.0.0
                || address.isLoopbackAddress()    // 127.0.0.0/8, ::1
                || address.isLinkLocalAddress()   // 169.254.0.0/16, fe80::/10
                || address.isSiteLocalAddress()   // 10/8, 172.16/12, 192.168/16
                || address.isMulticastAddress()) {
            return true;
        }
        byte[] raw = address.getAddress();
        if (raw.length == 16) {
            // IPv6 Unique Local Address fc00::/7 — isSiteLocalAddress 로는 걸러지지 않는다
            return (raw[0] & 0xfe) == 0xfc;
        }
        // IPv4 CGNAT 100.64.0.0/10 도 내부망과 동등하게 취급한다
        int first = raw[0] & 0xff;
        int second = raw[1] & 0xff;
        return first == 100 && second >= 64 && second <= 127;
    }

    public static class BadRequestException extends RuntimeException {
        public BadRequestException(String message) {
            super(message);
        }
    }
}
```

```java
// src/main/java/com/example/outbound/PartnerClient.java
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;
import java.time.Duration;

HttpClient client = HttpClient.newBuilder()
        .followRedirects(HttpClient.Redirect.NEVER)   // ★ 리다이렉트로 내부망 도달 차단
        .connectTimeout(Duration.ofSeconds(3))
        .build();

HttpRequest request = HttpRequest.newBuilder(uri)
        .timeout(Duration.ofSeconds(5))
        .GET()
        .build();
```

- **호스트 allowlist만으로는 부족**합니다. 서브도메인 하나가 내부 IP로 해석되도록 DNS를 조작할 수 있고(DNS rebinding), 리다이렉트·IP 표기 변형이 있습니다. **"해석된 IP를 검사하고, 그 IP로 연결"** 이 핵심입니다.
- **`InetAddress.isSiteLocalAddress()`는 IPv6 ULA(`fc00::/7`)를 걸러 주지 않습니다.** 위 코드처럼 직접 검사해야 합니다.
- **`169.254.169.254`는 링크로컬**이라 `isLinkLocalAddress()`에 걸립니다. 다만 클라우드에 따라 **메타데이터 엔드포인트가 다르고**(GCP `metadata.google.internal` 등) **IMDSv2를 강제**하면 토큰 없는 접근이 차단됩니다. **네트워크 레벨 egress allowlist**를 2차 방어로 두는 것이 가장 확실합니다.
- **아웃바운드 요청에는 짧은 타임아웃과 응답 크기 제한**을 두세요. SSRF는 느린 내부 서비스를 이용한 자원 고갈로도 이어집니다.
- **웹훅 수신 URL 등록**도 같은 검증이 필요합니다. "등록 시점만 검증"하면 등록 후 DNS를 바꿔 우회할 수 있습니다.

### 2.6 파일 업로드·다운로드 — 경로와 Content-Type을 통제한다

- **저장 파일명은 원본을 쓰지 않습니다.** UUID + 검증된 확장자로 바꾸고, **매직바이트로 실제 타입을 확인**합니다(확장자·`Content-Type`은 클라이언트 주장).
- **경로 탈출(Path Traversal)**: `../../etc/passwd`, `..%2f`, 이중 인코딩(`%252e%252e%252f`). `normalize()` 후 **기준 경로로 시작하는지** 검사합니다.

```java
// src/main/java/com/example/file/FileStorage.java
package com.example.file;

import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

public class FileStorage {

    private final Path root;

    public FileStorage(Path root) throws IOException {
        // 실제 경로로 고정(심볼릭 링크 우회 방지)
        this.root = root.toRealPath();
    }

    public Path resolve(String storedName) throws IOException {
        if (storedName.contains("/") || storedName.contains("\\") || storedName.contains("..")) {
            throw new IllegalArgumentException("잘못된 파일명");
        }
        Path target = root.resolve(storedName).normalize();
        if (!target.startsWith(root)) {                     // 기준 경로 이탈 차단
            throw new IllegalArgumentException("허용되지 않은 경로");
        }
        return target;
    }

    public byte[] read(String storedName) throws IOException {
        return Files.readAllBytes(resolve(storedName));
    }
}
```

- **다운로드 응답 헤더**를 고정하세요.

```text
Content-Type: application/octet-stream            (또는 검증된 타입)
Content-Disposition: attachment; filename*=UTF-8''%ED%95%9C%EA%B8%80.pdf
X-Content-Type-Options: nosniff
```

- **업로드 파일을 같은 오리진에서 `inline`으로 서빙하면 저장형 XSS**가 됩니다(HTML·SVG). **별도 도메인/버킷**에서 내려주고, 불가피하면 `Content-Security-Policy: sandbox`를 함께 붙입니다.
- **압축 해제(zip bomb)·이미지 재인코딩**도 함께 고려하세요. 업로드 파일을 다시 이미지로 디코딩·인코딩하면 메타데이터·스크립트가 제거됩니다.

### 2.7 보안 헤더와 쿠키 — 기본값을 알고 확인하기

| 헤더 | 권장 값 | 효과 |
| --- | --- | --- |
| `Content-Security-Policy` | `default-src 'self'; script-src 'self'; object-src 'none'; base-uri 'none'` | XSS 완화, 인라인 실행 차단 |
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains` | HTTPS 강제(첫 방문 후) |
| `X-Content-Type-Options` | `nosniff` | MIME 스니핑 차단 |
| `X-Frame-Options` / CSP `frame-ancestors` | `DENY` / `'none'` | 클릭재킹 |
| `Referrer-Policy` | `strict-origin-when-cross-origin` | 외부로 URL 유출 최소화 |
| `Permissions-Policy` | `camera=(), microphone=(), geolocation=()` | 브라우저 기능 차단 |
| `Cache-Control` (민감 응답) | `no-store` | 개인정보 캐시 잔존 방지 |
| `Cross-Origin-Opener-Policy` | `same-origin` | `window.opener` 기반 공격 차단 |

- **Spring Security 기본 헤더**는 `Cache-Control`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Strict-Transport-Security`(HTTPS일 때만), `X-XSS-Protection: 0` 입니다. **CSP·Referrer-Policy·COOP는 직접 추가**해야 합니다.
- **쿠키 속성**: 세션 쿠키는 `HttpOnly; Secure; SameSite=Lax`(또는 `Strict`), 이름은 `__Host-` 접두사(→ `Secure`, `Path=/`, `Domain` 없음 강제). **`Domain=.example.com`은 서브도메인 전체에 노출**되므로 꼭 필요할 때만.
- **CORS는 인증과 함께 설계**합니다. `*`와 `credentials`는 함께 쓸 수 없고, `allowedOriginPatterns("*")` + `allowCredentials(true)`는 **모든 사이트가 인증된 응답을 읽을 수 있게** 만듭니다. 허용 오리진을 명시하세요.

### 2.8 에러 처리·로깅 — A09·A10은 여기서 갈린다

```yaml
# src/main/resources/application-prod.yml
server:
  error:
    include-stacktrace: never      # 기본값이지만 명시해 두면 리뷰에서 안전
    include-message: never
    include-binding-errors: never
```

- **fail-closed 원칙**: 인증·인가·검증 로직에서 **예외가 나면 거부**합니다. `catch`에서 `return true`(통과)를 쓰는 순간 A10 취약점입니다.
- **응답에는 상관 ID만**, 상세 원인은 **서버 로그에** 남깁니다. SQL·스택트레이스·내부 경로·IP가 응답에 나가면 공격자의 정찰 비용이 0이 됩니다.
- **로그 인젝션**: 사용자 입력을 그대로 로그에 넣으면 개행으로 **가짜 로그 라인**을 만들 수 있습니다(CWE-117). `\r`·`\n`을 치환하고 구조화 로그(JSON)를 쓰세요.
- **반드시 남길 이벤트**: 로그인 실패, 권한 거부, 입력 검증 실패, 관리자 기능 호출, 대량 조회. **로그만 쌓고 알림이 없으면 A09**입니다(임계치·패턴 알림 필요).
- **남기면 안 되는 것**: 비밀번호·토큰·주민번호·카드번호·세션 ID. 마스킹은 **로깅 직전**에.
- **Actuator는 내부망 전용**으로 두고 `management.endpoints.web.exposure.include`를 최소화하세요. `/actuator/env`, `/actuator/heapdump`는 사실상 시크릿 유출입니다.

### 2.9 점검 체크리스트

- [ ] `ORDER BY`·컬럼명에 사용자 입력이 **문자열로** 들어가는 곳이 없는가(화이트리스트인가)
- [ ] MyBatis `${}` 사용처가 전부 **서버 측 화이트리스트 값**인가
- [ ] JPA `@Query`·native query에 **문자열 결합**이 없는가
- [ ] `th:utext`·`dangerouslySetInnerHTML`·`innerHTML` 사용처에 **sanitizer**가 있는가
- [ ] 리치 텍스트·프로필·닉네임 같은 **저장형 XSS 경로**를 실제로 테스트했는가
- [ ] 세션 쿠키에 `HttpOnly`·`Secure`·`SameSite`가 붙어 있는가
- [ ] 쿠키 인증이면 **CSRF 토큰이 켜져 있고**, SPA에서 토큰 회전 후 재발급 경로가 있는가
- [ ] 상태 변경이 **GET으로 가능한 엔드포인트**가 없는가
- [ ] `/api/orders/{id}` 같은 리소스 API에 **소유자 검사**가 있는가(IDOR)
- [ ] 외부 URL을 받는 기능(이미지·웹훅·프리뷰)에 **스킴·호스트 allowlist + IP 검증 + 리다이렉트 차단**이 있는가
- [ ] 업로드 파일명을 **재생성**하고, 다운로드에 `Content-Disposition: attachment`·`nosniff`를 붙였는가
- [ ] 운영 프로필에 `include-stacktrace`·Actuator·H2 콘솔·CORS `*`가 **열려 있지 않은가**
- [ ] 신뢰할 수 없는 데이터를 **역직렬화**(`ObjectInputStream`, Jackson 다형성)하지 않는가
- [ ] 의존성 취약점 스캔과 **CI 시크릿 노출 점검**이 파이프라인에 있는가

---

## 3. 기술 면접 / 실전 예상 질문 & 답변 팁

- **Q. SQL Injection은 왜 PreparedStatement로 막히나요?**
  - **A.** "PreparedStatement는 **파싱과 값 대입의 순서가 분리**되어 있습니다. 먼저 `WHERE id = ?` 로 쿼리를 준비해 구조를 확정하고, 그 다음 값이 파라미터 슬롯에 들어갑니다. 값이 `' OR 1=1 --` 이어도 이미 확정된 구조는 바뀌지 않고 하나의 문자열 값으로만 비교됩니다. 문자열 결합은 값이 파싱 단계에 들어가 구조 자체를 바꿀 수 있습니다. 다만 **테이블·컬럼·정렬 방향 같은 식별자는 바인딩할 수 없어서**, 동적 정렬은 화이트리스트 매핑으로 처리해야 합니다."

- **Q. XSS와 CSRF의 차이를 설명해 보세요.**
  - **A.** "XSS는 **사이트의 신뢰 경계 안에서 공격자의 스크립트가 실행**되는 것입니다. 그 사이트의 오리진 권한을 얻으므로 쿠키를 읽지는 못해도(HttpOnly) 사용자 대신 API를 호출할 수 있습니다. CSRF는 스크립트 실행이 아니라, **브라우저가 쿠키를 자동 전송하는 성질**을 이용해 사용자가 의도하지 않은 요청을 보내게 하는 것입니다. 그래서 XSS는 출력 인코딩·CSP로, CSRF는 토큰·SameSite로 막습니다. 그리고 **XSS가 뚫리면 CSRF 토큰도 읽혀 CSRF 방어가 함께 무력화**됩니다."

- **Q. SameSite=Lax가 기본인데 CSRF 토큰이 꼭 필요한가요?**
  - **A.** "권장합니다. 첫째, Chrome은 `SameSite`를 명시하지 않은 쿠키에 대해 **생성 후 2분간 최상위 크로스 사이트 POST를 허용**하는 Lax+POST 예외를 두고 있고(제거 예정), 로그인 직후가 가장 위험합니다. 둘째, Lax는 **최상위 GET 내비게이션은 허용**하므로 상태 변경이 GET으로 열려 있으면 뚫립니다. 셋째, **same-site는 등록 도메인 기준**이라 서브도메인 간에는 보호가 되지 않습니다. 넷째, 구형 브라우저·비브라우저 클라이언트가 있습니다. SameSite는 1차 방어, 토큰이 확정적 방어입니다."

- **Q. JWT를 쓰면 CSRF가 없나요?**
  - **A.** "`Authorization` 헤더로만 보내는 무상태 구성이라면 CSRF는 **성립하지 않습니다**. 브라우저가 자동으로 붙여 주는 자격 증명이 없어서 공격자 페이지가 그 헤더를 만들 수 없기 때문입니다. 하지만 **토큰을 쿠키에 저장하는 순간 ambient authority가 생겨 CSRF 보호가 다시 필요**해집니다. 또 XSS에는 여전히 취약하므로 저장 위치(HttpOnly 쿠키)와 만료·회전 정책을 함께 봐야 합니다."

- **Q. SSRF 방어를 호스트 allowlist만으로 하면 왜 부족한가요?**
  - **A.** "세 가지 우회가 있습니다. ① **DNS rebinding**: 검증할 때는 공인 IP를 주고 실제 연결 시점에 내부 IP로 바꿉니다. ② **리다이렉트**: 허용 호스트가 302로 `169.254.169.254` 같은 내부 주소로 보냅니다. ③ **IP 표기 변형**: `2130706433`, `0177.0.0.1`, `[::ffff:127.0.0.1]` 처럼 문자열 검사를 피합니다. 그래서 **해석된 모든 IP를 검사하고 그 IP로 연결을 고정**하며, **자동 리다이렉트를 끄고**, 필요하면 홉마다 재검증하고, 네트워크 egress allowlist를 2차 방어로 두어야 합니다."

- **Q. IDOR는 어느 계층에서 막아야 하나요?**
  - **A.** "URL 패턴 기반 인가만으로는 부족합니다. 리소스 ID가 들어오면 '이 사용자가 이 리소스의 소유자인가'를 **서비스 계층에서 조회 결과와 함께 검사**해야 합니다. 메서드 보안(`@PreAuthorize`)으로 표현할 수 있지만, 파라미터 이름이 바인딩되려면 `-parameters` 컴파일 옵션이 필요하고, 궁극적으로는 **리포지토리 쿼리에 `memberId` 조건을 포함**시켜 남의 데이터가 애초에 조회되지 않게 만드는 방식이 가장 안전합니다."

- **Q. 보안 헤더 중 실제 효과가 큰 것은 무엇인가요?**
  - **A.** "CSP가 가장 직접적입니다. 인라인 스크립트와 외부 스크립트 로딩을 제한해 XSS의 영향을 크게 줄입니다. 다음은 HSTS(HTTPS 강제, 다운그레이드·SSL 스트리핑 방지), `X-Content-Type-Options: nosniff`(MIME 스니핑으로 인한 스크립트 실행 방지), `frame-ancestors`/`X-Frame-Options`(클릭재킹)입니다. 반면 **`X-XSS-Protection`은 브라우저 감사기 폐기로 의미가 없어 0을 권장**합니다. 헤더는 완화 수단이고, 근본은 출력 인코딩과 바인딩입니다."

- **Q. 예외 처리가 왜 보안 이슈가 되나요?**
  - **A.** "첫째, **fail-open**입니다. 인증·인가 필터에서 예외가 나면 통과시키는 코드가 있으면 그 순간 인증이 우회됩니다. 둘째, **정보 노출**입니다. 스택트레이스·SQL·내부 경로가 응답에 나가면 공격자의 정찰이 쉬워집니다. 셋째, **상태 불일치**입니다. 예외로 트랜잭션·락·자원 반납이 어긋나면 데이터 무결성이 깨집니다. 그래서 OWASP Top 10:2025에 `Mishandling of Exceptional Conditions`가 신규 카테고리로 들어왔고, 원칙은 **거부 우선(fail-closed), 응답은 최소 정보, 로그는 상세하게** 입니다."

---

## 참고

- OWASP Top 10:2025 (정식판, 10개 카테고리·변경점·데이터 근거): https://github.com/OWASP/Top10/blob/master/2025/docs/en/0x00_2025-Introduction.md
- OWASP Top 10 — 프로젝트 개요(2025 RELEASED): https://github.com/OWASP/Top10/
- OWASP Developer Guide — Top 10 요약(2025 목록): https://devguide.owasp.org/en/02-foundations/05-top-ten/
- OWASP Cheat Sheet Series — SQL Injection Prevention / XSS Prevention / CSRF Prevention / SSRF Prevention: https://cheatsheetseries.owasp.org/
- Spring Security 레퍼런스 — CSRF(6.x 지연 로딩·`XorCsrfTokenRequestAttributeHandler`·`CookieCsrfTokenRepository`·SPA 가이드): https://docs.spring.io/spring-security/reference/servlet/exploits/csrf.html
- Spring Security 레퍼런스 — Security HTTP Response Headers(기본 헤더 목록, `X-XSS-Protection: 0`, HSTS는 HTTPS에서만): https://docs.spring.io/spring-security/reference/features/exploits/headers.html
- Spring Security API — `HeadersConfigurer`(`contentSecurityPolicy(Customizer)` 6.1+, 문자열 인자 버전 7.0 제거 예정, `{nonce}` 지원): https://docs.spring.io/spring-security/reference/api/java/org/springframework/security/config/annotation/web/configurers/HeadersConfigurer.html
- Spring Security API — `CookieCsrfTokenRepository`(`XSRF-TOKEN` 쿠키 / `X-XSRF-TOKEN` 헤더): https://docs.spring.io/spring-security/reference/api/java/org/springframework/security/web/csrf/CookieCsrfTokenRepository.html
- Chromium — SameSite FAQ(미지정 쿠키는 Lax 취급, Lax+POST 2분 예외, `SameSite=None`은 `Secure` 필수): https://www.chromium.org/updates/same-site/faq/
- web.dev — SameSite cookies explained: https://web.dev/articles/samesite-cookies-explained
- AWS — IMDSv2(토큰 필수, 홉 제한) 사용 권장: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-service.html
- Java API — `InetAddress`(`isSiteLocalAddress`/`isLinkLocalAddress`/`isLoopbackAddress` 판정 범위): https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/net/InetAddress.html
- Java API — `HttpClient.Builder.followRedirects`(SSRF 방어를 위해 `NEVER`): https://docs.oracle.com/en/java/javase/21/docs/api/java.net.http/java/net/http/HttpClient.Builder.html
- CWE-918 Server-Side Request Forgery: https://cwe.mitre.org/data/definitions/918.html
- CWE-117 Improper Output Neutralization for Logs(로그 인젝션): https://cwe.mitre.org/data/definitions/117.html

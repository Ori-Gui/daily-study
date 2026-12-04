# [2026-12-04] Nginx 리버스 프록시와 업스트림 로드밸런싱 — proxy_pass URI 규칙·location 매칭·upstream keepalive부터 SSL 종료와 X-Forwarded-*, limit_req 누수 버킷, 502/504를 만드는 타임아웃·DNS 캐시 함정까지

> **한 줄 핵심 요약**: 리버스 프록시에서 나는 장애의 대부분은 "Nginx가 느려서"가 아니라 **설정이 의도와 다르게 해석돼서** 생깁니다. 특히 ① `location` 매칭 우선순위(`=`, `^~`, 정규식, prefix)와 ② `proxy_pass`에 **URI를 붙였는지 여부**(`http://api/` vs `http://api`)가 경로를 바꿔 버리고, ③ `X-Forwarded-For`·`Host`를 넘기지 않으면 애플리케이션이 **클라이언트 IP를 프록시 IP로 착각**하며, ④ `upstream`의 `keepalive`를 켜지 않으면 요청마다 TCP·TLS를 새로 맺어 지연이 붙습니다. 여기에 **`proxy_read_timeout`(기본 60초)이 응답 "전체 시간"이 아니라 "응답 조각 사이 간격"** 이라는 점, **컨테이너 환경에서 upstream IP가 시작 시점에 고정**된다는 점을 알면 502/504의 원인을 절반은 잘라낼 수 있습니다. (K8s 무중단 배포는 11-26, TLS 1.3은 11-24, 관측성은 11-30 노트와 이어집니다.)

---

## 1. 개념 및 동작 원리

### 1.1 API 서버 앞에 리버스 프록시를 두는 이유

리버스 프록시는 **클라이언트 대신 서버 쪽에서 요청을 받아 백엔드로 넘기는** 프로세스입니다. 방향이 반대인 포워드 프록시(사내 PC가 외부로 나갈 때 거치는 것)와 구분합니다.

| 역할 | 리버스 프록시가 대신 해주는 일 | 백엔드가 직접 하면 |
| --- | --- | --- |
| TLS 종료 | 인증서 교체·암호화를 한 곳에서 | 서버마다 인증서·재기동 |
| 연결 관리 | 느린 클라이언트의 연결을 붙잡고 백엔드는 빠르게 반환 | 톰캣 스레드가 느린 클라이언트에 묶임 |
| 경로 라우팅 | `/api` → WAS, `/admin` → 다른 서비스, `/static` → 파일 | 애플리케이션에 라우팅 코드 |
| 부하 분산 | 여러 인스턴스로 분배 + 실패 인스턴스 제외 | 불가능(단일 프로세스) |
| 방어 | rate limit, 본문 크기 제한, 헤더/타임아웃 정규화 | 매번 필터로 구현 |
| 정적·압축 | gzip/brotli, 캐시, sendfile | JVM 리소스 낭비 |

- **핵심은 "백엔드를 느린 네트워크로부터 격리"** 입니다. Nginx는 클라이언트 소켓을 자기 버퍼에 받아 두고(`proxy_buffering on` 기본), 백엔드와는 별도 연결로 통신합니다. 그래서 3G망 클라이언트 1,000명이 붙어도 톰캣 스레드는 응답을 만든 시간만큼만 점유됩니다.
- **단점도 분명합니다.** 홉이 하나 늘어 지연이 붙고, 원인 분석에 계층이 하나 더 생기며(502는 Nginx 문제인가 백엔드 문제인가), 프록시가 단일 장애점이 됩니다. 그래서 앞단은 보통 2대 이상 + VIP/클라우드 LB로 이중화합니다.
- 공기업 전산직 필기·면접에서는 이 구조가 **L4/L7 스위치, SSL 가속기, WAF, CDN** 과 같은 계층으로 이어집니다. "L7 로드밸런서가 URL·헤더를 보고 분산한다"는 말의 실제 구현체가 Nginx/Envoy/ALB입니다.

### 1.2 Nginx가 연결을 처리하는 구조 — 왜 적은 프로세스로 많은 연결을 받나

```text
master process (설정 읽기, worker 관리, 무중단 reload)
  ├── worker process #1  ← 실제 연결 처리 (기본: CPU 코어 수)
  ├── worker process #2
  └── ...
        각 worker = 단일 스레드 이벤트 루프 (Linux: epoll)
        동시 처리 연결 수 = worker_connections
```

| 항목 | Nginx (이벤트 기반) | Apache prefork/worker (스레드·프로세스 기반) |
| --- | --- | --- |
| 연결 1만 개당 자원 | 이벤트 루프 1개 + 소켓 상태 | 스레드 1만 개(스택 8MB씩 예약) 또는 프로세스 1만 개 |
| 컨텍스트 스위칭 | 거의 없음 | 연결 수에 비례 |
| 느린 클라이언트 | 이벤트로 대기, 다른 연결 처리 | 스레드가 점유됨 |
| 확장 방식 | `worker_processes auto` + `worker_connections` | 프로세스/스레드 증설 |

- **이벤트 루프 모델의 전제는 "콜백이 오래 블로킹하지 않는다"** 입니다. 정적 파일 서빙은 `sendfile`로 커널에 맡기고, 백엔드 통신은 비동기 소켓으로 처리합니다. 그래서 Nginx worker에는 무거운 로직(Lua 스크립트 남용 등)을 넣지 않습니다.
- **무중단 설정 반영**: `nginx -s reload`는 master가 새 설정으로 worker를 새로 띄우고 옛 worker에는 정상 종료 신호를 보냅니다. 진행 중 요청은 옛 worker가 끝까지 처리하므로 **설정 변경에 연결 끊김이 없습니다**(단, 문법 오류가 있으면 reload가 거부되고 옛 설정으로 계속 동작 — 이게 안전장치입니다).
- `worker_connections 512`(기본값)는 **worker 하나의 동시 연결 수**입니다. 리버스 프록시는 클라이언트 연결 + 업스트림 연결을 **둘 다** 세므로, 1,000 동시 요청이면 최소 2,000 연결이 필요합니다. 그래서 프록시에서는 `worker_connections 4096` 이상 + `worker_rlimit_nofile`을 함께 올립니다.

### 1.3 설정 상속과 `location` 매칭 우선순위 — 실무 버그 1순위

설정은 `main → http → server → location` 계층입니다. **지시어마다 상속 규칙이 다르고**, 특히 `add_header`는 "하위 블록에 하나라도 있으면 상위 것을 물려받지 않는" all-or-nothing 방식이라 CORS 헤더가 사라지는 사고가 납니다(2.2절).

```nginx
http {
    upstream api { server 10.0.1.11:8080; server 10.0.1.12:8080; }

    server {
        listen 80;
        server_name api.example.com;

        location = /health { return 200 "ok\n"; }        # ① 정확 일치
        location ^~ /static/ { root /var/www; }          # ② prefix + 정규식 검사 중단
        location ~* \.(jpg|png|css|js)$ { expires 7d; }   # ③ 정규식(대소문자 무시)
        location /api/ { proxy_pass http://api/; }        # ④ prefix
        location / { try_files $uri /index.html; }
    }
}
```

| 순서 | 문법 | 의미 | 정규식보다 우선? |
| --- | --- | --- | --- |
| 1 | `= /path` | **정확히 일치**할 때만 | 예(최우선) |
| 2 | `^~ /prefix/` | prefix 중 가장 길게 맞는 것에 `^~`가 붙으면 **정규식 검사 생략** | 예 |
| 3 | `~ ` / `~* ` | 정규식, **파일에 적힌 순서대로** 첫 매칭 | — |
| 4 | `/prefix/` | 가장 긴 prefix | **아니오** — 정규식이 하나라도 맞으면 정규식이 이김 |

- **가장 흔한 오해**: `location /api/`가 있는데 `location ~ \.json$`가 있으면 `/api/data.json`은 **정규식 쪽으로** 갑니다. 그래서 API 라우팅에는 `^~`를 붙이는 편이 안전합니다.
- **`^~`는 prefix 매칭에만 의미가 있습니다.** 정규식 location에 붙이면 문법 오류입니다.
- `location`은 중첩될 수 있지만, **정규식 location 안에 정규식 location을 중첩하는 데는 제약**이 있습니다. 실무에서는 라우팅 규칙을 **평면으로 펴 놓는 것**이 `nginx -T`로 검증하기에도 유리합니다.
- `server_name`도 우선순위가 있습니다: 정확한 이름 → 앞부분 와일드카드(`*.example.com`) → 뒷부분 와일드카드(`www.*`) → 정규식 → `default_server`. **`server_name`이 안 맞으면 첫 번째 server 블록이 받습니다** → 엉뚱한 인증서·엉뚱한 백엔드로 가는 사고의 원인입니다.

### 1.4 `proxy_pass`의 URI 규칙 — 한 글자(슬래시)로 경로가 바뀐다

이 규칙은 문서에 적혀 있지만 실제로 가장 많이 틀립니다.

```nginx
# (A) URI 없이 → 원본 요청 URI를 그대로 전달
location /api/ {
    proxy_pass http://api;          # /api/orders?id=1 → 업스트림도 /api/orders?id=1
}

# (B) URI 있이 → location에 매칭된 prefix를 URI로 "치환"
location /api/ {
    proxy_pass http://api/;         # /api/orders?id=1 → 업스트림은 /orders?id=1
}

# (C) URI를 다른 경로로 치환
location /api/ {
    proxy_pass http://api/v1/;      # /api/orders → /v1/orders
}

# (D) 정규식 location에서는 URI를 붙이면 안 됨(설정 오류)
location ~ ^/user/(.+)$ {
    proxy_pass http://api;          # OK. URI 붙이면 nginx -t에서 거부
}
```

- **치환 대상은 "매칭된 location의 prefix"** 입니다. `location /api/` + `proxy_pass http://api/v1/`이면 `/api/`가 `/v1/`로 바뀝니다. 슬래시 유무만 다르게 써서 `/orders`와 `//orders`가 되는 사고가 흔합니다.
- **프록시 뒤에서 애플리케이션의 컨텍스트 경로가 사라집니다.** (B)로 두면 스프링은 자기가 `/`에 있다고 인식하므로 `redirect:/orders` 같은 Location 헤더가 `/orders`로 나가고, 브라우저는 프록시 기준 `/orders`(≠ `/api/orders`)를 요청해 404가 납니다. 해결은 세 가지 중 하나입니다.
  - `proxy_pass http://api;` (A)로 두고 애플리케이션에 `server.servlet.context-path: /api`를 준다.
  - `proxy_redirect`로 Location 헤더를 다시 쓴다: `proxy_redirect http://api/ /api/;`
  - 애플리케이션이 `X-Forwarded-Prefix: /api`를 인식하도록 설정한다(스프링은 기본 미지원, 필터 구현 필요).
- **`rewrite ... break`와 `proxy_pass`의 조합**도 자주 씁니다. `rewrite ^/api/(.*)$ /$1 break;`는 **URI를 바꾸지만 location 재매칭을 하지 않습니다**(`last`는 재매칭). 이 차이를 모르면 무한 루프나 엉뚱한 location으로 점프합니다.

### 1.5 `upstream` 로드밸런싱과 keepalive

```nginx
upstream api {
    least_conn;                       # 알고리즘 (기본은 round-robin)
    server 10.0.1.11:8080 weight=3 max_fails=3 fail_timeout=10s;
    server 10.0.1.12:8080 weight=1;
    server 10.0.1.13:8080 backup;     # 정상 서버가 모두 죽었을 때만
    keepalive 64;                     # ★ 업스트림 연결 재사용(유휴 연결 캐시 수)
}
```

| 알고리즘 | 동작 | 적합한 경우 | 주의 |
| --- | --- | --- | --- |
| `round-robin`(기본) | 순서대로, `weight` 비례 | 균질한 인스턴스 | 느린 서버도 같은 비율로 받음 |
| `least_conn` | 활성 연결 수가 가장 적은 서버 | **요청 처리 시간 편차가 큰 API** | 연결 수 ≠ 처리량(긴 연결·keep-alive가 많으면 실제 부하와 어긋남) |
| `ip_hash` | 클라이언트 IP 해시 | 세션을 서버에 저장하는 레거시 | 프록시/NAT 뒤에서는 IP가 뭉쳐 불균형 |
| `hash $key consistent` | 임의 키 해시(예: `$request_uri`, 사용자 ID) | **캐시 적중률**을 위해 같은 키를 같은 서버로 | 서버 추가 시 재분배 최소화(consistent) |
| `random two least_conn` | 무작위 2개 중 덜 바쁜 쪽 | 대규모(수십 대) | Nginx 1.15.1+ |

- **keepalive를 켜지 않으면 요청마다 업스트림과 TCP 3-way + (HTTPS면 TLS) 핸드셰이크를 새로 합니다.** 로컬이라도 RTT가 붙고, TIME_WAIT 소켓이 쌓여 포트 고갈로 이어집니다. 그런데 `keepalive` 지시어만 켜면 **동작하지 않습니다.** HTTP/1.0 기본값과 `Connection: close` 때문입니다.

```nginx
upstream api { server 10.0.1.11:8080; keepalive 64; }

location /api/ {
    proxy_pass http://api;
    proxy_http_version 1.1;              # ★ 필수
    proxy_set_header Connection "";      # ★ 클라이언트의 Connection 헤더를 지워야 keep-alive 유지
}
```

- `proxy_set_header Connection ""`를 빠뜨리면 클라이언트가 보낸 `Connection: keep-alive`가 그대로 전달돼 hop-by-hop 헤더가 새어 나가고, 업스트림이 연결을 닫아 keepalive가 무력화됩니다.
- **`max_fails`/`fail_timeout`은 수동적(passive) 헬스체크**입니다. 지정 횟수만큼 실패하면 `fail_timeout` 동안 그 서버를 제외합니다. **능동 헬스체크(주기적 probe)는 오픈소스 Nginx에 없습니다** — Nginx Plus, 또는 앞단에 HAProxy/클라우드 LB를 두거나 `health_check`가 있는 포크(Tengine)를 씁니다. 이걸 모르고 "Nginx가 헬스체크 해준다"고 쓰면 죽은 서버로 트래픽이 계속 갑니다.
- **`proxy_next_upstream`의 기본값은 `error timeout`이고, 여기엔 비멱등 메서드 재시도가 포함되지 않습니다.** Nginx 1.9.13부터 POST·LOCK·PATCH는 **요청이 이미 업스트림에 전달됐다면 다음 서버로 넘기지 않는 것이 기본**입니다. 반대로 `non_idempotent`를 명시하면 재시도하게 되는데, 응답만 유실된 경우 **중복 결제·중복 주문**이 됩니다(11-19 멱등성 노트). 재시도가 필요하면 Idempotency-Key로 백엔드에서 흡수하는 것이 전제입니다.

```nginx
proxy_next_upstream error timeout http_502 http_503;
proxy_next_upstream_tries 2;
proxy_next_upstream_timeout 3s;
# POST/PUT처럼 비멱등 요청은 재시도하지 않도록 하려면 non_idempotent를 넣지 않는다(기본값 유지)
```

### 1.6 SSL 종료와 프록시 헤더 — 클라이언트 IP·스킴이 사라지는 문제

```nginx
server {
    listen 443 ssl;
    http2 on;                                   # Nginx 1.25.1+ (이전엔 listen ... http2)
    server_name api.example.com;

    ssl_certificate     /etc/letsencrypt/live/api.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.example.com/privkey.pem;
    ssl_protocols       TLSv1.2 TLSv1.3;
    ssl_session_cache   shared:SSL:10m;         # 핸드셰이크 재사용
    ssl_session_timeout 1d;
    server_tokens off;

    location /api/ {
        proxy_pass http://api;
        proxy_http_version 1.1;
        proxy_set_header Host              $host;              # 원래 Host 유지
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;            # https 인식
        proxy_set_header X-Forwarded-Host  $host;
        proxy_set_header X-Forwarded-Port  $server_port;
    }
}
```

- **`proxy_set_header Host $host`를 빠뜨리면** 기본값이 `$proxy_host`(업스트림 이름, 예: `api`)가 되어 가상 호스트 기반 백엔드가 404를 냅니다. 반대로 `Host`를 그대로 두면(`$http_host`) 포트가 포함될 수 있어, 운영에서는 `$host`가 무난합니다.
- **`X-Forwarded-Proto`를 안 넘기면** 스프링이 요청을 `http`로 인식해 `redirect_uri`·쿠키 `Secure`·HSTS가 어긋납니다. OAuth 로그인 후 `http://...`로 튕기는 전형적 원인입니다.
- **스프링 쪽에서도 신뢰 설정이 필요합니다.** Boot 2.2+ 기본값은 `server.forward-headers-strategy: none`이라 위 헤더를 **무시**합니다.

```yaml
server:
  forward-headers-strategy: native    # Tomcat RemoteIpValve 사용 (내부 프록시 대역만 신뢰)
```

  - `native`는 톰캣의 RemoteIpValve를 켭니다. 기본 신뢰 대역은 사설 IP(10/8, 172.16/12, 192.168/16, 127/8, 169.254/16, ::1)입니다. 프록시가 공인 IP라면 `server.tomcat.remoteip.internal-proxies`를 조정해야 합니다.
  - `framework`는 `ForwardedHeaderFilter`를 쓰는 방식입니다. 프록시 계층이 여러 개면 어느 쪽이든 **신뢰 경계**를 명확히 해야 합니다 — `X-Forwarded-For`는 클라이언트가 위조할 수 있으므로, **가장 앞단에서 덮어쓰고** 내부 홉에서만 신뢰합니다.
- **`real_ip` 모듈로 클라이언트 IP를 복원**해야 rate limit·접근 로그·IP 차단이 정상 동작합니다.

```nginx
# 앞단 LB가 보낸 X-Forwarded-For의 "진짜" 클라이언트 IP를 $remote_addr로 교체
set_real_ip_from 10.0.0.0/16;
set_real_ip_from 172.16.0.0/12;
real_ip_header X-Forwarded-For;
real_ip_recursive on;
```

  - `$binary_remote_addr` 기반 `limit_req`가 **프록시 IP 하나에 모든 사용자가 묶이는** 현상은 이 설정을 빠뜨린 결과입니다. 특정 사용자 한 명이 rate limit을 걸면 전체가 503을 받습니다.

### 1.7 타임아웃 3종과 502·504·499의 구분

| 지시어 | 기본값 | 무엇을 재는 시간 | 흔한 오해 |
| --- | --- | --- | --- |
| `proxy_connect_timeout` | 60s | 업스트림과 **TCP 연결** 수립까지 | 대부분 1~3s로 줄인다 |
| `proxy_send_timeout` | 60s | 업스트림으로 **요청 본문을 쓰는 두 동작 사이** 간격 | 요청 전체 전송 시간이 아님 |
| `proxy_read_timeout` | 60s | 업스트림에서 **응답 조각을 읽는 두 동작 사이** 간격 | **응답 전체 소요 시간이 아님** |

- **`proxy_read_timeout`은 "응답을 다 받기까지"의 제한이 아닙니다.** 스트리밍(SSE)·긴 배치 응답에서는 데이터가 계속 흐르면 60초를 넘겨도 끊기지 않고, 반대로 응답이 60초간 한 바이트도 안 오면 끊깁니다. "60초 넘는 배치는 무조건 504"라고 오해하는 이유입니다.
- 상태 코드를 구분하면 원인이 좁혀집니다.

| 코드 | 의미 | Nginx 관점의 원인 |
| --- | --- | --- |
| **502** Bad Gateway | 업스트림 응답이 유효하지 않음 | 연결 거부(포트 미개방), 업스트림이 응답 도중 연결 종료, 응답 헤더 파싱 실패, `upstream prematurely closed connection` |
| **503** Service Unavailable | 처리할 서버가 없음 | `upstream` 서버 전부 `fail_timeout`으로 제외, `limit_req`/`limit_conn` 초과 |
| **504** Gateway Timeout | 업스트림이 제때 응답 안 함 | `proxy_connect_timeout` 초과(방화벽 드롭), `proxy_read_timeout` 초과(슬로우 쿼리·GC pause·DB 락 대기) |
| **499** (Nginx 자체) | 클라이언트가 먼저 끊음 | 프론트 타임아웃, 사용자 이탈, 브라우저 중복 요청 — **서버 에러가 아님** |
| **413** | 본문이 `client_max_body_size` 초과 | 기본 **1m**. 파일 업로드 API는 반드시 조정 |
| **400** Request Header Or Cookie Too Large | `large_client_header_buffers` 초과 | JWT·쿠키를 늘려 헤더가 8KB를 넘기는 경우 |

- **502와 504를 가르는 실무 팁**: 502가 특정 배포 시점에 몰리면 **커넥션 재사용 중 업스트림이 죽은 경우**(idle keepalive 소켓을 재사용했는데 이미 닫힘)이고, 504가 특정 API에 몰리면 **백엔드 지연**(또는 프록시 타임아웃이 백엔드보다 짧음)입니다. 후자는 `upstream_response_time`을 로그에 남겨 백엔드 자체 시간과 비교해야 구분됩니다(2.7절).
- **타임아웃은 "프록시 < 백엔드" 순서를 지킵니다.** 프록시가 30초에 끊는데 백엔드가 40초까지 일하면, 백엔드는 계속 일하고 응답은 버려지며 커넥션만 낭비됩니다. 클라이언트 타임아웃 > 프록시 read timeout > 백엔드 내부 타임아웃(쿼리 타임아웃) 순으로 계단을 만듭니다.

### 1.8 `limit_req`(누수 버킷)와 `limit_conn`

```nginx
# http 블록
limit_req_zone  $binary_remote_addr zone=perip:10m rate=10r/s;
limit_req_zone  $server_name         zone=perserver:10m rate=2000r/s;
limit_conn_zone $binary_remote_addr zone=conn_perip:10m;

server {
    location /api/auth/login {
        limit_req  zone=perip burst=5 nodelay;   # 10r/s + 순간 5건까지 즉시 허용
        limit_req_status 429;                    # 기본은 503. 클라이언트엔 429가 정확
        limit_conn conn_perip 10;
    }
}
```

| 파라미터 | 의미 | 실무 해석 |
| --- | --- | --- |
| `rate=10r/s` | 초당 10건으로 **누수** | 버킷이 비는 속도. `r/m`도 가능 |
| `burst=5` | 대기열 크기 | 초과분을 버리지 않고 **지연**시켜 처리 |
| `nodelay` | burst분을 **즉시** 처리 | 지연 없이 통과, 대신 버킷이 빨리 빔 |
| `delay=3` | burst 중 3건까지 즉시, 나머지는 지연 | Nginx 1.15.7+ |
| (없음) | 순수 누수 버킷 | 초과분 즉시 503 |

- **`burst`만 주고 `nodelay`를 안 주면** 초과분이 지연 처리되어 클라이언트 체감 지연이 늘어납니다. 로그인 API처럼 "막아야 하는" 곳은 `nodelay`로 빠르게 떨어뜨리는 편이 낫고, 크롤러·배치 API처럼 "천천히 보내게" 하는 곳은 지연이 맞습니다.
- **zone 크기**: 1MB당 약 16,000개의 `$binary_remote_addr` 상태(64바이트)를 저장합니다. 10m면 약 16만 IP. **zone이 가득 차면 새 키의 요청은 제한 없이 통과**하므로, 로그에 `limiting requests, excess: ...`와 함께 zone 포화를 의심합니다.
- **분산 환경에서는 `$binary_remote_addr` 제한이 서버별로 따로 적용됩니다.** Nginx 3대면 실제 허용량은 3배입니다. 전체 합산 제한이 필요하면 공유 저장소(Redis + Lua, 또는 API Gateway)로 옮겨야 합니다.
- `limit_conn`은 **동시 연결 수**를 제한합니다. 대용량 파일 다운로드 서버에서 대역폭 보호용으로 쓰고, API에는 잘 안 씁니다(keep-alive 연결이 유휴 상태로도 카운트됨).

---

## 2. 실무 적용 및 주의사항 (Edge Cases)

### 2.1 실무형 server 블록 전체 예시

```nginx
# /etc/nginx/conf.d/order-api.conf
upstream order_api {
    least_conn;
    server 10.0.1.11:8080 max_fails=3 fail_timeout=10s;
    server 10.0.1.12:8080 max_fails=3 fail_timeout=10s;
    keepalive 64;
}

map $http_upgrade $connection_upgrade {   # WebSocket일 때만 Connection: upgrade
    default upgrade;
    ''      '';
}

server {
    listen 80;
    server_name api.example.com;
    return 301 https://$host$request_uri;   # HTTP → HTTPS
}

server {
    listen 443 ssl;
    http2 on;
    server_name api.example.com;

    ssl_certificate     /etc/letsencrypt/live/api.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.example.com/privkey.pem;
    ssl_protocols       TLSv1.2 TLSv1.3;
    ssl_session_cache   shared:SSL:10m;

    client_max_body_size 10m;               # 업로드 API가 있으면 필수(기본 1m)
    client_body_timeout  15s;
    client_header_timeout 10s;
    server_tokens off;

    gzip on;
    gzip_min_length 1024;
    gzip_types application/json application/javascript text/css text/plain;

    access_log /var/log/nginx/order-api.access.log main;
    error_log  /var/log/nginx/order-api.error.log warn;

    location ^~ /api/ {
        proxy_pass http://order_api;
        proxy_http_version 1.1;
        proxy_set_header Connection        $connection_upgrade;
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_connect_timeout 2s;
        proxy_send_timeout    30s;
        proxy_read_timeout    30s;
        proxy_next_upstream   error timeout http_502 http_503;
        proxy_next_upstream_tries 2;

        proxy_buffering on;                 # 기본값. SSE는 off
        proxy_buffers 8 16k;
        proxy_busy_buffers_size 32k;
    }

    location = /health { return 200 "ok\n"; access_log off; }
    location / { return 404; }
}
```

- **`proxy_buffers` / `proxy_busy_buffers_size`** 는 큰 응답(수 MB JSON)에서 디스크 임시 파일(`proxy_temp_file_write_size`)로 흘러가며 지연을 만듭니다. 응답 크기가 크면 버퍼를 키우거나, 클라이언트가 느릴 때는 `proxy_max_temp_file_size 0`(디스크 사용 금지, 클라이언트 속도에 맞춰 백엔드가 느려짐) 중 하나를 의식적으로 고릅니다.
- **`access_log`용 `log_format`에 타이밍을 넣는 것이 운영의 시작입니다.**

```nginx
log_format main '$remote_addr - [$time_local] "$request" $status $body_bytes_sent '
                'rt=$request_time uct=$upstream_connect_time urt=$upstream_response_time '
                'ua=$upstream_addr us=$upstream_status';
```

### 2.2 CORS와 preflight — `add_header` 상속 함정

- **CORS는 가급적 백엔드에서 처리합니다.** Nginx에서 붙이면 예외 경로·인증 경로마다 헤더가 빠져 디버깅이 어려워집니다. 그래도 앞단에서 처리해야 한다면 아래를 지킵니다.

```nginx
location ^~ /api/ {
    if ($request_method = OPTIONS) {          # preflight는 백엔드로 보내지 않고 즉답
        add_header Access-Control-Allow-Origin  $http_origin always;
        add_header Access-Control-Allow-Methods "GET,POST,PUT,PATCH,DELETE,OPTIONS" always;
        add_header Access-Control-Allow-Headers "Authorization,Content-Type,Idempotency-Key" always;
        add_header Access-Control-Max-Age       600 always;
        add_header Vary Origin always;
        return 204;
    }
    add_header Access-Control-Allow-Origin $http_origin always;
    add_header Vary Origin always;
    proxy_pass http://order_api;
}
```

- **`add_header ... always;`가 없으면 4xx/5xx 응답에는 헤더가 붙지 않습니다.** 그래서 "로컬에서는 되는데 에러 상황에서 CORS 오류로 보인다"는 증상이 나옵니다.
- **상위 블록의 `add_header`는 하위 블록에 `add_header`가 하나라도 있으면 전부 무시됩니다.** `location`에 CORS 헤더를 쓰면서 `http`에 있던 보안 헤더가 사라지는 사고가 이 때문입니다. 최근 버전에는 상속 방식을 바꾸는 `add_header_inherit` 지시어가 추가됐지만, 구버전과 섞여 도는 환경이 많으므로 실무에서는 **필요한 헤더를 각 블록에 완전히 나열**하거나 `include`로 묶는 편이 안전합니다.
- `Access-Control-Allow-Origin: *`와 `Allow-Credentials: true`는 **동시에 쓸 수 없습니다**(브라우저가 거부). 쿠키 기반이면 `$http_origin`을 검증 로직으로 화이트리스트에 걸러 반환해야 하고, 이 검증을 Nginx `map`으로 하는 것은 권장되지 않습니다(오리진 위조 방어는 백엔드 책임).

### 2.3 WebSocket·SSE — 프록시가 스트리밍을 깨는 지점

```nginx
location ^~ /ws/ {
    proxy_pass http://order_api;
    proxy_http_version 1.1;
    proxy_set_header Upgrade    $http_upgrade;
    proxy_set_header Connection $connection_upgrade;   # 2.1의 map
    proxy_read_timeout 3600s;                          # 유휴 시 60초에 끊기는 것 방지
    proxy_buffering off;
}

location ^~ /api/stream/ {
    proxy_pass http://order_api;
    proxy_http_version 1.1;
    proxy_set_header Connection "";
    proxy_buffering off;        # ★ SSE는 버퍼링을 끄지 않으면 이벤트가 뭉쳐서 온다
    proxy_cache off;
    proxy_read_timeout 1h;
    chunked_transfer_encoding on;
}
```

- **`Connection: upgrade`를 상시로 보내면** 일반 HTTP 요청의 keepalive가 깨집니다. 그래서 `map`으로 WebSocket일 때만 upgrade를 넣는 패턴을 씁니다.
- **SSE에서 `proxy_buffering on`(기본)이면** Nginx가 응답을 모았다가 보내 이벤트가 수 초씩 늦게 도착합니다. "로컬은 실시간인데 배포하면 안 된다"의 대표 원인입니다.
- WebSocket은 **유휴 연결**이 기본 60초에 끊깁니다(`proxy_read_timeout`). 앱에서 주기 ping을 보내거나 타임아웃을 늘립니다.

### 2.4 컨테이너·동적 환경 — upstream IP가 시작 시점에 고정되는 문제

- Nginx는 **`upstream`의 `server` 주소를 설정 로드 시점에 DNS로 한 번 해석**합니다. Docker Compose에서 `server api:8080`으로 쓰면 **nginx 컨테이너가 뜬 순간의 api 컨테이너 IP 하나**만 기억합니다. `docker compose up --scale api=3`이나 재배포로 IP가 바뀌면 Nginx는 죽은 IP로 계속 보내 502를 냅니다.
- **해결 1: 변수로 감싸 런타임 해석 + `resolver` 지정.**

```nginx
server {
    resolver 127.0.0.11 valid=10s ipv6=off;   # Docker 내장 DNS
    set $upstream_api http://api:8080;
    location ^~ /api/ { proxy_pass $upstream_api; }
}
```

  - 변수를 쓰면 **매 요청마다 resolver로 조회**하고 TTL(`valid`)을 따릅니다. 대신 `upstream` 블록의 `least_conn`·`keepalive`·`max_fails` 같은 기능을 **쓸 수 없습니다**(부하 분산은 DNS 라운드로빈/서비스 디스커버리에 맡깁니다). Kubernetes에서는 Service 이름을 쓰면 kube-proxy가 알아서 분산하므로 이 방식이 자연스럽습니다.
- **해결 2**: `nginx -s reload`를 배포 파이프라인에 넣어 설정을 다시 읽게 한다(무중단이지만 배포 타이밍 의존).
- **해결 3**: 앞단을 클라우드 LB/Ingress에 맡기고 Nginx는 정적·리다이렉트만 담당.
- Kubernetes Ingress(Nginx Ingress Controller)는 이 문제를 **엔드포인트 watch 기반 동적 upstream**으로 해결합니다. 직접 만든 `upstream` 블록을 ConfigMap으로 흉내 내면 스케일 이벤트에서 같은 문제가 재현됩니다.

### 2.5 `proxy_cache` — 캐시는 "언제 쓰면 안 되는지"가 핵심

```nginx
# http 블록
proxy_cache_path /var/cache/nginx/api levels=1:2 keys_zone=api_cache:20m
                 max_size=1g inactive=10m use_temp_path=off;

location ^~ /api/catalog/ {           # 비인증·읽기 전용 경로에만
    proxy_cache            api_cache;
    proxy_cache_key        "$scheme$request_method$host$request_uri";
    proxy_cache_valid      200 10m;
    proxy_cache_valid      404 1m;
    proxy_cache_lock       on;        # 동시 미스 시 업스트림 1회만 호출(stampede 방지)
    proxy_cache_use_stale  error timeout updating http_502 http_503 http_504;
    add_header X-Cache-Status $upstream_cache_status always;
    proxy_pass http://order_api;
}
```

- **인증이 필요한 응답을 캐시하면 다른 사용자의 데이터가 노출됩니다.** `Set-Cookie`가 있는 응답은 기본적으로 캐시되지 않지만, 헤더 누락·프록시 체인에서의 재구성으로 사고가 납니다. 원칙은 **"공용 데이터 + GET + 쿼리스트링 포함 키"** 이고, 민감 경로는 `proxy_cache off`를 명시합니다.
- `X-Cache-Status`(MISS/HIT/EXPIRED/STALE/UPDATING/BYPASS)를 응답 헤더에 노출하면 캐시 동작을 바로 확인할 수 있습니다. 운영에서는 헤더 노출을 끄고 로그에 남기는 편이 낫습니다.
- `proxy_cache_lock on`은 11-10 노트의 **Cache Stampede** 방어와 같은 원리입니다(동시 미스 시 하나만 업스트림으로).

### 2.6 함정 체크리스트

| 증상 | 원인 후보 | 확인 |
| --- | --- | --- |
| `/api/xxx` 404, 백엔드는 정상 | `proxy_pass` URI 치환으로 prefix가 사라짐 | `error_log`의 업스트림 요청 경로, `curl -v` |
| 정규식 location이 의도와 다르게 잡힘 | prefix가 정규식에 밀림 | `^~` 추가, `nginx -T`로 최종 설정 확인 |
| OAuth 후 `http://`로 리다이렉트 | `X-Forwarded-Proto` 미전달 또는 Spring `forward-headers-strategy` 미설정 | `curl -H 'X-Forwarded-Proto: https'`로 재현 |
| 모든 사용자가 같은 IP로 로그에 찍힘 | `real_ip` 미설정 | `set_real_ip_from`, `real_ip_header` |
| 한 명이 rate limit 걸리면 전체 503 | `$binary_remote_addr`가 프록시 IP | `real_ip` 설정, `limit_req_status 429` |
| 배포 직후 502 | keepalive 소켓 재사용 + 업스트림 재기동 | `proxy_next_upstream`, 재시도, `keepalive_timeout` |
| 특정 API만 504 | `proxy_read_timeout` < 백엔드 처리 시간 | `$upstream_response_time` 로그 |
| 스케일 아웃 후 502 | upstream DNS 캐시 | `resolver` + 변수 proxy_pass |
| 파일 업로드 413 | `client_max_body_size` 기본 1m | 서버·location 양쪽 확인 |
| CORS 에러가 4xx에서만 발생 | `add_header ... always` 누락 | 응답 헤더 직접 확인 |
| SSE가 몇 초씩 늦게 도착 | `proxy_buffering` on | 해당 location에서 off |
| 설정 반영이 안 됨 | `include` 순서·server 블록 우선순위 | `nginx -T`로 실제 병합 결과 확인 |

- **`nginx -t`는 문법만 봅니다.** "설정이 의도대로 병합됐는지"는 `nginx -T`(덤프)로 확인해야 합니다. `include`가 여러 파일에 흩어져 있으면 같은 지시어가 나중 파일에서 덮어써지는 일이 흔합니다.

### 2.7 검증 절차 — "됐다"를 어떻게 확인하나

```bash
# 1) 문법 + 병합된 최종 설정
nginx -t && nginx -T | less

# 2) Host 헤더를 지정해 라우팅 확인 (DNS 없이)
curl -sv --resolve api.example.com:443:127.0.0.1 https://api.example.com/api/health

# 3) 업스트림이 실제로 여러 대에 분산되는지 (keepalive가 있으면 연결이 재사용됨)
for i in $(seq 1 20); do curl -s -o /dev/null -w "%{http_code} " https://api.example.com/api/whoami; done; echo

# 4) rate limit 동작 (의도적으로 초과)
for i in $(seq 1 30); do curl -s -o /dev/null -w "%{http_code}\n" https://api.example.com/api/auth/login -X POST; done | sort | uniq -c
# 기대: 200/401이 일부, 초과분은 429

# 5) 상태 코드·타이밍 집계 (배포 중 반복 호출)
for i in $(seq 1 200); do
  curl -s -o /dev/null -w "%{http_code} %{time_total}\n" https://api.example.com/api/health; sleep 0.2
done | awk '{c[$1]++; t+=$2} END {for (k in c) print k, c[k]; print "avg", t/NR}'

# 6) 부하 테스트로 프록시 자체 병목 확인 (hey/ab)
hey -z 30s -c 200 https://api.example.com/api/health
```

- **`$request_time` vs `$upstream_response_time` 비교가 진단의 핵심**입니다. `request_time ≈ upstream_response_time`이면 병목이 백엔드, `request_time`만 크면 **클라이언트가 느리거나 프록시 버퍼·압축에서 시간이 쓰인 것**입니다.
- 로컬 Docker Compose로 재현하는 것이 가장 값쌉니다. `nginx` + 스프링 2대(`--scale api=2`)를 띄우고 `proxy_pass` 슬래시 유무, `keepalive` 유무, `proxy_buffering` 유무를 바꿔가며 **`docker stats`의 CPU와 `curl` 타이밍 변화**를 기록하면 포트폴리오 근거가 됩니다.

### 2.8 대안 비교 — 무엇을 앞단에 둘 것인가

| 제품 | 강점 | 약점 | 선택 기준 |
| --- | --- | --- | --- |
| **Nginx** | 정적·TLS·압축·캐시·rate limit이 한 몸, 압도적 레퍼런스 | 능동 헬스체크·동적 설정이 약함(OSS) | 웹/API 앞단의 기본값 |
| **HAProxy** | L4/L7 로드밸런싱·능동 헬스체크·통계가 강력 | 정적 파일·캐시 기능 없음 | 순수 LB, 다수 백엔드 |
| **Envoy** | L7 정교한 라우팅·재시도·서킷브레이커, xDS 동적 설정 | 설정·운영 복잡도 | 서비스 메시(Istio) |
| **AWS ALB** | 관리형, TLS·헬스체크·오토스케일 연동 | 비용, 세밀한 튜닝 제한 | AWS 관리형 인프라 |

- **"Nginx + ALB"를 같이 쓰는 구성**도 흔합니다(ALB가 TLS·헬스체크, Nginx가 경로 라우팅·캐시). 이때 `X-Forwarded-For`가 두 번 붙으므로 `real_ip`의 신뢰 대역과 `real_ip_recursive` 설정이 더 중요해집니다.

---

## 3. 기술 면접 / 실전 예상 질문 & 답변 팁

- **Q. 리버스 프록시와 포워드 프록시의 차이는 무엇인가요?**
  - **A.** "포워드 프록시는 클라이언트를 대신해 외부로 나가는 프록시이고, 리버스 프록시는 서버를 대신해 외부 요청을 받는 프록시입니다. 리버스 프록시는 클라이언트 입장에서 서버처럼 보이고, 실제 백엔드의 위치·개수·기술을 숨깁니다. 실무에서는 TLS 종료, 부하 분산, 정적 파일 서빙, rate limit, 느린 클라이언트로부터 백엔드 보호를 한 곳에서 처리하려고 둡니다."

- **Q. `location /api/`와 `location ~ \.json$`가 있을 때 `/api/a.json`은 어디로 가나요?**
  - **A.** "정규식 location이 이깁니다. prefix 매칭은 '가장 긴 것'을 고르지만, `^~`가 붙지 않았다면 그 뒤에 정규식을 순서대로 검사해 하나라도 맞으면 정규식이 선택됩니다. API 경로를 확실히 고정하려면 `location ^~ /api/`처럼 `^~`를 붙여 정규식 검사를 생략시켜야 합니다. `=`는 완전 일치로 최우선입니다."

- **Q. `proxy_pass http://backend`와 `proxy_pass http://backend/`의 차이는?**
  - **A.** "URI 부분이 없으면 원본 요청 URI가 그대로 전달되고, URI가 있으면 매칭된 location의 prefix가 그 URI로 치환됩니다. `location /api/`에 `proxy_pass http://backend/`를 쓰면 `/api/orders`가 `/orders`로 바뀝니다. 이 차이 때문에 백엔드의 컨텍스트 경로와 리다이렉트 Location 헤더가 어긋날 수 있어, 실무에서는 의도적으로 하나를 고르고 `proxy_redirect`나 컨텍스트 경로로 보정합니다."

- **Q. Nginx가 적은 프로세스로 많은 동시 연결을 처리하는 원리는?**
  - **A.** "worker 프로세스마다 단일 스레드 이벤트 루프(리눅스에서는 epoll)를 돌리며, 연결마다 스레드를 만들지 않고 소켓 상태만 관리합니다. 정적 파일은 sendfile로 커널에 넘기고, 업스트림 통신은 비동기로 처리합니다. 그래서 연결 수가 늘어도 컨텍스트 스위칭 비용이 거의 없습니다. 전제는 '이벤트 루프를 오래 블로킹하지 않는다'이고, 그래서 worker에 무거운 로직을 넣지 않습니다."

- **Q. 업스트림 keepalive를 켰는데 효과가 없습니다. 무엇을 확인해야 하나요?**
  - **A.** "`upstream`의 `keepalive` 지시어만으로는 부족합니다. HTTP/1.0이 기본이고 클라이언트의 `Connection` 헤더가 그대로 전달되기 때문입니다. `proxy_http_version 1.1`과 `proxy_set_header Connection \"\"`를 함께 설정해야 유휴 연결이 재사용됩니다. 또 WebSocket과 함께 쓸 때는 `map`으로 upgrade일 때만 `Connection: upgrade`를 보내야 일반 요청의 keepalive가 유지됩니다."

- **Q. 502와 504는 각각 언제 발생하나요?**
  - **A.** "502는 업스트림 응답이 유효하지 않을 때입니다. 연결이 거부됐거나, 응답 도중 업스트림이 연결을 닫았거나, 헤더가 깨진 경우입니다. 504는 업스트림이 타임아웃 안에 응답하지 않은 경우로, connect 타임아웃이거나 응답 조각 사이 간격이 `proxy_read_timeout`을 넘은 것입니다. 499는 Nginx가 남기는 '클라이언트가 먼저 끊음' 코드로 서버 오류가 아닙니다. 502가 배포 시점에 몰리면 커넥션 재사용 문제를, 504가 특정 API에 몰리면 백엔드 지연을 먼저 봅니다."

- **Q. `proxy_read_timeout`을 60초에서 300초로 늘리면 배치 API 문제가 해결되나요?**
  - **A.** "일시적으로는 낫지만 근본 해결은 아닙니다. 이 값은 응답 조각 사이의 간격 제한이라, 응답 전체가 길어도 데이터가 계속 흐르면 늘릴 필요가 없습니다. 반대로 늘리면 백엔드가 멈춘 요청을 오래 붙잡아 커넥션·스레드를 낭비합니다. 긴 작업은 비동기 처리(202 + 폴링/웹훅)로 바꾸고, 타임아웃은 클라이언트 > 프록시 > 백엔드 순으로 계단을 두는 것이 맞습니다."

- **Q. Nginx만으로 헬스체크와 무중단 배포가 가능한가요?**
  - **A.** "오픈소스 Nginx는 `max_fails`/`fail_timeout` 기반의 수동적 판정만 합니다. 주기적 능동 헬스체크는 Plus 이상이거나 HAProxy·클라우드 LB가 담당합니다. 무중단 배포는 Nginx만으로는 어렵고, 뒤쪽에서 새 인스턴스를 띄우고 `reload`로 upstream을 바꾸거나, Kubernetes처럼 엔드포인트를 관리하는 계층이 필요합니다. `reload`는 진행 중 요청을 옛 worker가 처리하므로 연결 끊김 없이 설정을 반영합니다."

- **Q. rate limit을 `$binary_remote_addr`로 걸었는데 한 사용자가 제한을 걸면 전체가 막힙니다.**
  - **A.** "프록시 뒤에서 `$remote_addr`가 앞단 프록시 IP로 보이기 때문입니다. `set_real_ip_from`과 `real_ip_header X-Forwarded-For`로 실제 클라이언트 IP를 복원해야 합니다. 또 서버가 여러 대면 제한이 인스턴스별로 따로 적용되므로 전체 합산이 필요하면 Redis 같은 공유 저장소로 옮겨야 합니다. 응답 코드도 503 대신 429로 맞추고, `Retry-After`를 주면 클라이언트가 존중합니다."

- **Q. 컨테이너 환경에서 스케일 아웃 후 502가 납니다.**
  - **A.** "Nginx가 `upstream` 주소를 설정 로드 시점에 한 번만 DNS로 해석하기 때문입니다. 컨테이너가 재생성되며 IP가 바뀌어도 옛 IP로 계속 보냅니다. `resolver`를 지정하고 `set $upstream http://api:8080;`처럼 변수로 감싸 런타임에 해석하게 하거나, 배포 시 `reload`를 걸거나, 앞단을 Ingress·클라우드 LB에 맡깁니다. 변수 방식을 쓰면 upstream 블록의 least_conn·keepalive를 쓸 수 없다는 트레이드오프가 있습니다."

---

## 참고

- Nginx Docs — `ngx_http_proxy_module` (proxy_pass URI 규칙, 타임아웃, 버퍼링): https://nginx.org/en/docs/http/ngx_http_proxy_module.html
- Nginx Docs — `ngx_http_upstream_module` (밸런싱 알고리즘, keepalive, max_fails): https://nginx.org/en/docs/http/ngx_http_upstream_module.html
- Nginx Docs — `ngx_http_core_module` (location 매칭 우선순위): https://nginx.org/en/docs/http/ngx_http_core_module.html#location
- Nginx Docs — `ngx_http_limit_req_module` (누수 버킷, burst/nodelay/delay): https://nginx.org/en/docs/http/ngx_http_limit_req_module.html
- Nginx Docs — `ngx_http_realip_module`: https://nginx.org/en/docs/http/ngx_http_realip_module.html
- Nginx Docs — `ngx_http_ssl_module` (세션 캐시, 프로토콜): https://nginx.org/en/docs/http/ngx_http_ssl_module.html
- Nginx Docs — WebSocket 프록시 가이드: https://nginx.org/en/docs/http/websocket.html
- Spring Boot Reference — `server.forward-headers-strategy` / 프록시 뒤에서 실행: https://docs.spring.io/spring-boot/reference/web/servlet.html#web.servlet.running-behind-a-front-end-proxy-server
- Kubernetes Ingress-NGINX — annotations (`proxy-body-size`, `proxy-next-upstream`): https://kubernetes.github.io/ingress-nginx/user-guide/nginx-configuration/annotations/

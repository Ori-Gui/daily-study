# daily-study

매일 하나씩 개발 지식을 정리하는 저장소입니다. Java·Spring 백엔드를 축으로 CS(운영체제·네트워크), 데이터베이스·SQL, 인프라·DevOps, AI·LLM까지 하루 한 편씩 학습 내용을 남깁니다.

## 구조

```
daily-study/
├── README.md
└── daily-study/
    ├── 2026-11-04-java21-virtual-threads-and-pinning.md
    └── ...
```

학습 노트는 `daily-study/` 폴더 아래 `YYYY-MM-DD-주제.md` 형식으로 쌓입니다. 각 노트는 맨 위에 한 줄 핵심 요약을 두고, 본문에서 원리 → 트레이드오프 → 실무 적용 순으로 정리합니다.

## 목차

모든 목차는 최신순(날짜 내림차순)으로 정렬되어 있습니다.

### 🔥 최근 학습 (최신 7편)

| 날짜 | 분야 | 주제 |
| --- | --- | --- |
| 12.26 | CS | [데이터베이스 정규화 — 함수적 종속성(완전·부분·이행)·1NF→2NF→3NF→BCNF→4NF→5NF와 무손실·종속성 보존 분해, 반정규화: 삽입·갱신·삭제 이상 3종, Armstrong 공리·속성 폐포로 후보키 판별·최소 피복, Heath 정리(R1∩R2가 후보키)·유령 튜플, 3NF는 항상 무손실+종속성 보존·BCNF는 지도(학생,과목,교수)의 교수→과목 예에서 종속성 손실, 다치 종속(사원ID↠자격증/자녀)·조인 종속(공급자·부품·프로젝트) 5NF, MySQL 다중값 인덱스·JSON vs PostgreSQL 배열, OLTP 3NF vs OLAP 스타 스키마·MongoDB 임베딩 16MB](daily-study/2026-12-26-database-normalization-functional-dependency-1nf-bcnf-denormalization.md) |
| 12.25 | 백엔드·DB | [Kafka Exactly-Once Semantics — 멱등 프로듀서·transactional.id 펜싱·Transaction Coordinator 2PC부터 read_committed의 LSO와 aborted-transaction 인덱스, KIP-447(EOS v2) consume-transform-produce와 DB 경계까지: PID+파티션별 시퀀스(최근 5배치)·epoch 펜싱과 zombie 차단, __transaction_state(50파티션·RF 3·min ISR 2)의 PREPARE→마커→COMPLETE 2단계 커밋, transaction.timeout.ms 60s vs transaction.max.timeout.ms 15분, LSO=min(HW, firstUnstableOffset)와 오프셋 공백·hanging transaction, sendOffsetsToTransaction(groupMetadata)와 fatal 예외 3종·InvalidTxnTimeoutException, Spring KafkaTransactionManager·@RetryableTopic 비호환, KIP-890(3.6/4.0 transaction.version=2), DB 경계는 Outbox·멱등 소비](daily-study/2026-12-25-kafka-exactly-once-transactions-lso-consume-transform-produce.md) |
| 12.24 | 인프라·DevOps | [Argo CD GitOps — Application·AppProject·ApplicationSet과 동기화 루프, drift 감지·sync-wave·Argo Rollouts Canary: Sync와 Health의 구분·기본 120초+60초 지터 refresh, ignoreDifferences(HPA replicas·webhook 변이·`100m`→`0.1`)와 RespectIgnoreDifferences, automated sync의 고유 SHA당 1회·실패 시 재시도 없음·prune/selfHeal 기본 false·allowEmpty, phase→wave(2초)→kind→name 순서와 PreSync 마이그레이션 훅, 멀티소스 `$values`·Canary setWeight·AnalysisTemplate](daily-study/2026-12-24-argocd-gitops-application-sync-selfheal-sync-waves-rollouts.md) |
| 12.23 | AI·에이전트 | [추론 모델과 테스트 타임 컴퓨트 — CoT·Self-Consistency·PRM·RLVR(GRPO)부터 thinking budget·effort 제어까지: CoT(PaLM 540B GSM8K 17.9%→56.9%)·zero-shot CoT(10.4%→40.7%)와 self-consistency(56.5%→74.4%, 40표본), Snell 테스트 타임 스케일링(compute-optimal >4×·14× 큰 모델 상회 조건), PRM 78.2% vs ORM 72.4% vs 다수결 69.6%(best-of-1860), RLVR·GRPO(DeepSeek-R1-Zero AIME24 15.6%→77.9%, R1 79.8%), s1 budget forcing(1K 샘플·AIME24 50%→57%)·과잉 사고(2+3에 토큰 1,953%↑), OpenAI reasoning.effort·Anthropic adaptive thinking·Gemini thinking_budget/thinking_level·DeepSeek reasoning_content와 reasoning tokens 과금·max_output_tokens 절단·tool 루프 규칙](daily-study/2026-12-23-reasoning-models-test-time-compute-rlvr-budget-control.md) |
| 12.22 | CS | [통계적 가설검정과 p-value — 1종·2종 오류·검정력, t검정·Welch·대응표본·ANOVA·카이제곱과 다중비교 보정(Bonferroni·Holm·BH FDR): p-value의 정확한 정의(H0가 참일 확률 아님)와 t=2.0·df=24 양측 p=0.0569, Welch t=−1.202(p=0.234)·95% CI, ANOVA F=22.55와 Tukey 사후검정, 2×2 카이제곱 5.714=z²와 Yates 보정, 5%→6% 검출 표본수 8,158명/군·peeking 위양성률 7.5%·SRM 검사](daily-study/2026-12-22-hypothesis-testing-p-value-error-power-ab-test.md) |
| 12.21 | 백엔드·DB | [Rate Limiting — 토큰 버킷·누수 버킷·슬라이딩 윈도우·GCRA와 Redis Lua 분산 레이트 리미터: 고정 윈도우 2배 경계 버스트와 Cloudflare 슬라이딩 카운터(오판율 0.003%·평균 6% 차이), 토큰 버킷 리필 수식과 GCRA TAT 단일 키, `INCR`+`EXPIRE` race·Lua 원자성·해시 태그·관리형 Redis `TIME` 제약, fail-open vs fail-closed와 429·`Retry-After`·Problem Details](daily-study/2026-12-21-rate-limiting-algorithms-redis-lua-distributed-limiter.md) |
| 12.20 | 인프라·DevOps | [Jenkins Pipeline 심화 — Declarative vs Scripted, Jenkinsfile·Agent·Credentials·병렬/조건 실행과 보안: Controller–Agent–Executor–Workspace 실행 모델, Groovy CPS와 `@NonCPS`, `withCredentials` 마스킹·Groovy 보간 함정, `when`·`parallel`·`matrix`·`post`, Shared Library와 멀티브랜치·웹훅](daily-study/2026-12-20-jenkins-pipeline-declarative-scripted-agents-credentials.md) |

### 📅 월별 아카이브

<details>
<summary><b>2026-12 (26편)</b></summary>

| 날짜 | 분야 | 주제 |
| --- | --- | --- |
| 12.26 | CS | [데이터베이스 정규화 — 함수적 종속성(완전·부분·이행)·1NF→2NF→3NF→BCNF→4NF→5NF와 무손실·종속성 보존 분해, 반정규화: 삽입·갱신·삭제 이상 3종, Armstrong 공리·속성 폐포로 후보키 판별·최소 피복, Heath 정리(R1∩R2가 후보키)·유령 튜플, 3NF는 항상 무손실+종속성 보존·BCNF는 지도(학생,과목,교수)의 교수→과목 예에서 종속성 손실, 다치 종속(사원ID↠자격증/자녀)·조인 종속(공급자·부품·프로젝트) 5NF, MySQL 다중값 인덱스·JSON vs PostgreSQL 배열, OLTP 3NF vs OLAP 스타 스키마·MongoDB 임베딩 16MB](daily-study/2026-12-26-database-normalization-functional-dependency-1nf-bcnf-denormalization.md) |
| 12.25 | 백엔드·DB | [Kafka Exactly-Once Semantics — 멱등 프로듀서·transactional.id 펜싱·Transaction Coordinator 2PC부터 read_committed의 LSO와 aborted-transaction 인덱스, KIP-447(EOS v2) consume-transform-produce와 DB 경계까지: PID+파티션별 시퀀스(최근 5배치)·epoch 펜싱과 zombie 차단, __transaction_state(50파티션·RF 3·min ISR 2)의 PREPARE→마커→COMPLETE 2단계 커밋, transaction.timeout.ms 60s vs transaction.max.timeout.ms 15분, LSO=min(HW, firstUnstableOffset)와 오프셋 공백·hanging transaction, sendOffsetsToTransaction(groupMetadata)와 fatal 예외 3종·InvalidTxnTimeoutException, Spring KafkaTransactionManager·@RetryableTopic 비호환, KIP-890(3.6/4.0 transaction.version=2), DB 경계는 Outbox·멱등 소비](daily-study/2026-12-25-kafka-exactly-once-transactions-lso-consume-transform-produce.md) |
| 12.24 | 인프라·DevOps | [Argo CD GitOps — Application·AppProject·ApplicationSet과 동기화 루프, drift 감지·sync-wave·Argo Rollouts Canary: Sync와 Health의 구분·기본 120초+60초 지터 refresh, ignoreDifferences(HPA replicas·webhook 변이·`100m`→`0.1`)와 RespectIgnoreDifferences, automated sync의 고유 SHA당 1회·실패 시 재시도 없음·prune/selfHeal 기본 false·allowEmpty, phase→wave(2초)→kind→name 순서와 PreSync 마이그레이션 훅, 멀티소스 `$values`·Canary setWeight·AnalysisTemplate](daily-study/2026-12-24-argocd-gitops-application-sync-selfheal-sync-waves-rollouts.md) |
| 12.23 | AI·에이전트 | [추론 모델과 테스트 타임 컴퓨트 — CoT·Self-Consistency·PRM·RLVR(GRPO)부터 thinking budget·effort 제어까지: CoT(PaLM 540B GSM8K 17.9%→56.9%)·zero-shot CoT(10.4%→40.7%)와 self-consistency(56.5%→74.4%, 40표본), Snell 테스트 타임 스케일링(compute-optimal >4×·14× 큰 모델 상회 조건), PRM 78.2% vs ORM 72.4% vs 다수결 69.6%(best-of-1860), RLVR·GRPO(DeepSeek-R1-Zero AIME24 15.6%→77.9%, R1 79.8%), s1 budget forcing(1K 샘플·AIME24 50%→57%)·과잉 사고(2+3에 토큰 1,953%↑), OpenAI reasoning.effort·Anthropic adaptive thinking·Gemini thinking_budget/thinking_level·DeepSeek reasoning_content와 reasoning tokens 과금·max_output_tokens 절단·tool 루프 규칙](daily-study/2026-12-23-reasoning-models-test-time-compute-rlvr-budget-control.md) |
| 12.22 | CS | [통계적 가설검정과 p-value — 1종·2종 오류·검정력, t검정·Welch·대응표본·ANOVA·카이제곱과 다중비교 보정(Bonferroni·Holm·BH FDR): p-value의 정확한 정의(H0가 참일 확률 아님)와 t=2.0·df=24 양측 p=0.0569, Welch t=−1.202(p=0.234)·95% CI, ANOVA F=22.55와 Tukey 사후검정, 2×2 카이제곱 5.714=z²와 Yates 보정, 5%→6% 검출 표본수 8,158명/군·peeking 위양성률 7.5%·SRM 검사](daily-study/2026-12-22-hypothesis-testing-p-value-error-power-ab-test.md) |
| 12.21 | 백엔드·DB | [Rate Limiting — 토큰 버킷·누수 버킷·슬라이딩 윈도우·GCRA와 Redis Lua 분산 레이트 리미터: 고정 윈도우 2배 경계 버스트와 Cloudflare 슬라이딩 카운터(오판율 0.003%·평균 6% 차이), 토큰 버킷 리필 수식과 GCRA TAT 단일 키, `INCR`+`EXPIRE` race·Lua 원자성·해시 태그·관리형 Redis `TIME` 제약, fail-open vs fail-closed와 429·`Retry-After`·Problem Details](daily-study/2026-12-21-rate-limiting-algorithms-redis-lua-distributed-limiter.md) |
| 12.20 | 인프라·DevOps | [Jenkins Pipeline 심화 — Declarative vs Scripted, Jenkinsfile·Agent·Credentials·병렬/조건 실행과 보안: Controller–Agent–Executor–Workspace 실행 모델, Groovy CPS와 `@NonCPS`, `withCredentials` 마스킹·Groovy 보간 함정, `when`·`parallel`·`matrix`·`post`, Shared Library와 멀티브랜치·웹훅](daily-study/2026-12-20-jenkins-pipeline-declarative-scripted-agents-credentials.md) |
| 12.19 | AI·에이전트 | [AI 코딩 에이전트 실무 워크플로우 — Claude Code·OpenAI Codex 비교, `CLAUDE.md`/`AGENTS.md` 프로젝트 메모리 설계, Git Worktree 병렬 작업 격리와 테스트 주도 검증(Red→Green)·최소 권한 보안](daily-study/2026-12-19-ai-coding-agents-claude-code-codex-workflow-verification.md) |
| 12.18 | CS | [컴퓨터 구조 — CPU 파이프라이닝·3대 해저드·분기 예측·인터럽트와 DMA: 5단계 파이프라인(IF~WB)과 Throughput, 구조(I/D 캐시 분리)·데이터(RAW·포워딩·Load-Use 1사이클 버블·OoO)·제어(2-bit·TAGE 분기 예측·투기적 실행 Flush), 하드웨어 인터럽트 vs 트랩(IDT·Top/Bottom-half), DMA(Cycle Stealing·Zero-Copy `sendfile`)와 NAPI](daily-study/2026-12-18-cpu-pipelining-hazards-branch-prediction-interrupt-dma.md) |
| 12.17 | 백엔드·DB | [Spring Batch — Chunk 지향 처리·트랜잭션 경계·재시도/스킵·재시작과 멱등성: JobInstance·JobExecution·ExecutionContext(BATCH_* 메타 테이블), chunk 단위 커밋 롤백과 ItemStream 재시작, retryLimit 의미(5.x 총 시도 vs 6.0 재시도 횟수)·SkipListener·ShedLock 중복 실행 방지](daily-study/2026-12-17-spring-batch-chunk-oriented-processing-retry-skip-restart.md) |
| 12.16 | 인프라·DevOps | [Terraform 기초와 상태(State) 관리 — 선언형 IaC·plan/apply·count/for_each·모듈·S3 원격 백엔드와 네이티브 잠금: state가 필요한 이유와 민감값 평문 저장(`sensitive`는 CLI만 가림, 1.10 ephemeral·1.11 write-only·RDS 관리형 비밀번호), plan 파일과 drift·import·moved·removed, count 중간 삭제 재생성 함정, DynamoDB 잠금 deprecated와 `<key>.tflock`(If-None-Match), CI에서 plan 저장 후 apply](daily-study/2026-12-16-terraform-iac-state-plan-modules-s3-backend.md) |
| 12.15 | AI·에이전트 | [LLM 에이전트 컨텍스트 엔지니어링 — 컨텍스트 예산·압축(Compaction)·서브에이전트 격리·프리픽스 캐시 적중률: attention n²와 context rot(LongMemEval 113k vs 300토큰)·lost-in-the-middle U자 곡선, 5분 쓰기 1.25×·읽기 0.05~0.1× 손익분기, tool result clearing의 캐시 무효화, 턴 누적 n²/2 비용($2.58→$0.54)](daily-study/2026-12-15-context-engineering-token-budget-compaction-prefix-cache.md) |
| 12.14 | 백엔드·DB | [MySQL 옵티마이저와 실행 계획(EXPLAIN) — 비용 기반 선택·통계·조인 알고리즘(NL·해시)·filesort: `type`·`key_len`·`rows`×`filtered` 읽는 순서, `eq_range_index_dive_limit` 200과 `range_optimizer_max_mem_size` 8MiB(경고 3170), 8.0.20 해시 조인의 빌드/프로브와 `join_buffer_size` 스필, 히스토그램·`ANALYZE TABLE`, `prefer_ordering_index` 함정](daily-study/2026-12-14-mysql-optimizer-explain-plan-and-join-algorithms.md) |
| 12.13 | 인프라·DevOps | [GitHub Actions CI/CD 파이프라인 — 잡 격리 실행 모델과 캐시·아티팩트의 역할 분담, `permissions` 최소 권한(`GITHUB_TOKEN` 기본 read), OIDC 무키 배포(`id-token: write`·`sub` 조건), `pull_request_target` pwn request(2026-06 checkout v7 기본 차단)와 `run:` 스크립트 인젝션, GHCR 403·캐시 스코프 함정](daily-study/2026-12-13-github-actions-cicd-pipeline-cache-artifact-oidc-security.md) |
| 12.12 | CS | [웹 애플리케이션 보안 — OWASP Top 10:2025와 SQL Injection·XSS·CSRF·SSRF: 파서·해석기 경계로 보는 인젝션 원리, PreparedStatement가 막는 것과 ORDER BY 화이트리스트가 필요한 이유, 문맥별 출력 인코딩과 CSP, SameSite Lax+POST 2분 예외, SSRF 리다이렉트·DNS rebinding 우회와 IMDSv2, IDOR 소유자 검사](daily-study/2026-12-12-web-application-security-owasp-top10-xss-csrf-ssrf-sqli.md) |
| 12.11 | 백엔드·DB | [Spring MVC 요청 처리 파이프라인 — Filter·Interceptor·AOP·ArgumentResolver 실행 순서: 필터 순서(인코딩 MIN_VALUE·Security -100·`RequestContext -105`)와 요청 래퍼 규약(≤0), `postHandle` 스킵·`afterCompletion` ex=null, `@Valid` 예외 2종, 비동기 재디스패치와 MDC 유실](daily-study/2026-12-11-spring-mvc-request-pipeline-filter-interceptor-aop-order.md) |
| 12.10 | AI·에이전트 | [로컬·오픈웨이트 LLM 서빙과 경량화 — GGUF/GPTQ/AWQ 양자화 선택 기준, vLLM PagedAttention·연속 배칭, KV 캐시 128KiB/토큰 계산, Ollama vs vLLM, Spring Boot 연동 함정](daily-study/2026-12-10-local-llm-serving-and-quantization.md) |
| 12.09 | CS | [대칭키·비대칭키 암호와 전자서명·PKI — 하이브리드 암호화가 필요한 이유: AES 운용 모드와 IV·Nonce 재사용, RSA/ECDSA 키 길이 환산과 패딩, 인증서 체인 검증, 자바 구현 함정](daily-study/2026-12-09-symmetric-asymmetric-encryption-signature-pki.md) |
| 12.08 | 인프라·DevOps | [AWS VPC 네트워크 설계 — "퍼블릭 서브넷"은 속성이 아니라 라우팅 결과: IGW·NAT·게이트웨이 엔드포인트 경로 설계, 보안 그룹(상태 저장) vs NACL(무상태) 판정 순서, ALB·RDS 배치와 NAT·AZ 간 전송 비용 함정](daily-study/2026-12-08-aws-vpc-subnet-design-security-groups-vs-nacl.md) |
| 12.07 | 백엔드·DB | [최단경로 알고리즘 3종 — 다익스트라·벨만-포드·플로이드-워셜: 음수 간선에서 갈리는 이유, 우선순위 큐 지연 삭제, INF 오버플로와 경로 복원](daily-study/2026-12-07-shortest-path-dijkstra-bellman-ford-floyd-warshall.md) |
| 12.06 | AI·에이전트 | [LLM·RAG 평가 파이프라인 — LLM-as-a-Judge의 신뢰 조건(위치·장황함·자기선호 편향과 Cohen's κ), RAGAS 지표(faithfulness·context precision/recall) 분해와 CI 회귀 게이트](daily-study/2026-12-06-llm-rag-evaluation-and-llm-as-a-judge.md) |
| 12.05 | CS | [캐시 일관성과 자바 메모리 모델 — MESI 상태 전이·스토어 버퍼 재배치부터 volatile/happens-before 안전 출판, false sharing과 @Contended·LongAdder까지](daily-study/2026-12-05-cache-coherence-mesi-and-java-memory-model.md) |
| 12.04 | 인프라·DevOps | [Nginx 리버스 프록시와 업스트림 로드밸런싱 — proxy_pass URI 규칙·location 매칭·upstream keepalive부터 SSL 종료와 X-Forwarded-*, limit_req 누수 버킷, 502/504를 만드는 타임아웃·DNS 캐시 함정까지](daily-study/2026-12-04-nginx-reverse-proxy-and-upstream-load-balancing.md) |
| 12.03 | 백엔드·DB | [깊은 페이지네이션 — OFFSET의 선형 비용과 커서(Keyset) 설계: MySQL 실행 계획·복합 인덱스 정합·정렬 키 중복과 동시 삽입 대비](daily-study/2026-12-03-deep-pagination-offset-vs-keyset-cursor.md) |
| 12.02 | AI·에이전트 | [LLM 구조화 출력과 Function Calling — 문법 제약 디코딩의 원리, 스키마 부분집합 함정, 도구 호출 루프 설계와 프롬프트 캐싱](daily-study/2026-12-02-llm-structured-outputs-and-function-calling.md) |
| 12.01 | CS | [교착상태(Deadlock) — 4대 필요조건·자원 할당 그래프·은행원 알고리즘 안전 순서 계산과 InnoDB 1213·JVM 교착 재시도 설계](daily-study/2026-12-01-deadlock-four-conditions-bankers-algorithm.md) |

</details>

<details>
<summary><b>2026-11 (27편)</b></summary>

| 날짜 | 분야 | 주제 |
| --- | --- | --- |
| 11.30 | 인프라·DevOps | [관측성(Observability) 3축과 OpenTelemetry — Prometheus pull 모델·PromQL 함정부터 Spring Boot Micrometer 계측, W3C traceparent 전파, SLI/SLO 기반 알림 설계](daily-study/2026-11-30-observability-prometheus-micrometer-opentelemetry.md) |
| 11.29 | 백엔드·DB | [HikariCP 커넥션 풀 — 풀 사이징 공식과 커넥션 고갈 진단, 트랜잭션 경계·maxLifetime·MySQL wait_timeout 정합](daily-study/2026-11-29-hikaricp-connection-pool-sizing-and-exhaustion.md) |
| 11.28 | AI·에이전트 | [AI 에이전트 오케스트레이션 — ReAct vs Plan-and-Execute, LangGraph 상태 그래프·Checkpointer·interrupt, Supervisor/Handoff 멀티 에이전트와 컨텍스트 격리·비용 설계](daily-study/2026-11-28-agent-orchestration-react-langgraph-supervisor.md) |
| 11.27 | CS | [가상 메모리와 페이지 교체 알고리즘 — OPT·FIFO·LRU·Clock 비교와 Belady의 이상현상·스래싱·워킹셋, Redis·InnoDB LRU 실무](daily-study/2026-11-27-virtual-memory-and-page-replacement-algorithms.md) |
| 11.26 | 인프라·DevOps | [Kubernetes 무중단 배포와 프로브 — Deployment 롤링 업데이트·Service/Ingress 트래픽 경로부터 Readiness/Liveness/Startup Probe·preStop·Graceful Shutdown까지](daily-study/2026-11-26-kubernetes-zero-downtime-rollout-and-probes.md) |
| 11.25 | 백엔드·DB | [분산 트랜잭션 — 2PC·Saga·Transactional Outbox: 이중 쓰기 문제부터 보상 트랜잭션·발행 원자성·멱등 소비까지](daily-study/2026-11-25-distributed-transactions-saga-and-outbox-pattern.md) |
| 11.24 | CS | [TLS 1.3 핸드셰이크와 QUIC·HTTP/3 — 1-RTT 키 스케줄·0-RTT 재전송 위험부터 Nginx·CloudFront 구성까지](daily-study/2026-11-24-tls13-handshake-and-quic-http3.md) |
| 11.23 | AI·에이전트 | [프롬프트 인젝션과 LLM 가드레일 — Lethal Trifecta·Agents Rule of Two·CaMeL과 백엔드 방어 설계](daily-study/2026-11-23-prompt-injection-and-llm-guardrails.md) |
| 11.22 | CS | [CPU 스케줄링 — FCFS·SJF·SRTF·RR·MLFQ와 평균 대기시간 계산, Linux CFS·EEVDF](daily-study/2026-11-22-cpu-scheduling-algorithms-and-linux-cfs.md) |
| 11.21 | 백엔드·DB | [Spring Boot 테스트 전략 — 슬라이스·Testcontainers·@Transactional 함정](daily-study/2026-11-21-spring-boot-test-strategy-and-testcontainers.md) |
| 11.20 | 인프라·DevOps | [Docker 컨테이너 격리 원리와 멀티스테이지 빌드](daily-study/2026-11-20-docker-container-isolation-and-multistage-build.md) |
| 11.19 | 백엔드·DB | [REST API 설계와 멱등성 — Idempotency-Key와 재시도 방어](daily-study/2026-11-19-rest-api-idempotency-and-retry-safety.md) |
| 11.18 | 백엔드·DB | [JVM 메모리 구조와 GC — G1·ZGC, 컨테이너 메모리 산정](daily-study/2026-11-18-jvm-memory-layout-and-gc-g1-zgc.md) |
| 11.17 | AI·에이전트 | [MCP(Model Context Protocol) 구조와 Spring AI 2.0 도구 서버](daily-study/2026-11-17-mcp-model-context-protocol-and-spring-ai-server.md) |
| 11.16 | 인프라·DevOps | [Kafka 메시징과 Consumer Group — 파티셔닝·오프셋·멱등 소비·DLQ](daily-study/2026-11-16-kafka-messaging-and-consumer-groups.md) |
| 11.15 | CS | [Blocking/Non-Blocking vs Sync/Async I/O 모델 (NIO·Netty·WebFlux)](daily-study/2026-11-15-blocking-nonblocking-sync-async-io-models.md) |
| 11.14 | AI·에이전트 | [RAG 아키텍처와 Hybrid Search·Reranking](daily-study/2026-11-14-rag-architecture-and-hybrid-search.md) |
| 11.13 | 백엔드·DB | [SQL 윈도우 함수와 그룹별 집계·순위 최적화](daily-study/2026-11-13-sql-window-functions-and-group-ranking-optimization.md) |
| 11.12 | 백엔드·DB | [Spring AOP 동작 원리와 프록시 (CGLIB vs JDK Dynamic Proxy)](daily-study/2026-11-12-spring-aop-and-proxy-mechanisms.md) |
| 11.11 | 백엔드·DB | [JWT 인증 보안과 Refresh Token Rotation·Redis 무효화](daily-study/2026-11-11-jwt-authentication-and-refresh-token-rotation.md) |
| 11.10 | 백엔드·DB | [Redis 자료구조 활용(ZSET 랭킹)과 캐싱 전략 — Cache Stampede 방어](daily-study/2026-11-10-redis-data-structures-and-caching-strategies.md) |
| 11.09 | 백엔드·DB | [MySQL InnoDB MVCC와 트랜잭션 격리 수준](daily-study/2026-11-09-mysql-innodb-mvcc-and-transaction-isolation-levels.md) |
| 11.08 | 백엔드·DB | [Spring @Transactional 동작 원리와 전파 속성·자가 호출 한계](daily-study/2026-11-08-spring-transactional-aop-propagation-and-self-invocation.md) |
| 11.07 | 백엔드·DB | [MySQL InnoDB B+Tree 인덱스와 커버링 인덱스](daily-study/2026-11-07-mysql-innodb-b-plus-tree-and-covering-index.md) |
| 11.06 | 백엔드·DB | [분산 환경 동시성 제어: 낙관적 락 vs 비관적 락 vs Redisson 분산락](daily-study/2026-11-06-concurrency-control-locks-and-redisson.md) |
| 11.05 | 백엔드·DB | [JPA N+1 문제와 컬렉션 페이징 최적화 (Fetch Join·@EntityGraph·batch size)](daily-study/2026-11-05-jpa-n-plus-one-and-collection-paging.md) |
| 11.04 | 백엔드·DB | [Java 21 가상 스레드와 Carrier Thread 피닝](daily-study/2026-11-04-java21-virtual-threads-and-pinning.md) |

</details>

### 🗂️ 분야별 목차

<details>
<summary><b>백엔드·DB (22편)</b></summary>

| 날짜 | 주제 |
| --- | --- |
| 26.12.25 | [Kafka Exactly-Once Semantics — 멱등 프로듀서·transactional.id 펜싱·Transaction Coordinator 2PC부터 read_committed의 LSO와 aborted-transaction 인덱스, KIP-447(EOS v2) consume-transform-produce와 DB 경계까지: PID+파티션별 시퀀스(최근 5배치)·epoch 펜싱과 zombie 차단, __transaction_state(50파티션·RF 3·min ISR 2)의 PREPARE→마커→COMPLETE 2단계 커밋, transaction.timeout.ms 60s vs transaction.max.timeout.ms 15분, LSO=min(HW, firstUnstableOffset)와 오프셋 공백·hanging transaction, sendOffsetsToTransaction(groupMetadata)와 fatal 예외 3종·InvalidTxnTimeoutException, Spring KafkaTransactionManager·@RetryableTopic 비호환, KIP-890(3.6/4.0 transaction.version=2), DB 경계는 Outbox·멱등 소비](daily-study/2026-12-25-kafka-exactly-once-transactions-lso-consume-transform-produce.md) |
| 26.12.21 | [Rate Limiting — 토큰 버킷·누수 버킷·슬라이딩 윈도우·GCRA와 Redis Lua 분산 레이트 리미터: 고정 윈도우 2배 경계 버스트와 Cloudflare 슬라이딩 카운터(오판율 0.003%·평균 6% 차이), 토큰 버킷 리필 수식과 GCRA TAT 단일 키, `INCR`+`EXPIRE` race·Lua 원자성·해시 태그·관리형 Redis `TIME` 제약, fail-open vs fail-closed와 429·`Retry-After`·Problem Details](daily-study/2026-12-21-rate-limiting-algorithms-redis-lua-distributed-limiter.md) |
| 26.12.17 | [Spring Batch — Chunk 지향 처리·트랜잭션 경계·재시도/스킵·재시작과 멱등성: JobInstance·JobExecution·ExecutionContext(BATCH_* 메타 테이블), chunk 단위 커밋 롤백과 ItemStream 재시작, retryLimit 의미(5.x 총 시도 vs 6.0 재시도 횟수)·SkipListener·ShedLock 중복 실행 방지](daily-study/2026-12-17-spring-batch-chunk-oriented-processing-retry-skip-restart.md) |
| 26.12.14 | [MySQL 옵티마이저와 실행 계획(EXPLAIN) — 비용 기반 선택·통계·조인 알고리즘(NL·해시)·filesort: `type`·`key_len`·`rows`×`filtered` 읽는 순서, `eq_range_index_dive_limit` 200과 `range_optimizer_max_mem_size` 8MiB(경고 3170), 8.0.20 해시 조인의 빌드/프로브와 `join_buffer_size` 스필, 히스토그램·`ANALYZE TABLE`, `prefer_ordering_index` 함정](daily-study/2026-12-14-mysql-optimizer-explain-plan-and-join-algorithms.md) |
| 26.12.11 | [Spring MVC 요청 처리 파이프라인 — Filter·Interceptor·AOP·ArgumentResolver 실행 순서: 필터 순서(인코딩 MIN_VALUE·Security -100·`RequestContext -105`)와 요청 래퍼 규약(≤0), `postHandle` 스킵·`afterCompletion` ex=null, `@Valid` 예외 2종, 비동기 재디스패치와 MDC 유실](daily-study/2026-12-11-spring-mvc-request-pipeline-filter-interceptor-aop-order.md) |
| 26.12.07 | [최단경로 알고리즘 3종 — 다익스트라·벨만-포드·플로이드-워셜: 음수 간선에서 갈리는 이유, 우선순위 큐 지연 삭제, INF 오버플로와 경로 복원](daily-study/2026-12-07-shortest-path-dijkstra-bellman-ford-floyd-warshall.md) |
| 26.12.03 | [깊은 페이지네이션 — OFFSET의 선형 비용과 커서(Keyset) 설계: MySQL 실행 계획·복합 인덱스 정합·정렬 키 중복과 동시 삽입 대비](daily-study/2026-12-03-deep-pagination-offset-vs-keyset-cursor.md) |
| 26.11.29 | [HikariCP 커넥션 풀 — 풀 사이징 공식과 커넥션 고갈 진단, 트랜잭션 경계·maxLifetime·MySQL wait_timeout 정합](daily-study/2026-11-29-hikaricp-connection-pool-sizing-and-exhaustion.md) |
| 26.11.25 | [분산 트랜잭션 — 2PC·Saga·Transactional Outbox: 이중 쓰기 문제부터 보상 트랜잭션·발행 원자성·멱등 소비까지](daily-study/2026-11-25-distributed-transactions-saga-and-outbox-pattern.md) |
| 26.11.21 | [Spring Boot 테스트 전략 — 슬라이스·Testcontainers·@Transactional 함정](daily-study/2026-11-21-spring-boot-test-strategy-and-testcontainers.md) |
| 26.11.19 | [REST API 설계와 멱등성 — Idempotency-Key와 재시도 방어](daily-study/2026-11-19-rest-api-idempotency-and-retry-safety.md) |
| 26.11.18 | [JVM 메모리 구조와 GC — G1·ZGC, 컨테이너 메모리 산정](daily-study/2026-11-18-jvm-memory-layout-and-gc-g1-zgc.md) |
| 26.11.13 | [SQL 윈도우 함수와 그룹별 집계·순위 최적화](daily-study/2026-11-13-sql-window-functions-and-group-ranking-optimization.md) |
| 26.11.12 | [Spring AOP 동작 원리와 프록시 (CGLIB vs JDK Dynamic Proxy)](daily-study/2026-11-12-spring-aop-and-proxy-mechanisms.md) |
| 26.11.11 | [JWT 인증 보안과 Refresh Token Rotation·Redis 무효화](daily-study/2026-11-11-jwt-authentication-and-refresh-token-rotation.md) |
| 26.11.10 | [Redis 자료구조 활용(ZSET 랭킹)과 캐싱 전략 — Cache Stampede 방어](daily-study/2026-11-10-redis-data-structures-and-caching-strategies.md) |
| 26.11.09 | [MySQL InnoDB MVCC와 트랜잭션 격리 수준](daily-study/2026-11-09-mysql-innodb-mvcc-and-transaction-isolation-levels.md) |
| 26.11.08 | [Spring @Transactional 동작 원리와 전파 속성·자가 호출 한계](daily-study/2026-11-08-spring-transactional-aop-propagation-and-self-invocation.md) |
| 26.11.07 | [MySQL InnoDB B+Tree 인덱스와 커버링 인덱스](daily-study/2026-11-07-mysql-innodb-b-plus-tree-and-covering-index.md) |
| 26.11.06 | [분산 환경 동시성 제어: 낙관적 락 vs 비관적 락 vs Redisson 분산락](daily-study/2026-11-06-concurrency-control-locks-and-redisson.md) |
| 26.11.05 | [JPA N+1 문제와 컬렉션 페이징 최적화 (Fetch Join·@EntityGraph·batch size)](daily-study/2026-11-05-jpa-n-plus-one-and-collection-paging.md) |
| 26.11.04 | [Java 21 가상 스레드와 Carrier Thread 피닝](daily-study/2026-11-04-java21-virtual-threads-and-pinning.md) |

</details>

<details>
<summary><b>CS (11편)</b></summary>

| 날짜 | 주제 |
| --- | --- |
| 26.12.26 | [데이터베이스 정규화 — 함수적 종속성(완전·부분·이행)·1NF→2NF→3NF→BCNF→4NF→5NF와 무손실·종속성 보존 분해, 반정규화: 삽입·갱신·삭제 이상 3종, Armstrong 공리·속성 폐포로 후보키 판별·최소 피복, Heath 정리(R1∩R2가 후보키)·유령 튜플, 3NF는 항상 무손실+종속성 보존·BCNF는 지도(학생,과목,교수)의 교수→과목 예에서 종속성 손실, 다치 종속(사원ID↠자격증/자녀)·조인 종속(공급자·부품·프로젝트) 5NF, MySQL 다중값 인덱스·JSON vs PostgreSQL 배열, OLTP 3NF vs OLAP 스타 스키마·MongoDB 임베딩 16MB](daily-study/2026-12-26-database-normalization-functional-dependency-1nf-bcnf-denormalization.md) |
| 26.12.22 | [통계적 가설검정과 p-value — 1종·2종 오류·검정력, t검정·Welch·대응표본·ANOVA·카이제곱과 다중비교 보정(Bonferroni·Holm·BH FDR): p-value의 정확한 정의(H0가 참일 확률 아님)와 t=2.0·df=24 양측 p=0.0569, Welch t=−1.202(p=0.234)·95% CI, ANOVA F=22.55와 Tukey 사후검정, 2×2 카이제곱 5.714=z²와 Yates 보정, 5%→6% 검출 표본수 8,158명/군·peeking 위양성률 7.5%·SRM 검사](daily-study/2026-12-22-hypothesis-testing-p-value-error-power-ab-test.md) |
| 26.12.18 | [컴퓨터 구조 — CPU 파이프라이닝·3대 해저드·분기 예측·인터럽트와 DMA: 5단계 파이프라인(IF~WB)과 Throughput, 구조(I/D 캐시 분리)·데이터(RAW·포워딩·Load-Use 1사이클 버블·OoO)·제어(2-bit·TAGE 분기 예측·투기적 실행 Flush), 하드웨어 인터럽트 vs 트랩(IDT·Top/Bottom-half), DMA(Cycle Stealing·Zero-Copy `sendfile`)와 NAPI](daily-study/2026-12-18-cpu-pipelining-hazards-branch-prediction-interrupt-dma.md) |
| 26.12.12 | [웹 애플리케이션 보안 — OWASP Top 10:2025와 SQL Injection·XSS·CSRF·SSRF: 파서·해석기 경계로 보는 인젝션 원리, PreparedStatement가 막는 것과 ORDER BY 화이트리스트가 필요한 이유, 문맥별 출력 인코딩과 CSP, SameSite Lax+POST 2분 예외, SSRF 리다이렉트·DNS rebinding 우회와 IMDSv2, IDOR 소유자 검사](daily-study/2026-12-12-web-application-security-owasp-top10-xss-csrf-ssrf-sqli.md) |
| 26.12.09 | [대칭키·비대칭키 암호와 전자서명·PKI — 하이브리드 암호화가 필요한 이유: AES 운용 모드와 IV·Nonce 재사용, RSA/ECDSA 키 길이 환산과 패딩, 인증서 체인 검증, 자바 구현 함정](daily-study/2026-12-09-symmetric-asymmetric-encryption-signature-pki.md) |
| 26.12.05 | [캐시 일관성과 자바 메모리 모델 — MESI 상태 전이·스토어 버퍼 재배치부터 volatile/happens-before 안전 출판, false sharing과 @Contended·LongAdder까지](daily-study/2026-12-05-cache-coherence-mesi-and-java-memory-model.md) |
| 26.12.01 | [교착상태(Deadlock) — 4대 필요조건·자원 할당 그래프·은행원 알고리즘 안전 순서 계산과 InnoDB 1213·JVM 교착 재시도 설계](daily-study/2026-12-01-deadlock-four-conditions-bankers-algorithm.md) |
| 26.11.27 | [가상 메모리와 페이지 교체 알고리즘 — OPT·FIFO·LRU·Clock 비교와 Belady의 이상현상·스래싱·워킹셋, Redis·InnoDB LRU 실무](daily-study/2026-11-27-virtual-memory-and-page-replacement-algorithms.md) |
| 26.11.24 | [TLS 1.3 핸드셰이크와 QUIC·HTTP/3 — 1-RTT 키 스케줄·0-RTT 재전송 위험부터 Nginx·CloudFront 구성까지](daily-study/2026-11-24-tls13-handshake-and-quic-http3.md) |
| 26.11.22 | [CPU 스케줄링 — FCFS·SJF·SRTF·RR·MLFQ와 평균 대기시간 계산, Linux CFS·EEVDF](daily-study/2026-11-22-cpu-scheduling-algorithms-and-linux-cfs.md) |
| 26.11.15 | [Blocking/Non-Blocking vs Sync/Async I/O 모델 (NIO·Netty·WebFlux)](daily-study/2026-11-15-blocking-nonblocking-sync-async-io-models.md) |

</details>

<details>
<summary><b>인프라·DevOps (10편)</b></summary>

| 날짜 | 주제 |
| --- | --- |
| 26.12.24 | [Argo CD GitOps — Application·AppProject·ApplicationSet과 동기화 루프, drift 감지·sync-wave·Argo Rollouts Canary: Sync와 Health의 구분·기본 120초+60초 지터 refresh, ignoreDifferences(HPA replicas·webhook 변이·`100m`→`0.1`)와 RespectIgnoreDifferences, automated sync의 고유 SHA당 1회·실패 시 재시도 없음·prune/selfHeal 기본 false·allowEmpty, phase→wave(2초)→kind→name 순서와 PreSync 마이그레이션 훅, 멀티소스 `$values`·Canary setWeight·AnalysisTemplate](daily-study/2026-12-24-argocd-gitops-application-sync-selfheal-sync-waves-rollouts.md) |
| 26.12.20 | [Jenkins Pipeline 심화 — Declarative vs Scripted, Jenkinsfile·Agent·Credentials·병렬/조건 실행과 보안: Controller–Agent–Executor–Workspace 실행 모델, Groovy CPS와 `@NonCPS`, `withCredentials` 마스킹·Groovy 보간 함정, `when`·`parallel`·`matrix`·`post`, Shared Library와 멀티브랜치·웹훅](daily-study/2026-12-20-jenkins-pipeline-declarative-scripted-agents-credentials.md) |
| 26.12.16 | [Terraform 기초와 상태(State) 관리 — 선언형 IaC·plan/apply·count/for_each·모듈·S3 원격 백엔드와 네이티브 잠금: state가 필요한 이유와 민감값 평문 저장(`sensitive`는 CLI만 가림, 1.10 ephemeral·1.11 write-only·RDS 관리형 비밀번호), plan 파일과 drift·import·moved·removed, count 중간 삭제 재생성 함정, DynamoDB 잠금 deprecated와 `<key>.tflock`(If-None-Match), CI에서 plan 저장 후 apply](daily-study/2026-12-16-terraform-iac-state-plan-modules-s3-backend.md) |
| 26.12.13 | [GitHub Actions CI/CD 파이프라인 — 잡 격리 실행 모델과 캐시·아티팩트의 역할 분담, `permissions` 최소 권한(`GITHUB_TOKEN` 기본 read), OIDC 무키 배포(`id-token: write`·`sub` 조건), `pull_request_target` pwn request(2026-06 checkout v7 기본 차단)와 `run:` 스크립트 인젝션, GHCR 403·캐시 스코프 함정](daily-study/2026-12-13-github-actions-cicd-pipeline-cache-artifact-oidc-security.md) |
| 26.12.08 | [AWS VPC 네트워크 설계 — "퍼블릭 서브넷"은 속성이 아니라 라우팅 결과: IGW·NAT·게이트웨이 엔드포인트 경로 설계, 보안 그룹(상태 저장) vs NACL(무상태) 판정 순서, ALB·RDS 배치와 NAT·AZ 간 전송 비용 함정](daily-study/2026-12-08-aws-vpc-subnet-design-security-groups-vs-nacl.md) |
| 26.12.04 | [Nginx 리버스 프록시와 업스트림 로드밸런싱 — proxy_pass URI 규칙·location 매칭·upstream keepalive부터 SSL 종료와 X-Forwarded-*, limit_req 누수 버킷, 502/504를 만드는 타임아웃·DNS 캐시 함정까지](daily-study/2026-12-04-nginx-reverse-proxy-and-upstream-load-balancing.md) |
| 26.11.30 | [관측성(Observability) 3축과 OpenTelemetry — Prometheus pull 모델·PromQL 함정부터 Spring Boot Micrometer 계측, W3C traceparent 전파, SLI/SLO 기반 알림 설계](daily-study/2026-11-30-observability-prometheus-micrometer-opentelemetry.md) |
| 26.11.26 | [Kubernetes 무중단 배포와 프로브 — Deployment 롤링 업데이트·Service/Ingress 트래픽 경로부터 Readiness/Liveness/Startup Probe·preStop·Graceful Shutdown까지](daily-study/2026-11-26-kubernetes-zero-downtime-rollout-and-probes.md) |
| 26.11.20 | [Docker 컨테이너 격리 원리와 멀티스테이지 빌드](daily-study/2026-11-20-docker-container-isolation-and-multistage-build.md) |
| 26.11.16 | [Kafka 메시징과 Consumer Group — 파티셔닝·오프셋·멱등 소비·DLQ](daily-study/2026-11-16-kafka-messaging-and-consumer-groups.md) |

</details>

<details>
<summary><b>AI·에이전트 (10편)</b></summary>

| 날짜 | 주제 |
| --- | --- |
| 26.12.23 | [추론 모델과 테스트 타임 컴퓨트 — CoT·Self-Consistency·PRM·RLVR(GRPO)부터 thinking budget·effort 제어까지: CoT(PaLM 540B GSM8K 17.9%→56.9%)·zero-shot CoT(10.4%→40.7%)와 self-consistency(56.5%→74.4%, 40표본), Snell 테스트 타임 스케일링(compute-optimal >4×·14× 큰 모델 상회 조건), PRM 78.2% vs ORM 72.4% vs 다수결 69.6%(best-of-1860), RLVR·GRPO(DeepSeek-R1-Zero AIME24 15.6%→77.9%, R1 79.8%), s1 budget forcing(1K 샘플·AIME24 50%→57%)·과잉 사고(2+3에 토큰 1,953%↑), OpenAI reasoning.effort·Anthropic adaptive thinking·Gemini thinking_budget/thinking_level·DeepSeek reasoning_content와 reasoning tokens 과금·max_output_tokens 절단·tool 루프 규칙](daily-study/2026-12-23-reasoning-models-test-time-compute-rlvr-budget-control.md) |
| 26.12.19 | [AI 코딩 에이전트 실무 워크플로우 — Claude Code·OpenAI Codex 비교, `CLAUDE.md`/`AGENTS.md` 프로젝트 메모리 설계, Git Worktree 병렬 작업 격리와 테스트 주도 검증(Red→Green)·최소 권한 보안](daily-study/2026-12-19-ai-coding-agents-claude-code-codex-workflow-verification.md) |
| 26.12.15 | [LLM 에이전트 컨텍스트 엔지니어링 — 컨텍스트 예산·압축(Compaction)·서브에이전트 격리·프리픽스 캐시 적중률: attention n²와 context rot(LongMemEval 113k vs 300토큰)·lost-in-the-middle U자 곡선, 5분 쓰기 1.25×·읽기 0.05~0.1× 손익분기, tool result clearing의 캐시 무효화, 턴 누적 n²/2 비용($2.58→$0.54)](daily-study/2026-12-15-context-engineering-token-budget-compaction-prefix-cache.md) |
| 26.12.10 | [로컬·오픈웨이트 LLM 서빙과 경량화 — GGUF/GPTQ/AWQ 양자화 선택 기준, vLLM PagedAttention·연속 배칭, KV 캐시 128KiB/토큰 계산, Ollama vs vLLM, Spring Boot 연동 함정](daily-study/2026-12-10-local-llm-serving-and-quantization.md) |
| 26.12.06 | [LLM·RAG 평가 파이프라인 — LLM-as-a-Judge의 신뢰 조건(위치·장황함·자기선호 편향과 Cohen's κ), RAGAS 지표(faithfulness·context precision/recall) 분해와 CI 회귀 게이트](daily-study/2026-12-06-llm-rag-evaluation-and-llm-as-a-judge.md) |
| 26.12.02 | [LLM 구조화 출력과 Function Calling — 문법 제약 디코딩의 원리, 스키마 부분집합 함정, 도구 호출 루프 설계와 프롬프트 캐싱](daily-study/2026-12-02-llm-structured-outputs-and-function-calling.md) |
| 26.11.28 | [AI 에이전트 오케스트레이션 — ReAct vs Plan-and-Execute, LangGraph 상태 그래프·Checkpointer·interrupt, Supervisor/Handoff 멀티 에이전트와 컨텍스트 격리·비용 설계](daily-study/2026-11-28-agent-orchestration-react-langgraph-supervisor.md) |
| 26.11.23 | [프롬프트 인젝션과 LLM 가드레일 — Lethal Trifecta·Agents Rule of Two·CaMeL과 백엔드 방어 설계](daily-study/2026-11-23-prompt-injection-and-llm-guardrails.md) |
| 26.11.17 | [MCP(Model Context Protocol) 구조와 Spring AI 2.0 도구 서버](daily-study/2026-11-17-mcp-model-context-protocol-and-spring-ai-server.md) |
| 26.11.14 | [RAG 아키텍처와 Hybrid Search·Reranking](daily-study/2026-11-14-rag-architecture-and-hybrid-search.md) |

</details>

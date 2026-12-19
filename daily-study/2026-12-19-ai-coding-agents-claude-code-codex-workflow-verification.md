# [2026-12-19] AI 코딩 에이전트 실무 워크플로우 — Claude Code·OpenAI Codex 비교, 프로젝트 메모리 설계와 검증 루프

> **한 줄 핵심 요약**: 터미널 기반 코딩 에이전트(Claude Code·Codex CLI)의 생산성은 모델 성능 자체보다 **탐색→계획→구현→검증 루프**, `CLAUDE.md`/`AGENTS.md`의 **간결한 규칙 설계**, 그리고 **Git Worktree·테스트 자동화·최소 권한 샌드박스**로 결정된다.

---

## 1. 개념 및 동작 원리

### 1.1 IDE 자동완성에서 터미널 에이전트로의 전환
기존 AI 코딩 보조(Tab 자동완성, 단일 파일 채팅)는 개발자가 직접 파일을 열고 컨텍스트를 복사해 붙여넣어야 했다. 반면 **에이전트형 코딩 CLI**(Claude Code, OpenAI Codex CLI 등)는 **도구 호출 루프(Tool-Use Loop)**를 통해 스스로 저장소를 탐색하고 수정·검증한다.

```text
[사용자 의도 전달]
       │
       ▼
┌─► 1. 탐색 (Read / Grep / Glob / git log)
│      └─ 관련 파일, 도메인 규칙, 기존 테스트 패턴 파악
│
│   2. 계획 (Plan Mode / 작업 분해)
│      └─ 변경 범위, 영향받는 계층(Controller-Service-Repository), 엣지 케이스 합의
│
│   3. 구현 (Edit / Write)
│      └─ 최소 diff로 코드 및 테스트 작성
│
│   4. 검증 (Bash: ./gradlew test, lint, build)
│      └─ 실패 시 에러 로그를 다시 컨텍스트로 받아 1~3 반복
└──────┘ (검증 통과 시 종료 및 요약 보고)
```

핵심은 **"스스로 실행 결과를 보고 고칠 수 있는 닫힌 피드백 루프(Closed Verification Loop)"**가 형성되느냐다. 테스트나 컴파일 명령이 없는 프로젝트에서는 에이전트가 그럴듯한 코드(Hallucination)를 내고도 오류를 인지하지 못한다.

### 1.2 Claude Code vs OpenAI Codex (CLI/Cloud) 구조 비교
두 도구는 모두 저장소 단위 작업을 수행하지만 설계 철학과 강점이 다르다.

| 비교 항목 | Claude Code (Anthropic) | OpenAI Codex (CLI / Cloud Sandbox) |
| --- | --- | --- |
| **실행 형태** | 로컬 터미널 중심 인터랙티브 CLI (+ IDE 확장) | 로컬 CLI + 클라우드 격리 컨테이너 병렬 실행 |
| **프로젝트 지침 파일** | `CLAUDE.md` (루트·하위 디렉토리·`.claude/` 계층) | `AGENTS.md` (루트·하위 디렉토리 계층, 오픈 표준 지향) |
| **강점 워크플로우** | 대규모 코드베이스 탐색, 아키텍처 추론, 다중 파일 리팩토링, 대화형 Plan→Code 조율 | 독립된 이슈·PR 단위 작업 위임, 클라우드 샌드박스 병렬 실행, 빠른 diff 생성 |
| **확장·자동화** | Hooks(`PreToolUse`/`PostToolUse`), Custom Slash Commands, MCP 서버 연동 | MCP 서버 연동, 샌드박스 네트워크/파일시스템 격리 정책 |
| **권한·안전 모델** | 도구별 승인(Read 자동, Edit/Bash 조건부 승인), Allowlist 설정 | Approval Mode(`suggest` / `auto-edit` / `full-auto`) 및 OS/컨테이너 샌드박스 |

- **병행 전략**: 설계·복잡한 도메인 로직·트러블슈팅처럼 **대화형 맥락 조율이 중요한 작업**은 로컬에서 Claude Code로 진행하고, 보일러플레이트 테스트 추가·단순 버그 수정·독립 모듈 리팩토링처럼 **명세가 명확한 백그라운드 작업**은 Codex에 맡겨 PR을 검토하는 분업이 효율적이다.

### 1.3 프로젝트 메모리 설계 (`CLAUDE.md` / `AGENTS.md`)
매 세션마다 컨벤션을 다시 설명하면 토큰과 시간이 낭비된다. 저장소 루트에 두는 지침 파일은 **에이전트의 초기 시스템 컨텍스트**로 주입된다.

1. **반드시 넣을 것 (실행 가능하고 검증 가능한 규칙)**:
   - 빌드·테스트·포맷터 명령어 (예: `./gradlew test --tests ...`, `npm run lint`)
   - 아키텍처·패키지 규칙 (예: `Controller → Service → Repository` 계층, DTO는 Java `record` 사용, Entity 외부 노출 금지)
   - 금지 사항 (예: `application-prod.yml` 수정 금지, 마이그레이션 SQL 임의 변경 금지)
2. **넣지 말아야 할 것**:
   - 수백 줄짜리 장황한 스타일 가이드나 전체 파일 트리 (컨텍스트 창을 소모하고 핵심 규칙의 주의력을 떨어뜨림 — Lost in the Middle)
   - 시간이 지나면 바로 낡아지는 상세 구현 설명 (코드 자체가 진실의 원천이므로 파일 경로 포인터만 남김)

```markdown
# AGENTS.md / CLAUDE.md 예시 (Spring Boot 백엔드 기준)

## Commands
- Test: `./gradlew test`
- Single test: `./gradlew test --tests "com.example.order.OrderServiceTest"`

## Architecture & Conventions
- Java 21, Spring Boot 3.x, JPA + QueryDSL.
- 계층 분리: Controller는 요청/응답 DTO(record)만 다루고 비즈니스 로직은 Service에 둔다.
- 조회 쿼리는 N+1 방지를 위해 Fetch Join 또는 `@BatchSize`를 우선 검토하고, 관련 테스트에서 쿼리 수/결과를 검증한다.

## Guardrails
- `src/main/resources/db/migration/` 기존 V* 파일은 수정하지 말고 새 버전 파일을 추가한다.
- 외부 API·시크릿 키는 절대 하드코딩하지 않고 환경변수 바인딩만 사용한다.
```

---

## 2. 실무 적용 및 주의사항 (Edge Cases)

### 2.1 Git Worktree를 활용한 병렬 작업 격리
한 워킹 디렉토리에서 여러 에이전트 세션이나 기능을 동시에 돌리면 `git status`가 뒤섞이고 빌드 캐시·테스트 DB가 충돌한다. **Git Worktree**로 브랜치별 작업 폴더를 물리적으로 분리하면 안전하다.

```bash
# 메인 저장소(../my-app)는 main 유지, 기능별로 독립된 작업 디렉토리 생성
git worktree add ../my-app-feat-order -b feat/order-cancel
git worktree add ../my-app-fix-nplus1 -b fix/n-plus-one

# 각 디렉토리에서 별도 에이전트 세션 실행 후, 완료된 worktree 정리
git worktree remove ../my-app-feat-order
```

- **주의**: 로컬 MySQL/Redis 포트를 공유하는 통합 테스트를 두 Worktree에서 동시에 돌리면 데이터 경합이 발생한다. Testcontainers를 쓰거나 Worktree별 스키마/포트를 분리해야 한다.

### 2.2 테스트 주도 검증 루프 (Test-First Verification)
에이전트에게 "기능 구현해 줘"만 주면, 기존 테스트를 통과시키는 방향으로 코드를 맞추거나 테스트 자체를 느슨하게 고치는 **테스트 게이밍(Test Gaming)**이 발생할 수 있다.

1. **Red → Green 분리**: 먼저 실패하는 테스트 케이스(경계값, 동시성, 예외 케이스 포함)를 작성하거나 합의한 뒤, 테스트 파일 수정을 금지하고 구현 코드만 고쳐 통과하게 한다.
2. **컨텍스트 리셋 기준**: 같은 에러를 3회 이상 반복 수정하며 루프에 빠지면, 누적된 오답 컨텍스트가 다음 추론을 오염시키므로 `/clear`(새 세션) 후 실패 원인과 제약 조건만 요약해 다시 시작하는 편이 빠르다.

### 2.3 보안·권한 사고와 최소 권한 원칙
- **시크릿 노출 방지**: `.env`, `application-secret.yml`, SSH 키, AWS 자격 증명이 있는 디렉토리에서 에이전트를 무제한 자동 승인(`full-auto` / `--dangerously-skip-permissions`)으로 돌리면, 디버깅 중 `cat`이나 로그 출력으로 민감 정보가 LLM API로 전송될 수 있다. 읽기 거부 목록(ignore/deny rules)에 시크릿 파일을 명시한다.
- **프롬프트 인젝션 주의**: 외부 이슈 본문, PR 코멘트, `curl`로 긁어온 웹 문서, 서드파티 패키지 README에 숨겨진 악성 지시문이 에이전트의 Bash 도구 실행으로 이어질 수 있다. 외부 텍스트를 읽는 단계와 셸 실행 단계 사이에 사용자 승인을 두는 것이 안전하다.
- **DB/인프라 파괴 명령 차단**: `rm -rf`, `git push --force`, `DROP TABLE`, `terraform destroy` 같은 비가역 명령은 CLI 권한 규칙에서 명시적으로 차단(Deny)하거나 수동 확인 대상으로 묶는다.

---

## 3. 기술 면접 / 실전 예상 질문 & 답변 팁

- **Q. AI 코딩 에이전트를 실무/프로젝트에 도입할 때, 코드 품질과 안정성을 어떻게 보장하나요?**
  - **A.** "에이전트의 출력은 초안으로 보고, **자동화된 검증 게이트(컴파일·단위/통합 테스트·정적 분석)**를 통과해야만 다음 단계로 넘어가게 구성합니다. 특히 프로젝트 루트의 `CLAUDE.md`/`AGENTS.md`에 계층 구조와 금지 규칙(기존 마이그레이션 파일 수정 금지 등)을 짧고 명확하게 정의하고, 구현 전 계획(Plan) 단계에서 변경 범위와 엣지 케이스를 먼저 합의한 뒤 작은 diff 단위로 리뷰합니다."

- **Q. 에이전트가 테스트를 통과시키기 위해 오히려 테스트 코드를 약화시키거나, 잘못된 가정을 반복할 때는 어떻게 대응하나요?**
  - **A.** "요구사항이 담긴 테스트 코드와 구현 코드를 분리해 먼저 실패하는 테스트를 확정(Red)한 뒤, 구현 단계에서는 테스트 수정 권한을 제한합니다. 또한 대화 턴이 길어져 잘못된 수정 이력이 컨텍스트를 오염시키면 계속 붙잡기보다 세션을 초기화하고, 핵심 원인과 제약 조건만 새로 전달해 재시도합니다."

- **Q. 터미널 기반 에이전트에 높은 자율성(자동 실행)을 줄 때 발생할 수 있는 보안 리스크는 무엇인가요?**
  - **A.** "첫째는 `.env`나 로컬 자격 증명 파일이 컨텍스트로 읽혀 외부 API로 전송되는 정보 유출이고, 둘째는 외부 PR/이슈 텍스트를 읽다가 프롬프트 인젝션으로 의도치 않은 셸 명령이 실행되는 위험입니다. 따라서 시크릿 파일 접근 차단, 비가역 명령(`git push --force`, DB 삭제 등) 수동 승인 강제, 가능하면 격리된 컨테이너나 Git Worktree 환경에서의 실행을 원칙으로 둡니다."

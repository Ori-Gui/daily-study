# [2026-12-17] Spring Batch — Chunk 지향 처리·트랜잭션 경계·재시도/스킵·재시작과 멱등성

> **한 줄 핵심 요약**: Spring Batch는 대용량·정기 배치를 **Job → Step → Chunk(ItemReader–Processor–Writer)** 로 쪼개고, **chunk 단위 트랜잭션 커밋·메타데이터(`JobRepository`) 기반 재시작·retry/skip 정책**을 프레임워크로 제공합니다. 그래서 “한 번 돌고 실패하면 처음부터 다시”인 `@Scheduled + for` 루프와 달리, **어디까지 갔는지(ExecutionContext)와 실패한 지점을 기록**하고 이어서 돌릴 수 있습니다 — 대신 **Writer 멱등성·skip 데이터 유실·다중 인스턴스 중복 실행**은 직접 설계해야 합니다.

---

## 1. 개념 및 동작 원리

### 1.1 왜 배치 프레임워크인가 — `@Scheduled + for`와 무엇이 다른가

| 관심사 | `@Scheduled` + `for` 루프 | Spring Batch |
| --- | --- | --- |
| 실행 기록 | 로그에만 남음(성공/실패·파라미터 재구성 어려움) | `BATCH_*` 메타 테이블에 `JobInstance`·`JobExecution`·`StepExecution`·파라미터·count 저장 |
| 재시작 | 실패하면 처음부터 다시(또는 직접 offset 관리) | 실패한 Step의 `ExecutionContext`에서 **이어서** 재시작 |
| 트랜잭션 경계 | 직접 `TransactionTemplate`으로 감싸야 | **chunk 단위** 커밋·롤백이 기본 |
| 오류 정책 | try/catch로 직접 구분 | `retry`·`skip`·`noSkip` 정책을 선언 |
| 대량 읽기 | `findAll()`로 List에 올리기 쉬움 | cursor/paging reader + `ItemStream` state |
| 병렬화 | 직접 Thread/Executor 설계 | multi-thread step·partitioning |
| 중복 실행 방지 | ShedLock 등 별도 | **별도 필요**(`JobRepository`는 분산 락이 아님, 2.8절) |

- 배치 = “**정해진 시간에 대량을, 실패해도 다시 이어서** 처리하는 작업”. 쇼핑몰 정산·포인트 만료·월간 리포트·ERP 인터페이스 데이터 적재처럼 “수십만 건 + 실패 시 재시도”가 붙는 일이 대상입니다.
- **작업 단위가 heavy하고 트랜잭션이 길어지는 만큼**, “작게 자르고(chunk) · 상태를 남기고(ExecutionContext) · 실패를 분류(retry/skip)”하는 틀이 필요합니다. 이 틀을 직접 만들면 재발명이 되기 때문에 Spring Batch의 메타데이터 모델과 chunk 실행기가 의미가 있습니다.

### 1.2 도메인 모델 — Job·Step·Execution

```text
Job (정의: 이름 + Step 흐름)
 └─ JobInstance        = Job 이름 + identifying JobParameters  → "논리적 실행 1회분"(예: 2026-12-16 정산)
     └─ JobExecution   = 실제 시작 시도 1회(실패 후 재시작하면 2번째 JobExecution)
         └─ StepExecution = Step 1개의 실행 기록(상태·count·ExecutionContext)
```

| 객체 | 뜻 | 테이블 |
| --- | --- | --- |
| `JobInstance` | Job 이름 + identifying `JobParameters`로 유일하게 식별되는 “그 날의 그 배치” | `BATCH_JOB_INSTANCE` |
| `JobExecution` | JobInstance를 실제로 실행한 시도 1회(재시작 시 새로 생김) | `BATCH_JOB_EXECUTION` |
| `StepExecution` | Step 1개의 실행 기록. `readCount`·`writeCount`·`filterCount`·skip count·`rollbackCount` | `BATCH_STEP_EXECUTION` |
| `ExecutionContext` | Step/Job이 재시작 때 이어 쓰는 key-value 저장소(직렬화되어 저장) | `BATCH_STEP_EXECUTION_CONTEXT` / `BATCH_JOB_EXECUTION_CONTEXT` |
| `JobParameters` | 실행 파라미터. identifying 여부로 `JobInstance` 동일성 판정 | `BATCH_JOB_EXECUTION_PARAMS` |

- **핵심 규칙**: 같은 Job 이름 + 같은 identifying `JobParameters` → **같은 `JobInstance`**. 그 인스턴스가 `COMPLETED`인데 또 같은 파라미터로 실행하면 `JobInstanceAlreadyCompleteException`(“A job instance already exists and is complete”)이 납니다. 같은 날짜를 **재실행**하려면 파라미터를 바꾸는 `run.id`(`RunIdIncrementer` 또는 `addLong("run.id", …)`)가 필요합니다(2.1절).
- **메타 테이블**은 `JobRepository`가 관리합니다: `BATCH_JOB_INSTANCE`, `BATCH_JOB_EXECUTION`, `BATCH_JOB_EXECUTION_PARAMS`, `BATCH_JOB_EXECUTION_CONTEXT`, `BATCH_STEP_EXECUTION`, `BATCH_STEP_EXECUTION_CONTEXT` + 시퀀스 테이블 3종(`BATCH_JOB_SEQ`, `BATCH_JOB_EXECUTION_SEQ`, `BATCH_STEP_EXECUTION_SEQ`). MySQL은 시퀀스 대신 `MySQLMaxValueIncrementer`용 1행 테이블을 씁니다.
- **조작 API**: `JobLauncher.run(job, params)`(실행), `JobOperator`(start/restart/stop/abandon/실행 목록), `JobExplorer`(조회 — 실행 중인 `JobRepository`에서 조회용으로 분리된 API).
  - **Spring Batch 6.0**: `JobRepository`가 `JobExplorer`를, `JobOperator`가 `JobLauncher`를 **상속**하게 되어 별도 `JobExplorer`/`JobLauncher` 빈 설정이 deprecated. `@EnableBatchProcessing`은 공통 설정만 담당하고, JDBC 저장소는 **`@EnableJdbcJobRepository`** 로 지정(5.x의 `@EnableBatchProcessing(dataSourceRef=…)` 방식과 다름).
- **Spring Boot 3.x(Spring Batch 5.x)**: `@EnableBatchProcessing` 없이도 Boot 자동 설정이 `JobRepository`·`JobLauncher`·`JobOperator` 등을 만들어 줍니다. Boot 4.0은 Spring Batch 6.0(Spring Framework 7 기반)을 씁니다.

```java
// 5.x 공통: Builder를 직접 만들어 쓴다(JobBuilderFactory·StepBuilderFactory는 deprecated)
@Bean
public Job settlementJob(JobRepository jobRepository, Step settlementStep) {
    return new JobBuilder("settlementJob", jobRepository)
            .incrementer(new RunIdIncrementer())   // 같은 날짜로 재실행해도 새 JobInstance
            .start(settlementStep)
            .build();
}
```

### 1.3 Step의 두 가지 — Tasklet vs Chunk 지향

| 구분 | Tasklet step | Chunk 지향 step |
| --- | --- | --- |
| 모양 | `Tasklet.execute()`에 임의 코드 1덩어리 | `ItemReader → ItemProcessor → ItemWriter`를 N개씩 반복 |
| 트랜잭션 | Tasklet 호출 1회 = 트랜잭션 1개(한 번에 다 함) | **chunk(commit interval) 1개 = 트랜잭션 1개** |
| 언제 | 단순 알림·파일 삭제·DB 상태 정리 등 한 덩어리 | 대량 레코드 변환·적재(정산·마이그레이션·리포트) |
| 반환 | `RepeatStatus.CONTINUABLE`(다시 호출) / `FINISHED` | 프레임워크가 chunk 루프를 돌림 |

**Chunk 지향 처리 흐름 (chunk size = 3)**

```text
반복(Step):
   ┌ chunk transaction ──────────────────────────────┐
   │ read #1 → read #2 → read #3                      │
   │   각 read 결과를 processor로 전달                 │
   │   processor가 null을 반환하면 filterCount++(쓰지 않음) │
   │ writer: [item1, item2, item3] 한 번 호출           │
   │   → commit                                        │
   └──────────────────────────────────────────────────┘
   (브랜드만 3개 읽었다고 해서 3개가 나오는 게 아니라, chunk 크기만큼 "한 번에" 처리)
```

- `ItemReader.read()`가 `null`을 반환하면 그 chunk에서 데이터 끝으로 판단 → 남은 item을 writer에 넘기고 commit → Step 종료.
- `StepExecution`에 남는 카운트: `readCount`(읽은 수, skip 포함) · `writeCount` · `filterCount`(processor가 null) · `readSkipCount`/`processSkipCount`/`writeSkipCount` · `commitCount`/`rollbackCount`. “읽은 수 − 필터 − 스킵 = 쓴 수”의 감각으로 모니터링합니다.
- **chunk size는 곧 트랜잭션 크기**입니다: `commitCount`가 `readCount / chunkSize` 근처인지로 Performance를 판단할 수 있습니다.

**Spring Batch 6.0의 chunk 실행기 교체**

- 6.0은 새 chunk 모델 **`ChunkOrientedStep`**(실험적 5.1 → 6.0 정식)을 도입했습니다. 5.x의 `ChunkOrientedTasklet` 기반 구현은 **deprecated로 남아만 있음** (유지보수 안 함).
- 5.x 문법: `new StepBuilder("step", jobRepository).<I, O>chunk(500, transactionManager)` → 6.0 정식: **`.chunk(500).transactionManager(transactionManager)`**. 구 `chunk(int, PlatformTransactionManager)`는 5.x 동작 그대로(레거시).
- 6.0에서 `ChunkListener` 콜백의 위치도 바뀌었습니다: 5.x는 `afterChunk`가 **커밋된 뒤** 호출됐지만, 6.0은 `beforeChunk`·`afterChunk`·`onChunkError` 모두 **chunk 트랜잭션 안**에서 호출됩니다(리스너에서 한 일이 rollback에 참여 ↔ “커밋 후 외부 알림”에는 못 씀 → `TransactionExecutionListener` 사용).
- 6.0은 step 트랜잭션 매니저 지정도 선택(optional)이고, 동시성 모델은 producer-consumer(유한 큐) 기반으로 재설계 + **local chunking** 추가.

### 1.4 트랜잭션 경계 — “chunk 단위로 커밋, 실패하면 chunk를 다시”

- **chunk는 한 트랜잭션**입니다. read→process→write→commit 이 성공해야 다음 chunk로 넘어갑니다.
- chunk 중간(예: 3개 중 2번째 write)에서 실패하면 **그 chunk 전체가 rollback**되고, 다시 그 chunk를 read·process·write 합니다. 이미지를 다르게: “item 하나 실패 → item 하나만 재시도”가 아닙니다(단, skip 처리된 item은 예외).
- 그래서 **writer의 부수효과는 반드시 되돌아가거나 멱등**해야 합니다: DB 쓰기는 같은 트랜잭션의 rollback으로 사라지지만, **메일 발송·외부 API 호출·파일 append**는 rollback이 안 됩니다 → writer나 processor에서 직접 하지 않습니다(2.4절).
- **읽기 트랜잭션**도 chunk 범위 안에서 열립니다. INNODB `REPEATABLE READ`에서는 그 트랜잭션의 스냅샷 기준으로 읽으므로, 오래 도는 chunk는 다른 트랜잭션이 커밋한 최신 값을 못 볼 수 있습니다(일관성 ↔ 신선도 트레이드오프).
- **Spring Batch 5.x vs 6.0의 retry/transaction 차이**(중요):
  - 5.x: 실패한 write는 **chunk 트랜잭션을 rollback하고 새 트랜잭션에서 chunk를 다시 실행**(Spring Retry 기반 stateful).
  - 6.0: Spring Framework 7의 **stateless retry**로 **같은 chunk 트랜잭션 안에서** processor/writer를 다시 호출. 중간 실패의 side effect가 undo되지 않고, 트랜잭션을 깨는 예외(JPA flush 실패, PostgreSQL의 aborted transaction 등)는 **retry로 복구 불가**하니 skip으로 선언해야 합니다.

### 1.5 Fault tolerance — Retry vs Skip

| | Retry (재시도) | Skip (건너뛰기) |
| --- | --- | --- |
| 대상 | **일시적** 장애 — `DeadlockLoserDataAccessException`, `TransientDataAccessException`, 타임아웃 | **결정적** 실패 — 파싱 오류(`FlatFileParseException`), 유효성 오류(`IllegalArgumentException`) |
| 의미 | 기다렸다 다시 하면 될 수 있음 → 같은 item(또는 chunk)을 다시 시도 | 몇 번 해도 같은 실패 → 그 item을 버리고 계속 → 카운트에 skip으로 기록 |
| 한도 | `retryLimit` 초과 → Step 실패 | `skipLimit` 초과 → Step 실패 |
| 기록 | `rollbackCount`(5.x retry) 증가 | `*SkipCount` 증가 + `SkipListener`로 원인 로깅 |

- **5.x vs 6.0 `retryLimit` 의미가 다릅니다**:
  - 5.x: `retryLimit(3)` = **총 시도 3번**(재시도 2번). `retryLimit(1)` = 재시도 없음.
  - 6.0: 새 chunk step은 **재시도 횟수** 기준(Spring Framework 7 `RetryPolicy.maxRetries`). `retryLimit(3)` = 총 시도 4번. 5.x와 같게 하려면 `retryLimit(2)`.
- **retry 단위**: `ItemProcessor`는 item 하나 단위지만, **`ItemWriter`는 chunk 전체 단위**(chunk 안의 item들이 같은 한도를 공유). 그래서 writer는 “같은 chunk를 다시 써도 안전”이어야 합니다.
- **`ItemReader.read()` retry의 함정**: `read()`가 실패하면 step은 같은 reader의 `read()`를 다시 부릅니다. reader 내부 위치가 **성공적으로 반환하기 전에** 전진하면(위험한 custom reader) 실패한 item을 건너뛰고 그 다음 item을 읽어 **조용히 잃어버립니다**. `JdbcPagingItemReader`처럼 성공 후에만 위치를 옮기는 reader가 retry-safe이고, cursor 기반(`JdbcCursorItemReader`)은 살아 있는 `ResultSet`/Connection 훼손에는 답이 없습니다. 결정적 파싱 오류는 retry 말고 **skip**으로.
- 6.0에서는 **리스너 예외가 retry/skip 대상이 아니고** `FatalStepExecutionException`으로 step 실패(リスナー가 에러를 삼키거나 로깅). 5.x는 listener 예외가 item 실패처럼 취급돼 skip될 수 있었습니다.

```java
// 5.x 스타일 — faultTolerant()로 retry·skip 정책을 선언
@Bean
public Step settlementStep(JobRepository jobRepository,
                           PlatformTransactionManager transactionManager,
                           ItemReader<SettlementRow> reader,
                           ItemProcessor<SettlementRow, SettlementRow> processor,
                           ItemWriter<SettlementRow> writer) {
    return new StepBuilder("settlementStep", jobRepository)
            .<SettlementRow, SettlementRow>chunk(500, transactionManager)
            .reader(reader)
            .processor(processor)
            .writer(writer)
            .faultTolerant()
            .retry(DeadlockLoserDataAccessException.class)   // 일시적 → 재시도
            .retryLimit(3)                                    // 5.x: 총 3회 시도
            .skip(FlatFileParseException.class)               // 결정적 → 건너뛰기
            .skipLimit(10)
            .listener(settlementSkipListener())               // skip된 item을 로깅/수집
            .build();
}
```

```java
// 6.0 스타일 — chunk(int) + transactionManager(...) + RetryPolicy(Spring Framework 7)
Step step = new StepBuilder("settlementStep", jobRepository)
        .<SettlementRow, SettlementRow>chunk(500)
        .transactionManager(transactionManager)
        .reader(reader)
        .processor(processor)
        .writer(writer)
        .faultTolerant()
        .retryPolicy(RetryPolicy.builder()
                .maxRetries(2)                                 // 재시도 2번 = 총 3회 시도
                .includes(DeadlockLoserDataAccessException.class)
                .build())
        .build();
```

### 1.6 재시작과 `ExecutionContext`·`ItemStream`

- **재시작은 같은 `JobParameters`로 다시 실행**하면 됩니다. `JobInstance`가 있고 이전 실행이 `FAILED`라면, **실패한 Step부터** 이어서 재실행됩니다(앞의 완료된 Step은 기본적으로 다시 시작하지 않음).
- Step을 항상 다시 실행하고 싶으면 `allowStartIfComplete(true)`, 한 인스턴스에서 Step 재시작 횟수는 `startLimit`.
- **어디까지 했는가**는 `ExecutionContext`에 저장됩니다. `ItemReader`(파일의 몇 번째 줄, 쿼리 커서/페이지)와 커스텀 리더는 **`ItemStream`**을 구현해 `open(ExecutionContext)`·`update(ExecutionContext)`(커밋 시점마다 호출)·`close()`로 상태를 남깁니다.
  - `FlatFileItemReader`는 읽은 줄 수를 저장 → 재시작 시 그 줄까지 건너뜀. 파일이 바뀌면 `setSaveState(false)`.
  - `JdbcPagingItemReader`/`JpaPagingItemReader`는 페이지·키 위치를 저장. `JdbcCursorItemReader`는 `AbstractItemCountingItemStreamItemReader`로 read count를 저장.
- **`@StepScope`/`@JobScope`와 late binding**: `JobParameters`는 Job 시작 시에만 결정되므로, `@Value("#{jobParameters['targetDate']}")`를 쓰려면 그 빈이 **Step 실행 시점에 생성**되어야 합니다 → `@StepScope` 프록시 빈.
  - `@StepScope` 빈은 Step마다 새 인스턴스(싱글턴 아님)이라 불필요한 상태 공유를 막습니다.

```java
// 재시작 가능한 custom reader의 최소 골격 — 위치는 "성공적으로 반환한 뒤"에만 전진
public class DailySettlementReader implements ItemReader<SettlementRow>, ItemStream {
    private long lastId = 0L;
    private JdbcClient jdbcClient;

    @Override public SettlementRow read() {
        SettlementRow row = jdbcClient.sql("""
                SELECT id, member_id, amount FROM payment
                WHERE id > :lastId AND settled = false ORDER BY id LIMIT 1
                """).param("lastId", lastId)
                .query((rs, n) -> new SettlementRow(rs.getLong(1), rs.getLong(2), rs.getBigDecimal(3)))
                .list().stream().findFirst().orElse(null);
        if (row != null) lastId = row.paymentId();   // ✔ 반환 직전에만 전진
        return row;
    }

    @Override public void open(ExecutionContext ctx) { lastId = ctx.getLong("settlement.lastId", 0L); }
    @Override public void update(ExecutionContext ctx) { ctx.putLong("settlement.lastId", lastId); }
    @Override public void close() { }
}
```

### 1.7 확장 — multi-thread step·partitioning

- **Multi-threaded step**: `taskExecutor` + `throttleLimit`을 주면 chunk를 병렬 처리. 단 **reader가 thread-safe해야** 합니다(`SynchronizedItemStreamReader`로 감싸거나 `JdbcPagingItemReader`처럼 안전한 reader 사용).
- **Partitioning**: `Partitioner`가 범위(예: id 1~10만/10만~20만)를 나누고 manager step이 worker step을 병렬 실행. 로컬/원격(remote partitioning) 모두 가능. `gridSize`.
- **주의**: DB 커넥션 풀(예: HikariCP)과 DB 자체 락 경합이 병렬화의 실제 상한입니다. “스레드 수 = 성능”이 아닙니다.
- 6.0은 producer-consumer 기반의 새 동시성 모델 + local chunking으로 바뀌었습니다.

### 1.8 메타데이터 운영과 Spring Boot 설정

- Boot 프로퍼티: `spring.batch.job.enabled`(기본 `true` → 부팅 시 Job 자동 실행, 스케줄러로만 돌릴 땐 `false`), `spring.batch.jdbc.initialize-schema`(기본 `embedded` → MySQL 같은 외부 DB는 `always`나 수동 스키마 적용), `spring.batch.job.name`.
- 메타데이터가 **비즈니스 테이블과 같은 DataSource**를 쓰는 게 기본이지만, 트랜잭션 경합을 피하려면 `@BatchDataSource`로 별도 DataSource를 줄 수도 있습니다(2개 DataSource가 되므로 `@Primary`·`@Qualifier` 정리가 필요).
- `JobRepository`는 메타 테이블에 **실행 상태를 계속 추가**합니다. 매일 도는 Job은 수년 지나면 수백만 행이 되므로, 오래된 `JobExecution`을 정리하는 보존 정책(또는 주기적 delete)이 필요합니다.
- 모니터링은 `JobExplorer`·`JobOperator`로 FAILED 실행을 조회하거나, Micrometer 메트릭으로 `batch.job.executions`·`batch.step.execution.duration` 같은 지표를 수집하고 **FAILED 알림**을 붙입니다.

---

## 2. 실무 적용 및 주의사항 (Edge Cases)

### 2.1 JobParameters 식별 규칙 — “새 실행”과 “재시작”을 구분할 것

```java
// 스케줄러에서 실행 파라미터 구성 (스프링 @Scheduled + JobLauncher)
@Scheduled(cron = "0 30 2 * * *", zone = "Asia/Seoul")
public void runDailySettlement() {
    LocalDate targetDate = LocalDate.now(ZoneId.of("Asia/Seoul")).minusDays(1);
    JobParameters params = new JobParametersBuilder()
            .addLocalDate("targetDate", targetDate)   // identifying — "그 날의 배치"
            .addLong("run.id", runId.incrementAndGet()) // 재실행을 위한 식별자
            .toJobParameters();
    jobLauncher.run(settlementJob, params);           // JobOperator.start(...) 도 가능
}
```

- `targetDate`만으로 실행하면 **재시도(같은 날 다시)** 는 같은 `JobInstance` 재시작이 되지만, “성공 후 다시”는 `JobInstanceAlreadyCompleteException`이 됩니다. `run.id`(또는 `RunIdIncrementer`)를 붙이면 매번 새 인스턴스가 됩니다.
- **`LocalDateTime.now()`를 파라미터로 넣지 마세요.** 초 단위가 달라질 때마다 다른 `JobInstance`가 생겨 “재시작”이 아니라 “매번 새 실행”이 됩니다. 날짜/구분 값은 정규화된 `LocalDate`로.
- 같은 파라미터로 **동시에 두 번** `run`하면 둘 다 인스턴스를 조회하는 순간에 따라 중복 시작이 가능합니다(2.8절의 분산 락이 필요한 이유).
- `JobParameters`의 값은 문자열 직렬화됩니다. `addLocalDate`/`addLong` 같은 형식화 메서드를 쓰면 `@Value`에서 `LocalDate`로 변환 가능.
- `null`을 넘기면 `JobParametersInvalidException` — 날짜가 없을 때는 스케줄러에서 먼저 검증하거나 기본값을 둡니다.

### 2.2 ItemWriter는 멱등하게 — retry는 chunk 전체를 다시 쓴다

- chunk가 rollback되면 이미 `writer.write`가 했던 일(DB 변경)은 rollback되지만, **재시도로 다시 호출되는 writer는 같은 데이터를 두 번 쓰게** 될 수 있습니다.
- DB writer는 **업서트(`INSERT ... ON DUPLICATE KEY UPDATE` / `MERGE`)** 나 **유니크 키 + 중복 무시**로 멱등하게 만들어야 합니다.

```java
@Bean
@StepScope
public JdbcBatchItemWriter<SettlementRow> settlementWriter(DataSource dataSource) {
    return new JdbcBatchItemWriterBuilder<SettlementRow>()
            .dataSource(dataSource)
            .sql("""
                    INSERT INTO settlement (payment_id, member_id, amount)
                    VALUES (:paymentId, :memberId, :amount)
                    ON DUPLICATE KEY UPDATE amount = VALUES(amount)
                    """)
            .itemSqlParameterSourceProvider(row -> new MapSqlParameterSource()
                    .addValue("paymentId", row.paymentId())
                    .addValue("memberId", row.memberId())
                    .addValue("amount", row.amount()))
            .build();
}
```

- 반대로 `FlatFileItemWriter`는 같은 파일에 append하거나, 재시작 시 파일을 지우지 않으면 중복 라인이 생길 수 있습니다. `setAppendAllowed`·`shouldDeleteIfExists` 같은 옵션과 재시작 정책을 명확히.
- **외부 API 호출을 writer에서 하지 말 것**: rollback해도 외부 호출은 취소되지 않습니다. 외부 호출이 필요하면 “DB에 outbox 기록”만 하고 별도 단계/작업에서 전송(Outbox 패턴)하거나, `TransactionSynchronization.afterCommit`에서 실행합니다.

### 2.3 Skip은 “데이터를 버린다” — 로그·알림 없는 skip 금지

- `skipLimit(10)`은 “최대 10건까지 조용히 버리겠다”는 뜻입니다. 운영이라면 반드시 **`SkipListener`**로 skip된 item·예외를 수집해 별도 테이블/로그/메트릭에 남기고, `skipLimit`에 가까워지면(또는 1건이라도 발생하면) 알림을 붙입니다.
- skip은 `skip(Class)`로 **예외 종류를 명시**하고, 절대 조용히 삼키지 않을 예외는 `noSkip(...)`으로 명시합니다. 완전한 `SkipPolicy` 커스텀 구현도 가능.

```java
@Bean
public SkipListener<SettlementRow, SettlementRow> settlementSkipListener(SettlementSkipRecorder recorder) {
    return new SkipListener<>() {
        @Override public void onSkipInRead(Throwable t) { recorder.record(null, "READ", t); }
        @Override public void onSkipInProcess(SettlementRow item, Throwable t) { recorder.record(item, "PROCESS", t); }
        @Override public void onSkipInWrite(SettlementRow item, Throwable t) { recorder.record(item, "WRITE", t); }
    };
}
```

- `skipLimit`를 넘으면 Step(→Job)이 `FAILED`. 다음 실행은 **같은 JobInstance를 재시작**해서 남은 부분부터.
- `noRollbackFor`로 특정 예외만 rollback 없이 skip할 수도 있지만, “부분 반영”이 생기므로 신중히 씁니다.

### 2.4 트랜잭션 밖 부수효과 — 5.x `afterChunk` / 6.0 콜백 위치 변화

- 5.x: `ChunkListener.afterChunk`는 **chunk 커밋 이후** 호출 → “커밋된 뒤 알림 보내기”에 쓸 수 있었지만, 알림이 실패해도 chunk는 이미 커밋돼 상태가 어긋날 수 있었습니다.
- 6.0: `afterChunk`가 **chunk 트랜잭션 안**(커밋 전)으로 이동 → 리스너에서 한 일은 rollback에 참여. “커밋 후 외부 알림”이 필요하면 **`TransactionExecutionListener`** 또는 트랜잭션 매니저 데코레이터를 씁니다.
- `onChunkError`/rollback 후 작업은 6.0에서 같은 트랜잭션이 곧 rollback될 상태 → 살아남아야 하면 `PROPAGATION_REQUIRES_NEW`.

### 2.5 `@StepScope` late binding 함정

- `@Value("#{jobParameters['targetDate']}")`를 **싱글턴 빈의 필드**에 쓰면 실패합니다(JobParameters는 Step이 실제로 열릴 때 바인딩). 빈 자체는 `@StepScope`여야 합니다.
- `@StepScope` 빈은 **프록시**로 주입됩니다. 테스트에서 직접 인스턴스로 보려면 `StepScopeTestExecutionListener`나 `@SpringBatchTest`의 `JobLauncherTestUtils`를 쓰는 편이 안전합니다.
- `JobScope`(Job 단위 공유)도 있지만 대부분은 `StepScope`면 충분합니다.

### 2.6 Reader를 재시작 가능하게 — `ItemStream`

- 재시작을 하려면 reader가 **어디까지 읽었는지**를 `ExecutionContext`에 저장해야 합니다(`ItemStream.update`). 저장하지 않으면 재시작 시 처음부터 다시 읽습니다(그리고 writer가 멱등하지 않으면 중복 쓰기).
- cursor 기반 JDBC reader는 재시작용으로 **read count**(및 별도 상태)를 저장합니다. `JdbcPagingItemReader`는 `whereKey`를 저장하므로 더 안전합니다.
- 파일 입력은 파일이 바뀌었으면 `setSaveState(false)`로 재시작 상태를 무시해야 합니다(파일 크기가 커지면 “줄 수”가 더 이상 같은 파일을 가리키지 않음).
- `ExecutionContext`는 직렬화되어 DB 컬럼(기본 `VARCHAR(2500)` `SHORT_CONTEXT`)에 저장됩니다. **큰 리스트를 넣지 마세요**(한도를 넘으면 `ContextSerializationException`). 요약 통계·커서 정도만.

### 2.7 대용량 읽기 — fetchSize·paging·JPA

- `JdbcCursorItemReader`는 step이 끝날 때까지 **Connection 하나를 잡고** 있습니다. step 동안 커넥션 풀을 잡아먹으므로, 풀 사이즈·동시 step 수와 함께 계산해야 합니다.
- MySQL은 `fetchSize(Integer.MIN_VALUE)`만으로 streaming 되는 게 아니라, JDBC URL에 **`useCursorFetch=true`** 옵션을 준 뒤 양수 fetchSize(예: 500)를 주는 편이 명확합니다. 안 그러면 결과셋이 드라이버 메모리에 쌓일 수 있습니다.
- `JpaPagingItemReader`는 페이지마다 쿼리를 날리고 `EntityManager`를 `flush`/`clear`합니다. `JpaItemWriter`는 chunk 단위로 `persist`/`merge` — **영속성 컨텍스트를 chunk마다 비우는지**가 메모리 안정성의 핵심.
- `pageSize`를 크게 해도 **OFFSET 페이지네이션**은 뒤로 갈수록 느려집니다. 키 정렬+keyset(=cursor/제약 id > last)로 가거나, 파티셔닝으로 나눕니다.
- “한 번에 다 `List`에 올리는” reader(`ListItemReader`, `findAll`)는 테스트용으로만.

### 2.8 다중 인스턴스에서 중복 실행 금지 — ShedLock·Quartz 클러스터

- **Spring Batch의 메타데이터는 분산 락이 아닙니다.** `JobInstance` 완료 여부 검사는 “같은 파라미터의 완료된 인스턴스가 있는가” 정도의 방어이고, **두 인스턴스에서 동시에 트리거되면 둘 다 시작할 수 있습니다**(특히 Blue/Green·다중 Pod).
- 운영에서는 **스케줄러 단에서 단일 실행을 보장**합니다: Spring `@Scheduled` + **ShedLock**(Redis/JDBC 락), **Quartz 클러스터 모드**, Kubernetes CronJob의 `concurrencyPolicy: Forbid`, 또는 별도 스케줄러 리더.
- `spring.batch.job.enabled=false`로 부팅 시 자동 실행을 막고, 스케줄러에서만 실행하는 구성이 흔합니다.
- 락과 “Job 시작” 사이에 크래시가 나면 그 회차가 비거나, 락이 오래 남을 수 있습니다. 락 `lockAtMostFor > 최장 실행시간`이 되도록 잡고, `lockAtLeastFor`로 중복 시작을 억제합니다(준하님 아그작 ShedLock `PT4M`/`PT20S` 사례와 같은 감각).
- 메타 테이블 자체도 같은 DB에 쓰므로, 배치 여러 개가 동시에 돌면 `JobRepository`의 insert·update가 경합합니다 — **배치 메타데이터 DB를 비즈니스 DB와 분리**하거나, 동시에 도는 Job 수를 제한합니다.

### 2.9 chunk size·commit 횟수 튜닝

- 공식 정답은 없습니다. **너무 작으면** chunk마다 커밋·메타데이터 update·네트워크 왕복이 많아 성능↓; **너무 크면** 트랜잭션이 길어져 undo log·락 경합·rollback 비용↑.
- 실측: `BATCH_STEP_EXECUTION`의 `COMMIT_COUNT`, 실행 시간, DB 부하로 100/500/1000을 비교합니다(100~1000이 흔한 시작점).
- `ItemWriter`가 원격 호출을 하는 경우는 chunk를 작게(또는 아예 outbox로 분리).
- `throttleLimit`(멀티스레드)은 Hikari 풀의 `maximumPoolSize`보다 크게 잡지 않습니다.

### 2.10 테스트

```java
@SpringBatchTest                     // JobLauncherTestUtils, JobRepositoryTestUtils, StepScopeTestExecutionListener 등
@SpringBootTest
class SettlementJobTest {

    @Autowired JobLauncherTestUtils jobLauncherTestUtils;

    @Test
    void 정산_실행_후_성공() throws Exception {
        JobParameters params = new JobParametersBuilder()
                .addLocalDate("targetDate", LocalDate.of(2026, 12, 16))
                .addLong("run.id", 1L)
                .toJobParameters();
        JobExecution execution = jobLauncherTestUtils.launchJob(params);
        assertThat(execution.getExitStatus()).isEqualTo(ExitStatus.COMPLETED);
    }

    @Test
    void 실패_input은_skip되고_계속된다() throws Exception {
        JobExecution execution = jobLauncherTestUtils.launchStep("settlementStep");
        StepExecution stepExecution = execution.getStepExecutions().iterator().next();
        assertThat(stepExecution.getSkipCount()).isEqualTo(1);
    }
}
```

- 테스트에서는 `spring.batch.job.enabled=false`로 부팅 시 자동 실행을 끄는 것이 안전합니다.
- 재시작 테스트는 “실패를 유발한 실행 → 같은 `JobParameters`로 다시 실행”으로 검증. `run.id`를 다르게 주면 재시작이 아니라 새 인스턴스가 된다는 점에 주의.

### 2.11 버전 체크 — Spring Boot 3.x의 Batch 5와 Boot 4.0의 Batch 6.0

| 항목 | Spring Batch 5.x (Boot 3.x) | Spring Batch 6.0 (Boot 4.0, 2025-11 GA) |
| --- | --- | --- |
| chunk 선언 | `.chunk(500, transactionManager)` | `.chunk(500).transactionManager(transactionManager)` |
| chunk 실행기 | `TaskletStep`+`ChunkOrientedTasklet` | **`ChunkOrientedStep`**(legacy는 deprecated) |
| retryLimit | 총 시도 횟수(3 → 3번) | 재시도 횟수(3 → 4번 시도) |
| retry 구현 | Spring Retry(stateful, rollback 후 새 tx) | Spring Framework 7 retry(stateless, 같은 tx) |
| 리스너 콜백 | `afterChunk`는 커밋 후 | `afterChunk`는 chunk tx 안(커밋 전) |
| 저장소 설정 | `@EnableBatchProcessing(dataSourceRef=…)` | `@EnableBatchProcessing` + **`@EnableJdbcJobRepository`** |
| 조회/실행 | `JobExplorer`·`JobLauncher` 별도 | `JobRepository`(extends JobExplorer), `JobOperator`(extends JobLauncher) |
| Java | Java 17+ | Java 17+ |

> 프로젝트가 Spring Boot 3.x(=Batch 5.x)라면 왼쪽 컬럼의 API·의미로 설명하는 것이 안전합니다. “Batch 6에서 `retryLimit` 의미가 바뀌었다”를 면접에서 말할 수 있으면 최신 버전 감각을 보여줄 수 있습니다.

---

## 3. 기술 면접 / 실전 예상 질문 & 답변 팁

- **Q. Spring Batch의 Chunk 지향 처리를 설명해 보세요.**
  - **A.** “chunk size만큼 `ItemReader`로 읽어 `ItemProcessor`로 가공하고, `ItemWriter`에 모아 넘긴 뒤 **chunk 단위로 한 트랜잭션으로 커밋**합니다. 예를 들어 500이면 500개마다 커밋하고, 실패하면 그 500개 chunk를 rollback 후 다시 처리합니다. `readCount`·`filterCount`·`writeCount`·skip count가 `StepExecution`에 남아서 재시작·모니터링의 근거가 됩니다.”
- **Q. `@Scheduled`로 직접 for 루프 돌리는 것과 뭐가 다릅니까?**
  - **A.** “Spring Batch는 실행 메타데이터를 `JobRepository`에 남기고, 실패한 Step을 `ExecutionContext`로 이어서 재시작하게 해 줍니다. chunk 단위 트랜잭션·retry/skip 정책·partitioning이 기본 제공됩니다. 반대로 `@Scheduled` 루프는 이 모든 것을 직접 구현해야 하고, 다중 인스턴스에서 중복 실행을 막는 것도 별도 락이 필요합니다(그 부분은 Spring Batch도 마찬가지입니다).”
- **Q. retry와 skip은 어떻게 다르고, 어떤 예외를 어디에 두나요?**
  - **A.** “retry는 데드락·timeout처럼 **일시적**인 장애에, skip은 파싱·유효성처럼 **결정적**인 실패에 둡니다. 5.x는 `retryLimit(3)`이 총 3회 시도, 6.0은 재시도 3회(=총 4회)로 의미가 바뀌었습니다. writer retry는 chunk 전체를 다시 호출하므로 writer가 멱등해야 하고, skip은 데이터를 버리는 일이니 `SkipListener`로 반드시 기록합니다.”
- **Q. “같은 Job을 같은 날짜로 다시 돌리니 already exists and is complete 라고 나옵니다.” 원인과 해결?**
  - **A.** “Job 이름 + `JobParameters`가 같은 `JobInstance`가 이미 `COMPLETED`여서 그렇습니다. 정상적인 재시작(실패한 인스턴스)과 구분해야 합니다 — **다시 실행**하려면 `run.id` 같은 identifying 파라미터를 추가하거나 `RunIdIncrementer`를 붙입니다. `targetDate` 같은 핵심 파라미터는 유지해야 ‘어느 날짜를 재처리했는지’ 추적할 수 있습니다.”
- **Q. 재시작하면 어디서부터 이어지나요? reader가 어디까지 읽었는지 어떻게 압니까?**
  - **A.** “실패한 Step부터 이어서 갑니다. reader가 `ItemStream`을 구현해 `ExecutionContext`에 위치(파일 줄 수, 페이징 키 등)를 `update` 시점에 저장하고, 재시작 때 `open`에서 복원합니다. 커스텀 reader라면 **성공적으로 반환하기 전에 내부 위치를 전진시키면** 재시도에서 item을 잃어버리니 주의합니다.”
- **Q. chunk 안에서 write가 실패해서 retry가 일어나면, 이미 쓴 앞 item들은 어떻게 되나요?**
  - **A.** “5.x는 chunk 트랜잭션을 rollback하고 chunk 전체를 새 트랜잭션에서 다시 실행합니다. 6.0은 같은 트랜잭션 안에서 writer를 다시 호출(stateless retry)합니다. 어느 쪽이든 **writer가 멱등**해야 안전하고, 외부 API·메일은 rollback이 안 되므로 writer에서 직접 호출하지 않습니다. 6.0에서는 JPA flush 실패·aborted transaction처럼 트랜잭션을 깨는 예외는 retry가 아니라 skip으로 선언해야 합니다.”
- **Q. 멀티 인스턴스(Blue/Green)에서 배치가 두 번 도는 것은 Spring Batch 메타데이터가 막아주나요?**
  - **A.** “아닙니다. `JobInstance`는 완료된 인스턴스 중복을 거부하는 것이지 **동시 실행에 대한 분산 락이 아닙니다**. ShedLock(Redis/JDBC), Quartz 클러스터, K8s CronJob `concurrencyPolicy: Forbid` 같은 **스케줄러 단의 단일 실행 보장**이 필요합니다. 락 `lockAtMostFor`는 최장 실행 시간보다 길게, `spring.batch.job.enabled=false`로 부팅 자동 실행은 끕니다.”
- **Q. `@StepScope`는 왜 씁니까?**
  - **A.** “`JobParameters`·`StepExecutionContext`는 Step이 실제로 열릴 때 값이 정해지므로, `@Value("#{jobParameters[...]}")` 같은 **late binding**을 하려면 빈 생성이 Step 시점으로 미뤄져야 합니다. `@StepScope` 빈은 Step마다 새 인스턴스여서 상태 공유도 막습니다. 대신 프록시이고, 테스트에서는 `@SpringBatchTest` 등으로 스코프를 열어 줍니다.”
- **Q. 대용량 데이터를 읽을 때 reader는 어떻게 고릅니까?**
  - **A.** “JPA면 `JpaPagingItemReader`로 페이지 단위로 읽고 `flush`/`clear`로 영속성 컨텍스트를 비웁니다. JDBC면 키 정렬 + cursor(`JdbcCursorItemReader`) 또는 `JdbcPagingItemReader`. cursor는 한 커넥션을 오래 잡으니 Hikari 풀과 함께 봐야 하고, MySQL은 `useCursorFetch=true`+fetchSize가 필요합니다. OFFSET 페이징은 뒤로 갈수록 느려져서 keyset/파티셔닝으로 갑니다.”
- **Q. Spring Batch 6.0에서 바뀐 점을 하나 말해 보세요.**
  - **A.** “새 chunk 모델 `ChunkOrientedStep`이 정식이 되어 `.chunk(500).transactionManager(tm)`으로 선언합니다. retry가 Spring Framework 7 기반 stateless로 바뀌어 `retryLimit`이 **재시도 횟수** 기준이 됐고, `ChunkListener.afterChunk`가 커밋 후 → chunk 트랜잭션 안으로 옮겨졌습니다. `JobRepository`가 `JobExplorer`를, `JobOperator`가 `JobLauncher`를 상속하고 JDBC 설정은 `@EnableJdbcJobRepository`로 분리됐습니다.”
- **Q. 이 경험을 실무 ERP·업무 자동화에 어떻게 연결할 수 있나요?**
  - **A.** “ERP 데이터 이관이나 야간 정산은 대량·재시작·중복 실행 방지가 핵심입니다. chunk 단위 커밋과 `ExecutionContext` 재시작으로 실패한 날짜만 다시 돌리고, `SkipListener`와 메트릭으로 버려진 데이터를 추적하며, ShedLock으로 다중 인스턴스 중복 실행을 막는 구조가 그대로 적용됩니다.”

---

## 참고

- Spring Batch Reference — Chunk-oriented Processing: https://docs.spring.io/spring-batch/reference/step/chunk-oriented-processing.html
- Spring Batch Reference — Configuring Retry Logic(6.0): https://docs.spring.io/spring-batch/reference/step/chunk-oriented-processing/retry-logic.html
- Spring Batch Reference — Configuring Skip Logic: https://docs.spring.io/spring-batch/reference/step/chunk-oriented-processing/configuring-skip.html
- Spring Batch 6.0 Migration Guide(wiki): https://github.com/spring-projects/spring-batch/wiki/Spring-Batch-6.0-Migration-Guide
- Spring Batch 6.0 What's New: https://github.com/spring-projects/spring-batch/blob/v6.0.0/spring-batch-docs/modules/ROOT/pages/whatsnew.adoc
- Spring Blog — Spring Batch 6.0.0 GA is out!(2025-11-19): https://spring.io/blog/2025/11/19/spring-batch-6-0-0-ga/
- Spring Batch 5.0 Reference — Meta-Data Schema: https://docs.spring.io/spring-batch/docs/5.0.x/reference/html/schema-appendix.html
- Spring Batch 5.0 API — `JobOperator.start(String, Properties)` / `JobOperatorFactoryBean`: https://docs.spring.io/spring-batch/docs/5.0.x/api/api/org/springframework/batch/core/launch/support/SimpleJobOperator.html
- Spring Batch Reference — Configuring a Step(commit interval, `StepExecution` counts): https://docs.spring.io/spring-batch/reference/step/step.html

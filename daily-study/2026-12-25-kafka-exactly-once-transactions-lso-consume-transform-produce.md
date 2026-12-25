# [2026-12-25] Kafka Exactly-Once Semantics — 멱등 프로듀서·transactional.id 펜싱부터 LSO·consume-transform-produce와 DB 경계까지

> **한 줄 핵심 요약**: Kafka의 EOS(Exactly-Once Semantics)는 **① 멱등 프로듀서(재시도로 인한 중복·순서 역전 제거)** 위에 **② 트랜잭션(여러 파티션 쓰기와 컨슈머 오프셋 커밋의 원자화)** 을 얹은 두 층 구조입니다. 브로커는 `transactional.id` 기준의 epoch 펜싱과 `__transaction_state` 2단계 커밋으로 트랜잭션을 마무리하고, `read_committed` 컨슈머는 **LSO(Last Stable Offset)** 까지만 읽으면서 aborted-transaction 인덱스로 중단된 트랜잭션의 레코드를 걸러냅니다. 다만 이 보장은 **Kafka → Kafka 구간 안에서만** 성립하므로, DB·외부 API가 끼는 순간 Outbox 패턴과 멱등 소비(2026-11-16 노트)가 여전히 필요합니다.

> 전제: 파티션·오프셋·컨슈머 그룹·리밸런싱 같은 Kafka 기본 개념은 [`2026-11-16-kafka-messaging-and-consumer-groups.md`](2026-11-16-kafka-messaging-and-consumer-groups.md)에서 다뤘으므로, 이 노트는 그 위에 얹히는 트랜잭션 계층에 집중합니다.

---

## 1. 개념 및 동작 원리

### 1.1 EOS를 두 층으로 쪼개서 보기

면접에서 "Kafka EOS가 어떻게 동작하나요?"를 물으면 대부분 트랜잭션만 떠올리는데, 실제로는 아래 두 층이 **서로 다른 문제**를 해결합니다.

| 층 | 해결하는 문제 | 핵심 메커니즘 | 보장 범위 |
| --- | --- | --- | --- |
| **멱등 프로듀서** (idempotent producer) | 프로듀서 재시도로 인한 **파티션 내 중복 기록·순서 역전** | `(producerId, epoch, 파티션별 sequence)`를 배치에 붙이고 브로커가 중복·역전 시퀀스를 거부 | 파티션 1개, 프로듀서 1세션 |
| **트랜잭션** (transactions) | **여러 파티션 쓰기 + 컨슈머 오프셋 커밋**의 전부 또는 전무 | `transactional.id`→PID 매핑, epoch 펜싱, Transaction Coordinator, 커밋/중단 마커 | Kafka 클러스터 내부, 여러 파티션·토픽 |

- **멱등 프로듀서**: Kafka 3.0부터 `enable.idempotence=true`가 기본값입니다. 프로듀서는 `InitProducerId`로 PID(producer id)를 받고, 파티션별로 배치에 `baseSequence`를 매겨 전송합니다. 브로커는 파티션별 프로듀서 상태에서 **최근 5개 배치의 시퀀스**를 기억하고, 이미 받은 시퀀스의 재전송은 중복으로 보고 버리며, 시퀀스가 건너뛰거나 뒤집히면 `OutOfOrderSequenceException`을 냅니다. 전제 조건은 `acks=all`, `retries>0`, `max.in.flight.requests.per.connection<=5`(기본값 5)입니다.
- **트랜잭션**: `transactional.id`를 설정하는 순간 멱등성은 암묵적으로 켜지고, 여기에 **다중 파티션 원자성**과 **오프셋 원자 커밋**이 추가됩니다. Kafka 0.11.0(2017, KIP-98)에서 도입됐습니다.
- 정리하면, **"재시도 중복 제거"는 멱등 프로듀서**, **"여러 기록의 전부 아니면 전무"는 트랜잭션**입니다. 이 둘을 구분해 말하는 것이 1차 관문입니다.

### 1.2 `transactional.id`와 펜싱 — 좀비 프로듀서를 막는 장치

`transactional.id`는 **프로듀서 인스턴스가 아니라 "논리적 작업 단위"에 붙는 영구적인 이름**입니다. 재시작해도 같은 이름을 쓰면 브로커가 같은 프로듀서로 인식해 이전 트랜잭션을 이어받거나 정리할 수 있습니다.

```text
hash(transactional.id) % 50  →  __transaction_state 파티션 P
                                    │
                          P의 리더 브로커 = 이 transactional.id의 Transaction Coordinator
```

- `initTransactions()`가 `InitProducerIdRequest`를 보내면 코디네이터는 해당 `transactional.id`의 기존 PID·epoch을 보고 **epoch을 1 올려** 새 PID 매핑을 내려줍니다.
- 같은 `transactional.id`로 **옛 인스턴스가 아직 살아 있으면**, 옛 인스턴스의 다음 요청(produce 또는 `EndTxn`)은 낡은 epoch으로 거부되어 `ProducerFencedException`을 받습니다. 이것이 **펜싱(fencing)** 이고, 네트워크가 느려 뒤늦게 도착한 좀비 프로듀서의 쓰기·커밋이 새 인스턴스의 트랜잭션을 오염시키지 못하게 합니다.
- 그래서 **동시에 살아 있는 두 프로세스가 같은 `transactional.id`를 쓰면 서로를 계속 펜싱**하며 둘 다 실패합니다. 반대로 인스턴스마다 다른 id를 쓰면 옛 인스턴스가 펜싱되지 않으므로, 실무에서는 `서비스명-파드명`(StatefulSet 슬롯)처럼 **동시 실행 인스턴스 수만큼 고유하고 재시작 시에는 다시 쓰는** 이름을 씁니다. Spring Kafka의 `KafkaTransactionManager`는 `transactionalIdPrefix`에 리스너 스레드별 접미사를 붙여 이 문제를 대신 처리합니다.
- 코디네이터는 `transactional.id`가 `transactional.id.expiration.ms`(기본 7일) 동안 아무 상태 갱신이 없으면 매핑을 만료시킵니다. 만료 후 같은 id로 다시 init하면 새 PID가 발급됩니다(PID가 바뀌어도 무방 — id→PID 매핑이 정본).

### 1.3 트랜잭션 라이프사이클과 2단계 커밋

```text
Producer                        Transaction Coordinator            데이터 파티션(P0, P1)
   │ initTransactions() ──────────► InitProducerIdRequest ─► epoch++, PID 발급
   │ beginTransaction()   [클라이언트 내부 상태 전환만, RPC 없음]
   │ send(rec→P0) ───(트랜잭션 내 첫 쓰기)──► AddPartitionsToTxn ──► 상태: Ongoing
   │ send(rec→P1) ─── 자동으로 같은 트랜잭션에 등록
   │ sendOffsetsToTransaction(offsets, groupMetadata) ─► TxnOffsetCommit (LSO 뒤에 숨김)
   │ commitTransaction() ─────────► EndTxnRequest(COMMIT)
   │                                 1. __transaction_state에 PREPARE_COMMIT 기록
   │                                 2. 각 파티션 리더에 WriteTxnMarkers ──► P0, P1 끝에 COMMIT 마커 append
   │                                 3. __transaction_state에 COMPLETE_COMMIT 기록
   │ ◄──────────────────────────── EndTxnResponse
```

- **트랜잭션 상태는 `__transaction_state` 내부 토픽**에 저장됩니다. 기본값은 파티션 50, 복제 계수 3, `min.insync.replicas=2`, `cleanup.policy=compact`입니다. 프로듀서당 하나의 코디네이터(그 파티션의 리더)가 담당하므로, **한 `__transaction_state` 파티션이 불능이면 거기 매핑된 모든 `transactional.id`의 트랜잭션이 멈춥니다.**
- **마커(control batch)** 는 데이터 파티션 로그 끝에 append되는 특수 레코드(`COMMIT`/`ABORT`)로, 비즈니스 메시지와 같은 오프셋 공간을 차지하지만 애플리케이션에는 노출되지 않습니다. 마커에는 코디네이터 epoch이 실려, 리더 교체 이후 옛 코디네이터가 보낸 마커는 거부됩니다.
- 코디네이터가 `PREPARE_COMMIT`까지 쓰고 죽으면 새 코디네이터(파티션 리더)가 상태를 읽어 마커 쓰기를 이어서 완료합니다. **"의도 기록 → 마커 전파 → 완료 기록"** 순서라, 어느 시점에 장애가 나도 결국 모든 파티션에 같은 결정(COMMIT 또는 ABORT)이 내려집니다.
- **타임아웃**: `transaction.timeout.ms` 기본 **60,000ms(60초)**, 브로커 상한 `transaction.max.timeout.ms` 기본 **900,000ms(15분)**. 초과 요청은 `initTransactions()` 시점에 `InvalidTxnTimeoutException`으로 거부됩니다. 타임아웃은 `beginTransaction()`이 아니라 **트랜잭션에 첫 파티션이 등록된 시점**부터 셉니다. 시간이 지나면 코디네이터가 **스스로 ABORT 마커를 씁니다** → 늦게 `commitTransaction()`을 부르면 실패하고, 다음 poll에서 같은 배치를 다시 처리하게 됩니다.
- **KIP-890(Transactions Server-Side Defense)**: 구 프로토콜은 프로듀서가 `AddPartitionsToTxn`을 빼먹거나 지연된 요청이 뒤늦게 도착하면 "걸린(hanging) 트랜잭션"이나 이전 트랜잭션 레코드가 다음 트랜잭션에 섞이는 문제가 있었습니다. **1부(Kafka 3.6)** 는 트랜잭션에 등록되지 않은 파티션 쓰기를 브로커가 거부하고(기본 활성), **2부(Kafka 4.0, `transaction.version=2`)** 는 **커밋/중단 때마다 프로듀서 epoch을 올려** 트랜잭션을 `(PID, epoch)` 쌍으로 유일하게 식별합니다. 4.0 이상 클라이언트와 브로커에서 기본 활성화됩니다.

### 1.4 `read_committed`와 LSO — 컨슈머가 보는 트랜잭션

컨슈머의 `isolation.level` **기본값은 `read_uncommitted`** 입니다. 트랜잭션 프로듀서가 보낸 데이터를 커밋된 것만 받으려면 **컨슈머 쪽에 `isolation.level=read_committed`를 명시해야 합니다**(Kafka Streams의 EOS 모드는 자동 설정).

- 브로커는 파티션별로 **LSO(Last Stable Offset)** 를 계산합니다.

```text
LSO = min(highWatermark, firstUnstableOffset)
      firstUnstableOffset = 아직 결정되지 않았거나(open) 결정됐지만 마커가 아직 HW 아래인 가장 이른 트랜잭션의 첫 오프셋
```

- `read_committed` 컨슈머의 fetch는 **LSO를 넘지 못합니다**. 즉 앞쪽에 커밋되지 않은 트랜잭션이 하나 열려 있으면, 그 뒤에 이미 커밋된 일반 메시지까지 **같은 파티션에서는 읽히지 않습니다**(파티션 내 순서 보장의 대가).
- 중단(ABORT)된 트랜잭션의 레코드는 로그에 **물리적으로 남아 있습니다**. 브로커는 세그먼트별 **aborted-transaction 인덱스**에 `(PID, firstOffset, lastOffset, lastStableOffset)`를 기록하고, fetch 응답에 `AbortedTransaction` 목록을 실어 보냅니다. 컨슈머는 이 목록을 보고 해당 PID의 배치를 **클라이언트에서 걸러냅니다**. 원본이 retention/compaction으로 지워질 때까지 용량은 잡아먹습니다.
- 결과적으로 `read_committed` 컨슈머가 받는 오프셋에는 **구멍**이 생깁니다(중단된 레코드 + 마커). "받은 레코드의 offset이 연속이다"라는 가정을 쓰면 안 됩니다.
- `read_committed` 컨슈머에서 `endOffsets()`·`seekToEnd()`·`records-lag-max` 같은 지표는 **LSO 기준**으로 계산됩니다. 그래서 열린 트랜잭션이 LSO를 붙잡고 있으면 **컨슈머 lag 지표는 0인데 처리량은 0**인 상태가 될 수 있습니다. 이 "hanging transaction"은 모니터링에서 브로커의 `LogEndOffset - LSO`를 따로 봐야 보입니다(Kafka 3.6+ KIP-890 1부, 4.0 2부가 이런 상황 자체를 줄입니다).

### 1.5 consume-transform-produce — 오프셋을 트랜잭션에 묶는다

EOS의 대표 시나리오는 "입력 토픽을 읽고 → 변환해서 → 출력 토픽에 쓰고 → 입력 오프셋을 커밋"을 한 원자 단위로 만드는 것입니다.

```text
[입력 토픽 order.created] ──poll──► 변환 ──send──► [출력 토픽 order.enriched]
                                    └── sendOffsetsToTransaction(offsets, groupMetadata) ──► __consumer_offsets(아직 숨김)
                                    └── commitTransaction ──► 출력 레코드와 오프셋이 함께 노출
```

- **핵심 API**: `producer.sendOffsetsToTransaction(Map<TopicPartition, OffsetAndMetadata> offsets, ConsumerGroupMetadata groupMetadata)`. 커밋하는 오프셋은 "마지막으로 처리한 오프셋 + 1", 즉 **다음에 읽을 오프셋**입니다(`consumer.position(tp)` 또는 `records.nextOffset(tp)`).
- 오프셋은 컨슈머 그룹 코디네이터가 `__consumer_offsets`에 쓰지만, 트랜잭션의 COMMIT 마커가 그 파티션에 도착하기 전까지 **커밋된 오프셋처럼 보이지 않습니다**(LSO 게이트). 트랜잭션이 중단되면 오프셋 커밋도 무시됩니다.
- **읽기 자체는 at-least-once**입니다. 정확히 한 번이 되는 것은 **"출력 노출 + 입력 오프셋 전진"이 한 단위로 일어나는 것**입니다. 처리 중 예외·크래시로 트랜잭션이 중단되면 출력은 사라지고 오프셋도 전진하지 않아 같은 입력을 다시 읽습니다. 체인의 다음 트랜잭션은 `read_committed`로 앞 트랜잭션의 커밋된 출력만 읽으므로, 트랜잭션을 이어 붙이면 파이프라인 전체가 EOS가 됩니다.
- **KIP-447(EOS v2, Kafka 2.5)**: 예전(EOS v1)에는 좀비 인스턴스가 오프셋을 커밋하지 못하게 하려고 **입력 파티션마다 트랜잭셔널 프로듀서를 하나씩**(`transactional.id`를 파티션에 묶음) 둬야 했습니다. KIP-447은 `sendOffsetsToTransaction`에 **컨슈머 그룹 메타데이터(groupId, generation, memberId)** 를 함께 넘겨, 그룹 코디네이터가 **낡은 generation의 오프셋 커밋을 거부**하게 합니다. 덕분에 인스턴스당 프로듀서 하나로 충분해졌고, Kafka Streams에서 `exactly_once_beta`(2.6) → **`exactly_once_v2`(3.0)** 로 이름이 정리됐습니다(구 `exactly_once`는 별칭이고 4.0에서 제거). 손으로 파이프라인을 짤 때도 **반드시 `consumer.groupMetadata()`를 넘기는 오버로드**를 써야 합니다.
- **실패 시나리오 정리**:

| 상황 | 결과 |
| --- | --- |
| `commitTransaction()` 전에 프로세스 크래시 | 트랜잭션은 타임아웃 또는 재기동 시 펜싱으로 중단. 출력 비노출, 오프셋 미전진 → 재처리 |
| `commitTransaction()` 성공 직후, 다음 poll 전 크래시 | 오프셋이 트랜잭션과 함께 커밋됨 → 재처리 없음 |
| 처리 도중 리밸런싱으로 파티션 상실 | 새 멤버가 이어받음. 옛 멤버의 `TxnOffsetCommit`은 generation 불일치로 거부(EOS v2) |
| 같은 `transactional.id` 새 인스턴스가 기동 | 옛 인스턴스의 다음 요청이 `ProducerFencedException` → 옛 인스턴스는 close 후 종료 |

### 1.6 Kafka Streams에서의 EOS

Kafka Streams는 `processing.guarantee=exactly_once_v2`(기본값 `at_least_once`, 브로커 2.5+ 필요)로 EOS를 켭니다.

- Streams가 내부적으로 강제하는 설정: 컨슈머 `isolation.level=read_committed`, 프로듀서 `enable.idempotence=true`, 스트림 스레드별 고유 `transactional.id`(사용자가 지정해도 무시).
- `commit.interval.ms` 기본값이 `at_least_once`는 30초, **`exactly_once_v2`는 100ms**로 바뀝니다. 트랜잭션을 빨리 닫아야 open transaction이 LSO를 붙잡지 않기 때문입니다(대신 커밋 RPC가 그만큼 늘어납니다). Streams의 `transaction.timeout.ms` 기본값도 10초입니다.
- 공식 문서 권고: **복제 계수 3 미만이면 EOS가 사실상 무효**가 됩니다. `__transaction_state`, `__consumer_offsets`, Streams 내부 토픽, 사용자 토픽 모두 `replication.factor=3` + `min.insync.replicas=2`를 권장합니다.

### 1.7 EOS의 경계 — DB가 끼는 순간

Kafka 트랜잭션은 **Kafka만** 원자화합니다. DB 트랜잭션(JDBC `DataSourceTransactionManager`)이나 외부 HTTP 호출은 여기에 참여하지 못합니다.

| 패턴 | 원자 범위 | 한 줄 정리 |
| --- | --- | --- |
| 트랜잭셔널 프로듀서(EOS) | Kafka 토픽·파티션·컨슈머 오프셋 | consume-transform-produce 구간 전용 |
| Transactional Outbox + 릴레이 | DB 커밋과 이벤트 적재 | **DB + Kafka**는 이쪽이 정답(2026-11-25 노트) |
| Saga + 보상 트랜잭션 | 여러 서비스·외부 시스템 | 롤백 대신 보상, 격리성 없음 |
| 2PC/XA | DB 포함 가능 | Kafka는 XA 미지원, 확장성·가용성 문제로 실무 배제 |

Spring Kafka에서 `KafkaTransactionManager`를 컨테이너에 붙이면 "Kafka 트랜잭션"은 관리되고, DB `@Transactional`을 리스너에 함께 붙이면 두 트랜잭션은 **동기화(커밋 순서 보장)** 될 뿐 **원자적이지 않습니다**. DB 커밋 후 Kafka 커밋이 실패하면 예외가 던져지지만(Spring Kafka 2.5.17/2.6.12/2.7.9/2.8.0부터) DB는 이미 커밋된 상태입니다. 과거의 `ChainedKafkaTransactionManager`도 2.7에서 deprecated됐고, 공식 문서도 컨테이너 `KafkaTransactionManager` + 리스너 `@Transactional` 조합으로 안내하지만 이 역시 완전한 원자성은 아닙니다. **DB와 Kafka를 함께 "정확히 한 번" 만들려면 Outbox + 멱등 컨슈머**입니다.

---

## 2. 실무 적용 — 코드

```text
# 환경
Java 21 (LTS) / Spring Boot 3.2.5 / spring-kafka 3.2.0
Apache Kafka 3.8.x (KRaft, 브로커 3대) / 클라이언트 kafka-clients 3.8.x
MySQL 8.0 / Gradle 8.7
```

```groovy
// build.gradle
plugins {
    id 'java'
    id 'org.springframework.boot' version '3.2.5'
    id 'io.spring.dependency-management' version '1.1.4'
}

java { toolchain { languageVersion = JavaLanguageVersion.of(21) } }

dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-web'
    implementation 'org.springframework.boot:spring-boot-starter-data-jpa'
    implementation 'org.springframework.kafka:spring-kafka'          // KafkaTemplate, @KafkaListener, KafkaTransactionManager
    runtimeOnly 'com.mysql:mysql-connector-j'
    compileOnly 'org.projectlombok:lombok'
    annotationProcessor 'org.projectlombok:lombok'
    testImplementation 'org.springframework.kafka:spring-kafka-test' // EmbeddedKafka
}
```

### 2.1 순수 Kafka 클라이언트 — consume-transform-produce

```java
// src/main/java/com/example/order/stream/OrderEnrichmentPipeline.java
package com.example.order.stream;

import org.apache.kafka.clients.consumer.ConsumerConfig;
import org.apache.kafka.clients.consumer.ConsumerRecord;
import org.apache.kafka.clients.consumer.ConsumerRecords;
import org.apache.kafka.clients.consumer.KafkaConsumer;
import org.apache.kafka.clients.consumer.OffsetAndMetadata;
import org.apache.kafka.clients.producer.KafkaProducer;
import org.apache.kafka.clients.producer.ProducerConfig;
import org.apache.kafka.clients.producer.ProducerRecord;
import org.apache.kafka.common.TopicPartition;
import org.apache.kafka.common.errors.AuthorizationException;
import org.apache.kafka.common.errors.KafkaException;
import org.apache.kafka.common.errors.OutOfOrderSequenceException;
import org.apache.kafka.common.errors.ProducerFencedException;
import org.apache.kafka.common.serialization.StringDeserializer;
import org.apache.kafka.common.serialization.StringSerializer;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import java.time.Duration;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
import java.util.Properties;

public class OrderEnrichmentPipeline implements AutoCloseable {

    private static final Logger log = LoggerFactory.getLogger(OrderEnrichmentPipeline.class);
    private static final String INPUT_TOPIC = "order.created.v1";
    private static final String OUTPUT_TOPIC = "order.enriched.v1";

    private final KafkaProducer<String, String> producer;
    private final KafkaConsumer<String, String> consumer;
    private final String transactionalId;

    public OrderEnrichmentPipeline(String bootstrapServers,
                                   String transactionalId,   // 인스턴스마다 고유 — 예: "order-enricher-" + HOSTNAME
                                   String groupId) {
        this.transactionalId = transactionalId;

        Properties producerProps = new Properties();
        producerProps.put(ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, bootstrapServers);
        producerProps.put(ProducerConfig.TRANSACTIONAL_ID_CONFIG, transactionalId); // 펜싱의 기준
        producerProps.put(ProducerConfig.ENABLE_IDEMPOTENCE_CONFIG, true);          // transactional.id 지정 시 암묵 적용
        producerProps.put(ProducerConfig.ACKS_CONFIG, "all");                       // 멱등성 전제
        producerProps.put(ProducerConfig.TRANSACTION_TIMEOUT_CONFIG, 30_000);       // 기본 60초. 한 배치 처리시간보다 넉넉히
        producerProps.put(ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG, StringSerializer.class.getName());
        producerProps.put(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG, StringSerializer.class.getName());
        this.producer = new KafkaProducer<>(producerProps);
        // PID·epoch 발급. 같은 transactional.id의 이전 인스턴스는 여기서부터 낡은 epoch으로 펜싱된다.
        this.producer.initTransactions();

        Properties consumerProps = new Properties();
        consumerProps.put(ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG, bootstrapServers);
        consumerProps.put(ConsumerConfig.GROUP_ID_CONFIG, groupId);
        consumerProps.put(ConsumerConfig.ENABLE_AUTO_COMMIT_CONFIG, false);         // 오프셋은 트랜잭션으로 커밋
        consumerProps.put(ConsumerConfig.ISOLATION_LEVEL_CONFIG, "read_committed"); // 기본은 read_uncommitted
        consumerProps.put(ConsumerConfig.AUTO_OFFSET_RESET_CONFIG, "earliest");
        consumerProps.put(ConsumerConfig.MAX_POLL_RECORDS_CONFIG, 100);             // 배치 크기로 타임아웃 안전 확보
        consumerProps.put(ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class.getName());
        consumerProps.put(ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class.getName());
        this.consumer = new KafkaConsumer<>(consumerProps);
    }

    public void run(Duration pollTimeout) {
        consumer.subscribe(List.of(INPUT_TOPIC));

        while (!Thread.currentThread().isInterrupted()) {
            ConsumerRecords<String, String> records = consumer.poll(pollTimeout);
            if (records.isEmpty()) {
                continue;
            }

            producer.beginTransaction(); // 클라이언트 상태 전환만. 브로커 RPC는 첫 send 때 나간다.
            try {
                for (ConsumerRecord<String, String> record : records) {
                    producer.send(new ProducerRecord<>(OUTPUT_TOPIC, record.key(), enrich(record.value())));
                }

                Map<TopicPartition, OffsetAndMetadata> offsets = new HashMap<>();
                for (TopicPartition partition : records.partitions()) {
                    // 커밋하는 값은 "다음에 읽을 오프셋" = 마지막 처리 오프셋 + 1.
                    // consumer.position(tp) 대신 records.nextOffset(tp)를 써도 같은 값이고 원격 조회가 없다.
                    offsets.put(partition, new OffsetAndMetadata(consumer.position(partition)));
                }
                // EOS v2(KIP-447): groupMetadata를 넘겨야 그룹 코디네이터가 낡은 generation을 거부한다.
                producer.sendOffsetsToTransaction(offsets, consumer.groupMetadata());

                producer.commitTransaction();
            } catch (ProducerFencedException | OutOfOrderSequenceException | AuthorizationException e) {
                // 재시도로 복구할 수 없는 오류 — 같은 프로듀서를 계속 쓰면 무한 실패한다.
                // 프로듀서를 닫고 프로세스를 종료해 오케스트레이터가 새로 기동하게 한다.
                log.error("fatal transaction error. closing pipeline. transactionalId={}", transactionalId, e);
                producer.close();
                throw e;
            } catch (KafkaException e) {
                // 일시적 오류(타임아웃, 브로커 리더 이동 등) — 중단하고 같은 배치를 다음 poll에서 다시 처리한다.
                log.warn("transaction aborted, will reprocess. transactionalId={}", transactionalId, e);
                producer.abortTransaction();
            }
        }
    }

    private String enrich(String payload) {
        return payload + ",processedAt=" + System.currentTimeMillis();
    }

    @Override
    public void close() {
        consumer.close();
        producer.close();
    }
}
```

> `ProducerFencedException`·`OutOfOrderSequenceException`·`AuthorizationException`은 `KafkaException`의 하위 타입이므로 catch 블록은 **반드시 위의 구체 예외가 먼저** 와야 합니다. `InvalidProducerEpochException`은 Kafka 2.5(KIP-360) 이후 클라이언트가 epoch 재발급으로 스스로 복구하지만, 반복된다면 다른 인스턴스가 같은 `transactional.id`를 쓰고 있는지부터 확인해야 합니다.

### 2.2 Spring Kafka — `KafkaTransactionManager` + 트랜잭션 리스너 컨테이너

```yaml
# src/main/resources/application.yml (발췌)
spring:
  kafka:
    bootstrap-servers: kafka1:9092,kafka2:9092,kafka3:9092
    consumer:
      group-id: order-enrichment
      enable-auto-commit: false
      auto-offset-reset: earliest
      max-poll-records: 100
      key-deserializer: org.apache.kafka.common.serialization.StringDeserializer
      value-deserializer: org.apache.kafka.common.serialization.StringDeserializer
      properties:
        isolation.level: read_committed       # 반드시 명시
        max.poll.interval.ms: 300000

app:
  kafka:
    tx-id-prefix: order-enrichment-tx-       # DefaultKafkaProducerFactory가 스레드별 접미사를 붙인다
```

```java
// src/main/java/com/example/order/config/KafkaTransactionConfig.java
package com.example.order.config;

import org.apache.kafka.clients.producer.ProducerConfig;
import org.apache.kafka.common.serialization.StringSerializer;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.kafka.core.DefaultKafkaProducerFactory;
import org.springframework.kafka.core.KafkaTemplate;
import org.springframework.kafka.core.ProducerFactory;
import org.springframework.kafka.transaction.KafkaTransactionManager;

import java.util.HashMap;
import java.util.Map;

@Configuration
public class KafkaTransactionConfig {

    @Bean
    public ProducerFactory<String, String> transactionalProducerFactory(
            @Value("${spring.kafka.bootstrap-servers}") String bootstrapServers,
            @Value("${app.kafka.tx-id-prefix}") String txIdPrefix) {

        Map<String, Object> props = new HashMap<>();
        props.put(ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, bootstrapServers);
        props.put(ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG, StringSerializer.class.getName());
        props.put(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG, StringSerializer.class.getName());
        props.put(ProducerConfig.ACKS_CONFIG, "all");
        props.put(ProducerConfig.TRANSACTION_TIMEOUT_CONFIG, 30_000);

        DefaultKafkaProducerFactory<String, String> factory = new DefaultKafkaProducerFactory<>(props);
        // 컨테이너 스레드마다 프로듀서가 하나씩 만들어지므로, 접두사 뒤에 스레드별 접미사가 붙어
        // 동시 실행 중인 프로듀서끼리 같은 transactional.id로 서로를 펜싱하지 않는다.
        factory.setTransactionIdPrefix(txIdPrefix);
        return factory;
    }

    // KafkaTemplate은 반드시 트랜잭션 프로듀서 팩토리와 같은 것을 써야 트랜잭션에 참여한다.
    @Bean
    public KafkaTemplate<String, String> transactionalKafkaTemplate(
            ProducerFactory<String, String> transactionalProducerFactory) {
        return new KafkaTemplate<>(transactionalProducerFactory);
    }

    @Bean
    public KafkaTransactionManager<String, String> kafkaTransactionManager(
            ProducerFactory<String, String> transactionalProducerFactory) {
        return new KafkaTransactionManager<>(transactionalProducerFactory);
    }
}
```

```java
// src/main/java/com/example/order/config/KafkaListenerConfig.java
package com.example.order.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.kafka.config.ConcurrentKafkaListenerContainerFactory;
import org.springframework.kafka.core.ConsumerFactory;
import org.springframework.kafka.transaction.KafkaTransactionManager;

@Configuration
public class KafkaListenerConfig {

    /**
     * 트랜잭션 리스너 컨테이너:
     * 리스너 진입 전에 Kafka 트랜잭션을 시작하고, 정상 반환 시
     * producer.sendOffsetsToTransaction() → commitTransaction() 순으로 마무리한다.
     * 리스너가 예외를 던지면 트랜잭션을 롤백하고 컨슈머를 해당 레코드로 되감는다.
     */
    @Bean
    public ConcurrentKafkaListenerContainerFactory<String, String> transactionalListenerContainerFactory(
            ConsumerFactory<String, String> consumerFactory,
            KafkaTransactionManager<String, String> kafkaTransactionManager) {

        var factory = new ConcurrentKafkaListenerContainerFactory<String, String>();
        factory.setConsumerFactory(consumerFactory);
        factory.setConcurrency(3); // 파티션 수 이하
        factory.getContainerProperties().setTransactionManager(kafkaTransactionManager);
        return factory;
    }
}
```

```java
// src/main/java/com/example/order/consumer/OrderEnrichmentListener.java
package com.example.order.consumer;

import org.apache.kafka.clients.consumer.ConsumerRecord;
import org.springframework.kafka.annotation.KafkaListener;
import org.springframework.kafka.core.KafkaTemplate;
import org.springframework.stereotype.Component;

@Component
public class OrderEnrichmentListener {

    private static final String OUTPUT_TOPIC = "order.enriched.v1";

    private final KafkaTemplate<String, String> transactionalKafkaTemplate;

    public OrderEnrichmentListener(KafkaTemplate<String, String> transactionalKafkaTemplate) {
        this.transactionalKafkaTemplate = transactionalKafkaTemplate;
    }

    @KafkaListener(
            topics = "order.created.v1",
            groupId = "order-enrichment",
            containerFactory = "transactionalListenerContainerFactory")
    public void onMessage(ConsumerRecord<String, String> record) {
        // send()는 현재 트랜잭션에 참여한다. 반환값(Future)은 커밋 후에야 완료되므로 여기서 get()으로 기다리지 않는다.
        transactionalKafkaTemplate.send(OUTPUT_TOPIC, record.key(), enrich(record.value()));
        // 정상 반환 → 컨테이너가 오프셋 포함 커밋. 예외 → 롤백 + 재처리.
    }

    private String enrich(String payload) {
        return payload + ",processedAt=" + System.currentTimeMillis();
    }
}
```

- 컨테이너에 `KafkaTransactionManager`를 붙이면 리스너를 `@Transactional("kafkaTransactionManager")`로 감쌀 필요가 없습니다(컨테이너가 시작·커밋을 담당). `@Transactional`을 함께 붙이면 그건 기본 트랜잭션 매니저(DB)용 **별개의 트랜잭션**입니다.
- **주의**: Spring Kafka 문서 기준 `@RetryableTopic`(비블로킹 재시도)은 **컨테이너 트랜잭션과 함께 쓸 수 없습니다**. 리스너가 예외를 던지면 컨테이너 트랜잭션 커밋이 먼저 성공해버려 레코드가 재시도 토픽으로 넘어갑니다. 트랜잭션 리스너에서는 `DefaultErrorHandler`(블로킹 재시도)나 `abortTransaction` 후 재처리로 설계합니다.

### 2.3 DB가 끼면 — Outbox로 경계를 옮긴다

```java
// src/main/java/com/example/order/service/OrderService.java
package com.example.order.service;

import com.example.order.domain.Order;
import com.example.order.domain.OutboxEvent;
import com.example.order.repository.OrderRepository;
import com.example.order.repository.OutboxRepository;
import com.example.order.web.OrderRequest;
import com.fasterxml.jackson.core.JsonProcessingException;
import com.fasterxml.jackson.databind.ObjectMapper;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
@RequiredArgsConstructor
public class OrderService {

    private static final String TOPIC = "order.created.v1";

    private final OrderRepository orderRepository;
    private final OutboxRepository outboxRepository;
    private final ObjectMapper objectMapper;

    /**
     * DB 트랜잭션과 Kafka 트랜잭션은 같은 2PC에 참여할 수 없다.
     * "주문 저장 + 이벤트 적재"만 DB 트랜잭션으로 원자화하고,
     * Kafka 발행은 릴레이(폴링 스케줄러 또는 Debezium CDC)가 맡는다.
     * 릴레이는 최소 1회 발행하므로 컨슈머는 messageId 기준 멱등 처리(2026-11-16 노트 2.3)를 유지한다.
     */
    @Transactional
    public void createOrder(OrderRequest request) {
        Order order = orderRepository.save(Order.from(request));
        outboxRepository.save(OutboxEvent.of(
                TOPIC,
                String.valueOf(order.getId()),
                toJson(order)));
    }

    private String toJson(Order order) {
        try {
            return objectMapper.writeValueAsString(order);
        } catch (JsonProcessingException e) {
            throw new IllegalStateException("order payload serialization failed", e);
        }
    }
}
```

> 반대로 "DB가 필요 없는 Kafka → Kafka 변환 홉"은 이 노트의 2.1~2.2절 EOS를 그대로 쓰면 됩니다. 파이프라인이 `Kafka EOS → Outbox → DB`로 이어져도, 각 경계에서 최소 1회가 깨지지 않도록 **컨슈머 멱등 키**는 항상 유지합니다.

---

## 3. 실무 주의사항 (Edge Cases · 동시성 · 트랜잭션)

### 3.1 "정확히 한 번"이 성립하기 위한 설정 체크리스트

| 위치 | 설정 | 값 | 비고 |
| --- | --- | --- | --- |
| 프로듀서 | `transactional.id` | 인스턴스별 고유·재시작 시 재사용 | 설정 즉시 `enable.idempotence=true` 암묵 적용 |
| 프로듀서 | `acks` | `all` | 멱등성·트랜잭션 전제 |
| 프로듀서 | `max.in.flight.requests.per.connection` | ≤ 5(기본 5) | 초과 시 멱등성 보장 깨짐 |
| 프로듀서 | `transaction.timeout.ms` | 30,000~60,000 | 브로커 `transaction.max.timeout.ms`(기본 900,000) 이하 |
| 브로커/토픽 | `replication.factor` / `min.insync.replicas` | 3 / 2 | 3 미만이면 EOS "사실상 무효"(Streams 공식 문서) |
| 브로커 | `transaction.state.log.{num.partitions,replication.factor,min.isr}` | 50 / 3 / 2 | 생성 후 파티션 수 변경 불가 |
| 브로커 | `unclean.leader.election.enable` | `false` | 동기화 안 된 복제본 승격 방지 |
| 컨슈머 | `isolation.level` | `read_committed` | **기본값 `read_uncommitted`** — 명시 필수 |
| 컨슈머 | `enable.auto.commit` | `false` | 오프셋은 `sendOffsetsToTransaction`으로만 |
| 컨슈머 | `group.id` | 필수 | 오프셋을 트랜잭션으로 커밋하려면 그룹 메타데이터 필요 |
| Streams | `processing.guarantee` | `exactly_once_v2` | 브로커 2.5+ |

### 3.2 자주 터지는 함정

1. **컨슈머에 `read_committed`를 안 걸었다.** 기본값이 `read_uncommitted`라 중단될 트랜잭션의 레코드까지 보이고, 그 오프셋까지 커밋해버리면 트랜잭션이 중단돼도 이미 하류로 새어 나갑니다. EOS는 **프로듀서 + 컨슈머 양쪽**이 짝을 맞춰야 성립합니다.
2. **`transactional.id`를 여러 인스턴스가 공유한다.** 배포 중 두 파드가 같은 id로 붙으면 서로를 펜싱해 트랜잭션이 계속 `ProducerFencedException`으로 실패합니다. 수동 클라이언트는 파드명·호스트명을 id에 넣고, Spring Kafka는 `DefaultKafkaProducerFactory.setTransactionIdPrefix`로 스레드별 id를 분리합니다.
3. **처리 시간 > `transaction.timeout.ms`.** 기본 60초는 트랜잭션에 **첫 파티션이 등록된 시점**부터 셉니다. 큰 배치 + 느린 외부 API 호출이 섞이면 코디네이터가 먼저 중단(ABORT)하고, 뒤늦은 `commitTransaction()`은 실패해 같은 배치를 다시 처리합니다. 완화: `max.poll.records`를 줄이고, 타임아웃을 늘리되 브로커 상한(15분) 이하로, 외부 호출은 트랜잭션 밖으로 빼냅니다.
4. **열린 트랜잭션이 LSO를 막는다(hanging transaction).** 오래 열린 트랜잭션 하나가 같은 파티션의 `read_committed` 컨슈머 전체를 멈춥니다. 게다가 `records-lag-max`는 LSO 기준이라 **lag가 0으로 보이는데 처리량은 0**인 착시가 생깁니다. 브로커의 `LogEndOffset - LSO`를 모니터링하고, Kafka 3.6+(KIP-890 1부)·4.0(2부, `transaction.version=2`)으로 올려 "등록 안 된 파티션 쓰기·지연된 이전 트랜잭션 쓰기"를 서버에서 막습니다.
5. **`groupMetadata` 없이 `sendOffsetsToTransaction(offsets)`를 호출한다.** 구 API(EOS v1)는 오프셋 커밋을 그룹 generation으로 펜싱하지 못해, 리밸런싱 직후 좀비 인스턴스가 오프셋을 커밋할 수 있습니다. `consumer.groupMetadata()`를 넘기는 오버로드를 쓰세요(Spring의 `KafkaTemplate.sendOffsetsToTransaction(Map)`도 이 이유로 deprecated).
6. **오프셋을 잘못 커밋한다.** `OffsetAndMetadata(record.offset())`(현재 오프셋)을 넣으면 그 레코드를 다시 처리하고, 첫 레코드에서 반복되어 영원히 진행하지 못할 수 있습니다. "다음에 읽을 오프셋"(마지막 처리 + 1)을 넣고, **`records.partitions()`에 실제로 포함된 파티션만** 커밋합니다.
7. **예외를 뭉뚱그려 재시도한다.** `ProducerFencedException`·`OutOfOrderSequenceException`·`AuthorizationException`은 재시도 불가(fatal) → 프로듀서 close 후 프로세스 종료. 그 외 `KafkaException`(일시적)만 `abortTransaction()` 후 재처리. `beginTransaction()` 상태가 아닐 때 `send()`를 부르면 `IllegalStateException`이 납니다(트랜잭셔널 프로듀서는 반드시 `beginTransaction` ~ `commit/abort` 안에서만 전송).
8. **`transactional.id`가 7일 이상 유휴(idle)였다.** `transactional.id.expiration.ms`(기본 7일)가 지나 코디네이터가 매핑을 지우면, 오래된 프로듀서의 다음 요청은 `InvalidProducerIdMappingException`을 받습니다. 장기 유휴 서비스는 기동 시 `initTransactions()`를 새로 부르는 구조(재기동)로 다룹니다.
9. **오프셋 연속성을 가정한다.** 커밋·중단 마커와 중단된 레코드 때문에 `read_committed` 컨슈머가 받는 오프셋은 연속이 아닙니다. `offset + 1 == nextOffset` 같은 검증 로직은 EOS 토픽에서 깨집니다.
10. **DB와 Kafka를 한 트랜잭션처럼 묶는다.** DB 커밋 뒤 Kafka 커밋이 실패하면 DB만 반영된 유령 데이터가 남습니다. Spring의 트랜잭션 동기화·`KafkaTransactionManager` + `@Transactional` 조합 모두 **원자성이 아니라 순서 보장**입니다. DB가 끼면 Outbox + 멱등 컨슈머로 되돌아갑니다.
11. **`@RetryableTopic` + 컨테이너 트랜잭션.** 조합 자체가 동작하지 않습니다(예외 시 컨테이너 트랜잭션이 커밋된 뒤 DLT·재시도 토픽으로 이동). 트랜잭션 리스너에서는 블로킹 `DefaultErrorHandler` + 이후 DLT 재발행 절차를 씁니다.
12. **미러링·CDC 경계.** MirrorMaker 2 등으로 다른 클러스터에 복제하면 트랜잭션 마커가 그대로 보존되지 않습니다. "Kafka EOS"가 클러스터 경계 너머까지 이어지지 않는다고 봐야 합니다.
13. **복제 계수 1 개발 구성.** 로컬 1대 브로커에서는 `transaction.state.log.replication.factor=1`, `transaction.state.log.min.isr=1`로 낮추지 않으면 `__transaction_state` 생성에 실패합니다. 운영은 반대로 **3 / 2 이상**이어야 EOS가 성립합니다.

### 3.3 언제 Kafka 트랜잭션을 쓰지 말아야 하는가

- **외부 부수효과(DB, HTTP, 이메일 발송)가 섞인 처리**: 롤백 불가. Outbox·보상 트랜잭션·멱등 소비 중 하나를 고르는 문제입니다.
- **하류가 어차피 멱등 업서트를 한다면**: at-least-once + 멱등 키가 더 단순하고 빠릅니다. 트랜잭션은 배치마다 커밋 RTT가 붙고 LSO 게이트로 지연이 생기며, 3대 이상 브로커와 `__transaction_state` 운영 부담이 있습니다.
- **단일 파티션·단일 프로듀서·단순 적재**: 멱등 프로듀서만으로 충분합니다.
- **초당 수 건 이하**: 운영 복잡도가 이득을 넘습니다.

---

## 4. 기술 면접 / 실전 예상 질문 & 답변 팁

- **Q. Kafka Exactly-Once Semantics가 어떻게 이뤄지는지 설명해 보세요.**
  - **A.** "두 층입니다. 먼저 **멱등 프로듀서**가 PID와 파티션별 시퀀스 번호로 재시도 중복·순서 역전을 브로커에서 걸러냅니다. 그 위에 **트랜잭션**이 `transactional.id` 기반 epoch 펜싱, `__transaction_state`에 기록하는 2단계 커밋, 각 파티션에 남기는 COMMIT/ABORT 마커로 여러 파티션 쓰기와 컨슈머 오프셋을 한 단위로 커밋합니다. 컨슈머는 `read_committed`로 LSO까지만 읽고 aborted-transaction 인덱스로 중단된 레코드를 걸러냅니다. 범위는 Kafka 클러스터 안, 정확히는 consume-transform-produce 구간입니다."

- **Q. 멱등 프로듀서와 트랜잭셔널 프로듀서의 차이는?**
  - **A.** "멱등 프로듀서는 **한 파티션에 같은 배치가 두 번 들어가는 것**을 막습니다(파티션 내 exactly-once-in-order 배달). 트랜잭션은 **여러 파티션의 쓰기가 모두 커밋되거나 모두 사라지는 것**, 그리고 **오프셋 커밋까지 같은 결정에 묶는 것**을 보장합니다. `transactional.id`를 설정하면 멱등성은 자동으로 켜집니다."

- **Q. `transactional.id`는 왜 필요하고 펜싱은 어떻게 동작하나요?**
  - **A.** "같은 논리 프로듀서가 재시작해도 같은 이름을 쓰면 코디네이터가 같은 상태를 찾아갈 수 있게 해줍니다. 재기동 시 `initTransactions()`가 기존 PID의 epoch을 올리고, 옛 인스턴스가 늦게 보내는 쓰기·커밋은 낡은 epoch이라 `ProducerFencedException`으로 거부됩니다. 그래서 좀비 프로듀서가 새 트랜잭션을 오염시키지 못합니다. 대신 같은 id를 두 인스턴스가 동시에 쓰면 서로를 펜싱하므로 인스턴스별로 고유한 id를 써야 합니다."

- **Q. `read_committed` 컨슈머는 커밋되지 않은 메시지를 어떻게 건너뛰나요? LSO가 뭐죠?**
  - **A.** "브로커가 파티션의 **LSO = min(HighWatermark, firstUnstableOffset)** 를 계산해, `read_committed` fetch를 LSO 너머로 못 읽게 막습니다. firstUnstableOffset은 아직 결정되지 않은 가장 이른 트랜잭션의 첫 오프셋입니다. 이미 중단된 트랜잭션의 레코드는 로그에 남아 있고, 세그먼트의 aborted-transaction 인덱스에서 가져온 `(PID, 오프셋 구간)` 목록으로 컨슈머가 배치를 걸러냅니다. 마커 오프셋도 비즈니스 레코드와 섞이기 때문에 컨슈머가 받는 오프셋에는 구멍이 생깁니다."

- **Q. consume-transform-produce에서 오프셋 커밋이 왜 `sendOffsetsToTransaction`인가요? 일반 커밋과 뭐가 다른가요?**
  - **A.** "일반 `commitSync`로 오프셋을 따로 커밋하면 '출력 쓰기 성공 + 오프셋 커밋 전 크래시 → 재처리로 중복 출력' 또는 '오프셋 커밋 성공 + 출력 쓰기 실패 → 유실'이 생깁니다. `sendOffsetsToTransaction`으로 오프셋을 같은 트랜잭션에 넣으면, `__consumer_offsets`에 쓰인 오프셋이 그 트랜잭션의 COMMIT 마커가 도착하기 전까지 노출되지 않아 **출력 노출과 오프셋 전진이 한 결정**이 됩니다. 커밋하는 오프셋 값은 마지막 처리 오프셋 + 1, 즉 다음에 읽을 오프셋입니다."

- **Q. EOS v1과 v2(KIP-447)의 차이는?**
  - **A.** "v1은 좀비를 막으려고 `transactional.id`를 입력 파티션마다 묶어 파티션당 트랜잭셔널 프로듀서를 하나씩 둬야 했고, 파티션이 많으면 프로듀서·연결·코디네이터 상태가 폭증했습니다. v2는 `sendOffsetsToTransaction`에 **컨슈머 그룹 메타데이터(generation·memberId)** 를 넘겨 그룹 코디네이터가 낡은 generation의 오프셋 커밋을 거부하게 해, 인스턴스당 프로듀서 하나로 충분합니다. Kafka 2.5에 들어왔고 Streams에서는 3.0부터 `exactly_once_v2`라는 이름입니다."

- **Q. 처리 시간이 `transaction.timeout.ms`를 넘거나 리밸런싱이 나면 무슨 일이 생기나요?**
  - **A.** "타임아웃은 첫 파티션이 트랜잭션에 등록된 때부터 재는데, 넘으면 코디네이터가 먼저 ABORT 마커를 씁니다. 프로듀서의 `commitTransaction()`은 실패하고 오프셋도 안 넘어가서 같은 배치를 재처리합니다. 리밸런싱에서는 파티션을 넘겨받은 새 멤버가 이어서 처리하고, EOS v2에서는 낡은 멤버의 오프셋 커밋이 generation 불일치로 거부됩니다. 완화는 `max.poll.records` 축소, 타임아웃 조정(브로커 상한 15분 이하), 외부 호출 분리입니다."

- **Q. `read_committed` 컨슈머의 lag가 0인데 처리량도 0입니다. 원인은?**
  - **A.** "어떤 트랜잭션이 오래 열려 있어 LSO가 그 첫 오프셋에 머물고 있을 가능성이 큽니다. lag와 `endOffsets`가 `read_committed`에서는 LSO 기준이라서 착시가 생깁니다. 브로커에서 `LogEndOffset - LSO`를 보고, 열린 트랜잭션의 프로듀서 상태(코디네이터 `__transaction_state`, `transaction.timeout.ms`)를 확인합니다. 3.6+의 KIP-890 1부와 4.0의 `transaction.version=2`(epoch 매 트랜잭션 증가)가 이런 hanging transaction을 서버에서 차단합니다."

- **Q. DB 저장과 Kafka 발행을 함께 정확히 한 번 하려면?**
  - **A.** "Kafka 트랜잭션은 DB 트랜잭션에 참여하지 않으므로 불가능합니다. Spring에서 동기화해 커밋 순서를 맞춰도 DB 커밋 후 Kafka 커밋 실패 시 DB만 남습니다. 정답은 **Transactional Outbox**입니다. 같은 DB 트랜잭션에 outbox 테이블을 적재하고, 폴링 릴레이 또는 Debezium CDC가 발행하고, 컨슈머는 `messageId` 유니크 키나 조건부 UPDATE로 멱등 소비합니다. Kafka EOS는 DB가 없는 Kafka → Kafka 변환 홉에서 쓰고, 경계에서 멱등 키로 이어 붙입니다."

- **Q. Kafka Streams에서 EOS 비용은?**
  - **A.** "`exactly_once_v2`는 스트림 스레드별 트랜잭셔널 프로듀서와 `read_committed` 컨슈머를 쓰고 `commit.interval.ms` 기본값이 30초에서 100ms로 줄어 커밋 RPC가 늘어납니다. 또 open transaction이 LSO를 막는 시간이 짧아지도록 설계된 것이고, 복제 계수 3·`min.insync.replicas=2`를 권장합니다. 처리량 손실이 크다면 하류가 멱등 업서트인지부터 확인해 `at_least_once` + 멱등 키로 내릴지 판단합니다."

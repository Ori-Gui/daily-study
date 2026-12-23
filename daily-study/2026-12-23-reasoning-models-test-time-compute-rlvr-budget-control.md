# [2026-12-23] 추론 모델과 테스트 타임 컴퓨트 — CoT·Self-Consistency·PRM·RLVR(GRPO)부터 thinking budget·effort 제어까지

> **한 줄 핵심 요약**: 추론 모델은 답을 내기 전 **사고 토큰(테스트 타임 컴퓨트)** 을 더 써서 정확도를 올리는 구조이며, 사고를 유도·검증·학습하는 기법(CoT → Self-Consistency·PRM → RLVR·GRPO)과 API에서 사고량을 제어하는 수단(effort·thinking budget)을 함께 알아야 **정확도·비용·지연의 트레이드오프**를 서비스에 맞게 설계할 수 있습니다.

---

## 1. 개념 및 동작 원리

### 1.1 일반 LLM과 추론 모델의 차이

일반 LLM은 프롬프트 다음 토큰을 바로 생성해 답을 잇습니다. **추론 모델(Reasoning Model)** 은 최종 답을 출력하기 전에 **사고 토큰(reasoning tokens)** 을 먼저 생성하며, 이 사고는 문제 분해·가설 검증·되돌아가기(backtracking)·자기 점검에 쓰입니다.

```text
일반 LLM        : 질문 ──▶ 답 (토큰 수 ≈ 답 길이)
CoT 프롬프트    : 질문 ──▶ "단계적으로 생각하면 …" ──▶ 답 (사고를 텍스트로 노출)
추론 모델       : 질문 ──▶ [사고 토큰(숨김/요약)] ──▶ 답 (사고량을 API가 제어·과금)
```

세대별로 "사고를 어떻게 얻는가"가 달라졌습니다.

| 세대 | 방식 | 대표 연구 | 핵심 수치 |
| --- | --- | --- | --- |
| 1. 프롬프트 유도 | few-shot 예시에 풀이 과정 포함(CoT), "Let's think step by step"(Zero-shot CoT) | Wei et al. 2022, Kojima et al. 2022 | PaLM 540B GSM8K 17.9% → 56.9%, zero-shot CoT(text-davinci-002) GSM8K 10.4% → 40.7%·MultiArith 17.7% → 78.7% |
| 2. 샘플링 앙상블 | 여러 경로를 뽑아 최종 답 다수결(Self-Consistency) | Wang et al. 2022 | PaLM 540B GSM8K 56.5% → 74.4%(40표본, T=0.7·top-k 40), AQuA 35.8% → 48.3% |
| 3. 검증기 탐색 | 후보 N개를 PRM/ORM으로 채점해 best-of-N 선택 | Lightman et al. 2023 | MATH best-of-1860: PRM 78.2% > ORM 72.4% > 다수결 69.6% |
| 4. RL로 사고 학습 | 정답·테스트 같은 검증 가능 보상으로 긴 CoT를 강화학습(RLVR) | DeepSeek-R1 2025, o1 2024 | DeepSeek-R1-Zero AIME 2024 pass@1 15.6% → 77.9%, R1 79.8% |

주의할 점은 CoT가 **모델 규모가 충분할 때(~100B+)만** 효과가 있었다는 것입니다(Wei et al.: 작은 모델은 유창하지만 틀린 풀이를 생성). 추론 모델은 이 한계를 RL로 넘긴 결과로 보면 됩니다.

### 1.2 테스트 타임 컴퓨트 스케일링: 병렬 vs 순차

추론 예산(테스트 타임 컴퓨트)을 늘리는 방법은 크게 둘로 나뉩니다.

- **병렬 스케일링(parallel)**: 같은 질문에 답을 N개 독립 샘플링 → 다수결·가중 투표·PRM 재순위·빔 탐색으로 하나를 고릅니다. 비용이 N배, 지연은 1회분(병렬 실행 시)에 가깝습니다.
- **순차 스케일링(sequential)**: 한 경로를 더 길게 생각하게 합니다. 재검토(revision), 사고 연장(**budget forcing**)이 여기에 속하고, 비용과 지연이 함께 늘어납니다.

**Snell et al. 2024**의 핵심은 "무조건 많이 생각하면 좋다"가 아니라 **문제 난이도별 compute-optimal 배분**이라는 점입니다.

- PRM 기반 탐색과 적응적 분포 갱신(revision) 모두 **쉬운 문제에서는 적은 예산, 어려운 문제에서는 큰 예산**이 유리합니다.
- 난이도별로 예산을 배분하면 **best-of-N 대비 효율이 4배 이상** 향상됐습니다.
- FLOPs를 맞춘 비교에서, 작은 모델이 어느 정도 성공률을 보이는 문제라면 **작은 모델 + 테스트 타임 컴퓨트가 14배 큰 모델을 상회**했습니다. 반대로 아주 어려운 문제나 추론 부하가 큰 서비스(R≫1)에서는 사전학습을 키우는 편이 낫습니다.

```text
쉬운 문제 ──▶ 낮은예산·조기 종료(순차)     : 작은 모델로도 충분
중간 난이도 ─▶ 후보 N개 + 검증기(병렬)      : compute-optimal 구간
어려운 문제 ─▶ 큰 모델·긴 사고 + 검증 반복  : 예산 늘려도 수익 체감
```

**s1(Muennighoff et al. 2025)** 은 순차 스케일링의 최소 구현 예시입니다. 1,000개 질문·사고 트레이스(s1K)로 Qwen2.5-32B-Instruct를 SFT한 뒤 **budget forcing**을 붙였습니다.

- **최대 사고량 강제**: 모델이 사고를 끝내려는 종료 토큰을 미리 넣고 `Final Answer:`를 붙여 조기 종료.
- **최소 사고량 강제**: 종료 토큰 생성을 막고 `Wait`을 붙여 재검토를 유도("Wait"이 사고 연장 문구 중 가장 효과적).
- 결과: s1-32B가 AIME24 56.7%·MATH500 93.0%로 o1-preview(44.6%·85.5%)를 경쟁 수학에서 상회했습니다(단 GPQA Diamond는 59.6% vs 73.3%로 뒤짐). AIME24는 사고 토큰을 7,320개까지 늘릴 때 50% → 57%로 올랐고, 약 6배 부근에서 평탄해집니다. 종료 토큰을 너무 자주 억제하면 오히려 반복 루프에 빠집니다.

### 1.3 검증기(Verifier): Process RM vs Outcome RM

후보 답안을 고르는 채점기(reward model)는 감독 단위에 따라 나뉩니다.

| 구분 | ORM(Outcome RM) | PRM(Process RM) |
| --- | --- | --- |
| 채점 대상 | 최종 답의 정오 | 각 추론 **단계**의 정오 |
| 라벨 비용 | 최종 답만 검사(자동 가능) | 단계별 사람 라벨 필요 |
| 장점 | 값싸고 확장 쉬움 | 어느 단계에서 틀렸는지 구분, 탐색 효과 큼 |
| 약점 | 틀린 풀이로 정답에 도달한 경우를 정답으로 라벨링(false positive) | 수집 비용, 보상 해킹 취약 |

Lightman et al.은 **PRM800K**(800K 단계 라벨, 75K 풀이, 12K 문제)로 PRM을 학습하고, 풀이 점수를 "각 단계 정확 확률의 곱"으로 계산했습니다. MATH best-of-1860에서 PRM 78.2%·ORM 72.4%·다수결 69.6%였고, N이 커질수록 PRM과 나머지의 격차가 벌어졌습니다.

실무적으로 PRM은 별도 모델·학습 파이프라인이 필요해 비용이 큽니다. 대신 **다수결(self-consistency) → LLM-as-a-Judge/검증 가능한 규칙(테스트·정답 파싱)** 조합이 저렴한 대안이 됩니다.

### 1.4 RLVR과 GRPO: 사고를 강화학습으로 학습

**RLVR(Reinforcement Learning with Verifiable Rewards)** 은 정답 문자열 일치·코드 테스트 통과·형식 태그(`<think>…</think>`)처럼 **규칙으로 검증 가능한 보상**만으로 정책을 학습합니다. 사람이 선호도를 라벨링한 보상 모델(RMHF)과 달리 보상 해킹 여지가 작고, 대규모 병렬 생성이 가능합니다.

**GRPO(Group Relative Policy Optimization)** 는 PPO에서 값 함수(critic)를 없앤 간소화 버전입니다(DeepSeekMath, Shao et al. 2024).

1. 질문 q마다 응답 G개를 샘플링해 보상 `r_1 … r_G`를 받습니다.
2. 그룹 평균·표준편차로 이점(advantage)을 정규화합니다: `Â_i = (r_i − mean(r)) / std(r)` (critic 대신 그룹 평균이 기준선 역할).
3. PPO와 같은 클리핑 + 참조 정책과의 KL 제약으로 정책을 업데이트합니다. 결과 보상만 있으므로 응답의 모든 토큰이 같은 `Â_i`를 받습니다(굵은 크레딧 할당).

DeepSeek-R1 보고서(2025)에서 확인된 사실:

- **R1-Zero**: DeepSeek-V3 Base에 규칙 보상(정확도+형식)만으로 GRPO RL → AIME 2024 pass@1 15.6% → 77.9%, self-consistency 64표본 86.7%. RL 단계에서 질문당 16개 샘플링, 최대 길이 32,768 토큰.
- 부작용: 가독성 저하·언어 혼용(영어/중국어 섞임), 글쓰기·상식 QA 성능 제한.
- **R1**: 콜드스타트 SFT + 언어 일관성 보상 등을 추가한 결과 671B(활성 37B) MoE, AIME 2024 79.8% vs o1-1217 79.2%. 추론 트레이스 약 800K로 Qwen2.5-32B를 SFT한 증류 모델도 AIME 72.6%·MATH-500 94.3%를 기록.
- 그들은 수학·코딩 추론에 **신경망 RM(ORM·PRM)을 쓰지 않았습니다** — 대규모 RL에서 보상 해킹에 취약하다고 판단했습니다.

### 1.5 과잉 사고(Overthinking)와 "사고가 곧 설명은 아니다"

추론 모델은 쉬운 질문에도 사고를 길게 늘립니다. "Do NOT Think That Much for 2+3=?"(Chen et al. 2024):

- `2+3=?` 같은 간단한 질문에 o1류 모델이 일반 모델보다 **평균 1,953% 더 많은 토큰**을 썼습니다.
- 정답이 포함된 응답에서 **92% 이상은 첫 번째 해**가 이미 정답이었고, 뒤의 해들은 앞 해를 반복·재확인하는 경우가 많았습니다.
- DeepSeek-R1은 MATH500에서 평균 4.3개 해·2,704토큰 vs Qwen2.5-Math-72B의 593토큰이었습니다.
- 같은 연구는 First-Correct Solution 등으로 응답을 요약해 SFT/DPO/SimPO로 학습하면 토큰을 크게 줄이면서 정확도 손실을 작게 유지할 수 있음을 보였습니다.

그리고 모델이 노출하는 CoT는 **실제 내부 계산을 충실히 반영하지 않을 수 있습니다**(unfaithful CoT). "정답이 맞으니 풀이도 맞다"거나 "사고 과정을 감사 로그로 쓰면 된다"는 가정은 위험합니다. 검증은 **최종 출력·실행 결과·단위 테스트**로 해야 합니다.

---

## 2. 실무 적용 및 주의사항 (Edge Cases)

### 2.1 API별 사고 제어 파라미터 (2026-12-23 공식 문서 기준)

제공자마다 이름·기본값·제약이 다르고, **모델 세대마다 값이 바뀝니다**. 값은 하드코딩보다 설정으로 분리하고 400 응답을 기능 감지(feature detection) 신호로 쓰는 편이 안전합니다.

| 제공자 | 제어 파라미터 | 값·제약 | 사고 내용 노출 | 과금·한도 |
| --- | --- | --- | --- | --- |
| **OpenAI** | Responses API `reasoning.effort` / Chat Completions `reasoning_effort` | 모델별 지원 범위: `none`·`minimal`·`low`·`medium`·`high`·`xhigh`·`max`(예: gpt-5.5 기본 `medium`, 일부 모델은 `none` 거부) | 사고 토큰은 API에 노출되지 않음 | 사고 토큰은 **출력 토큰으로 과금**·컨텍스트 점유. `max_output_tokens`에 포함. `usage.output_tokens_details.reasoning_tokens`(Chat은 `completion_tokens_details`)로 확인 |
| **Anthropic** | Adaptive thinking `thinking: {type: "adaptive"}` + `display`(`summarized`·`omitted`·`updates`·`titles`). 구형 확장 사고는 `budget_tokens`(레거시, 4.7+ 모델은 400) | 확장 사고 `budget_tokens` 최소 1,024·`max_tokens` 미만(interleaving 시 컨텍스트 창까지). 예산은 상한이 아닌 목표치. 일부 모델은 `effort` 병행 | `thinking` 블록(서명 포함)이 본문 앞에 옴, 스트리밍 `thinking_delta`·`signature_delta`, `redacted_thinking` 블록 존재. 최신 모델 기본은 `omitted`(요약 미노출) | 사고 토큰은 출력 토큰과 동일하게 과금·집계 |
| **Google Gemini** | 2.5 이하: `thinking_budget`(Flash 1~24,576, Pro 128~32,768, Flash-Lite 512~24,576, 미지정 시 자동 최대 8,192, `-1` 동적, `0` 끄기—Pro는 불가). Gemini 3+: `thinking_level`(Argon 이상에서 `thinking_budget`은 400, 둘 다 보내면 오류) | 2.5는 `thinking_level` 금지, 3+는 `thinking_budget` 금지 | `include_thoughts`로 요약 수신, `thoughtsTokenCount`로 사용량 확인. 요청마다 사고가 없을 수도 있음 | `max_output_tokens`가 사고+본문 합산. 사고 중 한도 도달 시 `finish_reason: MAX_TOKENS`로 본문이 비고 사고분은 과금 |
| **DeepSeek** | `thinking: {type: "enabled"}` 또는 `thinking: {type: "disabled"}`, `reasoning_effort`. 생략 시 동작 상이 | `tools` 포함 요청에서는 **이전 턴의 `reasoning_content`를 전부 되돌려 보내야** 하고, 빠지면 400 | 사고는 `content`와 같은 레벨의 `reasoning_content`(스트리밍 `delta.reasoning_content`)로 노출 | 일반 출력 토큰과 동일 회계 |

**공통 엣지 케이스**

- **사고가 본문을 삼킨다**: `max_output_tokens`/`max_tokens`/`max_completion_tokens`가 사고 토큰까지 포함하므로, 한도에 걸리면 본문 없이 `incomplete(max_output_tokens)`·`MAX_TOKENS`로 끝날 수 있습니다. OpenAI 문서는 실험 초기 **사고·출력용으로 최소 25,000토큰 여유**를 권장합니다.
- **샘플링 파라미터 거부**: 추론 모델은 `temperature`·`top_p`를 지원하지 않거나 거부하는 경우가 있습니다(모델별 상이). 400이 나면 두 값을 빼고 재시도합니다.
- **도구 호출과 thinking 블록**: Anthropic은 도구 루프에서 thinking 블록과 서명을 **원문 그대로** 되돌려 보내야 합니다(임의 수정·삭제 금지). Gemini도 thought signature를 보존해야 합니다. OpenAI는 Responses API 사용을 권장하고(일부 신형 모델은 Chat Completions에서 함수 호출 미지원), GPT-5.6 계열은 이전 턴 사고를 기본으로 컨텍스트에 렌더링하며 `reasoning.context`로 선택합니다.
- **멀티턴 사고 재사용은 공짜가 아니다**: Anthropic은 확장 사고에서 이전 턴 사고를 요구하지만, DeepSeek은 `tools`가 없으면 이전 턴 `reasoning_content`를 컨텍스트에 합치지 않습니다. 턴마다 사고가 다시 생성되면 비용이 반복됩니다.
- **reasoning effort는 낮은 사고량이 정답이 아닌 경우도**: 낮은 effort에서 형식 오류·지시 무시가 늘면 재시도 비용이 더 커집니다. 과제별 A/B로 설정합니다.

### 2.2 비용·지연 회계와 최적화

```text
요청 비용 ≈ (신규 입력 + 캐시 읽기/쓰기 가중치) × 입력 단가
          + (본문 토큰 + 사고 토큰) × 출력 단가     ← 사고 토큰이 출력 단가로 과금
```

- DeepSeek-R1의 MATH500 평균 사고 토큰은 2,704개로 본문보다 훨씬 큽니다. 1,000회 호출 × 사고 6,000토큰 = 600만 출력 토큰으로, 출력 단가 $10/M이면 **사고만 $60**입니다.
- **프리픽스 캐싱**은 입력 프리픽스에만 적용됩니다. 사고는 매 요청 생성되므로 "캐시 적중 = 비용 절감"이 성립하지 않는 구간이 있습니다.
- **지연**: 사고가 끝나야 첫 본문 토큰(TTFT)이 나옵니다. 체감 대기시간이 길면 (1) 사고 요약/진행 표시를 스트리밍하거나, (2) 낮은 effort/비추론 모델로 선응답하고, (3) 긴 작업은 비동기 잡 + 폴링/웹훅으로 돌립니다. HTTP 타임아웃·게이트웨이 타임아웃은 **사고 시간을 포함**해 잡습니다.
- **평가 지표**: pass@1(온도 > 0 권장; greedy는 반복·분산 변동이 큼), 문제당 평균 사고 토큰, p95 지연, 절단(`incomplete`) 비율, 재시도율을 함께 기록합니다. 정확도만 보고 effort를 올리면 비용이 선형 이상으로 늘어납니다.

**작업 유형별 effort 라우팅 예시**

| 작업 유형 | 권장 사고 수준 | 근거 |
| --- | --- | --- |
| 분류·엔티티 추출·포맷 변환 | `none`/`minimal`/`low` 또는 비추론 모델 | 정답 근거가 입력 표면에 있고 과잉 사고만 늘어남 |
| RAG 답변·요약·번역 | `low`/`medium` | 검색 컨텍스트가 근거 제공, 사고는 충돌 해소용 |
| 코드 리뷰·장애 원인 분석·마이그레이션 계획 | `high`/`xhigh` | 다단계 제약 검토, 실패 비용이 큼 |
| 야간 배치·고난도 평가·후보 생성 | `max` + 병렬 샘플링/검증기 | 지연 허용, 정확도·재현성 우선 |

**난이도 기반 라우팅**은 Snell의 compute-optimal 아이디어를 그대로 적용한 것입니다. 저렴한 분류기로 쉬운 요청을 걸러 저예산으로 보내고, 어려운 요청만 고예산·검증 루프로 보냅니다.

### 2.3 Java 21 백엔드 통합 예시 (OpenAI Responses API)

```java
package com.example.ai;

import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import java.math.BigDecimal;
import java.math.RoundingMode;
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;
import java.time.Duration;
import java.util.Map;

/** 사고 토큰까지 회계·절단 감지하는 최소 호출 예시 */
public class ReasoningClient {

    private static final ObjectMapper MAPPER = new ObjectMapper();
    private final HttpClient http = HttpClient.newBuilder()
            .connectTimeout(Duration.ofSeconds(5))
            .build();
    private final String apiKey;
    private final String model;

    public ReasoningClient(String apiKey, String model) {
        this.apiKey = apiKey;
        this.model = model;
    }

    public ReasoningResult ask(String prompt, String effort, int maxOutputTokens) throws Exception {
        // effort 값은 모델별 지원 범위에서 선택한다. (none | minimal | low | medium | high | xhigh | max)
        String body = MAPPER.writeValueAsString(Map.of(
                "model", model,
                "input", prompt,
                "reasoning", Map.of("effort", effort),
                "max_output_tokens", maxOutputTokens
        ));
        HttpRequest request = HttpRequest.newBuilder()
                .uri(URI.create("https://api.openai.com/v1/responses"))
                .timeout(Duration.ofMinutes(5)) // 사고 토큰 생성 시간을 포함한 타임아웃
                .header("Authorization", "Bearer " + apiKey)
                .header("Content-Type", "application/json")
                .POST(HttpRequest.BodyPublishers.ofString(body))
                .build();

        HttpResponse<String> response = http.send(request, HttpResponse.BodyHandlers.ofString());
        if (response.statusCode() != 200) {
            // 400: 해당 모델이 effort 값·샘플링 파라미터 조합을 지원하지 않는 경우가 흔하다 → 설정값 대조
            throw new IllegalStateException("LLM error " + response.statusCode() + ": " + response.body());
        }

        JsonNode root = MAPPER.readTree(response.body());
        JsonNode usage = root.path("usage");
        Usage u = new Usage(
                usage.path("input_tokens").asLong(),
                usage.path("input_tokens_details").path("cached_tokens").asLong(),
                usage.path("output_tokens").asLong(),
                usage.path("output_tokens_details").path("reasoning_tokens").asLong()
        );

        // 사고만 하다가 출력 한도에 걸린 경우(본문이 비어 있을 수 있다) → effort 하향 또는 한도 상향 후 재시도
        if ("incomplete".equals(root.path("status").asText())
                && "max_output_tokens".equals(root.path("incomplete_details").path("reason").asText())) {
            throw new IllegalStateException("reasoning truncated: output=" + u.outputTokens()
                    + ", reasoning=" + u.reasoningTokens());
        }
        return new ReasoningResult(extractText(root), u);
    }

    private static String extractText(JsonNode root) {
        StringBuilder sb = new StringBuilder();
        for (JsonNode item : root.path("output")) {
            if (!"message".equals(item.path("type").asText())) continue;
            for (JsonNode content : item.path("content")) {
                if ("output_text".equals(content.path("type").asText())) {
                    sb.append(content.path("text").asText());
                }
            }
        }
        return sb.toString();
    }

    public record Usage(long inputTokens, long cachedInputTokens, long outputTokens, long reasoningTokens) {
        /** 사고 토큰은 outputTokens에 이미 포함되어 출력 단가로 과금된다. */
        public double reasoningShare() {
            return outputTokens == 0 ? 0.0 : (double) reasoningTokens / outputTokens;
        }
    }

    public record ReasoningResult(String text, Usage usage) {}

    /** 단가표(100만 토큰당 USD)와 사용량으로 요청 비용을 계산 */
    public record Pricing(BigDecimal input, BigDecimal cachedInput, BigDecimal output) {
        public BigDecimal cost(Usage u) {
            BigDecimal perMillion = BigDecimal.valueOf(1_000_000);
            long freshInput = u.inputTokens() - u.cachedInputTokens();
            return BigDecimal.valueOf(freshInput).multiply(input).divide(perMillion, 6, RoundingMode.HALF_UP)
                    .add(BigDecimal.valueOf(u.cachedInputTokens()).multiply(cachedInput).divide(perMillion, 6, RoundingMode.HALF_UP))
                    .add(BigDecimal.valueOf(u.outputTokens()).multiply(output).divide(perMillion, 6, RoundingMode.HALF_UP));
        }
    }
}
```

Anthropic은 같은 역할을 `thinking` 객체로 지정합니다.

```java
// Anthropic Messages API 요청 본문 예 (모델 ID는 예시; adaptive thinking 지원 모델 확인 필요)
String body = """
        {
          "model": "claude-sonnet-4-6",
          "max_tokens": 20000,
          "thinking": { "type": "adaptive", "display": "summarized" },
          "messages": [ { "role": "user", "content": "이 장애 로그의 근본 원인을 단계적으로 분석해줘" } ]
        }
        """;
```

- **사고량 상한**은 클라이언트에서도 강제합니다. 요청당 사고 토큰·실행 시간·도구 호출 라운드 수에 예산을 두고 초과 시 중단·에스컬레이션합니다.
- **429/TPM**: 사고 토큰은 출력 토큰으로 분당 토큰 한도(TPM)에 포함됩니다. 재시도는 지수 백오프 + 멱등 키로 하고, 사고가 긴 요청은 별도 큐·동시성 제한을 둡니다.

### 2.4 정확도·보안·운영 주의사항

- **Self-Consistency는 답이 이산적일 때만** 씁니다. 자유 서술형 답은 표준화(숫자·선택지 ID·JSON 필드) 후 투표해야 하고, 모델 오류가 상관관계를 가지면 다수결이 **확신 있게 틀리는** 경우가 있습니다.
- **사고 내용은 그대로 사용자·로그에 노출하지 않습니다.** 요약(`display: summarized`) 또는 진행 상태만 보여주고, 원문 사고·reasoning_content는 시스템 프롬프트·내부 데이터가 섞일 수 있으므로 수집 정책을 정합니다. Anthropic의 `redacted_thinking` 블록처럼 일부만 오는 경우도 처리합니다.
- **프롬프트 인젝션**: 사고 모델도 도구 결과·웹 문서의 악성 지시에 당할 수 있습니다. 사고가 길어질수록 "생각 중에 지시를 수행"하는 경로가 생기므로, 도구 호출 권한·외부 텍스트 경계는 비추론 모델과 동일하게 제한합니다(가드레일 편 11-23 참고).
- **구조화 출력과의 충돌**: 추론 모델 + `json_schema` 조합은 모델·API에 따라 제약이 있습니다. `reasoning → answer` 필드 순서(근거 먼저, 결정 나중)를 지키고, 스키마 검증 실패는 재시도 횟수에 포함합니다(구조화 출력 편 12-02 참고).
- **모델 교체 시 재평가**: effort 기본값·사고 노출 방식·지원 파라미터는 모델 세대마다 달라집니다. 모델 ID를 설정으로 빼고, 프롬프트·스키마·effort 조합을 고정한 골든셋으로 회귀 평가를 돌립니다(평가 편 12-06 참고).

---

## 3. 기술 면접 / 실전 예상 질문 & 답변 팁

- **Q. 추론 모델(o1·R1 계열)은 일반 LLM과 무엇이 다르고, 테스트 타임 컴퓨트가 왜 효과적인가요?**
  - **A.** "일반 LLM은 다음 토큰을 바로 생성하지만, 추론 모델은 답 전에 사고 토큰을 생성해 문제를 분해·검증·수정합니다. 추론 예산을 늘리면 다단계 문제의 정확도가 올라가는데, Snell et al.은 난이도별로 예산을 배분하는 compute-optimal 전략이 best-of-N 대비 4배 이상 효율적이며, 작은 모델이 어느 정도 풀 수 있는 난이도에서는 테스트 타임 컴퓨트로 14배 큰 모델을 상회할 수 있다고 밝혔습니다. 다만 쉬운 문제에서는 과잉 사고로 비용만 늘 수 있어 난이도 기반 라우팅이 필요합니다."

- **Q. Self-Consistency, PRM 기반 best-of-N, RL로 학습한 추론 모델은 각각 어떻게 다르고 언제 쓰나요?**
  - **A.** "Self-Consistency는 같은 질문에 여러 답을 샘플링해 다수결하는 저비용 병렬 방식으로, 정답이 이산적이고 표준화 가능할 때 적합합니다(PaLM 540B GSM8K 56.5% → 74.4%). PRM best-of-N은 단계별 채점기로 후보를 고르는 방식이라 정확도는 더 높지만(78.2% vs ORM 72.4% vs 다수결 69.6%) 검증기 학습·비용이 듭니다. RL 추론 모델은 긴 CoT 자체를 검증 가능한 보상으로 학습해 단일 응답의 품질을 올리는 방식으로, 지연·비용이 커도 정확도가 중요한 과제에 씁니다."

- **Q. GRPO가 PPO와 다른 점을 설명해 보세요.**
  - **A.** "PPO는 정책과 별도로 가치 함수(critic)를 학습해 이점 계산의 기준선으로 쓰지만, GRPO는 같은 질문에 대한 G개 응답의 보상 그룹으로 `(r_i − mean)/std` 이점을 만들어 critic을 제거합니다. 참조 정책과의 KL 제약과 클리핑은 유지합니다. 메모리·계산을 줄이고 병렬 롤아웃에 잘 맞지만, 결과 보상만 주면 모든 토큰이 같은 이점을 받는 굵은 크레딧 할당이라는 한계가 있습니다."

- **Q. 추론 토큰이 비용과 지연에 어떤 영향을 주고, 백엔드에서 어떻게 통제하나요?**
  - **A.** "사고 토큰은 출력 토큰으로 과금되고 컨텍스트·TPM 한도에도 포함됩니다. 첫 본문 토큰까지 지연(TTFT)도 사고 시간만큼 늘고, 출력 한도에 걸리면 본문 없이 잘릴 수 있습니다. 그래서 작업 유형별로 `reasoning.effort`나 thinking budget을 다르게 주고, 요청당 `max_output_tokens`·타임아웃·사고 토큰 예산을 강제하며, `reasoning_tokens` 비율·절단율·p95 지연을 메트릭으로 봅니다. 긴 작업은 스트리밍이나 비동기 잡으로 분리합니다."

- **Q. 추론 모델을 프로덕션에 도입할 때의 리스크는 무엇인가요?**
  - **A.** "첫째, 쉬운 작업에서의 과잉 사고로 비용·지연이 커집니다(2+3에 토큰 1,953% 증가 사례). 둘째, 모델이 노출하는 CoT는 실제 계산을 충실히 반영하지 않을 수 있어 사고 과정을 정답의 근거·감사 로그로 삼으면 안 됩니다. 셋째, 도구 호출 루프에서 Anthropic thinking 블록·서명이나 DeepSeek `reasoning_content`를 그대로 되돌리지 않으면 400 오류가 납니다. 넷째, 사고 내용에 내부 데이터나 프롬프트가 섞여 사용자에게 노출될 수 있으므로 요약만 노출하고 원문은 정책에 따라 다룹니다."

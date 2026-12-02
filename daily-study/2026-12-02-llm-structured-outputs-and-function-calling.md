# [2026-12-02] LLM 구조화 출력과 Function Calling — 문법 제약 디코딩의 원리, 스키마 부분집합 함정, 도구 호출 루프 설계와 프롬프트 캐싱

> **한 줄 핵심 요약**: 구조화 출력(Structured Outputs)은 "모델이 JSON을 잘 뽑아주길 프롬프트로 부탁하는 것"이 아니라 **제공자가 스키마를 문법(grammar)으로 컴파일해 디코딩 단계에서 토큰을 마스킹하는 요청 측 제약**이라, 스키마를 만족하는지는 보장되지만 **값의 진위와 업무 규칙은 여전히 애플리케이션 코드가 검증해야 하고**, Function Calling은 그 스키마 제약을 "모델이 고른 도구 이름 + 인자"에 적용한 뒤 **실행·결과 반환·재호출의 루프를 애플리케이션이 소유하는 구조**입니다. 백엔드 개발자에게 이 주제의 핵심은 API 표면 몇 개를 외우는 것이 아니라 ① 스키마 서브셋과 제공자별 실패 방식(400 vs 조용한 무시)을 알고 ② 검증·재시도·멱등성·권한을 코드로 강제하며 ③ 스키마·도구 정의 변경이 프롬프트 캐시를 깨는 비용까지 계산하는 일입니다.

---

## 1. 개념 및 동작 원리

### 1.1 문제 정의 — 자유 텍스트를 코드로 받는 순간 생기는 세 가지 실패

LLM 응답을 `String`으로 받아 정규식이나 `split`으로 파싱하는 방식은 데모에서는 잘 돌지만 운영에서 세 가지로 샙니다.

| 실패 유형 | 실제 모습 | 원인 |
| --- | --- | --- |
| **형식 실패** | JSON 앞뒤에 "다음은 추출 결과입니다"가 붙음, 마크다운 코드펜스로 감쌈, 후행 콤마 | 모델은 자연어 문서를 생성하는 장치이고, "JSON만"은 훈련된 습관일 뿐 문법이 아님 |
| **형태 실패** | 필수 필드 누락, `total`이 문자열/숫자로 오락가락, `items`가 객체/배열로 바뀜 | 타입은 확률적으로 생성됨 |
| **의미 실패** | 스키마는 맞는데 값이 틀림(합계 불일치, 없는 값을 그럴듯하게 생성, enum에 없는 값) | 스키마는 **모양**만 정의하고 **사실**은 정의하지 않음 |

- 세 번째가 가장 위험합니다. 파싱이 성공하면 "성공한 것처럼" 보이기 때문입니다.
- 그래서 필요한 것이 **요청 측 제약(형식·형태)** 과 **코드 측 검증(의미)** 의 분리입니다.

### 1.2 네 가지 층위를 구분해야 한다

| 층위 | 무엇을 보장하나 | 보장하지 않는 것 | 대표 표면 |
| --- | --- | --- | --- |
| ① 프롬프트 지시 | 아무것도 보장하지 않음(확률만 높임) | 형식·형태 전부 | "JSON으로만 답해" |
| ② JSON 모드 | **유효한 JSON**이라는 문법 | 스키마 준수(키·타입·필수값) | OpenAI `response_format: {type:"json_object"}`, Gemini `response_mime_type` 단독 |
| ③ 구조화 출력(스키마 강제) | **스키마 준수**(필수 키 존재, 타입, enum 값) | 값의 진위, 업무 규칙, 다른 필드와의 정합성 | OpenAI `json_schema`+`strict`, Anthropic `output_config.format`, Gemini `responseSchema` |
| ④ Function Calling | 위 스키마 제약을 **도구 이름 + 인자**에 적용, 그리고 실행 루프 | 실행의 안전성·멱등성·권한 | OpenAI `tools`/`strict`, Anthropic `tools`/`strict`, Spring AI `@Tool` |

- ②와 ③의 차이가 실무에서 자주 뭉개집니다. Gemini 문서는 이를 명시적으로 경고합니다. **`response_mime_type: application/json`만 지정하면 "강한 힌트"일 뿐 100% 유효한 JSON을 보장하지 않으므로, `response_schema`를 함께 줘야 한다**는 것입니다(문서 표현: trailing characters나 malformed 출력이 간혹 나옴).
- 즉 "JSON 모드 켰으니 됐다"는 판단은 파싱 예외를 운영까지 끌고 갑니다.

### 1.3 문법 제약 디코딩은 어떻게 스키마를 강제하는가

핵심 아이디어는 단순합니다. **JSON Schema를 정규 문법으로 바꾸고, 다음 토큰 후보 중 그 문법에 맞는 토큰만 남긴다.**

```text
JSON Schema
   │  (스키마 → 문법 변환: object/array/enum/anyOf …)
   ▼
Grammar (CFG 또는 정규식 계열)
   │  (런타임에 상태 기계로 컴파일)
   ▼
FSM: 상태 S_i 에서 허용되는 다음 토큰 집합 T_i
   │
   ▼
디코딩 스텝: logits ──(허용되지 않는 토큰 = -∞ 마스킹)──▶ argmax
   │
   └─ 토큰 하나 소비 → 다음 상태로 전이 (반복)
```

- **문법적으로 불가능한 출력이 물리적으로 생성될 수 없습니다.** `{` 다음에 `"`가 아니라 `}`가 나오면 문법 위반이라 후보에서 잘립니다.
- 그래서 ① 파싱 예외 ② 필수 필드 누락 ③ enum 이탈은 원칙적으로 사라집니다.
- 대가는 **제약의 강도**입니다. 제약이 셀수록 모델이 "생각할 자유"가 줄어듭니다. 자연어 추론을 먼저 하게 하고 싶으면 **자유 텍스트 필드를 스키마 앞쪽에 두는** 방식으로 우회합니다(1.7).
- **컴파일 비용과 캐시**: 스키마를 문법으로 컴파일하는 데 시간이 들기 때문에 **같은 스키마의 첫 요청만 느리고, 이후 요청은 빠릅니다.** Anthropic은 컴파일된 문법을 **마지막 사용 후 24시간** 캐시하고, **스키마 구조가 바뀌거나(도구를 함께 쓸 때) 도구 집합이 바뀌면 캐시가 무효화**된다고 문서에 적습니다. `name`·`description`만 바꾸는 것은 무효화하지 않습니다.
- **스키마 자체도 토큰을 씁니다.** Gemini는 응답 스키마 크기가 입력 토큰 한도에 포함된다고 하고, Anthropic은 구조화 출력 사용 시 **출력 형식을 설명하는 시스템 프롬프트가 자동으로 추가되어 입력 토큰이 조금 늘어난다**고 명시합니다.
- **스키마가 복잡하면 요청이 거부됩니다.** Gemini는 스키마를 상태 기계로 컴파일할 때 총 상태 수·분기 수·중첩 깊이에 상한이 있어 초과 시 `400 INVALID_ARGUMENT`를 돌려준다고 설명합니다. OpenAI도 프로퍼티 수·중첩 깊이·enum 개수·문자 총량에 상한을 둡니다(문서 기준 수천 개 프로퍼티, 10단계 중첩 수준). **"스키마가 크면 느려진다"가 아니라 "거부된다"** 는 점이 운영에서 중요합니다.

### 1.4 제공자별 표면과 실패 방식 비교

| 항목 | OpenAI | Anthropic | Gemini |
| --- | --- | --- | --- |
| 스키마 전달 위치 | `response_format.json_schema`(Chat) / `text.format`(Responses) | `output_config.format` (`type: "json_schema"`) | `response_schema` + `response_mime_type: application/json` |
| 강제 여부 스위치 | `strict: true` | 기본이 제약 디코딩 | 스키마 제공 시 constrained decoding |
| 도구 스키마 강제 | `tools[].function.strict` | 도구 정의에 `strict: true` | 함수 선언 스키마 |
| 지원하지 않는 키워드 처리 | **에러**(strict 서브셋 위반) | **400 에러** | **무시(strip)** 하고 진행 |
| 루트 타입 | **object만**(최상위 배열 불가) | object(스키마에 따름) | object/array |
| 옵셔널 필드 표현 | 모든 프로퍼티가 `required`, 선택값은 **null 유니온** | 동일(`additionalProperties:false` 필수) | `required` 배열 + nullable |
| 첫 요청 지연 | 스키마 최초 처리 시 지연 | **문법 컴파일 지연 + 24시간 캐시** | 상태 기계 컴파일(초과 시 400) |

- **가장 실무적인 차이는 "무시 vs 에러"입니다.** 같은 스키마를 세 제공자에 넘길 때 Gemini는 `minLength`·`maxLength`·`minProperties`·`maxProperties`·`uniqueItems` 같은 제약을 **조용히 제거하고 진행**합니다. 즉 "스키마에 길이 제한을 걸었으니 20자 이하일 것"이라는 가정이 Gemini에서만 깨집니다. 그래서 **길이·개수·범위 검증은 스키마가 아니라 코드에 둡니다**(2.3).
- 반대로 OpenAI/Anthropic은 지원하지 않는 키워드에 400을 던지므로, **Pydantic/Zod/Java record에서 자동 생성한 스키마가 그대로는 통과하지 않는 경우**가 흔합니다. `min_length`, `pattern`, 재귀 타입, `oneOf`(Anthropic 미지원 → `anyOf` 사용) 등이 대표적입니다.
- **스키마 자동 생성기와 제공자 서브셋 사이의 간극**이 실제 장애의 상당 부분입니다. SDK가 제약을 자동 변환해주는 경우도 있지만, 어떤 제약이 조용히 사라졌는지는 직접 확인해야 합니다.

### 1.5 스키마 서브셋의 공통 함정 5가지

| 함정 | 왜 생기나 | 대응 |
| --- | --- | --- |
| **모든 필드가 required** | strict 모드는 "키가 항상 존재"를 전제로 문법을 만든다 | 선택값은 `T \| null` 유니온으로 표현하고, 코드에서 null 처리 |
| **`additionalProperties: false` 강제** | 임의 키를 허용하면 문법이 무한해진다 | "가변 키 맵"이 필요하면 `[{key, value}]` 배열로 바꾼다(Anthropic 문서가 권장하는 우회) |
| **문자열·숫자 제약 미지원** | 문법으로 표현 가능한 제약만 강제된다 | 길이/범위/정규식은 서버 검증 + 필드 `description`에 명시 |
| **재귀·`oneOf`·`allOf` 제약** | 문법이 무한/모호해질 수 있다 | 트리 구조는 고정 깊이로 펼치거나 `anyOf` 사용 |
| **enum 이탈·enum 변경** | enum은 문법에 박히므로 값 추가 = 스키마 변경 | enum에 "기타(OTHER)" 탈출구를 두고, 실제 분류는 코드에서 재매핑 |

- enum 탈출구는 특히 중요합니다. 모델이 분류 불가능한 입력을 만났을 때 enum에 없으면 **가장 그럴듯한 값으로 억지 매핑**합니다. `OTHER`를 넣고 사람이 검토하는 편이 데이터 오염보다 낫습니다.
- 반대로 **enum을 문법으로 강제하는 것이 위험한 지점**도 있습니다. "먼저 분류하고 나서 근거를 쓰게" 하려면 필드 순서상 분류가 앞에 오는데, 분류가 문법으로 고정되면 그 뒤의 근거 생성이 이미 정해진 답에 끌려갑니다. **근거(reasoning) 필드를 앞, 결정(enum) 필드를 뒤**에 두는 것이 이 문제의 표준적인 회피법입니다.

### 1.6 Function Calling의 실제 메시지 흐름

Function Calling은 "모델이 함수를 실행하는 기능"이 아닙니다. **모델은 실행 요청만 하고, 실행은 애플리케이션이 합니다.** 이 문장이 면접에서도, 보안 설계에서도 출발점입니다.

```text
1) 요청:  system + user + tools(JSON Schema 목록)
2) 응답:  assistant.tool_calls = [
             { id: "call_a1", name: "get_order", arguments: "{\"orderNo\":\"ORD-20261202-001\"}" }
           ]                       ← arguments는 "객체"가 아니라 JSON "문자열"
3) 앱:    이름 검증 → 인자 파싱·검증 → 권한·승인 확인 → 실행 → 결과 직렬화
4) 재요청: role=tool, tool_call_id="call_a1", content="{\"status\":\"SHIPPED\", ...}"
5) 반복:  tool_calls가 빈 응답이 나올 때까지 (상한 필수)
```

- **`id`와 `tool_call_id`의 짝**이 대화 정합성의 핵심입니다. 병렬 호출이 오면 여러 개가 한 응답에 섞여 오고, 결과를 **각각** 돌려줘야 합니다. 하나라도 빠지면 제공자에 따라 400이 나거나, 모델이 결과를 추측합니다.
- **인자는 문자열로 온다.** `arguments`는 JSON 직렬화된 문자열이라 이중 인코딩(`"{\"a\":1}"`)이 흔하고, 인자 없는 도구는 `""`나 `"{}"`로 옵니다. 파싱 실패를 정상 경로로 취급해야 합니다.
- **모델이 도구를 안 부를 수도, 엉뚱한 도구를 부를 수도 있다.** `tool_choice`로 `auto`/`required`/특정 도구 강제를 선택할 수 있고, Anthropic은 `tool_choice: {type:"tool", name:"..."}`로 강제 호출이 가능합니다. **"이건 반드시 이 도구를 써야 한다"** 는 요구는 프롬프트가 아니라 `tool_choice`로 표현합니다.
- **도구 정의도 매 턴 입력 토큰을 차지합니다.** 도구가 수십 개가 되면 비용·정확도가 같이 나빠집니다. 그래서 도구 설명을 줄이고, 업무별로 도구 집합을 나누거나, 도구 검색(tool search)으로 필요한 것만 노출하는 패턴이 쓰입니다.
- **strict 도구 모드**는 "도구 이름과 인자가 스키마에 맞음"을 문법으로 보장합니다. 다만 이것도 **실행의 안전성**을 보장하지 않습니다(2.5).

### 1.7 필드 순서 = 생성 순서

JSON은 키 순서에 의미가 없지만, **LLM은 왼쪽에서 오른쪽으로 생성**합니다. 그래서 스키마의 프로퍼티 순서가 곧 사고 순서입니다.

| 배치 | 효과 |
| --- | --- |
| `reasoning` → `answer` | 근거를 먼저 생성하고 그 위에서 답을 만든다. 정확도가 중요한 분류·판정에 유리 |
| `answer` → `reasoning` | 답을 먼저 확정하고 근거를 사후에 붙인다(합리화). 피해야 할 배치 |
| `quote`(원문 인용) → `label` | 인용을 먼저 뽑게 해 근거 없는 분류를 줄인다. RAG 인용 검증에도 유용 |

- OpenAI strict 모드는 출력 키 순서를 스키마 정의 순서로 고정하고, Gemini는 `propertyOrdering`으로 명시적 순서를 지정할 수 있습니다. Anthropic은 **required가 먼저, optional이 뒤**로 재정렬된다고 문서에 적습니다(순서가 중요하면 전부 required로).
- 즉 "CoT를 프롬프트로 시키는" 대신 **스키마 안에 사고 필드를 넣는** 방식이 구조화 출력과 잘 맞습니다. 다만 추론용 필드는 출력 토큰을 그대로 소비하므로, 사용자에게 보여줄 필요가 없으면 응답 후 잘라냅니다.

### 1.8 프롬프트 캐싱과의 상호작용 — 스키마 변경은 캐시를 깬다

구조화 출력과 도구 호출은 **입력 프리픽스가 매우 큰 요청**을 만듭니다(시스템 프롬프트 + 스키마 + 도구 정의 + few-shot). 이때 캐싱이 비용 구조를 바꿉니다.

- 프롬프트 캐시는 **프리픽스 일치**로 동작합니다. 앞에서 한 글자라도 바뀌면 그 뒤는 전부 캐시 미스입니다.
- 따라서 순서는 **불변 → 가변**입니다.

```text
[1] 시스템 프롬프트(고정)          ← 캐시 히트 구간
[2] 도구 정의 / JSON 스키마(고정)
[3] few-shot 예시(고정)
---------------------------------- 캐시 경계
[4] 검색된 문서 / 사용자 입력(가변)
[5] 대화 이력(계속 증가)
```

- **Anthropic은 캐시 쓰기가 기본 입력가의 1.25배, 캐시 읽기가 0.1배**(문서 기준, 기본 TTL 5분·사용 시 갱신, 1시간 TTL 옵션은 쓰기 단가가 더 높음)라, 같은 프리픽스를 반복하는 워크로드에서 차이가 큽니다. OpenAI·Gemini도 프리픽스 캐싱 또는 명시적 컨텍스트 캐시를 제공합니다.
- **주의할 상호작용**: Anthropic 문서는 **`output_config.format`을 바꾸면 해당 대화의 프롬프트 캐시가 무효화된다**고 적습니다. 즉 "스키마를 요청마다 조금씩 바꾸는" 설계(예: 사용자별 커스텀 필드)는 문법 캐시와 프롬프트 캐시를 **둘 다** 깨서 p95 지연과 비용을 동시에 올립니다.
- 실무 규칙: **스키마는 버전이 붙은 고정 상수**로 두고, 가변 정보는 프롬프트 뒤쪽(문서·질의)에 넣습니다. 사용자별로 다른 구조가 정말 필요하면 스키마를 여러 개로 나누고 그 개수를 관리합니다.
- 배포 직후 p95가 튀는 현상도 이 구조로 설명됩니다. **enum 값 하나를 추가해도 문법 캐시가 무효화**되어 첫 요청들이 컴파일 지연을 맞습니다.

---

## 2. 실무 적용 및 주의사항 (Edge Cases)

### 2.1 Spring AI에서의 구현 — 두 스위치를 구분해서 쓴다

Spring AI 2.0의 `ChatClient.entity(...)`는 기본적으로 **응답 측 방식**입니다. 타입에서 JSON 스키마를 생성해 **프롬프트에 형식 지시로 붙이고**, 응답을 역직렬화합니다. 즉 "부탁"이지 "강제"가 아닙니다. 이걸 요청 측 제약으로 바꾸는 것이 `useProviderStructuredOutput()`, 잔여 실패를 잡는 것이 `validateSchema()`입니다.

```java
// 파일: src/main/java/com/example/ai/extract/InvoiceExtraction.java
package com.example.ai.extract;

import java.util.List;

/**
 * 추출 결과 스키마.
 * - 금액·수량은 문자열로 받는다: JSON number는 double로 파싱되어 정밀도가 깨질 수 있다.
 * - status로 "입력 부족"을 스키마 안에서 표현한다: 없는 값을 지어내지 않게 하는 탈출구.
 */
public record InvoiceExtraction(
        String invoiceNo,
        String issuedDate,      // ISO-8601 date 문자열. LocalDate 변환은 검증 단계에서
        String supplierName,
        String totalAmount,     // 예: "128000.00"
        String currency,        // ISO-4217 3자리, 예: "KRW"
        List<LineItem> items,
        ExtractionStatus status
) {
    public record LineItem(String name, String quantity, String unitPrice, String amount) {}

    public enum ExtractionStatus { OK, PARTIAL, INSUFFICIENT_INPUT }
}
```

```java
// 파일: src/main/java/com/example/ai/extract/InvoiceExtractService.java
package com.example.ai.extract;

import org.springframework.ai.chat.client.ChatClient;
import org.springframework.stereotype.Service;

@Service
public class InvoiceExtractService {

    private final ChatClient chatClient;

    public InvoiceExtractService(ChatClient.Builder builder) {
        this.chatClient = builder
                // 시스템 프롬프트는 "고정" — 프롬프트 캐시 히트를 위해 요청마다 바꾸지 않는다
                .defaultSystem("""
                        너는 인보이스에서 필드를 추출하는 도구다.
                        - 문서에 없는 값은 추측하지 말고 status=INSUFFICIENT_INPUT으로 표시한다.
                        - 금액은 통화기호·천단위 구분자 없이 숫자와 소수점만 담는다.
                        - 근거가 되는 원문 표현을 그대로 인용할 수 없으면 값을 만들지 않는다.
                        """)
                .build();
    }

    public InvoiceExtraction extract(String documentText) {
        return chatClient.prompt()
                .user(u -> u.text("""
                        다음 문서에서 인보이스 필드를 추출하라.

                        <document>
                        {document}
                        </document>
                        """).param("document", documentText))
                .call()
                // ① 제공자 API 수준에서 스키마를 강제하고,
                // ② 그래도 남는 불일치는 검증 실패 시 오류를 프롬프트에 붙여 재시도한다(기본 3회).
                .entity(InvoiceExtraction.class, spec -> spec
                        .useProviderStructuredOutput()
                        .validateSchema());
    }
}
```

- **`useProviderStructuredOutput()`을 켜면 프롬프트에서 JSON 형식 지시가 빠지고** 스키마가 API 필드로 전달됩니다(토큰 절약 + 강제). 다만 **모델이 지원하지 않으면 플래그가 조용히 무시되고 프롬프트 기반으로 폴백**하므로, "켰으니 강제된다"고 가정하면 안 됩니다. 모델·제공자별로 한 번은 실제 응답으로 확인해야 합니다.
- **OpenAI 네이티브 모드에서 최상위 배열은 불가**합니다(루트는 object). `List<T>`를 그대로 `.entity(new ParameterizedTypeReference<List<T>>(){}, spec -> spec.useProviderStructuredOutput())`로 넘기면 API 에러가 납니다. `record Wrapper(List<T> items) {}`로 감싸는 것이 표준 회피법입니다.
- **`.entity()`는 스트리밍에서 쓸 수 없습니다**(타입 파싱은 완성된 응답이 필요). 스트리밍이 필요하면 `content()`로 받아 마지막에 파싱하거나, UI에는 진행 상태만 보여주고 최종본을 파싱합니다.
- **`validateSchema()`의 재시도는 공짜가 아닙니다.** 실패한 요청도 토큰을 썼고, 3회 재시도는 지연을 3배로 만들 수 있습니다. 재시도율을 메트릭으로 뽑아 스키마·프롬프트를 고치는 신호로 씁니다.

### 2.2 스키마 설계 규칙 — 계약으로 다루기

| 규칙 | 이유 | 예 |
| --- | --- | --- |
| **금액·ID·큰 정수는 문자열** | JSON number → double 변환으로 정밀도 손실(2^53 초과, 소수 반올림) | `"totalAmount": "128000.00"` → `new BigDecimal(...)` |
| **날짜는 문자열 + 형식 명시** | `format: date`는 제공자에 따라 강제되지만 달력 유효성까지는 아님 | `issuedDate` → `LocalDate.parse` 실패를 검증에서 처리 |
| **enum에는 OTHER 탈출구** | 분류 불가 입력에서 억지 매핑 방지 | `OTHER` + 사람 검토 큐 |
| **배열에는 상한(`maxItems`)** | 상한이 없으면 5줄 인보이스가 80줄로 늘어나는 과잉 추출이 실제로 생긴다 | `items`에 `maxItems` |
| **부분 실패 상태 필드** | "없는 값을 만들지 않게" 하는 유일한 구조적 장치 | `status: OK / PARTIAL / INSUFFICIENT_INPUT` |
| **필드 `description`에 검증 규칙 기재** | 문법으로 못 거는 제약은 모델에게는 설명으로, 코드에서는 검증으로 | `"KRW/USD 3자리 ISO 코드"` |

- **`description`은 스키마의 일부이면서 프롬프트의 일부**입니다. 모델 품질 개선의 가장 싼 수단이지만, 동시에 **입력 토큰**입니다. 길게 쓰지 말고 판단 기준만 씁니다.
- **스키마는 API 계약입니다.** 필수 필드를 추가하면 기존 소비자가 깨집니다. `schemaVersion` 필드를 넣고 **추가만 하는(additive) 변경**을 원칙으로, 제거·의미 변경은 새 버전으로 분리합니다(2.6).

### 2.3 검증은 코드에 — 스키마가 못 잡는 것을 잡는다

스키마 준수는 "모양"만 보장합니다. 다음 세 층을 코드로 확인합니다.

```java
// 파일: src/main/java/com/example/ai/extract/InvoiceValidator.java
package com.example.ai.extract;

import java.math.BigDecimal;
import java.time.LocalDate;
import java.time.format.DateTimeParseException;
import java.util.List;
import java.util.Set;
import java.util.regex.Pattern;
import org.springframework.stereotype.Component;

@Component
public class InvoiceValidator {

    private static final Pattern AMOUNT = Pattern.compile("^-?\\d{1,15}(\\.\\d{1,4})?$");
    private static final Set<String> CURRENCIES = Set.of("KRW", "USD", "EUR", "JPY");
    private static final int MAX_ITEMS = 200;
    private static final BigDecimal TOLERANCE = new BigDecimal("0.01");

    /** @return 검증을 통과한 값. 실패하면 예외 대신 사유를 모아 호출자가 결정하게 한다. */
    public ValidatedInvoice validate(InvoiceExtraction raw) {
        if (raw.status() == InvoiceExtraction.ExtractionStatus.INSUFFICIENT_INPUT) {
            throw new InsufficientInputException("문서에서 필수 필드를 찾지 못함");
        }

        // (1) 형식 검증 — 제공자가 무시했을 수 있는 제약을 여기서 다시 건다
        requireMatch(AMOUNT, raw.totalAmount(), "totalAmount");
        if (!CURRENCIES.contains(raw.currency())) {
            throw new InvalidExtractionException("지원하지 않는 통화: " + raw.currency());
        }
        LocalDate issued = parseDate(raw.issuedDate());
        if (issued.isAfter(LocalDate.now().plusDays(1))) {
            throw new InvalidExtractionException("발행일이 미래: " + issued);
        }

        List<InvoiceExtraction.LineItem> items = raw.items() == null ? List.of() : raw.items();
        if (items.size() > MAX_ITEMS) {
            throw new InvalidExtractionException("항목 수 상한 초과: " + items.size());
        }

        // (2) 교차 필드 정합성 — 스키마로는 절대 표현할 수 없는 영역
        BigDecimal sum = items.stream()
                .map(i -> toAmount(i.amount(), "items.amount"))
                .reduce(BigDecimal.ZERO, BigDecimal::add);
        BigDecimal total = toAmount(raw.totalAmount(), "totalAmount");
        if (items.isEmpty()) {
            throw new InvalidExtractionException("항목이 비어 있음");
        }
        if (sum.subtract(total).abs().compareTo(TOLERANCE) > 0) {
            throw new InvalidExtractionException("합계 불일치: items=%s, total=%s".formatted(sum, total));
        }

        // (3) 중복·빈 값 같은 품질 규칙
        boolean hasBlank = items.stream().anyMatch(i -> isBlank(i.name()));
        if (hasBlank) {
            throw new InvalidExtractionException("항목명 누락");
        }
        return new ValidatedInvoice(raw.invoiceNo(), issued, total, raw.currency(), items);
    }

    private BigDecimal toAmount(String v, String field) {
        requireMatch(AMOUNT, v, field);
        return new BigDecimal(v);
    }

    private void requireMatch(Pattern p, String v, String field) {
        if (v == null || !p.matcher(v).matches()) {
            throw new InvalidExtractionException("%s 형식 오류: %s".formatted(field, v));
        }
    }

    private LocalDate parseDate(String v) {
        try {
            return LocalDate.parse(v);
        } catch (DateTimeParseException | NullPointerException e) {
            throw new InvalidExtractionException("발행일 형식 오류: " + v);
        }
    }

    private boolean isBlank(String s) { return s == null || s.isBlank(); }

    public record ValidatedInvoice(String invoiceNo, LocalDate issuedDate,
                                   BigDecimal totalAmount, String currency,
                                   List<InvoiceExtraction.LineItem> items) {}
}
```

- **`minLength`/`maxLength`/`pattern`을 스키마에 적어도 믿지 않습니다.** 제공자에 따라 400(OpenAI·Anthropic)이거나 조용히 무시(Gemini)되므로, **결과가 갈리는 지점을 코드 한 곳으로 모으는 것**이 이식성을 만듭니다.
- 검증 실패는 **재시도 가능 실패 / 사람 검토 실패 / 요청 오류**로 분류합니다. 합계 불일치는 재시도로 풀릴 수 있지만 "문서 자체가 인보이스가 아님"은 재시도가 비용만 씁니다.

### 2.4 재시도·자기교정 루프 — 예산을 정하고 돌린다

```java
// 파일: src/main/java/com/example/ai/extract/StructuredCaller.java
package com.example.ai.extract;

import java.time.Duration;
import java.util.function.Supplier;
import org.springframework.stereotype.Component;

@Component
public class StructuredCaller {

    private static final int MAX_ATTEMPTS = 3;
    private static final Duration DEADLINE = Duration.ofSeconds(25);

    private final InvoiceExtractService extractService;
    private final InvoiceValidator validator;

    public StructuredCaller(InvoiceExtractService extractService, InvoiceValidator validator) {
        this.extractService = extractService;
        this.validator = validator;
    }

    public InvoiceValidator.ValidatedInvoice call(String document) {
        long start = System.nanoTime();
        RuntimeException last = null;

        for (int attempt = 1; attempt <= MAX_ATTEMPTS; attempt++) {
            if (Duration.ofNanos(System.nanoTime() - start).compareTo(DEADLINE) > 0) {
                break;   // 전체 지연 예산 초과 → 더 재시도하지 않는다
            }
            long attemptStart = System.nanoTime();
            try {
                InvoiceExtraction raw = extractService.extract(document);
                return validator.validate(raw);
            } catch (InvalidExtractionException e) {
                last = e;
                // 재시도 가능한 사유인지 판단: 형식·합계 문제만 재시도, "인보이스 아님"은 즉시 중단
                if (!isRetryable(e)) {
                    throw e;
                }
                metrics.recordAttempt(attempt, e.getMessage(),
                        Duration.ofNanos(System.nanoTime() - attemptStart));
            }
        }
        throw new ExtractionFailedException("구조화 추출 실패", last);
    }

    private boolean isRetryable(InvalidExtractionException e) {
        String m = e.getMessage() == null ? "" : e.getMessage();
        return m.startsWith("형식 오류") || m.startsWith("합계 불일치") || m.startsWith("항목명 누락");
    }

    private final ExtractionMetrics metrics = new ExtractionMetrics();
}
```

- **재시도는 같은 프롬프트를 반복하지 않습니다.** Spring AI의 `validateSchema()`처럼 **검증 오류 문구를 대화에 덧붙여** 다음 시도를 다르게 만들어야 성공률이 오릅니다. 같은 입력을 그대로 세 번 보내면 실패도 세 번입니다.
- **temperature를 낮게** 두면 재현성이 올라가고, 결정적 파이프라인에서 재시도 편차가 줄어듭니다.
- **전체 지연 예산**(예: 25초)을 먼저 정하고, 재시도보다 **타임아웃**이 먼저 오도록 합니다. 재시도 루프에 상한이 없으면 비용과 지연이 함께 터집니다.
- **멱등성**: 구조화 추출은 읽기라 재시도가 안전하지만, **도구 호출이 상태를 바꾸면 재시도가 곧 중복 결제/중복 발송**입니다(2.5).

### 2.5 도구 실행 안전장치 — 모델은 "요청"만 한다

```java
// 파일: src/main/java/com/example/ai/tool/OrderTools.java
package com.example.ai.tool;

import org.springframework.ai.tool.annotation.Tool;
import org.springframework.ai.tool.annotation.ToolParam;
import org.springframework.stereotype.Component;

@Component
public class OrderTools {

    private final OrderService orderService;

    public OrderTools(OrderService orderService) { this.orderService = orderService; }

    /** 조회: 자율 실행 허용. 결과는 길이를 잘라 넣는다. */
    @Tool(description = "주문번호로 주문 상태를 조회한다. 주문번호는 ORD-로 시작하는 16자리 형식이다.")
    public OrderStatusView getOrder(
            @ToolParam(description = "주문번호(ORD-YYYYMMDD-NNN)") String orderNo) {
        validateOrderNo(orderNo);
        return orderService.findView(orderNo).orElse(OrderStatusView.notFound(orderNo));
    }

    /**
     * 상태 변경: 되돌릴 수 없으므로 사람 확인을 거치고, 멱등 키를 모델이 아니라
     * 호출 측(애플리케이션)이 생성해 넘긴다. 모델이 만든 키는 재시도마다 달라진다.
     */
    @Tool(description = "주문을 취소한다. 취소는 되돌릴 수 없으며 반드시 사용자 확인을 받은 뒤 호출한다.",
          requiresConfirmation = true)
    public CancelResult cancelOrder(
            @ToolParam(description = "주문번호(ORD-YYYYMMDD-NNN)") String orderNo,
            @ToolParam(description = "취소 사유(최대 100자)") String reason) {
        validateOrderNo(orderNo);
        if (reason == null || reason.length() > 100
                || reason.chars().anyMatch(Character::isISOControl)) {
            return CancelResult.rejected("사유 형식 오류");
        }
        // 멱등 키는 서버가 대화·도구·인자 해시로 만든다(같은 요청 재시도 = 같은 키)
        return orderService.cancel(orderNo, reason, IdempotencyKeys.ofCurrentTurn("cancelOrder", orderNo));
    }

    private void validateOrderNo(String orderNo) {
        if (orderNo == null || !orderNo.matches("ORD-\\d{8}-\\d{3}")) {
            throw new IllegalArgumentException("주문번호 형식 오류: " + orderNo);
        }
    }
}
```

- **인자 검증은 도구 안에서 다시 합니다.** 모델이 만든 인자는 **사용자 입력과 같은 신뢰 등급**입니다. `orderNo`에 `../admin`이나 SQL 조각이 들어올 수 있습니다.
- **`requiresConfirmation`(Spring AI 2.0) / 승인 게이트**로 쓰기·발신 도구를 사람 앞에서 멈춥니다. 승인 화면에는 **실제 인자 전체**(주문번호, 수량, 수신자)를 보여줘야 합니다. "진행할까요?"만 보여주면 승인 피로로 무조건 누르게 됩니다.
- **도구 결과도 외부 데이터입니다.** 도구 응답에 지시문이 섞여 돌아올 수 있으므로(간접 프롬프트 인젝션) **길이 제한 + 신뢰 등급 태깅** 후 컨텍스트에 넣습니다.
- **루프 상한**: 도구 호출 스텝 수(예: 8), 전체 토큰, 전체 시간을 모두 상한으로 둡니다. 모델이 같은 도구를 반복 호출하는 루프는 실제로 발생합니다.
- **부분 실패**: 병렬 호출 3개 중 1개가 실패하면 **실패 결과도 `role=tool`로 돌려줘야** 합니다. 빠뜨리면 대화가 불완전해져 400이 나거나 모델이 성공으로 착각합니다.

### 2.6 운영 관측과 스키마 진화

| 지표 | 왜 보나 | 이상 신호 |
| --- | --- | --- |
| 스키마 검증 실패율 | 스키마·프롬프트 드리프트 | 배포 직후 상승 → enum/필드 변경 확인 |
| 재시도율·평균 시도 횟수 | 비용·지연의 선행 지표 | 1.3 이상이면 스키마 설계 문제 |
| 첫 토큰 지연 / p95 전체 지연 | 문법 컴파일·캐시 미스 영향 | 배포 후 p95 스파이크 = 문법 캐시 무효화 |
| 프롬프트 캐시 히트율 | 비용 구조 | 하락 = 프리픽스에 가변 값이 섞임 |
| 도구 호출 분포·실패율 | 도구 설명 품질 | 특정 도구만 오선택 → description 보강 |
| 거절(refusal)·잘림(finish_reason=length) 건수 | 정상 경로로 처리해야 하는 실패 | 잘림 증가 → `max_tokens` 상향 |

- **스키마 버전 관리**: `schemaVersion`을 응답에 넣고, 저장 데이터에 함께 남깁니다. 나중에 "언제부터 이 필드가 달라졌나"를 추적할 수 있습니다.
- **A/B와 eval**: 스키마·프롬프트를 바꾸면 **고정 평가셋**(정상 문서 20건 + 경계 문서 10건)으로 필드 정확도와 거절률을 비교합니다. "느낌상 좋아졌다"는 판단은 회귀를 놓칩니다.
- **로그**: 프롬프트 원문을 그대로 남기면 개인정보가 축적됩니다. **해시 + 스키마 버전 + 토큰 수 + 실패 사유**만 남기고 원문은 마스킹·보존 기간을 정합니다.

### 2.7 스트리밍과 구조화 출력

- **부분 JSON은 파싱할 수 없습니다.** 스트리밍으로 오는 `delta` 조각은 문법적으로 완결되지 않은 문자열입니다. UI에 "필드가 채워지는 모습"을 보여주려면 **증분 JSON 파서**(Jackson streaming, partial-json 파서)로 필드 단위 콜백을 받아야 합니다.
- **도구 호출도 스트리밍됩니다.** `tool_calls` 인자가 조각으로 오므로 **인자별로 누적 후 완성 시점에 파싱**해야 합니다. 조각마다 파싱 시도하면 예외가 쏟아집니다.
- **최종 검증은 스트림 종료 후 한 번**입니다. 스트리밍 중 검증 실패를 알 수 없으므로, UI에는 "검증 중" 상태를 두는 편이 정직합니다.

### 2.8 Edge Cases 정리

| 케이스 | 증상 | 대응 |
| --- | --- | --- |
| `finish_reason=length` / `MAX_TOKENS` | JSON이 중간에 잘려 파싱 실패 | `max_tokens` 여유, 잘림을 별도 예외로 처리(재시도 X, 상한 상향) |
| 모델 거절(refusal) | `content` 비어 있고 `refusal`/`stop_reason`만 존재 | 거절을 정상 분기로 처리, 스키마 파싱 시도 금지 |
| 큰 정수·금액 | 값이 반올림되거나 지수 표기로 바뀜 | 문자열 스키마 + `BigDecimal` |
| 날짜 형식 | `2026-13-02`, `2026/12/02` | `LocalDate.parse` + 형식 정규화 후 재검증 |
| enum 신규 값 | 문법 캐시 무효화 → 첫 요청 지연 | 배포 직후 워밍업 요청, enum 변경을 릴리스 노트에 기록 |
| 제공자별 제약 무시 | 검증이 안 걸린 채 저장 | 검증 코드 단일화, 제공자 무관 테스트 |
| 도구 이름 오타·미등록 | 실행 단계에서 `ClassNotFound`류 오류 | 이름 allowlist, 미등록 도구는 명시적 거부 응답 |
| 인자 이중 인코딩 | `arguments`가 문자열 안 문자열 | 1회 파싱 후 타입 확인, 두 번 감싸졌으면 재파싱 |
| 병렬 도구 부분 실패 | 대화에 tool 응답 누락 → 400 | 모든 `id`에 대해 성공/실패 응답을 반드시 반환 |
| 도구 루프 | 같은 조회 반복, 비용 폭증 | 스텝·토큰·시간 상한, 반복 호출 탐지 |
| 상태 변경 재시도 | 중복 결제·중복 발송 | 멱등 키(서버 생성) + 유니크 제약 |
| 스키마 비대화 | 400/느려짐 | 중첩 평탄화, 필드 수 축소, 긴 `description` 이동 |
| few-shot과 순서 불일치 | Gemini에서 순서가 어긋나 품질 저하 | 예시의 키 순서를 스키마와 일치시킴 |
| 파인튜닝 모델 | 지원 키워드가 더 좁음 | 파인튜닝 시 별도 스키마 검증 |

### 2.9 우리 프로젝트 적용 메모 (아그작·RAG 파이프라인)

- 아그작의 RAG 응답을 "자연어 답변 + 근거 문서" 구조로 API에 내보낼 때, 지금처럼 문자열을 조립하면 **근거 없는 답변**을 걸러낼 방법이 없습니다. 다음 형태가 최소 침습적입니다.

```json
{
  "answer": "…",
  "citations": [{ "docId": "…", "chunkId": "…", "quote": "…" }],
  "answerable": true,
  "confidence": "HIGH"
}
```

- `answerable=false` 탈출구가 없으면 모델은 **근거가 없어도 답을 만듭니다**. 스키마에 "모른다"를 표현할 자리를 두는 것이 환각 억제의 가장 싼 장치입니다.
- `citations`는 **검색 결과에 실제로 존재하는 chunkId인지 코드로 대조**해야 합니다. 모델이 만든 id를 그대로 내보내면 "인용이 있는 척하는 답변"이 됩니다.
- 인용을 먼저 뽑고 답을 나중에 쓰게 하려면 **필드 순서를 `citations` → `answer`** 로. 생성 순서가 곧 사고 순서입니다.

---

## 3. 기술 면접 / 실전 예상 질문 & 답변 팁

- **Q. JSON 모드와 Structured Outputs의 차이는?**
  - **A.** "JSON 모드는 '유효한 JSON'이라는 문법만 보장하고, 어떤 키가 어떤 타입으로 들어야 하는지는 보장하지 않습니다. Structured Outputs는 스키마를 문법으로 컴파일해 디코딩 단계에서 허용 토큰을 제한하므로 필수 키·타입·enum 값이 보장됩니다. 다만 둘 다 값의 진위는 보장하지 않아서, 업무 규칙 검증은 별도로 필요합니다. Gemini 문서도 `response_mime_type`만 지정하면 강한 힌트일 뿐이라며 스키마를 함께 주도록 안내합니다."

- **Q. 스키마 준수를 어떻게 물리적으로 보장하나요?**
  - **A.** "JSON Schema를 문법으로 변환하고 런타임에 상태 기계로 컴파일한 뒤, 각 상태에서 허용되지 않는 토큰의 로짓을 마스킹합니다. 문법적으로 불가능한 토큰이 선택될 수 없으니 파싱 오류나 필수 필드 누락이 원칙적으로 사라집니다. 대가는 두 가지입니다. 스키마 컴파일 비용 때문에 같은 스키마의 첫 요청이 느리고, 제약이 강할수록 모델의 추론 자유도가 줄어듭니다. 그래서 근거 필드를 앞에 두고 결정 필드를 뒤에 두는 식으로 스키마를 설계합니다."

- **Q. 제공자가 스키마를 강제하는데 왜 서버 검증이 필요한가요?**
  - **A.** "스키마는 모양만 정의합니다. 합계와 항목 금액의 일치, 발행일이 미래가 아닌지, 참조한 문서 id가 실제로 존재하는지는 스키마로 표현할 수 없습니다. 그리고 제공자별로 지원하지 않는 키워드 처리가 달라서, 어떤 곳은 400을 주고 어떤 곳은 `minLength` 같은 제약을 조용히 제거합니다. 마지막으로 잘림(`finish_reason=length`)이나 거절은 정상적으로 발생하는 경로입니다. 그래서 검증을 코드 한 곳에 모으고 제공자와 무관하게 테스트합니다."

- **Q. Function Calling은 누가 실행하나요?**
  - **A.** "애플리케이션입니다. 모델은 도구 이름과 인자를 담은 `tool_calls`를 돌려줄 뿐이고, 서버가 이름 검증, 인자 파싱·검증, 권한·승인 확인, 실행, 결과 직렬화를 하고 `tool_call_id`를 붙여 다시 보냅니다. 이 루프는 `tool_calls`가 빈 응답이 나올 때까지 반복되므로 스텝·토큰·시간 상한이 필수입니다. '모델이 함수를 실행한다'고 설명하면 보안 모델을 잘못 잡게 됩니다."

- **Q. 병렬 도구 호출은 어떻게 처리하나요?**
  - **A.** "한 응답에 여러 `tool_calls`가 오면 각각 실행하고, 성공이든 실패든 **모든 id에 대해** `role=tool` 응답을 만들어야 합니다. 하나를 빠뜨리면 대화가 불완전해져 400이 나거나 모델이 그 결과를 추측합니다. 상태를 바꾸는 도구가 병렬로 섞이면 실행 순서와 부분 실패 보상까지 정해야 하므로, 쓰기 도구는 병렬 허용을 끄거나 순차 실행하는 편이 안전합니다."

- **Q. 모델이 도구를 잘못 고르거나 안 부르면?**
  - **A.** "세 가지로 나눕니다. 반드시 특정 도구를 써야 하는 흐름은 `tool_choice`로 강제합니다. 어떤 도구를 쓸지 판단은 도구 `description` 품질 문제인 경우가 많아, '언제 쓰는지'와 인자 형식을 구체적으로 씁니다. 도구 수가 많아 오선택이 늘면 업무별로 도구 집합을 나누거나 검색으로 필요한 도구만 노출합니다. 그래도 안 되면 라우팅 단계를 앞에 두어 후보를 좁힙니다."

- **Q. 구조화 출력과 프롬프트 캐싱의 관계는?**
  - **A.** "둘 다 프리픽스에 민감합니다. 시스템 프롬프트·도구 정의·스키마·few-shot을 앞에 고정하고 가변 입력을 뒤에 두어야 캐시가 맞습니다. 특히 스키마를 바꾸면 문법 캐시가 무효화되고, Anthropic 기준으로는 출력 형식 파라미터 변경이 프롬프트 캐시까지 무효화합니다. 그래서 스키마는 버전이 붙은 고정 상수로 두고, enum 하나를 추가할 때도 배포 직후 p95가 튈 것을 예상합니다. 비용 면에서는 캐시 쓰기가 1.25배, 읽기가 0.1배라 반복 프리픽스가 큰 워크로드에서 차이가 큽니다."

- **Q. 스키마는 어떻게 진화시키나요?**
  - **A.** "API 계약처럼 다룹니다. 필수 필드 추가나 의미 변경은 소비자를 깨므로, 추가만 하는 변경을 원칙으로 하고 `schemaVersion`을 응답에 넣어 저장 데이터에 함께 남깁니다. 제거나 타입 변경은 새 버전으로 분리하고 전환 기간에 둘 다 내보냅니다. 그리고 변경 전후를 고정 평가셋으로 비교해 필드 정확도와 거절률 회귀를 확인합니다."

- **Q. 스트리밍에서 구조화 출력은 어떻게 처리하나요?**
  - **A.** "조각은 문법적으로 완결되지 않아 그대로는 파싱할 수 없습니다. 증분 JSON 파서로 필드 단위 콜백을 받아 UI에 채우고, 최종 검증은 스트림 종료 후 한 번 수행합니다. 도구 호출 인자도 조각으로 오므로 누적 후 완성 시점에 파싱합니다. Spring AI의 `.entity()`처럼 타입 파싱이 필요한 경로는 스트리밍에서 지원되지 않는다는 점도 설계 시 확인해야 합니다."

- **Q. 토큰 비용을 어떻게 관리하나요?**
  - **A.** "구조화 출력은 스키마와 자동 추가되는 형식 지시가 입력 토큰을 늘리고, 도구 정의도 매 턴 들어갑니다. 그래서 ① 스키마를 평탄화하고 `description`을 짧게 ② 도구 집합을 업무별로 분리 ③ 프리픽스를 고정해 캐시 히트율을 올리고 ④ 추론용 필드는 출력 후 잘라내고 ⑤ 요청당 토큰·도구 스텝 상한을 둡니다. 비용은 요청 수보다 **프리픽스 길이 × 호출 횟수**에서 결정되는 경우가 많습니다."

- **Q. 도구 호출에서 보안상 가장 중요한 것은?**
  - **A.** "도구 인자와 도구 결과를 모두 신뢰하지 않는 것입니다. 모델이 만든 인자는 사용자 입력과 같은 등급이라 allowlist 검증이 필요하고, 도구 결과는 간접 프롬프트 인젝션의 통로라 길이 제한과 신뢰 등급 태깅이 필요합니다. 그리고 되돌릴 수 없는 행동(발송·결제·삭제)은 사람 승인을 거치고, 승인 화면에 실제 인자를 보여줘야 합니다. 마지막으로 상태 변경 도구에는 서버가 생성한 멱등 키를 붙여 재시도가 중복을 만들지 않게 합니다."

- **Q. 신입이 이 기능을 맡으면 어디서 실수하기 쉬운가요?**
  - **A.** "① 프롬프트로 형식을 부탁하고 검증을 생략하는 것 ② 스키마에 `minLength`를 걸고 지켜질 것이라 믿는 것 ③ 재시도 루프에 상한이 없어 지연·비용이 터지는 것 ④ 도구 결과를 그대로 컨텍스트에 넣어 토큰이 폭증하는 것 ⑤ 스키마·프롬프트를 요청마다 바꿔 캐시를 다 깨는 것입니다. 이 다섯 개를 피하면 대부분의 운영 장애는 막을 수 있습니다."

---

## 참고

- OpenAI — Structured model outputs (서브셋·strict·거절/잘림 처리): https://developers.openai.com/api/docs/guides/structured-outputs
- OpenAI — Function calling 가이드: https://platform.openai.com/docs/guides/function-calling
- OpenAI API 레퍼런스 — `response_format`/`json_schema`/`strict`: https://developers.openai.com/api/reference/resources/chat/subresources/completions/methods/create
- Anthropic — Structured outputs (문법 캐시 24시간, 스키마 제약 목록): https://platform.claude.com/docs/en/build-with-claude/structured-outputs
- Anthropic — Structured outputs 소개(2025-11): https://claude.com/resources/articles/structured-outputs-on-the-claude-developer-platform
- Anthropic — Tool use 개요: https://docs.claude.com/en/docs/agents-and-tools/tool-use/overview
- Anthropic — Prompt caching: https://platform.claude.com/docs/en/build-with-claude/prompt-caching
- Gemini API — Structured output (스키마 서브셋, 미지원 제약 무시, 400 조건): https://ai.google.dev/gemini-api/docs/structured-output
- Spring AI — Structured Output: https://docs.spring.io/spring-ai/reference/api/structured-output.html
- Spring AI — Provider-Native Structured Output(`useProviderStructuredOutput`): https://docs.spring.io/spring-ai/reference/api/structured-output/native.html
- Spring AI — Tool Calling(`@Tool`, `requiresConfirmation`, ToolCallingAdvisor): https://docs.spring.io/spring-ai/reference/api/tools.html
- JSON Schema 2020-12 Core: https://json-schema.org/draft/2020-12/json-schema-core
- vLLM — Structured Outputs(guided decoding): https://docs.vllm.ai/en/latest/features/structured_outputs.html
- Outlines — 문법 기반 생성: https://github.com/dottxt-ai/outlines

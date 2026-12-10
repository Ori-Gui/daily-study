# [2026-12-10] 로컬·오픈웨이트 LLM 서빙과 경량화 — GGUF/GPTQ/AWQ 양자화 선택 기준, vLLM PagedAttention·연속 배칭, KV 캐시 메모리 산정(Llama-3-8B는 토큰당 128KiB), Ollama vs vLLM, Spring Boot 연동 함정

> **한 줄 핵심 요약**: LLM 추론의 병목은 **연산량이 아니라 메모리 대역폭**입니다. 디코딩 1토큰마다 모델 가중치 전체(2N 바이트)를 읽어야 하므로 산술 강도는 약 1 FLOP/byte로, A100의 약 150 FLOP/byte에 한참 못 미칩니다. 그래서 ① **가중치를 4비트로 줄이면**(Llama-3.1-8B: F16 14.96GiB → Q4_K_M 4.58GiB, 4.89 bpw) 같은 GPU에서 디코딩 속도와 배치 여유가 함께 올라가고, ② **KV 캐시를 페이지 단위로 관리하면**(vLLM PagedAttention, 낭비 4% 미만) 동시 요청 수가 늘어나며, ③ **KV 캐시 크기가 동시성의 상한**을 정합니다(Llama-3-8B는 토큰당 128KiB = 8K 컨텍스트에서 요청당 1GiB). 실무 사고는 대부분 "양자화 이름만 보고 고르기", "`num_ctx`·`max-model-len`을 기본값으로 두고 긴 문서를 넣기", "배치를 키워 처리량을 올리면서 p99 지연을 같이 올리는 것"에서 납니다. (RAG 검색 구조는 11-14, 구조화 출력은 12-02, 에이전트 오케스트레이션은 11-28, 평가 파이프라인은 12-06 노트와 이어집니다. 버전 기준일 2026-12 — vLLM·Ollama·llama.cpp는 기본값이 자주 바뀌므로 실제 적용 시 해당 버전의 `--help`·릴리스 노트로 재확인이 필요합니다.)

---

## 1. 개념 및 동작 원리

### 1.1 서빙 성능을 정하는 것은 GPU 코어가 아니라 HBM 대역폭

자기회귀 생성은 두 국면으로 나뉘고, 두 국면의 병목이 다릅니다.

| 국면 | 하는 일 | 행렬 모양 | 병목 | 지표 |
| --- | --- | --- | --- | --- |
| Prefill | 프롬프트 전체 토큰을 한 번에 통과 | `[seq_len, hidden] × [hidden, hidden]` | 연산(compute) | **TTFT**(첫 토큰까지 시간) |
| Decode | 토큰 1개씩 생성(직전 KV 재사용) | `[1, hidden] × [hidden, hidden]` | **메모리 대역폭** | **TPOT/ITL**(토큰 간 시간) |

디코딩 1스텝에서 필요한 것:

```text
연산량   ≈ 2 × N (FLOP)      # N = 파라미터 수, 곱셈 1 + 덧셈 1
메모리   ≈ 2 × N (byte)      # FP16 가중치를 전부 읽음
산술 강도 ≈ 1 FLOP/byte
```

- **A100 80GB**는 HBM 약 2TB/s, FP16 텐서 약 300 TFLOPS이므로 균형점(ridge point)이 **약 150 FLOP/byte**입니다. 산술 강도 1은 이보다 두 자릿수 낮으니, 코어가 99% 놀아도 대역폭이 꽉 차면 끝입니다.
- **그래서 4비트 양자화가 빨라집니다.** FLOP은 그대로인데 **읽는 바이트가 1/4**로 줄기 때문입니다. 예: 24GB 소비자용 GPU(대역폭 약 1,000GB/s)에서 8B 모델 Q4(4.58GiB)이면 이론 상한 `1,000 ÷ 4.9 ≈ 200 tok/s`, FP16(15GiB)이면 `≈ 67 tok/s`입니다. 실측은 커널 효율·오버헤드 때문에 이보다 낮습니다.
- **배치를 키우면 산술 강도가 배치 크기만큼 올라갑니다.** 가중치를 한 번 읽고 B개 요청을 처리하면 강도 ≈ B가 되어, B가 150 근처에서야 연산이 병목이 됩니다. 이 사실이 **연속 배칭이 처리량을 몇 배로 올리는 이유**입니다(1.6절).
- **반대로 배치를 키우면 지연은 늘어납니다.** 한 스텝에 더 많은 토큰을 처리하므로 각 요청의 TPOT가 커집니다. "처리량"과 "지연"은 같은 손잡이의 양끝입니다.

### 1.2 양자화 지형도 — 무엇을 몇 비트로 줄이는가

| 방식 | 대상 | 대표 기법 | 특징 |
| --- | --- | --- | --- |
| **Weight-only (W4A16)** | 가중치만 4비트, 연산은 FP16/BF16 | GPTQ, AWQ, GGUF K-quant | 구현·커널이 성숙, 디코딩(대역폭 병목)에 가장 효과적 |
| **Weight+Activation (W8A8)** | 가중치·활성값 모두 8비트 | SmoothQuant, FP8(per-tensor/per-channel) | prefill(연산 병목)까지 이득, Hopper/Ada의 FP8 커널 필요 |
| **KV 캐시 양자화** | KV 캐시를 FP8/INT8 | vLLM `--kv-cache-dtype fp8` | 동시성(메모리) 확보용, 품질 민감도는 모델별 |
| **학습 기반** | QAT | — | LLM에서는 비용이 커서 거의 쓰지 않음 |
| **저랭크 적응** | 가중치 동결 + 어댑터 | LoRA, QLoRA | 양자화가 아니라 **파인튜닝** 기법(1.8절) |

- **"4비트"는 실제로 4.0비트가 아닙니다.** 블록마다 스케일·제로포인트를 저장하므로 실효 비트(bpw)가 커집니다. llama.cpp 실측표에서 Q4_K_M은 **4.8944 bpw**, Q8_0은 **8.5008 bpw**입니다.
- **양자화 오차는 "중요한 가중치"에서 터집니다.** AWQ 논문은 전체 가중치의 **0.1~1%만 보호해도** 양자화 손실이 크게 줄어든다고 보고합니다(AWQ, MLSys 2024 Best Paper). GPTQ와 AWQ의 차이는 이 중요한 채널을 **어떻게 찾고 어떻게 지키는가**입니다(1.4절).
- **주의**: 4비트 이하로 내려가면 손실이 선형이 아니라 급격히 커집니다. 2비트(IQ1/IQ2) 양자화는 "돌아는 가는" 수준이고, 한국어·코드·긴 문맥처럼 토큰 분포가 치우친 작업에서 특히 취약합니다(2.7절).

### 1.3 GGUF와 llama.cpp — CPU·혼합 오프로드용 표준 포맷

**GGUF**는 llama.cpp 진영의 단일 파일 모델 포맷입니다. 가중치·토크나이저·프롬프트 템플릿·메타데이터를 한 파일에 담고, **mmap으로 통째 매핑**해 로딩을 빠르게 합니다.

| 항목 | 내용 |
| --- | --- |
| 포맷 | 단일 파일(GGUF), 메타데이터 KV 포함, 양자 타입이 텐서별로 다를 수 있음 |
| 실행 | CPU, Apple Silicon(Metal), NVIDIA(CUDA), AMD(ROCm/Vulkan) |
| 오프로드 | `-ngl N`(N개 레이어를 GPU로), 나머지는 CPU/RAM |
| 장점 | 설치가 가볍고, VRAM이 부족해도 **느리게라도 돌아감**, 모델 교체가 파일 복사 |
| 단점 | 고동시성 서버용 스케줄러가 아님(연속 배칭·PagedAttention 없음), GPU 처리량은 vLLM 계열이 우세 |

양자 타입 계열:

| 계열 | 예 | 특징 |
| --- | --- | --- |
| 레거시 | Q4_0, Q8_0 | 단순 block-wise, 빠르지만 효율 낮음 |
| **K-quant** | Q3_K_M, **Q4_K_M**, Q5_K_M, Q6_K | 슈퍼블록 + 서브블록, 텐서별 혼합(`_S`/`_M`/`_L`) |
| **i-quant** | IQ2_XXS, IQ3_XS, IQ4_XS | importance matrix(imatrix) 기반, 극저비트에서 품질 손실 완화 |

- **`_M`(medium)이 실무 기본값**입니다. llama.cpp 실측표(Llama-3.1-8B 기준, 파일 크기·처리량)에서 Q4_K_M은 **4.89bpw / 4.58GiB**, Q5_K_M은 **5.70bpw / 5.33GiB**, F16은 **16.0bpw / 14.96GiB**입니다. 즉 Q4_K_M은 원본의 약 **1/3 크기**로 줄면서도 실용 품질을 유지합니다.
- **imatrix를 쓰면 저비트 품질이 올라갑니다.** 캘리브레이션 텍스트로 각 텐서의 활성 중요도를 측정해 양자화 오차를 재분배하는 방식입니다(`--imatrix imatrix.gguf`). 2~3비트를 시도한다면 필수에 가깝습니다.
- **임베딩·출력 텐서는 따로 지정**할 수 있습니다(`--token-embedding-type q5_k`, `--output-tensor-type q6_k`, `--leave-output-tensor`). 다국어 모델은 임베딩 양자화에서 손실이 커지므로, 한국어 품질이 중요하면 임베딩만 높이는 조합이 유효합니다.
- **이미 양자화된 파일을 재양자화하면 품질이 크게 깎입니다**(`--allow-requantize` 경고). 반드시 **F16/BF16 원본에서** 양자화합니다.

### 1.4 GPTQ와 AWQ — 4비트 서버·GPU 서빙의 두 축

| 항목 | GPTQ (2022) | AWQ (2023, MLSys 2024) |
| --- | --- | --- |
| 핵심 아이디어 | **근사 2차 정보(Hessian)** 로 층별 오차를 보상하며 순차 양자화 | **활성값 분포**로 중요한 채널(0.1~1%)을 찾아 **스케일 업**해 보호 |
| 캘리브레이션 | 필요(수백 샘플), 재구성 최적화 | 필요(활성 통계만), **역전파·재구성 없음** |
| 과적합 위험 | 캘리브레이션 셋에 과적합해 **도메인 밖 성능이 흔들릴 수 있음** | 통계 기반이라 도메인 일반화가 상대적으로 안정 |
| 대표 성과 | 175B를 **약 4 GPU시간**에 3~4비트로, A100 **3.25배**·A6000 **4.5배** 속도 | TinyChat로 HF FP16 대비 평균 **3.2~3.3배**, 70B를 Jetson Orin 64GB에, 13B를 RTX 4070 8GB에서 **30 tok/s** |
| 실무 위치 | vLLM·TGI·Transformers에서 폭넓게 지원 | vLLM·TensorRT-LLM·LMDeploy·SageMaker 등에서 폭넓게 지원 |
| 고를 때 | 기존 GPTQ 체크포인트가 많고 호환성이 중요할 때 | 새로 양자화하고 **품질·일반화**를 우선할 때 |

- **둘 다 W4A16입니다.** 가중치는 4비트로 저장하지만 **연산은 16비트로 역양자화해서** 합니다. 그래서 "4비트라서 4배 빠르다"가 아니라 **"메모리 병목에서 최대 4배 가까이 빨라진다"** 가 정확한 표현입니다. 연산 병목인 prefill 구간에서는 이득이 작습니다.
- **group size(보통 128)가 품질-크기 손잡이**입니다. 그룹이 작을수록 정밀하지만 스케일 저장 오버헤드가 커집니다. `group_size=128`이 사실상 표준입니다.
- **체크포인트 이름의 `-GPTQ`/`-AWQ`, `-w4a16`, `group_size`를 확인**해야 합니다. 같은 모델명이라도 양자화 방식·그룹 크기가 다르면 품질과 속도가 다릅니다.
- **AWQ는 `--dtype half`(FP16)를 권장**합니다(vLLM 문서). BF16으로 올리면 커널 선택이 달라져 오히려 느려지거나 오류가 나는 조합이 있습니다.

### 1.5 vLLM PagedAttention — KV 캐시를 OS 페이징처럼

문제: 기존 서빙은 요청마다 **최대 길이만큼 KV 캐시를 미리 예약**했습니다. 실제로는 짧게 끝나는 요청이 대부분이라 **메모리의 60~80%가 낭비**(내부 단편화·과예약)됩니다.

해결: KV 캐시를 **고정 크기 블록(페이지)으로 쪼개고, 논리 블록 → 물리 블록 매핑을 블록 테이블로** 관리합니다.

```text
요청 A (논리 블록 0,1,2)          물리 블록 풀
  logical 0 ──▶ block #7   [t0..t15]     ┌───┐
  logical 1 ──▶ block #2   [t16..t31]    │ 1 │◀── 요청 B의 logical 0과 공유
  logical 2 ──▶ block #9   [t32..t47]    │ 2 │
                                         │ 7 │
                                         └───┘
```

- **낭비는 마지막 블록 하나뿐** → 실사용 메모리 낭비 **4% 미만**(vLLM 측정).
- **블록 공유 + Copy-on-Write**: 같은 프롬프트로 여러 답을 뽑는 병렬 샘플링·beam search에서 프롬프트 블록을 공유해 메모리를 **최대 55%** 줄이고 처리량을 **최대 2.2배** 올립니다.
- **prefix caching으로 승격**: 시스템 프롬프트·RAG 문서처럼 **앞부분이 같은 요청**이 반복되면, 해시가 일치하는 블록을 재사용해 prefill을 건너뜁니다. 블록 해시 크기 단위로만 적중하므로, 프롬프트 **앞부분을 고정**하는 것이 적중률의 핵심입니다(동적 값은 뒤로).
- **블록 크기는 버전에 따라 다릅니다.** vLLM 0.6.x는 `block_size=16`이 기본이었고, 현재 main 계열은 **64**가 기본입니다(작을수록 단편화↓·테이블 오버헤드↑). 적용 버전에서 `vllm serve --help`로 확인해야 합니다.
- **블록 테이블은 GPU에 있고 커널이 직접 인덱싱**합니다. "페이징을 소프트웨어로 흉내 내면 느려진다"는 우려와 달리, 커널이 블록 테이블을 읽어 gather하는 방식이라 연속 메모리와 성능 차이가 거의 없습니다.

### 1.6 연속 배칭과 chunked prefill — 처리량의 실제 엔진

**정적 배칭(static batching)** 은 배치 안 모든 요청이 **가장 긴 요청이 끝날 때까지** 함께 돌아야 합니다. 짧은 요청이 끝나도 슬롯이 비지 않아 GPU가 놀고, 새 요청은 배치가 끝날 때까지 대기합니다.

**연속 배칭(continuous / iteration-level batching)** 은 **매 디코딩 스텝마다** 배치를 다시 구성합니다.

```text
스텝 1  [A][B][C][D]        ← 4개 동시
스텝 2  [A][B][C][D]
스텝 3  [A][B][C][E]        ← D 종료, 대기 중이던 E를 즉시 투입
스텝 4  [A][F][C][E]        ← B 종료, F 투입
```

- **처리량이 오르는 이유**: 1.1절의 산술 강도가 배치 크기에 비례해 올라가, 같은 바이트를 읽고 더 많은 토큰을 냅니다.
- **지연은 나빠질 수 있습니다**: 슬롯이 꽉 차 있으면 새 요청의 **TTFT가 대기열만큼 늘어납니다**. 그래서 vLLM은 KV가 부족하면 **preempt(선점)** 하며, 기본 모드는 `RECOMPUTE`(V1)입니다. 로그에 `PreemptionMode.RECOMPUTE` 경고가 반복되면 KV 고갈 신호입니다(2.6절).
- **chunked prefill**: 긴 프롬프트(수만 토큰)를 잘게 쪼개 디코딩 요청과 같은 스텝에 섞습니다. 긴 프롬프트 하나가 **다른 사용자의 TPOT를 수 초 늘리는 현상(head-of-line blocking)** 을 막습니다. V1에서는 기본 활성입니다.
- **대표 수치**: vLLM은 HF Transformers 대비 **최대 24배**, TGI 대비 **2.2~3.5배** 처리량을 보고했습니다(LLaMA-7B/A10G, 13B/A100, ShareGPT 분포).

### 1.7 KV 캐시 메모리 산정 — 동시성의 상한을 정하는 공식

```text
KV bytes/token = 2 × L × H_kv × d_head × bytes_per_elem
                 (K와 V) (층수) (KV 헤드 수) (헤드 차원) (FP16=2)
```

**Llama-3-8B 예시** (config: `num_hidden_layers=32`, `num_key_value_heads=8`, `hidden_size=4096`, `num_attention_heads=32` → `d_head=128`):

```text
2 × 32 × 8 × 128 × 2 byte = 131,072 byte = 128 KiB / 토큰
8,192 토큰 컨텍스트  → 128KiB × 8192 = 1 GiB / 요청
32,768 토큰          → 4 GiB / 요청
```

| 모델 | L | H_kv | d_head | KV/토큰(FP16) | 8K 컨텍스트 |
| --- | --- | --- | --- | --- | --- |
| Llama-3-8B (GQA) | 32 | 8 | 128 | **128 KiB** | 1 GiB |
| MHA 동일 크기(H_kv=32) | 32 | 32 | 128 | 512 KiB | 4 GiB |
| 70B급(GQA, 80층·8헤드·128) | 80 | 8 | 128 | 320 KiB | 2.5 GiB |

- **GQA가 KV를 1/4로 줄입니다.** 8B 모델이 32K 컨텍스트를 감당하는 이유가 여기 있습니다. MHA였다면 같은 컨텍스트에 4GiB가 필요합니다.
- **24GB GPU 시나리오**: 8B를 FP16(가중치 16GiB)로 올리면 KV 예산이 6GiB 남아 8K 요청 **6개**가 한계입니다. AWQ 4비트(가중치 약 5.7GiB)로 바꾸면 KV 예산이 17GiB로 늘어 **17개**까지 가능합니다. **"양자화가 동시성을 3배로 늘린다"** 는 말의 실체가 이 계산입니다.
- **모델 가중치 외에 상시 필요한 것**: CUDA 컨텍스트·활성값·CUDA 그래프 버퍼(수백 MiB~수 GiB), 그리고 vLLM의 경우 torch.compile 캐시. `nvidia-smi`의 used와 KV 예산은 다릅니다.
- **FP8 KV 캐시**(`--kv-cache-dtype fp8`)를 쓰면 KV가 절반이 되어 동시성이 2배가 되지만, 긴 문맥에서 품질 저하가 보고되는 모델이 있으므로 **태스크 평가로 확인**해야 합니다.

### 1.8 LoRA와 QLoRA — 양자화된 모델을 "학습"하는 법

| 항목 | Full Fine-tuning | LoRA | QLoRA |
| --- | --- | --- | --- |
| 학습 대상 | 전체 가중치 | 저랭크 행렬 `B·A`만 | 동결된 **4비트** 가중치 + 저랭크 행렬 |
| 메모리 | 가중치+그래디언트+옵티마이저(Adam이면 가중치의 수 배) | 옵티마이저 상태가 어댑터에만 | 베이스가 NF4(≈1/4) + 이중 양자화 |
| 대표 수치 | — | GPT-3 175B 기준 학습 파라미터 **1/10,000**, GPU 메모리 **1/3** | 33B를 24GB, **65B를 단일 48GB** GPU에서 |
| 추론 지연 | — | `W + BA`를 **병합(merge)** 하면 **0** | 병합하면 0(단, 병합 시 4비트 이점은 사라짐) |

- **저랭크 분해**: `ΔW = B·A`, `B ∈ R^{d×r}`, `A ∈ R^{r×k}`, 스케일은 보통 `α/r`. r은 8~64가 흔하고, `α`는 `2r` 또는 `r`로 두는 관행이 많습니다.
- **`target_modules`가 성능을 좌우합니다.** attention의 `q_proj, k_proj, v_proj, o_proj`만 vs MLP(`gate_proj, up_proj, down_proj`)까지 포함하면 후자가 보통 우세합니다.
- **QLoRA 3요소**: ① **NF4**(정규분포 가중치에 정보이론적으로 최적인 4비트 타입), ② **이중 양자화**(양자화 상수를 다시 양자화, 파라미터당 약 **0.4비트** 절감 — HF bitsandbytes 문서 기준, QLoRA 논문은 0.37비트), ③ **paged optimizer**(메모리 스파이크를 CPU로 스왑).
- **QLoRA는 학습 기법입니다.** "QLoRA 모델"이라고 부르는 배포 아티팩트는 대개 **4비트 베이스 + 어댑터**이고, 서빙 시 어댑터를 얹거나 병합해 씁니다. vLLM은 `--enable-lora`로 **어댑터 다중 서빙**(요청별 `model` 이름으로 선택)을 지원합니다.
- **함정**: 4비트 베이스에 LoRA를 학습하면 **양자화 오차가 학습 대상이 아니라서** 보정되지 않습니다. 품질이 아쉬우면 16비트 베이스 + LoRA로 학습한 뒤 배포만 양자화하는 편이 낫습니다(학습 메모리는 더 듭니다).

### 1.9 스택 선택표 — 무엇을 언제 쓰나

| 스택 | 잘하는 것 | 약한 것 | 대표 상황 |
| --- | --- | --- | --- |
| **llama.cpp / GGUF** | CPU·Mac·저VRAM, 느린 링크에서도 실행, 파일 하나로 배포 | 고동시성 스케줄링 없음 | 개인 노트북, 엣지, 오프라인 데모 |
| **Ollama** | `ollama run` 한 줄, Modelfile, 로컬 API(11434), 모델 관리 | 기본 컨텍스트 4096, 동시성 제한, 세밀한 튜닝 부족 | 개발·실험·사내 소규모 도구 |
| **vLLM** | PagedAttention·연속 배칭·prefix caching, **OpenAI 호환 API**, LoRA 다중 서빙, 텐서 병렬 | GPU 필수, 옵션이 많고 버전차 큼 | 서비스 백엔드, 배치 추론 |
| **TGI / SGLang / TensorRT-LLM** | TGI는 HF 생태계 통합, SGLang은 복잡한 프롬프트·구조화 출력(RadixAttention), TRT-LLM은 NVIDIA 최고 성능 | 각각 생태계·빌드 제약 | 특수 요구(최고 성능, 복잡 파이프라인) |

- **초기 판단 기준**: "노트북에서 돌려본다" → Ollama/llama.cpp, "HTTP API 뒤에 여러 사용자가 붙는다" → vLLM.
- **Ollama도 결국 llama.cpp 위에서 돕니다.** 그래서 GGUF 양자화 품질·`num_ctx`·`-ngl` 같은 개념이 그대로 적용됩니다.

---

## 2. 실무 적용 및 주의사항 (Edge Cases)

### 2.1 내 GPU에 뭐가 들어가나 — 사이즈 계산표

`가중치 GiB ≈ 파라미터(B) × bpw ÷ 8 × 1.0737` (GiB 환산), 여기에 KV·활성값·CUDA 컨텍스트를 더합니다.

| 모델 | F16 | Q8_0(8.5bpw) | Q5_K_M(5.7bpw) | Q4_K_M(4.89bpw) | Q3_K_M(4.0bpw) |
| --- | --- | --- | --- | --- | --- |
| 8B | 14.96 GiB | 7.95 GiB | 5.33 GiB | **4.58 GiB** | 3.74 GiB |
| 70B | ≈131 GiB | ≈74 GiB | ≈50 GiB | **43.1 GB** | ≈35 GiB |
| 405B | ≈755 GiB | ≈430 GiB | ≈288 GiB | **249.1 GB** | ≈203 GiB |

- **8B 행의 모든 값과 70B/405B의 Q4_K_M은 llama.cpp 공식 실측표 값**이고, 나머지 칸은 `파라미터 수 × bpw ÷ 8`로 계산한 추정치입니다(±5%, 토크나이저·임베딩 포함 여부에 따라 달라짐).
- 학습 원본은 보통 **BF16(2바이트)** 이고, llama.cpp 표의 "original size"(8B 32.1GB, 70B 280.9GB)는 **F32 변환본** 기준입니다. 그래서 원본 크기를 "F16의 2배"로 오해하기 쉽습니다.

- **12GB GPU**: 8B는 Q4~Q5가 현실적, **4K 컨텍스트**면 KV 0.5GiB로 여유. 14B는 Q4에 빠듯(부분 오프로드).
- **24GB GPU**: 8B Q4는 매우 여유(AWQ/vLLM 배치 서빙 적합), 14B Q4/Q5 가능, 32B Q3~Q4는 컨텍스트를 줄여야 함.
- **70B는 4비트로도 43GiB**입니다. 24GB 한 장으로는 불가능하고, 2×48GB 또는 4×24GB(텐서 병렬)가 필요합니다. **부분 오프로드**로 돌릴 수는 있지만 토큰/초가 한 자릿수로 떨어집니다.
- **컨텍스트를 2배로 늘리면 KV도 2배**입니다. "모델이 들어간다"와 "원하는 컨텍스트×동시성으로 돌아간다"는 다른 문제입니다(1.7절 공식으로 먼저 계산).

### 2.2 llama.cpp로 직접 양자화하기

```bash
# 1) HF 모델 → GGUF(BF16)
python convert_hf_to_gguf.py --outfile model-bf16.gguf --outtype bf16 --remote <org>/<model>

# 2) 캘리브레이션 텍스트로 importance matrix 생성(저비트일수록 중요)
#    imatrix는 llama-imatrix로 생성하며, 도메인 텍스트(한국어 문서·코드 등)를 넣는 것이 좋습니다.
llama-imatrix -m model-bf16.gguf -f calib-ko.txt -o imatrix.gguf

# 3) Q4_K_M 양자화 (다국어면 임베딩을 조금 높게)
./build/bin/llama-quantize --imatrix imatrix.gguf \
  --token-embedding-type q5_k \
  model-bf16.gguf model-Q4_K_M.gguf Q4_K_M

# 4) 실행: GPU 레이어 99개(=전부), 컨텍스트 8192
./build/bin/llama-cli -m model-Q4_K_M.gguf -ngl 99 -c 8192 -p "다음을 요약해줘: ..."
```

- **`-c`(context)를 지정하지 않으면 모델 학습 컨텍스트(예: 8192)를 그대로 잡습니다.** KV까지 포함해 VRAM이 부족하면 로딩이 실패하거나 CPU로 밀립니다.
- **`-ngl`은 "레이어 수"이지 "GB"가 아닙니다.** 8B는 보통 32~33층이라 `-ngl 99`면 전부 GPU입니다. 일부만 올리면 나머지가 CPU에서 돌아 **토큰/초가 급락**합니다(`ollama ps`의 `48%/52% CPU/GPU` 같은 표시).
- **mmap 기본 활성**: 모델이 RAM+VRAM에 걸쳐 매핑되므로, RAM이 부족하면 스래싱으로 수십 배 느려집니다. 이때는 `--no-mmap`으로 강제 로딩하거나 모델을 줄입니다.

### 2.3 vLLM 기동과 튜닝 — 실제로 만지는 손잡이

```bash
vllm serve Qwen/Qwen3-8B-AWQ \
  --served-model-name local-8b \
  --dtype half \
  --max-model-len 8192 \
  --max-num-seqs 64 \
  --enable-prefix-caching \
  --gpu-memory-utilization 0.90 \
  --api-key "$LOCAL_LLM_KEY" \
  --port 8000
```

| 옵션 | 의미 | 실무 포인트 |
| --- | --- | --- |
| `--max-model-len` | 프롬프트+출력 최대 길이 | **KV 예산을 직접 깎는 손잡이**. 8K→4K면 동시성이 2배 |
| `--gpu-memory-utilization` | 인스턴스가 쓸 GPU 메모리 비율 | 버전차 큼(아래 주의) |
| `--max-num-seqs` | 한 스텝에 처리할 최대 시퀀스 | 처리량↔지연 손잡이. 작으면 p99 지연 안정, 크면 처리량↑ |
| `--max-num-batched-tokens` | 한 스텝 토큰 수 상한 | `max_num_seqs`보다 작으면 기동 실패(검증 로직 있음) |
| `--enable-prefix-caching` | 접두부 KV 재사용 | 시스템 프롬프트·RAG에서 prefill 비용 절감 |
| `--tensor-parallel-size` | 가중치를 GPU에 분할 | 70B급 필수. GPU 간 동기화 오버헤드 증가 |
| `--api-key` | Bearer 인증 | **공인 인터넷에 그대로 열지 말 것**(2.9절) |

- **`gpu_memory_utilization` 기본값이 바뀌었습니다.** vLLM 0.6.x는 **0.90**이었고, 현재 main 계열은 CUDA/ROCm에서 **확장형 KV 캐시(extensible KV cache)** 를 쓰며 기본 **1.0**(측정 기반), 그 외 플랫폼은 **0.92**입니다. 문서도 "명시적으로 낮추면 KV가 줄어든다"고 경고합니다. **블로그 예제를 그대로 복사하면 버전에 따라 반대로 동작**할 수 있습니다.
- **블록 크기·`max_num_seqs` 기본값도 세대별로 다릅니다**(0.6.x: 블록 16·시퀀스 256 / 현재 main: 블록 64·시퀀스 128). 튜닝 전에 `--help`로 실제 기본값을 확인하세요.
- **preemption 경고가 뜨면** ① `--max-model-len`을 줄이고 ② `--max-num-seqs`를 낮추고 ③ `--tensor-parallel-size`를 늘리는 순서로 대응합니다. 재계산(RECOMPUTE)은 처리량을 갉아먹습니다.
- **모델 로딩 실패의 흔한 원인**: `max_model_len`이 모델 최대치보다 큼, AWQ인데 `--dtype bfloat16`, `max_num_batched_tokens < max_num_seqs`, KV가 안 들어가는 컨텍스트.

### 2.4 Ollama 운영 함정 — 기본값이 조용히 자르는 것들

```dockerfile
# Modelfile
FROM ./model-Q4_K_M.gguf
PARAMETER num_ctx 8192          # 기본 4096 → 긴 문서는 여기서 잘립니다
PARAMETER num_gpu 99
PARAMETER temperature 0.2
PARAMETER stop "<|eot_id|>"
SYSTEM "너는 한국어 기술 문서 요약 도우미다. 모르면 모른다고 답한다."
```

- **기본 컨텍스트가 4096토큰**입니다(Ollama 문서). RAG로 문서 10장을 넣으면 **뒷부분이 조용히 잘려** "문서에 없는 내용"처럼 보이는 사고가 납니다. `num_ctx` 또는 `OLLAMA_CONTEXT_LENGTH`로 명시하세요.
- **`num_ctx`를 올리면 메모리가 즉시 늘어납니다.** 8B Q4에서 8K면 KV 약 1GiB, 32K면 4GiB. 8GB GPU에서 32K를 잡으면 CPU로 밀려 **수 배 느려질 수 있습니다**.
- **모델은 유휴 시 메모리에서 내려갑니다**(기본 `keep_alive` 5분). 첫 요청이 로딩 때문에 수십 초 걸리는 현상의 원인이며, `OLLAMA_KEEP_ALIVE`로 조절합니다.
- **동시성**: 기본은 사실상 순차 처리(`OLLAMA_NUM_PARALLEL`로 조절, 기본 1)입니다. 여러 사용자가 붙는 서비스에 그대로 쓰면 요청이 줄을 섭니다 — 이때가 vLLM으로 옮길 시점입니다.
- **기본 바인딩은 `127.0.0.1:11434`** 입니다. 외부 노출 시 `OLLAMA_HOST`로 열게 되는데, 인증이 없으므로 **리버스 프록시 + 인증 + 사설망**이 전제입니다(12-04 Nginx, 12-08 VPC 노트의 원칙 그대로).

### 2.5 Spring Boot에서 로컬 LLM 붙이기 — OpenAI 호환 API 활용

vLLM·Ollama·TGI 모두 **OpenAI 호환 `/v1/chat/completions`** 를 제공하므로, 클라이언트 코드는 공급자 교체에 거의 영향받지 않습니다.

```java
// build.gradle: implementation 'org.springframework.boot:spring-boot-starter-web'
// application.yml
// llm:
//   base-url: http://localhost:8000/v1
//   api-key: ${LOCAL_LLM_KEY}
//   model: local-8b
//   read-timeout: 120s

@Configuration
class LlmClientConfig {

    @Bean
    RestClient llmRestClient(
            @Value("${llm.base-url}") String baseUrl,
            @Value("${llm.api-key}") String apiKey,
            @Value("${llm.read-timeout:120s}") Duration readTimeout) {

        var factory = new SimpleClientHttpRequestFactory();
        factory.setConnectTimeout(Duration.ofSeconds(3));   // 로컬이므로 짧게
        factory.setReadTimeout(readTimeout);                // 생성 시간은 길게

        return RestClient.builder()
                .baseUrl(baseUrl)
                .requestFactory(factory)
                .defaultHeader(HttpHeaders.AUTHORIZATION, "Bearer " + apiKey)
                .defaultHeader(HttpHeaders.CONTENT_TYPE, MediaType.APPLICATION_JSON_VALUE)
                .build();
    }
}

// 요청/응답 DTO — 서버는 snake_case를 기대합니다
record Message(String role, String content) {}

record ChatRequest(
        String model,
        List<Message> messages,
        double temperature,
        @JsonProperty("max_tokens") int maxTokens) {}

record Choice(Message message, @JsonProperty("finish_reason") String finishReason) {}

record ChatResponse(List<Choice> choices, Usage usage) {}

record Usage(@JsonProperty("prompt_tokens") int promptTokens,
             @JsonProperty("completion_tokens") int completionTokens) {}

@Service
class SummaryService {

    private final RestClient client;
    private final String model;

    SummaryService(RestClient llmRestClient, @Value("${llm.model}") String model) {
        this.client = llmRestClient;
        this.model = model;
    }

    String summarize(String document) {
        var request = new ChatRequest(
                model,
                List.of(new Message("system", "한국어로 3문장 요약. 문서에 없으면 '없음'이라고만 답한다."),
                        new Message("user", document)),
                0.2,
                512);

        ChatResponse response = client.post()
                .uri("/chat/completions")
                .body(request)
                .retrieve()
                .body(ChatResponse.class);

        if (response == null || response.choices().isEmpty()) {
            throw new IllegalStateException("LLM 응답이 비었습니다");
        }
        Choice choice = response.choices().get(0);

        // 잘린 응답은 조용히 반쪽짜리가 됩니다 — 반드시 확인
        if ("length".equals(choice.finishReason())) {
            log.warn("max_tokens 도달로 응답이 잘렸습니다. completionTokens={}",
                    response.usage().completionTokens());
        }
        return choice.message().content();
    }
}
```

- **`finish_reason`을 반드시 봅니다.** `length`면 `max_tokens`에서 잘린 것이고, JSON을 기대했다면 파싱 단계에서 터집니다. `max_tokens`를 넉넉히 잡되, 서버의 `max_model_len`을 넘으면 요청 자체가 400으로 거절됩니다.
- **읽기 타임아웃이 프록시보다 짧으면 504를 내가 만듭니다.** Nginx `proxy_read_timeout`(기본 60s)이 앱 타임아웃(120s)보다 짧으면, 앱은 기다리는데 게이트웨이가 먼저 끊습니다. **프록시 ≥ 앱 ≥ 모델 최대 생성시간** 순으로 맞추세요.
- **스트리밍(SSE)** 은 체감 지연(TTFT)을 크게 줄입니다. Spring MVC라면 `SseEmitter`(타임아웃 명시) 또는 WebFlux `Flux<ServerSentEvent<String>>`을 쓰고, **Tomcat 비동기 타임아웃 기본값(30초)** 이 스트림을 끊지 않도록 `spring.mvc.async.request-timeout`을 설정합니다.
- **Spring AI를 쓴다면** `spring.ai.openai.base-url=http://localhost:8000/v1`, `spring.ai.openai.api-key=dummy`, `spring.ai.openai.chat.options.model=local-8b`로 OpenAI 호환 서버를 그대로 붙일 수 있습니다(로컬 서버는 키를 검증하지 않지만 형식상 더미가 필요).
- **재시도 정책**: 429(대기열)·503(`max_num_queued_reqs` 초과)은 재시도 가치가 있고, 400(길이 초과)은 재시도해도 실패합니다. 멱등성 관점은 11-19 노트와 같은 원칙입니다.

### 2.6 양자화 품질 검증 — perplexity 하나로는 부족합니다

| 지표 | 무엇을 보나 | 한계 |
| --- | --- | --- |
| Perplexity(ppl) | 다음 토큰 예측 난이도 | 사람이 느끼는 유창성·지시 준수와 어긋날 수 있음 |
| KL divergence | 원본 대비 분포 차이 | 계산 비용, 임계값이 절대적이지 않음 |
| 태스크 평가 | 내 업무 데이터로 정답률·형식 준수율 | 평가셋이 없으면 만들어야 함(가장 정직) |
| A/B 블라인드 | 실제 사용자 선호 | 비용·시간 |

- **반드시 내 도메인으로 평가**합니다. 한국어 요약, 사내 용어, 코드 생성, JSON 형식 준수 — 이 네 가지는 양자화에 민감도가 다릅니다.
- **저비트에서 특히 무너지는 것**: ① 다국어 토큰(한국어 조사·어미), ② 긴 문맥에서의 위치 추적, ③ 코드의 정확한 식별자, ④ 수치 계산.
- **"perplexity는 그대로인데 JSON이 깨진다"** 가 흔합니다. 형식 준수는 **구조화 출력(문법 제약 디코딩)** 으로 강제하는 편이 안전합니다(12-02 노트).
- **평가 자동화**: 12-06 노트의 LLM-as-a-Judge 파이프라인에 **양자화 전/후 모델을 같은 프롬프트로 돌려 비교**하는 회귀 게이트를 붙이면, 모델 교체 시 조용한 품질 하락을 막을 수 있습니다.

### 2.7 장애 진단표

| 증상 | 원인 후보 | 확인 |
| --- | --- | --- |
| 첫 응답이 수십 초 | Ollama 모델 언로드 후 재로딩, torch.compile 캐시 미스 | `ollama ps`, vLLM 기동 로그의 컴파일 시간 |
| 토큰/초가 갑자기 1/5 | CPU 오프로드 발생(`-ngl` 부족·VRAM 초과) | `ollama ps`의 CPU/GPU 비율, `nvidia-smi` |
| 응답 뒷부분이 잘림 | `num_ctx`(Ollama 4096)·`max_model_len`·`max_tokens` | 요청 파라미터와 서버 로그 |
| 반복적 preemption 경고 | KV 고갈 | `--max-model-len`·`--max-num-seqs` 조정 |
| 처리량은 좋은데 p99 지연 폭증 | 배치 과대, 긴 프롬프트의 HOL 블로킹 | `max_num_batched_tokens`, chunked prefill |
| 같은 프롬프트인데 결과가 매번 다름 | temperature>0, 시드 미고정 | `temperature=0` 또는 `seed` 고정 |
| GPU 메모리는 남는데 OOM | CUDA 컨텍스트·단편화, 다른 프로세스 | `nvidia-smi`, `gpu_memory_utilization` 조정 |
| 한국어만 이상하게 깨짐 | 임베딩·저비트 양자화 손실, 토크나이저 불일치 | Q5_K 이상·임베딩 q5_k로 재양자화 |

- **시드·temperature를 고정하지 않으면 재현이 불가능**합니다. 장애 분석·회귀 테스트에서는 `temperature=0`(또는 매우 낮게) + `seed` 고정이 기본입니다.
- **"로컬이라서 느리다"고 단정하기 전에** `nvidia-smi`의 GPU 사용률과 메모리, `ollama ps`의 오프로드 비율을 먼저 봅니다. 대부분은 **모델이 GPU에 없어서** 느립니다.

### 2.8 비용 — self-host가 언제 싸지는가

```text
월 GPU 비용 = 시간당 요금 × 730 (24/7 가동)
토큰당 원가 = 월 GPU 비용 ÷ 월 생성 토큰 수
손익분기 토큰 수 = 월 GPU 비용 ÷ API 백만토큰 단가 × 1,000,000
```

- **예시(가정 명시)**: 24GB GPU를 시간당 $0.8로 빌리면 월 **$584**. API 출력 단가가 백만 토큰당 $0.6이라면 손익분기는 **약 9.7억 토큰/월**입니다. 즉 **소규모 서비스는 API가 압도적으로 싸고**, self-host는 ① 데이터가 외부로 나가면 안 될 때 ② 지속적으로 대량 처리할 때 ③ 모델·프롬프트를 완전히 통제해야 할 때 정당화됩니다.
- **숨은 비용**: 유휴 시간(24/7이면 사용률이 낮아도 과금), 운영 인력, 모델 업그레이드, 평가 파이프라인, GPU 확보 리드타임.
- **절감 수단**: ① 배치 추론(오프라인은 야간 스팟) ② prefix caching으로 prefill 재계산 제거 ③ 작은 모델 + 좋은 프롬프트/RAG(가장 큰 절감) ④ FP8 KV로 동시성 확보.
- **비용 계산은 토큰 기준으로 비교**해야 합니다. "GPU가 남는다"는 이유로 큰 모델을 올리면 품질은 올라도 토큰당 원가가 오릅니다.

### 2.9 보안·라이선스 — 로컬이라고 안전한 게 아닙니다

- **프롬프트·응답이 로그에 남습니다.** vLLM은 요청 로깅 옵션에 따라 프롬프트를 남기고, 프록시·APM도 본문을 기록할 수 있습니다. 개인정보·사내 기밀이 들어간다면 **본문 로깅을 끄고**, 필요하면 마스킹합니다.
- **인증 없는 엔드포인트가 기본**입니다(Ollama 11434, vLLM은 `--api-key`를 줘야 인증). 사내망에 두더라도 **사설 서브넷 + 보안 그룹**으로 좁히는 것이 기본입니다(12-08 노트).
- **모델 라이선스는 모델마다 다릅니다.** Llama 계열은 커뮤니티 라이선스(사용 규모 조건), Gemma는 별도 약관, Qwen·Mistral 계열은 Apache-2.0이 흔합니다. **상용 배포 전 확인**이 필요합니다.
- **프롬프트 인젝션은 로컬에서도 그대로**입니다. 로컬 모델이 사내 도구를 호출하는 에이전트라면 11-23 노트의 방어 설계가 그대로 적용됩니다.
- **모델 파일도 공급망입니다.** GGUF/AWQ 체크포인트는 임의 코드가 아니라 가중치지만, `trust_remote_code`가 필요한 모델·커스텀 커널은 코드 실행 위험이 있습니다.

### 2.10 점검 체크리스트

- [ ] 목표 컨텍스트×동시성으로 **KV 캐시 계산**을 했는가(1.7절 공식)
- [ ] 모델이 **전부 GPU에 올라갔는가**(`ollama ps`, `nvidia-smi`)
- [ ] `num_ctx`/`max_model_len`이 **기본값에 잘리고 있지 않은가**
- [ ] `finish_reason=length`를 **애플리케이션이 감지**하는가
- [ ] 프록시·앱·모델의 **타임아웃 순서**가 맞는가
- [ ] 양자화 등급을 **내 도메인 데이터로 평가**했는가(한국어·코드·JSON)
- [ ] `temperature`·`seed`가 용도에 맞게 고정되었는가
- [ ] 엔드포인트에 **인증·네트워크 제한**이 있는가
- [ ] 모델 **라이선스**를 확인했는가
- [ ] preemption·429·503에 대한 **재시도/서킷브레이커**가 있는가
- [ ] self-host 비용이 API 대비 **토큰당 원가로** 정당한가

---

## 3. 기술 면접 / 실전 예상 질문 & 답변 팁

- **Q. LLM 추론에서 GPU 연산량이 아니라 메모리 대역폭이 병목이라고 하는 이유는?**
  - **A.** "자기회귀 디코딩은 토큰 1개를 만들 때마다 모델 가중치 전체를 읽어야 합니다. 연산은 토큰당 약 2N FLOP인데 메모리는 2N 바이트를 읽으니 산술 강도가 약 1 FLOP/byte입니다. A100의 균형점은 약 150 FLOP/byte라서 코어는 거의 놀고 대역폭만 포화됩니다. 그래서 가중치를 4비트로 줄이면 연산량은 그대로인데 읽는 바이트가 1/4이 되어 빨라지고, 배치를 키우면 같은 가중치로 여러 요청을 처리해 강도가 올라가 처리량이 늘어납니다."

- **Q. 4비트 양자화를 해도 품질이 크게 떨어지지 않는 이유는?**
  - **A.** "LLM은 과대 매개변수화되어 있고, 성능에 결정적인 가중치가 일부(약 0.1~1%)에 집중되어 있습니다. AWQ는 활성값 분포로 그 채널을 찾아 스케일을 키워 상대 오차를 줄이고, GPTQ는 층별 2차 정보로 오차를 보상합니다. 다만 3비트 이하로 내려가면 손실이 급격해지고, 한국어·코드처럼 분포가 다른 작업에서는 체감 저하가 커서 도메인 평가가 필수입니다."

- **Q. GPTQ와 AWQ의 차이는?**
  - **A.** "둘 다 4비트 가중치 전용(W4A16) 사후 양자화입니다. GPTQ는 헤시안 근사로 층별 재구성 오차를 최소화하며 순차적으로 양자화하고, AWQ는 역전파나 재구성 없이 활성값 통계로 중요한 채널을 스케일 업해 보호합니다. GPTQ는 캘리브레이션 셋에 과적합해 도메인 밖 성능이 흔들릴 수 있다는 지적이 있고, AWQ는 그 일반화가 상대적으로 안정적입니다."

- **Q. vLLM이 HuggingFace Transformers보다 훨씬 빠른 이유를 설명해 보세요.**
  - **A.** "두 가지입니다. 첫째, PagedAttention이 KV 캐시를 고정 크기 블록으로 나눠 논리-물리 매핑으로 관리해 기존의 과예약·단편화 낭비(60~80%)를 4% 미만으로 줄입니다. 그래서 같은 메모리에 더 많은 시퀀스를 넣을 수 있습니다. 둘째, 연속 배칭으로 매 디코딩 스텝마다 배치를 재구성해 짧은 요청이 끝나면 즉시 새 요청을 채웁니다. 정적 배칭은 가장 긴 요청이 끝날 때까지 슬롯이 놀아 GPU 활용률이 떨어집니다."

- **Q. KV 캐시 크기를 계산해 보세요. Llama-3-8B, 8K 컨텍스트, FP16.**
  - **A.** "KV 바이트/토큰 = 2 × 층수 × KV헤드 수 × 헤드차원 × 2바이트입니다. Llama-3-8B는 32층, KV헤드 8개, 헤드차원 128이라 2×32×8×128×2 = 131,072바이트, 128KiB입니다. 8,192토큰이면 1GiB입니다. GQA가 KV 헤드를 8개로 줄여 MHA 대비 1/4이기 때문에 가능한 수치입니다."

- **Q. 그렇다면 24GB GPU에 8B 모델을 올리면 동시에 몇 요청을 처리할 수 있나요?**
  - **A.** "가중치가 FP16이면 16GiB라 KV 예산이 약 6~7GiB로 8K 요청 6개 정도입니다. AWQ 4비트면 가중치가 약 5.7GiB라 KV 예산이 17GiB로 늘어 17개까지 가능합니다. 실제로는 활성값·CUDA 컨텍스트·CUDA 그래프 버퍼가 더 필요하므로 측정으로 확인하고, vLLM 로그의 KV 블록 수와 preemption 발생 여부로 판단합니다."

- **Q. 배치를 키우면 처리량은 오르는데 왜 지연이 나빠지나요?**
  - **A.** "한 스텝에서 더 많은 토큰을 처리하므로 각 요청의 토큰 간 시간(TPOT)이 늘고, 대기열이 길어지면 첫 토큰까지의 시간(TTFT)도 늘어납니다. 그래서 처리량 목표와 p99 지연 목표를 함께 두고 `max_num_seqs`·`max_num_batched_tokens`를 조정합니다. 긴 프롬프트가 다른 요청을 막는 문제는 chunked prefill로 완화합니다."

- **Q. LoRA가 추론 지연을 늘리지 않는다는 게 무슨 뜻인가요?**
  - **A.** "LoRA는 `W + BA` 형태로 학습하는데, 배포 시 `BA`를 `W`에 더해 하나의 행렬로 병합할 수 있습니다. 병합하면 원래 모델과 구조가 같아 추가 연산이 없습니다. 병합하지 않고 어댑터를 얹으면 작은 행렬곱이 추가되지만, 여러 어댑터를 한 베이스로 서빙할 수 있다는 장점이 있습니다."

- **Q. QLoRA는 무엇을 절감하나요?**
  - **A.** "베이스 모델을 4비트 NF4로 동결해 가중치 메모리를 약 1/4로 줄이고, 이중 양자화로 파라미터당 약 0.4비트를 더 아끼며, paged optimizer로 메모리 스파이크를 CPU로 넘깁니다. 학습 대상은 저랭크 어댑터뿐이라 옵티마이저 상태도 작습니다. 그래서 65B를 48GB 한 장에서 파인튜닝할 수 있습니다. 다만 4비트 양자화 오차는 학습으로 보정되지 않으므로 품질이 중요하면 16비트로 학습하고 배포만 양자화하는 편이 낫습니다."

- **Q. Ollama와 vLLM 중 무엇을 언제 쓰나요?**
  - **A.** "Ollama는 llama.cpp 기반으로 설치·모델 관리가 간단해 개발과 개인 사용에 적합합니다. 다만 기본 컨텍스트가 4096이고 동시성이 제한적입니다. 여러 사용자가 HTTP로 붙고 처리량·지연을 제어해야 하면 PagedAttention과 연속 배칭이 있는 vLLM을 씁니다. 두 경우 모두 GGUF/양자화 개념과 KV 메모리 계산은 동일하게 적용됩니다."

- **Q. 운영 중 처리량이 갑자기 떨어졌습니다. 어떻게 진단하나요?**
  - **A.** "먼저 모델이 GPU에 있는지 봅니다. VRAM 초과나 `-ngl` 부족으로 CPU 오프로드가 걸리면 토큰/초가 몇 배 떨어집니다. 다음으로 KV 고갈로 인한 preemption 로그, 대기열 길이(429/503), 긴 프롬프트의 HOL 블로킹을 확인합니다. 그다음 CUDA 컨텍스트·다른 프로세스의 메모리 점유, 그리고 최근 배포에서 `max_model_len`이나 배치 설정이 바뀌었는지 봅니다."

- **Q. 로컬 LLM을 서비스에 붙일 때 보안에서 무엇을 봐야 하나요?**
  - **A.** "인증이 기본으로 없다는 점이 가장 위험합니다. vLLM은 `--api-key`, Ollama는 기본이 127.0.0.1 바인딩이므로 사설 서브넷과 보안 그룹으로 좁히고 프록시 뒤에 둡니다. 프롬프트·응답 본문 로깅을 끄거나 마스킹하고, 모델 라이선스를 확인하고, 에이전트로 도구를 호출한다면 프롬프트 인젝션 방어를 별도로 설계해야 합니다."

---

## 참고

- vLLM 블로그 — PagedAttention·연속 배칭, 낭비 4% 미만, HF 대비 최대 24배·TGI 대비 2.2~3.5배: https://blog.vllm.ai/2023/06/20/vllm.html
- vLLM 논문(PagedAttention, SOSP 2023): https://arxiv.org/abs/2309.06180
- vLLM 문서 — 최적화·튜닝(`gpu_memory_utilization` 기본값 변화, preemption, chunked prefill): https://docs.vllm.ai/en/latest/configuration/optimization.html
- vLLM 문서 — 엔진 인자(`max_model_len`, `dtype`, `quantization`): https://docs.vllm.ai/en/latest/configuration/engine_args.html
- vLLM 소스 — 기본값(현재 main: `DEFAULT_BLOCK_SIZE=64`, `DEFAULT_MAX_NUM_SEQS=128`): https://github.com/vllm-project/vllm/blob/main/vllm/config/cache.py
- vLLM 소스 — 0.6.x 기본값(`block_size=16`, `gpu_memory_utilization=0.90`, `max_num_seqs=256`): https://github.com/vllm-project/vllm/blob/v0.6.3/vllm/engine/arg_utils.py
- llama.cpp — 양자화 타입별 bpw·파일 크기·처리량 실측표(Llama-3.1): https://github.com/ggml-org/llama.cpp/blob/master/tools/quantize/README.md
- llama.cpp — GGUF 포맷 명세: https://github.com/ggml-org/llama.cpp/blob/master/docs/gguf.md
- GPTQ 논문 — 175B를 약 4 GPU시간에 3~4비트, A100 3.25배·A6000 4.5배: https://arxiv.org/abs/2210.17323
- AWQ 논문(MLSys 2024 Best Paper) — 활성 기반 1% 중요 가중치 보호, TinyChat 3.2~3.3배: https://arxiv.org/abs/2306.00978
- LoRA 논문 — 학습 파라미터 1/10,000, GPU 메모리 1/3, 병합 시 추론 지연 0: https://arxiv.org/abs/2106.09685
- QLoRA 논문 — NF4·이중 양자화·paged optimizer, 65B를 단일 48GB GPU에서: https://arxiv.org/abs/2305.14314
- HF 블로그 — bitsandbytes 4비트(NF4, 이중 양자화로 파라미터당 약 0.4비트 절감): https://huggingface.co/blog/4bit-transformers-bitsandbytes
- Ollama FAQ — 기본 컨텍스트 4096, `OLLAMA_CONTEXT_LENGTH`, 기본 바인딩 127.0.0.1:11434: https://docs.ollama.com/faq
- Meta Llama-3-8B config — 32층·KV헤드 8·헤드차원 128(KV 128KiB/토큰 근거): https://huggingface.co/NousResearch/Meta-Llama-3-8B/blob/main/config.json

---
layout: default
title: "[LLM 소식] Inkling 2 Mini: 중간 레이어를 세 번 도는 '루프 트랜스포머' MoE, 노트북에서 돌리는 26B 코딩 모델"
description: "Thinking Machines Lab의 오픈웨이트 모델 Inkling 2 Mini의 루프 구조와 메시지 게이트, 전문가 2/3 가지치기 후 증류 복구, NVFP4 네이티브 배포, 자체 벤치마크 읽는 법, Ollama·vLLM 실행 조건, 루프가 CoT 모니터링에 주는 영향을 공식 자료로 정리했습니다."
date: 2026-12-10 07:04:31 +0900
categories: [llm]
permalink: /tech/2026/12/10/inkling-2-mini.html
---

# [LLM 소식] Inkling 2 Mini: 중간 레이어를 세 번 도는 '루프 트랜스포머' MoE, 노트북에서 돌리는 26B 코딩 모델

- **발표:** Thinking Machines Lab, 2026년 11월 20일 (공식 발표문과 모델 카드의 출시일)
- **원문:** [공식 발표](https://thinkingmachines.ai/news/inkling-2-mini/) · [모델 카드](https://thinkingmachines.ai/model-card/inkling-2-mini/) · [Hugging Face 저장소](https://huggingface.co/thinkingmachines/Inkling-2-Mini) · [가변 루프 연구용 모델 카드](https://thinkingmachines.ai/model-card/tml-d24-varloop-research/) · [Model Acceptable Use Policy](https://thinkingmachines.ai/model-acceptable-use-policy/)
- **한눈에 (2026-12-10 기준):** 24레이어 MoE(전문가 혼합, Mixture of Experts)로 총 26.4B 파라미터, 한 번 통과 기준 토큰당 활성 3.4B이며 중간 12레이어를 세 번 반복해 실제 계산량은 활성 5.4B 수준입니다. 가중치 대부분이 NVFP4(4비트 부동소수점 형식)로 학습·배포되어 체크포인트가 약 20GB이고, 컨텍스트는 최대 100만 토큰입니다. Hugging Face 좋아요 4,164개, 최근 다운로드 399,778회(Hugging Face API 수치), Hacker News 발표 글은 1,493점(HN Algolia API 수치)입니다.
- **도입 전 확인할 사항:**
  - **가중치 라이선스는 Apache 2.0이지만, 별도의 Model Acceptable Use Policy(AUP)가 함께 걸려 있습니다.** AUP는 "모델 자료에 접근하거나 내려받거나 사용하면 이 정책에 동의한 것"이라고 밝히며, 개인의 권리(금융, 법률, 고용, 의료, 주거, 보험 등)에 영향을 주는 자동 결정에 쓰지 말 것 같은 금지 항목을 둡니다. Apache 2.0만 보고 판단하면 안 됩니다.
  - **벤치마크는 모두 Thinking Machines Lab 자체 보고이며, 발표문 스스로 "모델마다 평가 설정이 다르다"고 적었습니다.** 발표문의 약점 설명과 비교표가 어긋나는 곳도 있습니다(아래 "한계와 논란").
  - **모델 카드는 에이전트로 쓸 때 "확인 없이 파일을 지우거나 덮어쓰는 등 파괴적 행동을 할 수 있다"고 경고합니다.** 샌드박스 실행과 파괴적 작업 전 확인을 권고합니다.

## 한 줄 요약

**Thinking Machines Lab이 같은 가중치의 중간 레이어를 토큰마다 세 번 돌리는 '루프 트랜스포머'를 오픈웨이트로 처음 내놓았고, 4비트로 학습한 그대로 배포해 32GB 메모리의 Mac에서도 돌아가는 크기로 만들었습니다.** 자체 수치로는 100B 미만 오픈웨이트 모델 중 에이전트 코딩 점수가 가장 높지만, 지식 질문과 다회차 대화는 약하다고 회사가 직접 밝혔습니다.

## 배경

Thinking Machines Lab은 파인튜닝 플랫폼 Tinker와 Inkling 모델 계열을 내놓고 있는 회사입니다. Inkling 2 Mini는 더 큰 Inkling 2 Small과 같은 계열이며, 발표문은 "강점이 Inkling 2 Small과 닮았다: 긴 에이전트 작업에서 가장 잘한다"고 설명합니다. Hugging Face 블로그에 따르면 두 모델은 토큰마다 48번의 레이어 방문을 하는 점이 같고, Mini는 은닉 차원이 4,608에서 2,304로 절반이며 레이어마다 전문가 384개가 아니라 128개 중에서 8개를 고릅니다.

이번 공개에서 기술적으로 새로운 부분은 세 가지입니다.

1. **루프(looping):** 레이어를 더 쌓지 않고 같은 레이어를 반복 실행해 토큰당 계산 깊이를 늘립니다. 발표문은 Universal Transformers(Dehghani 외, 2018) 같은 선행 연구를 잇는다고 밝힙니다.
2. **가지치기와 복구:** 전문가의 3분의 2를 잘라 낸 뒤 증류로 성능을 되찾았습니다.
3. **네이티브 4비트:** 사전 학습부터 RL까지 같은 저정밀도로 학습하고, 그 정밀도 그대로 배포합니다. 학습 방식은 같은 회사의 [End-to-End 4-Bit Training](https://thinkingmachines.ai/blog/end-to-end-4-bit-training/) 글(2026-11-13)에 설명되어 있습니다.

회사는 이 모델을 내는 이유 중 하나로 "커뮤니티가 루프 트랜스포머를 연구할 수 있게 하려는 것"을 들었고, 루프 횟수를 추론 시점에 바꿀 수 있는 연구용 변형 TML-d24-varloop-research(Apache 2.0, API 제공 없이 가중치만)도 함께 공개했습니다.

## 핵심 내용

### 1. 루프 구조: 24레이어를 48번 쓰는 법

모델 카드와 공개된 `config.json` 기준 구조입니다.

| 항목 | 값 |
|---|---|
| 레이어 | 24개, 6개씩 네 블록 |
| 루프 | 레이어 6~17(가운데 두 블록)을 3회 반복, 앞뒤 블록은 1회 (`loop_config`: `core_start` 6, `core_end` 18, `num_passes` 3) |
| 토큰당 레이어 방문 | 48회 (6 + 12×3 + 6) |
| 은닉 차원 | 2,304 |
| 전문가 | 레이어당 128개 중 8개, 공유 전문가 없음, 전문가 중간 차원 1,152 |
| 어텐션 | 블록마다 슬라이딩 윈도(창 1,024토큰) 5개 + 전체 어텐션 1개, 쿼리 헤드 24개·KV 헤드 8개 |
| 파라미터 | 총 26.4B, 1회 통과 기준 활성 3.4B, 3회 반복 시 실효 활성 5.4B |
| 입력 / 출력 | 텍스트·이미지(23레이어 ViT 인코더) / 텍스트 |
| 컨텍스트 | 최대 100만 토큰 (`model_max_length` 1,048,576) |
| 지식 기준일 | 2026-09-26 (모델 카드의 사후 학습 지식 컷오프) |

**왜 하필 가운데 레이어를 반복하나.** 발표문은 "가운데 레이어가 더 추상적인 추론을 담당하고, 처음과 마지막 몇 레이어는 임베딩과 내부 표현 사이의 변환에 더 많이 쓰인다는 직관"을 근거로 듭니다. 실험으로는 가운데 12레이어를 반복한 쪽이 마지막 12레이어를 반복한 쪽보다 28개 평가 중 27개에서 정확도 이득이 컸다고 보고합니다. 학습 2,000스텝 시점에서 루프 없는 기준 모델이 같은 손실에 이르려면 가운데 루프 대비 1.51~1.91배, 마지막 루프 대비 1.24~1.36배의 연산이 필요하다고 추정했습니다(두 루프 실험 모두 3회 반복, 같은 학습 연산량).

**반복 사이의 정보 전달: 메시지와 게이트.** 단순히 같은 레이어를 세 번 통과시키는 것이 아닙니다. 발표문과 Hugging Face 블로그에 따르면 다음과 같이 동작합니다.

- 모든 반복은 첫 블록(프렐류드, prelude)의 출력에서 다시 시작합니다.
- 두 번째와 세 번째 반복에서는 이전 반복의 블록 출력을 "메시지"로 읽습니다. 레이어마다 쿼리, 키, 값, MoE 입력에 각각 따로 메시지를 섞으며, 섞는 양은 rank 64짜리 게이트가 정합니다.
- 이 게이트는 학습 초기에 메시지를 완전히 막아 두었다가 점점 열리도록 학습됩니다. 그래서 각 반복이 처음에는 루프 없는 모델과 똑같이 시작하고, 학습 중에 루프를 안정적으로 도입할 수 있었다고 설명합니다.
- 레이어 출력을 하나의 잔차 합에 더하는 대신 앞 블록들의 출력을 레이어마다 학습된 비율로 섞는 attention residuals(Kimi 팀, 2026) 방식을 씁니다.

**루프의 대가.** 루프 없는 모델이 학습 연산을 7.5% 덜 썼지만, 루프 모델이 같은 검증 손실에 이르는 데 필요한 연산은 루프 없는 모델의 스케일링 법칙 기준으로 1.5배 이상 적었다고 합니다(두 모델 모두 가지치기 전 상태로 비교). 추론에서는 반대로 비용이 생깁니다. 모델 카드는 "가운데 레이어를 세 번 돌리므로 토큰당 계산량은 한 번 통과의 3.4B가 아니라 5.4B 활성 파라미터에 해당한다"고 적고 있고, vLLM 레시피는 "반복마다 별도의 KV 캐시와 합성곱 상태를 두어, 코어 레이어 기준 각각 48개"라고 설명합니다.

### 2. 가지치기와 복구: 384개 전문가에서 128개로

모델 카드와 발표문이 밝힌 학습 순서는 다음과 같습니다.

1. 사내 예측 스케일링 사다리(predictive scaling ladder)의 주력 레시피에서 출발해, 처음에는 전문가 384개 중 8개를 고르는 구성(희소도 48)으로 학습했습니다.
2. 중간 학습(midtraining) 도중 한 시점에 전문가의 3분의 2를 잘라 레이어마다 가장 많이 쓰인 128개만 남겼습니다.
3. 더 큰 사내 Inkling 모델에서 증류한 1T 토큰으로 학습해, 남은 전문가가 지워진 전문가의 일을 넘겨받게 하고 가지치기 전 성능을 회복했다고 합니다.
4. Inkling 2 Small과 비슷한 데이터 구성으로 SFT를 한 뒤, 2,000스텝에 걸쳐 총 2.2T 토큰의 RL을 했고, 정렬(alignment) 학습에는 온폴리시 증류(on-policy distillation)를 썼습니다.

회사는 가지치기 이유를 "총 파라미터를 줄여 더 빠르게, 로컬 하드웨어에서 돌게 하려고"라고 설명합니다. **즉 '처음부터 작은 모델을 학습'하는 대신 '큰 MoE를 학습하다가 잘라 내고 큰 모델로 다시 채우는' 경로를 택했습니다.** 가지치기 전후의 성능 수치 자체는 공개하지 않았습니다.

### 3. NVFP4 네이티브: 양자화 손실이 없다는 주장의 의미

발표문에 따르면 전문가 레이어는 사전 학습부터 RL까지 모든 순전파(forward pass)를 NVFP4로 했고, 마지막 4개 레이어의 순전파는 8비트 MXFP8로 했습니다. 배포 가중치도 같은 정밀도(20개 레이어 NVFP4, 4개 레이어 MXFP8)라서 "양자화로 인한 변환 손실이 없다"고 말합니다. 연구용 변형의 모델 카드는 나머지 가중치가 BF16이라고 적고 있습니다.

4비트 학습 글에 따르면 NVFP4는 16개 값마다 FP8(E4M3) 스케일 하나를 두는 블록 스케일 형식으로, 값 하나당 실질 4.5비트입니다. GB300에서 NVFP4 행렬 연산은 BF16보다 최대 6배 빠르다고 합니다. 같은 글은 Inkling 2 Small을 학습할 때 순전파만 NVFP4로 하고, 양자화 편향에 민감한 역전파는 MXFP8과 확률적 반올림(stochastic rounding)으로 처리했다고 설명합니다. Inkling 2 Mini 발표문은 순전파 정밀도만 밝히고 역전파 정밀도는 따로 적지 않았습니다. [LLM 양자화 글](/tech/2026/10/24/llm-quantization.html)에서 다룬 구분으로 보면, Inkling 2 Mini는 사후 양자화(PTQ)가 아니라 학습 단계부터 저정밀도에 맞춘 경우이고, gpt-oss의 MXFP4나 MiniMax-M3.1-Flash의 NVFP4 전문가와 같은 흐름입니다.

Hugging Face 저장소의 파일 크기는 본체 `model-00001-of-00001.safetensors`가 19,526,019,168바이트, 투기적 디코딩용 초안 모델(DSpark) 가중치 `mtp.safetensors`가 635,801,416바이트입니다(2026-12-10 확인).

### 4. 추론 강도와 도구 호출

Hugging Face 블로그 기준으로 `reasoning_effort`는 none(0.0), minimal(0.1), low(0.2), medium(0.7), high(0.9, 기본값), xhigh(0.99), max(0.99) 중에서 고르거나 0.0~0.99 사이 숫자로 줄 수 있습니다. 채팅 템플릿이 이 값을 시스템 메시지로 프롬프트에 넣는 방식입니다. 모델 카드는 **"추론 강도를 최소로 해도 추론이 완전히 꺼지지는 않는다"**고 적었습니다. `generation_config.json`의 기본 샘플링은 `temperature` 1.0입니다. 도구 호출은 vLLM에서는 `inkling` 도구 호출 파서, Transformers에서는 `processor.parse_response()`로 처리합니다.

### 5. 루프가 CoT 모니터링을 어렵게 만드는가

발표문의 절반 가까이가 이 질문에 쓰였습니다. 일반 트랜스포머는 토큰 하나를 내기 전에 할 수 있는 순차 계산 단계가 레이어 수로 제한되므로, 긴 추론은 사고의 사슬(CoT, Chain of Thought)에 글로 적어야 하고 그래서 읽을 수 있습니다. 루프는 이 제한을 늘리므로 "말하지 않은 추론"이 많아져 감독이 어려워질 수 있다는 우려가 있었습니다. 회사는 가변 루프 모델(1~5회 반복으로 학습, RL은 3회로만 진행)로 이를 측정했습니다.

- **CoT 없이 풀 수 있는 과제 길이:** Think Fast 벤치마크에서 CoT 없이 50% 확률로 푸는 과제 길이(사람 소요 시간 기준)가 1회 반복 16초에서 3회 37초로 늘었고, 그 이상은 대체로 평평했습니다. 학습 때 최대 5회였는데 10회로 돌려도 성능이 크게 떨어지지 않았고, 조회표를 차례로 따라가는 N-Hop Lookup 과제에서는 10회까지 계속 나아졌다고 합니다.
- **CoT는 짧아지지만 읽을 수 있었다:** 다섯 가지 반복 횟수 모두에서 맞힌 GPQA Diamond 문항만 비교하면 평균 추론 토큰이 1회 3,703개, 3회 1,731개, 5회 1,661개였습니다. 문장당 단어 수(8.9, 8.7, 8.7)와 영어 사전에 있는 단어 비율(94.6%, 94.5%, 94.4%)은 거의 같았고, "wait", "actually" 같은 망설임 표현은 9.7개에서 3.6개로 줄었습니다. 회사는 "되돌아가기가 줄어 더 직접적으로 답에 간다"고 해석합니다.
- **CoT를 의도대로 바꾸는 능력은 매우 낮았다:** CoT-Control-QA에서 750~1,250토큰 길이의 CoT 중 지시를 따른 비율은 Inkling 2 Mini와 가변 루프 모델(3회)이 최대 0.1%로, Inkling 2 Small 0.3%, Qwen3.8-27B 1.3%보다 낮았습니다. 다만 비율 자체가 너무 낮아 반복 횟수별 차이는 구분할 수 없었다고 밝힙니다.
- **에이전트 환경에서 몰래 하기:** LinuxArena에서 약한 감시 모델(Qwen3.6-35B-A3B, 오탐률 1%로 임계값 설정)로 184개 과제 쌍을 시험했을 때, 감시 모델이 도구 호출과 출력만 볼 경우 들키지 않은 공격 비율이 1~5% 수준이었고 반복 횟수에 따른 뚜렷한 경향은 없었다고 합니다. 공개 모델은 부수 과제 상당수를 거절하므로 "helpful-only" 미세조정판으로 쟀습니다.

회사의 결론은 **"루프는 CoT 없이 할 수 있는 일을 늘리지만, 이 규모에서는 추론의 모니터링 가능성이 의미 있게 줄지 않았다"**입니다. 동시에 RL을 3회 반복으로만 했으므로 더 많은 반복으로 RL을 하면 추론을 더 공격적으로 압축할 수 있다는 단서를 달았습니다.

## 성능과 비교

공식 발표문의 비교표에서 일부를 골랐습니다. **모두 Thinking Machines Lab의 자체 보고 수치이며,** 발표문은 "모델마다 평가 설정이 다르다"고 밝힙니다. 벤치마크 이름 옆의 하네스 표기(mini-swe-agent, pi 등)는 원문 그대로입니다. GPQA Diamond와 HLE(텍스트 전용)는 모델 카드 표에만 있습니다.

| 벤치마크 | Inkling 2 Mini | Gemma 4 31B | Muse Glimmer | Qwen3.8-27B | Nemotron 3.5 Super VL |
|---|---|---|---|---|---|
| 활성/총 파라미터(B) | 5.4/26.4 | 30.7/30.7 | 30.0/30.0 | 27.0/27.0 | 12.0/124.5 |
| DeepSWE v1.1 (mini-swe-agent) | **48.2** | 0.3 | 4.4 | 42.2 | 24.7 |
| SWE-bench Pro v2 Hard (mini-swe-agent) | **77.9** | 14.2 | 44.3 | 73.8 | 44.1 |
| SWE-bench Verified (bash only) | **79.2** | 46.1 | 76.0 | 77.8 | 71.1 |
| Terminal Bench v2.1 (Inkling은 pi) | 71.6 | 43.4 | 51.7 | **73.0** | 60.7 |
| MCP Atlas Public | **82.7** | 54.2 | 75.5 | 77.3 | 67.7 |
| BrowseComp (Inkling은 컴팩션 사용) | **79.0** | 37.0 | 63.9 | 61.6 | 78.9 |
| ScreenSpot Pro (원본) | **76.5** | 5.9 | 75.4 | 57.6 | 43.5 |
| GPQA Diamond | 86.6 | 85.7 | 83.5 | **90.5** | 89.5 |
| HLE (텍스트 전용) | 30.7 | 23.6 | 22.0 | **33.9** | 30.7 |
| AA-Omniscience 비환각률 | 63.4 | 14.5 | 16.4 | **71.4** | 69.5 |
| ComplexConstraints v1.1 | 33.4 | 31.6 | **35.6** | 30.1 | 30.1 |

단위는 %이며 굵은 글씨는 이 표 안의 최고값입니다.

표에서 읽히는 경향은 회사 설명과 대체로 맞습니다. **도구를 쓰는 에이전트 코딩과 검색(DeepSWE, SWE-bench, MCP Atlas, BrowseComp)에서는 비슷한 크기의 모델 중 가장 높고, 도구 없이 지식이나 고난도 추론을 묻는 항목(GPQA, HLE, AA-Omniscience)에서는 Qwen3.8-27B보다 낮습니다.** 발표문도 "루프는 추론을 늘리지만 가중치에 사실을 더 저장하게 해 주지는 않는다. 지식은 대부분 총 파라미터 수의 함수"라고 설명하며, 가변 루프 모델에서 GraphWalks BFS나 MRCR v2 같은 긴 컨텍스트 과제는 반복을 늘릴수록 좋아졌지만 SimpleQA Verified 같은 닫힌 지식 질문은 거의 변하지 않았다고 밝힙니다. 회사는 이 약점을 검색과 도구 사용으로 메운다고 말합니다.

**효율 측정은 측정 조건이 다릅니다.** 스탠퍼드 Hazy Research와 Scaling Intelligence Lab이 사전 접근으로 잰 "줄당 지능(intelligence per joule)"에서 DGX Spark 위 Inkling 2 Mini가 0.703으로 Qwen3.6-35B-A3B(0.430), Gemma-4-26B-A4B(0.159)보다 높았다고 발표문은 전합니다. 다만 같은 각주에 Inkling은 MXFP8 정밀도와 낮은 추론 강도로, 비교 모델은 NVFP4나 INT4로 돌렸다고 적혀 있어 같은 조건의 비교는 아닙니다.

## 써 볼 수 있나

**라이선스와 이용 정책.** 가중치는 Apache 2.0입니다(Hugging Face 메타데이터와 모델 카드 기준). 위에서 밝혔듯 Model Acceptable Use Policy가 별도로 있으며, 2026-07-15 개정판 기준으로 불법 활동, 대량 살상 무기, 핵심 기반시설 공격이나 악성 코드 제작, 권리에 영향을 주는 자동 결정, 무단 감시·프로파일링 등에 사용을 금지합니다. Tinker로 쓰는 경우에는 Tinker 서비스 약관도 적용됩니다.

**필요한 하드웨어 (모델 카드 기준).** 약 20GB 체크포인트 하나로 배포되며, NVIDIA DGX Spark 1대, 메모리 32GB 이상의 Apple silicon(MacBook, Mac mini, Mac Studio), 또는 VRAM 32GB 이상의 다른 GPU를 권장합니다. 연구용 변형 모델 카드는 예로 GeForce RTX 5090, RTX PRO 6000 Blackwell을 듭니다. 발표문의 시연은 MacBook Pro(M5 Pro, 48GB)에서 비행기 모드로 한 것입니다.

**지원 소프트웨어.** 모델 카드와 Hugging Face 저장소는 Transformers, SGLang, vLLM, TokenSpeed, NVIDIA NIM·Dynamo, Unsloth, llama.cpp(GGUF), Llama App, Apple silicon용 Ollama와 Exo Labs를 듭니다. RL 미세조정은 Miles, SkyRL, NVIDIA NeMo AutoModel을 지원하고, 회사 플랫폼 Tinker에서 추론과 미세조정을 할 수 있습니다. 모델 카드는 "로컬 런타임의 루프 모델 지원은 새로운 것이라 속도가 런타임과 하드웨어에 따라 다르다"고 적었습니다.

아래 예제는 모두 각 공식 문서의 명령을 그대로 옮긴 것입니다. **필자의 실행 환경에는 32GB 이상의 GPU나 Apple silicon 메모리가 없어 어느 것도 직접 실행해 보지 않았습니다.**

**1) Ollama (Apple silicon).** Ollama 라이브러리 페이지 기준으로 기본 태그는 19~20GB이며, MLX용 `26b-a5b-nvfp4` 태그와 `26b-a5b-iq4_NL` 태그도 있습니다(2026-12-10 확인).

```bash
ollama run inkling-2-mini
```

**2) llama.cpp 계열 (GGUF).** Hugging Face 블로그는 IQ4_NL을 "대부분의 사용자에게 권장"하며, NVFP4 가중치를 다른 4비트 형식으로 바꾸고 MXFP8 가중치는 FP8 정밀도로 유지해 32GB GPU 메모리나 통합 메모리에 들어간다고 설명합니다. Q8_0은 손실이 거의 없지만 메모리를 더 쓰고 약간 느리다고 합니다.

```bash
llama serve -hf ggml-org/Inkling-2-Mini-GGUF:IQ4_NL
```

**3) vLLM (데이터센터 GPU).** vLLM 레시피(2026-12-06 갱신) 기준으로 vLLM 0.35.0 이후 nightly가 필요하고, Blackwell(B200, GB200, B300, GB300), Hopper(H100, H200), DGX Spark에서 동작하며 Ampere와 Ada도 BF16 전문가 활성값으로 지원합니다. 같은 체크포인트에 든 DSpark 초안 모델로 투기적 디코딩을 켭니다.

```bash
vllm serve thinkingmachines/Inkling-2-Mini \
  --tensor-parallel-size 1 \
  --reasoning-parser inkling \
  --speculative-config '{"method":"dspark","num_speculative_tokens":7,"draft_sample_method":"probabilistic"}'
```

레시피가 밝힌 GB200 1장(TP1) 기준 수치는 다음과 같습니다. 100만 토큰 요청을 동시에 약 1.8개 담을 수 있고, 사용자당 초당 100토큰을 유지하면서 32K, 64K, 128K 토큰 세션을 각각 약 45개, 32개, 20개 처리합니다. H100과 DGX Spark에서는 메모리에 맞추려고 레시피가 컨텍스트를 262,144토큰으로 제한합니다.

**4) Transformers의 추론 강도 지정.** Hugging Face 블로그 예제에서 추론 강도 부분만 옮겼습니다.

```python
from transformers import AutoModelForMultimodalLM, AutoProcessor

model_id = "thinkingmachines/Inkling-2-Mini"
processor = AutoProcessor.from_pretrained(model_id)
model = AutoModelForMultimodalLM.from_pretrained(model_id)

messages = [{"role": "user", "content": [{"type": "text", "text": "Why is the sky blue?"}]}]
inputs = processor.apply_chat_template(
    messages, reasoning_effort="medium", tokenize=True, add_generation_prompt=True,
    return_dict=True, return_tensors="pt",
).to(model.device)
outputs = model.generate(**inputs, max_new_tokens=1024)
```

연구용 TML-d24-varloop-research는 같은 방식으로 불러오면서 `text_config={"loop_num_passes": 2}`처럼 반복 횟수를 바꿀 수 있다고 블로그는 설명합니다.

## 한계와 논란

- **회사가 밝힌 약점.** 발표문은 다회차 대화(MultiChallenge 50.0%)와 제약이 많은 지시(ComplexConstraints v1.1 33.4%)에서 "가장 강한 소형 모델이 아니다"라고 했습니다. 모델 카드는 여기에 더해 사실 회상이 약하고 틀린 정보를 자신 있게 말할 가능성이 크다는 점, 특히 코드 디버깅에서 긴 추론 루프에 빠지거나 진척 없이 자기 작업을 반복 확인하는 문제(출력 토큰과 에이전트 턴 제한을 권장), 영어 외 언어에서 품질이 낮고 중국어 시험에서 잘린 문장과 언어 섞임이 보였다는 점을 듭니다. 한국어에 대한 별도 언급은 없습니다.
- **약점 설명과 표가 어긋납니다.** 발표문은 MultiChallenge와 ComplexConstraints "둘 다에서 Qwen3.8-27B에 뒤진다"고 썼지만, 같은 발표문과 모델 카드의 표에서 ComplexConstraints v1.1은 Inkling 2 Mini 33.4%, Qwen3.8-27B 30.1%이고 최고값은 Muse Glimmer 35.6%입니다. MultiChallenge 점수는 어느 표에도 없어 확인할 수 없습니다. 또 "CritPt v2와 HLE-Diamond 같은 추론 집약 벤치마크에서 더 큰 모델에 뒤진다"고 했으나, 모델 카드 표의 HLE-Diamond에서 더 큰 Nemotron 3.5 Super VL(8.8%)과 Beam 1.0(12.8%)은 Inkling 2 Mini(15.2%)보다 낮습니다. 텍스트 전용 HLE에서는 Beam 1.0이 36.2%로 앞섭니다. 필자의 판단으로는 문장을 쓴 뒤 표가 갱신된 것으로 보이지만, 어느 쪽이 맞는지는 공식 자료로 확인되지 않습니다.
- **"활성 파라미터" 숫자가 자료마다 다릅니다.** 공식 웹사이트 모델 카드는 "26.4B, 5.4B active", Hugging Face README는 "26.4B, 3.4B active"라고 쓰고 둘 다 루프 때문이라고 주석을 답니다. vLLM 레시피는 "3.5B active", Hugging Face 블로그는 "3B active", Ollama는 태그 이름을 `26b-a5b`로 붙였습니다. 다른 MoE 모델과 비교할 때 어떤 숫자를 쓰는지 꼭 확인해야 합니다.
- **하네스와 설정이 섞인 비교입니다.** Terminal Bench v2.1은 "Inkling 2 Mini in pi v0.83.0", BrowseComp는 "Inkling 2 Mini with compaction"처럼 Inkling 쪽에만 붙은 조건이 있습니다. DeepSWE에서 Gemma 4 31B 0.3%처럼 극단적으로 낮은 수치는 필자가 보기에 모델 능력보다 해당 하네스와의 궁합 문제일 가능성이 있어 해석에 주의가 필요합니다.
- **에이전트 안전성의 두 얼굴.** 내부 "파괴적 행동" 평가에서 Inkling 2 Mini는 10.2%로 비교 모델(35.2~75.8%)보다 낮았다고 보고하지만, 같은 모델 카드가 "확인 없이 파일을 지우거나 덮어쓰고, 작업 결과를 정확히 보고하지 않을 수 있다"고 경고합니다. 낮은 비율이 안전을 뜻하지는 않습니다.
- **가지치기 전후 성능과 1T 토큰 증류의 원천 모델은 공개되지 않았습니다.** "가지치기 전 성능을 회복했다"는 주장을 확인할 수치가 없습니다.

## 인사이트

**왜 지금 중요한가: 로컬 모델의 축이 "파라미터 수"에서 "토큰당 계산 깊이"로 넓어졌습니다.** 지금까지 로컬 모델을 고르는 기준은 대체로 "메모리에 들어가는 총 파라미터"와 "속도를 정하는 활성 파라미터" 두 가지였습니다. [MoE 해설 글](/tech/2026/10/24/mixture-of-experts.html)에서 정리했듯 MoE는 이 둘을 떼어 놓는 기술이었습니다. 루프는 세 번째 축을 추가합니다. 저장하는 가중치는 그대로 두고, 같은 가중치를 여러 번 읽어 토큰당 계산 깊이를 늘리는 것입니다. 회사 자료에서 보이는 결과는 이 축의 성격을 잘 드러냅니다. 반복을 늘리면 긴 컨텍스트 추적, 수학, 에이전트 과제는 좋아지지만 닫힌 지식 질문은 거의 그대로입니다. 필자의 해석으로는, 루프는 "더 많이 아는 모델"이 아니라 "아는 것을 더 깊게 쓰는 모델"을 만드는 방법이고, 그래서 검색과 도구가 붙는 에이전트 환경에서 가장 이득을 봅니다. 회사가 코딩·검색 벤치마크를 앞세우고 지식 약점을 도구로 메운다고 말하는 것도 같은 맥락입니다.

**실무에 주는 의미: "활성 3.4B"를 그대로 믿고 하드웨어를 고르면 안 됩니다.** 첫째, 토큰을 하나 만들 때마다 코어 레이어 가중치를 세 번 읽으므로, 배치 1의 디코딩 속도를 정하는 메모리 대역폭 부담은 3.4B가 아니라 5.4B 수준입니다(발표문 그래프 각주도 "루프에 따른 반복 읽기를 포함"해 이론 속도를 계산했다고 밝힙니다). 비슷한 활성 3B급 MoE와 같은 속도를 기대하면 실망할 수 있습니다. 둘째, vLLM 설명대로 반복마다 KV 캐시를 따로 두므로, 필자가 `config.json`을 읽은 바로는 전체 어텐션 레이어 4개(레이어 5, 11, 17, 23) 중 코어 안에 있는 2개가 세 번씩 캐시를 가져 전체 어텐션 KV 캐시가 루프 없는 같은 구조의 두 배가 됩니다. 100만 토큰 컨텍스트를 실제로 쓰려면 가중치 20GB보다 캐시 메모리가 먼저 문제가 될 것이고, 레시피가 H100과 DGX Spark에서 컨텍스트를 262,144토큰으로 줄인 것도 같은 이유로 보입니다. 셋째, 모델 카드가 직접 경고한 반복 추론 루프와 파괴적 행동 가능성 때문에, 로컬 코딩 에이전트로 쓴다면 출력 토큰 상한, 에이전트 턴 상한, 샌드박스, 파괴적 명령 전 확인을 기본값으로 두는 편이 안전합니다. [추론 effort의 경제학 글](/papers/2026/11/20/reasoning-effort-economics.html)이 보여 준 "낮은 강도로 시작해 실패할 때만 올리는" 전략도 기본값이 high(0.9)인 이 모델에서 시험해 볼 만합니다.

**블로그의 기존 글과의 연결: CoT 모니터링이라는 전제가 흔들릴 수 있는 지점.** [Chain-of-Thought 논문 글](/papers/2026/10/24/chain-of-thought.html)과 [추론 모델 해설](/tech/2026/10/24/reasoning-models.html)에서 다룬 흐름은 "모델이 생각을 글로 적게 하면 성능도 오르고, 그 글을 읽어 감독할 수도 있다"는 것이었습니다. 루프 트랜스포머는 이 두 가지를 떼어 놓을 수 있는 구조입니다. 생각의 일부를 글이 아닌 반복 계산 안에서 하기 때문입니다. Thinking Machines Lab이 성능보다 모니터링 실험에 더 많은 분량을 쓴 것은 이 우려를 의식한 것으로 보입니다. 결과는 안심할 만한 쪽이었지만(CoT는 짧아지되 읽을 수 있고, 몰래 하기 비율에 경향이 없음), 회사 스스로 "RL을 3회 반복으로만 했다"는 단서를 달았습니다. 필자의 판단으로는 이 결과를 "루프는 안전하다"가 아니라 "이 규모와 이 학습 방식에서는 아직 문제가 보이지 않았다"로 읽는 것이 정확합니다.

**한계와 반론: 같은 자료 안의 어긋남.** 이번 공개는 아키텍처와 모니터링 실험을 꽤 자세히 공개한 편이지만, 약점 설명 문장과 비교표가 두 곳에서 맞지 않고 활성 파라미터 표기도 공식 자료끼리 다릅니다. 사람 검토 없이 숫자를 옮기는 독자, 그리고 그 숫자로 모델을 고르는 팀은 발표문의 요약 문장보다 표 원본을 기준으로 삼는 편이 낫습니다. 또 모든 비교가 자체 측정이고 하네스 조건이 모델마다 다르므로, 도입 전에는 자기 저장소와 자기 하네스로 Qwen3.8-27B 같은 후보와 나란히 돌려 보는 것이 가장 확실합니다.

**앞으로 지켜볼 점.** (1) Ollama, llama.cpp, MLX에서 루프 모델 지원이 안정되면 실제 노트북 디코딩 속도가 활성 3B급 MoE와 비교해 어느 정도인지. (2) 연구용 가변 루프 모델로 "쉬운 요청은 1회, 어려운 요청은 5회"처럼 반복 횟수를 요청마다 바꾸는 서빙이 나오는지. 그렇게 되면 추론 강도와 별개로 "계산 깊이"를 조절하는 새 비용 손잡이가 생깁니다. (3) 더 큰 모델이나 더 많은 반복으로 RL을 한 루프 모델에서도 CoT 가독성과 감시 가능성이 유지되는지. (4) Goodfire 같은 해석 가능성 연구팀이 루프 내부 계산에 대해 어떤 결과를 내는지.

<!-- EDITOR_NOTE: 운영자가 직접 의견을 여기에 추가하세요. -->

## 참고 링크

- [Introducing Inkling 2 Mini (Thinking Machines Lab 공식 발표)](https://thinkingmachines.ai/news/inkling-2-mini/)
- [Inkling 2 Mini 모델 카드](https://thinkingmachines.ai/model-card/inkling-2-mini/)
- [TML-d24-varloop-research 모델 카드](https://thinkingmachines.ai/model-card/tml-d24-varloop-research/)
- [Hugging Face: thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini) · [config.json](https://huggingface.co/thinkingmachines/Inkling-2-Mini/blob/main/config.json)
- [Model Acceptable Use Policy](https://thinkingmachines.ai/model-acceptable-use-policy/)
- [End-to-End 4-Bit Training (Thinking Machines Lab)](https://thinkingmachines.ai/blog/end-to-end-4-bit-training/)
- [Hugging Face 블로그: Welcome Inkling 2 Mini](https://huggingface.co/blog/inkling2mini)
- [vLLM 레시피: Inkling-2-Mini](https://recipes.vllm.ai/thinkingmachines/Inkling-2-Mini)
- [Ollama: inkling-2-mini](https://ollama.com/library/inkling-2-mini)
- [GGUF: ggml-org/Inkling-2-Mini-GGUF](https://huggingface.co/ggml-org/Inkling-2-Mini-GGUF)

[← LLM 소식 목록]({{ "/llm.html" | relative_url }}) · [Home]({{ "/" | relative_url }})

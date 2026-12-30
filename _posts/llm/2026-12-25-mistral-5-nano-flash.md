---
layout: default
title: "[LLM 소식] Mistral 5 Nano·Flash: GPU 한 장짜리 95B와 422B MoE, 대기업은 내부 사용도 계약이 필요한 오픈웨이트"
description: "NVIDIA와 공동 사전학습한 Mistral 5 Nano(95B)와 Flash(422B)의 하이브리드 구조, 가격, vLLM 배포 요건, 제3자 벤치마크를 정리하고, Large 4 때보다 좁아진 수정 MIT 라이선스 조항을 원문으로 비교했습니다."
date: 2026-12-25 07:05:38 +0900
categories: [llm]
permalink: /tech/2026/12/25/mistral-5-nano-flash.html
---

# [LLM 소식] Mistral 5 Nano·Flash: GPU 한 장짜리 95B와 422B MoE, 대기업은 내부 사용도 계약이 필요한 오픈웨이트

- **발표:** Mistral AI, 2026년 12월 17일 (프리뷰)
- **원문:** [공식 발표](https://mistral.ai/news/mistral-5/) · [Flash 모델 카드](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview) · [Nano 모델 카드](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) · [라이선스 원문](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview/blob/main/LICENSE.md) · [vLLM 포크](https://github.com/mistral/Mistral5-NemoChonk-Preview)
- **한눈에 (2026-12-25 기준):** Nano는 총 95.2B에 활성 6.7B, Flash는 총 422.1B에 활성 24.1B인 MoE(전문가 혼합, Mixture of Experts) 모델입니다. 둘 다 컨텍스트 100만 토큰, 텍스트·이미지 입력입니다. API 가격은 100만 토큰당 Nano가 입력 $0.105, 출력 $0.30, Flash가 입력 $0.21, 출력 $0.60입니다.
- **도입 전 확인할 사항:**
  - **OSI 승인 오픈소스 라이선스가 아닙니다.** 계열사를 합친 매출이 연속 12개월 동안 10억 달러를 넘는 조직과 MaaS(Model as a Service, 모델을 API 등으로 제공하는 사업) 사업자는 **용도와 관계없이** 사용 전에 별도 상업 계약을 맺어야 합니다. 임시 내부 평가는 예외입니다.
  - **Mistral API로 쓰면 데이터 조건도 봐야 합니다.** 두 모델은 Public Preview(공개 프리뷰) 단계이고, [수명 주기 문서](https://docs.mistral.ai/inference/model-lifecycle)는 이 단계의 모델이 데이터 수집 거부(opt-out)와 ZDR(Zero Data Retention, 데이터 무보관)을 지원하지 않으며 예고 없이 바뀔 수 있다고 적습니다.
  - **직접 서빙하려면 Mistral이 관리하는 vLLM 포크가 권장 경로입니다.** 저장소 스스로 "참조 구현"이라고 밝힙니다.

## 한 줄 요약

**Mistral이 NVIDIA와 함께 사전학습한 두 오픈웨이트 모델을 공개했고, 작은 쪽인 Nano는 4비트 가중치 약 58GiB로 GPU 한 장에 올라갑니다.** 발표 시점 제3자 지수에서 둘 다 오픈웨이트 상위 5위 안에 들었지만 코딩 에이전트 점수의 개선은 작고, 라이선스 조건은 직전 모델 Mistral Large 4보다 까다로워졌습니다.

## 배경

이 블로그의 [Mistral Large 4 글](/tech/2026/10/24/mistral-large-4.html)은 1조 파라미터 모델의 API 프리뷰를 다뤘고, 당시 라이선스는 미정이었습니다. 이후 Mistral은 가중치를 공개하면서 "Mistral Ecosystem Open-Weight License"라는 수정 MIT 라이선스를 붙였고, API 가격도 입력 $0.70, 출력 $2.10으로 내렸습니다([가중치 공개 발표](https://mistral.ai/news/mistral-large-4-oss/)).

Mistral 5는 발표문 기준으로 Large 4 이후 10주 만에 나온 다음 세대입니다. 방향은 반대입니다. 규모를 더 키우는 대신 Flash는 Large 4의 절반 이하, Nano는 10분의 1 이하로 줄였습니다. 별명은 "NemoChonk"이며, Mistral과 NVIDIA Nemotron 팀이 사전학습을 함께 하고 사후 학습은 Mistral이 맡았다고 설명합니다. 이 협업의 틀이 여러 회사가 참여하는 Nemotron Coalition입니다.

| 항목 | Large 4 | Mistral 5 Flash | Mistral 5 Nano |
|---|---|---|---|
| 총 파라미터 | 약 1T | 422.1B | 95.2B |
| 활성 파라미터 | 약 52B | 24.1B | 6.7B |
| 전문가 선택 | 128개 중 4개 | 512개 중 10개 | 512개 중 10개 |
| 컨텍스트 | 1M | 1M | 1M |
| 입력/캐시/출력 가격 ($/M) | 0.70 / 0.07 / 2.10 | 0.21 / 0.025 / 0.60 | 0.105 / 0.0125 / 0.30 |

출처: 각 Hugging Face 모델 카드와 [Mistral API 가격표](https://docs.mistral.ai/inference/pricing)(2026-12-25 확인).

## 핵심 내용

### 1. 구조: 대부분의 층에서 일반 어텐션을 뺐다

모델 카드는 구조를 "GDP 선형 어텐션 하이브리드"라고 부릅니다. 선형 어텐션(linear attention)은 지난 토큰 전부를 다시 비교하는 대신 고정 크기의 상태를 갱신하는 방식이라, 문맥이 길어져도 토큰당 계산량이 거의 늘지 않습니다. 대신 오래된 정보를 정확히 찾아내는 힘이 약할 수 있어 일반 어텐션을 일부 섞습니다. GDP가 무엇의 약자인지는 읽은 자료에 나오지 않습니다.

공개된 [params.json](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview/blob/main/params.json)의 `hybrid_layer_pattern`을 직접 세어 보면 비율이 드러납니다.

| 층 기호 | Flash | Nano | 해석(필자) |
|---|---|---|---|
| `M` | 40 | 32 | GDP 선형 어텐션 층 |
| `*` | 12 | 8 | 희소 MQA 층 |
| `E` | 36 | 28 | MoE 층 |
| `-` | 4 | 4 | 일반 피드포워드 층 |
| 합계 | 92 | 72 | 모델 카드의 "sublayers" 수와 일치 |

기호의 뜻은 문서에 설명이 없어 설정값과 vLLM 저장소 설명을 맞춰 본 필자의 해석입니다. 이 해석대로라면 **토큰을 섞는 층 가운데 어텐션은 Flash가 52개 중 12개, Nano가 40개 중 8개뿐입니다.** 남은 어텐션도 모든 토큰을 보지 않습니다. 키·값 헤드를 하나만 두는 MQA(Multi-Query Attention)에 희소 선택을 더했고, 설정에는 `topk: 2048`이 있습니다.

### 2. 4비트로 배포되는 가중치

두 모델은 전문가(expert) 가중치를 MXFP4, 즉 블록 단위로 배율을 공유하는 4비트 부동소수점으로 담아 배포됩니다. 나머지 몸통은 Nano가 MXFP8, Flash가 BF16입니다(vLLM 포크 설명 기준). 덕분에 체크포인트는 Nano 약 58GiB, Flash 약 241GiB입니다. 사용자가 따로 양자화할 필요가 없고, 서버가 형식을 자동으로 인식합니다. 제작사가 저정밀도 형식을 기본으로 내놓는 흐름은 [LLM 양자화 글](/tech/2026/10/24/llm-quantization.html)에서 다뤘습니다.

체크포인트에는 MTP(Multi-Token Prediction, 다음 토큰 여러 개를 미리 예측하는 보조 모듈)도 들어 있어, 별도 초안 모델 없이 토큰 3개짜리 추측 디코딩을 켤 수 있습니다.

### 3. 추론 강도는 세 단계, 기본값은 경로마다 다르다

`reasoning_effort`는 low, high, max 세 가지입니다. 모델 카드는 기본값을 high로 적지만, vLLM 포크 README는 **값을 생략하면 low로 동작한다**고 적습니다. 아래에 인용한 Artificial Analysis 점수는 max 기준입니다. 자체 서빙에서 값을 빼먹으면 기대한 것과 다른 모델을 평가하게 되므로 요청마다 명시하는 편이 안전합니다.

### 4. 사이버 방어를 앞세운 포지셔닝

발표문은 "닫힌 API는 공급자가 가격을 바꾸거나 접근을 막을 수 있다"며, 방어자가 자기 인프라에서 돌릴 수 있는 모델이라는 점을 강조합니다. Artificial Analysis Cyber Index에서 Flash 65, Nano 64로 Kimi K3.1 Pro(64)와 비슷하거나 약간 높습니다. 이 지수는 취약점 찾기와 패치, 스캐너 결과 분류, 메모리 안전성 버그 재현과 수정을 평균한 값입니다.

악성 요청 거절도 강화했다고 합니다. 자체 측정한 거절률은 CyberSecEval 4에서 Flash 82.3%, Nano 81.8%, StrongREJECT 사이버 부분에서 98.4%와 97.7%입니다. 비교한 오픈웨이트 모델보다 높지만, CyberSecEval 4 수치는 뒤집어 보면 요청의 18% 정도를 거절하지 않았다는 뜻이기도 합니다. 외부 레드팀은 아직 진행 중이고 결과는 나오지 않았습니다. 침투 테스트 같은 공격형 업무는 본인 확인(KYC)을 거치는 별도 프로그램으로 지원한다고 합니다.

## 성능과 비교

### 제3자 측정: Artificial Analysis

아래는 모델 카드에 실린 Artificial Analysis(이하 AA) 수치입니다. Mistral 5와 DeepSeek은 max 강도입니다.

| 평가 | Flash | Nano | DeepSeek V4.1 Flash 1214 | Amazon Ergo |
|---|---|---|---|---|
| 활성 파라미터 | 24.1B | 6.7B | 8B(입력) / 16B(출력) | 55B |
| Intelligence Index v5.0.2 | 40.4 | 35.6 | 40.6 | 38.0 |
| AA-Briefcase v1.1 (지식 업무) | 58.7 | 54.6 | 56.8 | 56.5 |
| GDP.pdf (문서 추론) | 27 | 23.6 | 22.8 | 16.2 |
| Terminal-Bench 4.1 | 44.4 | 32.8 | 53.0 | 49.0 |
| FrontierCode 2.0-AA | 24.9 | 28.2 | 28.4 | 28.8 |
| CritPt v2 Hard (물리) | 53.5 | 40.0 | 42.0 | 38.0 |
| Omniscience 정확도 | 36.7 | 19.7 | 38.8 | 34.0 |
| Omniscience 비환각률 | 54.9 | 82.4 | 35.8 | 77.4 |

표에서 읽을 점은 세 가지입니다.

- **강점은 문서·지식 업무와 물리 추론이고, 터미널과 코딩은 약합니다.** Flash는 Terminal-Bench 4.1에서 DeepSeek보다 8.6점, Ergo보다 4.6점 낮습니다. 발표문은 "미국산 오픈웨이트 모델을 모두 확실히 앞선다"고 하지만, 이는 종합 지수 이야기이고 코딩 계열 항목에서는 미국 모델인 Ergo가 앞섭니다.
- **Nano는 아는 것이 적지만 덜 지어냅니다.** 지식 정확도는 19.7로 낮고 비환각률은 82.4로 높습니다. 필자의 판단으로는 사실 질문을 그냥 던지기보다 검색 결과나 문서를 함께 주는 용도에 맞습니다.
- **작은 모델이 큰 모델을 이기는 항목이 있습니다.** FrontierCode에서 Nano가 Flash보다 높습니다. 다만 발표문 그래프는 Flash를 26.7로, 모델 카드는 24.9로 적어 두 공식 자료의 값이 다릅니다. 이 정도 차이로 우열을 말하기는 어렵습니다.

코딩 에이전트로 묶어 잰 [AA의 분석](https://artificialanalysis.ai/articles/mistral-5-flash-and-nano)은 이 부분을 "소폭의 개선(modest gains)"이라고 표현합니다. Coding Agent Index에서 Flash는 43점으로 Large 4(41점)보다 2점 높고, DeepSeek V4.1 Flash 1214(49점)에는 6점 뒤집니다. Nano는 31점으로 Claude Haiku 5.5(30점)와 비슷합니다. 대신 비용이 내려갔습니다.

| 모델 | Coding Agent Index | 작업당 비용 |
|---|---|---|
| Flash (max) | 43 | $0.67 |
| Large 4 (high) | 41 | $1.34 |
| Nano (max) | 31 | $0.35 |
| Claude Haiku 5.5 (max) | 30 | $2.25 |

출처: Artificial Analysis, 2026-12-17. Flash는 Large 4보다 작업당 토큰을 약 1.8배(1,740만 대 940만) 쓰고도 비용이 절반입니다.

**지수 버전도 확인해야 합니다.** 발표 때의 40.4와 35.6은 v5.0.2 점수입니다. 2026-12-25에 확인한 AA 모델 페이지는 구성이 바뀐 v5.1.1을 쓰며, Flash 37점에 작업당 $0.97, Nano 34점에 작업당 $0.57로 표시합니다. 모델이 나빠진 것이 아니라 자가 바뀐 것이므로, 서로 다른 시점의 점수를 나란히 놓으면 안 됩니다.

### Mistral 자체 측정과 의뢰 평가

- **사내 PR 과제:** 학습에서 제외한 사내 저장소의 병합된 PR 200건을 과제로 만들었더니, 해결률이 Large 4의 60%에서 Flash 77%로 올랐다고 합니다. 과제가 비공개라 재현할 수 없습니다.
- **사내 다중 턴 업무 301건:** Flash 72.1%, Nano 66.7%, Large 4 27.6%입니다. 같은 그래프에서 Claude Opus 5.5는 75.5%, GPT-6.1 Sol은 82.9%입니다.
- **Surge AI 블라인드 코딩 평가:** Flash가 Kimi K3.1 Pro를 상대로 68%, DeepSeek V4.1 Flash 1214를 상대로 64% 이겼습니다. 본문 문장은 여기까지만 말하지만, 함께 실린 그래프에는 **Claude Opus 5.5 상대로는 28%**라는 결과도 있습니다.

사내 PR 과제의 17%p 상승과 AA 코딩 지수의 2점 상승은 폭이 크게 다릅니다. 과제와 하네스, 채점이 모두 다르므로 어느 한쪽이 틀렸다고 할 수는 없지만, 자기 저장소에서 어느 쪽에 가까울지는 직접 재 봐야 합니다.

## 써 볼 수 있나

**API (2026-12-25 기준).** Mistral API에서 `mistral-5-flash`, `mistral-5-nano`로 호출하고, 최대 출력은 256K 토큰입니다. OpenRouter와 Mistral Vibe 유료 요금제에서도 쓸 수 있습니다.

**필요한 하드웨어.**

| 모델 | 체크포인트 | Blackwell | Hopper |
|---|---|---|---|
| Nano | 약 58GiB | B200·B300 등 1장 | H100 또는 H200 1장 |
| Flash | 약 241GiB | 최소 2장, 권장 4장 | H200 4장 또는 H100 8장 |

출처: vLLM 포크 README.

"GPU 한 장"과 "100만 토큰"은 따로 읽어야 합니다. README는 GB300 한 장에서 100만 토큰을 꽉 채운 Nano 요청 약 27개분의 KV 캐시를 담을 수 있다고 하면서, 80GB인 H100에서는 동시 처리량을 위해 `--max-model-len`을 낮추라고 권합니다. H100에 58GiB 가중치를 올리면 남는 메모리가 많지 않기 때문입니다.

아래는 README의 설치와 Nano 실행 명령입니다(미리 빌드된 바이너리 사용). 모델 경로는 Hugging Face 모델 카드의 이름을 썼습니다. 필자는 해당 GPU가 없어 **직접 실행하지 않았습니다.**

```bash
git clone https://github.com/mistral/Mistral5-NemoChonk-Preview.git
cd Mistral5-NemoChonk-Preview
pip install 'setuptools>=78.1.1,<81.0.0' 'setuptools-rust>=1.9.0,<1.14'
VLLM_USE_PRECOMPILED=1 \
VLLM_PRECOMPILED_WHEEL_COMMIT=5443de9e975463966b139b7d0432f074b3f0cfc2 \
  pip install -e '.[runai]' --no-build-isolation

vllm serve mistralai/NemoChonk-Nano-95B-A7B-Preview \
  --tokenizer-mode mistral \
  --config-format mistral \
  --load-format mistral \
  --speculative-config '{"method": "mtp", "num_speculative_tokens": 3}' \
  --reasoning-parser mistral \
  --tool-call-parser mistral \
  --enable-auto-tool-choice \
  --max-model-len 1048576
```

권장 샘플링은 `temperature=1.0`, `top_p=1.0`, `min_p=0.005`입니다. README는 `top_p`를 0.95처럼 낮추면 생성이 끝나지 않을 가능성이 커진다고 경고합니다. `min_p`는 서버 기본값이 아니어서 요청마다 넣어야 합니다.

## 라이선스: Large 4보다 까다로워진 조건

발표문은 조건을 "이 모델로 큰돈을 버는 경우(모델 호스팅 업체나 대기업)가 아니면 무료"라고 요약합니다. 원문은 이보다 넓습니다. 제2조의 핵심 부분은 다음과 같습니다.

> If (i) the Licensee or any of its affiliates operates a Model as a Service business, or (ii) the aggregate revenue of the Licensee and its affiliates exceeds 1 billion US dollars (...) in total over any consecutive 12 months, then the Licensee must enter into a separate commercial license with Mistral before using the Model or its derivative works for any purpose.

기준은 모델로 번 돈이 아니라 **회사와 계열사의 전체 매출**이고, 범위는 상업적 목적이 아니라 **모든 목적**입니다. [Large 4 라이선스](https://huggingface.co/mistralai/Mistral-Large-4-1T-A52B/blob/main/LICENSE)와 비교하면 변화가 분명합니다.

| 항목 | Large 4 | Mistral 5 |
|---|---|---|
| 계약 대상 | MaaS 사업자(계열사 포함) | MaaS 사업자, 또는 계열사 합산 매출 10억 달러 초과 |
| 계약 없이는 | 상업적 목적 사용 불가 | 모든 목적 사용 불가 |
| 내부 사용 예외 | 제3자에게 제공하지 않는 모든 사용 | 임시로, 시험·평가·벤치마크만 할 때 |
| 공식 제품 예외 | 있음 | 있음 |

MaaS의 정의는 두 라이선스가 같습니다. 제3자가 입력, 파라미터, 학습 데이터를 의미 있게 통제할 수 있게 추론이나 사후 학습 접근을 주는 것입니다. 특정 기능 안에 모델을 넣은 최종 사용자 제품과, 남이 호스팅하는 모델로 요청을 중계하기만 하는 것은 빠집니다. 따라서 매출 기준에 걸리지 않는 회사가 자기 서비스에 모델을 내장하는 것은 별도 계약 없이 가능한 것으로 읽힙니다. 저작권 고지와 허가 문구는 포함해야 합니다.

이 절은 필자가 원문을 읽은 해석이며 법률 자문이 아닙니다.

## 한계와 논란

- **프리뷰입니다.** 정식 출시가 보장되지 않고 폐기 예고 기간은 1개월입니다. 내려받은 가중치는 이 영향을 받지 않지만, API 동작은 예고 없이 바뀔 수 있습니다.
- **기술 보고서를 찾지 못했습니다.** 모델 카드는 2단계 70/30 데이터 커리큘럼, Muon 옵티마이저 같은 항목만 짧게 적고, 학습 토큰 수나 데이터 구성은 밝히지 않습니다.
- **서빙 경로가 좁습니다.** 포크 README에 따르면 텐서 병렬만 검증됐고, 전문가 병렬이나 데이터 병렬은 아직입니다. Hopper GPU용 최적화도 진행 중입니다.
- **언어별 성능 자료가 없습니다.** 한국어는 지원 언어 목록에 있지만, 읽은 자료에 한국어 평가 수치는 없습니다.

## 인사이트

**블로그의 기존 글과의 연결: 오픈웨이트 라이선스가 '누가 파느냐'에서 '누가 쓰느냐'로 옮겨 갑니다.** [Kimi K3.1 Pro](/tech/2026/11/24/kimi-k3-1-pro.html)의 별도 계약 조항은 연 매출 2,000만 달러를 넘는 MaaS 사업자를 겨냥하고, 제3자에게 제공하지 않는 내부 사용은 예외로 둡니다. Mistral Large 4도 내부 사용을 풀어 뒀습니다. Mistral 5는 그 예외를 임시 평가로 줄이고 매출 기준을 더해, 모델을 되팔지 않는 일반 대기업까지 유료 고객 후보로 만들었습니다. [Meta Muse Spark Open](/tech/2026/10/24/meta-muse-spark-open.html)까지 놓고 보면, "MIT 기반"이나 "오픈웨이트"라는 표현만으로는 쓸 수 있는지조차 판단할 수 없게 됐습니다.

**실무에 주는 의미: 국내 기업은 매출 기준부터 확인해야 합니다.** 조항이 계열사 매출을 합산하므로, 그룹에 속한 회사는 자기 매출이 작아도 걸릴 수 있습니다. 라이선스에 affiliate의 정의가 없다는 점도 법무 검토 대상입니다. 흥미로운 것은 발표문이 내세운 고객, 즉 데이터를 밖에 내보낼 수 없어 자체 서버가 필요한 큰 조직이 바로 이 조건에 걸리기 쉽다는 점입니다. 상황별로 나누면 이렇습니다.

- **매출 기준 미만, 자체 서빙:** 가장 자유롭습니다. Nano를 GPU 한 장에 올려 문서 처리나 대량 분류부터 시험해 볼 만합니다.
- **매출 기준 초과:** 짧은 내부 평가까지는 가능하지만 상시 운영으로 넘어가기 전에 계약이 필요합니다. 파일럿이 슬그머니 운영이 되는 경우를 막도록 평가 종료일을 정해 두는 것이 좋습니다.
- **Mistral API 사용:** 공식 제품 경유라 라이선스 조건은 피하지만, 프리뷰 동안은 ZDR과 데이터 수집 거부가 없습니다. 민감한 데이터는 넣지 않는 편이 안전합니다.

**한계와 반론: "작고 싸다"는 토큰 단가가 아니라 작업당 비용으로 봐야 합니다.** Flash의 출력 단가는 Large 4의 30%가 안 되지만, AA의 코딩 작업당 비용은 절반입니다. 토큰을 1.8배 쓰기 때문입니다. 게다가 AA는 Muse Ember 1.1이 더 높은 점수(41)를 Nano의 약 6분의 1 비용($0.08)에 낸다고 적었습니다. API로만 쓸 팀에게 Nano는 가장 싼 선택이 아닙니다. Nano의 진짜 가치는 가중치를 가질 수 있다는 데 있고, 그 가치가 앞의 라이선스 조건에 묶여 있습니다. 하네스에 따라 같은 모델의 비용이 크게 달라진다는 [HarnessTax](/papers/2026/12/11/harnesstax.html)의 결과까지 고려하면, 자기 하네스에서 작업당 비용을 재는 것이 먼저입니다.

**앞으로 지켜볼 점.** (1) 정식 출시 때 라이선스의 매출 조항과 내부 사용 예외가 유지되는지. (2) 구현이 본가 vLLM과 다른 추론 엔진에 들어가는지. 포크에 의존하는 동안은 보안 패치와 업그레이드를 따라가는 부담이 있습니다. (3) 진행 중이라는 외부 레드팀 결과가 공개되는지. (4) 정식판에서 Terminal-Bench 같은 코딩 에이전트 점수가 DeepSeek과의 격차를 줄이는지.

<!-- EDITOR_NOTE: 운영자가 직접 의견을 여기에 추가하세요. -->

## 참고 링크

- [Mistral 5. Nano and Flash (Mistral AI, 2026-12-17)](https://mistral.ai/news/mistral-5/)
- [Mistral 5 Flash Preview 모델 카드 (Hugging Face)](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview)
- [Mistral 5 Nano Preview 모델 카드 (Hugging Face)](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview)
- [Mistral 5 Ecosystem Open-Weight License 원문](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview/blob/main/LICENSE.md)
- [Mistral Large 4 라이선스 원문](https://huggingface.co/mistralai/Mistral-Large-4-1T-A52B/blob/main/LICENSE)
- [Mistral5-NemoChonk-Preview (vLLM 포크)](https://github.com/mistral/Mistral5-NemoChonk-Preview)
- Mistral Docs: [Flash](https://docs.mistral.ai/models/mistral-5-flash) · [Nano](https://docs.mistral.ai/models/mistral-5-nano) · [가격](https://docs.mistral.ai/inference/pricing) · [모델 수명 주기](https://docs.mistral.ai/inference/model-lifecycle)
- Artificial Analysis: [Mistral 5 분석 글 (2026-12-17)](https://artificialanalysis.ai/articles/mistral-5-flash-and-nano) · [Flash 모델 페이지](https://artificialanalysis.ai/models/mistral-5-0-flash) · [Nano 모델 페이지](https://artificialanalysis.ai/models/mistral-5-0-nano)

[← LLM 소식 목록]({{ "/llm.html" | relative_url }}) · [Home]({{ "/" | relative_url }})

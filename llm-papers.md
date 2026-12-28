---
layout: default
title: LLM 기초 논문 10편 학습 경로
description: "트랜스포머부터 스케일링, RLHF, LoRA, RAG, 에이전트, 코딩 평가까지 LLM의 바탕이 된 논문 10편을 읽는 순서와 이유를 함께 정리했습니다."
permalink: /llm-papers.html
---

# LLM 기초 논문 10편 학습 경로

지금 쓰는 LLM과 에이전트의 바탕이 된 논문 10편을, 발표 순서가 아니라 **이해하기 쉬운 순서**로 묶었습니다. 각 항목은 이 블로그의 한국어 해설로 연결되고, 해설마다 원문 링크가 있습니다.

## 1단계. 모델의 뼈대와 크기

1. [Attention Is All You Need](/papers/2026/10/24/transformer.html) (2017): RNN 없이 어텐션만으로 만든 트랜스포머입니다. 뒤에 나오는 논문 대부분이 이 구조를 전제로 하므로 가장 먼저 읽습니다.
2. [Chinchilla](/papers/2026/10/24/chinchilla.html) (2022): 연산 예산이 같다면 모델 크기와 학습 데이터를 어떻게 나눌지 다룹니다. "모델은 클수록 좋다"는 생각을 바로잡아 줍니다.

## 2단계. 프롬프트로 추론 끌어내기

{:start="3"}
3. [Chain-of-Thought](/papers/2026/10/24/chain-of-thought.html) (2022): 예시에 풀이 과정을 넣으면 큰 모델의 추론 성능이 오른다는 논문입니다. 추론 모델을 이해하는 출발점입니다.

## 3단계. 사람의 의도에 맞추고 내 데이터로 조정하기

{:start="4"}
4. [InstructGPT](/papers/2026/10/24/instructgpt.html) (2022): 지도 미세조정, 보상 모델, PPO로 이어지는 RLHF 3단계를 정리한 논문입니다.
5. [DPO](/papers/2026/10/24/dpo.html) (2023): 보상 모델과 강화학습 없이 선호 데이터로 바로 정렬합니다. InstructGPT를 먼저 읽어야 무엇을 줄였는지 보입니다.
6. [LoRA](/papers/2026/10/24/lora.html) (2021): 원래 가중치는 얼리고 작은 행렬 두 개만 학습해 미세조정 비용을 크게 낮춥니다.

## 4단계. 바깥 지식과 도구 연결하기

{:start="7"}
7. [RAG](/papers/2026/10/24/rag.html) (2020): 검색기와 생성기를 함께 학습한 원 논문입니다. 오늘날 실무 RAG와 무엇이 다른지에 주목해 읽습니다.
8. [ReAct](/papers/2026/10/24/react.html) (2022): 생각, 행동, 관찰을 반복하는 에이전트 루프의 원형입니다.
9. [Toolformer](/papers/2026/10/24/toolformer.html) (2023): 모델이 도구 사용법을 스스로 만든 데이터로 배웁니다. 프롬프트로 도구를 쓰게 하는 ReAct와 비교하며 읽습니다.

## 5단계. 실력 재기

{:start="10"}
10. [SWE-bench](/papers/2026/10/24/swe-bench.html) (2023): 실제 GitHub 이슈로 코딩 실력을 평가합니다. 점수를 어떻게 읽고 어디까지 믿을지도 다룹니다.

## 시간이 없다면

- **LLM 앱을 만든다면:** 1 → 3 → 7 → 8
- **모델을 미세조정한다면:** 1 → 4 → 5 → 6
- **코딩 에이전트에 관심이 있다면:** 3 → 8 → 9 → 10

## 다음에 읽을 글

- [추론 모델](/tech/2026/10/24/reasoning-models.html): Chain-of-Thought 이후의 흐름
- [컨텍스트 엔지니어링](/tech/2026/10/24/context-engineering.html)과 [함수 호출](/tech/2026/10/24/function-calling.html): RAG와 ReAct를 실무로 옮길 때
- [LLM 양자화](/tech/2026/10/24/llm-quantization.html): 미세조정한 모델을 가볍게 돌릴 때
- [LLM 평가](/tech/2026/10/24/llm-evals.html): SWE-bench 다음 단계

[← 논문 소개 목록]({{ "/papers.html" | relative_url }}) · [Home]({{ "/" | relative_url }})

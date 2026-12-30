---
layout: default
title: Home
---

# 안녕하세요 👋

**Luckisstar**의 GitHub Pages에 오신 것을 환영합니다.

## 카테고리

- [🤖 LLM 소식]({{ "/llm.html" | relative_url }}) ({{ site.categories.llm | size }})
- [🙋 AI 에이전트 소식]({{ "/agents.html" | relative_url }}) ({{ site.categories.agents | size }})
- [📄 논문 소개]({{ "/papers.html" | relative_url }}) ({{ site.categories.papers | size }})
- [🛠 기술 소개]({{ "/tech.html" | relative_url }}) ({{ site.categories.tech | size }})
- [📦 오픈소스 소개]({{ "/opensource.html" | relative_url }}) ({{ site.categories.opensource | size }})
- [블로그 소개]({{ "/about.html" | relative_url }})

## 처음 오셨다면

- [🧭 LLM 기초 논문 10편 학습 경로]({{ "/llm-papers.html" | relative_url }}): 트랜스포머부터 코딩 평가까지, 읽는 순서와 이유

## 최근 글

{% include post-list.html posts=site.posts limit=10 show_category=true %}

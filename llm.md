---
layout: default
title: LLM 소식
description: "Gemini, Claude, ChatGPT 등 LLM의 새 모델과 앱·에이전트 제품의 새 기능을 공식 발표 기준으로 정리한 글 모음입니다. 달라진 점, 쓸 수 있는 요금제와 지역, 제한을 다룹니다."
permalink: /llm.html
---

# LLM 소식

{% if site.categories.llm %}
{% include post-list.html posts=site.categories.llm limit=1000 %}
{% else %}
아직 글이 없습니다.
{% endif %}

[← Home]({{ "/" | relative_url }})

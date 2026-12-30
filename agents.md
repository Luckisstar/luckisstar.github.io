---
layout: default
title: AI 에이전트 소식
description: "피클, 뮤즈, ChatGPT 닷츠, Claude Duet, Skydive처럼 일을 대신해 주는 소비자용 AI 에이전트의 새 서비스와 트렌드를 정리한 글 모음입니다. 한국에서 되는 일, 요금, 권한과 안전을 다룹니다."
permalink: /agents.html
---

# AI 에이전트 소식

{% if site.categories.agents %}
{% include post-list.html posts=site.categories.agents limit=1000 %}
{% else %}
아직 글이 없습니다.
{% endif %}

[← Home]({{ "/" | relative_url }})

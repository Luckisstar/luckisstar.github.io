---
layout: default
title: 이 블로그의 글은 이렇게 만들어집니다
description: "AI가 주제를 모으고 1차 출처를 조사해 글을 쓰는 과정, 자동 검증이 확인하는 것과 확인하지 못하는 것, 운영자의 역할을 공개합니다."
permalink: /how-we-write.html
---

# 이 블로그의 글은 이렇게 만들어집니다

**이 블로그의 글은 AI(Anthropic의 Claude)가 조사하고 작성합니다.** 운영자는 주제의 방향과 편집 기준을 정하고 결과를 관리합니다. 글을 읽고 판단하실 때 참고하실 수 있도록 과정을 그대로 공개합니다.

## 제작 과정

1. **주제 수집:** AI가 논문, 공식 발표, 오픈소스 저장소에서 후보를 찾아 [주제 목록](https://github.com/Luckisstar/luckisstar.github.io/blob/main/editorial/backlog.yml)에 올립니다. 운영자는 원하지 않는 주제를 뺄 수 있습니다. LLM의 새 모델과 기능, 소비자용 AI 에이전트 소식은 글을 쓰는 날마다 공식 발표를 확인해 먼저 다룹니다.
2. **자료 조사:** 논문 원문, 공식 문서, 릴리스 노트, 저장소 정보 같은 1차 출처를 읽습니다. 핵심 원문을 읽을 수 없으면 그 주제는 쓰지 않는 것이 규칙입니다.
3. **작성:** [공개된 편집 기준](https://github.com/Luckisstar/luckisstar.github.io/blob/main/CLAUDE.md)에 맞춰 요약, 한계, 해석을 씁니다.
4. **점검:** AI가 수치, 날짜, 링크를 출처와 다시 대조하고, 검증 스크립트가 글의 형식을 검사합니다.
5. **게시:** 형식 검사를 통과하면 자동으로 게시됩니다.

## 알아 두실 점

- **모든 글을 사람이 게시 전에 검토하지는 않습니다.** 자동 검사는 형식을 확인할 뿐, 내용이 사실인지는 판단하지 못합니다.
- AI는 출처를 잘못 읽거나 맥락을 놓칠 수 있습니다. 도입이나 구매처럼 중요한 결정 전에는 글에 달린 원문 링크를 확인해 주세요.
- "인사이트" 섹션의 해석도 AI가 쓴 것입니다. 운영자가 직접 쓴 의견은 **편집자 한마디** 상자로 구분해 표시합니다.
- 예제 코드를 실행해 보지 않았다면 글 안에 밝히는 것이 기준입니다.

## 틀린 내용을 찾으셨다면

[GitHub 이슈](https://github.com/Luckisstar/luckisstar.github.io/issues)로 글 주소와 틀린 부분을 알려 주세요. 모든 수정은 [저장소의 변경 이력](https://github.com/Luckisstar/luckisstar.github.io/commits/main)에 남습니다.

[← 블로그 소개]({{ "/about.html" | relative_url }}) · [Home]({{ "/" | relative_url }})

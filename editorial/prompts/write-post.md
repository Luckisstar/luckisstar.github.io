# 글 작성 절차 (매일 자동 실행, 기본 주 3건)

목표: 새 LLM·에이전트 소식 또는 `editorial/backlog.yml`의 승인된 주제 하나를 골라, 1차 자료를 조사하고, `CLAUDE.md` 기준에 맞는 깊이 있는 한국어 글을 써서 PR로 올린다.
PR의 검증(GitHub Actions)이 통과하면 `auto-merge.yml` 워크플로가 자동으로 병합해 게시한다. 사람 검토가 없으므로 사실성 규칙을 더 엄격히 지킨다. **에이전트는 main에 직접 푸시하거나 PR을 직접 병합하지 않는다**(병합은 워크플로가 한다).

## 0. 준비

1. `CLAUDE.md` 전체를 읽는다. 문체, 사실성 규칙, 인사이트 기준이 이 작업의 품질 기준이다.
2. 같은 카테고리의 기존 글 하나를 끝까지 읽고 깊이와 형식을 맞춘다. 예: 오픈소스는 `_posts/opensource/*-d2.md`, 논문은 `_posts/papers/*-livemace.md`, 기술은 `_posts/tech/*-prompt-caching.md`, LLM 소식은 `_posts/llm/*-claude-opus-5-6-sonnet-5-6.md`(깊이만 참고하고 섹션은 `editorial/templates/llm.md`를 따른다), AI 에이전트 소식은 `_posts/agents/`의 최신 글(섹션은 `editorial/templates/agents.md`)
3. 현재 시각(한국 시간): `TZ=Asia/Seoul date '+%Y-%m-%d %H:%M:%S +0900'` → 글의 date와 파일 이름 날짜로 쓴다.

## 1. 주제 고르기

**먼저 오늘 쓸 차례인지 확인한다.** 루틴은 매일 실행되지만 원칙은 주 3건(화·목·토)이고, 밀린 후보가 있는 동안만 매일 쓴다. 한 번 실행에 글은 1건만 쓴다.

```sh
TZ=Asia/Seoul date +%u                                   # 2=화, 4=목, 6=토
grep -c '^    status: approved' editorial/backlog.yml    # 대기 항목 수
```

- 화·목·토요일: 대기 항목이 있으면 쓴다.
- 그 밖의 요일: 대기 항목이 **3개를 넘을 때만** 쓴다. 3개 이하면(일주일 수집분) 아무것도 바꾸지 않고, 알림도 보내지 않고 종료한다.

### 1-1. LLM 소식과 AI 에이전트 소식을 먼저 확인한다

글을 쓰는 날이면 대기열보다 소식을 먼저 본다. 이번 주(월~일, 한국 시간) 날짜의 `_posts/llm/`과 `_posts/agents/` 글 수를 더해 상한에 닿았으면 이 단계를 건너뛰고, 1-2에서도 두 카테고리를 제외한다. **상한은 대기 항목이 3개를 넘어 매일 쓰는 동안 3편, 화·목·토에만 쓰는 동안 2편이다.**

1. `expires`가 지난 `approved` 항목은 `status: rejected`, `note: 기한 지남`으로 바꾼다(글 PR에 포함).
2. 최근 14일 안의 발표를 확인한다. curl이 막히면 WebFetch로 읽는다. 아래 제품 이름은 예시이므로 새로 나온 서비스도 웹 검색으로 찾는다.
   - **LLM 소식(`llm`)**: 새 모델, 가격, 앱과 API 기능. Gemini, Claude, ChatGPT를 먼저 보고 다른 회사의 주요 모델 출시도 찾는다.
     - Claude: https://www.anthropic.com/news , https://claude.com/changelog , https://claude.com/changelog?surface=desktop , https://platform.claude.com/docs/en/release-notes/overview
     - ChatGPT와 OpenAI API: https://openai.com/products/release-notes/
     - Gemini: https://gemini.google/release-notes/ , https://blog.google/innovation-and-ai/models-and-research/gemini-models/ , https://ai.google.dev/gemini-api/docs/changelog (오래된 저장본이 나올 수 있으니 마지막 항목의 날짜를 확인)
   - **AI 에이전트 소식(`agents`)**: 일반 사용자가 일을 맡기는 서비스(피클, ChatGPT 닷츠, Claude Duet, OpenAI Skydive, Gemini 에이전트, Meta 뮤즈, 네이버 버드 등)와 그 트렌드.
     - 위 공식 출처에 더해 https://about.fb.com/ko/news/ , https://blog.google/intl/ko-kr/ , https://www.navercorp.com/media/pressReleases , 각 서비스의 공식 사이트와 앱스토어 설명을 본다.
     - "소비자용 AI 에이전트", "AI 비서 출시" 같은 검색으로 국내외 새 서비스를 찾는다. 기사는 발견용이고, 글은 회사의 공식 자료로 쓴다.
3. 아래 중 하나에 해당하는 소식만 후보로 삼는다. 이미 글이나 대기열에 있는 소식(`rejected` 포함)은 제외한다.
   - 새 모델이나 새 에이전트 서비스가 나왔다.
   - 정식 출시, 한국 출시, 지역이나 요금제 확대가 있었다.
   - 가격, 한도, 호환성이 바뀌어 사용자가 설정이나 코드를 고쳐야 한다.
   - 전에는 못 하던 일을 할 수 있게 됐다.
   - 서비스 차단, 제휴, 규제처럼 에이전트로 할 수 있는 일의 범위가 달라졌다.
   - 관리자용 API의 작은 변경, 투자 소식, 루머는 쓰지 않는다. 한 편으로 쓰기에 작은 앱 기능은 같은 제품끼리 묶는다.
4. **트렌드 글은 한 달에 한 편** 쓴다. 그달에 게시한 `agents-trend-YYYY-MM` 글이 없고 25일이 지났으면 후보에 넣는다. 여러 서비스에서 함께 나타난 변화를 공식 자료 3개 이상으로 뒷받침한다.
5. 새로 찾은 후보와 대기열의 `expires`가 있는 `llm`, `agents` 항목 가운데 하나를 고른다. `priority: high`를 먼저, 같으면 이번 주에 글이 적은 쪽 카테고리를, 그다음 한국 독자가 지금 쓸 수 있고 영향이 큰 소식을 고른다.
6. 새로 찾은 소식을 골랐으면 `editorial/backlog.yml` 끝에 항목을 추가한다(`proposed_at`은 오늘, `expires`는 발표일 + 14일). 글을 완성하면 다른 글처럼 `published`로 바꾼다. 공식 자료를 읽지 못한 소식은 고르지 않는다.

고를 소식이 없으면 1-2로 간다.

### 1-2. 대기열에서 고른다

`editorial/backlog.yml`에서 `status: approved` 항목 중 하나를 고른다.

1. 이미 작업 중인 주제는 제외한다: 원격 브랜치 `post/<id>`가 있거나(`git ls-remote --heads origin "post/*"`), 열린 PR이 있는 id
2. `priority: high`를 먼저 고른다.
3. 그다음 최근 14일간 게시된 글이 가장 적은 카테고리의 항목을 고른다(카테고리 균형).
4. 같으면 `proposed_at`이 가장 오래된 항목.

승인된 항목이 없으면 아무것도 바꾸지 않고 종료한다.

## 2. 자료 조사 (1차 출처만)

backlog 항목의 sources에서 시작해 공식 자료를 최대한 깊이 읽는다. 읽은 출처 URL과 확인한 사실을 메모해 둔다(PR 본문에 사용).

- **오픈소스**: README 전체, 공식 문서의 시작하기·개념·설정·FAQ, 최근 릴리스 노트(`gh release list`, `gh api repos/OWNER/REPO/releases/latest`), 저장소 메타데이터(`gh api repos/OWNER/REPO` → 스타 수, 라이선스, 언어, archived 여부, 마지막 push), LICENSE 파일 원문, 최근 커밋 활동, 이슈 트래커의 반복 문제. 가능하면 저장소를 얕게 clone해 디렉터리 구조와 핵심 코드를 확인한다.
- **논문**: arXiv 초록과 본문(HTML 버전 https://arxiv.org/html/<id> 또는 PDF)을 끝까지 읽는다. 표와 그림의 수치를 정확히 옮긴다. 코드 저장소가 있으면 README 확인.
- **LLM 소식**: 공식 발표문, 릴리스 노트, 모델 문서, 가격 문서, 도움말. 요금제별·지역별 제공 범위(한국 포함)와 정식·베타·프리뷰 여부를 반드시 확인하고, 확인하지 못했으면 그렇게 적는다. 성능 수치는 누가 측정했는지 구분한다.
- **AI 에이전트 소식**: 공식 발표, 도움말, 앱스토어 설명, 개인정보·보안 안내. 한국에서 되는 일, 요금과 무료 한도, 연결하는 계정과 권한, 승인 없이 실행되는 경우를 확인한다. 이용자 수는 조사 기관과 기준일을 적는다.
- **기술**: 공식 발표문, 기술 보고서, 모델 카드, 가격/문서 페이지. 성능 수치는 누가 측정했는지 구분한다.

조사 중 다음을 발견하면 반드시 글 앞부분에 표시한다: 유지보수 중단/보관, 비오픈소스 라이선스, 보안 사고, 유료 전환, 큰 호환성 변경.

**접속 제한 대응:** 실행 환경의 네트워크 정책 때문에 일부 사이트(arXiv, Hugging Face 등)가 `curl`과 WebFetch 모두에서 막힐 수 있다. 먼저 `curl -sIL -o /dev/null -w '%{http_code}' URL`과 WebFetch로 1차 출처 접속을 확인한다. 핵심 1차 출처(논문 본문, README, 공식 발표)를 직접 읽을 수 없으면 **2차 자료로 대신 쓰지 않는다.** 그 항목은 그대로 두고(status 변경 없음) 다음 후보로 넘어가며, 마지막 응답과 (다른 주제로 PR을 열 경우) PR 본문에 “접속 불가로 건너뜀: <id>, <막힌 URL>”을 적는다. 모든 후보가 막히면 PR 없이 그 사실만 보고하고 끝낸다.

조사 결과 주제가 부적절하면(1차 자료 부족, 이미 사라진 프로젝트, 과장된 화제 등) 해당 항목을 `status: rejected`와 `note: 이유`로 바꾸고 다음 후보로 넘어간다(같은 PR에 포함).

## 3. 작성

1. `editorial/templates/<category>.md`를 복사해 `_posts/<category>/YYYY-MM-DD-<id>.md`를 만든다.
2. 템플릿의 모든 섹션을 채운다. 안내 문구와 자리표시자는 모두 지운다.
3. 분량 기준: 기존 같은 카테고리 글과 비슷한 깊이. 오픈소스는 실전 예제 3~5개와 비교표, 논문은 주요 결과 3~5개, 기술은 핵심 포인트 4개 이상. LLM 소식은 모델 글이면 성능 비교와 옮길 때 고칠 것을 포함해 깊게, 기능 글이면 써 보는 법과 제한을 중심으로 짧게 쓴다.
4. **인사이트** 섹션은 요약의 반복이 아니라 독자가 다른 곳에서 얻기 어려운 해석이어야 한다. `CLAUDE.md`의 인사이트 기준 중 2가지 이상을 구체적으로 다룬다. 블로그에 관련 글이 있으면 `{{ "/경로.html" | relative_url }}` 형식이 아닌 일반 상대 경로 링크(예: `[D2 소개](/opensource/2026/10/20/d2.html)`)로 연결한다.
5. `CLAUDE.md`의 "소개 영상" 기준에 맞는 공식 영상이 있으면 1개 넣는다. LLM 소식과 AI 에이전트 소식은 반드시 찾아보고, 공식 채널인지 확인하지 못하면 넣지 않는다. YouTube는 WebFetch가 자주 제한되므로 한 번에 한 페이지씩 읽는다. 영상을 넣지 못한 이유는 PR 본문에 적는다.
6. 인사이트 섹션 끝에 `<!-- EDITOR_NOTE: ... -->` 주석을 남긴다.
7. 코드 예제는 공식 문서 기반으로 쓰고, 실행 가능한 환경이면 실제로 실행해 본다. 실행하지 못한 예제가 있으면 글 안에 밝힌다.
8. 본문에 `{{`나 `{%`가 들어가면 `{% raw %}`로 감싼다.
9. LLM 소식이나 AI 에이전트 소식이 기존 글에서 다룬 모델이나 기능의 후속이면, 기존 글의 메타 정보 맨 위에 `- **후속 글:** [새 글 제목](/<category>/YYYY/MM/DD/<id>.html)` 줄을 추가한다(같은 PR에 포함).
10. `editorial/backlog.yml`의 해당 항목을 `status: published`로 바꾸고 `post: _posts/<category>/YYYY-MM-DD-<id>.md`를 추가한다.

## 4. 검증

1. `python3 scripts/validate_posts.py _posts/<category>/YYYY-MM-DD-<id>.md` → 오류 0개가 될 때까지 고친다. WARN도 가능하면 해결한다.
2. 글의 모든 외부 링크를 확인한다: `curl -sIL -o /dev/null -w '%{http_code}' URL` (200이 아니면 고치거나 제거). 네트워크 정책으로 curl이 막히는 사이트(openai.com, blog.google 등)는 WebFetch로 열리는지 확인한다.
3. 사실 대조: 글에 나온 모든 수치, 날짜, 버전, 라이선스, 명령어를 조사 메모와 다시 대조한다. 출처를 찾을 수 없는 문장은 삭제하거나 “확인되지 않음”으로 표시한다.
4. 마지막으로 처음부터 끝까지 다시 읽으며 어색한 번역투, 반복, 과장 표현을 고친다.

## 5. PR 열기

- 브랜치: `post/<id>`
- 커밋 메시지: `Add post: <영문 요약>`
- PR 제목: `[글] <title에서 접두어를 뺀 부분>`
- PR 본문(한국어):
  1. **요약**: 글이 다루는 내용 3줄
  2. **주요 출처**: 실제로 읽은 1차 출처 목록
  3. **검증 결과**: validate_posts.py 결과, 링크 확인 결과, 실행해 본 예제와 실행하지 못한 예제
  4. **검토해 주세요**: 사실 확인이 애매했던 부분, 판단이 들어간 문장, 독자 판단에 중요한 경고(라이선스, 유지보수 등)
  5. **에디터 코멘트**: “이 PR은 검증 통과 후 자동 병합됩니다. 의견이 있으면 게시 후 인사이트 섹션 끝 EDITOR_NOTE 주석 자리에 추가해 주세요.”
- PR은 직접 병합하지 않는다. 검증이 통과하면 워크플로가 자동 병합한다. 검증이 실패하면 고쳐서 다시 푸시한다.

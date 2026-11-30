---
layout: default
title: "[오픈소스 소개] AWS Emulator: AWS가 직접 내놓은 로컬 AWS API 에뮬레이터"
description: "AWS Emulator의 서비스별 Rust 크레이트 구조, 충실도 점수를 직접 집계한 결과, 리눅스·Docker·임베디드·에이전트 스킬 설치법, 기본 켜진 텔레메트리와 PR을 받지 않는 운영 방식, LocalStack과의 차이를 정리했습니다."
date: 2026-12-01 07:00:00 +0900
categories: [opensource]
---

# [오픈소스 소개] AWS Emulator: AWS가 직접 내놓은 로컬 AWS API 에뮬레이터

- **저장소:** [aws/aws-emulator](https://github.com/aws/aws-emulator) · [AWS Emulator 사용 설명서](https://docs.aws.amazon.com/emulator/latest/userguide/what-is-service.html) · [충실도 테스트 저장소(aws-emulator-evaluation-suite)](https://github.com/aws/aws-emulator-evaluation-suite)
- **라이선스:** CC0 1.0 Universal(퍼블릭 도메인 기증). 단, `vendor/` 디렉터리의 프레임워크 코드는 **Apache License 2.0**입니다(README와 `vendor/README.md` 기준).
- **언어:** Rust (Cargo 워크스페이스, 서비스마다 크레이트 하나)
- **현황 (2026-12-01 기준):** GitHub 스타 약 1.03만 개, 포크 526개, 열린 이슈 639개. 최신 릴리스 v1.0.918(2026년 11월 30일, UTC). GitHub 릴리스 페이지에는 2026년 11월 7일의 v1.0.250부터 137개의 릴리스가 올라와 있습니다.

> **⚠️ 도입 전에 알아 둘 점**
> - **텔레메트리(사용 데이터 수집)가 기본으로 켜져 있습니다.** 요청·응답 내용, 코드, 자격 증명, 개인 정보는 보내지 않는다고 밝히지만, 운영체제, SDK 종류, 호출한 API 작업별 횟수와 결과, 사용 중인 AI 코딩 도구 등이 AWS로 전송되고 최대 90일 보관됩니다. `--telemetry off`나 `EMULATOR_TELEMETRY=off`로 끌 수 있습니다.
> - **풀 리퀘스트(PR)를 받지 않습니다.** README와 CONTRIBUTING.md는 "AI 에이전트가 에뮬레이터를 AWS에 맞춰 최신 상태로 유지한다"며 문제 제보는 이슈로만 받는다고 밝힙니다.
> - **보안 수정은 최신 릴리스에만 나옵니다.** 공식 문서는 보안 수정이 같은 메이저 버전 안에서도 호환성을 깨는 변경일 수 있다고 적고 있습니다.
> - **보안 테스트용이 아닙니다.** IAM 정책, 리소스 기반 정책(버킷 정책 등), KMS 키 정책을 AWS와 같은 방식으로 평가하지 않습니다. 에뮬레이터가 실행하는 함수 코드는 격리되지 않고 내 사용자 권한으로 실행됩니다.
> - **필자는 예제를 직접 실행하지 못했습니다.** 이 글을 쓴 환경에서 패키지 설치가 허용되지 않아, 아래 설치·실행 예제는 공식 문서의 명령을 옮긴 것입니다. 예외로 "예제 4"의 충실도 집계 스크립트는 실제 릴리스 파일로 실행해 결과를 확인했습니다.

## 한 줄 요약

**AWS Emulator는 AWS가 직접 만든, 내 컴퓨터나 CI(지속적 통합) 안에서 AWS API 엔드포인트를 흉내 내는 로컬 에뮬레이터입니다.** AWS 계정 없이 AWS CLI와 SDK의 요청을 받아 리소스를 메모리에 만들고, 잘못된 요청에는 AWS와 같은 오류를 돌려주는 것을 목표로 합니다. 리눅스 패키지, Docker, Rust 테스트 안에 넣는 임베디드 모드, AI 코딩 에이전트용 스킬의 네 가지 방식으로 쓸 수 있고, 서비스마다 얼마나 AWS와 똑같이 동작하는지를 "충실도(fidelity) 점수"로 릴리스마다 공개합니다.

## 어떤 문제를 푸나

AWS를 쓰는 코드를 테스트하는 방법은 크게 셋이었습니다. 실제 개발 계정에 리소스를 만들었다 지우거나, moto 같은 모킹(가짜 응답) 라이브러리를 쓰거나, LocalStack 같은 서드파티 에뮬레이터를 띄우는 방식입니다. 실제 계정은 느리고 비용과 권한 관리가 따르며, 서드파티 도구는 "AWS와 얼마나 똑같은가"를 사용자가 직접 확인해야 했습니다.

AWS Emulator가 내세우는 해결책은 두 가지입니다.

1. **AWS가 공개한 API 모델에서 출발합니다.** 공식 문서에 따르면 에뮬레이터는 [AWS API models 저장소](https://github.com/aws/api-models-aws)에 API 모델이 있는 서비스를 지원 대상으로 삼고, 저장소 안의 각 서비스 크레이트는 Smithy(AWS가 쓰는 API 정의 언어) 모델 JSON에서 요청·응답 형식을 생성합니다.
2. **AWS와 같은지를 테스트로 측정해 공개합니다.** 실제 AWS(us-west-2, 전역 서비스는 us-east-1)에서 검증한 "충실도 테스트"를 별도 저장소에 공개하고, 릴리스마다 서비스별 통과 수를 첨부합니다.

공식 문서가 예로 드는 상황은 이렇습니다. DynamoDB 테이블 이름은 3자 이상이어야 하는데, `ab`라는 이름으로 `create-table`을 호출하면 에뮬레이터가 AWS와 같은 `ValidationException`과 같은 메시지를 돌려줍니다. 로컬 테스트가 통과했는데 실제 배포에서 입력 검증 오류가 나는 일을 줄이려는 것입니다.

## 핵심 개념

| 개념 | 설명 |
|---|---|
| 엔드포인트 | 기본값 `https://127.0.0.1:9297`. 모든 서비스를 HTTPS 포트 하나로 받습니다. 인증서는 실행할 때마다 새로 만드는 자체 서명 인증서입니다. |
| 실행별 자격 증명 | 시작할 때마다 새 액세스 키를 만들어 `~/.aws/emulator/<포트>/emulator_credentials`에 씁니다. 기본적으로 이 키로 SigV4(AWS 요청 서명 방식) 서명된 요청만 받습니다. |
| 단일 계정·단일 리전 | 계정 ID는 `000000000000` 하나이고, 리소스를 리전·계정별로 분리하지 않습니다. 여러 리전을 테스트하려면 리전마다 에뮬레이터를 따로 띄워야 합니다. |
| 메모리 상태 | 리소스는 모두 메모리에 두고, 종료하면 사라집니다. 대기 중 약 160 MiB를 쓴다고 문서에 적혀 있습니다. |
| 충실도 테스트 | AWS SDK로 작업 흐름을 실행하고 결과, 상태, 오류 코드를 단언하는 짧은 프로그램. `behavioral`(동작)과 `wire`(요청·응답 형식) 두 종류가 있습니다. |
| 충실도 점수 | 서비스별로 통과한 충실도 테스트 수 / 전체 수. 릴리스마다 `scores.json.gz`로 첨부됩니다. |
| 임베디드 모드 | AWS SDK for Rust 테스트 프로세스 안에 에뮬레이터를 넣는 방식. 테스트마다 독립된 상태를 갖습니다. |

## 동작 원리

README와 저장소 안의 `AGENTS.md`(에이전트·개발자용 작업 안내서)가 설명하는 구조는 다음과 같습니다.

```
 AWS CLI / SDK (AWS_ENDPOINT_URL=https://127.0.0.1:9297)
                 │  SigV4 서명된 HTTPS 요청
                 ▼
 ┌──────── core/router (aws-emulator 바이너리) ────────┐
 │  모든 서비스 크레이트를 한 엔드포인트에 등록           │
 │   ├─ service-...-s3-amazons3                        │
 │   │    smithy-model/  → build.rs가 서비스 선언 생성  │
 │   │    src/ops/       → 작업(operation)당 파일 하나  │
 │   │    src/state.rs   → 이 서비스의 메모리 상태      │
 │   ├─ service-...-dynamodb-...                       │
 │   └─ ... (서비스 크레이트 451개)                     │
 │  vendor/engine: 공유 InMemoryEngine (Apache-2.0)     │
 └──────────────────────────────────────────────────────┘
        미구현 작업 → HTTP 501, 오류 코드 NotImplemented
```

필자가 2026-11-30 커밋(`8f8590f`)을 얕게 clone해 세어 보니, `services/` 아래에 `service-`로 시작하는 크레이트가 451개, 작업 구현 파일(`src/ops/*.rs`)이 41,824개 있었습니다. **서비스마다 크레이트를 나눈 이유는 한 서비스를 고칠 때 그 크레이트만 다시 컴파일하기 위해서**라고 `AGENTS.md`는 설명합니다. 반대로 처음부터 전체를 빌드하면 `target/`에 100 GB 이상의 디스크가 필요하다고 README가 경고합니다.

작업 파일 안에는 구현 범위가 주석으로 기록되어 있습니다. 예를 들어 DynamoDB `create_table.rs`의 머리말은 테이블을 `CREATING` 상태로 보고했다가 일정 시간 뒤 `ACTIVE`로 바꾼다는 점, 보조 인덱스와 스트림 설정은 저장하지만 구현하지 않은 일부 멤버(SSE 등)는 501로 거절하고 별도 이슈로 기록한다는 점을 적어 두었습니다.

구현이 덜 된 부분은 저장소의 `issues/` 디렉터리에 Markdown 파일로 쌓입니다. 같은 시점 기준으로 아직 안 되는 항목(`things-that-do-not-work/`)이 3,864개, 고쳐진 항목(`things-that-now-work/`)이 23,138개였습니다. 파일마다 심각도, 실패한 테스트 ID, 기대했던 오류 코드가 기계가 읽을 수 있는 형식으로 적혀 있어서, 사람보다는 에이전트가 읽고 처리하도록 설계된 것으로 보입니다.

## 주요 기능

### 네 가지 실행 방식

| 방식 | 대상 | 특징 |
|---|---|---|
| AI 코딩 에이전트 | Kiro, Cursor, Claude Code 등 | `aws-emulator` 스킬을 설치하면 에이전트가 설치, 시작, SDK 연결, 호환성 점검까지 대신합니다. AWS CLI 2.35.0 이상 필요. |
| 리눅스 패키지 | x86_64, aarch64 (glibc 2.17 이상) | RPM 또는 Debian 패키지. 네이티브 실행은 리눅스만 지원합니다. |
| Docker | Windows, macOS, 리눅스 | **공식 이미지는 없고**, 문서의 짧은 Dockerfile로 직접 빌드합니다. |
| 임베디드 모드 | AWS SDK for Rust 테스트 | 테스트마다 독립 상태, 엔드포인트·인증서 설정 불필요. 처음 빌드가 무겁습니다. |

### 안전한 기본값

- 기본적으로 `127.0.0.1`에만 바인드하고, 실행마다 새 키와 새 인증서를 만듭니다.
- 다른 키로 서명했거나 서명이 없는 요청은 거절합니다(AWS가 서명 없이 받는 작업은 예외). `--auth off`로 끌 수 있지만 문서는 "아무도 접근할 수 없는 기계에서만" 쓰라고 합니다.
- 깨끗하게 종료되면 그 포트용 파일(자격 증명 포함)을 지웁니다.
- `--idle-timeout <초>`를 주면 API 호출이 없을 때 스스로 종료해, CI에서 에뮬레이터가 남아 도는 일을 막습니다.

### 충실도 점수와 평가 스위트

평가 스위트 저장소에는 충실도 테스트, 각 테스트가 호출하는 서비스·작업·라벨을 적은 `manifest.jsonl`, 그리고 로컬 에뮬레이터를 대상으로 테스트를 돌리는 Python 실행기 `fidelity_tests_runner`가 들어 있습니다. 공식 문서는 다음 원칙을 밝힙니다.

- 통과한 충실도 테스트는 이후 릴리스에서 회귀하지 않습니다.
- 테스트가 추가되거나 AWS 동작 변화로 다시 만들어지면 실패 수가 늘 수 있으므로, **점수는 같은 테스트 버전끼리만 비교**해야 합니다.
- 현재는 제어 영역(리소스 생성·조회·수정·삭제 API)이 가장 잘 맞고, 데이터 영역(객체 읽기·쓰기 같은 서비스 본연의 기능)과 CloudFormation, Terraform, CDK 같은 IaC(코드형 인프라) 지원은 서비스마다 다르다고 합니다.

### 버전 정책

버전은 `MAJOR.MINOR.PATCH`이며, 메이저 버전 안에서는 명령 옵션과 기본값, 문서의 환경 변수, 헬스 체크 같은 제어 경로, 패키지 URL, 로그의 시작 줄 형식을 유지한다고 약속합니다. 특정 버전은 `downloads.aws.com`의 `versions.json` 목록에서 골라 설치할 수 있습니다.

## 설치와 시작

공식 문서의 리눅스(Debian, amd64) 방법입니다. RPM, arm64 명령은 [리눅스 시작 문서](https://docs.aws.amazon.com/emulator/latest/userguide/getting-started-linux.html)에 있습니다.

```bash
curl -fsSLo aws-emulator.deb https://downloads.aws.com/aws-emulator/packages/aws-emulator/LTS/latest/aws-emulator_amd64.deb
sudo apt-get install -y ./aws-emulator.deb

aws-emulator -v          # 버전, 릴리스 날짜, 커밋 출력
aws-emulator             # 127.0.0.1:9297에서 HTTPS로 시작(포그라운드)
```

패키지는 AWS가 서명하며, 문서에 GnuPG로 서명을 확인하는 절차와 키 지문이 나와 있습니다. 에이전트로 설치하려면 다음 명령으로 스킬을 넣고 "Install AWS Emulator and point my project at it."처럼 요청하면 된다고 문서는 안내합니다.

```bash
aws agent-toolkit add-skill --skill-name aws-emulator --region us-east-1
```

## 실전 예제

> 예제 1~3, 5는 공식 문서의 명령을 옮기거나 조합한 것이며 필자가 실행해 보지 못했습니다. 예제 4는 실제로 실행했습니다.

### 예제 1. 셸에서 SDK를 에뮬레이터로 돌리고 연결 확인하기

에뮬레이터를 띄운 뒤 다른 터미널에서 환경 변수를 설정합니다. 공식 문서의 목록 그대로입니다.

```bash
export AWS_ENDPOINT_URL=https://127.0.0.1:9297
export AWS_SHARED_CREDENTIALS_FILE=~/.aws/emulator/9297/emulator_credentials
export AWS_CONFIG_FILE=~/.aws/emulator/9297/config
export AWS_CA_BUNDLE=~/.aws/emulator/9297/ca.pem
export AWS_EC2_METADATA_DISABLED=true
export AWS_DISABLE_HOST_PREFIX_INJECTION=true
export AWS_REGION=us-east-1
export AWS_DEFAULT_REGION=us-east-1

# 실제 자격 증명이 환경 변수에 남아 있으면 그쪽이 우선하므로 지웁니다.
unset AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY AWS_SESSION_TOKEN AWS_PROFILE

# 헬스 체크: HTTP 200과 본문 ok
curl --cacert ~/.aws/emulator/9297/ca.pem https://127.0.0.1:9297/__admin/health

# 에뮬레이터에 닿았다면 Account가 000000000000으로 나옵니다.
aws sts get-caller-identity

aws s3api create-bucket --bucket amzn-s3-demo-bucket
aws s3api list-buckets --query 'Buckets[].Name'
```

주의점이 몇 가지 있습니다.

- **`AWS_ENDPOINT_URL`이 빠진 셸에서 테스트를 돌리면 코드가 실제 AWS를 호출합니다.** 문서는 변수 설정을 테스트를 실행하는 바로 그 스크립트 안에 두라고 권합니다.
- `AWS_DISABLE_HOST_PREFIX_INJECTION`은 SDK가 호스트 이름 앞에 `data-` 같은 접두어를 붙이는 것을 막습니다(Cloud Map `DiscoverInstances`, Step Functions `StartSyncExecution` 등). 실제 AWS를 쓸 때 켜 두면 해당 작업이 실패하므로 에뮬레이터용 셸에서만 씁니다.
- 엔드포인트에 `localhost` 대신 `127.0.0.1`을 써야 S3 요청이 경로 방식(path-style)으로 나갑니다. **S3 Control은 SDK가 항상 계정 ID를 호스트 이름에 넣기 때문에 에뮬레이터에 도달하지 못합니다.**
- Node.js는 `NODE_EXTRA_CA_CERTS`, Rust와 .NET은 `SSL_CERT_FILE`, Java는 `truststore.p12`를 지정해야 인증서를 신뢰합니다.

### 예제 2. CI 작업에서 띄우고 끝나면 스스로 내려가게 하기

문서의 옵션(`-p 0`, `--idle-timeout`, `--telemetry off`, 시작 로그의 `endpoint_url`, 헬스 체크 대기 루프)을 조합한 셸 스크립트입니다. 시작 로그는 JSON 줄 형식이며, `message`가 `emulator server information`인 줄의 필드는 메이저 버전 안에서 유지된다고 문서가 약속합니다.

```bash
#!/usr/bin/env bash
set -euo pipefail

# 운영체제가 빈 포트를 고르게 하고, 120초 동안 호출이 없으면 종료
aws-emulator -p 0 --idle-timeout 120 --telemetry off > emulator.log 2> emulator.err &

# 시작 줄에서 실제 엔드포인트를 읽음(위치가 아니라 message 값으로 찾기)
for i in $(seq 30); do
  ENDPOINT=$(grep '"emulator server information"' emulator.log \
    | python3 -c 'import json,sys; print(json.loads(sys.stdin.readline())["endpoint_url"])' 2>/dev/null) && break
  sleep 1
done
PORT=${ENDPOINT##*:}

export AWS_ENDPOINT_URL=$ENDPOINT
export AWS_SHARED_CREDENTIALS_FILE=~/.aws/emulator/$PORT/emulator_credentials
export AWS_CONFIG_FILE=~/.aws/emulator/$PORT/config
export AWS_CA_BUNDLE=~/.aws/emulator/$PORT/ca.pem
export AWS_EC2_METADATA_DISABLED=true AWS_DISABLE_HOST_PREFIX_INJECTION=true
export AWS_REGION=us-east-1 AWS_DEFAULT_REGION=us-east-1
unset AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY AWS_SESSION_TOKEN AWS_PROFILE

curl -sf --cacert "$AWS_CA_BUNDLE" "$ENDPOINT/__admin/health"
pytest tests/integration
```

CI에서는 릴리스가 하루에도 여러 번 나오므로 `latest` 대신 `versions.json`에서 고른 버전 파일(예: `aws-emulator_<version>-1_amd64.deb`)로 고정하는 편이 안전합니다. 문서도 "새 릴리스가 테스트 결과를 바꾸면 특정 버전을 설치하라"고 권합니다.

### 예제 3. Rust 테스트 안에 에뮬레이터 넣기(임베디드 모드)

`Cargo.toml`의 `[dev-dependencies]`에 크레이트를 추가합니다. 태그는 움직일 수 있으므로 릴리스가 명시한 **커밋**에 고정하라는 것이 공식 권고입니다.

```toml
[dependencies]
aws-config = "1"
aws-sdk-s3 = "1"

[dev-dependencies]
aws-emulator-embedded = { git = "https://github.com/aws/aws-emulator", rev = "<commit>" }
tokio = { version = "1", features = ["macros", "rt-multi-thread"] }
```

공식 문서의 테스트 예제입니다. 테스트마다 에뮬레이터를 하나씩 만들므로 병렬로 돌려도 상태가 섞이지 않습니다.

```rust
use aws_emulator_embedded::{AwsEmulatorEmbedded, EmbeddedOptions};
use aws_sdk_s3::primitives::ByteStream;

#[tokio::test]
async fn put_then_get_returns_the_body() {
    let emulator = AwsEmulatorEmbedded::new(EmbeddedOptions::default());
    let config = aws_config::defaults(aws_config::BehaviorVersion::latest())
        .http_client(emulator.http_client())
        .region(aws_config::Region::new("us-east-1"))
        .credentials_provider(emulator.aws_credentials_provider())
        .load()
        .await;
    let s3 = aws_sdk_s3::Client::new(&config);

    s3.create_bucket().bucket("emulator-demo-bucket").send().await.unwrap();
    s3.put_object()
        .bucket("emulator-demo-bucket")
        .key("k")
        .body(ByteStream::from_static(b"hi"))
        .send()
        .await
        .unwrap();
    let got = s3.get_object().bucket("emulator-demo-bucket").key("k").send().await.unwrap();
    assert_eq!(got.body.collect().await.unwrap().to_vec(), b"hi");
}
```

- 임베디드 모드는 **인증이 기본으로 꺼져** 있고 텔레메트리는 **켜져** 있습니다. 각각 `EmbeddedOptions::default().authentication(Authentication::On)`, `.telemetry(Telemetry::Off)`로 바꿉니다.
- 에뮬레이터의 서비스 크레이트가 테스트 바이너리와 함께 컴파일되므로 첫 `cargo test`가 무겁습니다. README는 프로젝트 간 `CARGO_TARGET_DIR` 공유, CI의 `target/` 캐시나 sccache 사용을 권합니다.

### 예제 4. 내 프로젝트가 쓰는 서비스의 충실도 점수 확인하기

문서는 "릴리스 페이지에서 내가 쓰는 서비스의 점수를 확인하라"고 하지만, 실제 릴리스 본문에는 점수표가 없고 `scores.json.gz` 파일이 첨부되어 있습니다(v1.0.918 기준). 압축을 풀면 약 20 MB의 JSON이며, `commit`, `scoredAt`, 그리고 테스트 단위마다 `kind`(behavioral/wire), `outcome`(pass/fail/skipped), `services`(Smithy 서비스 ID)를 담은 `units` 배열이 들어 있습니다. 아래 스크립트로 서비스별 통과 비율을 뽑을 수 있습니다. **필자가 실제로 실행한 예제입니다.**

```python
# fidelity.py: python3 fidelity.py scores.json.gz s3 dynamodb sqs
import collections, gzip, json, sys

data = json.load(gzip.open(sys.argv[1]))
wanted = sys.argv[2:]

print("commit:", data["commit"], "scoredAt:", data["scoredAt"])
by_service = collections.defaultdict(collections.Counter)
for unit in data["units"]:
    for shape in unit["services"]:  # 예: com.amazonaws.s3#AmazonS3
        by_service[shape][unit["outcome"]] += 1

for shape, c in sorted(by_service.items()):
    name = shape.split(".")[2].split("#")[0]
    if wanted and name not in wanted:
        continue
    total = sum(c.values())
    print(f"{name:12} {c['pass']:5}/{total:<5} ({c['pass'] / total:.1%})")
```

```bash
curl -fsSLO https://github.com/aws/aws-emulator/releases/download/v1.0.918/scores.json.gz
python3 fidelity.py scores.json.gz s3 dynamodb sqs lambda cloudformation
```

```
commit: 8f8590f34d78e34195338d41400922a89053a874 scoredAt: 2026-11-30T11:48:13.633445+00:00
cloudformation  1641/4994  (32.9%)
dynamodb      2959/3322  (89.1%)
lambda        3124/4078  (76.6%)
s3            3126/3808  (82.1%)
sqs           1686/1977  (85.3%)
```

이 집계는 필자의 방식입니다. 한 테스트가 여러 서비스를 호출하면 각 서비스에 한 번씩 셌고, 건너뛴(skipped) 테스트도 분모에 넣었습니다. AWS가 말하는 공식 "충실도 점수"와 계산 방식이 정확히 같은지는 문서와 파일에서 확인하지 못했습니다. 더 정확하게 보려면 평가 스위트의 `manifest.jsonl`에서 내 코드가 호출하는 작업(operation)의 테스트만 골라 결과를 대조하는 것이 문서가 권하는 방법입니다.

### 예제 5. macOS·Windows에서 Docker로 띄우기

공식 이미지가 없으므로 빈 디렉터리에 문서의 Dockerfile을 만들어 빌드합니다(Apple silicon은 `aws-emulator-aarch64.rpm`으로 바꿈).

```dockerfile
FROM public.ecr.aws/amazonlinux/amazonlinux:2023-minimal
ADD https://downloads.aws.com/aws-emulator/packages/aws-emulator/LTS/latest/aws-emulator-x86_64.rpm /tmp/aws-emulator.rpm
RUN rpm -i /tmp/aws-emulator.rpm && rm /tmp/aws-emulator.rpm \
    && mkdir -p /home/emulator && chown 1000 /home/emulator
USER 1000
ENV HOME=/home/emulator EMULATOR_BIND_ADDRESS=0.0.0.0
ENTRYPOINT ["aws-emulator"]
```

```bash
docker build -t aws-emulator .
mkdir -p ~/.aws/emulator

PORT=9297
docker run --rm --memory=2g --memory-swap=2g -p 127.0.0.1:$PORT:$PORT \
  -e HOME="$HOME" -e EMULATOR_TELEMETRY=off \
  -v "$HOME/.aws/emulator:$HOME/.aws/emulator" \
  aws-emulator -p $PORT
```

- 포트는 반드시 `127.0.0.1:`을 붙여 공개합니다. `-p 9297:9297`처럼 주소를 빼면 네트워크 전체에 에뮬레이터가 열린다고 문서가 경고합니다.
- 셸에서 `EMULATOR_TELEMETRY`를 설정해도 컨테이너 안에는 전달되지 않으므로 위처럼 `-e`로 넘깁니다(텔레메트리 문서 기준).
- 데이터베이스나 WebSocket API처럼 자체 엔드포인트를 갖는 리소스를 쓰려면 `EMULATOR_LISTENER_PORT_RANGE`로 포트 범위를 정하고 그 범위도 함께 공개해야 합니다.
- 리눅스에서는 `--user "$(id -u):$(id -g)"`를 추가해야 생성 파일이 내 소유가 됩니다.

## 실무 팁 & 자주 겪는 문제

- **포트 충돌:** 9297을 다른 프로그램이 쓰면 시작하지 못합니다. `-p 9300`처럼 바꾸거나 `-p 0`(Docker에서는 쓰지 말 것)으로 자동 선택합니다. 여러 에뮬레이터를 띄울 때는 포트마다 `~/.aws/emulator/<포트>/`가 따로 생깁니다.
- **내 AWS 설정이 사라진 것처럼 보일 때:** `AWS_CONFIG_FILE`을 에뮬레이터 파일로 바꾸면 기존 설정(재시도, S3 옵션 등)이 적용되지 않습니다. 에뮬레이터가 시작할 때마다 이 파일을 다시 쓰므로, 복사본에 설정을 추가해 그 경로를 지정하라고 문서는 안내합니다.
- **Java에서 다른 HTTPS 호출이 깨질 때:** 에뮬레이터 truststore가 JVM 기본 truststore를 대체하므로 실제 AWS 등 다른 서버 호출이 `PKIX path building failed`로 실패합니다. 기존 truststore에 `ca.pem`을 추가한 사본을 쓰거나, 테스트 JVM에만 옵션을 줍니다(Gradle `jvmArgs`, Maven Surefire `argLine`).
- **메모리 제한:** 리눅스에서는 `systemd-run --user --scope -p MemoryMax=2G -p MemorySwapMax=0 aws-emulator`로 상한을 둘 수 있고, 넘으면 종료 코드 137로 꺼지며 상태가 사라집니다.
- **501 NotImplemented:** 구현되지 않은 작업은 바로 501을 돌려줍니다. 테스트가 이 오류로 실패하면 `issues/things-that-do-not-work/`에 같은 항목이 있는지 먼저 찾아보고, 없으면 이슈 양식("Behavior differs from AWS")으로 제보합니다. 자격 증명과 계정 ID는 지우고 올리라는 안내가 있습니다.
- **업그레이드 후 테스트가 깨질 때:** 문서는 충실도 테스트가 다루지 않는 동작이 AWS에 맞게 고쳐지면 기존 테스트가 실패할 수 있다고 설명합니다. **에뮬레이터의 현재 동작이 아니라 AWS의 동작을 기대하는 테스트를 쓰라**는 것이 공식 권고입니다.

## 비슷한 도구와 비교

| 항목 | AWS Emulator | LocalStack (단일 이미지) | 실제 AWS 개발 계정 |
|---|---|---|---|
| 만든 곳 | AWS | LocalStack | AWS |
| 라이선스·비용 | CC0 1.0(vendor는 Apache-2.0), 무료 | 인증 토큰 필요. Hobby 무료(상업적 사용 금지), Base 라이선스당 월 39달러(연간 결제) | 사용량 과금 |
| 오픈소스 저장소 | 활발함(하루 여러 릴리스), PR은 받지 않음 | `localstack/localstack`은 보관(archived)·읽기 전용 | 해당 없음 |
| 실행 형태 | 리눅스 네이티브, 직접 빌드하는 Docker, Rust 임베디드 | 컨테이너 이미지 | 클라우드 |
| 서비스 범위 | AWS API 모델이 있는 서비스 전체를 대상으로 함(크레이트 451개) | 요금제별 30개 이상 / 55개 이상 / 110개 이상 | 전체 |
| 충실도 공개 | 릴리스마다 테스트 기반 점수 파일 | (이 글에서는 확인하지 않음) | 기준 자체 |
| IAM 정책 평가 | AWS와 같게 평가하지 않음 | (이 글에서는 확인하지 않음) | 실제 평가 |
| 텔레메트리 | 기본 켜짐, 끌 수 있음 | (이 글에서는 확인하지 않음) | 해당 없음 |

LocalStack 열의 내용은 LocalStack 공식 요금제 페이지, 공식 블로그(2026년 3월 23일부터 인증 토큰이 필요한 단일 이미지로 전환), GitHub 저장소의 보관 공지(2026-12-01 확인)를 기준으로 했습니다. 이 블로그의 [LocalStack 소개 글](/opensource/2026/10/20/localstack.html)에 상태 영속화, Cloud Pods, IaC 래퍼 같은 기능이 자세히 정리되어 있습니다.

## 장점과 한계

### 장점

- **AWS가 직접 만든다는 점과 측정 방식의 투명성.** 충실도 테스트 코드와 통과하지 못한 테스트까지 공개하므로, "AWS와 얼마나 같은가"를 사용자가 직접 재현할 수 있습니다.
- 라이선스가 CC0라 상업적 사용, 사내 포크, 재배포에 제약이 거의 없습니다(vendor 디렉터리는 Apache-2.0 조건을 따름).
- 실행별 키, 루프백 바인드, 종료 시 파일 정리 등 보안 기본값이 꼼꼼합니다.
- 임베디드 모드로 테스트마다 독립 상태를 갖고 병렬로 돌릴 수 있습니다(Rust 한정).
- `--idle-timeout`, 안정된 시작 로그, 버전 고정용 패키지 URL처럼 CI 자동화를 고려한 장치가 있습니다.

### 한계

- **IaC 기반 테스트에는 아직 약합니다.** 필자 집계로 CloudFormation 관련 테스트 통과율은 32.9%였고, 문서도 IaC 지원이 서비스마다 다르다고 밝힙니다.
- 계정 하나, 리전 구분 없음, IAM·버킷·KMS 정책 미평가라서 권한과 멀티 리전 로직은 검증할 수 없습니다.
- macOS·Windows는 Docker만 지원하고 공식 이미지가 없어 직접 빌드해야 합니다.
- 임베디드 모드는 Rust 전용이고, 첫 빌드에 큰 디스크와 시간이 듭니다.
- 상태가 메모리에만 있어 스냅샷이나 영속화 기능이 문서에 없습니다. 장시간 실행과 부하 테스트는 검증하지 않았다고 문서가 밝힙니다.
- 검증은 us-west-2(전역 서비스는 us-east-1)에서만 하므로 리전별 기능 차이가 반영되지 않습니다.

## 인사이트

**왜 지금 중요한가.** 로컬 AWS 에뮬레이션 시장에서 사실상 표준이던 LocalStack은 2026년 3월부터 인증 토큰이 필요한 단일 이미지로 바뀌었고 오픈소스 저장소는 보관되었습니다. 그리고 2026년 11월, AWS가 퍼블릭 도메인(CC0) 라이선스로 자체 에뮬레이터의 GitHub 릴리스를 시작했습니다. 두 사건 사이의 인과는 공식적으로 언급된 바가 없지만, 결과적으로 "무료로 회사에서 쓸 수 있는 AWS 에뮬레이터"라는 빈자리를 플랫폼 소유자가 직접 채운 셈입니다. 서드파티 도구가 상용화로 돌아설 때 원 플랫폼이 무료 대체재를 내는 흐름으로 읽을 수 있습니다.

**이 프로젝트의 진짜 새로움은 코드보다 운영 방식입니다.** 451개 서비스 크레이트와 4만여 개의 작업 파일을 사람이 관리하는 것이 아니라 AI 에이전트가 유지하고, 사람의 PR은 받지 않으며, 실패한 테스트는 `issues/` 디렉터리의 기계 판독용 파일로 쌓입니다. 이번 릴리스(v1.0.918)의 본문도 서비스별 `fix:` 항목 수십 건으로 채워져 있습니다. **"AWS 동작과의 일치"라는 목표가 테스트로 정의되어 있기 때문에 에이전트가 반복 개선하기에 알맞은 문제**이고, 블로그의 [Rocq 증명 검증 글](/tech/2026/11/20/anthropic-formal-verification.html)처럼 "검증 가능한 목표가 있는 곳에서 에이전트가 가장 잘 일한다"는 사례로 보입니다. 다만 그만큼 외부 기여자가 코드를 고쳐 넣을 길은 막혀 있고, 사용자는 이슈를 올리고 기다리는 수밖에 없습니다. CC0라 포크는 자유롭지만, 100 GB 빌드와 하루 여러 번의 업스트림 변경을 따라가는 포크를 유지하기는 현실적으로 어렵습니다.

**실무에 주는 의미.** 필자의 판단으로는 다음처럼 나눠 쓰는 것이 합리적입니다.

- SDK 호출 수준의 통합 테스트(DynamoDB, SNS, SQS처럼 필자 집계 통과율이 85% 이상인 서비스): AWS Emulator를 1순위로 검토할 만합니다. 특히 LocalStack Hobby 플랜의 상업적 사용 금지 때문에 막혀 있던 회사 프로젝트라면 비용 없이 시작할 수 있습니다.
- CloudFormation·CDK 배포를 통째로 로컬에서 돌리는 테스트, IAM 권한 검증: 아직은 실제 개발 계정이나 다른 도구가 필요합니다.
- CI: 버전 고정은 필수이지만, "보안 수정은 최신 릴리스에만"이라는 정책과 충돌합니다. 에뮬레이터를 루프백에만 열고 실제 자격 증명과 데이터를 넣지 않는다는 전제를 지킨다면, 고정 버전을 주기적으로(예: 매주) 올리는 정도가 현실적인 절충으로 보입니다.
- 텔레메트리: 사내 정책상 외부 전송을 막아야 하는 조직은 CI 이미지와 개발자 PC 설정(`~/.aws/emulator/config.toml`)에 끄는 설정을 미리 넣어 두는 것이 좋습니다. 텔레메트리에 "어떤 AI 코딩 도구가 에뮬레이터를 구동하는지"가 포함된다는 점은 문서를 읽기 전에는 예상하기 어려운 항목입니다.

**에이전트 시대의 배포 방식.** 설치 경로의 첫 번째가 "AI 코딩 에이전트에게 스킬을 설치하라"는 점도 눈에 띕니다. 블로그의 [Agent Skills 표준화 글](/tech/2026/10/24/agent-skills-aaif.html)에서 다룬 스킬 형식이 이제 클라우드 회사의 개발 도구 배포 채널로 쓰이고 있습니다. 스킬은 설치뿐 아니라 "내 프로젝트가 에뮬레이터에서 돌아갈지"를 충실도 테스트와 대조해 판단해 주고, 차이를 발견하면 이슈 초안까지 써 준다고 문서는 설명합니다. 사용자의 에이전트가 이슈를 쓰고, AWS의 에이전트가 그 이슈를 고치는 순환이 만들어지는 셈입니다.

**한계와 반론.** 충실도 점수는 공개되었지만, 테스트가 어떤 동작을 다루는지는 AWS가 정합니다. 문서 스스로 "충실도 테스트가 모든 동작을 다루지 않는다"고 밝히므로, 높은 통과율이 내 워크로드의 동작을 보장하지는 않습니다. 또 릴리스 페이지에 점수표가 아닌 20 MB짜리 JSON만 있어서, "릴리스마다 점수를 공개한다"는 문서의 설명과 사용자가 실제로 보는 화면 사이에 간극이 있습니다.

**앞으로 지켜볼 점.** CloudFormation 통과율이 얼마나 빨리 오르는지, 공식 Docker 이미지와 macOS 네이티브 빌드가 나오는지, 임베디드 모드가 Rust 외의 언어로 확장되는지가 판단을 바꿀 변수입니다. 이 세 가지가 해결되면 LocalStack의 무료 대체재를 넘어 기본 선택지가 될 가능성이 커 보입니다.

<!-- EDITOR_NOTE: 운영자가 직접 써 본 경험이나 의견을 여기에 추가하세요. -->

## 이런 분께 추천

- AWS SDK를 쓰는 코드의 통합 테스트를 실제 계정 없이 CI에서 돌리고 싶은 팀
- LocalStack 인증 토큰 전환 이후 무료로 상업적 사용이 가능한 대안을 찾는 분
- Rust와 AWS SDK for Rust로 개발하며 테스트마다 격리된 AWS 환경이 필요한 분
- 코딩 에이전트에게 AWS 앱 프로토타이핑을 맡기면서 실제 계정에 리소스가 생기는 것을 피하고 싶은 분

## 이런 경우엔 다른 도구

- IAM 정책, 버킷 정책, 크로스 계정·크로스 리전 동작을 검증해야 한다면 실제 AWS 개발 계정이 필요합니다.
- CloudFormation·CDK 스택 배포를 로컬에서 반복하는 것이 주목적이라면 현재 충실도 수준을 먼저 확인하고, 필요하면 LocalStack 유료 플랜이나 실제 계정을 검토합니다.
- 상태 스냅샷을 팀원과 공유하거나 장시간 띄워 두는 개발 환경이 필요하다면 AWS Emulator 문서에는 해당 기능이 없습니다.
- 외부로 어떤 데이터도 보낼 수 없는 환경이라면 텔레메트리를 끄는 설정을 모든 실행 경로에 적용할 수 있는지 먼저 점검하세요.

## 참고 링크

- [GitHub 저장소 aws/aws-emulator](https://github.com/aws/aws-emulator)
- [릴리스 페이지 (scores.json.gz 첨부)](https://github.com/aws/aws-emulator/releases)
- [What is AWS Emulator?](https://docs.aws.amazon.com/emulator/latest/userguide/what-is-service.html)
- [Getting started](https://docs.aws.amazon.com/emulator/latest/userguide/getting-started.html)
- [With an AI coding agent](https://docs.aws.amazon.com/emulator/latest/userguide/getting-started-agent.html)
- [Getting started on Linux](https://docs.aws.amazon.com/emulator/latest/userguide/getting-started-linux.html)
- [Getting started with Docker](https://docs.aws.amazon.com/emulator/latest/userguide/getting-started-docker.html)
- [Getting started with embedded mode](https://docs.aws.amazon.com/emulator/latest/userguide/getting-started-embedded.html)
- [Pointing your AWS SDK at AWS Emulator](https://docs.aws.amazon.com/emulator/latest/userguide/point-sdk-to-emulator.html)
- [Checking whether your project works](https://docs.aws.amazon.com/emulator/latest/userguide/check-project.html)
- [Command reference](https://docs.aws.amazon.com/emulator/latest/userguide/cli-reference.html)
- [Fidelity in AWS Emulator](https://docs.aws.amazon.com/emulator/latest/userguide/fidelity.html)
- [Versions and compatibility](https://docs.aws.amazon.com/emulator/latest/userguide/versioning.html)
- [Security in AWS Emulator](https://docs.aws.amazon.com/emulator/latest/userguide/security.html)
- [Telemetry in AWS Emulator](https://docs.aws.amazon.com/emulator/latest/userguide/telemetry.html)
- [aws-emulator-evaluation-suite](https://github.com/aws/aws-emulator-evaluation-suite)
- [AWS API models 저장소](https://github.com/aws/api-models-aws)
- [LocalStack 요금제](https://www.localstack.cloud/pricing)
- [LocalStack 단일 이미지 전환 안내](https://blog.localstack.cloud/localstack-single-image-next-steps/)

[← 오픈소스 소개 목록]({{ "/opensource.html" | relative_url }}) · [Home]({{ "/" | relative_url }})

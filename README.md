# .agents

여러 프로젝트에서 사용하는 AI 코딩 에이전트의 공통 작업 지침입니다. 저장소마다 다른 개발 명령과 규칙은 프로젝트에 두고, 공통 지침에서는 변경 범위와 검증 방법, 작업을 이어받는 절차를 다룹니다.

[AGENTS.md](./AGENTS.md)에서 시작해 [문서 색인](./docs/INDEX.md)에서 작업에 필요한 정책만 찾습니다. 예를 들어 버그를 수정할 때는 [수정 범위](./docs/policies/code/change.policy.md)와 [검증 기준](./docs/policies/code/verification.policy.md)을 확인합니다.

## 사용 방법

### 공통 지침 연결

Git으로 v1.0.0을 받습니다. 아래 명령은 `~/.agents`가 비어 있거나 아직 없을 때 사용합니다.

```sh
git clone --branch v1.0.0 --depth 1 https://github.com/kimrakji/.agents.git "$HOME/.agents"
```

이미 사용 중인 디렉터리라면 별도 경로에 복제해 필요한 문서만 비교하세요. 복제한 뒤 에이전트의 전역 지침에 다음 문장을 추가합니다. 설치 위치가 다르면 경로를 맞춥니다.

```text
요청을 처리할 때 ~/.agents/AGENTS.md를 열고 해당 문서의 안내에 따라 필요한 정책을 확인한다.
```

새 세션에서 아래와 같이 확인할 수 있습니다.

> 코드는 변경하지 말고, 버그 수정에 적용할 지침 파일과 검증 절차를 알려줘.

답변에서 실제로 읽은 파일 경로와 프로젝트별 검증 명령을 확인합니다. 에이전트가 프로젝트에 없는 명령을 가정하지 않는지도 확인합니다.

### 프로젝트 지침 작성

1. [AGENTS.md 템플릿](./docs/templates/AGENTS.template.md)에서 필요한 항목을 고릅니다. 기존 지침이 있으면 해당 문서에 통합합니다.
2. 프로젝트에서 실제로 사용하는 빌드·테스트 명령과 수정 범위를 적고 예시 값은 제거합니다.
3. 자세한 설명은 프로젝트 문서에 두고 필요한 곳에서 연결합니다. 사람이 읽을 문서는 [README 템플릿](./docs/templates/README.template.md)을 참고하세요.

## 문서 구성

| 경로 | 용도 |
| --- | --- |
| [AGENTS.md](./AGENTS.md) | 작업 대상에 따라 적용할 규칙을 찾는 순서 |
| [docs/INDEX.md](./docs/INDEX.md) | 주제별 정책과 전략 문서의 색인 |
| [docs/policies/](./docs/policies/) | 응답, 프로젝트 분석, 코드 변경과 검증, 문서 작성, Git 작업 기준 |
| [docs/strategies/](./docs/strategies/harness-engineering.policy.md) | 장기 작업에서 기획·구현·검증 역할을 나누고 다음 세션에 인계하는 방법 |
| [docs/templates/](./docs/templates/) | 프로젝트별 지침과 README 초안 |

## 기존 설치에서 전환

v1.0.0은 공통 문서만 제공합니다. 이전 Claude Code 설치 스크립트로 `CLAUDE.md`, `specs/`, `workflows/`, `commands/`를 연결했다면 기존 복제본을 유지한 채 별도 경로에서 시작하세요. 기존 복제본을 바로 업데이트하면 해당 파일을 참조하는 심볼릭 링크가 끊어질 수 있습니다.

## 공개 범위

공통 정책과 범용 예시만 관리합니다. 사용자 설정, 프로젝트 내부 문서, 인증 정보, 설치된 스킬 및 플러그인은 공개 대상에서 제외합니다. 새 문서를 추가할 때는 내용을 검토한 뒤 [.gitignore](./.gitignore)의 허용 목록과 관련 색인을 갱신합니다.

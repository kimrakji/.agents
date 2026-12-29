# Project README Template: 프로젝트 README 템플릿

이 문서는 프로젝트에 복사해 사용하는 템플릿이다.
전역 정책 문서가 아니며, 저장소별 `README.md` 초안 작성용이다.

## <project-name>

`<one-line-summary>`

## Overview: 개요

- 목적: `<이 저장소가 해결하는 문제 한 줄>`
- 주요 런타임: `<node|python|go|...>`
- 패키지 매니저: `<pnpm|npm|yarn|uv|poetry|...>`
- 주요 실행 단위: `<web|api|worker|cli|library|...>`

## Quick Start: 빠른 시작

### Prerequisites: 사전 준비

- `<runtime-version>`
- `<package-manager-version>`
- `<external-dependency-if-needed>`

### Installation: 설치

```bash
<install-command>
```

### Run: 실행

```bash
<run-command>
```

## Development: 개발

### 주요 명령어

```bash
<lint-command>
<test-command>
<typecheck-command>
```

- 각 명령어는 실제 저장소 기준으로 복붙 가능한 형태로 유지한다.
- 더 이상 쓰지 않는 예시 명령은 남기지 않는다.

## Project Structure: 프로젝트 구조

- 애플리케이션 코드: `<app-path>`
- 엔트리 포인트: `<entrypoint-path>`
- 공통 모듈: `<shared-path>`
- 인프라 또는 외부 연동: `<infra-path>`

## Documentation: 문서 안내

- 기본 문서 구조와 권장 시작점은 전역 문서 구조 정책을 따르되, 아래 항목은 저장소에 맞게 조정한다.
- 아키텍처 문서: `@/docs/architecture.md`
- 도메인 문서: `@/docs/domain.md`
- 참고 문서 디렉터리: `@/docs/references/`
- (Opt.) 설계 문서 디렉터리: `@/docs/design-docs/`
- (Opt.) 활성 실행 계획 디렉터리: `@/docs/exec-plans/active/`

## Notes: 메모

- `README.md`는 저장소의 첫 진입 문서로 유지하고, 설치 방법보다 먼저 저장소 목적과 실행 단위를 짧게 설명한다.
- 에이전트 전용 운영 정책은 `README.md`에 길게 넣지 말고, 필요한 경우 `AGENTS.md`와 `docs/` 문서로 분리한다.

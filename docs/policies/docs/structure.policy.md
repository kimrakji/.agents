# Document Structure Policies: 문서 구조 정책

- 프로젝트 문서는 역할별로 나누고, 한 문서 안에 설계, 실행 계획, 생성 결과를 섞지 않는다.
- `AGENTS.md`에는 모든 설명을 넣지 않고, 에이전트가 먼저 확인해야 하는 문서의 위치만 연결한다.
- 대부분의 프로젝트에서 최소 시작 세트는 아래를 기본으로 한다.

```text
docs/
├── architecture.md
├── domain.md
└── references/
```

- 프로젝트 규모가 커지거나 문서 수명이 달라지기 시작하면 아래 구조를 단계적으로 추가한다.

```text
docs/
├── architecture.md
├── domain.md
├── product-specs/
├── design-docs/
├── exec-plans/
│   ├── active/
│   └── completed/
├── references/
└── generated/
```

- 프로젝트 `AGENTS.md`와 `README.md`에서 문서 진입점을 안내할 때는 아래 경로를 기본 시작점으로 사용한다.
  - 아키텍처 문서: `@/docs/architecture.md`
  - 도메인 문서: `@/docs/domain.md`
  - 참고 문서 디렉터리: `@/docs/references/`
- 위 기본 시작점은 권장 기본값이다. 해당 경로가 아직 없으면 없는 문서를 만들었다고 가정하지 않고, 현재 저장소에 실제로 존재하는 문서와 설정 파일을 시작점으로 사용한다.

- 설계 변경의 근거를 따로 남겨야 할 때 `design-docs/`를 추가한다.
- 사용자 기능 요구사항을 기술 설계와 분리해야 할 때 `product-specs/`를 추가한다.
- 작업 단위가 커져 단계 관리가 필요할 때 `exec-plans/active/`, `exec-plans/completed/`를 추가한다.
- 에이전트 산출물이 쌓이기 시작하면 `generated/`를 추가하고, 사람이 직접 유지보수하는 문서와 섞지 않는다.
- 문서가 코드와 어긋나면 문서 수정도 작업 범위에 포함하는 것을 기본으로 한다.

# 레이어드 구조

- `src/` 또는 프로젝트 루트 하나를 기준으로 삼는다.
- `main` 또는 `server`는 `app/`만 호출한다.
- 아래 의존만 허용하고 순환을 금한다.

| 계층 | 참조 가능 | 책임 |
| --- | --- | --- |
| `core/` | 없음 | 도메인 독립 타입·상수·순수 유틸·기반 에러 |
| `config/` | core | 환경 변수 직접 조회와 설정 조립 전담 |
| `contracts/` | core | 외부 포트 정의만 |
| `features/<feature>/` | core, contracts, 다른 기능의 공개 계약 | 도메인 정책·전용 도구·에러 |
| `externals/<system>/` | core, contracts | 접속·요청·응답·형식 변환·시스템 에러 |
| `app/` | 모든 하위 계층 | 의존성 주입·조립·부트스트랩·실행 |

## 경계

- 기능은 다른 기능의 내부나 외부 구현을 직접 가져오지 않는다.
  - 공개 타입·계약 또는 상위 조립을 이용한다.
  - 생성자·함수 인자로 주입한다.
  - 정적 언어는 `contracts/`의 인터페이스, 동적 언어는 프로젝트 지침과 주석·문서에 명시한 덕타이핑을 쓴다.
- 예외로 저장소 인터페이스와 구현은 해당 기능 안에 함께 두며 질의와 결과 매핑을 포함할 수 있다.
  - 의존 타입은 `contracts/`, 실제 주입은 `app/` 소관이다.
- 설정·외부 연동에 도메인 판단을 넣지 않는다.
- 역할별 하위 폴더는 필요할 때만 만든다.
- 공개 계약이 있을 때만 명시적 진입점을 두고 `index`·`__init__`·`mod`를 자동 생성하지 않는다.
- 단위 테스트는 대상 옆에 두고 별도 실행 환경은 `tests/`에 둔다.

## 명명과 검토

- `<name>.<role>` 형식을 쓴다.
- 외부 계약은 `<system>.contract` 한 개를 기본으로 하고 커지면 포트별 분리한다.
- 시스템별 하위 구조와 공개 방식은 프로젝트에서 정한다.

- 프로젝트별로 공개 계약 `types/schema/contracts`, 흐름 `service/usecase`,
  저장 `repository/store/dao`, 외부 호출 `client/gateway/adapter`,
  메시지 `message/formatter/builder`, 변환 `mapper/transformer/converter` 중 역할마다 하나를 일관되게 선택한다.
- 상수는 `constants`, 입력은 `parser`, 공유 상태는 `runtime/context`를 쓴다.
- 명령·조회 분리는 `usecase`, 단순 상태는 `store`, 데이터 접근은 `dao`, 포트 기반은 `adapter`가 적합하다.

- 추가·이동 전 실제 책임을 검토한다.
- 변경 후 의존 방향·공개 경계·주입과 구조/동작 변경의 분리를 확인한다.
- 프로젝트 예외는 `AGENTS.md`와 `@/docs/architecture.md`에서 정한다.

# Layered Architecture : 레이어드 아키텍처

이 문서는 일반적인 소프트웨어 프로젝트에서 재사용하는 레이어드 아키텍처 기본 정책을 정의한다.
핵심은 디렉터리 모양이 아니라 책임 경계와 의존 방향을 일관되게 유지하는 것이다.

## Purpose : 목적

- 엔트리 파일을 얇게 유지한다.
- 설정, 공통 기반, 도메인 기능, 외부 연동, 실행 흐름의 책임을 분리한다.
- 구조가 커져도 변경 영향 범위와 의존 방향이 흔들리지 않게 한다.

---

## Base Structure : 기본 구조

- `src/<entrypoint>`: 엔트리 파일 — `app/` 계층을 호출하는 최소 진입점
- `src/config/`: 환경변수 해석, 런타임 설정 로딩, 설정 조립
- `src/core/`: 공통 타입, 범용 상수, 순수 유틸, 도메인 비의존 공통 추상화
- `src/contracts/`: 외부 시스템 인터페이스 계약 — `features`와 `externals`가 공유하는 인프라 포트 정의
- `src/features/<feature>/`: 도메인 기능 모듈
- `src/externals/<system>/`: DB, cache, queue, external API, storage, message broker 등 외부 시스템 연동 모듈
- `src/app/`: 실제 조립, 부트스트랩, 실행 흐름 처리 — 엔트리 파일이 이 계층을 호출한다

소스 루트는 `src/` 또는 프로젝트 루트 중 하나로 확정한다. Go처럼 루트에 직접 두는 언어는 `src/` 없이 같은 구조를 적용한다.

의존 방향 (→ 방향으로만 참조 가능, 역방향 금지):

```
core → (없음)
config → core
contracts → core
features → core, contracts, features(공개 계약만)
externals → core, contracts
app → core, config, contracts, features, externals
```

예시 (파일 확장자는 사용 언어 컨벤션을 따른다):

```text
src/
  main
  config/
    env
    app-config
  core/
    constants
    utils
  contracts/
    db.contract
    queue.contract
    maps-api.contract
  app/
    bootstrap
    container
    router
  features/
    user/
      user.service
      user.repository
      user.types
    notification/
      notification.service
      message.builder
  externals/
    db/
      db.client
    queue/
      queue.client
    maps-api/
      maps-api.client
```

---

## Core Policies : 핵심 정책

### app

- 엔트리 파일은 `app/`을 호출하는 최소 진입점이다.
- 조립과 부트스트랩 로직은 `app/` 안에 둔다.
- 주입 조립은 `app/`의 조립 계층에서 수행한다.

### config

- 환경변수 직접 조회는 `config` 안에서만 처리한다.
- `config`에는 도메인 정책이나 기능 판단 로직을 두지 않는다.

### core

- `core`는 `features`, `externals`, `app`에 의존하지 않는 공용 계층으로 유지한다.
- 공통 유틸이 아니면 `core`에 넣지 않는다.
- 기반 에러 클래스와 공통 에러 코드는 `core/`에 둔다.

### contracts

- `contracts/`는 인터페이스 계약 정의만 포함한다. 구현 코드를 두지 않는다.
- `contracts/` 파일은 외부 시스템 하나당 하나를 기본으로 한다. 시스템 내 포트가 많아져 파일이 비대해지면 기능 단위로 분리할 수 있다.
- 정적 타입 언어에서는 인터페이스 파일로 계약을 명시한다. 동적 타입 언어에서의 적용 방식은 프로젝트 `AGENTS.md`에서 별도로 확정한다.

### features

- `features/<feature>`는 해당 도메인 기능과 전용 유틸을 소유한다.
- 도메인 에러는 `features/<feature>/`에 둔다.
- 기능 내부 파일이 많아져 역할 구분이 필요해지면 하위 디렉터리를 추가할 수 있다. 서브디렉터리를 추가한다고 자동으로 공개 파일을 만들지 않는다. 외부에 공개할 계약이 있을 때만 명시적 진입점 파일을 만들고, 내부 구현 파일이 외부에서 직접 참조되지 않도록 한다.
- 기능 모듈은 다른 기능의 내부 구현 파일(`service`, `repository` 등)을 직접 참조하지 않는다.
- 기능 모듈 간 연결은 명시적 계약 파일 또는 상위 조립 계층을 통해 수행한다.
- 피처의 계약 파일(`types`, `contracts` 등)은 외부 공개 인터페이스로 취급한다. 다른 피처가 참조하는 것은 허용한다.
- 기능 모듈은 `externals` 구현체를 직접 import하지 않는다. 필요한 외부 의존성은 생성자 또는 함수 파라미터로 주입받아 사용한다. 정적 타입 언어에서는 `contracts/`의 인터페이스 타입으로 선언하고, 동적 타입 언어에서는 덕타이핑으로 구현하되 계약을 주석 또는 문서로 명시한다.
- `repository`는 인터페이스와 구현을 `features/<feature>/` 안에 함께 둔다. 구현체가 필요로 하는 외부 의존성 타입은 `contracts/`에서 가져오고, 실제 구현체는 `app/`에서 주입받는다. 구현체는 DB 질의, 결과 매핑 등 외부 시스템 세부사항을 포함할 수 있으며, 이는 의도된 예외다.

### externals

- `externals`는 외부 시스템 접속, 요청/응답 처리, 전송 형식 변환만 담당한다.
- `externals`에는 도메인 정책이나 비즈니스 정책을 두지 않는다.
- 외부 시스템 에러는 `externals/<system>/`에 둔다.

### 공통

- 설정, 도메인 정책, 외부 호출, 실행 흐름을 한 파일에 섞지 않는다.
- 순환 의존은 금지한다.
- 디렉터리별 기본 공개 파일(`index`, `__init__`, `mod` 등)은 자동으로 만들지 않는다. 모듈 외부 공개 계약이 필요한 경우에만 명시적 진입점 파일을 둔다.
- 테스트 파일은 대상 파일과 같은 디렉터리에 둔다 (co-location).
- 통합 테스트 등 별도 실행 컨텍스트가 필요하면 `tests/` 디렉터리를 사용한다.

---

## Naming And Choices : 네이밍과 선택 정책

- 엔트리 파일 이름은 `main`, `server` 중 하나를 사용한다. `app`은 조립 계층 디렉터리 이름(`app/`)과 충돌할 수 있어 사용하지 않는다.
- 피처 내부 공개 계약 파일은 `types`, `schema`, `contracts` 중 하나를 프로젝트 단위로 일관되게 사용한다. `src/contracts/`의 인프라 포트 파일(`<system>.contract`)과는 별개다.
- 공통 상수 파일은 `constants`를 사용한다.
- 기능 오케스트레이션 파일은 `service` 또는 `usecase` 중 하나를 일관되게 사용한다. `usecase`는 Command/Query 단위로 분리하는 CQRS 스타일에 적합하고, `service`는 그 외 일반 오케스트레이션에 사용한다.
- 저장소 접근 파일은 `repository`, `store`, `dao` 중 하나를 일관되게 사용한다. `repository`는 DDD 패턴, `store`는 상태 관리 중심, `dao`는 단순 데이터 접근 레이어에 적합하다.
- 외부 서비스 호출 파일은 `client`, `gateway`, `adapter` 중 하나를 일관되게 사용한다. 단일 외부 서비스 호출은 `client`, 여러 외부 서비스를 묶거나 추상화하면 `gateway`, 포트-어댑터 패턴을 따르면 `adapter`를 사용한다.
- 메시지 조립 파일은 `message`, `formatter`, `builder` 중 하나를 일관되게 사용한다.
- 입력 파싱 파일은 `parser`를 사용한다.
- 변환 정책 파일은 `mapper`, `transformer`, `converter` 중 하나를 일관되게 사용한다.
- 공유 런타임 상태 파일은 `runtime` 또는 `context`를 사용한다.
- 조립 계층 이름은 `app/`으로 고정한다.
- 파일 이름은 `<name>.<role>` 접미사 방식으로 작성한다. 예: `user.service`, `user.repository`, `db.contract`
- `contracts/` 파일 이름은 `<system>.contract`로 고정한다.
- `externals/<system>/` 세분화 방식과 외부 공개용 진입점 파일 사용 여부도 프로젝트 단위로 확정한다.

---

## Change And Verification : 변경과 검증

- 새 파일을 추가할 때는 먼저 `config`, `core`, `contracts`, `features/<feature>`, `externals`, `app` 중 어느 책임인지 설명 가능해야 한다.
- 공통 계층이나 외부 연동 계층으로 코드를 이동할 때는 실제 책임이 맞는지 먼저 검토한다.
- 구조 변경 뒤에는 의존 방향이 기존 정책을 위반하지 않는지 확인한다.
- 프로젝트별 예외 정책은 해당 프로젝트 `AGENTS.md`와 `@/docs/architecture.md`에서 별도로 확정한다.

---

## Review Checklist : 리뷰 체크리스트

- 이 파일은 어느 책임 때문에 여기 존재하는가
- 이 코드는 `core`에 둘 만큼 도메인 비의존적인가
- 이 코드는 `externals`에 둘 만큼 외부 시스템 접점에 가까운가
- 이 기능은 다른 기능의 내부 구현에 직접 의존하고 있지 않은가
- 외부 의존성은 직접 import하지 않고 파라미터로 주입받고 있는가 (정적 타입 언어: `contracts/` 타입 선언, 동적 타입 언어: 주석 또는 문서로 계약 명시)
- 엔트리 파일이 실행 조립 외의 책임을 갖고 있지 않은가
- 구조 변경과 동작 변경이 불필요하게 섞여 있지 않은가

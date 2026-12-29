# 참조

- 프로젝트 규칙을 공통 기본값보다 우선한다.
- 장기 작업·다중 역할·반복 QA에는 [전략](../../strategies/harness-engineering.policy.md)의 해당 절을 확인한다.

- 설계·배치·레이어·모듈 경계 변경 전 [아키텍처](../code/architecture.policy.md)와 채택 패턴을 확인한다.
- `@/docs/architecture.md`가 있으면 패턴·예외의 최종 기준이다.
- 미정이면 [레이어드](../code/architectures/layered.policy.md) 또는 [MVC](../code/architectures/mvc.policy.md) 중 맞는 하나를 고른다.
- 다른 패턴은 기존 구조 설명에 필요할 때만 함께 보고 기본과 예외를 구분한다.
- 전략·패턴의 교체는 참조 연결부터 최소 수정한다.

# 엔지니어링 스킬 허브

- 기준 저장소: [`mattpocock/skills`](https://github.com/mattpocock/skills)
- 기준 버전: `1.2.3`
- 기준 커밋: [`5b15a47`](https://github.com/mattpocock/skills/commit/5b15a47f2d7150f545fbcacbfe381787fc0230dc)
- 동기화일: `2026-08-22`
- 수록 스킬: 18개

## 사용자 호출 스킬

사용자가 명시적으로 요청할 때 실행되는 워크플로우입니다.

| 스킬 | 용도 |
|---|---|
| [ask-matt](./mattpocock-engineering/ask-matt/SKILL.md) | 상황에 맞는 스킬과 실행 흐름을 찾아주는 라우터 |
| [grill-with-docs](./mattpocock-engineering/grill-with-docs/SKILL.md) | 계획을 집중적으로 검토하며 도메인 문서와 ADR을 함께 정리 |
| [triage](./mattpocock-engineering/triage/SKILL.md) | 이슈와 외부 PR을 역할 기반 상태 머신으로 분류·검증 |
| [improve-codebase-architecture](./mattpocock-engineering/improve-codebase-architecture/SKILL.md) | 코드베이스의 구조 개선 기회를 시각 보고서로 탐색 |
| [setup-matt-pocock-skills](./mattpocock-engineering/setup-matt-pocock-skills/SKILL.md) | 이슈 트래커, 라벨, 도메인 문서 구성을 초기 설정 |
| [to-spec](./mattpocock-engineering/to-spec/SKILL.md) | 현재 대화를 실행 가능한 명세로 변환해 이슈 트래커에 게시 |
| [to-tickets](./mattpocock-engineering/to-tickets/SKILL.md) | 계획이나 명세를 의존성이 표시된 tracer-bullet 티켓으로 분할 |
| [implement](./mattpocock-engineering/implement/SKILL.md) | 명세·티켓을 기반으로 TDD와 코드 리뷰를 거쳐 구현 |
| [wayfinder](./mattpocock-engineering/wayfinder/SKILL.md) | 한 세션을 넘는 대규모 작업을 의사결정 티켓 지도로 설계 |

## 모델 호출 가능 스킬

사용자가 직접 요청하거나 모델이 상황에 맞춰 선택할 수 있는 스킬입니다.

| 스킬 | 용도 |
|---|---|
| [prototype](./mattpocock-engineering/prototype/SKILL.md) | 설계 질문을 검증하는 폐기 가능한 HTML·로직 프로토타입 제작 |
| [diagnosing-bugs](./mattpocock-engineering/diagnosing-bugs/SKILL.md) | 재현·최소화·가설·계측·수정·회귀 테스트 기반의 버그 진단 |
| [research](./mattpocock-engineering/research/SKILL.md) | 신뢰도 높은 1차 출처를 조사해 인용된 Markdown 문서로 저장 |
| [tdd](./mattpocock-engineering/tdd/SKILL.md) | red-green-refactor 방식으로 기능과 버그 수정을 수직 구현 |
| [domain-modeling](./mattpocock-engineering/domain-modeling/SKILL.md) | 용어와 시나리오를 검증하며 `CONTEXT.md`와 ADR을 개선 |
| [codebase-design](./mattpocock-engineering/codebase-design/SKILL.md) | 작고 깊은 인터페이스와 테스트 가능한 모듈 경계를 설계 |
| [code-review](./mattpocock-engineering/code-review/SKILL.md) | 코드 표준과 명세 충족 여부를 두 축으로 병렬 검토 |
| [resolving-merge-conflicts](./mattpocock-engineering/resolving-merge-conflicts/SKILL.md) | merge·rebase 충돌을 양쪽 변경 의도에 따라 해결 |
| [wizard](./mattpocock-engineering/wizard/SKILL.md) | 자격 증명·인프라·마이그레이션 같은 수동 절차용 대화형 Bash 마법사 생성 |

## 설치

```bash
npx skills@latest add mattpocock/skills
```

개별 스킬만 설치할 때는 설치 UI에서 필요한 항목을 선택합니다. Claude Code에서는 `claude plugins install mattpocock-skills`로 전체 관리형 번들을 설치할 수 있습니다.

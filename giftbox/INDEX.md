# 엔지니어 선물상자 인덱스

- 기준 레포: `https://github.com/mattpocock/skills`
- 기준일: 2026-07-26
- 수집/분류 목적: 엔지니어 실무(버그 진단/코드 리뷰/설계/구현/관리)에 바로 적용 가능한 항목 선별

## 선정 스킬
|스킬|기존 대비|판정|비고|
|---|---|---|---|
|[ask-matt](./mattpocock-engineering/ask-matt/SKILL.md)|(신규) 기존 유사 스킬 없음|중첩/교체 후보|`SKILL.md` 포함|
|[code-review](./mattpocock-engineering/code-review/SKILL.md)|기존: requesting-code-review(보안/품질 게이트 중심, pre-commit)와 부분 중첩|중첩/교체 후보|`SKILL.md` 포함|
|[codebase-design](./mattpocock-engineering/codebase-design/SKILL.md)|(신규)|신규 채택|`SKILL.md` 포함|
|[diagnosing-bugs](./mattpocock-engineering/diagnosing-bugs/SKILL.md)|기존: systematic-debugging(원인 규명 4단계)와 유사, 중복/교차 가능|중첩/교체 후보|`SKILL.md` 포함|
|[domain-modeling](./mattpocock-engineering/domain-modeling/SKILL.md)|(신규)|신규 채택|`SKILL.md` 포함|
|[grill-with-docs](./mattpocock-engineering/grill-with-docs/SKILL.md)|(신규)|신규 채택|`SKILL.md` 포함|
|[implement](./mattpocock-engineering/implement/SKILL.md)|(신규, 구현 실행 흐름 집중)|신규 채택|`SKILL.md` 포함|
|[improve-codebase-architecture](./mattpocock-engineering/improve-codebase-architecture/SKILL.md)|(신규, 아키텍처 탐색+시각화 특화)|신규 채택|`SKILL.md` 포함|
|[prototype](./mattpocock-engineering/prototype/SKILL.md)|(신규)|신규 채택|`SKILL.md` 포함|
|[resolving-merge-conflicts](./mattpocock-engineering/resolving-merge-conflicts/SKILL.md)|(신규)|신규 채택|`SKILL.md` 포함|
|[setup-matt-pocock-skills](./mattpocock-engineering/setup-matt-pocock-skills/SKILL.md)|(신규, repo 초기 설정용)|신규 채택|`SKILL.md` 포함|
|[tdd](./mattpocock-engineering/tdd/SKILL.md)|기존: test-driven-development와 매우 유사|중첩/교체 후보|`SKILL.md` 포함|
|[to-spec](./mattpocock-engineering/to-spec/SKILL.md)|(신규, plan과 일부 역할 중첩)|중첩/교체 후보|`SKILL.md` 포함|
|[to-tickets](./mattpocock-engineering/to-tickets/SKILL.md)|(신규, github-issues 흐름 보완)|신규 채택|`SKILL.md` 포함|
|[triage](./mattpocock-engineering/triage/SKILL.md)|(신규, github-issues 흐름 보완)|신규 채택|`SKILL.md` 포함|
|[wayfinder](./mattpocock-engineering/wayfinder/SKILL.md)|(신규, 대규모 분할·의사결정 지도 특화)|신규 채택|`SKILL.md` 포함|

### 설치 기준
- CLI: `npx skills@latest add mattpocock/skills --yes --skill <skill-name>`
- 권장 설치: 한 번에 3~5개씩 묶어서 우선 적용 후 레포별 워크플로우에 맞춰 병행

### 내 스킬셋과의 비교(요약)
- `code-review`는 기존 `requesting-code-review`와 중복 영역 존재: PR 리뷰/스펙 리뷰 축이 강화되어 보완용 후보
- `diagnosing-bugs`는 `systematic-debugging`와 유사: 운영 방식에 따라 병행 또는 상호교체 고려
- `tdd`는 `test-driven-development`와 매우 유사: 기존 습관에 따라 하나만 유지 권장
- `to-spec`/`to-tickets`는 `plan`과 보완 관계(트래커 발행형 워크플로우 강화)
- 그 외 항목은 기존에 대응 스킬이 거의 없어 선물상자 전용으로 유용


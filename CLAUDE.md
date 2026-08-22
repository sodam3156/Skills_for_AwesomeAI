# Claude Code instructions

이 저장소에서 작업할 때는 먼저 `AGENTS.md`를 읽는다. 공통 규칙, 사실 상태, 안전선과 검증 절차의 기준은 `AGENTS.md`다.

그다음 작업에 맞춰 다음 문서를 읽는다.

- 첫 사용자 경험과 전체 지도: `README.md`
- 상태와 AI 선택 규칙: `docs/skill-system.md`
- 분야별 후보: `catalog/README.md`와 관련 `catalog/*.md`
- 설치·런타임·승인 기준: `catalog/installed-role-stack.md`
- 동봉 스킬: `giftbox/INDEX.md`

## Skill routing

- 새 스킬 조사·비교 요청은 `find-skills`를 사용한다.
- Codex 스킬 설치 요청은 `skill-installer`를 사용한다.
- README나 문서 생성·개편은 `document-generate`를 사용한다.
- 보안, 비밀값, 권한 검토는 `cso`를 사용한다.
- 변경 검토는 `review`를 사용한다.

스킬을 사용하기 전에 해당 `SKILL.md`를 끝까지 읽는다. 카탈로그의 후보를 현재 설치된 스킬로 가정하지 않는다. 외부 발송·공개·비용·운영 배포·실물 장치 행동 직전에는 `AGENTS.md`의 승인 규칙에 따라 멈춘다.

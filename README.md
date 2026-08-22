# Skills_for_AwesomeAI

엔지니어가 바로 찾아보고 설치할 수 있도록 검증된 AI 에이전트 스킬을 모아둔 허브입니다.

## 현재 스냅샷

- 원본: [mattpocock/skills](https://github.com/mattpocock/skills)
- upstream 버전: `1.2.3`
- upstream 커밋: [`5b15a47`](https://github.com/mattpocock/skills/commit/5b15a47f2d7150f545fbcacbfe381787fc0230dc)
- 동기화일: `2026-08-22`
- 수록 범위: `skills/engineering`의 정식 스킬 18개
- 포함 내용: `SKILL.md`, Codex 호출 정책, 참고 문서, 스크립트, 템플릿

스킬별 설명과 링크는 [giftbox/INDEX.md](./giftbox/INDEX.md)에서 확인할 수 있습니다.

## 과제별 추천 카탈로그

[Claude Skills Hub](https://claudeskills.info/ko/)에서 실무 활용도가 높은 스킬을 게임, 앱·웹, 기획서, 디자인·콘텐츠, 데이터·리서치, 자동화·에이전트, 품질·보안·운영, 마케팅·성장으로 다시 분류했습니다.

- [과제별 추천 스킬 카탈로그](./catalog/README.md)
- 카탈로그는 설치 후보 목록이며, 제3자 스킬 원문은 각 출처 저장소에서 확인합니다.

## 설치

### Codex 및 기타 에이전트

```bash
npx skills@latest add mattpocock/skills
```

설치 후 저장소마다 `setup-matt-pocock-skills`를 한 번 실행하면 이슈 트래커와 문서 구성을 맞출 수 있습니다.

### Claude Code

```bash
claude plugins install mattpocock-skills
```

### 이 허브에서 직접 확인

동기화된 파일은 [`giftbox/mattpocock-engineering`](./giftbox/mattpocock-engineering)에서 볼 수 있습니다. 최신 자동 업데이트가 필요한 경우에는 위 설치 명령으로 원본을 직접 설치하는 방식을 권장합니다.

## 라이선스와 출처

수록된 스킬의 저작권과 라이선스는 upstream 프로젝트를 따릅니다. 이 저장소의 `LICENSE`는 현재 upstream 라이선스와 동기화되어 있습니다.

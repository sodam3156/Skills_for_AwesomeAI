# Skills_for_AwesomeAI

개발자, AI 빌더, 게임 제작자, 마케터, 1인·소규모 기업 운영자와 하드웨어 메이커가 바로 찾아보고 설치할 수 있도록 검증된 AI 에이전트 스킬을 모아둔 허브입니다.

## 현재 스냅샷

- 원본: [mattpocock/skills](https://github.com/mattpocock/skills)
- upstream 버전: `1.2.3`
- upstream 커밋: [`5b15a47`](https://github.com/mattpocock/skills/commit/5b15a47f2d7150f545fbcacbfe381787fc0230dc)
- 동기화일: `2026-08-22`
- 수록 범위: `skills/engineering`의 정식 스킬 18개
- 포함 내용: `SKILL.md`, Codex 호출 정책, 참고 문서, 스크립트, 템플릿

스킬별 설명과 링크는 [giftbox/INDEX.md](./giftbox/INDEX.md)에서 확인할 수 있습니다.

## 과제별 추천 카탈로그

[Claude Skills Hub](https://claudeskills.info/ko/)와 각 원본 GitHub 저장소를 교차 확인해 실무 활용도가 높은 스킬을 게임, 앱·웹, 기획서, 디자인·콘텐츠, 데이터·리서치, 자동화·에이전트, 품질·보안·운영, 마케팅·성장, 기업 운영, 3D 프린팅·하드웨어로 다시 분류했습니다.

- [과제별 추천 스킬 카탈로그](./catalog/README.md)
- [실제 설치된 역할별 스택 63개](./catalog/installed-role-stack.md)
- 카탈로그는 설치 후보 목록이며, 제3자 스킬 원문은 각 출처 저장소에서 확인합니다.

## 실제 설치 프로필

`2026-08-22` 기준으로 중복·출처·라이선스·실행 의존성을 검토한 신규 스킬 63개를 사용자 전역 범위에 설치했습니다.

- 설치 위치: `~/.agents/skills`
- 연결 대상: Claude Code와 Codex
- 검증 결과: 63/63 발견, 63/63 `SKILL.md` 확인, 63/63 양쪽 에이전트 연결
- 범위: 풀스택·AI 9, 제품·마케팅·기업 운영 29, 게임 10, 3D 프린팅·하드웨어 15

단계별 호출 순서, 정확한 패키지 ID, 외부 의존성과 승인 게이트는 [설치된 역할별 스택](./catalog/installed-role-stack.md)에 기록했습니다. 새로 설치한 스킬은 실행 중인 에이전트보다 새 세션에서 가장 확실하게 감지됩니다.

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

스킬 설치는 메일 발송, SNS 게시, 광고 집행, CRM 변경, 배포, 스토어 출시, Meshy 크레딧 사용, 프린터 실행, 펌웨어 플래시, 전원 인가 또는 PCB 주문을 승인하지 않습니다. 이런 외부 쓰기·비용·물리 작업은 항상 별도 확인 뒤 실행합니다.

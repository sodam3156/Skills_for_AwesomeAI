# Skills for Awesome AI

AI에게 일을 잘 시키기 위한 **설명서 모음**입니다.

스킬을 레고 설명서라고 생각하면 쉽습니다. Claude Code나 Codex가 일하는 사람이라면, 스킬은 "어떤 순서로 만들고 무엇을 확인해야 하는지" 알려 주는 작업 설명서입니다. 스킬을 설치한다고 메일이 저절로 발송되거나 프린터가 움직이지는 않습니다.

## 1분 만에 시작하기

1. 아래 표에서 지금 하려는 일을 고릅니다.
2. 연결된 카탈로그에서 스킬 이름을 하나 고릅니다.
3. Claude Code나 Codex의 새 작업에 아래 문장을 붙여 넣습니다.

```text
이 저장소의 AGENTS.md와 관련 카탈로그를 먼저 읽어줘.
나는 [하려는 일]을 하고 싶어.
가장 알맞은 주도 스킬 하나를 고르고, 필요한 입력과 작업 순서를 쉬운 말로 알려줘.
메일 발송, 공개 게시, 결제, 배포, 장치 작동 직전에는 멈춰서 확인받아줘.
```

예를 들어 게임을 만들고 싶다면 이렇게 말할 수 있습니다.

```text
나는 Godot으로 작은 농장 게임을 만들고 싶어.
catalog/game.md를 읽고 첫 프로토타입에 필요한 주도 스킬 하나만 골라 시작해줘.
```

더 자세한 따라 하기는 [처음 사용하는 방법](./docs/getting-started.md)에 있습니다.

## 나는 어떤 문서를 보면 되나요?

| 하고 싶은 일 | 먼저 볼 곳 |
|---|---|
| 게임 만들기 | [게임 개발](./catalog/game.md) |
| 앱이나 웹사이트 만들기 | [앱·웹 개발](./catalog/apps-web.md) |
| 기획서, 발표자료, 엑셀 만들기 | [기획서·업무 문서](./catalog/planning-docs.md) |
| 그림, UI, 영상 만들기 | [디자인·콘텐츠](./catalog/design-content.md) |
| 자료 조사와 데이터 분석 | [데이터·리서치](./catalog/data-research.md) |
| 반복 업무와 AI 에이전트 자동화 | [자동화·에이전트](./catalog/automation-agents.md) |
| 테스트, 보안, 배포 준비 | [품질·보안·운영](./catalog/quality-security-ops.md) |
| SNS, 광고, SEO, 출시 준비 | [마케팅·성장](./catalog/marketing-growth.md) |
| 1인 회사의 전략, 가격, 재무, KPI | [비즈니스·운영](./catalog/business-operations.md) |
| 3D 프린팅, CAD, 회로, 펌웨어 | [하드웨어·3D 프린팅](./catalog/hardware-3d-printing.md) |

모든 분야를 한눈에 비교하려면 [과제별 추천 카탈로그](./catalog/README.md)를 보세요.

## 이 저장소에는 세 가지 상자가 있습니다

| 상자 | 뜻 | 언제 보나요? |
|---|---|---|
| `catalog/` | 쓸 만한 스킬을 일의 종류별로 정리한 메뉴판 | 어떤 스킬을 고를지 모를 때 |
| `catalog/installed-role-stack.md` | 2026-08-22에 관리자의 Claude Code와 Codex 양쪽에서 설치를 확인한 63개 목록 | 검증된 조합과 정확한 출처가 필요할 때 |
| `giftbox/` | `mattpocock/skills`의 엔지니어링 스킬 18개를 원문 파일과 함께 보관한 상자 | 스킬의 실제 설명서와 부속 파일을 읽을 때 |

중요한 차이가 있습니다. **카탈로그에 있다고 모두 설치된 것은 아닙니다.** `A`와 `B`는 추천 우선순위이고 설치 상태가 아닙니다. 또한 63개 설치 기록은 관리자 환경의 스냅샷이므로, 내 컴퓨터의 상태는 직접 확인해야 합니다.

```bash
npx skills list -g --json
```

이 구조를 AI와 개발자 관점에서 정확히 이해하려면 [스킬 허브 구조 설명](./docs/skill-system.md)을 읽으세요.

## 설치하기

### 카탈로그에서 고른 스킬 하나 설치

카탈로그에 적힌 원본 저장소와 정확한 스킬 이름을 명령에 넣습니다.

```bash
npx skills@latest add owner/repository -g --agent claude-code codex --skill exact-skill-name --yes
```

설치 후에는 Claude Code와 Codex에서 새 작업을 열어야 스킬이 확실하게 보입니다.

### 동봉된 Matt Pocock 엔지니어링 묶음 설치

Codex와 호환 에이전트:

```bash
npx skills@latest add mattpocock/skills
```

Claude Code:

```bash
claude plugins install mattpocock-skills
```

동봉된 18개 설명은 [엔지니어링 스킬 허브](./giftbox/INDEX.md)에서 볼 수 있습니다.

## 꼭 기억할 안전 규칙

AI는 다음 작업을 준비하고 미리 보여 줄 수 있지만, 실제 실행 직전에는 사람에게 확인받아야 합니다.

- 메일이나 메시지 보내기
- SNS·블로그에 공개하기
- 광고비, API 크레딧, 구매 비용 쓰기
- 운영 서버에 배포하거나 데이터를 바꾸기
- 프린터·레이저·보드에 파일을 보내고 전원을 넣기
- PCB를 주문하거나 펌웨어를 기록하기

스킬은 설명서입니다. CAD 프로그램, 슬라이서, KiCad, 컴파일러, API 키 같은 실제 도구는 따로 필요할 수 있습니다.

## 문서 안내

- [처음 사용하는 방법](./docs/getting-started.md): 사람을 위한 짧은 실습과 예시
- [스킬 허브 구조 설명](./docs/skill-system.md): 용어, 상태, 문서 우선순위와 AI 선택 규칙
- [AI 작업 지침](./AGENTS.md): Codex와 다른 코딩 에이전트가 따라야 할 저장소 규칙
- [Claude Code 지침](./CLAUDE.md): Claude Code의 진입점과 스킬 라우팅
- [전체 역할별 설치 스택](./catalog/installed-role-stack.md): 63개 검증 기록, 단계별 조합, 승인선, 실행 도구

## 현재 스냅샷과 출처

- `giftbox` 원본: [mattpocock/skills](https://github.com/mattpocock/skills)
- upstream 버전: `1.2.3`
- upstream 커밋: [`5b15a47`](https://github.com/mattpocock/skills/commit/5b15a47f2d7150f545fbcacbfe381787fc0230dc)
- 동기화일: `2026-08-22`
- `giftbox` 수록 범위: `skills/engineering`의 정식 스킬 18개
- 역할별 설치 검증일: `2026-08-22`

제3자 스킬의 저작권과 라이선스는 각 원본 프로젝트를 따릅니다. 이 저장소의 `LICENSE`는 현재 동봉된 upstream 프로젝트의 라이선스와 동기화되어 있습니다.

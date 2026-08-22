---
title: 스킬 허브 구조 설명
document_type:
  - reference
  - explanation
audience:
  - human
  - ai-agent
last_verified: 2026-08-22
---

# 스킬 허브 구조 설명

이 문서는 사람과 AI가 `Skills_for_AwesomeAI`의 문서 상태를 같은 뜻으로 해석하도록 돕는 기준 문서입니다.

## 핵심 개념

| 개념 | 쉬운 뜻 | 이 저장소에서의 의미 |
|---|---|---|
| 에이전트 | 일을 수행하는 AI | Claude Code, Codex와 호환 도구 |
| 스킬 | AI용 작업 설명서 | 보통 `SKILL.md`와 참고 파일·스크립트로 구성 |
| 카탈로그 | 후보 메뉴판 | 과제별 추천과 원본 링크를 모은 `catalog/*.md` |
| 설치 프로필 | 확인된 도구함 사진 | 특정 날짜에 관리자 환경에서 확인한 `installed-role-stack.md` |
| 런타임 | 실제 일을 하는 프로그램 | Node.js, Python, CAD, KiCad, 슬라이서, 컴파일러 등 |

스킬 설치와 런타임 설치는 서로 다른 상태입니다. 스킬 설치가 성공해도 필요한 프로그램·계정·키·장치가 없으면 해당 실행 단계는 진행할 수 없습니다.

## 저장소 지도

```text
README.md
├─ docs/getting-started.md        사람이 따라 하는 첫 실습
├─ docs/skill-system.md           용어·상태·선택 규칙
├─ catalog/README.md              분야별 입구
│  ├─ catalog/*.md                설치 후보 카탈로그
│  └─ installed-role-stack.md     검증된 63개 설치 스냅샷
├─ giftbox/INDEX.md               동봉한 엔지니어링 묶음의 색인
│  └─ mattpocock-engineering/     upstream에서 동기화한 실제 스킬 파일
├─ AGENTS.md                      AI 공통 작업 지침
└─ CLAUDE.md                      Claude Code 진입 지침
```

모든 새 안내 문서는 `README.md`에서 한 번에 열 수 있습니다.

## 문서가 나타내는 상태

AI는 파일 위치만 보고 설치 여부를 추측하면 안 됩니다.

| 상태 ID | 근거 | 뜻 | 말해도 되는 표현 |
|---|---|---|---|
| `CANDIDATE` | `catalog/*.md` | 조사·분류한 설치 후보 | "추천 후보입니다" |
| `INSTALLED_SNAPSHOT` | `catalog/installed-role-stack.md` | 2026-08-22 관리자 환경에서 설치를 검증 | "스냅샷에서 설치가 확인됐습니다" |
| `VENDORED` | `giftbox/**` | 파일 자체를 저장소에 동봉 | "이 저장소에 원문 파일이 들어 있습니다" |
| `LIVE_INSTALLED` | 현재 기기의 `npx skills list -g --json` | 지금 사용하는 기기에 실제 설치됨 | "현재 기기에 설치되어 있습니다" |
| `RUNTIME_READY` | 실행기의 `--version`과 최소 샘플 검증 | 실제 작업 프로그램까지 준비됨 | "이 작업을 실행할 준비가 됐습니다" |

`A`와 `B`는 설치 상태가 아닙니다.

- `A`: 공식 또는 전문 조직이 관리하는 우선 검토 후보
- `B`: 쓸모가 높지만 설치 전에 출처·라이선스·변경 사항을 더 확인할 후보

## 사실 확인 우선순위

현재 기기에 대한 질문에는 아래 순서로 확인합니다.

1. 현재 기기의 실제 명령 출력
2. 원본 저장소의 현재 `SKILL.md`, 라이선스와 설치 안내
3. `catalog/installed-role-stack.md`의 날짜가 붙은 검증 기록
4. 과제별 `catalog/*.md`의 추천 설명
5. `README.md`의 쉬운 요약

이 저장소가 무엇을 동봉했는지 묻는다면 Git으로 추적되는 `giftbox/**` 파일이 기준입니다. upstream 최신 상태를 묻는다면 원본 저장소를 다시 확인해야 합니다.

## AI의 스킬 선택 절차

```text
사용자 목표
  ↓
한 가지 역할과 한 가지 결과를 정함
  ↓
관련 catalog 문서를 읽음
  ↓
주도 스킬 1개 선택
  ↓
현재 기기의 설치 상태 확인
  ├─ 없음 → 원본·권한·라이선스 검토 후 설치 제안 또는 설치
  └─ 있음
       ↓
필요한 런타임과 입력 확인
       ↓
가장 작은 결과 생성
       ↓
검토 스킬 1개로 확인
       ↓
외부 영향이 있으면 승인 게이트에서 멈춤
```

### 선택 규칙

1. 사용자 목표와 직접 맞는 주도 스킬 하나를 고릅니다.
2. 후보가 여러 개면 공식 출처, 좁고 분명한 역할, 현재 설치 상태를 우선합니다.
3. 카탈로그 항목을 설치된 것으로 표현하지 않습니다.
4. 스킬이 없는 문제는 억지로 비슷한 스킬에 맡기지 말고 일반 작업으로 처리하거나 후보를 조사합니다.
5. 결과가 나온 뒤에만 검토 스킬을 하나 추가합니다.
6. 실제 행동은 필요한 런타임, 입력, 비용, 실패 영향을 확인한 뒤 진행합니다.

## 승인 게이트

다음 단계에서는 AI가 초안, 분석, 미리보기, 드라이런까지 진행할 수 있습니다. 실제 실행은 대상·범위·비용·되돌리기 방법을 보여 준 뒤 명시적으로 확인받습니다.

| 게이트 ID | 멈춰야 하는 실제 행동 |
|---|---|
| `EXTERNAL_WRITE` | 메일·메시지 발송, SNS 게시·수정·삭제, CRM 변경 |
| `MONEY` | 광고, 유료 API, 구매, 주문, 구독과 크레딧 사용 |
| `PUBLIC_RELEASE` | 운영 배포, 스토어 제출, 공개 상태 변경 |
| `SENSITIVE_DATA` | 개인정보·재무·미공개 자료의 외부 업로드 |
| `PHYSICAL_ACTION` | 프린터·레이저 가동, 펌웨어 기록, 전원 인가, PCB 주문 |

한 번의 승인은 지정한 대상과 1회 실행에만 적용합니다. 대상·금액·파일·공개 범위가 달라지거나 재시도하면 다시 확인합니다.

## 설치와 확인 인터페이스

특정 스킬 설치:

```bash
npx skills@latest add owner/repository -g --agent claude-code codex --skill exact-skill-name --yes
```

현재 전역 목록 확인:

```bash
npx skills list -g --json
```

에이전트별 확인:

```bash
npx skills list -g --agent claude-code --json
npx skills list -g --agent codex --json
```

전체 전역 업데이트:

```bash
npx skills update -g
```

전체 업데이트는 이 문서의 63개 외에 기존 전역 스킬도 바꿀 수 있습니다. 실행 전 목록을 저장하고 변경된 지침·스크립트·권한·라이선스를 검토해야 합니다.

## 문서를 고칠 때 지켜야 할 불변 조건

- 후보, 설치 스냅샷, 동봉 파일, 현재 기기 상태를 서로 바꾸어 말하지 않습니다.
- 숫자에는 기준일과 근거를 붙입니다.
- 스킬 이름은 코드 서식으로 정확히 기록합니다.
- 제3자 스킬 설명은 원본 링크와 함께 둡니다.
- `giftbox` 파일을 수동으로 고치지 않고 upstream 동기화 절차로 갱신합니다.
- 권한 문구는 초안 작성과 실제 실행을 구분합니다.
- 새 문서는 `README.md`에서 두 번 이내의 클릭으로 도달할 수 있게 연결합니다.

## 관련 문서

- 처음 해보는 사람: [처음 사용하는 방법](./getting-started.md)
- 분야별 후보 찾기: [과제별 추천 카탈로그](../catalog/README.md)
- 검증된 조합과 런타임: [설치된 역할별 스택](../catalog/installed-role-stack.md)
- AI 편집 규칙: [AGENTS.md](../AGENTS.md)

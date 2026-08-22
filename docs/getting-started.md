---
title: 처음 사용하는 방법
document_type: tutorial
audience:
  - first-time-user
  - non-developer
last_verified: 2026-08-22
---

# 처음 사용하는 방법

이 안내를 따라 하면 설치된 스킬을 확인하고, 내 일에 맞는 스킬 하나를 골라 Claude Code나 Codex에 일을 맡길 수 있습니다.

## 먼저 알아둘 세 단어

- **에이전트**: Claude Code나 Codex처럼 파일을 읽고 일을 수행하는 AI입니다.
- **스킬**: AI가 일을 어떤 순서로 해야 하는지 적힌 설명서입니다.
- **실행 도구**: 브라우저, CAD, KiCad, 슬라이서처럼 실제 결과를 만드는 프로그램입니다.

스킬이 있어도 실행 도구가 없으면 일부 단계는 할 수 없습니다. 요리법이 있어도 오븐이 따로 필요한 것과 같습니다.

## 준비물

- Claude Code 또는 Codex
- Git과 Node.js
- 설치 명령을 쓸 때 필요한 npm/npx
- 이 저장소를 열 수 있는 환경

## 1단계: 설치 상태 보기

터미널에서 다음 명령을 실행합니다.

```bash
npx skills list -g --json
```

JSON 목록에 스킬 이름과 `Claude Code`, `Codex`가 보이면 설치 상태를 확인한 것입니다. 이 저장소의 63개 검증 목록과 비교하려면 [설치된 역할별 스택](../catalog/installed-role-stack.md)을 봅니다.

## 2단계: 할 일을 하나만 고르기

[과제별 추천 카탈로그](../catalog/README.md)에서 내 일과 가장 가까운 분야를 고릅니다.

처음에는 스킬을 여러 개 고르지 마세요. **주도 스킬 하나로 결과를 만든 뒤, 검토 스킬 하나를 붙이는 방식**이 가장 이해하기 쉽습니다.

예시:

| 목표 | 첫 주도 스킬 예시 |
|---|---|
| 작은 게임의 재미를 빨리 확인하기 | `prototype-fast` |
| 앱의 API 모양 정하기 | `api-and-interface-design` |
| 고객이 누구인지 정리하기 | `product-marketing` |
| 사업 구조를 한 장에 정리하기 | `business-model` |
| AI 도구 서버 만들기 | `mcp-builder` |
| 출력할 부품의 3D 형상 만들기 | `cad` |

## 3단계: AI에게 그대로 말하기

새 작업을 열고 다음 문장을 붙여 넣습니다.

```text
이 저장소의 AGENTS.md와 [관련 카탈로그 파일]을 먼저 읽어줘.
내 목표는 [원하는 결과]야.
주도 스킬 하나를 골라 가장 작은 결과부터 만들어줘.
시작 전에 필요한 입력과 완료 기준을 쉬운 말로 적어줘.
메일 발송, 공개 게시, 결제, 운영 배포, 장치 작동 직전에는 멈춰서 확인받아줘.
```

정상이라면 AI는 다음 네 가지를 먼저 알려 줍니다.

1. 선택한 스킬 이름
2. 왜 이 스킬이 맞는지
3. 필요한 자료
4. 결과가 끝났다고 판단할 기준

## 분야별 복사 예시

### 게임

```text
catalog/game.md를 읽고 Godot 농장 게임의 재미를 확인할 작은 프로토타입을 만들어줘.
prototype-fast를 주도 스킬로 쓰고, 이번에는 한 가지 핵심 행동만 구현해줘.
```

### 앱·웹

```text
catalog/apps-web.md를 읽고 예약 앱의 API 계약을 설계해줘.
api-and-interface-design을 주도 스킬로 쓰고 요청, 응답, 오류부터 문서화해줘.
```

### SNS 마케팅

```text
catalog/marketing-growth.md를 읽고 내 제품의 고객과 핵심 메시지를 먼저 정리해줘.
product-marketing을 주도 스킬로 쓰고 실제 게시 전에는 반드시 멈춰줘.
```

### 1인 회사 운영

```text
catalog/business-operations.md를 읽고 내 사업을 한 장으로 정리해줘.
business-model을 주도 스킬로 쓰고 모르는 수치는 추측하지 말고 가정으로 표시해줘.
```

### AI 제품

```text
catalog/installed-role-stack.md의 AI 제품·에이전트 개발 순서를 읽어줘.
mcp-builder를 쓰기 전에 사용자 문제, 도구 입력, 실패 조건과 평가 기준부터 정리해줘.
```

### 3D 프린팅·하드웨어

```text
catalog/hardware-3d-printing.md를 읽고 출력할 브래킷의 요구 치수부터 정리해줘.
CAD 생성과 검사는 진행하되 프린터 전송, 예열, 출력 시작은 하지 마.
```

## 스킬이 없을 때 설치하기

카탈로그에 나온 원본 저장소, 정확한 스킬 이름을 사용합니다.

```bash
npx skills@latest add owner/repository -g --agent claude-code codex --skill exact-skill-name --yes
```

설치 뒤 다시 확인합니다.

```bash
npx skills list -g --agent claude-code --json
npx skills list -g --agent codex --json
```

그다음 Claude Code와 Codex에서 새 작업을 엽니다.

## 잘됐는지 확인하기

다음 항목이 모두 맞으면 첫 사용에 성공한 것입니다.

- AI가 사용한 스킬 이름을 말했습니다.
- 필요한 입력과 완료 기준이 보입니다.
- 한 번에 주도 스킬 하나로 시작했습니다.
- 공개·결제·배포·물리 작업 전에 멈추는 조건이 있습니다.
- 실제 실행 도구가 없으면 없는 도구와 준비 방법을 구분해서 말합니다.

## 문제가 생겼을 때

### 설치했는데 스킬을 못 찾습니다

`npx skills list -g --json`으로 이름을 확인하고 AI 작업을 새로 엽니다. 문서에 적힌 이름과 설치된 정확한 이름이 같은지도 봅니다.

### 스킬은 있는데 실행이 안 됩니다

스킬과 실행 도구는 별개입니다. 예를 들어 `cad`에는 Python CAD 환경이, `gcode`에는 슬라이서가, `kicad`에는 KiCad가 필요할 수 있습니다. [런타임 의존성 표](../catalog/installed-role-stack.md#조건부-런타임-의존성)를 확인합니다.

### AI가 권한을 다시 묻습니다

메일 발송, 공개 게시, 결제, 운영 배포, 프린터·보드 작동처럼 밖에 영향을 주는 행동이라면 정상입니다. 초안과 미리보기까지 만든 뒤 실제 실행 한 번의 대상과 범위를 확인하세요.

### 스킬을 너무 많이 골라 결과가 엉킵니다

작업을 새로 열고 이렇게 말합니다.

```text
주도 스킬 하나만 선택해. 첫 결과가 나온 다음에 필요한 검토 스킬 하나만 제안해줘.
```

## 다음에 읽을 문서

- 구조와 문서 우선순위: [스킬 허브 구조 설명](./skill-system.md)
- 분야별 메뉴: [과제별 추천 카탈로그](../catalog/README.md)
- 검증된 63개 조합: [설치된 역할별 스택](../catalog/installed-role-stack.md)
- AI가 따라야 할 규칙: [AGENTS.md](../AGENTS.md)

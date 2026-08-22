# 설치 검증 역할별 스킬 스택

이 문서는 2026-08-22에 새로 글로벌 설치한 63개 스킬을 역할별 실제 업무 순서로 연결한 운영 가이드입니다. 스킬은 초안 작성과 검증을 가속하지만, 외부 발송·공개·비용 발생·실물 장치 동작은 대신 승인하지 않습니다.

## 목적

- 풀스택, AI, 게임, SNS 마케팅, 1인·소규모 기업, 3D 프린팅·하드웨어 업무에서 어떤 스킬을 어떤 순서로 시작할지 정합니다.
- 하나의 작업에는 주도 스킬 하나를 먼저 선택하고, 필요한 검토 스킬만 이어 붙입니다.
- 자동 실행 가능한 작업과 사람의 명시적 승인이 필요한 작업을 분리합니다.
- 설치 상태와 원본 저장소를 재현 가능한 명령으로 확인합니다.

## 실제 설치 검증

검증 기준은 `npx skills list -g --json`의 `name`, `source`, `sourceUrl`, `agents` 필드입니다. 신규 설치 묶음 63개는 출력과 63/63 일치했고, `sourceUrl` 누락은 없었습니다.

| 검증 항목 | 결과 |
|---|---|
| 신규 스킬 이름과 글로벌 설치 항목 매칭 | 63/63 |
| `agents`에 `Claude Code` 포함 | 63/63 |
| `agents`에 `Codex` 포함 | 63/63 |
| 두 에이전트 동시 지원 | 63/63 |
| GitHub `sourceUrl` 확인 | 63/63, 15개 원본 저장소 |

63개 모두의 `agents` 배열은 다음과 같이 같았습니다.

```json
["Antigravity", "Claude Code", "Codex", "Cursor", "Gemini CLI", "GitHub Copilot"]
```

아래 표의 `source` 값은 JSON 출력을 그대로 적었고, 링크는 `.git` 접미사를 제거한 canonical GitHub 저장소 URL입니다. 합계는 63개입니다.

| `source`와 원본 | 수 | 설치된 스킬 |
|---|---:|---|
| [`addyosmani/agent-skills`](https://github.com/addyosmani/agent-skills) | 2 | `api-and-interface-design`, `observability-and-instrumentation` |
| [`aklofas/kicad-happy`](https://github.com/aklofas/kicad-happy) | 6 | `bom`, `datasheets`, `emc`, `jlcpcb`, `kicad`, `spice` |
| [`anthropics/knowledge-work-plugins`](https://github.com/anthropics/knowledge-work-plugins) | 2 | `brand-voice-enforcement`, `guideline-generation` |
| [`anthropics/skills`](https://github.com/anthropics/skills) | 4 | `doc-coauthoring`, `mcp-builder`, `pptx`, `xlsx` |
| [`coreyhaines31/marketingskills`](https://github.com/coreyhaines31/marketingskills) | 14 | `ab-testing`, `ai-seo`, `analytics`, `churn-prevention`, `content-strategy`, `copywriting`, `customer-research`, `launch`, `marketing-loops`, `marketing-plan`, `product-marketing`, `sales-enablement`, `seo-audit`, `social` |
| [`earthtojake/text-to-cad`](https://github.com/earthtojake/text-to-cad) | 6 | `cad`, `cad-viewer`, `dfam-check`, `dxf`, `gcode`, `step-parts` |
| [`gamedev-skills/awesome-gamedev-agent-skills`](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) | 9 | `create-game-assets`, `godot-3d-essentials`, `godot-animation`, `godot-physics`, `itch-publish`, `level-design`, `performance-optimization`, `prototype-fast`, `steam-publish` |
| [`github/awesome-copilot`](https://github.com/github/awesome-copilot) | 2 | `agentic-eval`, `mcp-security-audit` |
| [`jeffallan/claude-skills`](https://github.com/jeffallan/claude-skills) | 1 | `embedded-systems` |
| [`meshy-dev/meshy-3d-agent`](https://github.com/meshy-dev/meshy-3d-agent) | 2 | `meshy-3d-generation`, `meshy-3d-printing` |
| [`phaserjs/phaser`](https://github.com/phaserjs/phaser) | 1 | `game-setup-and-config` |
| [`phuryn/pm-skills`](https://github.com/phuryn/pm-skills) | 8 | `business-model`, `competitor-analysis`, `interview-script`, `north-star-metric`, `outcome-roadmap`, `pricing-strategy`, `product-strategy`, `summarize-interview` |
| [`supabase/agent-skills`](https://github.com/supabase/agent-skills) | 1 | `supabase-postgres-best-practices` |
| [`vercel-labs/agent-skills`](https://github.com/vercel-labs/agent-skills) | 3 | `vercel-composition-patterns`, `vercel-react-best-practices`, `web-design-guidelines` |
| [`wshobson/agents`](https://github.com/wshobson/agents) | 2 | `kpi-dashboard-design`, `startup-financial-modeling` |
| **합계** | **63** | |

## 역할별 단계별 업무와 스킬

### 풀스택 개발

| 단계 | 업무 | 주도·보조 스킬 | 완료 기준 |
|---:|---|---|---|
| 1 | 문제, 사용자, 범위, 성공 지표 정리 | `product-strategy` → `outcome-roadmap` | 가장 작은 사용자 가치 단위와 수용 조건이 명확함 |
| 2 | API와 모듈 경계 설계 | `api-and-interface-design` | 요청·응답, 오류, 버전 정책, 소유 경계가 문서화됨 |
| 3 | 데이터 모델과 접근 제어 설계 | `supabase-postgres-best-practices` | 스키마, migration, index, RLS와 검증 계획이 있음 |
| 4 | React 구조와 UI 규칙 구현 | `vercel-composition-patterns` → `web-design-guidelines` | 컴포넌트 계약과 접근성 점검이 통과함 |
| 5 | 데이터 로딩과 성능 개선 | `vercel-react-best-practices` | 측정 가능한 병목과 변경 전후 근거가 있음 |
| 6 | 외부 서비스 도구화 | `mcp-builder` | 최소 도구 집합, 입력 스키마, 오류 처리, 평가가 있음 |
| 7 | 운영 신호와 보안 검토 | `observability-and-instrumentation` → `mcp-security-audit` | 로그·메트릭·추적과 비밀값·주입·버전 점검이 통과함 |
| 8 | 품질 회귀 검증 | `agentic-eval` | rubric, 테스트 사례, 반복 상한, 중단 조건이 기록됨 |

### AI 제품·에이전트 개발

| 단계 | 업무 | 주도·보조 스킬 | 완료 기준 |
|---:|---|---|---|
| 1 | 사용자 문제와 평가할 결과 정의 | `customer-research` → `product-strategy` | 실제 입력 사례와 실패 사례가 평가 세트에 포함됨 |
| 2 | 품질 rubric과 비용·반복 상한 설계 | `agentic-eval` | 합격 기준, 최대 반복 수, 사람이 검토할 조건이 있음 |
| 3 | 모델과 외부 서비스의 인터페이스 설계 | `api-and-interface-design` | 도구 호출 계약, timeout, retry, idempotency가 정해짐 |
| 4 | MCP 서버 구현 | `mcp-builder` | 최소 권한 도구, 구조화된 출력, 오류 메시지가 동작함 |
| 5 | MCP 공격면 감사 | `mcp-security-audit` | hardcoded secret, shell injection, unpinned dependency가 없음 |
| 6 | 제품 UI와 저장소 연결 | `vercel-composition-patterns`, `vercel-react-best-practices`, `supabase-postgres-best-practices` | 모델 실패와 재시도 상태까지 UI·DB에 반영됨 |
| 7 | 운영 관측과 출시 학습 | `observability-and-instrumentation` → `analytics` → `ab-testing` | 품질·지연·비용 지표와 실험 중단 조건이 연결됨 |

### 게임 개발

| 단계 | 업무 | 주도·보조 스킬 | 완료 기준 |
|---:|---|---|---|
| 1 | 한 가지 재미 가설을 플레이 가능하게 축소 | `prototype-fast` | 제한 시간 안에 keep/kill 판단이 가능한 빌드가 있음 |
| 2 | 엔진 프로젝트 설정 | `game-setup-and-config` | Phaser 4 설정 또는 선택한 엔진의 실행 기준이 재현됨 |
| 3 | 레벨 동선, 페이싱, 조우 설계 | `level-design` | critical path와 난이도 곡선을 실제 플레이로 확인함 |
| 4 | 에셋 방향과 임포트 규칙 수립 | `create-game-assets` | style bible, 이름·크기·포맷 규칙, 누락 목록이 있음 |
| 5 | Godot 3D 장면 구현 | `godot-3d-essentials` | Godot 4.7 장면, 카메라, 조명, 환경이 실행됨 |
| 6 | 상호작용과 움직임 구현 | `godot-physics` → `godot-animation` | 충돌·레이·상태 전환과 애니메이션이 플레이에서 검증됨 |
| 7 | 프로파일 기반 최적화 | `performance-optimization` | frame budget과 CPU/GPU 병목의 변경 전후 수치가 있음 |
| 8 | 배포 패키지와 스토어 준비 | `itch-publish` 또는 `steam-publish` | 비공개 채널 검증 완료, 공개 전환은 승인 대기 상태임 |

### SNS 마케팅

| 단계 | 업무 | 주도·보조 스킬 | 완료 기준 |
|---:|---|---|---|
| 1 | 고객 언어와 구매 맥락 수집 | `customer-research` | 출처가 있는 pain, JTBD, objection 묶음이 있음 |
| 2 | ICP, 포지셔닝, 핵심 메시지 고정 | `product-marketing` | 한 문장 가치 제안과 금지 표현이 공유 원장에 있음 |
| 3 | 브랜드 음성 만들고 적용 | `guideline-generation` → `brand-voice-enforcement` | 예시·금칙어·채널별 톤과 검수 기준이 있음 |
| 4 | 채널과 콘텐츠 체계 설계 | `marketing-plan` → `content-strategy` | 목표, 채널, 주제 축, 편집 일정, 예산 상한이 있음 |
| 5 | 게시물과 전환 카피 제작 | `social` → `copywriting` | 플랫폼별 초안, CTA, 소재 변형이 승인 대기 상태임 |
| 6 | 검색 발견성 점검 | `seo-audit` → `ai-seo` | 기술 SEO와 AI 답변 인용 가능성의 수정 목록이 있음 |
| 7 | 출시와 영업 연결 | `launch` → `sales-enablement` | 채널별 일정, 세일즈 자료, 담당자, rollback 문안이 있음 |
| 8 | 측정과 반복 개선 | `analytics` → `ab-testing` → `marketing-loops` | 이벤트, 가설, 표본·기간, 비용·재시도 상한이 정해짐 |

### 1인·소규모 기업 운영

| 단계 | 업무 | 주도·보조 스킬 | 완료 기준 |
|---:|---|---|---|
| 1 | 시장과 고객 인터뷰 준비 | `competitor-analysis` → `interview-script` → `summarize-interview` | 경쟁 근거와 반복되는 고객 신호가 분리돼 있음 |
| 2 | 사업과 제품 선택 | `business-model` → `product-strategy` | 고객, 가치, 채널, 수익, 하지 않을 일이 명확함 |
| 3 | 가격과 수익성 가설 수립 | `pricing-strategy` | 단위 경제성, 패키지, 할인 원칙, 검증 계획이 있음 |
| 4 | 성과 중심 실행 순서 정리 | `outcome-roadmap` → `north-star-metric` | outcome과 선행 지표가 각 작업에 연결됨 |
| 5 | 현금과 KPI 운영판 작성 | `startup-financial-modeling` → `kpi-dashboard-design` → `xlsx` | runway, 시나리오, 지표 정의와 계산식이 검증됨 |
| 6 | 의사결정·제안·발표 자료 작성 | `doc-coauthoring` → `pptx` | 독자 검토를 거친 편집 가능한 원본이 있음 |
| 7 | 획득과 전환 운영 | `marketing-plan`, `product-marketing`, `copywriting`, `sales-enablement` | 메시지와 세일즈 단계가 같은 고객 정의를 사용함 |
| 8 | 유지와 재구매 개선 | `churn-prevention` → `analytics` | 이탈 신호, 개입 조건, 개인정보 취급 경계가 있음 |

### 3D 프린팅·하드웨어

| 단계 | 업무 | 주도·보조 스킬 | 완료 기준 |
|---:|---|---|---|
| 1 | 요구 치수와 구매 부품 확인 | `step-parts` → `datasheets` → `bom` | 치수·MPN·수량·대체품과 출처가 기록됨 |
| 2 | 기구 형상 생성 | `cad` 또는 `dxf` | STEP 우선 원본 또는 검증 가능한 DXF 생성 소스가 있음 |
| 3 | 형상 검토와 제조성 점검 | `cad-viewer` → `dfam-check` | 치수·간섭·벽 두께·오버행·방향 판단 근거가 있음 |
| 4 | 생성형 3D 모델 제작 | `meshy-3d-generation` | 외부 전송 범위와 크레딧 상한 승인 후 결과를 로컬 저장함 |
| 5 | 출력용 Meshy 파이프라인 | `meshy-3d-printing` | slicer 감지, 무료 analyze, 조건부 repair와 비용 승인이 끝남 |
| 6 | slicing과 정적 검증 | `gcode` | 실제 printer profile로 dry-run·검증한 G-code가 있음 |
| 7 | 회로 설계 검토 | `kicad` → `datasheets` → `bom` | ERC/DRC, net, footprint, power tree와 부품 근거가 확인됨 |
| 8 | 회로 동작과 EMC 사전 검증 | `spice` → `emc` | simulator 결과와 실험실에서만 확인 가능한 항목이 분리됨 |
| 9 | 펌웨어 구현·검증 | `embedded-systems` | 대상 MCU·SDK·보드에서 build와 테스트가 통과함 |
| 10 | 제조 파일 준비 | `jlcpcb` | Gerber, BOM, CPL, DFM 검토 완료, 실제 주문은 승인 대기 상태임 |

## 기본 시작 순서

새 작업은 다음 순서를 기본값으로 사용합니다.

1. 역할 하나와 해결할 사용자 문제 하나를 고릅니다.
2. 해당 역할 표의 첫 스킬로 범위, 성공 지표, 수용 조건을 적습니다.
3. 가장 작은 사용자 가치 단위만 구현합니다.
4. 역할별 검증 스킬로 결과와 실패 경로를 확인합니다.
5. 외부 시스템, 비용, 개인정보, 공개 상태, 실물 장치가 관련되면 승인 게이트에서 멈춥니다.
6. 승인 후 한 번만 실행하고 결과, 비용, 대상, 시간, rollback 정보를 감사 로그에 남깁니다.
7. 다음 반복에서는 측정값을 보고 범위를 늘리거나 중단합니다.

여러 스킬을 한꺼번에 호출하기보다 `주도 스킬 1개 → 산출물 확인 → 검토 스킬 1개` 순서가 맥락 충돌과 불필요한 자동화를 줄입니다.

## 승인 게이트

다음 작업은 초안·분석·dry-run까지 자동으로 진행할 수 있지만, 실행 직전에는 대상, 범위, 비용, 되돌리기 방법을 보여 주고 명시적 승인을 받아야 합니다.

| 영역 | 승인 없이 가능한 범위 | 반드시 승인받을 실행 |
|---|---|---|
| 메일·메시지 | 초안, 수신자 후보, 제목·본문 검수 | 실제 발송, 예약 발송, 대량 발송, 첨부파일 전송 |
| 게시 | 콘텐츠 초안, 미리보기, 게시 일정 제안 | SNS·블로그·커뮤니티 공개, 수정·삭제, 댓글·DM 게시 |
| 광고 | 캠페인 구조, 카피·소재 초안, 예산 시뮬레이션 | 캠페인 생성·활성화, 예산·입찰 변경, 결제·광고비 지출 |
| CRM | 필드 설계, import 미리보기, 중복 분석 | 고객 데이터 import/export, 병합·삭제, 상태 일괄 변경, 연락 실행 |
| 배포 | 로컬 build/test, preview, migration 계획 | production 배포, DNS·환경 변수 변경, 운영 데이터 migration, rollback 실행 |
| 스토어 | 패키징, 메타데이터, 비공개 채널 체크리스트 | Steam·itch.io 업로드, build live 전환, 심사 제출, 가격·출시일·공개 상태 변경 |
| Meshy | 로컬 prompt·파일 준비, 예상 크레딧 계산 | prompt·이미지·API key를 `api.meshy.ai`로 전송, 유료 생성·texture·repair·multicolor 요청 |
| 3D 프린터 | mesh 검사, slicer dry-run, G-code 정적 검증 | 프린터로 파일 전송, 예열, 출력 시작·중지, 원격 장치 제어 |
| 펌웨어·전원 | compile, static analysis, 연결 계획 | MCU flash·erase·reset, debug probe 연결, bench supply·배터리·모터 전원 인가 |
| PCB 제조 | Gerber/BOM/CPL 생성과 DFM 검토 | 제조사 업로드, 부품 대체 확정, 견적 결제, PCB·stencil·조립 주문 |

Meshy 승인은 전송할 입력, 실행할 API 단계, 최대 크레딧을 한 묶음으로 제한합니다. 추가 repair나 multicolor 단계가 승인 상한을 넘으면 다시 승인받습니다. 실물 장치 작업은 비상 중단 방법과 사람이 현장에 있는지까지 확인합니다.

## 조건부 런타임 의존성

스킬 설치는 아래 도구, 계정, API key, 장치 드라이버를 자동으로 설치하지 않습니다. 실제 작업에 필요한 행만 preflight에서 확인합니다.

| 작업군 | 필요할 때만 준비할 항목 |
|---|---|
| 설치·업데이트 | Node.js, npm/npx, Git, GitHub 네트워크 접근 |
| React·Phaser·MCP TypeScript | 프로젝트가 정한 Node.js와 package manager, Phaser 4 또는 MCP TypeScript SDK, browser/build 도구 |
| MCP Python·AI 평가 | 프로젝트 Python 환경, FastMCP/Pydantic 등 선택한 SDK, 호출할 모델·서비스의 credential과 비용 상한 |
| Postgres·Supabase | 접근 가능한 Postgres, 필요 시 Supabase CLI, migration·backup·RLS 테스트 환경 |
| Godot | Godot 4.7과 대상 프로젝트, export template은 실제 export 시에만 필요 |
| itch.io·Steam | itch.io 계정과 `butler`, 또는 Steamworks partner 계정·Steamworks SDK·`steamcmd`; 업로드·공개는 승인 대상 |
| PPTX | Node.js와 `pptxgenjs`; 검증·렌더링 시 Python 패키지, LibreOffice, Poppler가 필요할 수 있음 |
| XLSX | Python과 `openpyxl`, `pandas`, `markitdown`; 수식 재계산·검증 시 LibreOffice |
| CAD·DXF | 활성 Python 환경과 스킬 번들 도구; 생성 시 `build123d`/CAD toolchain, DXF 시 `ezdxf`가 필요할 수 있음 |
| DfAM | Python, `trimesh`, `numpy`, `rtree` |
| G-code | Python, 실제 printer profile, OrcaSlicer·PrusaSlicer·CuraEngine 중 지원 CLI; GLB/GLTF/PLY 변환에는 `trimesh`가 추가로 필요할 수 있음 |
| Meshy | Python 3, `requests`, `MESHY_API_KEY`, `https://api.meshy.ai` 접근; 3D 출력 handoff에는 호환 slicer |
| KiCad·SPICE·EMC | Python 3.10+, KiCad 5~10 프로젝트; `spice`에는 ngspice·LTspice·Xyce 중 하나, `emc`의 SPICE 강화 검사는 선택 사항 |
| Embedded | 대상 MCU의 SDK/compiler, board support package, flash/debug 도구와 드라이버; 전원·flash는 승인 대상 |
| 마케팅·PM | 문서 초안은 추가 runtime 없이 가능; 실데이터 조회·게시·광고·CRM에는 해당 서비스 연결과 최소 권한 credential이 필요 |

의존성이 없으면 해당 단계를 건너뛰거나 설치 방법만 제안합니다. 시스템 전역 설치, 유료 계정 생성, credential 저장은 별도 승인 없이 수행하지 않습니다.

## 확인과 업데이트 명령

현재 글로벌 설치 상태를 JSON으로 다시 확인합니다.

```bash
npx skills list -g --json
```

Claude Code 또는 Codex 항목만 확인할 수도 있습니다.

```bash
npx skills list -g --agent claude-code --json
npx skills list -g --agent codex --json
```

특정 스킬만 업데이트한 뒤 목록과 diff를 다시 검증하는 방식을 권장합니다.

```bash
npx skills update -g <skill-name>
npx skills list -g --json
```

모든 글로벌 스킬을 한 번에 업데이트하려면 다음 명령을 사용합니다.

```bash
npx skills update -g
```

`update -g`는 이 문서의 63개뿐 아니라 기존 글로벌 스킬도 함께 갱신할 수 있습니다. 실행 전 현재 JSON을 보관하고, 변경된 `SKILL.md`, scripts, 권한 요구, runtime 의존성, license를 검토한 뒤 역할별 최소 smoke test를 다시 실행합니다.

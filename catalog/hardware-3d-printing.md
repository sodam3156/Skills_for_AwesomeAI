# 하드웨어·3D 프린팅

요구 정의부터 기구 설계, 전자 설계, 제조 인계까지를 검증 가능한 순서로 정리했습니다. 아래 이름과 출처는 `2026-08-22`에 `npx skills list -g --json`으로 실제 전역 설치를 확인한 항목입니다.

- `A`: 설계·검증·제조 인계의 핵심 단계에 쓰는 우선 검토 스킬
- `B`: 특정 형식, 외부 서비스 또는 전문 영역을 보강하는 스킬

| 단계 | 우선 | 스킬 | 적합한 과제 | 원본 |
|---|---|---|---|---|
| 요구 | A | `doc-coauthoring` | 기능·치수·공차·환경·수용 조건을 설계 브리프와 명세로 합의 | [anthropics/skills](https://github.com/anthropics/skills) |
| 요구 | A | `product-strategy` | 대상 사용자, 가치, 비용, 트레이드오프와 성공 지표를 제품 요구에 연결 | [phuryn/pm-skills](https://github.com/phuryn/pm-skills) |
| CAD | A | `cad` | 자연어·도면·참조 이미지에서 STEP-first 파라메트릭 부품과 조립체 생성·검증 | [earthtojake/text-to-cad](https://github.com/earthtojake/text-to-cad) |
| CAD | B | `cad-viewer` | STEP·STL·3MF·DXF 등을 로컬 뷰어에서 시각 검토하고 리뷰 링크 제공 | [earthtojake/text-to-cad](https://github.com/earthtojake/text-to-cad) |
| DfAM | A | `dfam-check` | FDM·SLS·SLA/DLP·금속 PBF·MJF별 벽 두께, 오버행, 지지대와 방향성 점검 | [earthtojake/text-to-cad](https://github.com/earthtojake/text-to-cad) |
| DXF·G-code·STEP 부품 | A | `dxf` | 레이저·플라즈마·워터젯·패널용 2D DXF 생성과 검증 | [earthtojake/text-to-cad](https://github.com/earthtojake/text-to-cad) |
| DXF·G-code·STEP 부품 | A | `gcode` | 실제 슬라이서 CLI를 이용한 FDM G-code 생성, 드라이런과 정적 검증 | [earthtojake/text-to-cad](https://github.com/earthtojake/text-to-cad) |
| DXF·G-code·STEP 부품 | B | `step-parts` | 표준 체결품·모터·보드·커넥터의 canonical STEP 검색, 다운로드와 checksum 검증 | [earthtojake/text-to-cad](https://github.com/earthtojake/text-to-cad) |
| AI 3D | B | `meshy-3d-generation` | Meshy API로 text/image-to-3D, 텍스처, 리깅과 애니메이션 생성 | [meshy-dev/meshy-3d-agent](https://github.com/meshy-dev/meshy-3d-agent) |
| AI 3D | B | `meshy-3d-printing` | Meshy 출력의 수리·멀티컬러·3MF·슬라이서 인계와 출력 준비 | [meshy-dev/meshy-3d-agent](https://github.com/meshy-dev/meshy-3d-agent) |
| 펌웨어 | B | `embedded-systems` | STM32·ESP32·FreeRTOS·bare-metal 드라이버, 인터럽트, DMA, 전력·타이밍 최적화 | [jeffallan/claude-skills](https://github.com/jeffallan/claude-skills) |
| 회로·PCB 검증 | A | `kicad` | KiCad 회로도·PCB·Gerber·DRC/ERC·DFM·전원 트리 분석과 제조 전 리뷰 | [aklofas/kicad-happy](https://github.com/aklofas/kicad-happy) |
| 회로·PCB 검증 | A | `datasheets` | 부품 PDF에서 핀·전기 특성·토폴로지를 구조화해 검증 근거로 사용 | [aklofas/kicad-happy](https://github.com/aklofas/kicad-happy) |
| 회로·PCB 검증 | A | `bom` | KiCad 속성을 기준으로 MPN·수량·비용·소싱·주문 파일 수명주기 관리 | [aklofas/kicad-happy](https://github.com/aklofas/kicad-happy) |
| 회로·PCB 검증 | A | `spice` | KiCad에서 찾은 아날로그 서브회로의 testbench 생성과 SPICE 검증 | [aklofas/kicad-happy](https://github.com/aklofas/kicad-happy) |
| 회로·PCB 검증 | A | `emc` | PCB의 EMC 사전 적합성 위험 분석과 시험 계획 작성 | [aklofas/kicad-happy](https://github.com/aklofas/kicad-happy) |
| 제조 | A | `jlcpcb` | JLCPCB용 Gerber·BOM·CPL·조립 제약과 발주 준비 | [aklofas/kicad-happy](https://github.com/aklofas/kicad-happy) |

추천 흐름: 요구 명세 → `cad` → `cad-viewer` → `dfam-check` → 목적에 따라 `dxf`·`gcode`·`step-parts` → 필요할 때 Meshy 분기 → `embedded-systems` → `datasheets` → `kicad` → `spice` → `emc` → `bom` → `jlcpcb`. AI 3D는 STEP-first 기구 설계를 대체하는 필수 단계가 아니라 콘셉트·유기 형상·소비자 제품에 맞는 선택 분기입니다.

## 스킬 설치와 런타임 준비는 별개

전역 스킬은 설치되어 있지만 현재 PATH 검사에서는 아래 실행기가 확인되지 않았습니다. 스킬은 절차·스크립트·검증 규칙을 제공할 뿐, CAD/EDA/슬라이서/컴파일러 자체를 설치하지 않습니다.

| 런타임 계열 | 현재 PATH 상태 | 별도 준비 예시 |
|---|---|---|
| CAD 생성·검증 | `cad` CLI 도움말은 응답하지만 활성 Python에 `build123d` 없음 | 프로젝트 전용 환경에 `skills/cad/requirements.txt`의 고정 의존성 설치 후 샘플 STEP 생성 검증 |
| DfAM | 활성 Python에 `numpy`, `trimesh`, `rtree` 없음 | 전용 환경에 세 패키지를 설치하고 샘플 mesh 측정 확인 |
| Meshy | 활성 Python에 `requests` 없음, `MESHY_API_KEY` 미설정 | 전용 환경에 `requests` 설치; API 사용 시에만 Pro 계정·키·크레딧 상한 준비 |
| KiCad | `kicad-cli` 없음 | KiCad 설치 후 CLI 경로 등록 |
| SPICE | `ngspice` 없음 | ngspice 또는 스킬이 지원하는 simulator 설치·경로 등록 |
| 슬라이서 | PrusaSlicer, Cura/CuraEngine, SuperSlicer, Bambu Studio, OrcaSlicer CLI 없음 | 대상 프린터와 검증된 profile에 맞는 slicer 설치 |
| Embedded toolchain | PlatformIO/pio, Arduino CLI, ARM/AVR GCC, Zephyr `west`, ESP-IDF `idf.py` 없음 | 대상 MCU·SDK에 맞는 compiler, SDK, programmer/debugger 준비 |

따라서 준비 완료 기준을 두 개로 관리합니다: **스킬 설치 확인**과 **런타임 `--version`·샘플 빌드 확인**. 둘 중 하나만 통과하면 생성·시뮬레이션·슬라이싱·펌웨어 빌드가 가능하다고 간주하지 않습니다.

## 승인 게이트

로컬 생성·정적 분석·렌더·드라이런은 먼저 진행할 수 있지만, 다음 경계를 넘기 전에는 대상과 실패 영향을 제시해 명시적 승인을 받습니다.

| 게이트 | 반드시 승인받을 행동 | 승인 전에 가능한 작업 |
|---|---|---|
| 외부 비용 | Meshy 유료 크레딧 사용, 부품 구매, PCB·스텐실·가공 발주, 재료를 소비하는 출력 | 견적·BOM 비교, 비용·재시도 상한, 무료 로컬 대안 정리 |
| 데이터 전송 | 프롬프트·참조 이미지·CAD, Gerber·BOM·CPL, 독점 회로와 부품 정보를 Meshy·step.parts·제조사 등 외부 서비스에 전송 | 로컬 검증, 비식별화·최소화, 전송 파일·수신처·보존 조건 목록 작성 |
| 물리 행동 | 프린터·CNC·레이저 가동, G-code 전송·출력 시작, MCU flashing, 전원 인가, PCB 주문 확정 | G-code 정적 검사와 드라이런, DRC/ERC·SPICE·EMC 검토, 장비 profile·원점·한계·비상 정지 확인 |

승인은 특정 파일 버전, 장비, profile, 수량, 금액과 1회 실행에만 적용합니다. 파일·재료·장비·수량이 바뀌거나 재시도하면 다시 승인받습니다. `dfam-check`, `emc`, 시뮬레이션 결과는 위험을 줄이는 근거이지 제조 적합성·규제 준수·현장 안전 보증이 아닙니다.

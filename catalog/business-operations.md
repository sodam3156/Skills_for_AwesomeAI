# 비즈니스·운영

고객 발견부터 출시까지, 의사결정 산출물을 다음 단계의 입력으로 넘기기 좋은 순서로 정리했습니다. 아래 이름과 출처는 `2026-08-22`에 `npx skills list -g --json`으로 실제 전역 설치를 확인한 항목입니다.

- `A`: 단계의 핵심 산출물을 만드는 우선 검토 스킬
- `B`: 특정 채널·분석·운영을 보강하는 전문 스킬

| 단계 | 우선 | 스킬 | 적합한 과제 | 원본 |
|---|---|---|---|---|
| 발견 | A | `interview-script` | 편향을 줄인 JTBD 고객 인터뷰 질문과 진행 순서 설계 | [phuryn/pm-skills](https://github.com/phuryn/pm-skills) |
| 발견 | A | `summarize-interview` | 인터뷰 원문을 JTBD·만족 신호·후속 행동으로 구조화 | [phuryn/pm-skills](https://github.com/phuryn/pm-skills) |
| 발견 | A | `competitor-analysis` | 직접 경쟁사, 강·약점, 차별화 기회 비교 | [phuryn/pm-skills](https://github.com/phuryn/pm-skills) |
| 발견 | B | `customer-research` | VOC, 설문, 지원 티켓, 리뷰와 커뮤니티 자료의 통합 분석 | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) |
| 전략 | A | `business-model` | 가치 제안부터 수익원·비용 구조까지 Business Model Canvas 작성 | [phuryn/pm-skills](https://github.com/phuryn/pm-skills) |
| 전략 | A | `product-strategy` | 비전·세그먼트·트레이드오프·역량·방어력을 잇는 제품 전략 | [phuryn/pm-skills](https://github.com/phuryn/pm-skills) |
| 로드맵·지표 | A | `outcome-roadmap` | 기능 목록을 사용자·사업 성과 중심 로드맵으로 전환 | [phuryn/pm-skills](https://github.com/phuryn/pm-skills) |
| 로드맵·지표 | A | `north-star-metric` | North Star Metric과 3~5개 입력 지표 정의 | [phuryn/pm-skills](https://github.com/phuryn/pm-skills) |
| 로드맵·지표 | A | `kpi-dashboard-design` | KPI 정의, 시각화, 계산 일관성과 운영 대시보드 설계 | [wshobson/agents](https://github.com/wshobson/agents) |
| 로드맵·지표 | B | `analytics` | 이벤트·전환·UTM 추적 계획과 측정 체계 감사 | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) |
| 가격·재무 | A | `pricing-strategy` | 가격 모델, 지불 의향, 경쟁 가격과 가격 변경 시나리오 분석 | [phuryn/pm-skills](https://github.com/phuryn/pm-skills) |
| 가격·재무 | A | `startup-financial-modeling` | 3~5년 매출·비용·현금흐름·런웨이와 시나리오 모델 작성 | [wshobson/agents](https://github.com/wshobson/agents) |
| 가격·재무 | A | `xlsx` | 계산식·가정·시나리오가 남는 편집 가능한 재무·운영 워크북 생성 | [anthropics/skills](https://github.com/anthropics/skills) |
| 문서·브랜드 | A | `doc-coauthoring` | 제안서·명세·의사결정 문서를 맥락 수집부터 독자 검증까지 공동 작성 | [anthropics/skills](https://github.com/anthropics/skills) |
| 문서·브랜드 | A | `pptx` | 피치·영업·보고 자료를 편집 가능한 발표 파일로 생성·검증 | [anthropics/skills](https://github.com/anthropics/skills) |
| 문서·브랜드 | A | `guideline-generation` | 문서·통화·리서치 자료에서 브랜드 보이스 가이드 생성 | [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) |
| 문서·브랜드 | A | `brand-voice-enforcement` | 기존 브랜드 가이드를 제안서·세일즈·마케팅 콘텐츠에 적용 | [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) |
| 출시 | B | `product-marketing` | ICP·포지셔닝·핵심 메시지를 재사용 가능한 제품 마케팅 맥락으로 정리 | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) |
| 출시 | B | `launch` | 베타·기능 공개·Product Hunt·GTM 일정과 체크리스트 설계 | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) |
| 출시 | B | `marketing-plan` | 예산·팀·단계에 맞춘 AARRR 기반 실행 계획 수립 | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) |
| 출시 | B | `sales-enablement` | 원페이지, 데모 스크립트, 반론 대응, 영업 플레이북 제작 | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) |

추천 흐름: `interview-script` → `summarize-interview` → `business-model` → `product-strategy` → `outcome-roadmap` → `north-star-metric` → `pricing-strategy` → `startup-financial-modeling`·`xlsx` → `doc-coauthoring`·`pptx` → `product-marketing` → `launch`. 조사와 실행 범위에 따라 같은 단계의 보강 스킬을 붙입니다.

## 승인 게이트

스킬은 분석·초안·로컬 산출물까지만 자율적으로 진행하고, 다음 행동 직전에는 대상과 범위를 제시해 명시적 승인을 받습니다.

| 게이트 | 반드시 승인받을 행동 | 승인 전에 가능한 작업 |
|---|---|---|
| 외부 비용 | 광고·유료 API·SaaS 구독·외주·구매·행사 예약 등 결제가 발생하는 실행 | 대안 비교, 예산안, 비용 상한과 중단 조건 작성 |
| 데이터 전송 | 고객 인터뷰, 개인정보, 재무자료, 미공개 전략·브랜드 자료를 외부 API·SaaS·클라우드에 업로드 | 로컬 분석, 비식별화·최소화, 전송 파일·수신처·보존 조건 목록 작성 |
| 물리·대외 행동 | 고객 연락, 이메일·캠페인 발송, 공개 게시, 오프라인 발주·배송처럼 사람이나 현실 세계에 영향을 주는 실행 | 메시지 초안, 대상 목록, 드라이런, 취소·롤백 절차 준비 |

한 번의 승인은 해당 대상·금액·데이터·실행에만 적용합니다. 재시도, 예산 증가, 수신처 변경 또는 공개 범위 확대에는 다시 승인받습니다.

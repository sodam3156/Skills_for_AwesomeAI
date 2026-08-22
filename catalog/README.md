# 과제별 추천 스킬 카탈로그

Claude Code, Codex 및 호환 에이전트에서 쓸 수 있는 스킬을 실제 과제 기준으로 묶은 선별 목록입니다.

## 분류

| 과제 | 이런 때 사용 | 목록 |
|---|---|---|
| 게임 | Godot·Unity·웹 게임·멀티플레이·게임 시스템 | [게임 개발](./game.md) |
| 앱·웹 | 프론트엔드·모바일·AI 앱·성능·UI 구현 | [앱·웹 개발](./apps-web.md) |
| 기획서·업무 문서 | PRD·제품 기획·회의록·PPT·문제 분석 | [기획서·업무 문서](./planning-docs.md) |
| 디자인·콘텐츠 | UI 콘셉트·이미지·다이어그램·영상 | [디자인·콘텐츠](./design-content.md) |
| 데이터·리서치 | 시장 조사·데이터 분석·대시보드·근거 조사 | [데이터·리서치](./data-research.md) |
| 자동화·에이전트 | 브라우저·GitHub·멀티에이전트·스킬 제작 | [자동화·에이전트](./automation-agents.md) |
| 품질·보안·운영 | 테스트·보안 리뷰·CI 감사·배포 | [품질·보안·운영](./quality-security-ops.md) |
| 마케팅·성장 | 카피·콘텐츠·SEO·GTM·앱 스토어 | [마케팅·성장](./marketing-growth.md) |

## 선별 기준

- 수집 기준일: `2026-08-22`
- 출처: [Claude Skills Hub 한국어 디렉터리](https://claudeskills.info/ko/) 및 공개 검색 API
- `skill` 유형과 높은 신뢰도 항목 우선
- Anthropic, OpenAI, GitHub, Microsoft, Vercel, Expo, Trail of Bits 등 공식·전문 저장소 우선
- 설치 수·GitHub 활동·업무 재사용성을 참고하되 단순 인기순으로만 고르지 않음
- 기존 `giftbox`에 포함된 Matt Pocock 엔지니어링 스킬과 역할이 완전히 겹치는 항목은 최소화

## 우선순위 표기

- `A`: 공식 또는 전문 조직이 관리하며 바로 검토할 가치가 높은 후보
- `B`: 활용도가 높은 커뮤니티 스킬. 설치 전 라이선스와 최근 변경 확인

## 설치 예시

```bash
npx skills@latest add owner/repository
```

설치 도구에서 필요한 스킬만 선택합니다. 개별 저장소가 별도 설치법을 제공하면 그 안내를 우선합니다.

> 이 카탈로그는 발견과 비교를 위한 링크 모음입니다. 제3자 스킬 원문은 복제하지 않았으며, 설치 전 `SKILL.md`, 권한 요구, 스크립트, 라이선스를 직접 확인해야 합니다.

# 품질·보안·운영

| 우선 | 스킬 | 적합한 과제 | 원본 |
|---|---|---|---|
| A | `webapp-testing` | 실제 브라우저 기반 웹앱 기능·회귀·UX 테스트 | [anthropics/skills](https://github.com/anthropics/skills) |
| A | `playwright-cli` | Playwright CLI 기반 E2E·스크린샷·상호작용 검증 | [microsoft/playwright-cli](https://github.com/microsoft/playwright-cli) |
| A | `security-best-practices` | Python·JavaScript/TypeScript·Go 보안 설계 및 리뷰 | [openai/skills](https://github.com/openai/skills) |
| A | `differential-review` | diff·PR의 보안 회귀, 영향 범위, 테스트 커버리지 검토 | [trailofbits/skills](https://github.com/trailofbits/skills) |
| A | `agentic-actions-auditor` | AI 에이전트를 호출하는 GitHub Actions의 주입·권한 위험 감사 | [trailofbits/skills](https://github.com/trailofbits/skills) |
| A | `netlify-deploy` | Netlify CLI 기반 프리뷰·프로덕션 배포 | [openai/skills](https://github.com/openai/skills) |

추천 조합: 기능 검증은 `webapp-testing` 또는 `playwright-cli`, 배포 전 보안은 `security-best-practices`와 `differential-review`, AI CI는 `agentic-actions-auditor`를 추가합니다.

# 자동화·에이전트

| 우선 | 스킬 | 적합한 과제 | 원본 |
|---|---|---|---|
| A | `automate-this` | 화면 녹화에서 반복 절차를 추출해 자동화 스크립트로 전환 | [github/awesome-copilot](https://github.com/github/awesome-copilot) |
| B | `multi-agent-patterns` | supervisor·handoff·병렬 에이전트 구조와 컨텍스트 격리 | [muratcankoylan/Agent-Skills-for-Context-Engineering](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering) |
| A | `skill-creator` | 스킬 생성·개선·평가·트리거 정확도 최적화 | [anthropics/skills](https://github.com/anthropics/skills) |
| A | `mcp-builder` | TypeScript·Python MCP 서버의 도구·리소스·평가 설계 | [anthropics/skills](https://github.com/anthropics/skills) |
| A | `agentic-eval` | rubric·evaluator-optimizer·반복 상한이 있는 AI 평가 | [github/awesome-copilot](https://github.com/github/awesome-copilot) |
| A | `mcp-security-audit` | MCP 설정의 비밀값·셸 주입·unpinned 의존성 감사 | [github/awesome-copilot](https://github.com/github/awesome-copilot) |
| A | `github-issues` | GitHub 이슈·라벨·담당자·의존성 워크플로 자동화 | [github/awesome-copilot](https://github.com/github/awesome-copilot) |
| B | `apify-automation` | Apify Actor 실행·데이터셋 회수·웹 수집 자동화 | [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) |
| B | `playwright-skill` | 브라우저 탐색·폼·스크린샷·반응형 UX 검증 자동화 | [lackeyjb/playwright-skill](https://github.com/lackeyjb/playwright-skill) |

추천 조합: MCP 연동은 `mcp-builder`로 설계하고 `mcp-security-audit`으로 설정을 점검한 뒤 `agentic-eval`로 품질 기준과 반복 상한을 둡니다.

# codex-plugin-docs-governance

> **OpenAI Codex Plugin (통합 번들)** — `ai-agents-srp-hub` 독립 저장소

## 개요

사내 표준 규정 `STD-DOC-001 (v1.2.0)`에 기반하여 프로젝트 문서(`docs/`), 플랫폼 통합 Wiki, 이슈 트래커(Issues) 3영역 거버넌스를 체계적으로 적용하기 위한 **OpenAI Codex** 전용 Plugin (통합 번들) 저장소입니다.

## 동봉 상시 규칙 (Reference Rule)

- `AGENTS.md` — 프로젝트 루트 또는 `~/.codex/AGENTS.md`에 연결하여 상시 가드레일로 활용 가능

## 포함 스킬 (`.agents/skills/`)

- `.agents/skills/docs-governance/SKILL.md` — 문서·Wiki·이슈 거버넌스 통합 진입 워크플로우 (Docs Governance Orchestrator)
- `.agents/skills/docs-placement-decision/SKILL.md` — 문서 배치 확정 절차 (Docs Placement Decision)
- `.agents/skills/docs-adr-authoring/SKILL.md` — ADR(아키텍처 의사결정 기록) 작성 절차 (Docs ADR Authoring)
- `.agents/skills/docs-wiki-authoring/SKILL.md` — 플랫폼 통합 Wiki 작성 및 운영 환류 절차 (Docs Wiki Authoring)
- `.agents/skills/docs-issue-governance/SKILL.md` — 이슈·라벨·백로그·크로스-레포 추적 절차 (Docs Issue Governance)
- `.agents/skills/docs-repo-scaffold/SKILL.md` — 저장소 표준 `docs/` 및 플랫폼 메타 초기화 절차 (Docs Repo Scaffold)
- `.agents/skills/docs-governance-audit/SKILL.md` — 기존 저장소 `docs/` 거버넌스 감사 및 PR/MR 검수 워크플로우 (Docs Governance Audit)

## 설치 및 연결

```bash
codex plugin marketplace add ai-agents-srp-hub/codex-marketplace
```

- 저장소 주소: `https://github.com/ai-agents-srp-hub/codex-plugin-docs-governance`

## 연관 저장소

- 단일 상시 규칙: [codex-rule-docs-governance](https://github.com/ai-agents-srp-hub/codex-rule-docs-governance)
- 내용별 스킬 묶음: [codex-skill-docs-governance](https://github.com/ai-agents-srp-hub/codex-skill-docs-governance)
- 통합 플러그인: [codex-plugin-docs-governance](https://github.com/ai-agents-srp-hub/codex-plugin-docs-governance)

## 검증

PR 및 `main` 브랜치 푸시 시 `.github/workflows/validate-srp.yml` 워크플로우가 매니페스트 JSON 문법, 스킬 디렉토리/프론트매터 이름 정합성 및 플랫폼 디렉토리 격리 규격을 자동 검증합니다.

## 라이선스

Apache License 2.0 ([LICENSE](./LICENSE))

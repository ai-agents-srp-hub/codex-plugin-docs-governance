---
name: docs-governance
description: >-
  `STD-DOC-001` 표준에 따라 현재 개발·설계·운영·PR/MR 문맥에서 필요한 문서 거버넌스 작업을 판별하고, 동봉된 6개 전문 스킬(`docs-placement-decision`, `docs-adr-authoring`, `docs-wiki-authoring`, `docs-issue-governance`, `docs-repo-scaffold`, `docs-governance-audit`)로 정확히 라우팅·실행하는 통합 진입 스킬입니다. 사용자가 "문서 거버넌스 기준으로 정리해 줘", "이 작업 결과 문서/Wiki/이슈로 어떻게 남길지 처리해 줘"라고 포괄 요청할 때 활성화하십시오. 일반 소스 코드 구현, 단순 문장 번역·교정 등 문서 거버넌스 판단이 불필요한 작업에는 사용하지 마십시오.
---

# 문서·Wiki·이슈 거버넌스 통합 진입 워크플로우 (Docs Governance Orchestrator)

## When to use
- 사용자가 "문서 거버넌스 기준으로 정리해 줘", "이 작업 결과 문서/Wiki/이슈로 어떻게 남길지 처리해 줘"라고 포괄 요청할 때
- 기능 구현·설계 변경·장애 대응·PR/MR 마무리 단계에서 문서 배치 판정부터 작성·이슈 연계·검수까지 일괄 수행해야 할 때
- **Out of scope**: 일반 소스 코드 구현, 단순 문장 번역·교정 등 문서 거버넌스 판단이 불필요한 작업에는 사용하지 마십시오.

## Preconditions
- 현재 요청이 단일 작업인지 복합 작업(예: 코드 변경 + ADR + Wiki Runbook + Issue 동시 연계)인지 파악합니다.
- 동봉된 6개 전문 스킬의 `SKILL.md` 경로와 역할을 확인합니다.

## Inputs
- 기록·정리·검수하려는 작업 내용 또는 대상 저장소 경로 (필수)
- 호스팅 플랫폼(GitLab vs GitHub) 및 통합 Wiki 링크 (선택)

## Procedure
1. **1단계: 의도 및 복합 작업 분해** — 요청 내용을 분석하여 아래 6개 전문 스킬 중 필요한 대상을 1개 이상 선택합니다:
   - 위치/영역 판정 → `docs-placement-decision`
   - 아키텍처 결정 기록 → `docs-adr-authoring`
   - 통합 Wiki·사용자 가이드·장애 Runbook → `docs-wiki-authoring`
   - 향후 과제·라벨·크로스-레포·고아 `TODO` → `docs-issue-governance`
   - 표준 `docs/` 5종 트리·MR/PR 템플릿 초기화 → `docs-repo-scaffold`
   - 기존 저장소 `docs/` 전수 감사·PR/MR 검수 → `docs-governance-audit`
2. **2단계: 4대 절대 금지 우선 검증** — 모든 후속 실행에 앞서 실운영 IP·시크릿 커밋 차단, SSOT 이중 작성 금지, `TODO.md`·고아 `TODO` 금지, 대량 스크린샷 Git 커밋 금지를 확인합니다.
3. **3단계: 전문 스킬 순차·조합 실행** — 예를 들어 장애 해결 후라면 `docs-wiki-authoring`(Runbook) + `docs-issue-governance`(근본 개선 이슈)를 연계하고, 신규 프로젝트라면 `docs-repo-scaffold` → `docs-adr-authoring` 순으로 안내·실행합니다.
4. **4단계: 최종 거버넌스 체크리스트 검수** — 산출물 생성·정리 후 `docs-governance-audit`의 핵심 체크리스트로 정합성과 보안 경계를 최종 검증합니다.

## References / Scripts
- (동봉된 6개 전문 스킬의 `references/` 및 `assets/` 참조)

## Validation
- 선택된 모든 전문 스킬의 검증 기준이 충족되었는지 확인합니다.
- 실운영 민감정보 유출, SSOT 중복, 비표준 폴더 생성, 고아 `TODO` 잔존이 없는지 최종 점검합니다.

## Outputs
- 선택·실행된 전문 스킬 요약, 각 영역(Git `docs/` · 통합 Wiki · Issue)별 산출물 경로 및 최종 거버넌스 검수 결과.

## Safety
- 파일 생성·이동·삭제 및 원격 이슈·PR 수정 전 반드시 사용자에게 변경 범위와 계획을 보고하고 승인을 받으십시오.

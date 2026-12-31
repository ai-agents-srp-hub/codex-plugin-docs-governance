---
name: docs-repo-scaffold
description: >-
  신규 또는 기존 저장소에 `STD-DOC-001` 제5조·부록 B 기준의 **표준 5종 `docs/` 디렉토리 트리**, **`docs/README.md` 색인**, **ADR 템플릿**, 그리고 주 호스팅 플랫폼에 맞는 **`.gitlab/` 또는 `.github/` 이슈·MR/PR 검수 체크리스트 템플릿**을 일괄 초기화합니다. 사용자가 "docs 폴더 구조 잡아 줘", "표준 문서 템플릿 세팅해 줘", "MR/PR 문서 체크리스트 추가해 줘"라고 요청할 때 활성화하십시오. 기존에 이미 산재한 비표준 문서를 분석·이관하는 작업은 먼저 `docs-governance-audit` 스킬로 진단한 뒤 진행하십시오.
---

# 저장소 표준 `docs/` 및 플랫폼 메타 초기화 절차 (Docs Repo Scaffold)

## When to use
- 사용자가 "docs 폴더 구조 잡아 줘", "표준 문서 템플릿 세팅해 줘", "MR/PR 문서 체크리스트 추가해 줘"라고 요청할 때
- 신규 프로젝트를 시작하거나 기존 저장소에 `STD-DOC-001` 표준 문서·템플릿 골격을 도입할 때
- **Out of scope**: 기존에 이미 산재한 비표준 문서를 분석·이관하는 작업은 먼저 `docs-governance-audit` 스킬로 진단한 뒤 진행하십시오.

## Preconditions
- 대상 저장소 루트와 `git remote -v`를 조회해 주 호스팅 플랫폼(`gitlab.ymtech.co.kr`/`gitlab.com` vs `github.com`)을 확인합니다.
- `./references/platform-meta-mapping.md` 및 `./assets/` 템플릿 4종을 참조합니다.

## Inputs
- 대상 저장소 경로 (필수 — 미지정 시 현재 작업 디렉토리)
- 주 호스팅 플랫폼(`gitlab` | `github` | `both-mirror`), 프로젝트명, 통합 Wiki URL (선택)

## Procedure
1. **1단계: 기존 구조 및 호스팅 플랫폼 점검** — 저장소 루트의 기존 `docs/`, `.gitlab/`, `.github/`, `README.md`, `CHANGELOG.md` 존재 여부와 `git remote -v`를 점검합니다.
2. **2단계: 생성 대상 사전 브리핑 및 승인** — 기존 파일을 덮어쓰지 않고 신규 생성할 표준 파일 목록을 먼저 보고하고 승인을 받습니다.
3. **3단계: 표준 `docs/` 트리 및 템플릿 생성** — 필요한 5종 폴더(`docs/architecture/`, `docs/adr/`, `docs/specs/`, `docs/deployment/`, `docs/assets/`)와 `docs/README.md`(`./assets/docs-readme-template.md`), `docs/adr/0000-template.md`(`./assets/0000-template.md`)를 생성합니다.
4. **4단계: 플랫폼 메타 템플릿 생성** — `./references/platform-meta-mapping.md`에 따라 GitLab 주 저장소는 `.gitlab/merge_request_templates/Default.md`, GitHub 주 저장소는 `.github/PULL_REQUEST_TEMPLATE.md`에 `./assets/mr-pr-checklist-template.md`를 배치합니다(양방향 미러링 저장소는 예외적 병행 가능).
5. **5단계: 메타 헤더 안내 및 최종 확인** — 개별 `docs/` 문서 작성 시 사용할 상단 메타 블록(`./assets/doc-meta-header.md`)을 안내하고 `git status`로 생성 결과를 검증합니다.

## References / Scripts
- [`assets/0000-template.md`](./assets/0000-template.md)
- [`assets/doc-meta-header.md`](./assets/doc-meta-header.md)
- [`assets/docs-readme-template.md`](./assets/docs-readme-template.md)
- [`assets/mr-pr-checklist-template.md`](./assets/mr-pr-checklist-template.md)
- [`references/platform-meta-mapping.md`](./references/platform-meta-mapping.md)

## Validation
- 표준 5종 폴더 외 임의 동의어(`guides/`, `design/`, `manual/`)가 생성되지 않았는지 확인합니다.
- 기존 사용자 문서나 기존 MR/PR 템플릿이 무단 덮어쓰기 되지 않았는지 `git status`·`git diff`로 검증합니다.
- 주 호스팅 플랫폼과 일치하는 메타 디렉토리만 생성되었는지 확인합니다.

## Outputs
- 생성된 표준 `docs/` 디렉토리 트리, `docs/README.md`, `docs/adr/0000-template.md`, 플랫폼별 MR/PR 문서 검수 체크리스트 템플릿 목록.

## Safety
- 기존에 내용이 있는 `README.md`, `docs/README.md`, MR/PR 템플릿 파일은 사전 승인 없이 절대 덮어쓰지 마십시오.
- 불필요한 빈 디렉토리에 의미 없는 더미 문서를 남발하지 말고, 프로젝트 성격에 맞는 폴더만 생성하십시오.

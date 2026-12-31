---
name: docs-governance-audit
description: >-
  기존 저장소의 문서 체계 또는 진행 중인 PR/MR 변경사항을 `STD-DOC-001` 전체 기준(4대 절대 금지, 표준 5종 폴더, 메타 헤더, 코드-문서 동기화, 고아 `TODO`, 플랫폼 메타 정합성)으로 전수 진단하고, 심각도별 감사 리포트와 안전한 이관·정비 계획을 수립합니다. 사용자가 "저장소 문서 감사해 줘", "docs 거버넌스 점검해 줘", "PR 문서 체크리스트 검수해 줘", "기존 docs 정리 계획 세워 줘"라고 요청할 때 활성화하십시오. 단순 오타 교정이나 신규 저장소의 빈 구조 초기화만 필요한 경우에는 `docs-repo-scaffold`를 사용하십시오.
---

# 기존 저장소 `docs/` 거버넌스 감사 및 PR/MR 검수 워크플로우 (Docs Governance Audit)

## When to use
- 사용자가 "저장소 문서 감사해 줘", "docs 거버넌스 점검해 줘", "PR 문서 체크리스트 검수해 줘", "기존 docs 정리 계획 세워 줘"라고 요청할 때
- 기존 프로젝트에 `STD-DOC-001` 표준을 도입하기 전 현재 위반 항목과 Wiki/Issue 이관 대상을 식별할 때
- 코드 변경 PR/MR을 머지하기 전 연관 `docs/`·`*.example`·ADR·보안 경계 준수 여부를 리뷰할 때
- **Out of scope**: 단순 오타 교정이나 신규 저장소의 빈 구조 초기화만 필요한 경우에는 `docs-repo-scaffold`를 사용하십시오.

## Preconditions
- 대상 저장소가 유효한 디렉토리(또는 Git 저장소)인지 확인합니다.
- `./references/audit-checklist.md`와 `./references/migration-playbook.md`를 읽고 8개 진단 항목과 이관 매핑 규칙을 숙지합니다.

## Inputs
- 감사 대상 저장소 경로 (필수 — 미지정 시 현재 작업 디렉토리)
- 감사 모드 (`repo-audit`: 저장소 전체 전수 감사 / `pr-review`: 현재 브랜치 `git diff` 기반 PR/MR 검수, 기본값: `repo-audit`)

## Procedure
1. **1단계: 읽기 전용 구조 및 패턴 스캔** — 파일 트리(`docs/`, `README.md`, `TODO.md`, `.gitlab/`, `.github/`), 대용량 이미지(`docs/` 내 바이너리), 사설 IP·시크릿 패턴, 코드 내 고아 `TODO`, 비표준 폴더명(`guides/`, `design/`, `manual/`, `roadmap/`), 문서 상단 메타 블록 유무를 읽기 전용으로 스캔합니다.
2. **2단계: 코드-문서 동기화 검수 (`pr-review` 모드 또는 최근 변경 확인)** — `git diff`에서 API·CLI·설정·DB 스키마·빌드/배포 스크립트 변경 대비 `docs/`·`*.example`·`man/`·`docs/adr/` 동시 갱신 여부를 대조합니다.
3. **3단계: 심각도별 감사 리포트 작성** — `./references/audit-checklist.md` 기준으로 발견 항목을 `CRITICAL` / `HIGH` / `MEDIUM` / `LOW`로 분류하고, 파일 경로·라인·위반 조항·권고 조치를 표로 보고합니다.
4. **4단계: 이관·정비 로드맵 제시 및 승인 대기** — `./references/migration-playbook.md`에 따라 Wiki 이관 대상, Issue 전환 대상, `git mv` 표준 폴더 재배치 대상, DEPRECATED 배너 적용 대상을 구분해 제시합니다.
5. **5단계: 승인 후 단계별 정비 실행 및 재검증** — 사용자가 승인한 항목에 한해 Wiki/Issue 이관본 생성 → Git 재배치 → 링크 일괄 검증 순으로 실행합니다.

## References / Scripts
- [`references/audit-checklist.md`](./references/audit-checklist.md)
- [`references/migration-playbook.md`](./references/migration-playbook.md)

## Validation
- 1~3단계 감사 중 저장소 파일이 단 1바이트도 변경되지 않았는지(읽기 전용 보장) 확인합니다.
- 정비 실행 후 1단계 스캔을 재실행하여 `CRITICAL`/`HIGH` 항목이 0건인지 검증합니다.
- 이동된 모든 문서에 대해 `README.md` 및 `docs/README.md` 내부 깨진 상대 링크가 없는지 확인합니다.

## Outputs
- 심각도별 위반 요약표(`CRITICAL`/`HIGH`/`MEDIUM`/`LOW`), PR/MR 검수 체크리스트 판정 결과, 항목별 이관·정비 실행 계획안.

## Safety
- 감사 보고서 출력 시 탐지된 실제 시크릿·비밀번호·토큰 원문을 그대로 노출하지 말고 마스킹하여 위치(파일명·라인)만 보고하십시오.
- 기존 문서의 삭제·이동·이관은 반드시 사용자의 명시적 승인 후 진행하며, Git에서 제거할 문서는 Wiki/Issue 이관본을 먼저 확보하십시오.

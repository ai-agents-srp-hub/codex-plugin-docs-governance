---
name: docs-placement-decision
description: >-
  개발·설계·운영 중 발생한 정보나 문서를 `STD-DOC-001` 기준(The One Rule, 30초 자가 진단, 4대 절대 금지, 15종 배치 매트릭스)에 따라 **Issue Tracker**, **Git 저장소(`docs/`, `man/`, `README.md`)**, **플랫폼 통합 Wiki** 중 정확한 위치·폴더·파일명으로 판정합니다. 사용자가 "이 내용은 docs에 써야 해, wiki에 써야 해?", "문서 위치를 정해 줘", "이 정보를 어디에 기록할까?"라고 요청할 때 활성화하십시오. 이미 배치 위치가 확정되어 특정 ADR·Wiki·Issue를 직접 작성하거나 저장소 전체를 일괄 감사하는 작업은 각 전용 스킬(`docs-adr-authoring`, `docs-wiki-authoring`, `docs-issue-governance`, `docs-governance-audit`)을 사용하십시오.
---

# 문서 배치 확정 절차 (Docs Placement Decision)

## When to use
- 사용자가 "이 내용은 docs에 써야 해, wiki에 써야 해?", "문서 위치를 정해 줘", "이 정보를 어디에 기록할까?"라고 요청할 때
- 개발·설계·장애 대응 도중 새로 기록할 기술 산출물의 배치 영역, 표준 하위 폴더, 파일명(`kebab-case`) 및 원본(SSOT) 저장소를 확정해야 할 때
- 멀티레포 환경에서 공통 API/계약 문서나 크로스-레포 운영 문서의 중복 작성을 방지하고 단일 원본 위치를 정할 때
- **Out of scope**: 이미 배치 위치가 확정되어 특정 ADR·Wiki·Issue를 직접 작성하거나 저장소 전체를 일괄 감사하는 작업은 각 전용 스킬(`docs-adr-authoring`, `docs-wiki-authoring`, `docs-issue-governance`, `docs-governance-audit`)을 사용하십시오.

## Preconditions
- 판정할 내용의 목적, 변경 주기(코드·릴리스 버전 종속 여부), 포함 정보(사내 실운영 IP·시크릿·대량 스크린샷 여부), 대상 저장소(단일 vs 멀티레포)를 파악합니다.
- 상세 분류 기준과 실무 사례가 필요하면 `./references/placement-matrix.md`와 `./references/case-studies.md`를 읽으십시오.

## Inputs
- 기록하려는 내용 요약 또는 초안 문서/파일 경로 (필수)
- 관련 저장소 목록 및 주 호스팅 플랫폼 정보 (선택 — 미제공 시 현재 작업 저장소 기준으로 추론)

## Procedure
1. **1단계: 4대 절대 금지 사전 필터링** — 사내 실운영 IP·내부 도메인·포트 맵·실제 시크릿이 포함되어 있으면 **Git 커밋을 즉시 차단하고 Wiki**로 분류합니다. `TODO.md`·향후 과제 백로그는 **Issue**로, 대량 UI 스크린샷 매뉴얼은 **Wiki**로 강제 분류합니다.
2. **2단계: The One Rule 2단 분기 적용** — ① 앞으로 해야 할 일·버그·개선·잔존 결함인가? (`예` → Issue) ② 특정 코드·릴리스 버전과 함께 변경·검증되어야 하는가? (`예` → Git `docs/` 등, `아니오` → 통합 Wiki).
3. **3단계: 30초 자가 진단(Q1~Q5) 및 15종 매트릭스 대조** — `./references/placement-matrix.md`와 `./references/case-studies.md`를 대조하여 정확한 최종 경로(예: `docs/architecture/`, `docs/adr/`, `docs/specs/`, `docs/deployment/`, `man/`, Wiki 목차 번호, 또는 Issue 라벨)를 확정합니다.
4. **4단계: SSOT 및 교차 참조 설계** — 멀티레포 공통 계약(예: OpenAPI)은 **제공자 저장소 1곳**을 SSOT로 지정하고, 소비자 저장소와 Wiki에는 복사본 대신 링크 참조 방식을 명시합니다. 필요 시 복합 분류(예: 장애 대응은 Wiki Runbook + 근본 개선은 Issue, 제약사항은 Issue + Wiki 요약 링크)를 함께 제시합니다.
5. **5단계: 파일명·메타 헤더 규격 제안** — 영문 소문자 `kebab-case` 파일명(순서 문서는 `01-`, ADR은 `0001-`)과 필수 상단 메타 블록 초안을 제시하고, 실제 작성 단계로 넘길 전용 스킬을 안내합니다.

## References / Scripts
- [`references/case-studies.md`](./references/case-studies.md)
- [`references/placement-matrix.md`](./references/placement-matrix.md)

## Validation
- 판정 결과가 4대 절대 금지 원칙(SSOT 위반, 실운영 정보 노출, `TODO.md` 적재, 대량 이미지 커밋)에 저촉되지 않는지 검증합니다.
- 제안한 `docs/` 경로가 표준 5종 폴더(`architecture/`, `adr/`, `specs/`, `deployment/`, `assets/`) 외의 임의 동의어(`guides/`, `design/`, `manual/`)를 사용하지 않았는지 확인합니다.

## Outputs
- ① 최종 배치 영역(Issue / Git `docs/` / Wiki / 복합), ② 정확한 대상 경로·파일명·SSOT 저장소, ③ 판단 근거(The One Rule·자가진단 Q1~Q5), ④ 후속 작성/연계 권고안.

## Safety
- 실운영 서버 IP·내부 도메인·비밀번호·토큰이 감지되면 절대 Git 저장소 경로를 추천하지 말고, 가상 예시 치환 또는 Wiki 분리를 강력히 권고하십시오.
- 본 스킬은 판정·설계 목적이므로 사용자 승인 없이 기존 문서를 임의로 이동하거나 삭제하지 마십시오.

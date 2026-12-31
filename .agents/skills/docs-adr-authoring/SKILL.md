---
name: docs-adr-authoring
description: >-
  프레임워크·DB·보안·모듈 구조 등 중대한 아키텍처 의사결정을 표준 불변 이력 규격(`docs/adr/NNNN-<decision-slug>.md`)에 따라 작성하고, 기존 ADR 대체 시 `Superseded by ADR-NNNN` 상태를 정합성 있게 갱신합니다. 사용자가 "ADR 작성해 줘", "아키텍처 결정 기록 남겨 줘", "설계 결정 문서화해 줘"라고 요청할 때 활성화하십시오. 일상적인 구현 설명(`docs/architecture/`), 향후 개발 백로그(Issue), 운영 환경 구성도(Wiki)는 본 스킬 대상이 아닙니다.
---

# ADR(아키텍처 의사결정 기록) 작성 절차 (Docs ADR Authoring)

## When to use
- 사용자가 "ADR 작성해 줘", "아키텍처 결정 기록 남겨 줘", "설계 결정 문서화해 줘"라고 요청할 때
- 기술 스택 선정, DB 구조 변경, 인증·보안 정책 확정, 기존 설계 전환 등 코드 이력과 함께 영구 보존할 설계 결정이 확정되었을 때
- `status:needs-decision` 이슈가 최종 확정되어 ADR로 승격해야 할 때
- **Out of scope**: 일상적인 구현 설명(`docs/architecture/`), 향후 개발 백로그(Issue), 운영 환경 구성도(Wiki)는 본 스킬 대상이 아닙니다.

## Preconditions
- 대상 저장소의 `docs/adr/` 디렉토리와 기존 `NNNN-*.md` 파일 목록을 조회합니다.
- `./references/adr-rules.md`와 `./assets/0000-template.md`를 참조하여 불변 이력 원칙과 표준 양식을 확인합니다.

## Inputs
- 의사결정 주제, 배경/제약사항, 검토한 대안, 최종 선택 근거 (필수)
- 대체되는 기존 ADR 번호(해당 시), 연관 이슈/PR 번호, 관련 저장소명 (선택)

## Procedure
1. **1단계: 기존 ADR 순번 조회 및 템플릿 확인** — `docs/adr/` 내 기존 파일의 최대 4자리 순번을 조회해 다음 순번(`NNNN`)을 산정합니다. `docs/adr/0000-template.md`가 없으면 `./assets/0000-template.md`로 함께 생성할 것을 제안합니다.
2. **2단계: 파일명 확정** — 영문 소문자 `kebab-case` 슬러그로 `docs/adr/NNNN-<decision-slug>.md` 경로를 확정합니다.
3. **3단계: 표준 ADR 초안 작성** — 상단 메타 블록(문서 구분: `ADR`, 기준 버전, 최종 갱신일, 원본 저장소)과 상태(`Proposed` 또는 `Accepted`), 4대 본문 섹션(1. 배경 및 문제, 2. 검토한 대안, 3. 결정 사항, 4. 결과 및 영향)을 명확히 작성합니다.
4. **4단계: 기존 ADR 불변 이력 처리 (대체 시)** — 기존 결정을 번복·전환하는 경우 기존 ADR 본문은 수정하지 않고, 상단 상태 줄만 `Superseded by ADR-NNNN`으로 갱신합니다.
5. **5단계: 색인 및 PR/MR 연계** — `docs/README.md`의 ADR 색인 반영 여부와 연관 이슈(`status:needs-decision`) 종료·연결을 안내합니다.

## References / Scripts
- [`assets/0000-template.md`](./assets/0000-template.md)
- [`references/adr-rules.md`](./references/adr-rules.md)

## Validation
- 파일명이 `^docs/adr/[0-9]{4}-[a-z0-9]+(-[a-z0-9]+)*\.md$` 패턴과 일치하고 순번 중복이 없는지 확인합니다.
- 기존 `Accepted` ADR의 결정 본문이 임의로 변조되지 않았는지 `git diff`로 검증합니다.
- 사내 실운영 IP·시크릿 등 민감정보가 포함되지 않았는지 점검합니다.

## Outputs
- 신규 `docs/adr/NNNN-<slug>.md` 파일, (필요 시) `docs/adr/0000-template.md`, 대체 대상 기존 ADR의 상태 갱신 내역, 검증 결과 요약.

## Safety
- 확정된 과거 ADR의 결정 본문을 삭제하거나 덮어쓰지 마십시오(불변 이력 원칙).
- 실제 파일 생성/수정 전 작성할 경로와 주요 결정 요약을 사용자에게 확인받으십시오.

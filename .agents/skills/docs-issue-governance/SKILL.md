---
name: docs-issue-governance
description: >-
  향후 과제·버그·기술 부채·보안 개선·알려진 제약사항을 `STD-DOC-001` 제7조의 **4계층 통합 추적 모델**, **5단계 칸반**, **전사 통일 4축 소문자 라벨(`type:*`, `prio:*`, `status:*`, `area:*`)**, **크로스-레포 연계**, **`TODO(#N)` 주석 규율**에 맞추어 정리합니다. 사용자가 "이슈 초안 작성해 줘", "라벨 분류해 줘", "TODO 정리해서 이슈로 빼 줘", "크로스-레포 이슈 연결해 줘"라고 요청할 때 활성화하십시오. 이미 확정된 설계 결정(ADR)이나 현재 릴리스의 코드 명세(`docs/`)는 Issue가 아닌 Git 문서로 작성하십시오.
---

# 이슈·라벨·백로그·크로스-레포 추적 절차 (Docs Issue Governance)

## When to use
- 사용자가 "이슈 초안 작성해 줘", "라벨 분류해 줘", "TODO 정리해서 이슈로 빼 줘", "크로스-레포 이슈 연결해 줘"라고 요청할 때
- 코드 내 고아 `TODO`/`FIXME` 주석이나 `TODO.md` 백로그를 표준 Issue로 전환할 때
- 2개 이상 저장소가 함께 수정되어야 하는 API·데이터 계약 변경 작업을 추적할 때
- **Out of scope**: 이미 확정된 설계 결정(ADR)이나 현재 릴리스의 코드 명세(`docs/`)는 Issue가 아닌 Git 문서로 작성하십시오.

## Preconditions
- 대상 저장소의 주 호스팅 플랫폼(GitLab vs GitHub)과 크로스-레포 참조 문법(`group/project#N` vs `org/repo#N`)을 확인합니다.
- `./references/label-taxonomy.md`와 `./references/issue-tracking-model.md`를 참조합니다.

## Inputs
- 등록할 과제·결함·제약사항 설명 또는 점검할 코드 디렉토리 경로 (필수)
- 대상 저장소명, 릴리스 마일스톤, 연관 저장소 목록 (선택)

## Procedure
1. **1단계: 단일 원장(SSOT) 저장소 판정** — 실제 코드 수정이 일어나는 저장소를 원장 저장소로 지정합니다. 2개 이상 저장소가 걸친 경우 대표 이슈와 하위 저장소 이슈 구조를 설계합니다.
2. **2단계: 4축 소문자 라벨 부여** — `./references/label-taxonomy.md`에 따라 `type:*`(필수 1개), `prio:*`(필수 1개), `status:*`(해당 시), `area:*`(모듈 및 다중 저장소 시 `area:cross-repo` 필수)를 조합합니다. API/데이터 계약 변경 시 `type:contract`를 함께 부여합니다.
3. **3단계: 이슈 본문 및 연계 규칙 작성** — 배경, 재현/목표, 완료 조건(Acceptance Criteria), 마일스톤, PR/MR 자동 종료 키워드(`Closes #번호`)를 포함한 표준 이슈 초안을 작성합니다. 크로스-레포 작업은 체크리스트에 각 저장소 이슈 참조를 기재합니다.
4. **4단계: 코드 내 고아 `TODO` 주석 연계 (해당 시)** — 이슈 번호 없는 `TODO`/`FIXME`를 검색해 목록화하고, 이슈 등록 후 `// TODO(#번호): 요약 설명` 형태로 변환하는 패치 계획을 제시합니다.
5. **5단계: 특수 상태 연동 안내** — `status:known-issue`는 Wiki `05. Known Limitations` 요약 연동을, `status:needs-decision`은 확정 시 `docs/adr/` 승격 절차를 안내합니다.

## References / Scripts
- [`references/issue-tracking-model.md`](./references/issue-tracking-model.md)
- [`references/label-taxonomy.md`](./references/label-taxonomy.md)

## Validation
- 모든 라벨이 `namespace:value` 소문자 `kebab-case` 표준 체계와 정확히 일치하는지 확인합니다.
- 크로스-레포 이슈에 `area:cross-repo` 라벨과 각 저장소 참조 링크가 누락되지 않았는지 검증합니다.
- 코드 내 신규 `TODO` 주석에 반드시 `(#이슈번호)`가 병기되었는지 확인합니다.

## Outputs
- 표준 4축 라벨·마일스톤·체크리스트가 포함된 이슈 초안, (필요 시) 고아 `TODO` → `TODO(#N)` 변환 목록 및 크로스-레포 연계표.

## Safety
- 사용자 승인 없이 원격 GitLab/GitHub에 이슈를 자동 생성하거나 소스 코드의 주석을 임의 수정하지 마십시오.
- 이슈 본문에 실제 운영 비밀번호·토큰·개인정보가 포함되지 않도록 마스킹하십시오.

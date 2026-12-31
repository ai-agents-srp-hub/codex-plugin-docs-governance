# ADR 작성 및 불변 이력 관리 규격 (`STD-DOC-001` 제4조·제5.3조·제6조)

## 1. 파일명 및 순번 규칙
- 경로: `docs/adr/NNNN-<decision-slug>.md`
- 순번: 4자리 0-패딩 정수 (`0001`, `0002`, ...)
- 슬러그: 영문 소문자 `kebab-case` (예: `0001-go-over-springboot.md`, `0002-dual-db-strategy.md`)
- 템플릿 보존: `docs/adr/0000-template.md`를 유지합니다.

## 2. 필수 상단 메타 블록 및 상태 값
- 상태(`Status`): `Proposed` | `Accepted` | `Superseded by ADR-YYYY`
- 결정일: `YYYY-MM-DD`
- 관련 저장소: `<repo-name>` (크로스-레포 결정인 경우 영향 저장소 모두 기재)

## 3. 불변 이력(Immutable History) 원칙
- 확정(`Accepted`)된 기존 ADR의 결정 본문을 덮어쓰지 마십시오.
- 아키텍처 전환·번복이 발생하면 **신규 `docs/adr/YYYY-<new-slug>.md`를 추가**하고, 기존 ADR의 상태만 `Superseded by ADR-YYYY`로 갱신합니다.
- 의사결정 대기 중(`status:needs-decision`)인 이슈가 최종 확정되면 해당 이슈와 연계하여 ADR로 승격합니다.

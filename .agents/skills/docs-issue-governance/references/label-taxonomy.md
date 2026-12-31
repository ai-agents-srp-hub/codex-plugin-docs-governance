# 전사 통일 4축 이슈 라벨 체계 (`STD-DOC-001` 제7.2조)

모든 저장소는 **`namespace:value` 소문자 케밥케이스** 4축 라벨 체계를 동일하게 사용합니다.

| 분류 축 | 표준 라벨명 | 설명 |
| :--- | :--- | :--- |
| **유형 (`type:`)** | `type:bug` | 기능 결함, 런타임 오류, 데이터 정합성 문제 |
| | `type:feat` | 신규 기능 개발 및 기능 개선 |
| | `type:tech-debt` | 기술 부채, 리팩토링, 테스트/CI 보강 |
| | `type:security` | 보안 취약점 조치, 인증·암호화·권한 강화 |
| | `type:infra` | 빌드·배포 스크립트, Docker, `systemd`, CI/CD |
| | `type:docs` | 문서·OpenAPI·매뉴얼·Wiki 보완 |
| | `type:contract` | 저장소 간 API·데이터 계약 변경 (크로스-레포 주의) |
| **우선순위 (`prio:`)** | `prio:p0-blocker` | 서비스 장애·치명적 보안 결함 (즉시 대응) |
| | `prio:p1-high` | 현재 릴리스 마일스톤 필수 포함 |
| | `prio:p2-normal` | 차기 릴리스 계획 백로그 |
| | `prio:p3-low` | 여유 시 개선 (Nice-to-have) |
| **상태 (`status:`)** | `status:blocked` | 타 저장소 작업 또는 외부 의사결정 대기 |
| | `status:needs-decision` | 아키텍처·정책 확정 필요 (확정 시 ADR로 승격) |
| | `status:known-issue` | 당장 수정하지 않는 알려진 제약사항 (Wiki 요약 연동) |
| **영역 (`area:`)** | `area:cross-repo` | 2개 이상 저장소 동시 연계 작업 *(공통 필수)* |
| | `area:<module>` | 저장소별 하위 모듈 (`area:cli`, `area:tui`, `area:api`, `area:db`, `area:ui`, `area:deploy` 등) |

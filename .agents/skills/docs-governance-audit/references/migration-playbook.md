# 기존 저장소 `docs/` 정비 및 이관 플레이북 (`STD-DOC-001` 제6조·부록 A)

## 1. 비표준 폴더 매핑 기준
| 기존 비표준 폴더 | 표준 이관 대상 | 비고 |
| :--- | :--- | :--- |
| `docs/design/` | `docs/architecture/` | 내부 설계·데이터 흐름 문서 |
| `docs/guides/` (빌드·배포 스크립트 연동) | `docs/deployment/` | 범용 빌드·패키징 절차만 유지 |
| `docs/guides/` (화면 매뉴얼·운영 절차) | **통합 Wiki** (`03. User Guides` / `04. Runbook`) | 이관 후 Git에서 제거 |
| `docs/manual/` (UI 매뉴얼) | **통합 Wiki** | CLI man page는 루트 `man/` 유지 |
| `docs/roadmap/`, `TODO.md` | **Issues / Milestones** + 완료분은 **Wiki (`06. Archive`)** | 이관 후 Git에서 제거 |
| `docs/decisions/` | `docs/adr/` | `0001-<slug>.md` 순번 부여 |

## 2. 안전한 정비 절차
1. **읽기 전용 감사 리포트 출력**: 위반 항목을 심각도별로 집계하고, 삭제/이동/이관 목록을 사용자에게 먼저 보고합니다.
2. **명시적 승인 획득**: 파일 이동·삭제·치환 전 반드시 사용자 승인을 받습니다.
3. **Wiki/Issue 이관 선행**: Git에서 제거할 문서(`TODO.md`, 낡은 로드맵, 실운영 IP 문서, 대량 스크린샷 매뉴얼)는 먼저 Wiki 초안 또는 Issue 목록으로 이관본을 생성합니다.
4. **Git 정비 및 링크 현행화**: `git mv`로 이력을 보존하며 표준 5종 폴더로 재배치하고, `README.md` 및 `docs/README.md`의 상대 링크를 일괄 검증합니다.
5. **폐기 문서 처리**: 즉시 삭제가 어려운 구문서는 상단에 `> [!WARNING] DEPRECATED` 배너와 대체 문서/Wiki 링크를 명시합니다.

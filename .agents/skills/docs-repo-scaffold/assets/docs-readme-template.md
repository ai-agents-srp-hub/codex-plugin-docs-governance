# <Repository Name> 기술 문서 색인 (`docs/`)

> **원본(SSOT) 저장소**: `<repo-name>`  
> **플랫폼 통합 Wiki**: `<플랫폼 통합 Wiki URL>`

## 문서 디렉토리 구조

| 디렉토리 | 용도 | 주요 문서 |
| :--- | :--- | :--- |
| [architecture/](./architecture/) | 모듈 내부 아키텍처, 데이터 모델, API 설계 | `01-<domain>-architecture.md` |
| [adr/](./adr/) | 아키텍처 의사결정 기록 (불변 이력) | [0000-template.md](./adr/0000-template.md) |
| [specs/](./specs/) | 코드 1:1 매핑 상세 규격·카탈로그 | `01-<spec-name>.md` |
| [deployment/](./deployment/) | 표준 빌드·패키징·배포·설정 레퍼런스 | `01-build-and-deploy-guide.md` |
| [assets/](./assets/) | 경량 다이어그램·SVG (대량 스크린샷 금지) | - |

## 작성 및 거버넌스 원칙
- 코드(API, CLI, DB 스키마, 배포 스크립트) 변경 시 연관 문서를 동일 PR/MR에서 함께 갱신합니다.
- 실제 사내 서버 IP·내부 도메인·시크릿·대량 스크린샷 매뉴얼·장애 대응 사례는 Git에 커밋하지 않고 **플랫폼 통합 Wiki**에 작성합니다.
- 향후 과제·버그·기술 부채는 `TODO.md`가 아닌 **Issue Tracker**로 관리합니다.

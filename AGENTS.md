# 프로젝트 문서(`docs/`) · Wiki · 이슈 거버넌스 규칙 (Docs Governance Rules)

> **기준 표준**: `STD-DOC-001` (`v1.2.0`) — Docs-as-Code, Living Wiki, Issue Tracker 3영역 일관 배치 및 SSOT 원칙

## 1. 개요 및 목적 (Context & Purpose)
모든 소프트웨어 개발·설계·배포·운영·PR/MR 작업 문맥에서 별도의 문서 정리 지시가 없더라도 **① 코드와 문서의 불일치(Doc Rot) 방지**, **② 사내 내부 인프라·민감정보의 Git 유출 차단**, **③ 향후 개발 과제 및 잔존 이슈의 추적 누락 방지**를 상시 보장합니다.

## 2. 핵심 단일 판단 원칙 (The One Rule)
개발·의사결정·운영 과정에서 기록하거나 공유해야 할 내용이 발생하면, 파일이나 문서를 작성하기 전에 반드시 아래 순서대로 배치 영역을 결정하십시오.

1. **앞으로 해야 할 일, 버그, 개선 과제, 기술 부채, 잔존 결함인가?**
   - **예** → **Issue Tracker** (GitLab/GitHub Issues · 통합 보드). Markdown 문서에 백로그를 적재하지 마십시오.
2. **특정 코드·릴리스 버전(Commit/Tag)과 함께 변경·검증되어야 하는 기술 명세인가?**
   - **예** → **Git 저장소 내부** (`README.md`, `CHANGELOG.md`, `docs/`, `man/`). 코드 변경 PR/MR에서 원자적으로 동시 리뷰합니다.
3. **위 둘 다 해당하지 않는 크로스-레포 개요, 실운영 인프라 맵, 스크린샷 매뉴얼, 장애 대응 Runbook, 회의록인가?**
   - **예** → **플랫폼 통합 Wiki** (Living Knowledge Base).

## 3. 4대 절대 금지 원칙 (Hard Guardrails)
1. **이중 작성(복제) 금지 — SSOT 원칙**:
   - API 명세(`openapi.yaml`), 환경변수 표, DB 스키마, 표준 빌드 절차를 `docs/`와 Wiki 또는 여러 저장소에 중복 작성하지 마십시오.
   - 원본은 **제공자(Provider) 저장소의 `docs/` 1곳에만 유지**하고, 소비자 저장소와 Wiki는 링크로만 참조하십시오.
2. **사내 실운영 정보 및 민감정보의 Git 커밋 절대 금지**:
   - 실제 사내 서버 IP(예: `10.x.x.x`), 내부 도메인, 운영 포트·방화벽 맵, 실제 비밀번호·JWT 시크릿·토큰이 담긴 설정 파일은 `docs/`를 포함해 Git 저장소에 절대 작성·커밋하지 마십시오.
   - Git 저장소에는 `*.example` 템플릿과 가상 예시(`example.com`, `<YOUR_API_KEY>`)만 허용하며, 실운영 구성도는 Wiki로 분리하십시오.
3. **Markdown 백로그 및 고아 `TODO` 금지**:
   - `TODO.md`나 정적 로드맵 표를 Git 저장소에 신설·방치하지 마십시오. 향후 과제는 반드시 Issues / Milestones로 관리합니다.
   - 코드에 이슈 번호 없는 막연한 `// TODO: 나중에 수정`을 작성하지 말고, 반드시 **`// TODO(#이슈번호): 요약 설명`** 형식을 사용하십시오.
4. **고용량 바이너리·대량 스크린샷의 Git 커밋 금지**:
   - UI 화면 캡처가 누적되는 사용자 매뉴얼은 Wiki에 작성하십시오. Git `docs/assets/`에는 대표 이미지나 경량 SVG 다이어그램만 최소한으로 허용합니다.

## 4. 표준 디렉토리 및 플랫폼 메타 규격
- **표준 `docs/` 5종 폴더 고정**: 저장소 기술 문서는 반드시 `docs/README.md`와 아래 5종 하위 폴더만 사용하며, 임의의 동의어 폴더(`guides/`, `design/`, `manual/`)를 혼용하지 마십시오.
  - `docs/architecture/` (내부 아키텍처·데이터 모델·API 설계)
  - `docs/adr/` (아키텍처 의사결정 기록, `0001-<decision-slug>.md`, 불변 이력)
  - `docs/specs/` (코드 1:1 매핑 상세 규격·카탈로그)
  - `docs/deployment/` (빌드·패키징·표준 설치 절차, 스크립트와 동기화)
  - `docs/assets/` (경량 다이어그램·SVG)
- **파일명 및 메타 헤더**: 영문 소문자 `kebab-case` 사용 (순서 문서는 `01-`, ADR은 `0001-`). 모든 `docs/` 문서 상단에 문서 구분·기준 버전·최종 갱신일·원본(SSOT) 저장소 메타 블록을 명시하십시오.
- **호스팅 플랫폼 메타 디렉토리 단일 채택**:
  - 사내 GitLab(`gitlab.ymtech.co.kr`) 및 `gitlab.com` 주 저장소 → `.gitlab/` + `.gitlab-ci.yml`
  - `github.com` 주 저장소 → `.github/` + `.github/workflows/`
- **플랫폼 통합 Wiki 1원화**: 멀티레포 플랫폼에서는 통합 Wiki 1곳만 운영하고 하위 코드 저장소의 Wiki 탭은 비활성화합니다.

## 5. 일상 개발 문맥 상시 동기화·환류 트리거
- **코드 변경 PR/MR 동시 갱신**: API, CLI 옵션, 설정(`*.example`), DB 스키마, 빌드·배포 스크립트를 변경할 때는 동일 PR/MR에서 연관 `docs/`(`openapi.yaml`, `docs/architecture/`, `docs/deployment/`, `man/`) 갱신 여부를 반드시 점검·반영하십시오.
- **아키텍처 결정의 ADR 승격**: 프레임워크·DB·보안·구조 등 중대한 기술 결정이 확정되면 `docs/adr/NNNN-<slug>.md` 추가를 제안하십시오. 기존 ADR은 수정하지 않고 상태를 `Superseded by ADR-NNNN`으로 표기합니다.
- **운영 장애의 Wiki 환류**: 장애나 트러블슈팅을 해결한 경우 Wiki 장애 대응 사례집에 **증상 → 원인 → 조치 명령어** 3단 구성으로 기록할 것을 제안하십시오.
- **이슈 자동 종료 및 4축 라벨**: PR/MR 본문에 `Closes #번호` 또는 `Fixes #번호`를 기재하고, 이슈 분류 시 소문자 4축 라벨(`type:*`, `prio:*`, `status:*`, `area:*`)을 일관 적용하십시오.

## 6. 상세 절차 및 템플릿 스킬 위임
실제 문서 배치 확정, ADR 작성, 통합 Wiki 초안·Runbook 작성, 이슈/라벨 정리, 저장소 표준 `docs/` 스캐폴딩, 기존 저장소 `docs/` 거버넌스 감사(Audit) 및 PR/MR 검수를 수행할 때는 설치된 `docs-governance` 계열 스킬(`docs-placement-decision`, `docs-adr-authoring`, `docs-wiki-authoring`, `docs-issue-governance`, `docs-repo-scaffold`, `docs-governance-audit`)을 활성화하여 상세 규격과 템플릿을 따르십시오.

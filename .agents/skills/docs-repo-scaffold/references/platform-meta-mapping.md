# 호스팅 Git 플랫폼별 메타데이터 매핑 규칙 (`STD-DOC-001` 제5.2조)

해당 저장소의 주(Primary) 호스팅 플랫폼에 맞는 디렉토리 **1개만 채택**합니다. (단, 양방향 미러링 저장소는 예외적으로 병행 허용)

| 항목 | GitLab (`gitlab.ymtech.co.kr` / `gitlab.com`) | GitHub (`github.com`) |
| :--- | :--- | :--- |
| **플랫폼 메타 디렉토리** | `.gitlab/` | `.github/` |
| **이슈 템플릿 경로** | `.gitlab/issue_templates/*.md`<br>*(예: `Bug.md`, `Feature.md`, `TechDebt.md`)* | `.github/ISSUE_TEMPLATE/*.yml`<br>*(예: `bug_report.yml`, `feature_request.yml`, `tech_debt.yml`)* |
| **병합 요청 템플릿** | `.gitlab/merge_request_templates/Default.md` | `.github/PULL_REQUEST_TEMPLATE.md` |
| **CI/CD 파이프라인** | `.gitlab-ci.yml` *(루트)* | `.github/workflows/*.yml` |
| **병합 요청 용어** | MR (Merge Request) | PR (Pull Request) |
| **이슈 자동 종료 키워드** | `Closes #번호`, `Fixes #번호` | `Closes #번호`, `Fixes #번호` |
| **크로스-레포 이슈 참조** | `group/project#번호` | `org/repo#번호` |
| **멀티레포 통합 보드** | GitLab Group Issue Boards / Epics | GitHub Projects |

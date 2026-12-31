# 실무 판단 사례집 (`STD-DOC-001` 제8조)

| # | 실제 상황 | 정답 위치 | 판단 근거 |
| :-: | :--- | :---: | :--- |
| 1 | `POST /api/v1/ingest/reports`에 `is_partial` 필드를 추가했다. | **Git** (제공자 저장소의 `openapi.yaml` + `docs/architecture/`) | 코드와 원자적으로 변경되는 API 계약(제공자 SSOT). 소비자 저장소에 복사본을 만들지 않는다. |
| 2 | 개발 서버 `10.x.x.x`의 Nginx 포트 매핑과 방화벽 허용 목록을 정리했다. | **Wiki** (`02. Environment Map`) | 사내 실운영 IP/인프라 정보는 **Git 커밋 절대 금지**. |
| 3 | `docker compose up` 시 로컬 이미지 태그 불일치로 `pull access denied`가 발생해 해결했다. | **Wiki** (`04-2. 장애 대응 사례집`) + 필요 시 **Issue** (`type:infra`) | 장애 대응 노하우는 Wiki Runbook에, 스크립트 근본 개선 과제는 Issue에 등록한다. |
| 4 | 웹 대시보드에서 MFA QR 코드를 등록하는 화면 캡처 8장짜리 사용자 안내서를 쓴다. | **Wiki** (`03-2. Web 사용자 가이드`) | 스크린샷 다수 포함 + 운영 중 수시 보강 대상. Git 저장소 용량 비대화 방지. |
| 5 | `scripts/build.sh`에 `--mode binary|docker` 분리와 `tar.gz` 자동 압축을 추가했다. | **Git** (`docs/deployment/`) | 배포 스크립트 코드와 1:1 결합된 범용 빌드·배포 절차이므로 동일 PR/MR에서 동시 수정한다. |
| 6 | 백엔드를 SpringBoot 대신 Go로 채택한 이유와 전환 기준을 남기고 싶다. | **Git** (`docs/adr/0001-go-over-springboot.md`) | 코드베이스의 중대한 설계 결정 근거(ADR)는 코드 이력과 함께 영구 보존한다. |
| 7 | DB에 평문 저장된 연동 토큰을 다음 릴리스에서 AES-256-GCM으로 암호화해야 한다. | **Issue** (`type:security`, `prio:p1-high`) | 향후 구현해야 할 보안 개선 과제. `TODO.md`가 아닌 Issue + Milestone으로 추적한다. |
| 8 | 특정 터미널에서 OSC52 클립보드 복사가 제한되는 현상과 우회법을 안내하고 싶다. | **Issue** (`status:known-issue`) + **Wiki** (`05. Known Limitations` 요약) | 원본 추적은 Issue, 사용자용 우회법 요약은 Wiki에 두고 링크로 연결한다. |
| 9 | 릴리스 완료 후 더 이상 맞지 않는 초기 마스터 로드맵 문서가 `docs/roadmap/`에 남아 있다. | **Wiki** (`06. Archive`)로 이관 후 Git에서 제거 | 낡은 로드맵 방치(Drift)를 막고, 향후 계획은 Milestones로 일원화한다. |
| 10 | 코드에 임시 우회 로직을 넣으며 나중에 리팩토링할 표시를 남기고 싶다. | **Issue** 생성 후 코드에 `// TODO(#58): ...` 주석 | 이슈 번호 없는 고아 `TODO` 주석 금지. |

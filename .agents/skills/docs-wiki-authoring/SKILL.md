---
name: docs-wiki-authoring
description: >-
  멀티레포 플랫폼의 **통합 Wiki 단일화 패턴**(GitLab Group/CE 허브, GitHub Org 허브, 사내 별도 Wiki)과 표준 `_Sidebar` 목차를 설계하고, 실운영 환경 맵·사용자 매뉴얼·장애 대응 3단 Runbook(증상→원인→조치)·Known Limitations·아카이브 문서를 SSOT 원칙에 맞게 작성합니다. 사용자가 "Wiki 문서 작성해 줘", "장애 대응 사례집 정리해 줘", "운영 런북 작성해 줘", "통합 Wiki 목차 잡아 줘"라고 요청할 때 활성화하십시오. 코드·릴리스 버전과 원자적으로 동기화되어야 하는 API 명세·DB 스키마·빌드 스크립트 레퍼런스는 `docs/`에 유지하며, Wiki에는 복제하지 않고 링크만 연결합니다.
---

# 플랫폼 통합 Wiki 작성 및 운영 환류 절차 (Docs Wiki Authoring)

## When to use
- 사용자가 "Wiki 문서 작성해 줘", "장애 대응 사례집 정리해 줘", "운영 런북 작성해 줘", "통합 Wiki 목차 잡아 줘"라고 요청할 때
- 장애·트러블슈팅을 해결한 직후 재발 방지용 운영 환류 문서를 기록할 때
- 실운영 서버 IP·포트·방화벽 맵, 화면 캡처 중심 사용자 매뉴얼, 회의록, 완료된 과거 로드맵 아카이브를 정리할 때
- **Out of scope**: 코드·릴리스 버전과 원자적으로 동기화되어야 하는 API 명세·DB 스키마·빌드 스크립트 레퍼런스는 `docs/`에 유지하며, Wiki에는 복제하지 않고 링크만 연결합니다.

## Preconditions
- 대상 호스팅 환경(사내 GitLab Premium/CE, GitHub Org/개인, 사내 OpenProject/Confluence 등)을 확인합니다.
- `./references/wiki-platform-patterns.md`, `./assets/sidebar-template.md`, `./assets/runbook-template.md`를 참조합니다.

## Inputs
- 작성할 Wiki 페이지 유형(`home`, `env-map`, `guide`, `runbook`, `limitations`, `archive`) 및 핵심 내용 (필수)
- 호스팅 플랫폼 종류 및 관련 코드 저장소 링크 목록 (선택)

## Procedure
1. **1단계: 통합 Wiki 위치 및 구현 패턴 확정** — `./references/wiki-platform-patterns.md`에 따라 플랫폼당 통합 Wiki 1곳을 확정하고, 하위 코드 저장소의 Wiki 탭 비활성화 원칙을 명시합니다.
2. **2단계: `_Sidebar` 목차 계층 매핑** — `./assets/sidebar-template.md` 표준 목차(`00. Home` ~ `06. Meeting Notes & Archive`) 중 작성할 문서의 정확한 위치와 페이지 슬러그를 결정합니다.
3. **3단계: 유형별 Wiki 문서 초안 작성** — ① **장애 대응 Runbook**: `./assets/runbook-template.md` 기반 **증상 → 원인 → 조치 명령어** 3단 구성 + 근본 코드 개선 필요 시 Issue 연계. ② **Known Limitations**: 임시 우회법 요약 + 원본 `status:known-issue` 이슈 링크 필수. ③ **Home / Architecture Index**: 각 제공자 저장소의 `docs/` SSOT 링크 허브로 구성(복제 금지).
4. **4단계: 보안·SSOT 최종 검수** — 실제 비밀번호·토큰·개인키 원문은 Wiki에서도 마스킹(`<PLACEHOLDER>`)하고, `docs/`와 중복된 API 표·환경변수 표가 있다면 원본 저장소 링크로 치환합니다.
5. **5단계: 저장/반영 안내** — Wiki 저장소 로컬 파일 또는 플랫폼 Wiki에 바로 붙여넣을 수 있는 완성 마크다운을 제공합니다.

## References / Scripts
- [`assets/runbook-template.md`](./assets/runbook-template.md)
- [`assets/sidebar-template.md`](./assets/sidebar-template.md)
- [`references/wiki-platform-patterns.md`](./references/wiki-platform-patterns.md)

## Validation
- API 명세·DB 스키마·빌드 명령어 등 `docs/` 원본 내용이 Wiki에 이중 복제되지 않고 링크로 참조되었는지 확인합니다.
- 장애 대응 Runbook에 증상·원인·조치 명령어 3단 구성이 모두 포함되어 있는지 검증합니다.
- Known Limitations 항목마다 원본 Issue 번호/링크가 누락 없이 연결되었는지 확인합니다.

## Outputs
- 표준 `_Sidebar` 위치가 명시된 완성 Wiki 마크다운 문서, 연관 `docs/` SSOT 링크 및 후속 Issue 연계 안내.

## Safety
- 실운영 비밀번호, API 키, JWT 시크릿, 개인키 원문은 Wiki 문서에도 평문 기재하지 마십시오.
- Wiki 초안을 코드 저장소의 `docs/`에 실수로 커밋하지 않도록 경로를 명확히 구분하십시오.

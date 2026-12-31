# 플랫폼 통합 Wiki 구성 원칙 및 구현 패턴 (`STD-DOC-001` 제5.4조)

## 1. 통합 Wiki 단일화 원칙
- 하나의 멀티레포 플랫폼당 **통합 Wiki는 단 1곳만 활성화**하고, 나머지 개별 코드 저장소의 Wiki 탭은 반드시 비활성화(Disable)합니다.
- API 명세·DB 스키마·표준 빌드 명령어 등 `docs/` 원본(SSOT)을 Wiki에 복제하지 말고, 제공자 저장소의 파일/태그 링크로만 연결합니다.

## 2. 호스팅 플랫폼별 구현 패턴

| 운영 환경 | 권장 그룹핑 단위 | 통합 Wiki 구현 방식 | 하위 코드 저장소 Wiki 탭 |
| :--- | :--- | :--- | :---: |
| **사내 GitLab (`gitlab.ymtech.co.kr`) — Premium / Ultimate** | **Group** 생성 | **Group-level Wiki** 직접 사용 *(Group Labels·Milestones·Board 동시 활용)* | 비활성화 |
| **사내 GitLab (`gitlab.ymtech.co.kr`) — CE (Free)** | **Group** 생성 | Group 내 **허브 프로젝트(`portal` 또는 `docs`) 1개의 Wiki** 사용 *(또는 사내 별도 Wiki)* | 비활성화 |
| **GitHub (`github.com`) — 팀/회사 공동** | **Organization** + `.github` 공통 템플릿 | Org 내 **허브 저장소(`platform-docs`) 1개의 Wiki** 사용 *(GitHub은 Org-level Wiki 미지원)* | 비활성화 |
| **GitHub (`github.com`) — 개인 소유** | 기존 계정 + User-level Project | 대표 저장소 1개(또는 허브 저장소 1개)의 **Wiki** 사용 | 비활성화 |
| **사내 별도 통합 Wiki 보유 시** *(OpenProject / Confluence 등)* | 플랫폼 Space / Project 1개 | **사내 통합 Wiki**에 일원화 *(비개발자·운영팀 접근성 최우수)* | 전부 비활성화 |

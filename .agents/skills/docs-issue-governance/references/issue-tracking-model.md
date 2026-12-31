# 4계층 통합 이슈 추적 모델 (`STD-DOC-001` 제7.1조)

1. **저장소별 Issues (단일 원장 SSOT)**: 실제 코드 수정이 발생하는 저장소에 이슈를 등록합니다.
2. **공통 Milestones**: 릴리스 버전 목표(`v1.1.0` 등) 단위로 묶어 관리합니다.
3. **플랫폼 통합 보드**: GitLab Group Issue Boards / Epics, GitHub Projects, 또는 사내 OpenProject에서 5단계 칸반으로 추적합니다.
   - **표준 5단계 컬럼**: `Backlog` → `Ready` → `In Progress` → `In Review` → `Done`
4. **PR/MR 자동 종료 및 코드 주석 연계**:
   - PR/MR 본문: `Closes #번호` 또는 `Fixes #번호` 필수 기재
   - 코드 내 주석: 고아 `// TODO:` 금지, 반드시 `// TODO(#42): 요약 설명` 형식 사용
   - 크로스-레포 연계: `type:contract` + `area:cross-repo` 라벨 부여 후 대표 이슈 체크리스트에 각 저장소 이슈(`group/project#번호` 또는 `org/repo#번호`) 연결

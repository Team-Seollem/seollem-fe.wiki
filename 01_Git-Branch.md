## 🛠 브랜치 구성

- `main`: 서비스 배포용도의 브랜치
- `dev`: 배포 전, 모든 feature 브랜치 병합 및 테스트용도의 브랜치
- `feature/#issuenumber_issuetitle`: github issue 넘버로 기능 구현
    
    > 예시: feature/#3_ButtonComponent
    > 
- `hotfix` : 핫픽스 필요 시, 빠른 버그 수정과 배포 위한 브랜치
- 백엔드, 프론트엔드 각자 배포버전을 main브랜치에 Tag로 릴리스버전 표시하기 → 서로 호환되는 버전 기록해두기
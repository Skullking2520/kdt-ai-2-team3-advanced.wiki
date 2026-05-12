---

## 🔧 Git 컨벤션

### 🏷 브랜치

기본적으로 Github Flow를 따름

GitHub Flow (깃허브 플로우): 매우 단순한 구조로, 핵심은 main 브랜치 하나만 운영하며 PR(Pull Request)을 통해 코드 리뷰 후 배포합니다. 지속적 통합(CI/CD) 및 당일 수시 배포 팀에 적합합니다.

`main ← [type]/작업-#이슈번호`
급한 버그 시 hotfix 브랜치

deploy 브랜치는 cicd 및 배포, 최종 브랜치 역할, Release로 쓰일 수 있음.

<br />
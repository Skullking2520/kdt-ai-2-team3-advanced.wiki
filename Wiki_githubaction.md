# GitHub Actions & CI/CD 기초

> CI/CD 파이프라인 투입 전 필수 개념 정리. GitHub Actions 기준으로 설명하며, 무중단 배포 전략을 포함한다.

---

## 1. CI/CD 개념

### 1.1 CI (Continuous Integration, 지속적 통합)

코드를 **공유 저장소에 병합할 때마다 자동으로 빌드·테스트**를 실행하는 프로세스.

```
개발자 A  ──┐
개발자 B  ──┼──→  Git Push  →  자동 빌드  →  자동 테스트  →  결과 알림
개발자 C  ──┘
                  ↑ 여기서부터 CI
```

- 목적: 코드 병합 시 발생하는 충돌·오류를 **빠르게 발견**
- 결과가 실패하면 Merge를 차단하여 main 브랜치를 항상 정상 상태로 유지

### 1.2 CD (Continuous Delivery / Deployment, 지속적 배포)

CI를 통과한 코드를 **자동으로 서버에 배포**하는 프로세스.

| 구분 | 설명 |
|------|------|
| **Continuous Delivery** | 배포 준비까지 자동, **최종 배포는 수동 승인** |
| **Continuous Deployment** | 테스트 통과 시 **자동으로 프로덕션까지** 배포 |

```
CI 통과  →  스테이징 배포  →  (승인)  →  프로덕션 배포
                              ↑ Delivery는 여기서 사람이 승인
                                Deployment는 자동으로 진행
```

> **💡 팁**: 실무에서는 스테이징 환경에 자동 배포(Deployment), 프로덕션에는 수동 승인 후 배포(Delivery) 조합을 많이 사용한다.

---

## 2. GitHub Actions 핵심 구성 요소

### 2.1 Workflow 파일 위치

```
my-project/
└── .github/
    └── workflows/
        ├── ci.yml       ← CI 파이프라인
        └── deploy.yml   ← CD 파이프라인
```

- `.github/workflows/` 디렉터리 안에 **YAML 파일**로 작성한다.
- 파일명은 자유롭게 지정 가능하며, 여러 워크플로우를 분리 관리한다.

### 2.2 전체 구조

```yaml
# .github/workflows/ci.yml

name: CI Pipeline          # 워크플로우 이름 (GitHub Actions 탭에 표시)

on:                        # 트리거: 어떤 이벤트에서 실행할지
  push:
    branches: [ "main" ]
  pull_request:
    branches: [ "main" ]

jobs:                      # 실행할 작업 모음
  build:                   # job 이름 (자유롭게 지정)
    runs-on: ubuntu-latest # 실행 환경 (Runner)

    steps:                 # job 안에서 순서대로 실행할 단계
      - name: 코드 체크아웃
        uses: actions/checkout@v4   # 공개 액션 사용

      - name: 빌드 실행
        run: ./gradlew build        # 직접 명령어 실행
```

### 2.3 구성 요소 정의

| 구성 요소 | 설명 |
|---------|------|
| **Workflow** | 전체 자동화 파이프라인. YAML 파일 1개 = Workflow 1개 |
| **Event (on)** | 워크플로우를 실행시키는 트리거 (push, PR, schedule 등) |
| **Job** | 독립적으로 실행되는 작업 단위. 기본적으로 병렬 실행 |
| **Step** | Job 내부의 순차 실행 단계. `uses` 또는 `run` 중 하나 사용 |
| **Action** | 재사용 가능한 Step 패키지 (`uses: actions/checkout@v4`) |
| **Runner** | Job이 실제로 실행되는 서버 (`runs-on: ubuntu-latest`) |

---

## 3. 주요 트리거 (on)

```yaml
on:
  # 특정 브랜치에 push될 때
  push:
    branches: [ "main", "develop" ]

  # 특정 브랜치 대상 PR이 생성/업데이트될 때
  pull_request:
    branches: [ "main" ]

  # 정해진 시간에 자동 실행 (cron 문법)
  schedule:
    - cron: "0 9 * * 1-5"   # 평일 오전 9시 실행

  # GitHub Actions 탭에서 수동 실행 버튼 활성화
  workflow_dispatch:

  # 다른 워크플로우에서 호출
  workflow_call:
```

---

## 4. 핵심 문법

### 4.1 환경변수 & Secret

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest

    env:
      APP_ENV: production          # 워크플로우 전체에서 사용할 환경변수

    steps:
      - name: 배포 실행
        env:
          DB_PASSWORD: ${{ secrets.DB_PASSWORD }}   # GitHub Secrets에서 주입
          SERVER_IP: ${{ secrets.PROD_SERVER_IP }}
        run: |
          echo "서버 IP: $SERVER_IP"
          # secrets 값은 로그에 자동으로 마스킹(***) 처리된다.
```

- **Secrets 등록 위치**: GitHub 저장소 → Settings → Secrets and variables → Actions
- 외부에 노출되면 안 되는 값(API Key, 서버 IP, 비밀번호)은 반드시 Secrets에 등록한다.

> **💡 팁**: `env`에 직접 값을 하드코딩하면 저장소가 공개될 때 노출된다. 민감 정보는 항상 `secrets`를 사용한다.

### 4.2 Job 의존 관계 (needs)

```yaml
jobs:
  test:                      # 1. 테스트 먼저 실행
    runs-on: ubuntu-latest
    steps:
      - run: ./gradlew test

  build:
    needs: test              # 2. test job이 성공해야 실행
    runs-on: ubuntu-latest
    steps:
      - run: ./gradlew build

  deploy:
    needs: build             # 3. build job이 성공해야 실행
    runs-on: ubuntu-latest
    steps:
      - run: echo "배포 실행"
```

### 4.3 조건부 실행 (if)

```yaml
steps:
  - name: 프로덕션 배포
    if: github.ref == 'refs/heads/main'   # main 브랜치일 때만 실행
    run: ./deploy.sh

  - name: 실패 시 알림
    if: failure()   # 이전 step이 실패했을 때만 실행
    run: echo "배포 실패!"
```

### 4.4 아티팩트 (빌드 결과물 공유)

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: ./gradlew build

      # 빌드 결과물을 업로드 (다른 job에서 사용하거나 다운로드 가능)
      - uses: actions/upload-artifact@v4
        with:
          name: app-jar
          path: build/libs/*.jar   # 업로드할 파일 경로

  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      # 이전 job에서 업로드한 아티팩트 다운로드
      - uses: actions/download-artifact@v4
        with:
          name: app-jar
      - run: ls -la   # *.jar 파일이 현재 디렉터리에 존재
```

---

## 5. 실전 예시 — CI 파이프라인 (Java/Spring)

```yaml
# .github/workflows/ci.yml

name: CI

on:
  pull_request:
    branches: [ "main", "develop" ]

jobs:
  test-and-build:
    runs-on: ubuntu-latest

    steps:
      # 1. 소스 코드 체크아웃
      - name: Checkout
        uses: actions/checkout@v4

      # 2. JDK 설정
      - name: JDK 17 설정
        uses: actions/setup-java@v4
        with:
          java-version: "17"
          distribution: "temurin"

      # 3. Gradle 캐시 (의존성 재다운로드 방지 → 빌드 속도 향상)
      - name: Gradle 캐시
        uses: actions/cache@v4
        with:
          path: ~/.gradle/caches
          key: ${{ runner.os }}-gradle-${{ hashFiles('**/*.gradle*') }}

      # 4. 테스트 실행
      - name: 테스트
        run: ./gradlew test

      # 5. 빌드
      - name: 빌드
        run: ./gradlew build -x test   # 테스트는 이미 위에서 실행

      # 6. 빌드 결과물 업로드
      - name: 아티팩트 업로드
        uses: actions/upload-artifact@v4
        with:
          name: app-jar
          path: build/libs/*.jar
```

---

## 6. 실전 예시 — CD 파이프라인 (SSH 배포)

```yaml
# .github/workflows/deploy.yml

name: Deploy to Production

on:
  push:
    branches: [ "main" ]   # main 브랜치 병합 시 자동 배포

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: JDK 17 설정
        uses: actions/setup-java@v4
        with:
          java-version: "17"
          distribution: "temurin"

      - name: 빌드
        run: ./gradlew build -x test

      # SSH로 서버에 JAR 파일 전송 후 재시작
      - name: 서버 배포
        uses: appleboy/ssh-action@v1
        with:
          host: ${{ secrets.SERVER_IP }}         # 서버 공인 IP
          username: ${{ secrets.SERVER_USER }}   # 서버 사용자명 (root 등)
          key: ${{ secrets.SERVER_SSH_KEY }}     # 서버 접속용 개인키 내용
          script: |
            # 빌드된 JAR을 서버로 복사하고 앱을 재시작하는 스크립트
            cd /app
            sudo systemctl stop myapp || true
            sudo cp ~/app-new.jar /app/app.jar
            sudo systemctl start myapp
            echo "배포 완료"
```

- `secrets.SERVER_SSH_KEY`: 개인키 파일의 **내용 전체**를 Secret에 등록한다.

> **💡 팁**: `appleboy/ssh-action`은 SSH 배포에 가장 널리 쓰이는 공개 액션이다. 별도 SSH 설정 없이 Secrets만으로 원격 서버에 명령을 실행할 수 있다.

---

## 7. 무중단 배포 (Zero Downtime Deployment)

### 7.1 왜 필요한가?

```
일반 배포 시:
서비스 중 → [ 앱 중지 ] → [ 새 버전 시작 ] → 서비스 재개
                 ↑ 이 구간에 사용자 요청 → 503 오류 발생

무중단 배포:
서비스 중 → 새 버전 준비 → 트래픽 전환 → 구 버전 종료
                              ↑ 사용자는 오류 없이 서비스 이용
```

### 7.2 Rolling 배포

서버 여러 대를 **한 대씩 순차적으로** 교체하는 방식. 로드 밸런서 필요.

```
배포 전:  LB → [v1] [v1] [v1] [v1]

Step 1:   LB → [v2] [v1] [v1] [v1]   ← 1대 교체
Step 2:   LB → [v2] [v2] [v1] [v1]   ← 2대 교체
Step 3:   LB → [v2] [v2] [v2] [v1]
Step 4:   LB → [v2] [v2] [v2] [v2]   ← 완료

장점: 추가 서버 불필요
단점: 배포 중 v1·v2 혼재, 문제 발생 시 롤백 느림
```

### 7.3 Blue/Green 배포

**동일한 환경을 두 세트** 운영하여 트래픽을 한 번에 전환하는 방식.

```
평상시:   LB → [Blue: v1] (서비스 중)
               [Green: 유휴]

배포 시:
Step 1:   Green에 v2 배포 및 테스트
Step 2:   LB 트래픽을 Blue → Green으로 전환 (순간 전환)
Step 3:   LB → [Green: v2] (서비스 중)
               [Blue: v1]  (대기 → 문제 없으면 종료)

장점: 즉시 롤백 가능 (LB를 Blue로 되돌리기만 하면 됨)
단점: 서버 2배 비용 발생
```

### 7.4 GitHub Actions로 Blue/Green 배포 구현 (개념 흐름)

```yaml
- name: Green 서버에 배포
  uses: appleboy/ssh-action@v1
  with:
    host: ${{ secrets.GREEN_SERVER_IP }}
    username: ${{ secrets.SERVER_USER }}
    key: ${{ secrets.SERVER_SSH_KEY }}
    script: |
      cd /app
      cp app-new.jar app.jar
      systemctl restart myapp
      # Health Check: 앱이 정상 기동될 때까지 대기
      for i in {1..10}; do
        curl -sf http://localhost:8080/health && break
        sleep 5
      done

- name: 로드 밸런서 트래픽 전환 (Green으로)
  run: |
    # NCP 또는 클라우드 CLI로 LB 타겟 전환
    echo "트래픽을 Green 서버로 전환"
```

> **💡 팁**: Blue/Green에서 Health Check 없이 트래픽을 전환하면 새 버전이 기동 중인 상태에서 요청이 들어와 오류가 발생한다. Health Check는 필수다.

---

## 8. 실무 패턴 — 브랜치 전략과 파이프라인 연동

```
브랜치 전략 (Git Flow 간소화)

feature/* 브랜치  →  PR to develop  →  CI 실행 (테스트·빌드)
develop 브랜치    →  push           →  스테이징 서버 자동 배포
main 브랜치       →  push (PR 병합) →  프로덕션 수동 승인 후 배포
```

```yaml
# 환경별 배포 분기 예시
on:
  push:
    branches:
      - develop   # 스테이징 자동 배포
      - main      # 프로덕션 배포

jobs:
  deploy-staging:
    if: github.ref == 'refs/heads/develop'
    runs-on: ubuntu-latest
    steps:
      - run: echo "스테이징 서버에 배포"

  deploy-production:
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    environment: production   # GitHub Environment 보호 규칙 적용 (수동 승인)
    steps:
      - run: echo "프로덕션 서버에 배포"
```

- `environment: production` 설정 후 GitHub → Settings → Environments에서 **Required reviewers(승인자)**를 지정하면 수동 승인 게이트가 활성화된다.

---

## 참고: 주요 공개 액션 목록

| 액션 | 용도 |
|------|------|
| `actions/checkout@v4` | 소스 코드 체크아웃 (필수) |
| `actions/setup-java@v4` | JDK 설정 |
| `actions/setup-node@v4` | Node.js 설정 |
| `actions/cache@v4` | 의존성 캐시 (빌드 속도 향상) |
| `actions/upload-artifact@v4` | 빌드 결과물 업로드 |
| `actions/download-artifact@v4` | 빌드 결과물 다운로드 |
| `appleboy/ssh-action@v1` | SSH 원격 명령 실행 (배포) |
| `docker/build-push-action@v5` | Docker 이미지 빌드 및 Push |

## 참고: 트러블슈팅 체크리스트

```
워크플로우가 실행되지 않을 때
1. [ ] .github/workflows/ 경로가 정확한가?
2. [ ] on.branches 브랜치명이 실제 브랜치명과 일치하는가?
3. [ ] YAML 들여쓰기가 올바른가? (탭 대신 스페이스 2칸 사용)

Step 실패 시
1. [ ] GitHub Actions 탭 → 해당 워크플로우 → 실패한 Step 로그 확인
2. [ ] Secrets 이름이 yml 파일의 ${{ secrets.이름 }}과 일치하는가?
3. [ ] 서버 SSH 접속 시 개인키 내용 전체가 Secret에 등록되어 있는가?
       (-----BEGIN RSA PRIVATE KEY----- 부터 끝까지 포함)
```

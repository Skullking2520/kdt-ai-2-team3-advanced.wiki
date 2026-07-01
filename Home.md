# 📖 프로젝트 위키 (Project Wiki)

이 위키는 프로젝트의 상세 사양과 개발 지식을 공유하기 위해 운영됩니다.

### 1. 🚀 시작하기
* [개발 환경 설정](Wiki_Setup)
* [빌드 및 배포 가이드](Wiki_Deployment)

### 2. 🏗️ 설계 및 아키텍처
* [시스템 구조도](Wiki_Architecture)
* [데이터베이스 ERD](Wiki_Database)
* [API 명세서](Wiki_API)
* [Architecture Decision Record](Wiki_ADR)


### 3. 🛠️ 개발 가이드
* [코딩 컨벤션](Wiki_Convention)
* [Git 브랜치 전략](Wiki_GitStrategy)
* [Git 커밋 메시지 전략](Wiki_Commit)

### 4. 📚 기타
* [자주 묻는 질문(FAQ)](Wiki_FAQ)
* [트러블슈팅(TroubleShooting)](Wiki_TroubleShooting)

### 5. 📖 사용하는 기술 스택 기본 개념 정리하기

#### 공통

Git, Github, Macbook terminal, ai coding tool (생략)

파이썬 패키지 관리 시스템 uv와 ruff 등 린터, 포맷터는 프로젝트 설정 방법 위키나 docs/scaffolding.md 참조

#### 프론트엔드
* [HTML, CSS, JS, npm project, pnpm](Wiki_FE_BASIC)
* [React](Wiki_React)
* [Tailwindcss](Wiki_Tailwindcss)
* [Vite](Wiki_Vite)

#### 백엔드
* [HTTP, DB, API](Wiki_BE_BASIC)
* [OS, Network, DataStructure, Computer Architecture](Wiki_BE_BASIC_OS)
* [Nginx](Wiki_BE_Nginx)
* [Fastapi](Wiki_BE_Fastapi)
* [MYSQL, CloudDB for MySQL](Wiki_BE_MYSQL)
* [Prometheus, Grafana](Wiki_BE_Monitoring)
* [부하테스트 Locust](Wiki_BE_Locust)

#### 인프라와 CI/CD
* [Cloud와 Naver Cloud Platform, SSH](Wiki_INFRA_Basic)
* [Terraform](Wiki_INFRA_Terraform)
* [Github Action](Wiki_githubaction)

#### 클라우드 네이티브
* [가상화, 컨테이너, Docker](Wiki_Docker)

#### 모델 훈련
기본: python, numpy, pandas, Seaborn 등 기본 데이터분석 라이브러리 생략
* [Pytorch, HuggingFace](Wiki_Model_Training_Pytorch_HuggingFace)
* [스미싱 탐지 인코더: Electra, KcElectra](Wiki_Model_Kcelectra)
* [스미싱 이유 디코더: Qwen3 1.7b](Wiki_Model_Qwen)

#### 모델 배포
* [HuggingFace InferenceClient, Endpoint, Langsmith 모니터링](Wiki_MODEL_Deploy_Huggingface)
* [LLM 서빙 추론 엔진](Wiki_MODEL_Inference_Engine)
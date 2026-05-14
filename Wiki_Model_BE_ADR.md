# 📑 아키텍처 결정 기록 (Architecture Decision Records)

이 페이지는 프로젝트의 BE 주요 기술적 결정 사항과 그 배경을 기록하는 공간입니다.

---

## 🟢 ADR 001: Gunicorn 대신 Uvicorn 단독 구동 채택
> **상태:** `수락됨 (Accepted)` | **날짜:** 2026-05-14

### 📝 맥락 (Context)
* FastAPI-Nginx-Prometheus 기반의 Docker Compose 환경 구축 중 ASGI 웹 서버 가동 방식 결정 필요.
* 모니터링 편의성, 리소스 효율성, 워커 재시작 성능을 모두 만족하는 최적의 방안 모색.

### 🎯 결정 (Decision)
Docker 서비스 배포 시 Gunicorn을 제외하고 **Uvicorn을 단독 프로세스로 실행**하도록 `Dockerfile`을 구성합니다. 멀티 프로세스 제어와 라우팅은 인프라 레이어(Nginx)에 전적으로 위임합니다. 

### ⚖️ 대안 및 비교 (Alternatives)
* **Gunicorn + UvicornWorker:** VM 환경에 적합하나, 프로메테우스 멀티프로세스 파일 청소 오버헤드가 크고 메모리 소모가 많아 기각. Gunicorn을 멀티 워커(Multi-worker) 환경으로 실행할 때 Prometheus 메트릭이 꼬이거나 불일치가 발생하는 주된 이유는 각 워커가 독립적인 메모리 공간을 가지며, 메트릭을 공유하지 않기 때문입니다.
* **Uvicorn 멀티 워커 (`--workers`):** 컨테이너 내부 다중화보다 컨테이너 자체를 Scale-out 하는 것이 인프라 관리에 유리하여 k8s에서는 기각 대상이나,
여기서는 docker compose를 쓰기 때문에 워커 개수를 vCPU * 2 + 1인 4개 정도로 합니다.

### 🚀 결과 (Consequences)
* **장점 (+):** 프로메테우스 연동 단순화로 데이터 신뢰성 극대화, 마스터 프로세스 제거로 리소스 경량화, FastAPI 표준 아키텍처 준수.
* **단점 (-):** 파이썬 프로세스 레벨 복구가 없으므로, Docker Compose의 `restart: always` 정책 및 헬스체크 의존도 상승.

<details>

### 1. Prometheus 멀티워커 호환성 (Uvicorn 압승)

Python 환경에서 프로메테우스 메트릭을 수집할 때 가장 골치 아픈 것이 prometheus_client가 멀티 프로세스(Multi-worker) 환경에서 메트릭을 유실하거나 꼬이게 만드는 문제입니다.

Gunicorn + Uvicorn 조합 (매우 불편): Gunicorn 마스터가 워커의 PID를 제어하는 방식이라, 프로메테우스 멀티프로세스 모드(PROMETHEUS_MULTIPROC_DIR)를 쓰려면 별도의 임시 디렉토리를 지정하고 워커가 죽을 때마다 잔여 파일을 청소하는 별도의 스크립트를 직접 짜야 합니다. 그렇지 않으면 워커 재시작 시 메트릭이 꼬입니다.

Uvicorn 단독 (uvicorn --workers / fastapi run): 최신 Uvicorn의 내부 워커 관리자는 공유 메모리나 단일 부모 프로세스 컨텍스트 안에서 비교적 깔끔하게 제어됩니다. 특히, 쿠버네티스 환경이라면 Pod 하나당 단일 Uvicorn 프로세스(1 Worker)만 띄우고, 프로메테우스가 Pod의 Endpoint를 직접 스크랩(Scrape)하는 구조가 표준이기 때문에 Gunicorn의 복잡한 프로세스 관리가 전혀 필요 없습니다.

### 2. 워커 재시작 성능 및 오버헤드 (Uvicorn 승)

Gunicorn + Uvicorn: Gunicorn은 과거 WSGI 시절 설계된 무거운 구조 위에 UvicornWorker라는 '다리(Bridge)'를 하나 더 얹은 형태입니다. 워커가 죽고 재생성될 때, 이 변환 계층의 초기화 오버헤드가 미세하게 존재하며 시그널(SIGTERM) 전달 과정에서 트래픽 드롭이 발생할 확률이 비교적 높습니다.

Uvicorn 단독: Uvicorn 0.3 이후 내장된 멀티프로세스 수퍼바이저 기능이 고도화되어, 죽은 워커의 탐지와 자동 재시작(Respawn) 속도가 Gunicorn보다 가볍고 빠릅니다
</details>

## 🟡 ADR 002: [다음 결정 제목]
<details>
<summary><b>상세 내용 보기 (클릭하여 펼치기)</b></summary>

> **상태:** `제안됨 (Proposed)` | **날짜:** 2026-05-15

### 📝 맥락 (Context)
* 내용 입력...

### 🎯 결정 (Decision)
* 내용 입력...

</details>

---

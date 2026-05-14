```txt
# ADR 001: Gunicorn을 제외하고 Uvicorn 단독 구동 방식을 채택

## 상태 (Status)
수락됨 (Accepted)

## 맥락 (Context)
* FastAPI-Nginx-Prometheus 기반의 Docker Compose 운영 환경을 구축하는 과정에서 파이썬 ASGI 웹 서버 가동 방식의 결정이 필요함.
* 전통적인 `Gunicorn + UvicornWorker` 조합과 최신 `Uvicorn 단독 구동` 방식 중 모니터링 편의성, 리소스 효율성, 워커 재시작 성능을 만족하는 최적의 방안을 선택해야 함.

## 결정 (Decision)
* **결정 사항:** Dockerfile의 ENTRYPOINT/CMD 단계에서 Gunicorn을 사용하지 않고 Uvicorn을 단독 프로세스(`uvicorn main:app --host 0.0.0.0 --port 8000`)로 실행함.
* **구체적인 기술 방식:** 컨테이너 환경의 멀티 프로세스 제어와 트래픽 라우팅은 Nginx 인프라 레이어에 위임하고, 애플리케이션 컨테이너 내부 구조는 단일 워커 구조로 단순화함.

## 대안 (Alternatives)
### 1. Gunicorn + UvicornWorker 조합
* **장점:** VM/베어메탈 환경에서 검증된 강력한 마스터-워커 관리 기능 체계 제공.
* **단점:** 프로메테우스 멀티프로세스 환경 설정(`PROMETHEUS_MULTIPROC_DIR`)이 매우 복잡하며 워커 재시작 시 메트릭 유실 및 파일 정리 스크립트 작성 오버헤드 발생. 중복된 관리 계층으로 인해 메모리 소모량이 큼.

### 2. Uvicorn 멀티 워커 구동 (`uvicorn --workers`)
* **장점:** Gunicorn 없이 프로세스를 다중화할 수 있음.
* **단점:** Nginx가 앞단에 있는 Docker Compose 구조에서는 컨테이너 내부의 멀티 워커 제어보다 컨테이너 자체를 스케일아웃(Scale-out)하는 것이 인프라 관리 관점에서 더 유리함.

## 결과 (Consequences)
* **긍정적 영향:**
  * **Prometheus 연동 단순화:** 컨테이너당 단일 프로세스 구조가 되어 메트릭 수집 시 프로세스 간 동기화 처리가 필요 없으며 데이터 신뢰성이 극대화됨.
  * **경량화 및 성능 향상:** Gunicorn 마스터 프로세스가 소모하던 고유 메모리 오버헤드가 제거되어 리소스 효율성이 상승함.
  * **FastAPI 표준 아키텍처 준수:** 공식 Docker 배포 가이드라인 및 현대적 컨테이너 기반 아키텍처 트렌드와 일치함.
* **부정적 영향:**
  * **컨테이너 수준 복구 의존:** 파이썬 프로세스 레벨의 부활 기능이 없으므로, 애플리케이션의 치명적 에러 발생 시 Docker Compose의 `restart: always` 정책 또는 헬스체크 기반의 컨테이너 재시작 오버헤드에 의존해야 함.
```
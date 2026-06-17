# ADR 001: Model Serving Layer Architecture and Technology Stack Selection
<details> 

## 상태 (Status)
수락됨

## 맥락 (Context)
* 본 프로젝트는 한국어 텍스트 분류를 위한 KcELECTRA 모델과 경량 거대 언어 모델인 Qwen 3 1.7b를 동시에 운용해야 하는 멀티 모델 서빙 환경을 요구한다.
* 프론트엔드(React) 및 애플리케이션 서버(FastAPI)와 연동하여 실시간에 준하는 빠른 추론(Inference) 결과를 반환해야 하므로, 높은 처리량(Throughput)과 낮은 지연 시간(Latency) 확보가 필수적이다.
* 자원의 효율적인 관리와 서빙 인프라의 확장성 및 유지보수 편의성을 보장할 수 있는 아키텍처 구조가 필요하다.

## 결정 (Decision)
모델 서빙 레이어(Model Serving Layer)의 인프라 및 엔진을 **Hugging Face Endpoints(또는 TGI), vLLM, Triton Inference Server** 조합으로 구성한다.
* **Hugging Face Endpoints / TGI**: Hugging Face 생태계와의 높은 호환성을 기반으로 KcELECTRA 및 Qwen 3 모델을 관리하고, Text Generation Inference(TGI)를 통해 텍스트 생성 작업의 서빙 최적화를 이룬다.
* **Inference Engine (vLLM 또는 Triton)**: Qwen 3 1.7b와 같은 LLM 추론을 위해 PagedAttention 기반의 vLLM을 활용하여 메모리 효율성을 극대화하거나, 다양한 프레임워크 모델의 동시 서빙을 위해 Triton Inference Server를 도입하여 동적 배칭(Dynamic Batching) 및 자원 격리를 수행한다.
* **통신 방식**: FastAPI 서버와 서빙 레이어 간의 통신은 REST API(REST Inference) 방식을 채택하여 비동기적(Async)으로 모델 추론을 요청하고 결과를 JSON 형태로 수신한다.

## 대안 (Alternatives)
1. **FastAPI 내부 직접 로드 및 추론 (In-Process Serving)**
   * **장점:** 별도의 서빙 인프라 구축이 필요 없어 초기 아키텍처가 매우 단순함.
   * **단점:** 대규모 추론 요청 시 Python의 GIL(Global Interpreter Lock) 병목 및 메모리 공유 문제로 인해 CPU/GPU 자원 경쟁이 발생하며, 웹 서버와 모델 서빙의 독립적인 스케일 아웃이 불가능함.
2. **TorchServe / TensorFlow Serving 전용 배포**
   * **장점:** 파이토치 및 텐서플로우 모델 배포에 최적화되어 있으며 안정적인 프로덕션 운영이 가능함.
   * **단점:** Qwen 3와 같은 거대 언어 모델(LLM) 서빙에 특화된 최신 최적화 기법(PagedAttention, Continuous Batching 등)을 적용하기 어렵고, 설정 및 파이프라인 구성 오버헤드가 큼.

## 결과 (Consequences)
* **긍정적 영향:**
  * 애플리케이션 레이어(FastAPI)와 모델 서빙 레이어가 완전히 분리되어, 추론 부하 증가 시 서빙 레이어만 독립적으로 스케일 아웃(Scale-out)할 수 있다.
  * vLLM 또는 Triton의 고급 배칭 기술을 활용하여 GPU 메모리 효율성을 극대화하고 동시 요청 처리 성능을 향상시킨다.
  * Hugging Face Endpoints 인프라를 활용함으로써 모델 배포 및 버전 관리가 용이해진다.
* **부정적 영향:**
  * FastAPI 서버와 모델 서버 간의 네트워크 통신(REST Inference) 비용이 발생하여 네트워크 레이턴시가 추가될 수 있다.
  * 관리해야 하는 인프라 구성 요소(FastAPI, DB, HF/TGI, Inference Engine)가 증가함에 따라 배포 및 모니터팅 시스템의 복잡도가 상승한다.
</details>

# ADR 02: GPU 컴퓨팅 배포 플랫폼으로 Modal 선정

<details>

## 상태 (Status)
수락됨

## 맥락 (Context)
* AI 모델 서빙 및 GPU 연산 처리를 위한 안정적이고 효율적인 클라우드 인프라가 필요함
* 초기 개발 및 테스트 단계에서 인프라 구축 및 유지 비용을 최소화해야 함
* 복잡한 쿠버네티스 설정이나 인프라 관리 리소스를 줄이고 코드 중심의 빠른 배포가 필요함

## 결정 (Decision)
* GPU 컴퓨팅 배포 플랫폼으로 **Modal**을 최종 선정함
* 서버리스 가상화 기술을 기반으로 GPU 컨테이너를 정의하고 컨텐츠를 배포하는 방식을 채택함

## 대안 (Alternatives)

<details>
<summary>1. RunPod / Vast.ai</summary>

* **장점:** 시간당 GPU 대여 비용이 저렴함
* **단점:** 인스턴스 기반이라 가동하지 않을 때도 비용이 발생하며, 고정된 인프라 관리 공수가 큼
</details>

<details>
<summary>2. Together AI / Fireworks AI</summary>

* **장점:** 오픈소스 모델을 API 형태로 매우 빠르고 저렴하게 호출할 수 있음
* **단점:** 완전한 커스텀 모델 아키텍처나 독자적인 연산 파이프라인을 구축하기에 유연성이 부족함
</details>

<details>
<summary>3. AWS SageMaker JumpStart</summary>

* **장점:** AWS 에코시스템과의 연동이 강력하고 엔터프라이즈급 보안을 제공함
* **단점:** 초기 설정 및 인프라 구성이 매우 복잡하며, 비용 부담이 커서 초기 단계에 부적합함
</details>

## 결과 (Consequences)
* **긍정적 영향:**
  * **초기 비용 절감:** $30의 무료 크레딧을 활용하여 무비용으로 프로토타입 검증 가능
  * **서버리스 효율성:** 요청이 없을 때는 비용이 0원에 수렴하여 불필요한 인프라 유지비 방지
  * **개발 생산성:** 복잡한 Docker, Kubernetes 설정 없이 파이썬 코드로 GPU 인프라 제어 가능
* **부정적 영향:**
  * **콜드 스타트:** 서버리스 특성상 첫 요청 시 GPU 컨테이너가 준비되는 대기 시간이 존재함
  * **락인 효과:** Modal 전용 SDK 및 프레임워크 문법에 의존하므로 향후 타 클라우드 이전 시 리팩토링 필요
</details>

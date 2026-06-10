# ai_service 현황

## 담당 범위
- ai_service 폴더 전체 담당
- ai_monitoring 폴더는 아직 연습용이자 참고파일
- fe, be, data 엔지니어와 합치기 전 ai_service 쪽 진행 상황 정리

## 목적
- LLM 기반 inference, RAG 파이프라인, 평가 실험 코드 관리
- 로컬 FastAPI로 LangGraph / Chroma RAG 흐름 검증
- 모델 학습/평가/추론 실험 분리

## 구조
- `encoder/`
  - KcELECTRA Encoder 학습·평가·선택 모델
- `decoder/`
  - Qwen2.5 1.7b Decoder 기반 few-shot 스미싱 이유 출력기
- `src/ai_service/`
  - 핵심 Python 패키지
  - FastAPI API, LangGraph 그래프, RAG, 모델/임베딩, 평가 모듈

## 주요 구성
- `src/ai_service/main.py`
  - FastAPI 앱 진입점
- `src/ai_service/api/routes.py`
  - vectordb upsert/retrieve, graph invoke, health check 엔드포인트
- `src/ai_service/core/graph.py`
  - LangGraph 애플리케이션 정의
- `src/ai_service/core/tools.py`
  - RAG 도구 및 VectorDB 검색 연결
- `src/ai_service/models/embeddings.py`
  - 임베딩 모델 래퍼
- `src/ai_service/vectordb/chroma_client.py`
  - Chroma PersistentClient 기반 문서 저장/검색
- `src/ai_service/vectordb/pinecone_client.py`
  - Pinecone 클라이언트 정의
- `src/ai_service/evaluation/evaluator.py`
  - RAGAS 평가 실행기
- `src/ai_service/evaluation/metrics.py`
  - RAGAS 메트릭 정의
- `src/ai_service/run_eval.py`
  - golden dataset 기반 일괄 평가 스크립트

## 현재 기능 상태
### 완성
- FastAPI 로컬 실행 환경 구성
- `GET /api/v1/health`
- `POST /api/v1/vectordb/upsert`
- `POST /api/v1/vectordb/retrieve`
- `POST /api/v1/graph/invoke`
- `route_override`로 RAG 경로 강제 실행 가능
- RAGAS 기반 평가 파이프라인 구현
- run_eval.py를 통한 golden dataset 평가 및 CSV 저장

### 실험/검증
- LangGraph + Chroma RAG 흐름 로컬 테스트
- Ollama / Chroma / Embedding 연동 검증
- RAGAS 평가 시 Langfuse callback 포함

## 실행 방법
```bash
cd ai_service
uv run uvicorn ai_service.main:app --reload --port 8080
# ollama는 다운로드 후 ollama run <모델명>해야 http://localhost:11434로 접근 가능
# <모델명>은 현재 개인적으로 hf.co/bartowski/Qwen2.5-7B-Instruct-GGUF:Q5_K_M를 쓰고 있습니다. (hf.co: 허깅페이스 모델 다운로드)
```

## 주요 테스트 엔드포인트
- `GET /api/v1/health`
- `POST /api/v1/vectordb/upsert`
- `POST /api/v1/vectordb/retrieve`
- `POST /api/v1/graph/invoke` -> 백엔드에서 인코더 이후 호출할 것! (랭그래프이긴 한데 일단)

## RAG 평가
- `src/ai_service/run_eval.py`
- 평가 흐름
  1. `data/golden_dataset.json` 로드
  2. `RAGGraphEvaluator.evaluate_dataset` 실행
  3. LangGraph 결과 → RAGAS 스키마로 변환 → `ragas.evaluate`
  4. 결과 CSV 저장

## 의존성
- Python 3.12
- 주요 패키지
  - `fastapi`
  - `uvicorn`
  - `langchain`
  - `langgraph`
  - `chromadb`
  - `ragas==0.3.9`
  - `langchain-ollama`
  - `pinecone` # 운영 환경용으로 고려중
  - `langchain-community`

## 통합 시 확인 포인트
- BE와 통합 시 FastAPI 포트/경로 충돌 조정 -> 8080포트로 이동
- FE와 통합 시 `graph/invoke` 요청 스펙, `route_override` 옵션 공유
- DATA와 통합 시 Chroma/Pinecone DB 스키마 및 임베딩 모델 일치
- 환경 변수
  - Ollama 모델명
  - Langfuse API 키
  - OpenAI 키
  - Chroma/Pinecone 접속 정보

## 차기 작업
- metrics.py LLM/임베딩 모델 환경변수 주입
- `evaluate()` 예외 처리 및 재시도 로직 추가
- `retrieved_contexts` 타입 검증 강화
- 통합 후 API 계약 명세 문서화

## 참고
- README.md에 로컬 API 테스트 설명 포함
- pyproject.toml에 패키지 의존성 정의되어 있음
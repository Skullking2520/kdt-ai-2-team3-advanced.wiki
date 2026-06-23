# 심화프로젝트 중간

RAG + LLM 성능 비교 및 대규모 전처리 파이프라인

# 심화프로젝트 중간

## 대규모 통합 파이프라인 구축

### 나노바나나2 초안 버전

<img width="1408" height="768" alt="Gemini_Generated_Image_qy0u25qy0u25qy0u" src="https://github.com/user-attachments/assets/a6d6842f-6f72-49f3-8017-12ddadf405d5" />

### 중간 발표용 mermaid 버전

```mermaid
graph TD
    %% 스타일 레이아웃 정의
    classDef fe fill:#4D96FF,stroke:#333,stroke-width:2px,color:#fff;
    classDef be fill:#6BCB77,stroke:#333,stroke-width:2px,color:#fff;
    classDef db fill:#FFD93D,stroke:#333,stroke-width:2px,color:#000;
    classDef ai fill:#FF6B6B,stroke:#333,stroke-width:2px,color:#fff;
    classDef de fill:#9B5DE5,stroke:#333,stroke-width:2px,color:#fff;
    classDef monitor fill:#4F5D75,stroke:#333,stroke-width:2px,color:#fff;

    %% 1. 프론트엔드 영역
    subgraph Frontend [UI Layer]
        FE_React[1. React Frontend<br>의심 SMS 문자 / 이미지 업로드]:::fe
    end

    %% 2. 백엔드 및 1차 탐지 영역
    subgraph Backend [Core API & 1st Line Defense]
        BE_FastAPI[2. FastAPI Web Server]:::be
        OCR_Engine[PaddleOCR / ClovaOCR<br>이미지 내 텍스트 추출]:::be
        DB_MySQL[(3. MySQL<br>정적 패턴 매칭)]:::db
        AI_Electra[4. KC-Electra<br>고속 딥러닝 탐지]:::ai
    end

    %% 3. sLLM 및 RAG 추론 영역
    subgraph AI_Engine [Advanced Multi-Stage Reasoning]
        LG_Router{5. LangGraph Router<br>제로데이 패턴 감지}:::ai
        Chroma_DB[(6. ChromaDB<br>Vector 지식 베이스)]:::db
        sLLM_Ollama[Qwen2.5-7B-Instruct<br>Q5_K_M.gguf / Ollama]:::ai
    end

    %% 4. 데이터 엔지니어링 영역 (주기적 배치)
    subgraph Data_Pipeline [Data Engineering Pipeline]
        News_API[보안 뉴스 및 블로그 API]:::de
        DE_Lanes[DuckDB / S3<br>전처리 및 임베딩]:::de
        Scheduler[APScheduler<br>주기적 자동 인덱싱]:::de
    end

    %% 5. 모니터링 영역
    subgraph Observability [MLOps & QA]
        LangFuse_Dash[7. LangFuse<br>@observe 트레이싱]:::monitor
    end

    %% 실시간 탐지 흐름 연결
    FE_React -->|의심 메시지 전송| BE_FastAPI
    BE_FastAPI -->|이미지 포함 시| OCR_Engine
    OCR_Engine -->|추출된 텍스트 합류| DB_MySQL
    BE_FastAPI -->|1차 검증| DB_MySQL
    DB_MySQL -->|정적 패턴 미매칭 시| AI_Electra
    
    AI_Electra -->|모호함 / 제로데이 의심 분기| LG_Router
    LG_Router -->|ZERODAY_PATTERN| Chroma_DB
    Chroma_DB -->|관련 컨텍스트 반환| sLLM_Ollama
    LG_Router -->|GENERAL_REASON / RAG 결과 병합| sLLM_Ollama
    
    sLLM_Ollama -->|최종 판단 사유 JSON| BE_FastAPI
    BE_FastAPI -->|클라이언트 반환| FE_React

    %% 데이터 엔지니어링 흐름 연결
    News_API --> DE_Lanes --> Scheduler -->|주기적 적재| Chroma_DB

    %% 모니터링 흐름 연결
    sLLM_Ollama -.->|추론 로그 기록| LangFuse_Dash
    LG_Router -.->|라우팅 이력 기록| LangFuse_Dash

    %% 스타일 적용
    class FE_React fe;
    class BE_FastAPI,OCR_Engine be;
    class DB_MySQL,Chroma_DB db;
    class AI_Electra,LG_Router,sLLM_Ollama ai;
    class News_API,DE_Lanes,Scheduler de;
    class LangFuse_Dash monitor;
```

### 전체 sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    actor User as 사용자
    participant FE as React Frontend
    participant BE as FastAPI Server
    participant OCR as OCR Engine (Paddle/Clova)
    participant DB as MySQL (Static Pattern)
    participant EL as KC-Electra (Fast Model)
    participant LG as LangGraph (sLLM + ChromaDB)
    participant LF as LangFuse Monitor

    User->>FE: 의심 문자 수신 및 업로드 (텍스트 또는 이미지)
    FE->>BE: POST /api/v1/analyze
    
    alt 이미지가 첨부된 경우
        BE->>OCR: 이미지 데이터 전달
        OCR-->>BE: 텍스트 추출 결과 반환
    end

    BE->>DB: [1차 검증] 정적 패턴 매칭 쿼리
    alt 블랙리스트 매칭 성공
        DB-->>BE: 스미싱 확정 결과 반환 (즉시 종료)
    else 정적 패턴 미매칭 (애매함 감지)
        DB->>EL: [2차 검증] 텍스트 전달
        
        alt KC-Electra에서 정상/스미싱 99% 확신
            EL-->>BE: 고속 분류 결과 반환 (즉시 종료)
        else 분류 확률 모호 (제로데이 패턴 의심)
            EL->>LG: [3차 검증] 랭그래프 Naive-RAG 구동
            critical 랭그래프 내부 파이프라인
                LG->>LG: Router 노드 분기 판단
                LG->>LG: ChromaDB 관련 보안 지식 검색
                LG->>LG: Ollama Qwen2.5 추론 (Few-Shot 적용)
            end
            LG-->>BE: 구조화된 JSON 응답 반환 {"is_smishing": true, "reason": "..."}
            LG-->>LF: 추론 전체 트레이싱 로그 전송 (@observe)
        end
    end

    BE-->>FE: 최종 분석 리포트 반환 (JSON)
    FE-->>User: 결과 화면 UI 시각화 (경고 알림)
```

# 심화프로젝트 최종

```mermaid
graph TD
    %% 스타일 레이아웃 정의
    classDef fe fill:#4D96FF,stroke:#333,stroke-width:2px,color:#fff;
    classDef be fill:#6BCB77,stroke:#333,stroke-width:2px,color:#fff;
    classDef db fill:#FFD93D,stroke:#333,stroke-width:2px,color:#000;
    classDef ai fill:#FF6B6B,stroke:#333,stroke-width:2px,color:#fff;
    classDef de fill:#9B5DE5,stroke:#333,stroke-width:2px,color:#fff;
    classDef monitor fill:#4F5D75,stroke:#333,stroke-width:2px,color:#fff;

    %% 1. 프론트엔드 영역
    subgraph Frontend [UI Layer]
        FE_React[1. React Frontend<br>의심 SMS 문자 / 이미지 업로드]:::fe
    end

    %% 2. 백엔드 및 1차 탐지 영역
    subgraph Backend [Core API & 1st Line Defense]
        BE_FastAPI[2. FastAPI Web Server]:::be
        OCR_Engine[PaddleOCR / ClovaOCR<br>이미지 내 텍스트 추출]:::be
        DB_MySQL[(3. MySQL<br>정적 패턴 매칭)]:::db
        AI_Electra[4. KC-Electra<br>고속 딥러닝 탐지]:::ai
    end

    %% 3. sLLM 및 RAG 추론 영역
    subgraph AI_Engine [Advanced Multi-Stage Reasoning]
        LG_Router{5. LangGraph Router<br>제로데이 패턴 감지}:::ai
        Pinecone_DB[(6. Pinecone<br>Vector 지식 베이스)]:::db
        sLLM_vLLM[Qwen2.5-7B-Instruct<br>AWS / vLLM]:::ai
    end

    %% 4. 데이터 엔지니어링 영역 (주기적 배치)
    subgraph Data_Pipeline [Data Engineering Pipeline]
        News_API[보안 뉴스 및 블로그 API]:::de
        DE_Lanes[DuckDB / S3<br>전처리 및 임베딩]:::de
        Scheduler[APScheduler<br>주기적 자동 인덱싱]:::de
        Scheduler[Cleanlab<br>모델의 예측 확률(Predicted Probabilities)과 기존 레이블(Noisy Labels)을 비교하여, 라벨이 잘못되었을 확률을 추정하고 수정]:::de
    end

    %% 5. 모니터링 영역
    subgraph Observability [MLOps & QA]
        LangFuse_Dash[7. LangFuse<br>@observe 트레이싱]:::monitor
    end

    %% 실시간 탐지 흐름 연결
    FE_React -->|의심 메시지 전송| BE_FastAPI
    BE_FastAPI -->|이미지 포함 시| OCR_Engine
    OCR_Engine -->|추출된 텍스트 합류| DB_MySQL
    BE_FastAPI -->|1차 검증| DB_MySQL
    DB_MySQL -->|정적 패턴 미매칭 시| AI_Electra
    
    AI_Electra -->|모호함 / 제로데이 의심 분기| LG_Router
    LG_Router -->|ZERODAY_PATTERN| 
    Pinecone_DB -->|관련 컨텍스트 반환| sLLM_vLLM
    LG_Router -->|GENERAL_REASON / RAG 결과 병합| sLLM_vLLM
    
    sLLM_vLLM -->|최종 판단 사유 JSON| BE_FastAPI
    BE_FastAPI -->|클라이언트 반환| FE_React

    %% 데이터 엔지니어링 흐름 연결
    News_API --> DE_Lanes --> Scheduler -->|주기적 적재| Pinecone_DB

    %% 모니터링 흐름 연결
    sLLM_vLLM -.->|추론 로그 기록| LangFuse_Dash
    LG_Router -.->|라우팅 이력 기록| LangFuse_Dash

    %% 스타일 적용
    class FE_React fe;
    class BE_FastAPI,OCR_Engine be;
    class DB_MySQL,Pinecone_DB db;
    class AI_Electra,LG_Router,sLLM_vLLM ai;
    class News_API,DE_Lanes,Scheduler de;
    class LangFuse_Dash monitor;
```
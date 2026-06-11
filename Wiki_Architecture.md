# 기본프로젝트 중간

```mermaid
graph TD
    subgraph Client_Side [User Interface]
        UI[Streamlit Web Page]
        Input[Smishing Candidate Text Input]
    end

    subgraph Local_Server [Local Environment]
        App[Streamlit App Script]
        
        subgraph Model_Pipeline [Inference Engine]
            TK[Huggingface Tokenizer: KcELECTRA]
            MDL[KcELECTRA Encoder Model]
            Post[Post-processing: Softmax/Argmax]
        end
        
        Cache[(Streamlit Cache: @st.cache_resource)]
    end

    Input --> UI
    UI --> App
    App --> Cache
    Cache -.->|Load Once| MDL
    App --> TK
    TK --> MDL
    MDL --> Post
    Post --> UI
```

# 기본프로젝트 최종

### 전체 아키텍쳐 

```mermaid
graph TD
    subgraph Frontend_Layer [Presentation Layer]
        React[React + TailwindCSS + Vite]
    end

    subgraph Backend_Layer [Application Layer]
        FastAPI[FastAPI Server]
        DB[(MySQL)]
    end

    subgraph Inference_Layer [Model Serving Layer]
        HF[Hugging Face Endpoints / TGI]
        Engine[Inference Engine: vLLM or Triton]
        Model_KC[KcELECTRA Model]
        Model_Qwen[Qwen 3 1.7b Model]
    end

    %% Flow Start
    React -->|1. Async API Request| FastAPI
    FastAPI -->|2. Check Static DB| DB
    
    %% Branch 1: DB Match
    DB -->|3. Found in DB?| Cond_DB{is_smishing?}
    Cond_DB -->|Yes: Static Block| FastAPI
    
    %% Branch 2: DB Miss -> KcELECTRA Inference
    Cond_DB -->|No: Dynamic Check| HF
    HF -->|4. REST Inference| Engine
    Engine --> Model_KC
    
    %% Branch 3: KcELECTRA Result Check
    Model_KC -->|5. Logits/Results| FastAPI
    FastAPI -->|6. Model Judgement| Cond_KC{is_smishing?}
    
    %% Branch 4: KcELECTRA says No
    Cond_KC -->|No: Normal Text| React
    
    %% Branch 5: KcELECTRA says Yes -> Deep Analysis via Qwen
    Cond_KC -->|Yes: Deep Analysis| Model_Qwen
    Model_Qwen -->|7. Generative Analysis| FastAPI
    
    %% Final Return to Frontend
    FastAPI -->|8. JSON Response| React

    %% Node Styles
    style Cond_DB fill:#fff2cc,stroke:#d6b656,stroke-width:2px;
    style Cond_KC fill:#fff2cc,stroke:#d6b656,stroke-width:2px;

```

# ncp 아키텍쳐

<img width="1024" height="572" alt="Image" src="https://github.com/user-attachments/assets/e0556c75-a52b-47c6-a9c9-adaa3efa3191" />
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

# 심화프로젝트 최종
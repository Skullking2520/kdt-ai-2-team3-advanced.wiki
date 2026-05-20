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
graph LR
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
        Model[KcELECTRA / Qwen 3 1.7b]
    end

    %% Flow
    React -->|Async API Request| FastAPI
    FastAPI -->|Validate & Store| DB
    FastAPI -->|REST Inference| HF
    HF --> Engine
    Engine --> Model
    Model -->|Logits/Results| FastAPI
    FastAPI -->|JSON Response| React
```

# ncp 아키텍쳐

<img width="1024" height="572" alt="Image" src="https://github.com/user-attachments/assets/e0556c75-a52b-47c6-a9c9-adaa3efa3191" />
# 심화프로젝트 중간

RAG + LLM 성능 비교 및 대규모 전처리 파이프라인

# 심화프로젝트 최종

대규모 통합 파이프라인 구축
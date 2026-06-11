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

대규모 통합 파이프라인 구축

<img width="1408" height="768" alt="Gemini_Generated_Image_qy0u25qy0u25qy0u" src="https://github.com/user-attachments/assets/a6d6842f-6f72-49f3-8017-12ddadf405d5" />


# 심화프로젝트 최종
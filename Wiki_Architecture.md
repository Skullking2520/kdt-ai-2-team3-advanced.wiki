# 기본프로젝트 중간

```mermaid
graph TD
    subgraph Client_Side [User Interface]
        UI[Streamlit Web Page]
        Input[Text Input / File Upload]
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

# 심화프로젝트 중간

# 심화프로젝트 최종
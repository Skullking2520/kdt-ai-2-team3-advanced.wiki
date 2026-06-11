# Backend ERD Basic

```mermaid
erDiagram
    MODEL_INFO ||--o{ SMISHING_LOGS : "has logs"

    MODEL_INFO {
        int id PK "auto_increment"
        string model_name "varchar(100), not null"
        string encoder_version "varchar(50), nullable"
        string decoder_version "varchar(50), nullable"
        boolean is_active "default true"
        timestamp created_at "default now"
    }

    SMISHING_LOGS {
        int id PK "auto_increment"
        text message_content "not null"
        boolean is_smishing "not null"
        numeric ai_score "numeric(5,4), nullable"
        text reasoning "decoder output, nullable"
        int model_id FK "model_info.id, nullable"
        timestamp created_at "default now"
    }

    STATIC_PATTERNS {
        int id PK "auto_increment"
        enum pattern_type "URL | PHONE | KEYWORD, not null"
        string pattern_value "varchar(255), indexed, not null"
        string description "varchar(255), nullable"
        timestamp created_at "default now"
    }
```

# Backend 심화 MySQL ERD 설계

# Backend 심화 VectorDB Schema 설계
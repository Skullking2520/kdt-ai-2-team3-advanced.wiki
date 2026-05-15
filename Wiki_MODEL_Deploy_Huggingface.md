# HuggingFace 추론 배포 기초

> 모델 파인튜닝 후 실제 서비스 배포에 필요한 핵심 개념 정리. InferenceClient 기준으로 설명하며, Inference Endpoints·handler.py·LangSmith 모니터링을 포함한다.

---

## 1. 배포 방식 개요

파인튜닝된 모델을 실제 서비스에 연결하는 방법은 크게 세 가지다.

```
┌──────────────────────────────────────────────────────────┐
│  배포 옵션 비교                                            │
│                                                           │
│  1. Inference Providers   → HF Hub 공개 모델 즉시 API 호출 │
│  2. Inference Endpoints   → 내 모델 전용 유료 서버 운영    │
│  3. 자체 서버 (Self-host) → FastAPI 등으로 직접 서빙       │
└──────────────────────────────────────────────────────────┘
```

| 방식 | 비용 | 설정 난이도 | 주 용도 |
|------|------|-----------|--------|
| **Inference Providers** | 무료/종량제 | 매우 낮음 | 공개 모델 빠른 프로토타이핑 |
| **Inference Endpoints** | 유료 (시간당) | 낮음 | 파인튜닝 모델 프로덕션 배포 |
| **Self-host** | 인프라 비용 | 높음 | 완전한 제어가 필요한 경우 |

---

## 2. Inference Providers & InferenceClient

### 2.1 Inference Providers란?

HuggingFace Hub에 공개된 모델을 **별도 서버 없이 API로 즉시 호출**할 수 있는 서비스.
AWS, Google 등 다양한 공급자의 인프라를 HF가 중개한다.

### 2.2 InferenceClient 설치 및 기본 사용

```bash
pip install huggingface_hub
```

```python
from huggingface_hub import InferenceClient

# HF_TOKEN: https://huggingface.co/settings/tokens 에서 발급
client = InferenceClient(
    model="meta-llama/Llama-3.2-1B-Instruct",
    token="hf_xxxxxxxxxxxxxxxxxxxxxxxx",   # 또는 환경변수 HF_TOKEN
)
```

### 2.3 텍스트 생성 (Chat Completion)

```python
# OpenAI 호환 인터페이스 (messages 형식)
response = client.chat.completions.create(
    model="meta-llama/Llama-3.2-1B-Instruct",
    messages=[
        {"role": "system", "content": "당신은 친절한 고객 상담 AI입니다."},
        {"role": "user",   "content": "반품 정책이 어떻게 되나요?"},
    ],
    max_tokens=512,
    temperature=0.7,
)

# 응답 추출
answer = response.choices[0].message.content
print(answer)
```

### 2.4 스트리밍 응답

```python
# 토큰이 생성될 때마다 즉시 출력 (챗봇 UX에 필수)
stream = client.chat.completions.create(
    model="meta-llama/Llama-3.2-1B-Instruct",
    messages=[{"role": "user", "content": "파이썬이란 무엇인가요?"}],
    max_tokens=512,
    stream=True,   # 스트리밍 활성화
)

for chunk in stream:
    delta = chunk.choices[0].delta.content
    if delta:
        print(delta, end="", flush=True)
```

### 2.5 태스크별 호출 방법

```python
# 텍스트 분류
result = client.text_classification("이 제품 정말 좋아요!")
# [ClassificationOutput(label='POSITIVE', score=0.998)]

# 임베딩 생성 (벡터 DB 저장, 유사도 검색에 사용)
embedding = client.feature_extraction("안녕하세요")
# numpy array (768,) 또는 (1536,) 형태의 벡터

# 번역
translated = client.translation("Hello, how are you?", src_lang="en", tgt_lang="ko")

# 요약
summary = client.summarization("매우 긴 문서 내용...", max_length=150)
```

> **💡 팁**: `InferenceClient`는 OpenAI SDK와 인터페이스가 동일하므로, `base_url`과 `api_key`만 교체하면 OpenAI ↔ HuggingFace 간 전환이 가능하다.

---

## 3. Inference Endpoints (전용 엔드포인트)

### 3.1 개념

내 파인튜닝 모델을 **전용 GPU 서버에 배포**하여 전용 API URL을 부여받는 서비스.
공개 모델 공유 없이 프라이빗하게 운영 가능하다.

```
HF Hub (모델 저장)
      ↓ 배포
Inference Endpoint (전용 서버)
      ↓ API URL 발급
https://xxxx.us-east-1.aws.endpoints.huggingface.cloud
      ↓ 호출
InferenceClient / REST API
```

### 3.2 콘솔에서 Endpoint 생성

```
1. https://ui.endpoints.huggingface.co 접속
2. "New Endpoint" 클릭
3. 설정:
   - Repository:    my-org/my-finetuned-model   (내 모델 ID)
   - Cloud:         AWS / GCP / Azure
   - Region:        us-east-1 (또는 가까운 리전)
   - Instance Type: GPU 선택 (Llama 7B → nvidia-l4 이상 권장)
   - Security:      Protected (토큰 인증 필요) 권장
4. "Create Endpoint" 클릭 → 수 분 후 URL 발급
```

### 3.3 Endpoint 호출

```python
from huggingface_hub import InferenceClient

# 발급된 전용 URL로 교체
endpoint_url = "https://xxxx.us-east-1.aws.endpoints.huggingface.cloud"

client = InferenceClient(
    model=endpoint_url,
    token="hf_xxxxxxxxxxxxxxxxxxxxxxxx",
)

response = client.chat.completions.create(
    messages=[{"role": "user", "content": "안녕하세요"}],
    max_tokens=256,
)
print(response.choices[0].message.content)
```

```python
# requests로 직접 REST 호출도 가능
import requests

headers = {"Authorization": f"Bearer hf_xxxxxxxx"}
payload = {
    "inputs": "안녕하세요, 오늘 날씨가",
    "parameters": {"max_new_tokens": 100, "temperature": 0.7},
}

response = requests.post(endpoint_url, headers=headers, json=payload)
print(response.json())
```

> **💡 팁**: Endpoint는 사용하지 않을 때 **Paused** 상태로 전환하면 비용이 발생하지 않는다. 운영 중에는 Auto-scaling을 설정해 트래픽에 따라 인스턴스 수를 조절한다.

---

## 4. 모델 파일 구조

### 4.1 HuggingFace Hub 모델 저장소 구성

```
my-org/my-finetuned-model/
├── config.json              ← 모델 아키텍처 설정
├── tokenizer.json           ← 토크나이저 어휘
├── tokenizer_config.json    ← 토크나이저 설정
├── special_tokens_map.json  ← 특수 토큰 정의
├── model.safetensors        ← 모델 가중치 (safetensors 형식 권장)
│   또는
│   pytorch_model.bin        ← 구형 가중치 형식
├── generation_config.json   ← 기본 생성 파라미터 (선택)
└── handler.py               ← 커스텀 전처리/후처리 (선택)
```

**주요 파일 역할**

| 파일 | 역할 |
|------|------|
| `config.json` | 레이어 수·히든 크기 등 모델 구조 정의. 수동 수정 금지 |
| `tokenizer.json` | 어휘(vocabulary) 및 토크나이징 규칙 |
| `model.safetensors` | 실제 가중치. 보안상 `.bin`보다 safetensors 선호 |
| `generation_config.json` | temperature·max_new_tokens 기본값 지정 |
| `handler.py` | Endpoint 배포 시 커스텀 로직 삽입 포인트 |

### 4.2 generation_config.json 예시

```json
{
  "max_new_tokens": 512,
  "temperature": 0.7,
  "top_p": 0.9,
  "repetition_penalty": 1.1,
  "do_sample": true,
  "eos_token_id": 2,
  "pad_token_id": 2
}
```

---

## 5. handler.py — 커스텀 전처리/후처리

### 5.1 handler.py란?

Inference Endpoint 배포 시 **입력 전처리·모델 호출·출력 후처리를 커스터마이징**하는 파일.
모델 저장소 루트에 위치시키면 Endpoint가 자동으로 인식한다.

### 5.2 기본 구조

```python
# handler.py

from transformers import pipeline
from typing import Any

class EndpointHandler:
    def __init__(self, path=""):
        # Endpoint 기동 시 1회 실행 — 모델 로드
        self.pipeline = pipeline(
            "text-generation",
            model=path,            # Endpoint가 path를 자동으로 전달
            device_map="auto",
        )

    def __call__(self, data: dict[str, Any]) -> list[dict[str, Any]]:
        # 매 요청마다 실행 — 전처리 → 추론 → 후처리
        inputs = data.get("inputs", "")
        parameters = data.get("parameters", {})

        # 전처리: 프롬프트 포맷 적용
        prompt = f"### 질문:\n{inputs}\n\n### 답변:\n"

        # 모델 추론
        outputs = self.pipeline(prompt, **parameters)

        # 후처리: 프롬프트 부분 제거, 결과만 반환
        generated = outputs[0]["generated_text"]
        answer = generated.split("### 답변:\n")[-1].strip()

        return [{"generated_text": answer}]
```

### 5.3 입력 유효성 검사 포함 예시

```python
# handler.py — 실무용 전처리/후처리 예시

import re
from transformers import AutoTokenizer, AutoModelForCausalLM
import torch

class EndpointHandler:
    def __init__(self, path=""):
        self.tokenizer = AutoTokenizer.from_pretrained(path)
        self.model = AutoModelForCausalLM.from_pretrained(
            path,
            torch_dtype=torch.float16,
            device_map="auto",
        )
        self.max_input_length = 512

    def preprocess(self, text: str) -> str:
        """입력 정제: 과도한 공백·특수문자 제거"""
        text = text.strip()
        text = re.sub(r"\s+", " ", text)          # 연속 공백 단일화
        if len(text) > 500:
            text = text[:500]                      # 길이 제한
        return f"### 질문:\n{text}\n\n### 답변:\n"

    def postprocess(self, output: str, prompt: str) -> str:
        """출력 정제: 프롬프트 제거, 불필요한 반복 제거"""
        answer = output[len(prompt):].strip()
        # 첫 번째 문단만 추출 (모델이 과도하게 생성하는 경우)
        answer = answer.split("\n\n")[0]
        return answer

    def __call__(self, data: dict) -> list[dict]:
        inputs = data.get("inputs", "")
        if not inputs:
            return [{"error": "inputs 필드가 비어있습니다."}]

        prompt = self.preprocess(inputs)

        tokens = self.tokenizer(
            prompt,
            return_tensors="pt",
            truncation=True,
            max_length=self.max_input_length,
        ).to(self.model.device)

        with torch.no_grad():
            output_ids = self.model.generate(
                **tokens,
                max_new_tokens=256,
                temperature=0.7,
                do_sample=True,
                repetition_penalty=1.1,
            )

        output_text = self.tokenizer.decode(output_ids[0], skip_special_tokens=True)
        answer = self.postprocess(output_text, prompt)

        return [{"generated_text": answer}]
```

> **💡 팁**: `__init__`에서 모델 로드가 실패하면 Endpoint가 기동되지 않는다. 로드 중 오류는 HF Endpoint 콘솔의 **Logs** 탭에서 확인한다.

---

## 6. LangSmith 모니터링 통합

### 6.1 LangSmith란?

LLM 애플리케이션의 **입력·출력·레이턴시·오류를 추적·시각화**하는 모니터링 플랫폼.
LangChain과 함께 사용하거나 단독으로 SDK를 통해 연동한다.

```bash
pip install langsmith
```

### 6.2 환경변수 설정

```bash
# .env 파일 또는 서버 환경변수
LANGCHAIN_TRACING_V2=true
LANGCHAIN_ENDPOINT=https://api.smith.langchain.com
LANGCHAIN_API_KEY=ls_xxxxxxxxxxxxxxxxxxxxxxxx   # https://smith.langchain.com 에서 발급
LANGCHAIN_PROJECT=my-llm-project                # 프로젝트명
```

### 6.3 InferenceClient + LangSmith 연동

```python
import os
from huggingface_hub import InferenceClient
from langsmith import traceable   # 추적할 함수에 데코레이터 적용

os.environ["LANGCHAIN_TRACING_V2"] = "true"
os.environ["LANGCHAIN_API_KEY"]    = "ls_xxxxxxxx"
os.environ["LANGCHAIN_PROJECT"]    = "my-llm-project"

client = InferenceClient(
    model="https://xxxx.endpoints.huggingface.cloud",
    token="hf_xxxxxxxx",
)

@traceable(name="고객_상담_답변")   # LangSmith에 이 함수 실행을 기록
def get_answer(user_question: str) -> str:
    """전처리 → 추론 → 후처리를 하나의 추적 단위로 기록"""
    # 전처리
    prompt = f"### 질문:\n{user_question}\n\n### 답변:\n"

    # 추론
    response = client.chat.completions.create(
        messages=[{"role": "user", "content": prompt}],
        max_tokens=256,
        temperature=0.7,
    )

    # 후처리
    answer = response.choices[0].message.content.strip()
    return answer

# 호출 시 LangSmith 대시보드에 자동 기록
result = get_answer("환불 처리는 얼마나 걸리나요?")
print(result)
```

### 6.4 LangSmith 대시보드에서 확인 가능한 항목

```
- 입력 (Input): 사용자 질문 원문
- 출력 (Output): 모델 답변
- 레이턴시 (Latency): 응답 시간 (ms)
- 토큰 사용량: prompt_tokens / completion_tokens
- 오류 추적: 예외 발생 시 스택 트레이스 기록
- 피드백: 👍/👎 수동 레이블 추가로 답변 품질 관리
```

> **💡 팁**: LangSmith의 **Feedback** 기능을 활용해 운영 중 나쁜 답변에 레이블을 붙여두면 추후 데이터 수집 및 재파인튜닝의 근거가 된다.

---

## 7. 전체 배포 흐름 정리

```
[파인튜닝 완료]
      ↓
trainer.save_model() → handler.py 작성
      ↓
HuggingFace Hub에 업로드 (api.upload_folder)
      ↓
Inference Endpoint 생성 (콘솔 or API)
      ↓
전용 URL 발급
      ↓
InferenceClient로 호출
      ↓
LangSmith로 입출력·레이턴시 모니터링
      ↓
품질 낮은 응답 → 데이터 수집 → 재파인튜닝
```

---

## 참고: 트러블슈팅 체크리스트

```
InferenceClient 호출 실패 시
1. [ ] HF_TOKEN이 유효한가? (만료·권한 확인)
2. [ ] 모델 ID 또는 Endpoint URL이 정확한가?
3. [ ] Endpoint 상태가 "Running"인가? (콘솔에서 확인)
4. [ ] Protected Endpoint인데 token을 전달했는가?

handler.py 오류 시
5. [ ] Endpoint 콘솔 → Logs 탭에서 스택 트레이스 확인
6. [ ] __init__ 내 모델 로드 경로(path)가 올바른가?
7. [ ] GPU 메모리 초과 아닌가? (더 작은 인스턴스 타입 또는 양자화 적용)

LangSmith 미기록 시
8. [ ] LANGCHAIN_TRACING_V2=true 환경변수가 설정되어 있는가?
9. [ ] @traceable 데코레이터가 적용되어 있는가?
10. [ ] LANGCHAIN_API_KEY가 올바른가?
```

## 참고: 주요 InferenceClient 파라미터

| 파라미터 | 설명 | 권장값 |
|---------|------|--------|
| `max_tokens` | 생성할 최대 토큰 수 | 256~1024 |
| `temperature` | 낮을수록 일관된 답변, 높을수록 창의적 | 0.3~0.7 |
| `top_p` | 누적 확률 기준 토큰 샘플링 | 0.9 |
| `repetition_penalty` | 반복 문장 억제 | 1.1~1.3 |
| `stream` | 스트리밍 여부 | 챗봇: True |

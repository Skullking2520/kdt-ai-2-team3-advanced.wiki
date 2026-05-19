# LLM 추론 엔진 기초

> 파인튜닝된 모델을 실제 서비스에 효율적으로 배포하기 위한 추론 엔진 핵심 개념 정리.  
> HuggingFace Inference Endpoint에서 사용 가능한 엔진 위주로 설명한다.

---

## 1. 추론 엔진이란?

학습된 모델 가중치를 로드하여 **입력을 받아 출력을 생성하는 실행 런타임**.  
같은 모델이라도 추론 엔진에 따라 처리 속도·메모리 효율·동시 처리 수가 크게 달라진다.

```
일반 transformers pipeline:
  요청 1 → [모델 로드] → 순차 처리 → 응답 1
  요청 2 → [모델 로드] → 순차 처리 → 응답 2
  → 느림, 메모리 비효율

추론 엔진 (vLLM 등):
  요청 1 ─┐
  요청 2 ─┼→ [모델 1회 로드] → 배치 처리 → 응답 1, 2, 3
  요청 3 ─┘                    KV 캐시 재사용
  → 빠름, GPU 효율 극대화
```

### 1.1 핵심 최적화 개념

| 개념 | 설명 |
|------|------|
| **KV Cache** | 이전 토큰의 Key·Value를 저장해 재계산 방지. 모든 엔진의 기본 |
| **Continuous Batching** | 요청이 들어오는 즉시 배치에 편입. GPU 유휴 시간 최소화 |
| **Paged Attention** | KV Cache를 페이지 단위로 관리. 메모리 단편화 방지 (vLLM 발명) |
| **Quantization** | 가중치 정밀도 낮춰 메모리·속도 개선 (int4, int8) |
| **Tensor Parallelism** | 모델을 여러 GPU에 분산하여 대형 모델 서빙 |

---

## 2. 추론 엔진 비교

```
추론 엔진 선택 가이드

GPU 서버 보유 + 고처리량 필요        → vLLM
HuggingFace Endpoint 공식 지원      → TGI
복잡한 멀티턴·에이전트 파이프라인    → SGLang
CPU / 엣지 / 로컬 환경             → llama.cpp
```

| 엔진 | 개발사 | GPU 필요 | HF Endpoint 지원 | 주 강점 |
|------|--------|---------|-----------------|--------|
| **TGI** | HuggingFace | O | ✅ 공식 | HF 생태계 완전 통합 |
| **vLLM** | UC Berkeley | O | ✅ 지원 | 최고 처리량, Paged Attention |
| **SGLang** | Stanford | O | ✅ 지원 | 복잡한 생성 프로그램, 빠른 추론 |
| **llama.cpp** | ggerganov | X (CPU 가능) | △ 제한적 | 로컬·엣지, GGUF 양자화 |

---

## 3. TGI (Text Generation Inference)

### 3.1 개요

HuggingFace가 직접 개발한 **공식 추론 서버**.  
Inference Endpoint 기본 엔진이며, HF Hub 모델과 완벽하게 호환된다.

```
강점
- HF Inference Endpoint 기본 탑재 (설정 최소화)
- Llama, Mistral, Falcon 등 주요 아키텍처 즉시 지원
- Continuous Batching, Flash Attention 내장
- OpenAI 호환 API 제공
```

### 3.2 Docker로 로컬 실행

```bash
# TGI 서버 실행 (Docker)
docker run --gpus all \
  -p 8080:80 \
  -v $(pwd)/models:/data \
  ghcr.io/huggingface/text-generation-inference:latest \
  --model-id meta-llama/Llama-3.2-1B-Instruct \
  --max-input-length 2048 \
  --max-total-tokens 4096 \
  --dtype float16

# 서버 기동 확인
curl http://localhost:8080/health
# {"status": "ok"}
```

### 3.3 API 호출

```python
import requests

# TGI REST API 호출
url = "http://localhost:8080/generate"
payload = {
    "inputs": "### 질문:\n파이썬이란?\n\n### 답변:\n",
    "parameters": {
        "max_new_tokens": 256,
        "temperature": 0.7,
        "repetition_penalty": 1.1,
        "do_sample": True,
    }
}

response = requests.post(url, json=payload)
print(response.json()["generated_text"])
```

```python
# OpenAI 호환 엔드포인트 (TGI v2.0+)
from openai import OpenAI

client = OpenAI(
    base_url="http://localhost:8080/v1",
    api_key="dummy",   # TGI는 키 불필요, 형식만 맞추면 됨
)

response = client.chat.completions.create(
    model="tgi",
    messages=[{"role": "user", "content": "안녕하세요"}],
    max_tokens=256,
)
print(response.choices[0].message.content)
```

### 3.4 HuggingFace Endpoint에서 TGI 사용

```
Endpoint 생성 시 자동 선택되는 기본 엔진.
별도 설정 없이 HF Hub 모델 ID만 지정하면 TGI로 서빙된다.

Environment Variables (선택적 추가 설정):
  MAX_INPUT_LENGTH=2048
  MAX_TOTAL_TOKENS=4096
  MAX_BATCH_PREFILL_TOKENS=4096
  DTYPE=float16
```

> **💡 팁**: HF Endpoint를 처음 사용한다면 TGI를 선택한다. 별도 설정 없이 대부분의 HF 모델이 바로 작동하며, 공식 지원으로 트러블슈팅이 쉽다.

---

## 4. vLLM

### 4.1 개요

UC Berkeley에서 개발한 **현재 가장 널리 사용되는 고성능 추론 엔진**.  
**PagedAttention** 알고리즘으로 KV Cache를 효율적으로 관리하여 높은 처리량을 달성한다.

```
PagedAttention 원리:
기존: KV Cache를 연속된 메모리에 할당 → 단편화 발생 → 메모리 낭비
vLLM: OS의 가상메모리처럼 비연속 페이지로 KV Cache 관리
      → 메모리 낭비 제거 → 동시 처리 요청 수 2~4배 증가
```

### 4.2 설치 및 서버 실행

```bash
pip install vllm

# vLLM OpenAI 호환 서버 실행
python -m vllm.entrypoints.openai.api_server \
  --model meta-llama/Llama-3.2-1B-Instruct \
  --host 0.0.0.0 \
  --port 8000 \
  --dtype float16 \
  --max-model-len 4096 \
  --gpu-memory-utilization 0.9   # GPU 메모리의 90% 사용

# 멀티 GPU (Tensor Parallelism)
python -m vllm.entrypoints.openai.api_server \
  --model meta-llama/Llama-3-70B-Instruct \
  --tensor-parallel-size 4 \    # GPU 4개에 분산
  --dtype float16
```

### 4.3 Python SDK 호출

```python
from vllm import LLM, SamplingParams

# 모델 로드 (서버 없이 직접 사용)
llm = LLM(
    model="meta-llama/Llama-3.2-1B-Instruct",
    dtype="float16",
    gpu_memory_utilization=0.9,
)

# 생성 파라미터 설정
sampling_params = SamplingParams(
    temperature=0.7,
    top_p=0.9,
    max_tokens=256,
    repetition_penalty=1.1,
)

# 배치 추론 (여러 입력 동시 처리)
prompts = [
    "### 질문:\n환불 방법은?\n\n### 답변:\n",
    "### 질문:\n배송 기간은?\n\n### 답변:\n",
]

outputs = llm.generate(prompts, sampling_params)

for output in outputs:
    print(output.outputs[0].text)
```

```python
# OpenAI 호환 API로 vLLM 서버 호출
from openai import OpenAI

client = OpenAI(
    base_url="http://localhost:8000/v1",
    api_key="dummy",
)

response = client.chat.completions.create(
    model="meta-llama/Llama-3.2-1B-Instruct",
    messages=[{"role": "user", "content": "안녕하세요"}],
    max_tokens=256,
    temperature=0.7,
)
print(response.choices[0].message.content)
```

### 4.4 HuggingFace Endpoint에서 vLLM 사용

```
Endpoint 생성 시 Custom Container 또는 환경변수로 엔진 지정:

Environment Variables:
  MODEL_ID=my-org/my-finetuned-model
  MAX_MODEL_LEN=4096
  GPU_MEMORY_UTILIZATION=0.9
  DTYPE=float16
```

> **💡 팁**: vLLM은 동시 요청이 많은 프로덕션 환경에서 TGI 대비 처리량이 2~5배 높다. API 서버 트래픽이 증가하는 시점에 TGI → vLLM 전환을 검토한다.

---

## 5. SGLang

### 5.1 개요

Stanford에서 개발한 추론 엔진. **복잡한 프롬프트 프로그램·멀티턴·에이전트 파이프라인**에서 강점을 보인다.  
RadixAttention으로 공통 프롬프트 prefix의 KV Cache를 자동 재사용한다.

```
RadixAttention 원리:
System Prompt + User 질문 1 → KV Cache 생성
System Prompt + User 질문 2 → System Prompt 부분 KV Cache 재사용
                               → 반복 계산 제거 → 빠른 응답
```

### 5.2 설치 및 서버 실행

```bash
pip install sglang[all]

# SGLang 서버 실행
python -m sglang.launch_server \
  --model-path meta-llama/Llama-3.2-1B-Instruct \
  --host 0.0.0.0 \
  --port 30000 \
  --dtype float16
```

### 5.3 API 호출

```python
import sglang as sgl

# SGLang 런타임 초기화
sgl.set_default_backend(sgl.RuntimeEndpoint("http://localhost:30000"))

# 프롬프트 프로그램 정의 (구조화된 생성)
@sgl.function
def answer_question(s, question):
    s += sgl.system("당신은 친절한 고객 상담 AI입니다.")
    s += sgl.user(question)
    s += sgl.assistant(sgl.gen("answer", max_tokens=256, temperature=0.7))

# 실행
state = answer_question.run(question="환불은 얼마나 걸리나요?")
print(state["answer"])

# 배치 실행 (여러 질문 동시 처리)
questions = ["환불 기간은?", "배송비는?", "교환 방법은?"]
states = answer_question.run_batch(
    [{"question": q} for q in questions],
    num_threads=4,
)
for state in states:
    print(state["answer"])
```

```python
# OpenAI 호환 API로 호출
from openai import OpenAI

client = OpenAI(base_url="http://localhost:30000/v1", api_key="dummy")
response = client.chat.completions.create(
    model="default",
    messages=[{"role": "user", "content": "안녕하세요"}],
    max_tokens=256,
)
print(response.choices[0].message.content)
```

> **💡 팁**: 동일한 System Prompt를 수백 개의 요청에 반복 사용하는 경우(RAG, 에이전트) SGLang의 RadixAttention이 TGI·vLLM 대비 첫 토큰 응답 시간(TTFT)을 크게 단축한다.

---

## 6. llama.cpp

### 6.1 개요

C++로 구현된 경량 추론 엔진. **CPU만으로도 실행 가능**하며, GGUF 형식의 양자화 모델을 사용한다.  
로컬 개발환경, 엣지 기기, GPU 없는 서버에서 주로 사용한다.

```
GGUF 양자화 파일 명명 규칙 예시:
llama-3.2-1b-instruct-Q4_K_M.gguf
                       ↑ 양자화 방식
  Q4  = 4bit    Q8  = 8bit    (숫자 낮을수록 작고 빠름, 품질 낮음)
  K_M = Medium  K_S = Small   K_L = Large (동일 bit 내 품질 조절)
```

### 6.2 설치 및 서버 실행

```bash
# llama.cpp 설치
pip install llama-cpp-python

# GPU 지원 설치 (CUDA)
CMAKE_ARGS="-DLLAMA_CUDA=on" pip install llama-cpp-python

# GGUF 모델 다운로드 (HuggingFace Hub에서)
# 예: bartowski/Llama-3.2-1B-Instruct-GGUF
huggingface-cli download bartowski/Llama-3.2-1B-Instruct-GGUF \
  --include "Llama-3.2-1B-Instruct-Q4_K_M.gguf" \
  --local-dir ./models

# OpenAI 호환 서버 실행
python -m llama_cpp.server \
  --model ./models/Llama-3.2-1B-Instruct-Q4_K_M.gguf \
  --host 0.0.0.0 \
  --port 8080 \
  --n_ctx 4096 \       # 컨텍스트 길이
  --n_gpu_layers 35    # GPU로 올릴 레이어 수 (0=CPU only)
```

### 6.3 Python SDK 호출

```python
from llama_cpp import Llama

# 모델 로드
llm = Llama(
    model_path="./models/Llama-3.2-1B-Instruct-Q4_K_M.gguf",
    n_ctx=4096,         # 최대 컨텍스트 길이
    n_gpu_layers=35,    # GPU 레이어 수 (CUDA 설치 시)
    verbose=False,
)

# Chat Completion 형식 호출
response = llm.create_chat_completion(
    messages=[
        {"role": "system", "content": "당신은 친절한 AI입니다."},
        {"role": "user",   "content": "파이썬이란 무엇인가요?"},
    ],
    max_tokens=256,
    temperature=0.7,
)
print(response["choices"][0]["message"]["content"])

# 스트리밍
stream = llm.create_chat_completion(
    messages=[{"role": "user", "content": "파이썬 장점 3가지"}],
    max_tokens=256,
    stream=True,
)
for chunk in stream:
    delta = chunk["choices"][0]["delta"].get("content", "")
    print(delta, end="", flush=True)
```

> **💡 팁**: `n_gpu_layers=-1`로 설정하면 전체 레이어를 GPU에 올린다. VRAM이 부족하면 숫자를 낮춰 일부만 GPU, 나머지는 CPU로 처리한다.

---

## 7. HuggingFace Endpoint 엔진 선택 방법

```
Endpoint 생성 시 Container 설정에서 엔진 지정

기본값 (자동 선택):
  HF가 모델 아키텍처 분석 후 TGI 또는 최적 엔진 자동 배정

vLLM 명시적 지정:
  Container: huggingface/vllm-tgi (또는 Custom Docker Image)
  Environment Variables:
    MODEL_ID=my-org/my-finetuned-model
    MAX_MODEL_LEN=4096
    DTYPE=float16
    GPU_MEMORY_UTILIZATION=0.9
```

### 7.1 엔진별 선택 기준 요약

```
서비스 트래픽이 적고 빠른 시작이 목표
  → TGI (HF Endpoint 기본값, 설정 최소)

동시 요청 수십~수백 건, 처리량 극대화
  → vLLM (Paged Attention, Continuous Batching)

동일 System Prompt 반복·에이전트·RAG 파이프라인
  → SGLang (RadixAttention으로 prefix 재사용)

GPU 없음 / 로컬 개발 / 엣지 배포
  → llama.cpp (CPU 실행, GGUF 양자화)
```

---

## 참고: 주요 파라미터 비교

| 파라미터 | TGI | vLLM | SGLang | llama.cpp |
|---------|-----|------|--------|-----------|
| 최대 컨텍스트 | `--max-total-tokens` | `--max-model-len` | 자동 | `--n_ctx` |
| GPU 메모리 비율 | `--cuda-memory-fraction` | `--gpu-memory-utilization` | `--mem-fraction-static` | `--n-gpu-layers` |
| 배치 크기 | `--max-batch-size` | 자동 | 자동 | `--n_batch` |
| 멀티 GPU | `--num-shard` | `--tensor-parallel-size` | `--tp-size` | 미지원 |
| 양자화 | `--quantize bitsandbytes` | `--quantization awq` | `--quantization awq` | GGUF 내장 |

## 참고: 트러블슈팅 체크리스트

```
엔진 기동 실패 시
1. [ ] GPU VRAM이 충분한가? (nvidia-smi로 확인)
       7B 모델 fp16 기준 약 14GB VRAM 필요
2. [ ] 모델 ID 또는 GGUF 파일 경로가 정확한가?
3. [ ] HF_TOKEN 환경변수가 설정되어 있는가? (비공개 모델 접근 시)
4. [ ] max_model_len / n_ctx가 모델 최대 길이 이하인가?

응답 품질 저하 시
5. [ ] temperature·repetition_penalty 파라미터 재조정
6. [ ] GGUF 양자화 수준을 높여본다 (Q4 → Q6 → Q8)
7. [ ] 프롬프트 포맷이 모델 학습 형식과 일치하는가?
```
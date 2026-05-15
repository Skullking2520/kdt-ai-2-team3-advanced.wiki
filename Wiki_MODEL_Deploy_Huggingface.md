# PyTorch & HuggingFace 파인튜닝 기초

> AI 모델 파인튜닝 투입 전 필수 개념 정리. HuggingFace 기준으로 설명하며, LoRA·양자화·실험 관리 도구를 포함한다.

---

## 1. 핵심 개념 정리

### 1.1 파인튜닝(Fine-tuning)이란?

대규모 데이터로 사전 학습된 **Pre-trained 모델**을 특정 태스크에 맞게 **추가 학습**하는 과정.

```
Pre-trained Model (GPT, LLaMA, BERT 등)
        ↓ 내 도메인 데이터로 추가 학습
Fine-tuned Model (고객 상담 특화, 법률 문서 요약 등)

처음부터 학습 vs 파인튜닝
- 처음부터: 수천만 달러, 수개월
- 파인튜닝:  소규모 GPU, 수 시간~수일
```

### 1.2 라이브러리 역할 분담

| 라이브러리 | 역할 |
|-----------|------|
| **PyTorch** | 딥러닝 연산 엔진. 텐서 계산, 역전파, GPU 제어 |
| **HuggingFace Transformers** | Pre-trained 모델·토크나이저 로드 및 추론 |
| **HuggingFace Datasets** | 데이터셋 로드·전처리 파이프라인 |
| **HuggingFace PEFT** | LoRA 등 경량 파인튜닝 기법 |
| **HuggingFace TRL** | SFT·RLHF 등 LLM 특화 훈련 |
| **W&B (Wandb)** | 학습 지표 시각화·실험 이력 관리 |
| **Optuna** | 하이퍼파라미터 자동 탐색 |

---

## 2. PyTorch 기초

### 2.1 텐서 (Tensor)

PyTorch의 기본 데이터 단위. NumPy 배열과 유사하며 **GPU 연산을 지원**한다.

```python
import torch

# 텐서 생성
x = torch.tensor([1.0, 2.0, 3.0])   # 1D 텐서
y = torch.zeros(3, 4)                # 3x4 영행렬
z = torch.randn(2, 3)                # 표준정규분포 난수

# GPU 이동 (CUDA가 있을 때)
device = "cuda" if torch.cuda.is_available() else "cpu"
x = x.to(device)

# 텐서 형태 확인
print(z.shape)   # torch.Size([2, 3])
print(z.dtype)   # torch.float32
```

### 2.2 모델 학습 기본 흐름

```python
import torch
import torch.nn as nn

# 파인튜닝에서는 아래 흐름이 내부적으로 동일하게 작동한다.

optimizer = torch.optim.AdamW(model.parameters(), lr=2e-5)

for batch in dataloader:
    optimizer.zero_grad()          # 1. 이전 gradient 초기화
    outputs = model(**batch)       # 2. 순전파 (Forward)
    loss = outputs.loss            # 3. 손실 계산
    loss.backward()                # 4. 역전파 (Backward)
    optimizer.step()               # 5. 가중치 업데이트
```

> **💡 팁**: `optimizer.zero_grad()`를 빠뜨리면 gradient가 누적되어 학습이 발산한다. Trainer를 사용하면 이 흐름을 자동으로 처리해 준다.

---

## 3. HuggingFace 핵심

### 3.1 모델 & 토크나이저 로드

```python
from transformers import AutoTokenizer, AutoModelForCausalLM

model_name = "meta-llama/Llama-3.2-1B"   # HuggingFace Hub 모델 ID

# 토크나이저: 텍스트 → 숫자(토큰) 변환기
tokenizer = AutoTokenizer.from_pretrained(model_name)

# 모델 로드
model = AutoModelForCausalLM.from_pretrained(
    model_name,
    torch_dtype=torch.float16,   # 메모리 절약을 위해 fp16 사용
    device_map="auto",           # GPU/CPU 자동 배치
)
```

**주요 모델 클래스**

| 클래스 | 용도 |
|--------|------|
| `AutoModelForCausalLM` | 텍스트 생성 (GPT, LLaMA 계열) |
| `AutoModelForSeq2SeqLM` | 번역·요약 (T5, BART 계열) |
| `AutoModelForSequenceClassification` | 텍스트 분류 |
| `AutoModelForTokenClassification` | 개체명 인식(NER) |

### 3.2 토크나이저 사용법

```python
# 텍스트 → 토큰 ID 변환
inputs = tokenizer(
    "안녕하세요, 파인튜닝을 배워봅시다.",
    return_tensors="pt",      # PyTorch 텐서로 반환
    padding=True,             # 배치 내 길이 맞춤
    truncation=True,          # max_length 초과 시 자름
    max_length=512,
)
# inputs = {'input_ids': tensor([[...]]), 'attention_mask': tensor([[...]])}

# 토큰 ID → 텍스트 복원
text = tokenizer.decode(inputs["input_ids"][0], skip_special_tokens=True)
```

---

## 4. 데이터 전처리 (HuggingFace Datasets)

### 4.1 데이터셋 로드

```python
from datasets import load_dataset, Dataset
import pandas as pd

# HuggingFace Hub에서 공개 데이터셋 로드
dataset = load_dataset("squad")              # 질의응답 데이터
dataset = load_dataset("json", data_files="my_data.jsonl")  # 로컬 JSONL

# Pandas DataFrame → Dataset 변환
df = pd.read_csv("my_data.csv")
dataset = Dataset.from_pandas(df)

# 구조 확인
print(dataset)
# Dataset({features: ['question', 'answer'], num_rows: 1000})
```

### 4.2 전처리 (map 함수)

```python
# 파인튜닝용 프롬프트 포맷 적용
def format_prompt(example):
    # Instruction 형식으로 변환
    prompt = f"### 질문:\n{example['question']}\n\n### 답변:\n{example['answer']}"
    return {"text": prompt}

dataset = dataset.map(format_prompt)

# 토크나이징 일괄 적용
def tokenize(example):
    return tokenizer(
        example["text"],
        truncation=True,
        max_length=512,
        padding="max_length",
    )

tokenized_dataset = dataset.map(tokenize, batched=True)

# 학습/검증 분리
split = tokenized_dataset.train_test_split(test_size=0.1, seed=42)
train_dataset = split["train"]
eval_dataset  = split["test"]
```

> **💡 팁**: `batched=True` 옵션을 사용하면 map이 배치 단위로 처리되어 전처리 속도가 크게 향상된다.

---

## 5. 파인튜닝 기법

### 5.1 Full Fine-tuning vs PEFT

```
Full Fine-tuning:
  모델 전체 파라미터를 업데이트
  → 성능 최대, 但 GPU 메모리 수십 GB 필요

PEFT (Parameter-Efficient Fine-Tuning):
  전체 파라미터 중 일부(LoRA 등)만 업데이트
  → 성능 유사, GPU 메모리 수 GB로 가능

7B 모델 기준:
  Full:  80GB+ GPU 필요
  LoRA:  16GB GPU로 가능 (소비자용 GPU 활용 가능)
```

### 5.2 LoRA (Low-Rank Adaptation)

모델 가중치를 직접 수정하는 대신 **작은 어댑터 행렬만 학습**하는 기법.

```python
from peft import LoraConfig, get_peft_model, TaskType

# LoRA 설정
lora_config = LoraConfig(
    task_type=TaskType.CAUSAL_LM,  # 태스크 종류
    r=16,                          # Rank: 낮을수록 파라미터 수 감소 (보통 8~64)
    lora_alpha=32,                 # 스케일링 계수 (보통 r의 2배)
    lora_dropout=0.05,             # 과적합 방지 드롭아웃
    target_modules=["q_proj", "v_proj"],  # LoRA를 적용할 레이어
    bias="none",
)

# 기존 모델에 LoRA 어댑터 주입
model = get_peft_model(model, lora_config)

# 학습 파라미터 수 확인
model.print_trainable_parameters()
# trainable params: 4,194,304 || all params: 1,245,494,272 || trainable%: 0.34%
# → 전체의 0.34%만 학습 → GPU 메모리 대폭 절약
```

### 5.3 양자화 (Quantization)

모델 가중치의 **숫자 정밀도를 낮춰** 메모리 사용량과 연산 속도를 개선하는 기법.

```python
from transformers import BitsAndBytesConfig

# 4bit 양자화 설정 (QLoRA: 양자화 + LoRA 조합)
bnb_config = BitsAndBytesConfig(
    load_in_4bit=True,                        # 4bit으로 로드
    bnb_4bit_quant_type="nf4",               # 양자화 방식 (nf4 권장)
    bnb_4bit_compute_dtype=torch.float16,    # 연산 시 dtype
    bnb_4bit_use_double_quant=True,          # 이중 양자화로 추가 절약
)

model = AutoModelForCausalLM.from_pretrained(
    model_name,
    quantization_config=bnb_config,
    device_map="auto",
)
```

| 방식 | 메모리 | 속도 | 정확도 손실 |
|------|--------|------|------------|
| fp32 (기본) | 100% | 기준 | 없음 |
| fp16 | 50% | 빠름 | 거의 없음 |
| int8 | 25% | 빠름 | 미미 |
| int4 (4bit) | 12.5% | 매우 빠름 | 소폭 |

> **💡 팁**: QLoRA(4bit 양자화 + LoRA)는 소비자용 GPU(RTX 3090, 24GB)로 7B 모델 파인튜닝이 가능한 현재 가장 실용적인 조합이다.

---

## 6. Trainer로 파인튜닝 실행

### 6.1 TrainingArguments 설정

```python
from transformers import TrainingArguments

training_args = TrainingArguments(
    output_dir="./output",             # 체크포인트 저장 경로
    num_train_epochs=3,                # 전체 데이터 반복 횟수
    per_device_train_batch_size=4,     # GPU 1개당 배치 크기
    per_device_eval_batch_size=4,
    gradient_accumulation_steps=4,    # 실질적 배치 = 4 * 4 = 16
    learning_rate=2e-4,               # 학습률 (LoRA는 보통 1e-4 ~ 3e-4)
    warmup_ratio=0.05,                # 초반 학습률 점진적 증가 비율
    lr_scheduler_type="cosine",       # 학습률 감소 스케줄
    fp16=True,                        # fp16 혼합 정밀도 학습
    evaluation_strategy="steps",      # 검증 주기 (steps 또는 epoch)
    eval_steps=100,                   # 100 step마다 검증
    save_strategy="steps",
    save_steps=100,
    logging_steps=10,                 # 10 step마다 로그 출력
    load_best_model_at_end=True,      # 학습 완료 시 최적 체크포인트 로드
    report_to="wandb",                # W&B로 지표 전송
)
```

### 6.2 SFTTrainer (TRL) 실행

```python
from trl import SFTTrainer

trainer = SFTTrainer(
    model=model,
    args=training_args,
    train_dataset=train_dataset,
    eval_dataset=eval_dataset,
    tokenizer=tokenizer,
    peft_config=lora_config,       # LoRA 설정 전달
    dataset_text_field="text",     # 학습할 텍스트 컬럼명
    max_seq_length=512,
)

# 학습 실행
trainer.train()

# 모델 저장 (LoRA 어댑터만 저장됨)
trainer.save_model("./my-finetuned-model")
```

---

## 7. 실험 관리

### 7.1 W&B (Weights & Biases)

학습 중 **loss·accuracy 등 지표를 실시간으로 시각화**하고 실험 이력을 관리하는 도구.

```python
import wandb

# 로그인 (최초 1회)
wandb.login()   # API 키 입력 (https://wandb.ai/authorize)

# 실험 초기화 (TrainingArguments의 report_to="wandb"로 자동 연동 가능)
wandb.init(
    project="my-llm-finetune",      # 프로젝트 이름
    name="llama-lora-exp-001",      # 실험 이름
    config={                         # 실험 설정값 기록
        "model": "llama-3.2-1B",
        "learning_rate": 2e-4,
        "lora_r": 16,
        "epochs": 3,
    }
)

# 수동으로 지표 기록 (Trainer 사용 시 자동 처리됨)
wandb.log({"train/loss": 0.45, "eval/loss": 0.52, "epoch": 1})

# 실험 종료
wandb.finish()
```

```
W&B 대시보드에서 확인 가능한 항목:
- train/loss, eval/loss 그래프
- GPU 사용률·메모리
- 실험별 하이퍼파라미터 비교표
- 모델 체크포인트 아티팩트
```

> **💡 팁**: 실험마다 `name`을 구체적으로 지정한다(`llama-lora-r16-lr2e4`처럼). 나중에 수십 개 실험을 비교할 때 이름만으로 설정을 식별할 수 있어야 한다.

### 7.2 Optuna (하이퍼파라미터 탐색)

**학습률·LoRA rank 등 하이퍼파라미터를 자동으로 탐색**하는 도구.

```python
import optuna

def objective(trial):
    # trial이 탐색 범위 내에서 값을 자동 제안
    lr = trial.suggest_float("learning_rate", 1e-5, 1e-3, log=True)
    lora_r = trial.suggest_categorical("lora_r", [8, 16, 32, 64])
    batch_size = trial.suggest_categorical("batch_size", [2, 4, 8])

    # 위 설정으로 학습 실행 후 검증 loss 반환
    training_args = TrainingArguments(
        learning_rate=lr,
        per_device_train_batch_size=batch_size,
        num_train_epochs=1,     # 탐색 시에는 빠른 확인을 위해 1 epoch만
        output_dir=f"./trial_{trial.number}",
        report_to="none",       # 탐색 중 W&B 비활성화
    )
    # ... trainer 설정 및 실행 ...
    eval_result = trainer.evaluate()
    return eval_result["eval_loss"]   # 최소화할 목표값

# 탐색 실행 (n_trials: 시도 횟수)
study = optuna.create_study(direction="minimize")   # loss 최소화
study.optimize(objective, n_trials=20)

# 최적 결과 확인
print("최적 파라미터:", study.best_params)
# {'learning_rate': 0.000183, 'lora_r': 32, 'batch_size': 4}
```

---

## 8. 모델 저장 & 배포

### 8.1 저장 및 로드

```python
# 학습 완료 후 저장
trainer.save_model("./my-finetuned-model")
tokenizer.save_pretrained("./my-finetuned-model")

# LoRA 어댑터를 기반 모델에 병합 후 저장 (추론 속도 최적화)
from peft import PeftModel

base_model = AutoModelForCausalLM.from_pretrained(model_name, torch_dtype=torch.float16)
merged_model = PeftModel.from_pretrained(base_model, "./my-finetuned-model")
merged_model = merged_model.merge_and_unload()   # 어댑터 병합
merged_model.save_pretrained("./my-finetuned-model-merged")
```

### 8.2 추론 (Inference)

```python
from transformers import pipeline

# pipeline으로 간편 추론
pipe = pipeline(
    "text-generation",
    model="./my-finetuned-model-merged",
    tokenizer=tokenizer,
    torch_dtype=torch.float16,
    device_map="auto",
)

result = pipe(
    "### 질문:\n반품 정책이 어떻게 되나요?\n\n### 답변:\n",
    max_new_tokens=256,
    temperature=0.7,      # 낮을수록 결정론적, 높을수록 창의적
    do_sample=True,
    repetition_penalty=1.1,
)
print(result[0]["generated_text"])
```

### 8.3 HuggingFace Hub 업로드

```python
# 모델을 HuggingFace Hub에 공유 또는 팀 내 버전 관리
from huggingface_hub import HfApi

api = HfApi()
api.upload_folder(
    folder_path="./my-finetuned-model-merged",
    repo_id="my-org/my-finetuned-llama",   # 저장소 ID
    repo_type="model",
)
```

---

## 참고: 파인튜닝 체크리스트

```
학습 전
1. [ ] 데이터 품질 확인: 노이즈·중복 제거, 프롬프트 포맷 통일
2. [ ] 토크나이저 max_length 설정이 데이터 길이 분포에 적절한가?
3. [ ] GPU 메모리 확인: nvidia-smi 로 가용 VRAM 확인
4. [ ] W&B 프로젝트 생성 및 로그인 완료

학습 중
5. [ ] train/loss가 꾸준히 감소하는가? (발산 시 lr 낮추기)
6. [ ] eval/loss가 train/loss와 비슷한가? (큰 차이 = 과적합)
7. [ ] GPU 사용률이 80% 이상인가? (낮으면 batch_size 증가)

학습 후
8. [ ] 대표 샘플로 직접 추론하여 답변 품질 확인
9. [ ] 모델 체크포인트와 실험 설정을 W&B에 기록
```

## 참고: 주요 하이퍼파라미터 가이드

| 파라미터 | 권장 시작값 | 설명 |
|---------|-----------|------|
| `learning_rate` | `2e-4` | LoRA 기준. Full이면 `2e-5` |
| `num_train_epochs` | `3` | 데이터가 적으면 늘리되 과적합 주의 |
| `lora_r` | `16` | 데이터 많고 복잡한 태스크면 32~64 |
| `lora_alpha` | `r * 2` | 통상 r의 2배 |
| `gradient_accumulation_steps` | `4` | 배치 크기 키우는 효과 (메모리 부족 시) |
| `warmup_ratio` | `0.05` | 전체 step의 5%를 warmup으로 사용 |
# kcelectra는 그냥 HuggingFace Endpoint가 잘 돌아가던데 qwen은 왜 추론엔진 호환성 문제가 생기지?

KC-Electra와 Qwen은 이름만 같은 AI 모델일 뿐, 뼈대가 되는 아키텍처(구조), 연산 방식, 그리고 데이터 타입(Dtype)이 완전히 다른 세상의 모델이기 때문입니다.KC-Electra가 아무 설정 없이 T4 GPU에서 잘 돌아갔던 이유와, Qwen을 돌릴 때만 유독 SGLang이나 vLLM 같은 추론 엔진들이 호환성 에러(RMSNorm failed, FlashInfer, CUDA Graph 등)를 뿜어내는 핵심 이유 정리.

## 1. 연산 구조의 차이 

### 일반 Attention vs 가속 Attention

KC-Electra (BERT 계열 Encoder 모델): 문맥의 길이가 대개 512 토큰 내외로 매우 짧고 정적입니다. PyTorch의 기본 행렬 연산(Vanilla Attention)만으로도 가볍게 처리되므로, 구형 T4 GPU가 가진 기본 연산 기능만으로 충분히 소화합니다. 특수한 가속 커널을 요구하지 않습니다.

Qwen (대형 언어 모델 / LLM): 수천~수만 토큰의 긴 문맥을 기억하며 다음 글자를 예측(Decoder)해야 합니다. 연산량이 무지막지하기 때문에 vLLM이나 SGLang 같은 엔진들은 속도를 쥐어짜기 위해 FlashAttention-2, FlashInfer, Triton 커널 같은 초고속 최적화 연산 코드를 강제로 주입합니다. 하지만 이 기술들은 Ampere 아키텍처(A100, RTX 3000번대 이상)를 기준으로 컴파일되어 있어, 구형인 T4 GPU(Turing 아키텍처)에서는 물리적인 실행 코드(Kernel Image)가 없어 에러가 터지는 것입니다.


## 2. 정규화 레이어의 차이: LayerNorm vs RMSNorm

KC-Electra: 표준적인 LayerNorm(레이어 정규화)을 사용합니다. 이는 PyTorch에 기본 내장된 범용 내장 함수(C++ 및 기본 CUDA)로 처리되므로 T4에서도 에러 없이 아주 잘 돌아갑니다.

Qwen: 연산 속도를 높이기 위해 평균을 구하는 과정을 생략한 RMSNorm(루트 평균 제곱 정규화) 기법을 사용합니다. SGLang과 vLLM은 이 RMSNorm을 더 빠르게 처리하려고 전용 맞춤형 하드웨어 커널(sgl_kernel)을 만들어 실행하는데, 이 커널 파일 안에 T4 GPU용 실행 바이너리가 누락되어 있어 no kernel image is available 에러가 발생한 것입니다.

## 3. 하드웨어 데이터 타입(Dtype)의 불일치

KC-Electra: 옛날에 학습된 모델이라 T4가 완벽하게 지원하는 float32 또는 float16(fp16) 포맷을 기본으로 사용합니다. 충돌할 여지가 없습니다.

Qwen: 최신 LLM 트렌드에 맞춰 bfloat16(bf16) 데이터 타입을 기본으로 학습되어 저장되어 있습니다. 하지만 T4 GPU는 하드웨어 칩 구조상 bfloat16 연산 장치(텐서 코어)가 아예 없습니다. 엔진들이 이를 어떻게든 T4에 맞추려고 내부 컴파일(CUDA Graph, Triton 등)을 시도하다가 꼬이면서 서버가 다운되는 것입니다.

요약하자면 KC-Electra는 단순하고 가벼운 구형 아키텍처라 T4 GPU가 주는 대로 받아먹고 잘 돌아간 반면, Qwen은 최신 고성능 기술(bf16, RMSNorm, FlashInfer)로 무장한 최신형 LLM이라 서빙 엔진들이 성능을 100% 내려고 최신 기술을 들이밀다가 구형 T4 하드웨어와 충돌하는 것입니다. 이것이 엔진을 Default (순정 Transformers)로 바꾸면 해결되는 이유입니다. Default 엔진은 성능을 쥐어짜는 최신 가속 커널(SGLang 커널, CUDA 그래프 등)을 전부 배제하고, 조금 느리더라도 T4가 이해할 수 있는 순수한 PyTorch 기본 연산 코드로만 Qwen을 구동하기 때문입니다.
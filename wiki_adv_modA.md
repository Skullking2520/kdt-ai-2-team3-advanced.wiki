## 모델링 A의 진행 상황을 타 팀원이 이해하기 쉽도록 설명합니다

* (PM) 인코더 수리 테스트 결과

| 모델 | Accuracy | F1 Score | Precision | Recall | FP | FN |
|---|---:|---:|---:|---:|---:|---:|
| v1 | 98.957% | 95.624% | 95.003% | **96.253%** | 177 | **131** |
| v2 | 98.930% | 95.492% | 95.248% | 95.738% | 167 | 149 |
| **v3** | **98.967%** | **95.647%** | **95.443%** | 95.852% | **160** | 145 |

따라서 V3 선택, 구글 드라이브의 PM명 폴더에 공유


* (PM) OCR 테스트 결과(이미지 데이터 5000개 기준)

| OCR | Compact Exact | CER | 문자 정확도 |
| --- | --- | --- | --- |
| PaddleOCR | 79.28% | 0.0169 | 98.31% |
| Tesseract | 49.12% | 0.0934 | 90.66% |
| EasyOCR | 4.78% | 0.2351 | 76.49% |



--------------------------------------------------------------------------------------------------------------------
## 모델링 A의 진행 상황을 타 팀원이 이해하기 쉽도록 설명합니다

* (모델링 A) OCR 테스트 목적

기존 스미싱 탐지 서비스는 사용자가 입력한 문자 본문만 분석할 수 있었습니다.

하지만 실제 스미싱은 문자 캡처 이미지, 안내문 이미지, QR 코드 포함 이미지 등 이미지 형태로도 전달될 수 있기 때문에 이미지 내 텍스트를 추출하는 OCR 모듈이 필요하다고 판단했습니다.

따라서 여러 OCR 엔진의 성능을 비교하고, 최종적으로 스미싱 분류 모델에 연결할 수 있는 OCR 처리 구조를 설계했습니다.


* (모델링 A) OCR 벤치마크 구성

OCR 성능 비교를 위해 `ocr_benchmark` 폴더를 생성하고, 테스트 이미지와 정답 텍스트를 기반으로 평가 환경을 구성했습니다.

| 파일명 | 역할 |
|---|---|
| ground_truth.csv | 테스트 이미지별 정답 텍스트 |
| ocr_easyocr.py | EasyOCR 실행 코드 |
| ocr_paddleocr.py | PaddleOCR 실행 코드 |
| ocr_tesseract.py | Tesseract OCR 실행 코드 |
| ocr_clova.py | CLOVA OCR 실행 코드 |
| evaluate_ocr.py | OCR 결과 평가 코드 |
| ocr_fallback_pipeline.py | PaddleOCR + CLOVA OCR fallback 파이프라인 |
| benchmark_result.csv | OCR 성능 비교 결과 |

테스트 이미지는 GitHub에 직접 올리지 않고, 실행 코드와 결과 CSV만 저장소에 반영했습니다.


* (모델링 A) 비교한 OCR 엔진

이번 작업에서는 EasyOCR, PaddleOCR, Tesseract OCR, CLOVA OCR, PaddleOCR + CLOVA fallback 방식을 비교했습니다.

| OCR 엔진 | 특징 |
|---|---|
| EasyOCR | 설치와 사용이 비교적 간단한 오픈소스 OCR |
| PaddleOCR | 한국어 인식 성능이 비교적 우수한 오픈소스 OCR |
| Tesseract OCR | 로컬에서 빠르게 실행 가능한 OCR 엔진 |
| CLOVA OCR | 네이버 클라우드 기반 상용 OCR API |
| PaddleOCR + CLOVA fallback | PaddleOCR 결과 품질이 낮을 때만 CLOVA OCR을 호출하는 혼합 방식 |


* (모델링 A) OCR 평가 기준

OCR 결과는 정답 텍스트와 OCR 추출 결과를 비교해 정량 평가했습니다.

| 평가 지표 | 설명 |
|---|---|
| Compact Exact | 공백과 줄바꿈을 제거한 뒤 정답과 완전히 일치하는 비율 |
| CER | 문자 단위 오류율 |
| 문자 정확도 | 1 - CER 기준으로 계산한 문자 단위 정확도 |
| 평균 처리시간 | 이미지 1장당 OCR 처리 평균 시간 |


* (모델링 A) OCR 테스트 중 발생한 문제 및 해결

| 문제 | 해결 방법 |
|---|---|
| PaddleOCR 결과 중복 저장 | OCR 결과 저장 전 중복 텍스트 제거 후처리 추가 |
| PaddleOCR 텍스트 순서 뒤섞임 | rec_boxes 좌표 정보를 활용해 위→아래, 왼쪽→오른쪽 순서로 정렬 |
| CLOVA OCR 비용 및 API 의존성 | 모든 이미지에 CLOVA를 적용하지 않고, PaddleOCR 결과 품질이 낮을 때만 fallback 호출 |

fallback 판단 기준에는 PaddleOCR confidence score, OCR 결과 길이, 한글 비율, 이상 특수문자 포함 여부, URL·전화번호 등 핵심 패턴 깨짐 여부를 활용했습니다.


* (모델링 A) OCR 최종 성능 결과

| OCR | Compact Exact | CER | 문자 정확도 | 평균 처리시간 |
|---|---:|---:|---:|---:|
| EasyOCR | 5.00% | 0.1119 | 88.81% | 0.2482초 |
| PaddleOCR | 70.00% | 0.1049 | 89.51% | 1.3997초 |
| Tesseract psm 6 | 30.00% | 0.0997 | 90.03% | 0.1568초 |
| CLOVA OCR | 75.00% | 0.0087 | 99.13% | 1.0636초 |
| PaddleOCR + CLOVA fallback | 90.00% | 0.0035 | 99.65% | 1.6950초 |

따라서 최종적으로 PaddleOCR + CLOVA fallback 방식을 선택했습니다.


* (모델링 A) 최종 OCR 처리 구조

1. 이미지 입력
2. PaddleOCR로 1차 텍스트 추출
3. rec_boxes 좌표 기준으로 텍스트 순서 정렬
4. OCR 결과 품질 점수 계산
5. 품질이 충분하면 PaddleOCR 결과 사용
6. 품질이 낮으면 CLOVA OCR로 fallback
7. 최종 텍스트를 스미싱 분류 모델에 전달

이번 작업을 통해 기존 문자 입력 중심의 스미싱 탐지 구조를 이미지 입력까지 확장할 수 있는 기반을 마련했습니다.

또한 PaddleOCR을 기본 엔진으로 사용하고, 품질이 낮은 경우에만 CLOVA OCR을 호출하는 방식으로 정확도와 비용 효율성을 함께 고려한 OCR 파이프라인을 구축했습니다.
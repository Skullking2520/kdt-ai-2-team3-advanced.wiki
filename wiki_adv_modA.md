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
<html><head></head><body><h1>OCR 벤치마크 및 Fallback 파이프라인 구축</h1><h2>1. 작업 목적</h2><p>기존 스미싱 탐지 서비스는 사용자가 직접 입력한 문자 본문만 분석할 수 있었기 때문에, 이미지 형태로 전달되는 문자 메시지는 처리하기 어려웠다.</p><p>실제 스미싱은 문자 캡처 이미지, 안내문 이미지, QR 코드 포함 이미지 등 다양한 형태로 전달될 수 있다. 따라서 이미지 내부의 텍스트를 추출한 뒤, 이를 기존 스미싱 분류 모델에 전달할 수 있는 OCR 모듈이 필요하다고 판단했다.</p><p>이에 따라 여러 OCR 엔진의 성능을 비교하고, 최종적으로 스미싱 분류 모델과 연결 가능한 OCR 처리 구조를 설계하는 것을 목표로 작업을 진행했다.</p><hr><h2>2. 수행 작업</h2><p>OCR 성능 비교를 위해 <code inline="">ocr_benchmark</code> 폴더를 생성하고, OCR 테스트 이미지와 정답 텍스트를 기반으로 평가 환경을 구성했다.</p><h3>주요 구성 파일</h3>
파일명 | 설명
-- | --
ground_truth.csv | 테스트 이미지별 정답 텍스트
ocr_easyocr.py | EasyOCR 실행 코드
ocr_paddleocr.py | PaddleOCR 실행 코드
ocr_tesseract.py | Tesseract OCR 실행 코드
ocr_clova.py | CLOVA OCR 실행 코드
evaluate_ocr.py | OCR 결과 평가 코드
ocr_fallback_pipeline.py | PaddleOCR + CLOVA OCR fallback 파이프라인
benchmark_result.csv | OCR 성능 비교 결과

<p>최종적으로 <strong>PaddleOCR + CLOVA fallback 방식</strong>이 가장 높은 성능을 보였다.</p><ul><li><p>Compact Exact: <strong>90.00%</strong></p></li><li><p>CER: <strong>0.0035</strong></p></li><li><p>문자 정확도: <strong>99.65%</strong></p></li></ul><hr><h2>7. 최종 OCR 처리 구조</h2><p>최종 OCR 처리 흐름은 다음과 같다.</p><pre><code class="language-text">1. 이미지 입력
2. PaddleOCR로 1차 텍스트 추출
3. rec_boxes 좌표 기준으로 텍스트 순서 정렬
4. OCR 결과 품질 점수 계산
5. 품질이 충분하면 PaddleOCR 결과 사용
6. 품질이 낮으면 CLOVA OCR로 fallback
7. 최종 텍스트를 스미싱 분류 모델에 전달
</code></pre><hr><h2>8. 기대 효과</h2><p>이번 OCR 벤치마크 및 fallback 파이프라인 구축을 통해 기존 문자 입력 중심의 스미싱 탐지 구조를 이미지 입력까지 확장할 수 있는 기반을 마련했다.</p><p>특히 PaddleOCR을 1차 처리 엔진으로 사용하고, 품질이 낮은 경우에만 CLOVA OCR을 호출하는 구조를 적용함으로써 정확도와 비용 효율성을 함께 고려한 OCR 처리 방식을 설계했다.</p><p>이를 통해 향후 문자 캡처 이미지, 안내문 이미지, QR 코드 포함 이미지 등 다양한 형태의 스미싱 메시지를 분석할 수 있는 확장 가능성을 확보했다.</p></body></html>
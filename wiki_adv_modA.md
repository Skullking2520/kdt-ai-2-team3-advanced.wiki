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
<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01//EN" "http://www.w3.org/TR/html4/strict.dtd">
<html>
<head>

<meta http-equiv="Content-Style-Type" content="text/css">
<title></title>
<meta name="Generator" content="Cocoa HTML Writer">
<meta name="CocoaVersion" content="2685.6">
<style type="text/css">
p.p1 {margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Helvetica Neue'}
p.p2 {margin: 0.0px 0.0px 2.0px 0.0px; font: 16.0px 'Helvetica Neue'}
p.p3 {margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'}
p.p4 {margin: 0.0px 0.0px 0.0px 0.0px; text-align: center; font: 13.0px 'Helvetica Neue'}
p.p5 {margin: 0.0px 0.0px 0.0px 0.0px; text-align: center; font: 13.0px 'Apple SD Gothic Neo'}
p.p6 {margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Apple SD Gothic Neo'}
p.p7 {margin: 0.0px 0.0px 0.0px 0.0px; font: 16.0px 'Helvetica Neue'}
p.p8 {margin: 0.0px 0.0px 0.0px 0.0px; text-align: right; font: 13.0px 'Helvetica Neue'}
p.p9 {margin: 0.0px 0.0px 0.0px 0.0px; text-align: right; font: 13.0px 'Apple SD Gothic Neo'}
p.p10 {margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'; min-height: 15.0px}
li.li3 {margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'}
span.s1 {font: 12.0px 'Helvetica Neue'}
span.s2 {font: 13.0px 'Apple SD Gothic Neo'}
span.s3 {font: 13.0px 'Helvetica Neue'}
table.t1 {border-collapse: collapse}
td.td1 {border-style: solid; border-width: 1.0px 1.0px 1.0px 1.0px; border-color: #9a9a9a #9a9a9a #9a9a9a #9a9a9a; padding: 1.0px 5.0px 1.0px 5.0px}
ol.ol1 {list-style-type: decimal}
ul.ul1 {list-style-type: disc}
</style>
</head>
<body>
<p class="p1"><b>OCR 벤치마크 및 Fallback 파이프라인 구축</b></p>
<p class="p2"><b>1. 작업 목적</b></p>
<p class="p3">기존 스미싱 탐지 서비스는 사용자가 입력한 문자 본문만 분석할 수 있었고, 이미지 형태로 전달되는 문자 메시지는 처리하기 어려웠다.<br>
실제 스미싱은 문자 캡처 이미지, 안내문 이미지, QR 코드 포함 이미지 등 다양한 형태로 전달될 수 있기 때문에 이미지 내 텍스트를 추출하는 OCR 모듈이 필요하다고 판단했다.</p>
<p class="p3">이에 따라 여러 OCR 엔진의 성능을 비교하고, 최종적으로 스미싱 분류 모델에 연결할 수 있는 OCR 처리 구조를 설계하는 것을 목표로 작업을 진행했다.</p>
<p class="p2"><b>2. 수행 작업</b></p>
<p class="p3">OCR 성능 비교를 위해 <span class="s1">ocr_benchmark</span> 폴더를 생성하고, OCR 테스트 이미지와 정답 텍스트를 기반으로 평가 환경을 구성했다.</p>
<p class="p3">주요 구성 파일은 다음과 같다.</p>
<ul class="ul1">
<li class="li3">ground_truth.csv: 테스트 이미지별 정답 텍스트</li>
<li class="li3">ocr_easyocr.py: EasyOCR 실행 코드</li>
<li class="li3">ocr_paddleocr.py: PaddleOCR 실행 코드</li>
<li class="li3">ocr_tesseract.py: Tesseract OCR 실행 코드</li>
<li class="li3">ocr_clova.py: CLOVA OCR 실행 코드</li>
<li class="li3">evaluate_ocr.py: OCR 결과 평가 코드</li>
<li class="li3">ocr_fallback_pipeline.py: PaddleOCR + CLOVA OCR fallback 파이프라인</li>
<li class="li3">benchmark_result.csv: OCR 성능 비교 결과</li>
</ul>
<p class="p3">테스트 이미지는 GitHub에 직접 올리지 않고, 결과 CSV와 실행 코드만 저장소에 반영했다.</p>
<p class="p2"><b>3. 비교한 OCR 엔진</b></p>
<p class="p3">이번 작업에서는 다음 OCR 엔진을 비교했다.</p>

OCR 엔진 | 특징
-- | --
EasyOCR | 설치와 사용이 비교적 간단한 오픈소스 OCR
PaddleOCR | 한국어 인식 성능이 비교적 우수한 오픈소스 OCR
Tesseract OCR | 로컬에서 빠르게 실행 가능한 전통적인 OCR 엔진
CLOVA OCR | 네이버 클라우드 기반 상용 OCR API
PaddleOCR + CLOVA fallback | PaddleOCR 결과 품질이 낮을 때만 CLOVA OCR을 호출하는 혼합 방식


<p class="p3">최종적으로 PaddleOCR + CLOVA fallback 방식이 가장 높은 성능을 보였다.<br>
Compact Exact는 90.00%, CER은 0.0035, 문자 정확도는 99.65%로 나타났다.</p>
<p class="p2"><b>7. 최종 OCR 처리 구조</b></p>
<p class="p3">최종적으로 제안한 OCR 처리 흐름은 다음과 같다.</p>
<ol class="ol1">
<li class="li3">이미지 입력</li>
<li class="li3">PaddleOCR로 1차 텍스트 추출</li>
<li class="li3">rec_boxes 좌표 기준으로 텍스트 순서 정렬</li>
<li class="li3">OCR 결과 품질 점수 계산</li>
<li class="li3">품질이 충분하면 PaddleOCR 결과 사용</li>
<li class="li3">품질이 낮으면 CLOVA OCR로 fallback</li>
<li class="li3">최종 텍스트를 스미싱 분류 모델에 전달</li>
</ol>
<p class="p10"><br></p>
</body>
</html>
<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01//EN" "http://www.w3.org/TR/html4/strict.dtd">
<html>
<head>

<meta http-equiv="Content-Style-Type" content="text/css">
<title></title>
<meta name="Generator" content="Cocoa HTML Writer">
<meta name="CocoaVersion" content="2685.6">
<style type="text/css">
p.p1 {margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Helvetica Neue'}
p.p2 {margin: 0.0px 0.0px 2.0px 0.0px; font: 16.0px 'Helvetica Neue'}
p.p3 {margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'}
p.p4 {margin: 0.0px 0.0px 0.0px 0.0px; text-align: center; font: 13.0px 'Helvetica Neue'}
p.p5 {margin: 0.0px 0.0px 0.0px 0.0px; text-align: center; font: 13.0px 'Apple SD Gothic Neo'}
p.p6 {margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Apple SD Gothic Neo'}
p.p7 {margin: 0.0px 0.0px 0.0px 0.0px; font: 16.0px 'Helvetica Neue'}
p.p8 {margin: 0.0px 0.0px 0.0px 0.0px; text-align: right; font: 13.0px 'Helvetica Neue'}
p.p9 {margin: 0.0px 0.0px 0.0px 0.0px; text-align: right; font: 13.0px 'Apple SD Gothic Neo'}
p.p10 {margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'; min-height: 15.0px}
li.li3 {margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'}
span.s1 {font: 12.0px 'Helvetica Neue'}
span.s2 {font: 13.0px 'Apple SD Gothic Neo'}
span.s3 {font: 13.0px 'Helvetica Neue'}
table.t1 {border-collapse: collapse}
td.td1 {border-style: solid; border-width: 1.0px 1.0px 1.0px 1.0px; border-color: #9a9a9a #9a9a9a #9a9a9a #9a9a9a; padding: 1.0px 5.0px 1.0px 5.0px}
ol.ol1 {list-style-type: decimal}
ul.ul1 {list-style-type: disc}
</style>
</head>
<body>
<p class="p1"><b>OCR 벤치마크 및 Fallback 파이프라인 구축</b></p>
<p class="p2"><b>1. 작업 목적</b></p>
<p class="p3">기존 스미싱 탐지 서비스는 사용자가 입력한 문자 본문만 분석할 수 있었고, 이미지 형태로 전달되는 문자 메시지는 처리하기 어려웠다.<br>
실제 스미싱은 문자 캡처 이미지, 안내문 이미지, QR 코드 포함 이미지 등 다양한 형태로 전달될 수 있기 때문에 이미지 내 텍스트를 추출하는 OCR 모듈이 필요하다고 판단했다.</p>
<p class="p3">이에 따라 여러 OCR 엔진의 성능을 비교하고, 최종적으로 스미싱 분류 모델에 연결할 수 있는 OCR 처리 구조를 설계하는 것을 목표로 작업을 진행했다.</p>
<p class="p2"><b>2. 수행 작업</b></p>
<p class="p3">OCR 성능 비교를 위해 <span class="s1">ocr_benchmark</span> 폴더를 생성하고, OCR 테스트 이미지와 정답 텍스트를 기반으로 평가 환경을 구성했다.</p>
<p class="p3">주요 구성 파일은 다음과 같다.</p>
<ul class="ul1">
<li class="li3">ground_truth.csv: 테스트 이미지별 정답 텍스트</li>
<li class="li3">ocr_easyocr.py: EasyOCR 실행 코드</li>
<li class="li3">ocr_paddleocr.py: PaddleOCR 실행 코드</li>
<li class="li3">ocr_tesseract.py: Tesseract OCR 실행 코드</li>
<li class="li3">ocr_clova.py: CLOVA OCR 실행 코드</li>
<li class="li3">evaluate_ocr.py: OCR 결과 평가 코드</li>
<li class="li3">ocr_fallback_pipeline.py: PaddleOCR + CLOVA OCR fallback 파이프라인</li>
<li class="li3">benchmark_result.csv: OCR 성능 비교 결과</li>
</ul>
<p class="p3">테스트 이미지는 GitHub에 직접 올리지 않고, 결과 CSV와 실행 코드만 저장소에 반영했다.</p>
<p class="p2"><b>3. 비교한 OCR 엔진</b></p>
<p class="p3">이번 작업에서는 다음 OCR 엔진을 비교했다.</p>

OCR 엔진 | 특징
-- | --
EasyOCR | 설치와 사용이 비교적 간단한 오픈소스 OCR
PaddleOCR | 한국어 인식 성능이 비교적 우수한 오픈소스 OCR
Tesseract OCR | 로컬에서 빠르게 실행 가능한 전통적인 OCR 엔진
CLOVA OCR | 네이버 클라우드 기반 상용 OCR API
PaddleOCR + CLOVA fallback | PaddleOCR 결과 품질이 낮을 때만 CLOVA OCR을 호출하는 혼합 방식


<p class="p3">최종적으로 PaddleOCR + CLOVA fallback 방식이 가장 높은 성능을 보였다.<br>
Compact Exact는 90.00%, CER은 0.0035, 문자 정확도는 99.65%로 나타났다.</p>
<p class="p2"><b>7. 최종 OCR 처리 구조</b></p>
<p class="p3">최종적으로 제안한 OCR 처리 흐름은 다음과 같다.</p>
<ol class="ol1">
<li class="li3">이미지 입력</li>
<li class="li3">PaddleOCR로 1차 텍스트 추출</li>
<li class="li3">rec_boxes 좌표 기준으로 텍스트 순서 정렬</li>
<li class="li3">OCR 결과 품질 점수 계산</li>
<li class="li3">품질이 충분하면 PaddleOCR 결과 사용</li>
<li class="li3">품질이 낮으면 CLOVA OCR로 fallback</li>
<li class="li3">최종 텍스트를 스미싱 분류 모델에 전달</li>
</ol>
<p class="p10"><br></p>
</body>
</html>

<html>
<body>
<!--StartFragment--><html><head></head><body><h1>모니터링 기초: Prometheus &amp; Grafana 실무 가이드</h1>
<blockquote>
<p>본 문서는 백엔드 개발에 투입되는 신입 개발자를 위해 작성되었습니다.<br>
Observability의 핵심 개념과 FastAPI + Prometheus + Grafana 연동을 코드 예시 중심으로 정리합니다.</p>
</blockquote>
<hr>
<h2>목차</h2>
<ol>
<li>Observability란?</li>
<li>Prometheus 기초</li>
<li>FastAPI 연동 (prometheus-fastapi-instrumentator)</li>
<li>PromQL 기초</li>
<li>Grafana 기초</li>
<li>필수 모니터링 지표</li>
<li>Docker Compose로 전체 구성</a></li>
<li>실무 설정 예시 모음</a></li>
</ol>
<hr>
<h2>1. Observability란?</h2>
<p><strong>Observability(관측 가능성)</strong> 는 시스템 외부 출력만으로 내부 상태를 파악할 수 있는 능력입니다. 서비스가 느려졌을 때, 어디서 왜 느려졌는지 알 수 있어야 합니다.</p>
<pre><code>Observability의 3가지 기둥 (Three Pillars)

┌─────────────┐  ┌─────────────┐  ┌─────────────┐
│   Metrics   │  │    Logs     │  │   Traces    │
│  (지표)     │  │  (로그)     │  │  (추적)     │
│             │  │             │  │             │
│ 숫자로 표현  │  │ 이벤트 기록  │  │ 요청 흐름   │
│ CPU, 응답   │  │ 에러 메시지  │  │ 서비스 간   │
│ 시간, RPS   │  │ 접근 기록   │  │ 처리 경로   │
│             │  │             │  │             │
│ Prometheus  │  │ ELK Stack   │  │ Jaeger      │
│ Grafana     │  │ Loki        │  │ Zipkin      │
└─────────────┘  └─────────────┘  └─────────────┘
</code></pre>
<p><strong>Instrumentation:</strong> 코드나 시스템에 측정 지점을 심어 데이터를 수집하는 행위입니다. <code>prometheus-fastapi-instrumentator</code>는 FastAPI에 자동으로 instrumentation을 적용합니다.</p>
<hr>
<h2>2. Prometheus 기초</h2>
<p><strong>Prometheus</strong>는 오픈소스 시계열(time-series) 메트릭 수집 및 저장 시스템입니다.</p>
<pre><code>동작 방식: Pull 방식 (Prometheus가 능동적으로 수집)

┌────────────┐     /metrics 엔드포인트     ┌──────────────┐
│  FastAPI   │ ◀──────────── 스크레이핑 ── │  Prometheus  │
│  서버      │     (기본 15초 간격)         │  서버        │
└────────────┘                             └──────┬───────┘
                                                  │ 쿼리(PromQL)
                                           ┌──────▼───────┐
                                           │   Grafana    │
                                           │  (시각화)    │
                                           └──────────────┘
</code></pre>
<h3>2.1 메트릭 타입</h3>

타입 | 설명 | 예시
-- | -- | --
Counter | 누적 증가만 하는 값 (재시작 시 0으로 초기화) | 총 요청 수, 에러 수
Gauge | 증가/감소 모두 가능한 현재 값 | 현재 메모리 사용량, 연결 수
Histogram | 값의 분포를 버킷으로 측정 | 응답 시간 분포, 요청 크기
Summary | 분위수(percentile) 직접 계산 | P95, P99 응답 시간


<h3>핵심 PromQL 요약</h3>

```txt
# RPS (초당 요청 수)
sum(rate(http_requests_total[1m]))

# 5xx 에러율
sum(rate(http_requests_total{status="5xx"}[5m])) / sum(rate(http_requests_total[5m])) * 100

# P95 응답 시간
histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket[5m])) by (le))

# CPU 사용률
100 - avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100

# 메모리 사용률
(1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100
```
<hr>
<blockquote>
<p><strong>실무 팁:</strong><br>
Grafana 대시보드를 직접 구성하기 전에 커뮤니티 대시보드 ID <strong>1860</strong>(Node Exporter)과 <strong>17175</strong>(FastAPI)를 먼저 Import 하십시오. 대부분의 필수 지표가 즉시 시각화됩니다.<br>
알림(Alert)은 에러율 1% 초과, P99 응답시간 3초 초과, 메모리 85% 초과 세 가지를 최우선으로 설정하십시오.</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html>

## 2. Prometheus 기초

**Prometheus**는 오픈소스 시계열(time-series) 메트릭 수집 및 저장 시스템입니다.

```
동작 방식: Pull 방식 (Prometheus가 능동적으로 수집)

┌────────────┐     /metrics 엔드포인트     ┌──────────────┐
│  FastAPI   │ ◀──────────── 스크레이핑 ── │  Prometheus  │
│  서버      │     (기본 15초 간격)         │  서버        │
└────────────┘                             └──────┬───────┘
                                                  │ 쿼리(PromQL)
                                           ┌──────▼───────┐
                                           │   Grafana    │
                                           │  (시각화)    │
                                           └──────────────┘
```

### 2.1 메트릭 타입

| 타입 | 설명 | 예시 |
|---|---|---|
| **Counter** | 누적 증가만 하는 값 (재시작 시 0으로 초기화) | 총 요청 수, 에러 수 |
| **Gauge** | 증가/감소 모두 가능한 현재 값 | 현재 메모리 사용량, 연결 수 |
| **Histogram** | 값의 분포를 버킷으로 측정 | 응답 시간 분포, 요청 크기 |
| **Summary** | 분위수(percentile) 직접 계산 | P95, P99 응답 시간 |

```
Histogram 예시: 응답 시간 분포

버킷:  0.1s 이하  |  0.25s 이하  |  0.5s 이하  |  1s 이하  |  +Inf
카운트:    120    |     180      |     210     |    230    |   250
→ 전체 250 요청 중 120개(48%)가 0.1초 이내에 처리됨
```

---

## 3. FastAPI 연동 (prometheus-fastapi-instrumentator)

### 3.1 설치

```bash
pip install prometheus-fastapi-instrumentator
```

### 3.2 기본 연동

```python
# main.py
from fastapi import FastAPI
from prometheus_fastapi_instrumentator import Instrumentator

app = FastAPI()

# Instrumentation 설정 및 /metrics 엔드포인트 자동 등록
Instrumentator(
    should_group_status_codes=True,   # 2xx, 3xx, 4xx, 5xx로 그룹화
    should_ignore_untemplated=True,   # 템플릿 없는 경로 무시 (/docs 등)
    should_respect_env_var=True,      # 환경변수로 비활성화 가능
    excluded_handlers=["/health", "/metrics"],  # 수집 제외 경로
).instrument(app).expose(app)
# expose(): GET /metrics 엔드포인트 등록 (Prometheus가 여기서 수집)

@app.get("/health")
def health_check():
    return {"status": "ok"}
```

### 3.3 /metrics 엔드포인트 확인

```bash
# 서버 실행 후 메트릭 확인
curl http://localhost:8000/metrics
```

```
# 출력 예시
# HELP http_requests_total Total number of requests by method, status and handler.
# TYPE http_requests_total counter
http_requests_total{handler="/users",method="GET",status="2xx"} 1523.0
http_requests_total{handler="/users",method="GET",status="4xx"} 12.0

# HELP http_request_duration_seconds Duration of HTTP requests in seconds
# TYPE http_request_duration_seconds histogram
http_request_duration_seconds_bucket{handler="/users",le="0.1"} 1200.0
http_request_duration_seconds_bucket{handler="/users",le="0.25"} 1450.0
http_request_duration_seconds_sum{handler="/users"} 312.5
http_request_duration_seconds_count{handler="/users"} 1523.0
```

### 3.4 커스텀 메트릭 추가

```python
# main.py
from prometheus_client import Counter, Gauge, Histogram

# 비즈니스 로직 전용 커스텀 메트릭 정의
active_users = Gauge(
    "active_users_total",
    "현재 활성 사용자 수"
)

payment_counter = Counter(
    "payment_processed_total",
    "처리된 결제 수",
    ["status"]   # 레이블: success / failed
)

# 엔드포인트에서 사용
@app.post("/payment")
def process_payment():
    try:
        # 결제 처리 로직...
        payment_counter.labels(status="success").inc()   # +1
        return {"result": "ok"}
    except Exception:
        payment_counter.labels(status="failed").inc()    # +1
        raise
```

---

## 4. PromQL 기초

**PromQL(Prometheus Query Language)** 은 Prometheus에 저장된 메트릭을 조회하는 쿼리 언어입니다. Grafana 패널 설정에 직접 사용합니다.

```
기본 문법: 메트릭명{레이블 필터}[시간 범위]
```

```promql
# ── 즉시 값 조회 ────────────────────────────────────────

# 특정 핸들러의 전체 요청 수 (Counter 누적값)
http_requests_total{handler="/api/users"}

# 레이블 필터: 4xx 에러만
http_requests_total{status="4xx"}


# ── 비율 계산 (rate) ────────────────────────────────────

# 초당 요청 수 (RPS): 최근 5분 동안의 평균 비율
rate(http_requests_total[5m])

# 초당 에러 수: 최근 5분
rate(http_requests_total{status=~"4xx|5xx"}[5m])

# 에러율 (%): 에러 요청 / 전체 요청
rate(http_requests_total{status=~"4xx|5xx"}[5m])
/
rate(http_requests_total[5m])
* 100


# ── 응답 시간 ───────────────────────────────────────────

# P95 응답 시간 (95%의 요청이 이 시간 이내에 처리됨)
histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m]))

# P99 응답 시간
histogram_quantile(0.99, rate(http_request_duration_seconds_bucket[5m]))

# 평균 응답 시간
rate(http_request_duration_seconds_sum[5m])
/
rate(http_request_duration_seconds_count[5m])


# ── 시스템 지표 ─────────────────────────────────────────

# CPU 사용률 (%)
100 - (avg by(instance)(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

# 메모리 사용률 (%)
(1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100

# 디스크 사용률 (%)
(1 - node_filesystem_avail_bytes / node_filesystem_size_bytes) * 100
```

---

## 5. Grafana 기초

**Grafana**는 Prometheus 등 다양한 데이터 소스를 연결하여 대시보드로 시각화하는 도구입니다.

### 5.1 Prometheus 데이터 소스 연결

```
Grafana 접속 (http://localhost:3000, 기본 admin/admin)
→ Connections → Data sources → Add data source
→ Prometheus 선택
→ URL: http://prometheus:9090   (Docker Compose 내부 통신)
→ Save & test
```

### 5.2 대시보드 패널 구성

```
Dashboard → Add panel → 패널 타입 선택

주요 패널 타입:
  Time series  : 시간에 따른 변화 추이 (RPS, 응답 시간)
  Gauge        : 현재 단일 값 표시 (CPU, 메모리 %)
  Stat         : 숫자 강조 표시 (총 요청 수, 에러율)
  Table        : 표 형식 (엔드포인트별 통계)
  Heatmap      : 응답 시간 분포 (Histogram 시각화)
```

### 5.3 알림 (Alert) 설정

```
패널 → Alert → New alert rule

조건 예시:
  - 에러율 > 5% → Slack 알림
  - P99 응답 시간 > 2초 → 이메일 알림
  - 메모리 사용률 > 85% → PagerDuty 알림

Alert 상태:
  Normal   → Pending (조건 충족) → Firing (알림 발송)
             (for: 1m 동안 유지 시 Firing)
```

---

## 6. 필수 모니터링 지표

RAM 8GB 단일 서버 기준으로 반드시 확인해야 하는 지표입니다.

### 6.1 서버 시스템 지표 (Node Exporter)

```
Node Exporter 설치 필요: docker run -d --net="host" prom/node-exporter
```

| 지표 | PromQL | 임계값 기준 |
|---|---|---|
| **CPU 사용률** | `100 - avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100` | 80% 초과 시 주의 |
| **메모리 사용률** | `(1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100` | 85% 초과 시 주의 |
| **디스크 사용률** | `(1 - node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"}) * 100` | 80% 초과 시 주의 |
| **디스크 I/O** | `rate(node_disk_io_time_seconds_total[5m]) * 100` | 지속 80% 초과 시 병목 |

### 6.2 애플리케이션 지표 (FastAPI)

| 지표 | PromQL | 설명 |
|---|---|---|
| **초당 요청 수 (RPS)** | `sum(rate(http_requests_total[1m]))` | 트래픽 규모 파악 |
| **에러율 (%)** | `sum(rate(http_requests_total{status=~"5xx"}[5m])) / sum(rate(http_requests_total[5m])) * 100` | 1% 초과 시 즉시 확인 |
| **P95 응답 시간** | `histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket[5m])) by (le))` | 1초 초과 시 주의 |
| **P99 응답 시간** | `histogram_quantile(0.99, sum(rate(http_request_duration_seconds_bucket[5m])) by (le))` | 3초 초과 시 주의 |

### 6.3 핵심 대시보드 구성 권장

```
상단 한눈에 보기 (Stat 패널)
  [RPS]  [에러율]  [P95 응답]  [CPU%]  [메모리%]

중단 추이 그래프 (Time series 패널)
  [시간별 RPS]  [시간별 에러율]

하단 상세 분석 (Table 패널)
  [엔드포인트별 요청 수 / 에러율 / P95 응답시간]
```

---

## 7. Docker Compose로 전체 구성

```yaml
# docker-compose.yml

services:
  app:
    build: .
    container_name: fastapi-app
    ports:
      - "8000:8000"
    networks:
      - monitoring

  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus/prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - prometheus_data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.retention.time=15d'   # 15일치 데이터 보관
    networks:
      - monitoring
    restart: unless-stopped

  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin123   # 초기 비밀번호
    volumes:
      - grafana_data:/var/lib/grafana
    networks:
      - monitoring
    restart: unless-stopped

  node-exporter:
    image: prom/node-exporter:latest
    container_name: node-exporter
    ports:
      - "9100:9100"
    volumes:
      - /proc:/host/proc:ro
      - /sys:/host/sys:ro
      - /:/rootfs:ro
    command:
      - '--path.procfs=/host/proc'
      - '--path.sysfs=/host/sys'
    networks:
      - monitoring
    restart: unless-stopped

volumes:
  prometheus_data:
  grafana_data:

networks:
  monitoring:
    driver: bridge
```

```yaml
# prometheus/prometheus.yml

global:
  scrape_interval: 15s       # 15초마다 메트릭 수집
  evaluation_interval: 15s   # 15초마다 알림 규칙 평가

scrape_configs:
  - job_name: "fastapi-app"
    static_configs:
      - targets: ["app:8000"]     # 컨테이너 이름으로 접근
    metrics_path: "/metrics"

  - job_name: "node-exporter"
    static_configs:
      - targets: ["node-exporter:9100"]
```

---

## 8. 실무 설정 예시 모음

### 8.1 /metrics 보안 처리

```python
# main.py: /metrics를 내부 네트워크에서만 접근 가능하게 분리
from fastapi import FastAPI, Request, HTTPException
from prometheus_fastapi_instrumentator import Instrumentator
import os

app = FastAPI()

instrumentator = Instrumentator(
    excluded_handlers=["/health", "/metrics"]
).instrument(app)

@app.on_event("startup")
async def startup():
    instrumentator.expose(app, include_in_schema=False)
    # include_in_schema=False: Swagger 문서에서 /metrics 숨김

# Nginx에서 /metrics를 외부 차단
# location /metrics {
#     allow 10.0.0.0/8;    # 내부 네트워크만 허용
#     deny all;
# }
```

### 8.2 Grafana 커뮤니티 대시보드 활용

```
직접 구성 대신 검증된 커뮤니티 대시보드를 Import하여 빠르게 시작합니다.

Grafana → Dashboards → Import → ID 입력

주요 대시보드 ID:
  1860   : Node Exporter Full (서버 시스템 지표 종합)
  17175  : FastAPI Observability
```

---

## 빠른 참조 (Quick Reference)

### 접속 URL

| 서비스 | URL | 기본 계정 |
|---|---|---|
| FastAPI 메트릭 | `http://localhost:8000/metrics` | — |
| Prometheus | `http://localhost:9090` | — |
| Grafana | `http://localhost:3000` | admin / admin123 |
| Node Exporter | `http://localhost:9100/metrics` | — |

### 핵심 PromQL 요약

```promql
# RPS (초당 요청 수)
sum(rate(http_requests_total[1m]))

# 5xx 에러율
sum(rate(http_requests_total{status="5xx"}[5m])) / sum(rate(http_requests_total[5m])) * 100

# P95 응답 시간
histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket[5m])) by (le))

# CPU 사용률
100 - avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100

# 메모리 사용률
(1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100
```

---

> **실무 팁:**  
> Grafana 대시보드를 직접 구성하기 전에 커뮤니티 대시보드 ID **1860**(Node Exporter)과 **17175**(FastAPI)를 먼저 Import 하십시오. 대부분의 필수 지표가 즉시 시각화됩니다.  
> 알림(Alert)은 에러율 1% 초과, P99 응답시간 3초 초과, 메모리 85% 초과 세 가지를 최우선으로 설정하십시오.
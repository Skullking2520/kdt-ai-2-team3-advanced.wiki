<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Docker 기초: 백엔드 개발자 실무 가이드</h1>
<blockquote>
<p>본 문서는 백엔드 및 클라우드 네이티브 개발에 투입되는 신입 개발자를 위해 작성되었습니다.<br>
Docker의 핵심 개념과 명령어, 실무 구성 패턴을 코드 예시 중심으로 정리합니다.</p>
</blockquote>
<hr>
<h2>목차</h2>
<ol>
<li>컨테이너와 Docker란?</li>
<li>설치 및 기본 명령어</li>
<li>도커 이미지 (Image)</li>
<li>도커 컨테이너 (Container)</li>
<li>Dockerfile</li>
<li>도커 볼륨 (Volume)</li>
<li>도커 네트워크 (Network)</li>
<li>Docker Compose</li>
<li>실무 설정 예시 모음</li>
</ol>
<hr>
<h2>1. 컨테이너와 Docker란?</h2>
<p><strong>컨테이너(Container)</strong> 는 애플리케이션과 그 실행에 필요한 모든 것(코드, 런타임, 라이브러리, 설정)을 하나로 묶어 격리된 환경에서 실행하는 기술입니다.</p>
<pre><code>가상머신 (VM)                    컨테이너 (Docker)
┌──────────────────────┐         ┌──────────────────────┐
│  App A  │  App B     │         │  App A  │  App B     │
├─────────┼────────────┤         ├─────────┼────────────┤
│ Guest OS│ Guest OS   │         │         │            │
├─────────┴────────────┤         │   Docker Engine       │
│    하이퍼바이저        │         ├──────────────────────┤
├──────────────────────┤         │      Host OS          │
│      Host OS         │         ├──────────────────────┤
├──────────────────────┤         │      하드웨어          │
│      하드웨어          │         └──────────────────────┘
└──────────────────────┘
   무겁고 느림 (분 단위 부팅)        가볍고 빠름 (초 단위 시작)
</code></pre>
<p><strong>컨테이너의 핵심 장점:</strong></p>

장점 | 설명
-- | --
환경 일관성 | "내 PC에서는 되는데" 문제 해결. 개발/스테이징/프로덕션 환경 동일
격리성 | 컨테이너끼리 독립된 프로세스·파일시스템·네트워크
이식성 | Docker만 설치되어 있으면 어느 서버에서든 동일하게 실행
빠른 배포 | 이미지 빌드 후 어디서든 수 초 내 실행


<hr>
<blockquote>
<p><strong>실무 팁:</strong><br>
이미지 태그는 <code>latest</code> 대신 <code>nginx:1.25</code>처럼 <strong>버전을 명시</strong>하십시오. <code>latest</code>는 어느 시점에 어떤 버전인지 추적이 불가능하여 예기치 않은 장애의 원인이 됩니다.<br>
컨테이너에 직접 접속해 파일을 수정하지 마십시오. 컨테이너 재생성 시 변경 사항이 사라지므로, 모든 변경은 Dockerfile과 볼륨으로 관리해야 합니다.</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html>

## 2. 설치 및 기본 명령어

### 2.1 설치 (Ubuntu 기준)

```bash
# Docker 공식 스크립트로 설치
curl -fsSL https://get.docker.com | sh

# 현재 사용자에게 Docker 권한 부여 (sudo 없이 사용)
sudo usermod -aG docker $USER
newgrp docker   # 그룹 적용 (또는 재로그인)

# 설치 확인
docker version
docker info
```

### 2.2 Docker 시스템 명령어

```bash
# 전체 디스크 사용량 확인 (이미지 + 컨테이너 + 볼륨)
docker system df

# 미사용 리소스 일괄 삭제 (중지된 컨테이너, 태그 없는 이미지, 미사용 네트워크)
docker system prune

# 볼륨까지 포함하여 삭제 (주의: 데이터 삭제됨)
docker system prune --volumes
```

---

## 3. 이미지 (Image)

이미지는 컨테이너를 만들기 위한 **읽기 전용 템플릿**입니다. 레이어(Layer) 구조로 구성되어 중복 레이어는 재사용합니다.

```bash
# Docker Hub에서 이미지 검색
docker search nginx

# 이미지 내려받기
docker pull nginx              # 최신 버전 (latest 태그)
docker pull nginx:1.25         # 특정 버전 (태그 명시 권장)

# 로컬 이미지 목록 확인
docker images
docker image ls

# 이미지 상세 정보 확인 (레이어, 환경변수, 명령 등)
docker image inspect nginx

# 이미지 삭제
docker rmi nginx:1.25
docker image rm nginx:1.25

# 태그 없는 이미지(dangling) 일괄 삭제
docker image prune

# 이미지를 파일로 저장 (오프라인 환경 배포 시)
docker save -o nginx.tar nginx:1.25

# 파일에서 이미지 불러오기
docker load -i nginx.tar
```

---

## 4. 컨테이너 (Container)

컨테이너는 이미지를 실행한 **인스턴스**입니다.

```bash
# 컨테이너 실행 (기본)
docker run nginx

# 주요 옵션과 함께 실행
docker run \
  --name my-nginx \           # 컨테이너 이름 지정
  -d \                        # 백그라운드(detached) 실행
  -p 8080:80 \                # 호스트 포트:컨테이너 포트 매핑
  -e MY_ENV=hello \           # 환경변수 설정
  -v /host/path:/container/path \  # 볼륨 마운트
  --restart unless-stopped \  # 재시작 정책
  nginx:1.25

# 컨테이너 목록 확인
docker ps           # 실행 중인 컨테이너
docker ps -a        # 중지된 컨테이너 포함 전체

# 컨테이너 시작 / 중지 / 재시작
docker start my-nginx
docker stop my-nginx
docker restart my-nginx

# 컨테이너 삭제 (실행 중이면 중지 후 삭제)
docker rm my-nginx
docker rm -f my-nginx        # 강제 삭제 (중지 없이)

# 실행 중인 컨테이너 내부 셸 접속
docker exec -it my-nginx bash
docker exec -it my-nginx sh  # bash가 없는 경량 이미지

# 컨테이너 로그 확인
docker logs my-nginx
docker logs -f my-nginx      # 실시간 스트림 (-f: follow)
docker logs --tail 100 my-nginx   # 마지막 100줄

# 컨테이너 리소스 사용량 실시간 확인
docker stats
docker stats my-nginx

# 컨테이너 상세 정보 확인 (IP, 마운트, 환경변수 등)
docker inspect my-nginx
```

**재시작 정책 (`--restart`) 옵션:**

| 정책 | 설명 |
|---|---|
| `no` | 재시작 안 함 (기본값) |
| `always` | 항상 재시작 |
| `unless-stopped` | 수동 중지 전까지 재시작 (프로덕션 권장) |
| `on-failure` | 비정상 종료 시에만 재시작 |

---

## 5. Dockerfile

Dockerfile은 이미지를 빌드하기 위한 명령어 스크립트입니다.

### 5.1 주요 명령어

```dockerfile
# Dockerfile

# FROM: 베이스 이미지 지정 (항상 첫 줄)
FROM python:3.11-slim

# WORKDIR: 컨테이너 내 작업 디렉토리 설정
WORKDIR /app

# COPY: 호스트 파일 → 컨테이너로 복사
# 의존성 파일을 먼저 복사하여 레이어 캐시 활용
COPY requirements.txt .

# RUN: 이미지 빌드 시 실행할 명령어
RUN pip install --no-cache-dir -r requirements.txt

# 소스코드 복사 (requirements.txt 이후에 복사하여 캐시 최적화)
COPY . .

# ENV: 환경변수 설정
ENV APP_ENV=production

# EXPOSE: 컨테이너가 사용하는 포트 문서화 (실제 포트 오픈은 run -p로)
EXPOSE 8000

# CMD: 컨테이너 시작 시 실행할 기본 명령어 (docker run으로 덮어쓰기 가능)
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]

# ENTRYPOINT: 컨테이너 실행 시 항상 실행되는 명령어 (덮어쓰기 불가)
# ENTRYPOINT ["uvicorn", "main:app"]
```

### 5.2 이미지 빌드

```bash
# 현재 디렉토리의 Dockerfile로 이미지 빌드
docker build -t myapp:1.0 .

# 빌드 컨텍스트와 Dockerfile 위치 지정
docker build -t myapp:1.0 -f ./docker/Dockerfile .

# 빌드 과정 상세 출력
docker build --progress=plain -t myapp:1.0 .

# 캐시 없이 새로 빌드
docker build --no-cache -t myapp:1.0 .
```

### 5.3 .dockerignore

빌드 컨텍스트에서 제외할 파일을 지정합니다. `.gitignore`와 동일한 문법입니다.

```
# .dockerignore
__pycache__/
*.pyc
.env
.git
.venv
*.log
node_modules/
```

---

## 6. 볼륨 (Volume)

컨테이너는 삭제되면 내부 데이터도 함께 사라집니다. **볼륨**은 데이터를 컨테이너 외부에 영구적으로 저장하는 메커니즘입니다.

```
호스트 파일시스템
┌──────────────────────────────────────┐
│  /var/lib/docker/volumes/myvolume    │ ← Docker 관리 볼륨
│  /home/user/mydata                   │ ← 바인드 마운트
└──────────────┬───────────────────────┘
               │ 마운트
┌──────────────▼───────────────────────┐
│  컨테이너 내부 /data                  │
└──────────────────────────────────────┘
```

### 6.1 볼륨 종류

| 종류 | 명령어 예시 | 설명 |
|---|---|---|
| **Named Volume** | `-v myvolume:/data` | Docker가 관리. DB 데이터 등 영구 저장에 권장 |
| **Bind Mount** | `-v /host/path:/container/path` | 호스트 경로 직접 마운트. 개발 시 소스코드 동기화에 활용 |
| **tmpfs Mount** | `--tmpfs /tmp` | 메모리에만 저장. 컨테이너 종료 시 삭제 |

```bash
# Named Volume 생성
docker volume create myvolume

# 볼륨 목록 확인
docker volume ls

# 볼륨 상세 정보 (실제 저장 경로 등)
docker volume inspect myvolume

# 볼륨을 마운트하여 컨테이너 실행
docker run -d \
  --name mysql-container \
  -v mysql_data:/var/lib/mysql \   # Named Volume
  -e MYSQL_ROOT_PASSWORD=secret \
  mysql:8.0

# 미사용 볼륨 삭제
docker volume prune

# 특정 볼륨 삭제
docker volume rm myvolume
```

---

## 7. 네트워크 (Network)

Docker 네트워크는 컨테이너 간 통신을 담당합니다.

### 7.1 기본 네트워크 드라이버

| 드라이버 | 설명 | 사용 예시 |
|---|---|---|
| **bridge** | 기본값. 같은 호스트의 컨테이너 간 통신 | 단일 서버 서비스 구성 |
| **host** | 호스트 네트워크 직접 사용 (포트 격리 없음) | 성능이 중요한 경우 |
| **none** | 네트워크 완전 비활성화 | 외부 통신 불필요한 배치 작업 |

### 7.2 네트워크 명령어

```bash
# 네트워크 목록 확인
docker network ls

# 사용자 정의 bridge 네트워크 생성 (권장)
docker network create my-network

# 네트워크 지정하여 컨테이너 실행
docker run -d --name app --network my-network myapp:1.0
docker run -d --name db  --network my-network mysql:8.0

# 같은 네트워크의 컨테이너는 컨테이너 이름으로 통신 가능
# app 컨테이너 내부에서: mysql -h db -u root -p
#                              ↑ 컨테이너 이름이 호스트명으로 동작

# 실행 중인 컨테이너를 네트워크에 추가/제거
docker network connect    my-network my-nginx
docker network disconnect my-network my-nginx

# 네트워크 상세 정보 (연결된 컨테이너, IP 등)
docker network inspect my-network

# 미사용 네트워크 삭제
docker network prune
```

> **실무 팁:** 기본 `bridge` 네트워크는 컨테이너 이름으로 DNS 해석이 되지 않습니다. 반드시 **사용자 정의 네트워크**를 생성하여 사용하십시오.

---

## 8. Docker Compose

여러 컨테이너를 하나의 YAML 파일로 정의하고 함께 관리하는 도구입니다. 단일 서버 기준의 멀티 컨테이너 구성에 사용합니다.

### 8.1 docker-compose.yml 기본 구조

```yaml
# docker-compose.yml

services:
  app:                              # 서비스 이름 (컨테이너 이름의 기반)
    build: .                        # 현재 디렉토리의 Dockerfile로 빌드
    container_name: fastapi-app
    ports:
      - "8000:8000"                 # 호스트:컨테이너 포트
    environment:
      - DATABASE_URL=mysql+pymysql://appuser:secret@db:3306/mydb
      - APP_ENV=development
    env_file:
      - .env                        # .env 파일에서 환경변수 로드
    volumes:
      - .:/app                      # 바인드 마운트 (개발 시 코드 동기화)
    depends_on:
      db:
        condition: service_healthy  # db가 healthy 상태일 때만 시작
    networks:
      - app-network
    restart: unless-stopped

  db:
    image: mysql:8.0                # 이미지 직접 사용 (빌드 없이)
    container_name: mysql-db
    environment:
      MYSQL_ROOT_PASSWORD: rootsecret
      MYSQL_DATABASE: mydb
      MYSQL_USER: appuser
      MYSQL_PASSWORD: secret
    volumes:
      - mysql_data:/var/lib/mysql   # Named Volume으로 데이터 영구 저장
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - app-network
    restart: unless-stopped

  nginx:
    image: nginx:1.25
    container_name: nginx-proxy
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      - app
    networks:
      - app-network
    restart: unless-stopped

volumes:
  mysql_data:                       # Named Volume 선언

networks:
  app-network:                      # 사용자 정의 네트워크 선언
    driver: bridge
```

### 8.2 Docker Compose 명령어

```bash
# 전체 서비스 빌드 및 백그라운드 실행
docker compose up -d

# 이미지 새로 빌드 후 실행 (코드 변경 시)
docker compose up -d --build

# 특정 서비스만 실행
docker compose up -d app

# 전체 서비스 중지 (컨테이너 삭제, 볼륨·네트워크 유지)
docker compose down

# 볼륨까지 삭제 (DB 데이터 초기화 시 - 주의)
docker compose down -v

# 실행 중인 서비스 목록 확인
docker compose ps

# 특정 서비스 로그 확인
docker compose logs app
docker compose logs -f app           # 실시간

# 특정 서비스 내부 명령어 실행
docker compose exec app bash
docker compose exec db mysql -u root -p

# 서비스 재시작
docker compose restart app

# 실행 중인 서비스 스케일 조정
docker compose up -d --scale app=3  # app 컨테이너 3개 실행
```

---

## 9. 실무 설정 예시 모음

### 9.1 FastAPI 프로덕션용 Dockerfile (멀티 스테이지 빌드)

```dockerfile
# Dockerfile

# ── 1단계: 의존성 빌드 스테이지 ──────────────────────────
FROM python:3.11-slim AS builder

WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir --prefix=/install -r requirements.txt


# ── 2단계: 최종 실행 스테이지 ────────────────────────────
FROM python:3.11-slim AS runner

WORKDIR /app

# 빌드 스테이지에서 설치한 패키지만 복사 (빌드 도구 제외)
COPY --from=builder /install /usr/local
COPY . .

# 보안: root가 아닌 별도 사용자로 실행
RUN adduser --disabled-password --gecos "" appuser
USER appuser

EXPOSE 8000
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000", "--workers", "4"]
```

### 9.2 개발 vs 프로덕션 Compose 분리

```bash
# 파일 구조
docker-compose.yml           # 공통 기본 설정
docker-compose.dev.yml       # 개발 환경 오버라이드
docker-compose.prod.yml      # 프로덕션 환경 오버라이드
```

```yaml
# docker-compose.dev.yml (개발 전용 오버라이드)
services:
  app:
    volumes:
      - .:/app                     # 소스코드 바인드 마운트 (핫 리로드)
    command: uvicorn main:app --host 0.0.0.0 --port 8000 --reload
    environment:
      - APP_ENV=development
```

```bash
# 개발 환경 실행
docker compose -f docker-compose.yml -f docker-compose.dev.yml up -d

# 프로덕션 환경 실행
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d
```

### 9.3 컨테이너 헬스체크

```dockerfile
# Dockerfile에 직접 정의
HEALTHCHECK --interval=30s --timeout=5s --retries=3 \
  CMD curl -f http://localhost:8000/health || exit 1
```

---

## 빠른 참조 (Quick Reference)

### 자주 쓰는 명령어 요약

```bash
# 이미지
docker pull [이미지]:[태그]
docker build -t [이름]:[태그] .
docker images
docker rmi [이미지]

# 컨테이너
docker run -d --name [이름] -p [호스트]:[컨테이너] [이미지]
docker ps / docker ps -a
docker logs -f [컨테이너]
docker exec -it [컨테이너] bash
docker stop / start / restart / rm [컨테이너]
docker inspect [컨테이너]
docker stats

# Compose
docker compose up -d --build
docker compose down
docker compose logs -f [서비스]
docker compose exec [서비스] bash

# 정리
docker system prune
docker volume prune
docker image prune
```

### Dockerfile 핵심 명령어 요약

| 명령어 | 역할 |
|---|---|
| `FROM` | 베이스 이미지 지정 |
| `WORKDIR` | 작업 디렉토리 설정 |
| `COPY` | 호스트 → 컨테이너 파일 복사 |
| `RUN` | 빌드 시 실행할 셸 명령어 |
| `ENV` | 환경변수 설정 |
| `EXPOSE` | 사용 포트 문서화 |
| `CMD` | 컨테이너 시작 시 기본 명령어 |

---

> **실무 팁:**  
> 이미지 태그는 `latest` 대신 `nginx:1.25`처럼 **버전을 명시**하십시오. `latest`는 어느 시점에 어떤 버전인지 추적이 불가능하여 예기치 않은 장애의 원인이 됩니다.  
> 컨테이너에 직접 접속해 파일을 수정하지 마십시오. 컨테이너 재생성 시 변경 사항이 사라지므로, 모든 변경은 Dockerfile과 볼륨으로 관리해야 합니다.
<html>
<body>
<!--StartFragment--><html><head></head><body><h1>MySQL 기초: 백엔드 개발자 실무 가이드</h1>
<blockquote>
<p>본 문서는 백엔드 개발에 투입되는 신입 개발자를 위해 작성되었습니다.<br>
MySQL 고유의 실무 지식과 Naver Cloud Platform CloudDB for MySQL 운영을 중심으로 정리합니다.</p>
</blockquote>
<hr>
<h2>목차</h2>
<ol>
<li>MySQL 아키텍처 기초</li>
<li>접속 및 기본 명령어</li>
<li>사용자 및 권한 관리</li>
<li>스토리지 엔진: InnoDB</li>
<li>인덱스 실무</li>
<li>설정 파일 (my.cnf)</li>
<li>백업 및 복구</li>
<li>NCP CloudDB for MySQL</li>
<li>실무 설정 예시 모음</li>
</ol>
<hr>
<h2>1. MySQL 아키텍처 기초</h2>
<pre><code>클라이언트 (애플리케이션 / MySQL CLI)
        │  TCP 연결 (기본 포트: 3306)
        ▼
┌─────────────────────────────────┐
│         MySQL 서버               │
│  ┌───────────────────────────┐  │
│  │   커넥션 핸들러            │  │  ← 연결 수락, 인증, 스레드 할당
│  ├───────────────────────────┤  │
│  │   쿼리 파서 / 옵티마이저   │  │  ← SQL 해석, 실행 계획 수립
│  ├───────────────────────────┤  │
│  │   스토리지 엔진 (InnoDB)   │  │  ← 실제 데이터 읽기/쓰기
│  └───────────────────────────┘  │
└──────────────┬──────────────────┘
               │
        ┌──────▼──────┐
        │  디스크      │  ← .ibd 파일 (테이블 데이터 + 인덱스)
        └─────────────┘
</code></pre>
<p><strong>커넥션 풀(Connection Pool):</strong><br>
애플리케이션은 요청마다 DB 연결을 새로 맺지 않고, 미리 생성해둔 연결을 재사용합니다. 연결 생성 비용이 크기 때문에 실무에서 필수입니다.</p>
<pre><code class="language-python"># SQLAlchemy 커넥션 풀 설정 예시
engine = create_engine(
    DATABASE_URL,
    pool_size=10,        # 유지할 최소 연결 수
    max_overflow=20,     # pool_size 초과 시 추가 생성 가능한 최대 연결 수
    pool_timeout=30,     # 연결 대기 최대 시간(초)
    pool_recycle=1800,   # 30분마다 연결 재생성 (MySQL의 wait_timeout 대응)
)
</code></pre>
<hr>
<h2>2. 접속 및 기본 명령어</h2>
<h3>2.1 CLI 접속</h3>
<pre><code class="language-bash">
### 로컬 접속
mysql -u root -p

### 원격 서버 접속 (호스트, 포트 지정)
mysql -h 192.168.1.100 -P 3306 -u myuser -p

### 특정 DB 바로 접속
mysql -h 192.168.1.100 -u myuser -p mydb

### 접속과 동시에 SQL 실행 (스크립트 자동화에 사용)
mysql -u myuser -p mydb -e "SELECT COUNT(*) FROM users;"
</code></pre>
<h3>2.2 자주 쓰는 관리 명령어</h3>
<pre><code class="language-sql">-- 데이터베이스 목록 확인
SHOW DATABASES;

-- 데이터베이스 선택
USE mydb;

-- 현재 선택된 DB 확인
SELECT DATABASE();

-- 테이블 목록 확인
SHOW TABLES;

-- 테이블 구조 확인
DESC users;
SHOW CREATE TABLE users;    -- 생성 DDL 전체 확인 (인덱스 포함)

-- 현재 접속 중인 세션 목록 확인 (슬로우 쿼리 추적에 활용)
SHOW PROCESSLIST;

-- 특정 세션 강제 종료
KILL 1234;   -- PROCESSLIST의 Id 값

-- MySQL 서버 상태 변수 확인
SHOW STATUS LIKE 'Threads_connected';    -- 현재 연결 수
SHOW STATUS LIKE 'Slow_queries';         -- 슬로우 쿼리 발생 횟수
SHOW STATUS LIKE 'Innodb_buffer_pool%';  -- InnoDB 버퍼풀 상태

-- 시스템 변수 확인 및 변경
SHOW VARIABLES LIKE 'max_connections';
SET GLOBAL max_connections = 300;        -- 재시작 없이 즉시 적용 (재시작하면 원복)
</code></pre>
<hr>
<h2>3. 사용자 및 권한 관리</h2>
<p>프로덕션 환경에서 <code>root</code> 계정을 애플리케이션에 직접 사용하는 것은 보안상 위험합니다. 반드시 최소 권한 원칙을 적용한 별도 계정을 생성합니다.</p>
<pre><code class="language-sql">-- 사용자 생성 (특정 호스트에서만 접속 허용)
CREATE USER 'appuser'@'192.168.1.%' IDENTIFIED BY 'strong_password';
-- '%': 모든 호스트 허용 / '192.168.1.%': 해당 대역만 허용 / 'localhost': 로컬만

-- 권한 부여
GRANT SELECT, INSERT, UPDATE, DELETE ON mydb.* TO 'appuser'@'192.168.1.%';
-- 특정 테이블만 허용
GRANT SELECT ON mydb.users TO 'readonly_user'@'%';

-- 권한 적용 (변경 후 반드시 실행)
FLUSH PRIVILEGES;

-- 부여된 권한 확인
SHOW GRANTS FOR 'appuser'@'192.168.1.%';

-- 권한 회수
REVOKE DELETE ON mydb.* FROM 'appuser'@'192.168.1.%';

-- 사용자 삭제
DROP USER 'appuser'@'192.168.1.%';

-- 비밀번호 변경
ALTER USER 'appuser'@'%' IDENTIFIED BY 'new_password';
FLUSH PRIVILEGES;
</code></pre>
<hr>
<h2>4. 스토리지 엔진: InnoDB</h2>
<p>MySQL의 기본 스토리지 엔진입니다. <strong>트랜잭션, 외래 키, 행 단위 잠금</strong>을 지원합니다.</p>
<h3>4.1 InnoDB 잠금 (Lock)</h3>
<pre><code class="language-sql">-- 행 단위 쓰기 잠금 (다른 트랜잭션의 읽기/쓰기 모두 차단)
SELECT * FROM users WHERE id = 1 FOR UPDATE;

-- 행 단위 읽기 잠금 (다른 트랜잭션의 읽기는 허용, 쓰기는 차단)
SELECT * FROM users WHERE id = 1 LOCK IN SHARE MODE;

-- 트랜잭션 예시
START TRANSACTION;

UPDATE accounts SET balance = balance - 10000 WHERE id = 1;
UPDATE accounts SET balance = balance + 10000 WHERE id = 2;

COMMIT;   -- 성공 시 확정
-- ROLLBACK;  -- 실패 시 취소
</code></pre>
<h3>4.2 격리 수준 (Isolation Level)</h3>
<p>트랜잭션이 서로 간섭하는 정도를 결정합니다. MySQL InnoDB의 기본값은 <code>REPEATABLE READ</code>입니다.</p>

격리 수준 | Dirty Read | Non-Repeatable Read | Phantom Read
-- | -- | -- | --
READ UNCOMMITTED | 발생 | 발생 | 발생
READ COMMITTED | 없음 | 발생 | 발생
REPEATABLE READ (기본값) | 없음 | 없음 | 없음*
SERIALIZABLE | 없음 | 없음 | 없음


<h3>8.2 접속 구성</h3>
<p>CloudDB는 외부 인터넷에서 직접 접속이 불가능합니다. 반드시 <strong>같은 VPC 내 서버</strong>를 경유하거나, <strong>SSL VPN / SSH 터널링</strong>을 사용합니다.</p>
<pre><code class="language-bash"># 방법 1: 동일 VPC 내 서버에서 직접 접속
mysql -h [Private Domain] -u appuser -p mydb
# Private Domain 예시: db-xxxxx.mysql.ncloud.com

# 방법 2: 로컬 개발 환경에서 SSH 터널링으로 접속
# 1) bastion 서버(공인 IP 있는 서버)를 경유해 로컬 포트 포워딩
ssh -L 3307:[CloudDB Private Domain]:3306 user@[bastion 공인 IP] -N

# 2) 로컬에서 포워딩된 포트로 접속
mysql -h 127.0.0.1 -P 3307 -u appuser -p mydb
</code></pre>
<h3>8.3 파라미터 그룹 (my.cnf 대체)</h3>
<p>OS 파일 직접 수정 대신 콘솔의 <strong>파라미터 그룹</strong>에서 설정합니다.</p>
<pre><code>NCP 콘솔 → Cloud DB for MySQL → 파라미터 그룹
→ character_set_server      = utf8mb4
→ collation_server          = utf8mb4_unicode_ci
→ max_connections           = 300
→ wait_timeout              = 600
→ slow_query_log            = ON
→ long_query_time           = 2
→ innodb_buffer_pool_size   = (인스턴스 메모리에 따라 자동 조정)
</code></pre>
<blockquote>
<p><strong>주의:</strong> 파라미터 그룹 변경 후 DB 서버 재시작이 필요한 항목이 있습니다. <code>dynamic</code> 항목은 즉시 적용, <code>static</code> 항목은 재시작 후 적용됩니다.</p>
</blockquote>
<h3>8.4 백업 및 복구</h3>
<pre><code>자동 백업 설정:
  NCP 콘솔 → Cloud DB for MySQL → DB 서버 상세 → 백업 설정
  - 백업 여부: 사용
  - 백업 보관 일수: 최대 30일
  - 백업 시간: 트래픽이 적은 새벽 시간대 권장

복구:
  → 특정 시점으로 복구(Point-in-Time Recovery) 지원
  → 콘솔에서 복구 시점 지정 후 신규 DB 서버로 복구
  → 원본 서버에 덮어쓰기 불가 (신규 서버 생성 후 교체 방식)
</code></pre>
<h3>8.5 고가용성 (HA) 구성</h3>
<pre><code>High Availability 선택 시:
  Primary DB ──── 실시간 동기 복제 ────▶ Standby DB
                                          (자동 Failover)

- Primary 장애 발생 시 Standby가 자동으로 Primary로 승격
- 애플리케이션의 DB 접속 도메인은 동일 유지 (엔드포인트 변경 없음)
- 읽기 전용 복제본(Read Replica)을 추가하여 읽기 부하 분산 가능
</code></pre>
<hr>
<h2>9. 실무 설정 예시 모음</h2>
<h3>9.1 FastAPI + SQLAlchemy 연결 설정</h3>
<pre><code class="language-python">
# database.py
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker, declarative_base
import os

DATABASE_URL = os.getenv("DATABASE_URL")

# 예시: "mysql+pymysql://appuser:password@db-xxxxx.mysql.ncloud.com:3306/mydb?charset=utf8mb4"
# pip install pymysql

engine = create_engine(
    DATABASE_URL,
    pool_size=10,
    max_overflow=20,
    pool_recycle=1800,   # CloudDB의 wait_timeout보다 짧게 설정
    pool_pre_ping=True,  # 연결 유효성 사전 확인 (끊긴 연결 자동 재연결)
    echo=False,          # True로 변경 시 실행 SQL 로그 출력 (개발 시 활용)
)

SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)
Base = declarative_base()
</code></pre>
<h3>9.2 ORM 모델 정의</h3>
<pre><code class="language-python"># models.py
from sqlalchemy import Column, Integer, String, DateTime, ForeignKey, Index
from sqlalchemy.orm import relationship
from sqlalchemy.sql import func
from database import Base

class User(Base):
    __tablename__ = "users"

    id         = Column(Integer, primary_key=True, autoincrement=True)
    email      = Column(String(255), nullable=False, unique=True)
    name       = Column(String(100), nullable=False)
    created_at = Column(DateTime, server_default=func.now(), nullable=False)
    updated_at = Column(DateTime, server_default=func.now(), onupdate=func.now())

    posts = relationship("Post", back_populates="author")

    # 복합 인덱스 정의
    __table_args__ = (
        Index("idx_users_email", "email"),
    )

class Post(Base):
    __tablename__ = "posts"

    id         = Column(Integer, primary_key=True, autoincrement=True)
    user_id    = Column(Integer, ForeignKey("users.id"), nullable=False)
    title      = Column(String(200), nullable=False)
    created_at = Column(DateTime, server_default=func.now(), nullable=False)

    author = relationship("User", back_populates="posts")

    __table_args__ = (
        Index("idx_posts_user_created", "user_id", "created_at"),
    )
</code></pre>
<h3>9.3 슬로우 쿼리 확인 및 대응</h3>
<pre><code class="language-sql">-- 실행 중인 슬로우 쿼리 즉시 확인
SHOW PROCESSLIST;
-- Time 컬럼이 큰 쿼리를 찾아 EXPLAIN으로 분석

-- 슬로우 쿼리 로그 직접 조회 (CloudDB는 콘솔 로그 뷰어 사용)
SELECT * FROM mysql.slow_log ORDER BY start_time DESC LIMIT 20;
-- (slow_log 테이블 저장 방식 설정 시)
</code></pre>
<hr>
<h2>빠른 참조 (Quick Reference)</h2>
<h3>자주 쓰는 관리 명령어</h3>
<pre><code class="language-sql">SHOW DATABASES;                          -- DB 목록
SHOW TABLES;                             -- 테이블 목록
DESC 테이블명;                            -- 테이블 구조
SHOW INDEX FROM 테이블명;                -- 인덱스 목록
SHOW PROCESSLIST;                        -- 현재 세션 목록
EXPLAIN SELECT ...;                      -- 실행 계획 확인
SHOW STATUS LIKE 'Threads_connected';    -- 현재 연결 수
SHOW VARIABLES LIKE 'max_connections';   -- 시스템 변수 확인
</code></pre>
<h3>접속 URL 포맷</h3>
<pre><code>mysql+pymysql://[유저]:[비밀번호]@[호스트]:[포트]/[DB명]?charset=utf8mb4
</code></pre>
<h3>인덱스 체크리스트</h3>
<ul>
<li><code>EXPLAIN</code> 결과 <code>type=ALL</code> 이면 인덱스 누락 의심</li>
<li>WHERE, JOIN ON, ORDER BY 절 컬럼에 인덱스 적용 검토</li>
<li>복합 인덱스는 선택도 높은 컬럼을 앞에 배치</li>
</ul>
<hr>
<blockquote>
<p><strong>실무 팁:</strong><br>
스키마 변경은 <code>Base.metadata.create_all()</code> 대신 <strong>Alembic</strong>으로 관리하십시오. CloudDB 환경에서도 마이그레이션 스크립트로 안전하게 DDL을 적용할 수 있습니다.<br>
CloudDB의 슬로우 쿼리 로그는 NCP 콘솔 → Cloud DB → DB Server → Log 탭에서 직접 확인할 수 있습니다.</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html># MySQL 기초: 백엔드 개발자 실무 가이드

> 본 문서는 백엔드 개발에 투입되는 신입 개발자를 위해 작성되었습니다.  
> MySQL 고유의 실무 지식과 Naver Cloud Platform CloudDB for MySQL 운영을 중심으로 정리합니다.

---

## 목차

1. [[MySQL 아키텍처 기초](https://claude.ai/chat/cf18ba64-dafd-4820-a30b-8f12cfedf03f#1-mysql-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%EA%B8%B0%EC%B4%88)](#1-mysql-아키텍처-기초)
2. [[접속 및 기본 명령어](https://claude.ai/chat/cf18ba64-dafd-4820-a30b-8f12cfedf03f#2-%EC%A0%91%EC%86%8D-%EB%B0%8F-%EA%B8%B0%EB%B3%B8-%EB%AA%85%EB%A0%B9%EC%96%B4)](#2-접속-및-기본-명령어)
3. [[사용자 및 권한 관리](https://claude.ai/chat/cf18ba64-dafd-4820-a30b-8f12cfedf03f#3-%EC%82%AC%EC%9A%A9%EC%9E%90-%EB%B0%8F-%EA%B6%8C%ED%95%9C-%EA%B4%80%EB%A6%AC)](#3-사용자-및-권한-관리)
4. [[스토리지 엔진: InnoDB](https://claude.ai/chat/cf18ba64-dafd-4820-a30b-8f12cfedf03f#4-%EC%8A%A4%ED%86%A0%EB%A6%AC%EC%A7%80-%EC%97%94%EC%A7%84-innodb)](#4-스토리지-엔진-innodb)
5. [[인덱스 실무](https://claude.ai/chat/cf18ba64-dafd-4820-a30b-8f12cfedf03f#5-%EC%9D%B8%EB%8D%B1%EC%8A%A4-%EC%8B%A4%EB%AC%B4)](#5-인덱스-실무)
6. [[설정 파일 (my.cnf)](https://claude.ai/chat/cf18ba64-dafd-4820-a30b-8f12cfedf03f#6-%EC%84%A4%EC%A0%95-%ED%8C%8C%EC%9D%BC-mycnf)](#6-설정-파일-mycnf)
7. [[백업 및 복구](https://claude.ai/chat/cf18ba64-dafd-4820-a30b-8f12cfedf03f#7-%EB%B0%B1%EC%97%85-%EB%B0%8F-%EB%B3%B5%EA%B5%AC)](#7-백업-및-복구)
8. [[NCP CloudDB for MySQL](https://claude.ai/chat/cf18ba64-dafd-4820-a30b-8f12cfedf03f#8-ncp-clouddb-for-mysql)](#8-ncp-clouddb-for-mysql)
9. [[실무 설정 예시 모음](https://claude.ai/chat/cf18ba64-dafd-4820-a30b-8f12cfedf03f#9-%EC%8B%A4%EB%AC%B4-%EC%84%A4%EC%A0%95-%EC%98%88%EC%8B%9C-%EB%AA%A8%EC%9D%8C)](#9-실무-설정-예시-모음)

---

## 1. MySQL 아키텍처 기초

```
클라이언트 (애플리케이션 / MySQL CLI)
        │  TCP 연결 (기본 포트: 3306)
        ▼
┌─────────────────────────────────┐
│         MySQL 서버               │
│  ┌───────────────────────────┐  │
│  │   커넥션 핸들러            │  │  ← 연결 수락, 인증, 스레드 할당
│  ├───────────────────────────┤  │
│  │   쿼리 파서 / 옵티마이저   │  │  ← SQL 해석, 실행 계획 수립
│  ├───────────────────────────┤  │
│  │   스토리지 엔진 (InnoDB)   │  │  ← 실제 데이터 읽기/쓰기
│  └───────────────────────────┘  │
└──────────────┬──────────────────┘
               │
        ┌──────▼──────┐
        │  디스크      │  ← .ibd 파일 (테이블 데이터 + 인덱스)
        └─────────────┘
```

**커넥션 풀(Connection Pool):**  
애플리케이션은 요청마다 DB 연결을 새로 맺지 않고, 미리 생성해둔 연결을 재사용합니다. 연결 생성 비용이 크기 때문에 실무에서 필수입니다.

```python
# SQLAlchemy 커넥션 풀 설정 예시
engine = create_engine(
    DATABASE_URL,
    pool_size=10,        # 유지할 최소 연결 수
    max_overflow=20,     # pool_size 초과 시 추가 생성 가능한 최대 연결 수
    pool_timeout=30,     # 연결 대기 최대 시간(초)
    pool_recycle=1800,   # 30분마다 연결 재생성 (MySQL의 wait_timeout 대응)
)
```

---

## 2. 접속 및 기본 명령어

### 2.1 CLI 접속

```bash
# 로컬 접속
mysql -u root -p

# 원격 서버 접속 (호스트, 포트 지정)
mysql -h 192.168.1.100 -P 3306 -u myuser -p

# 특정 DB 바로 접속
mysql -h 192.168.1.100 -u myuser -p mydb

# 접속과 동시에 SQL 실행 (스크립트 자동화에 사용)
mysql -u myuser -p mydb -e "SELECT COUNT(*) FROM users;"
```

### 2.2 자주 쓰는 관리 명령어

```sql
-- 데이터베이스 목록 확인
SHOW DATABASES;

-- 데이터베이스 선택
USE mydb;

-- 현재 선택된 DB 확인
SELECT DATABASE();

-- 테이블 목록 확인
SHOW TABLES;

-- 테이블 구조 확인
DESC users;
SHOW CREATE TABLE users;    -- 생성 DDL 전체 확인 (인덱스 포함)

-- 현재 접속 중인 세션 목록 확인 (슬로우 쿼리 추적에 활용)
SHOW PROCESSLIST;

-- 특정 세션 강제 종료
KILL 1234;   -- PROCESSLIST의 Id 값

-- MySQL 서버 상태 변수 확인
SHOW STATUS LIKE 'Threads_connected';    -- 현재 연결 수
SHOW STATUS LIKE 'Slow_queries';         -- 슬로우 쿼리 발생 횟수
SHOW STATUS LIKE 'Innodb_buffer_pool%';  -- InnoDB 버퍼풀 상태

-- 시스템 변수 확인 및 변경
SHOW VARIABLES LIKE 'max_connections';
SET GLOBAL max_connections = 300;        -- 재시작 없이 즉시 적용 (재시작하면 원복)
```

---

## 3. 사용자 및 권한 관리

프로덕션 환경에서 `root` 계정을 애플리케이션에 직접 사용하는 것은 보안상 위험합니다. 반드시 최소 권한 원칙을 적용한 별도 계정을 생성합니다.

```sql
-- 사용자 생성 (특정 호스트에서만 접속 허용)
CREATE USER 'appuser'@'192.168.1.%' IDENTIFIED BY 'strong_password';
-- '%': 모든 호스트 허용 / '192.168.1.%': 해당 대역만 허용 / 'localhost': 로컬만

-- 권한 부여
GRANT SELECT, INSERT, UPDATE, DELETE ON mydb.* TO 'appuser'@'192.168.1.%';
-- 특정 테이블만 허용
GRANT SELECT ON mydb.users TO 'readonly_user'@'%';

-- 권한 적용 (변경 후 반드시 실행)
FLUSH PRIVILEGES;

-- 부여된 권한 확인
SHOW GRANTS FOR 'appuser'@'192.168.1.%';

-- 권한 회수
REVOKE DELETE ON mydb.* FROM 'appuser'@'192.168.1.%';

-- 사용자 삭제
DROP USER 'appuser'@'192.168.1.%';

-- 비밀번호 변경
ALTER USER 'appuser'@'%' IDENTIFIED BY 'new_password';
FLUSH PRIVILEGES;
```

---

## 4. 스토리지 엔진: InnoDB

MySQL의 기본 스토리지 엔진입니다. **트랜잭션, 외래 키, 행 단위 잠금**을 지원합니다.

### 4.1 InnoDB 잠금 (Lock)

```sql
-- 행 단위 쓰기 잠금 (다른 트랜잭션의 읽기/쓰기 모두 차단)
SELECT * FROM users WHERE id = 1 FOR UPDATE;

-- 행 단위 읽기 잠금 (다른 트랜잭션의 읽기는 허용, 쓰기는 차단)
SELECT * FROM users WHERE id = 1 LOCK IN SHARE MODE;

-- 트랜잭션 예시
START TRANSACTION;

UPDATE accounts SET balance = balance - 10000 WHERE id = 1;
UPDATE accounts SET balance = balance + 10000 WHERE id = 2;

COMMIT;   -- 성공 시 확정
-- ROLLBACK;  -- 실패 시 취소
```

### 4.2 격리 수준 (Isolation Level)

트랜잭션이 서로 간섭하는 정도를 결정합니다. MySQL InnoDB의 기본값은 `REPEATABLE READ`입니다.

| 격리 수준 | Dirty Read | Non-Repeatable Read | Phantom Read |
|---|---|---|---|
| READ UNCOMMITTED | 발생 | 발생 | 발생 |
| READ COMMITTED | 없음 | 발생 | 발생 |
| **REPEATABLE READ** (기본값) | 없음 | 없음 | 없음* |
| SERIALIZABLE | 없음 | 없음 | 없음 |

```sql
-- 현재 격리 수준 확인
SHOW VARIABLES LIKE 'transaction_isolation';

-- 세션 격리 수준 변경
SET SESSION TRANSACTION ISOLATION LEVEL READ COMMITTED;
```

---

## 5. 인덱스 실무

### 5.1 인덱스 생성 및 확인

```sql
-- 단일 컬럼 인덱스
CREATE INDEX idx_users_email ON users (email);

-- 복합 인덱스 (컬럼 순서가 중요)
CREATE INDEX idx_posts_user_created ON posts (user_id, created_at);

-- 유니크 인덱스 (중복 값 허용 안 함)
CREATE UNIQUE INDEX uq_users_email ON users (email);

-- 테이블 인덱스 목록 확인
SHOW INDEX FROM users;

-- 인덱스 삭제
DROP INDEX idx_users_email ON users;
```

### 5.2 실행 계획 (EXPLAIN)

쿼리가 인덱스를 제대로 타는지 반드시 확인합니다.

```sql
EXPLAIN SELECT * FROM users WHERE email = 'hong@example.com';
```

```
+----+-------------+-------+------+------------------+------------------+---------+-------+------+-------+
| id | select_type | table | type | possible_keys    | key              | key_len | ref   | rows | Extra |
+----+-------------+-------+------+------------------+------------------+---------+-------+------+-------+
|  1 | SIMPLE      | users | ref  | idx_users_email  | idx_users_email  | 202     | const |    1 |       |
+----+-------------+-------+------+------------------+------------------+---------+-------+------+-------+
```

**핵심 컬럼 해설:**

| 컬럼 | 확인 포인트 |
|---|---|
| `type` | `ALL`(풀스캔 ❌) → `ref`, `range`, `const`(인덱스 사용 ✅) |
| `key` | 실제 사용된 인덱스명. `NULL`이면 인덱스 미사용 |
| `rows` | 검색 예상 행 수. 숫자가 클수록 비효율적 |
| `Extra` | `Using filesort`, `Using temporary` 등장 시 최적화 필요 |

### 5.3 인덱스가 동작하지 않는 패턴

```sql
-- ❌ 인덱스 컬럼에 함수 적용 시 인덱스 무효화
SELECT * FROM users WHERE YEAR(created_at) = 2024;
-- ✅ 범위 조건으로 변경
SELECT * FROM users WHERE created_at BETWEEN '2024-01-01' AND '2024-12-31';

-- ❌ LIKE 앞에 와일드카드 사용 시 인덱스 무효화
SELECT * FROM users WHERE name LIKE '%길동';
-- ✅ 뒤에만 와일드카드 사용 시 인덱스 사용 가능
SELECT * FROM users WHERE name LIKE '홍%';

-- ❌ 복합 인덱스 (user_id, created_at)에서 두 번째 컬럼만 사용
SELECT * FROM posts WHERE created_at > '2024-01-01';
-- ✅ 첫 번째 컬럼부터 순서대로 사용
SELECT * FROM posts WHERE user_id = 1 AND created_at > '2024-01-01';
```

---

## 6. 설정 파일 (my.cnf)

```ini
# /etc/mysql/my.cnf 또는 /etc/my.cnf

[mysqld]

# ── 기본 설정 ──────────────────────────────────────────
port            = 3306
character-set-server  = utf8mb4      # 이모지 포함 전체 유니코드 지원
collation-server      = utf8mb4_unicode_ci

# ── 연결 설정 ──────────────────────────────────────────
max_connections       = 300          # 최대 동시 연결 수 (기본 151)
wait_timeout          = 600          # 유휴 연결 자동 끊기 시간 (초)
interactive_timeout   = 600

# ── InnoDB 설정 ────────────────────────────────────────
innodb_buffer_pool_size = 1G         # 데이터/인덱스 캐시 (RAM의 50~70% 권장)
innodb_log_file_size    = 256M       # 트랜잭션 로그 크기

# ── 슬로우 쿼리 로그 ────────────────────────────────────
slow_query_log          = 1
slow_query_log_file     = /var/log/mysql/slow.log
long_query_time         = 2          # 2초 이상 걸리는 쿼리 기록

# ── 바이너리 로그 (복제, 백업용) ─────────────────────────
log_bin                 = /var/log/mysql/mysql-bin
binlog_expire_logs_seconds = 604800  # 7일 후 자동 삭제
```

```bash
# 설정 변경 후 MySQL 재시작
sudo systemctl restart mysql

# 설정 파일 적용 우선순위 확인
mysql --help | grep "Default options"
```

---

## 7. 백업 및 복구

### 7.1 mysqldump (논리적 백업)

```bash
# 특정 DB 전체 백업
mysqldump -u root -p mydb > backup_mydb_$(date +%Y%m%d).sql

# 특정 테이블만 백업
mysqldump -u root -p mydb users posts > backup_tables.sql

# 압축하여 백업 (대용량 DB)
mysqldump -u root -p mydb | gzip > backup_mydb_$(date +%Y%m%d).sql.gz

# 복구
mysql -u root -p mydb < backup_mydb_20240101.sql

# 압축 파일 복구
gunzip < backup_mydb_20240101.sql.gz | mysql -u root -p mydb
```

### 7.2 슬로우 쿼리 로그 분석

```bash
# mysqldumpslow: 슬로우 쿼리 통계 요약
mysqldumpslow -s t -t 10 /var/log/mysql/slow.log
# -s t : 총 실행 시간 기준 정렬
# -t 10: 상위 10개만 출력
```

---

## 8. NCP CloudDB for MySQL

Naver Cloud Platform의 **관리형 MySQL 서비스**입니다. 서버 OS 접근 없이 콘솔에서 DB를 운영합니다.

### 8.1 일반 MySQL 설치형과의 주요 차이점

| 항목 | 일반 MySQL | CloudDB for MySQL |
|---|---|---|
| **서버 접근** | SSH로 OS 직접 접근 가능 | OS 접근 불가, 콘솔/CLI만 사용 |
| **my.cnf 수정** | 파일 직접 편집 | 콘솔의 파라미터 그룹으로 관리 |
| **백업** | 직접 스크립트 구성 | 자동 백업 (보관 기간 설정 가능) |
| **고가용성(HA)** | 직접 구성 필요 | Stand Alone / High Availability 선택 |
| **모니터링** | 직접 구성 | Cloud Insight와 연동 자동 제공 |
| **버전 업그레이드** | 직접 수행 | 콘솔에서 관리 |

### 8.2 접속 구성

CloudDB는 외부 인터넷에서 직접 접속이 불가능합니다. 반드시 **같은 VPC 내 서버**를 경유하거나, **SSL VPN / SSH 터널링**을 사용합니다.

```bash
# 방법 1: 동일 VPC 내 서버에서 직접 접속
mysql -h [Private Domain] -u appuser -p mydb
# Private Domain 예시: db-xxxxx.mysql.ncloud.com

# 방법 2: 로컬 개발 환경에서 SSH 터널링으로 접속
# 1) bastion 서버(공인 IP 있는 서버)를 경유해 로컬 포트 포워딩
ssh -L 3307:[CloudDB Private Domain]:3306 user@[bastion 공인 IP] -N

# 2) 로컬에서 포워딩된 포트로 접속
mysql -h 127.0.0.1 -P 3307 -u appuser -p mydb
```

### 8.3 파라미터 그룹 (my.cnf 대체)

OS 파일 직접 수정 대신 콘솔의 **파라미터 그룹**에서 설정합니다.

```
NCP 콘솔 → Cloud DB for MySQL → 파라미터 그룹
→ character_set_server      = utf8mb4
→ collation_server          = utf8mb4_unicode_ci
→ max_connections           = 300
→ wait_timeout              = 600
→ slow_query_log            = ON
→ long_query_time           = 2
→ innodb_buffer_pool_size   = (인스턴스 메모리에 따라 자동 조정)
```

> **주의:** 파라미터 그룹 변경 후 DB 서버 재시작이 필요한 항목이 있습니다. `dynamic` 항목은 즉시 적용, `static` 항목은 재시작 후 적용됩니다.

### 8.4 백업 및 복구

```
자동 백업 설정:
  NCP 콘솔 → Cloud DB for MySQL → DB 서버 상세 → 백업 설정
  - 백업 여부: 사용
  - 백업 보관 일수: 최대 30일
  - 백업 시간: 트래픽이 적은 새벽 시간대 권장

복구:
  → 특정 시점으로 복구(Point-in-Time Recovery) 지원
  → 콘솔에서 복구 시점 지정 후 신규 DB 서버로 복구
  → 원본 서버에 덮어쓰기 불가 (신규 서버 생성 후 교체 방식)
```

### 8.5 고가용성 (HA) 구성

```
High Availability 선택 시:
  Primary DB ──── 실시간 동기 복제 ────▶ Standby DB
                                          (자동 Failover)

- Primary 장애 발생 시 Standby가 자동으로 Primary로 승격
- 애플리케이션의 DB 접속 도메인은 동일 유지 (엔드포인트 변경 없음)
- 읽기 전용 복제본(Read Replica)을 추가하여 읽기 부하 분산 가능
```

---

## 9. 실무 설정 예시 모음

### 9.1 FastAPI + SQLAlchemy 연결 설정

```python
# database.py
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker, declarative_base
import os

DATABASE_URL = os.getenv("DATABASE_URL")

## 예시: "mysql+pymysql://appuser:password@db-xxxxx.mysql.ncloud.com:3306/mydb?charset=utf8mb4"

## pip install pymysql (동기)

engine = create_engine(
    DATABASE_URL,
    pool_size=10,
    max_overflow=20,
    pool_recycle=1800,   # CloudDB의 wait_timeout보다 짧게 설정
    pool_pre_ping=True,  # 연결 유효성 사전 확인 (끊긴 연결 자동 재연결)
    echo=False,          # True로 변경 시 실행 SQL 로그 출력 (개발 시 활용)
)

SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)
Base = declarative_base()
```

### 9.2 ORM 모델 정의

```python
# models.py
from sqlalchemy import Column, Integer, String, DateTime, ForeignKey, Index
from sqlalchemy.orm import relationship
from sqlalchemy.sql import func
from database import Base

class User(Base):
    __tablename__ = "users"

    id         = Column(Integer, primary_key=True, autoincrement=True)
    email      = Column(String(255), nullable=False, unique=True)
    name       = Column(String(100), nullable=False)
    created_at = Column(DateTime, server_default=func.now(), nullable=False)
    updated_at = Column(DateTime, server_default=func.now(), onupdate=func.now())

    posts = relationship("Post", back_populates="author")

    # 복합 인덱스 정의
    __table_args__ = (
        Index("idx_users_email", "email"),
    )

class Post(Base):
    __tablename__ = "posts"

    id         = Column(Integer, primary_key=True, autoincrement=True)
    user_id    = Column(Integer, ForeignKey("users.id"), nullable=False)
    title      = Column(String(200), nullable=False)
    created_at = Column(DateTime, server_default=func.now(), nullable=False)

    author = relationship("User", back_populates="posts")

    __table_args__ = (
        Index("idx_posts_user_created", "user_id", "created_at"),
    )
```

### 9.3 슬로우 쿼리 확인 및 대응

```sql
-- 실행 중인 슬로우 쿼리 즉시 확인
SHOW PROCESSLIST;
-- Time 컬럼이 큰 쿼리를 찾아 EXPLAIN으로 분석

-- 슬로우 쿼리 로그 직접 조회 (CloudDB는 콘솔 로그 뷰어 사용)
SELECT * FROM mysql.slow_log ORDER BY start_time DESC LIMIT 20;
-- (slow_log 테이블 저장 방식 설정 시)
```

---

## 빠른 참조 (Quick Reference)

### 자주 쓰는 관리 명령어

```sql
SHOW DATABASES;                          -- DB 목록
SHOW TABLES;                             -- 테이블 목록
DESC 테이블명;                            -- 테이블 구조
SHOW INDEX FROM 테이블명;                -- 인덱스 목록
SHOW PROCESSLIST;                        -- 현재 세션 목록
EXPLAIN SELECT ...;                      -- 실행 계획 확인
SHOW STATUS LIKE 'Threads_connected';    -- 현재 연결 수
SHOW VARIABLES LIKE 'max_connections';   -- 시스템 변수 확인
```

### 접속 URL 포맷

```
mysql+pymysql://[유저]:[비밀번호]@[호스트]:[포트]/[DB명]?charset=utf8mb4
```

### 인덱스 체크리스트

- `EXPLAIN` 결과 `type=ALL` 이면 인덱스 누락 의심
- WHERE, JOIN ON, ORDER BY 절 컬럼에 인덱스 적용 검토
- 복합 인덱스는 선택도 높은 컬럼을 앞에 배치

---

> **실무 팁:**  
> 스키마 변경은 `Base.metadata.create_all()` 대신 **Alembic**으로 관리하십시오. CloudDB 환경에서도 마이그레이션 스크립트로 안전하게 DDL을 적용할 수 있습니다.  
> CloudDB의 슬로우 쿼리 로그는 NCP 콘솔 → Cloud DB → DB Server → Log 탭에서 직접 확인할 수 있습니다.
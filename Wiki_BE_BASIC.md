<html>
<body>
<!--StartFragment--><html><head></head><body><h1>백엔드 개발 기초: HTTP, DB, REST API</h1>
<blockquote>
<p>본 문서는 백엔드 개발에 처음 투입되는 신입 개발자를 대상으로 작성되었습니다.<br>
실무에 즉시 적용 가능한 핵심 개념 위주로 구성되어 있습니다.</p>
</blockquote>
<hr>
<h2>목차</h2>
<ol>
<li>HTTP 기초</li>
<li>데이터베이스 기초</li>
<li>REST API 기초</li>
<li><세 개념의 연결 구조</li>
</ol>
<hr>
<h2>1. HTTP 기초</h2>
<h3>1.1 HTTP란?</h3>
<p><strong>HTTP(HyperText Transfer Protocol)</strong> 는 클라이언트(브라우저, 앱 등)와 서버 간에 데이터를 주고받기 위한 통신 규약(프로토콜)입니다.</p>
<pre><code>클라이언트 ──── 요청(Request) ────▶ 서버
클라이언트 ◀─── 응답(Response) ──── 서버
</code></pre>
<p>HTTP는 <strong>비연결성(Stateless)</strong> 이 핵심 특징입니다. 요청과 응답이 끝나면 연결이 종료되며, 서버는 이전 요청을 기억하지 않습니다. 이 때문에 세션, 쿠키, 토큰 등의 기술이 필요합니다.</p>
<hr>
<h3>1.2 HTTP 요청(Request) 구조</h3>
<p>클라이언트가 서버에 보내는 요청은 아래 구조로 이루어져 있습니다.</p>
<pre><code>POST /api/users HTTP/1.1
Host: example.com
Content-Type: application/json
Authorization: Bearer eyJhbGci...

{
  "name": "홍길동",
  "email": "hong@example.com"
}
</code></pre>

구성 요소 | 설명 | 예시
-- | -- | --
메서드(Method) | 요청의 종류 | GET, POST, PUT, DELETE
URL | 요청 대상 경로 | /api/users
헤더(Header) | 요청 메타정보 | Content-Type, Authorization
바디(Body) | 전송할 데이터 | JSON, Form 데이터 등

## 1. HTTP 기초

### 1.1 HTTP란?

**HTTP(HyperText Transfer Protocol)** 는 클라이언트(브라우저, 앱 등)와 서버 간에 데이터를 주고받기 위한 통신 규약(프로토콜)입니다.

```
클라이언트 ──── 요청(Request) ────▶ 서버
클라이언트 ◀─── 응답(Response) ──── 서버
```

HTTP는 **비연결성(Stateless)** 이 핵심 특징입니다. 요청과 응답이 끝나면 연결이 종료되며, 서버는 이전 요청을 기억하지 않습니다. 이 때문에 세션, 쿠키, 토큰 등의 기술이 필요합니다.

---

### 1.2 HTTP 요청(Request) 구조

클라이언트가 서버에 보내는 요청은 아래 구조로 이루어져 있습니다.

```
POST /api/users HTTP/1.1
Host: example.com
Content-Type: application/json
Authorization: Bearer eyJhbGci...

{
  "name": "홍길동",
  "email": "hong@example.com"
}
```

| 구성 요소 | 설명 | 예시 |
|---|---|---|
| **메서드(Method)** | 요청의 종류 | `GET`, `POST`, `PUT`, `DELETE` |
| **URL** | 요청 대상 경로 | `/api/users` |
| **헤더(Header)** | 요청 메타정보 | `Content-Type`, `Authorization` |
| **바디(Body)** | 전송할 데이터 | JSON, Form 데이터 등 |

---

### 1.3 HTTP 메서드

| 메서드 | 의미 | 바디 포함 여부 | 예시 |
|---|---|---|---|
| `GET` | 데이터 조회 | ❌ | 게시글 목록 불러오기 |
| `POST` | 데이터 생성 | ✅ | 새 회원 가입 |
| `PUT` | 데이터 전체 수정 | ✅ | 회원 정보 전체 수정 |
| `PATCH` | 데이터 일부 수정 | ✅ | 비밀번호만 수정 |
| `DELETE` | 데이터 삭제 | ❌ | 게시글 삭제 |

> **실무 팁:** `GET` 요청에는 민감한 데이터를 URL에 포함시키지 마십시오. URL은 서버 로그에 기록됩니다.

---

### 1.4 HTTP 응답(Response) 구조

서버가 클라이언트에 돌려보내는 응답입니다.

```
HTTP/1.1 200 OK
Content-Type: application/json

{
  "id": 1,
  "name": "홍길동",
  "email": "hong@example.com"
}
```

---

### 1.5 HTTP 상태 코드

응답의 첫 줄에 포함되는 숫자로, 요청 처리 결과를 나타냅니다.

| 범위 | 의미 | 주요 코드 |
|---|---|---|
| **2xx** | 성공 | `200 OK`, `201 Created`, `204 No Content` |
| **3xx** | 리다이렉션 | `301 Moved Permanently`, `302 Found` |
| **4xx** | 클라이언트 오류 | `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found` |
| **5xx** | 서버 오류 | `500 Internal Server Error`, `503 Service Unavailable` |

**자주 마주치는 상태 코드 해설:**

- `400` : 요청 형식이 잘못됨 (필수 파라미터 누락 등)
- `401` : 인증되지 않은 사용자 (로그인 필요)
- `403` : 인증은 됐지만 권한 없음 (관리자 전용 기능 등)
- `404` : 요청한 리소스가 존재하지 않음
- `500` : 서버 내부 오류 (코드 버그, DB 연결 실패 등)

---

### 1.6 HTTPS

**HTTPS(HTTP Secure)** 는 HTTP에 **TLS(Transport Layer Security)** 암호화를 적용한 프로토콜입니다. 현재 모든 프로덕션 환경에서는 HTTPS 사용이 필수입니다. HTTP와 HTTPS의 기본 동작 방식은 동일하며, 전송 데이터의 암호화 여부에 차이가 있습니다.

---

## 2. 데이터베이스 기초

### 2.1 데이터베이스란?

**데이터베이스(Database, DB)** 는 데이터를 구조화하여 저장하고, 효율적으로 조회·수정·삭제할 수 있게 해주는 시스템입니다. 백엔드 서버는 비즈니스 로직을 처리하고, 영속적인 데이터 저장은 DB에 위임합니다.

---

### 2.2 관계형 DB(RDBMS) vs 비관계형 DB(NoSQL)

| 구분 | 관계형 DB (RDBMS) | 비관계형 DB (NoSQL) |
|---|---|---|
| **저장 형태** | 행(Row)과 열(Column)로 구성된 테이블 | 문서(JSON), 키-값, 그래프 등 |
| **스키마** | 고정된 스키마 필수 | 유연한 스키마 |
| **쿼리 언어** | SQL | DB마다 상이 |
| **대표 제품** | MySQL, PostgreSQL, Oracle | MongoDB, Redis, DynamoDB |
| **주요 용도** | 정형화된 비즈니스 데이터 | 캐시, 로그, 비정형 데이터 |

> **신입 기준 권장:** RDBMS(특히 MySQL, PostgreSQL)를 먼저 학습하십시오. 대부분의 서비스 핵심 데이터는 RDBMS에 저장됩니다.

---

### 2.3 SQL 핵심 문법

SQL(Structured Query Language)은 관계형 DB를 다루는 표준 언어입니다.

#### 테이블 예시

**users 테이블**

| id | name | email | created_at |
|---|---|---|---|
| 1 | 홍길동 | hong@example.com | 2024-01-01 |
| 2 | 김철수 | kim@example.com | 2024-01-02 |

#### 데이터 조회 (SELECT)

```sql
-- 전체 조회
SELECT * FROM users;

-- 특정 컬럼만 조회
SELECT id, name FROM users;

-- 조건부 조회
SELECT * FROM users WHERE id = 1;

-- 정렬
SELECT * FROM users ORDER BY created_at DESC;

-- 페이지네이션 (10개씩, 2페이지)
SELECT * FROM users LIMIT 10 OFFSET 10;
```

#### 데이터 삽입 (INSERT)

```sql
INSERT INTO users (name, email, created_at)
VALUES ('박영희', 'park@example.com', NOW());
```

#### 데이터 수정 (UPDATE)

```sql
-- 반드시 WHERE 조건을 명시하십시오
UPDATE users
SET email = 'new@example.com'
WHERE id = 1;
```

> ⚠️ **주의:** `WHERE` 없이 `UPDATE`를 실행하면 테이블의 모든 행이 수정됩니다.

#### 데이터 삭제 (DELETE)

```sql
-- 반드시 WHERE 조건을 명시하십시오
DELETE FROM users WHERE id = 1;
```

> ⚠️ **주의:** `WHERE` 없이 `DELETE`를 실행하면 테이블의 모든 데이터가 삭제됩니다.

---

### 2.4 테이블 관계와 JOIN

실무에서 데이터는 여러 테이블에 나뉘어 저장되며, `JOIN`으로 연결하여 조회합니다.

**posts 테이블** (user_id가 users.id를 참조하는 외래 키)

| id | user_id | title |
|---|---|---|
| 1 | 1 | 첫 번째 게시글 |
| 2 | 1 | 두 번째 게시글 |

```sql
-- 게시글과 작성자 정보를 함께 조회
SELECT posts.id, posts.title, users.name AS author
FROM posts
INNER JOIN users ON posts.user_id = users.id;
```

| JOIN 종류 | 설명 |
|---|---|
| `INNER JOIN` | 양쪽 테이블에 모두 존재하는 행만 반환 |
| `LEFT JOIN` | 왼쪽 테이블 전체 + 오른쪽 일치하는 행 (없으면 NULL) |
| `RIGHT JOIN` | 오른쪽 테이블 전체 + 왼쪽 일치하는 행 (없으면 NULL) |

---

### 2.5 인덱스(Index)

인덱스는 특정 컬럼의 검색 속도를 향상시키기 위한 자료구조입니다. 테이블 행 수가 증가할수록 인덱스 유무에 따른 성능 차이가 커집니다.

```sql
-- 이메일로 자주 검색한다면 인덱스 생성
CREATE INDEX idx_users_email ON users (email);
```

**인덱스 주의사항:**
- 조회 성능은 향상되지만, 삽입/수정/삭제 성능은 소폭 저하됩니다.
- 카디널리티(값의 다양성)가 높은 컬럼에 효과적입니다. (예: `email`, `phone`)
- 카디널리티가 낮은 컬럼에는 효과가 미미합니다. (예: `gender`, `status`)

---

### 2.6 트랜잭션(Transaction)

여러 SQL 작업을 하나의 논리적 단위로 묶어, 모두 성공하거나 모두 실패하게 보장하는 메커니즘입니다.

```sql
-- 계좌 이체 예시
BEGIN;

UPDATE accounts SET balance = balance - 10000 WHERE id = 1;
UPDATE accounts SET balance = balance + 10000 WHERE id = 2;

COMMIT;   -- 모두 성공 시 확정
-- ROLLBACK;  -- 실패 시 전체 취소
```

트랜잭션의 4가지 핵심 속성을 **ACID** 라고 합니다.

| 속성 | 설명 |
|---|---|
| **Atomicity (원자성)** | 모두 성공하거나 모두 실패해야 함 |
| **Consistency (일관성)** | 트랜잭션 전후로 DB 무결성이 유지되어야 함 |
| **Isolation (격리성)** | 동시 실행 트랜잭션이 서로 영향을 주지 않아야 함 |
| **Durability (지속성)** | 완료된 트랜잭션 결과는 영구적으로 반영되어야 함 |

---

## 3. REST API 기초

### 3.1 API와 REST란?

**API(Application Programming Interface)** 는 시스템 간 상호작용을 위한 인터페이스입니다. 백엔드에서 API는 클라이언트가 서버의 기능을 사용할 수 있도록 노출한 엔드포인트(endpoint)의 집합을 의미합니다.

**REST(Representational State Transfer)** 는 HTTP를 기반으로 API를 설계하는 아키텍처 스타일입니다. REST 원칙을 따르는 API를 **RESTful API** 라고 합니다.

---

### 3.2 REST의 핵심 원칙

| 원칙 | 설명 |
|---|---|
| **자원(Resource) 중심** | URL은 동사가 아닌 명사(자원)로 표현합니다 |
| **HTTP 메서드 활용** | 자원에 대한 행위는 HTTP 메서드로 구분합니다 |
| **무상태(Stateless)** | 각 요청은 독립적이며, 서버는 상태를 저장하지 않습니다 |
| **계층 구조(Layered)** | 클라이언트는 서버 내부 구조를 알 필요가 없습니다 |

---

### 3.3 URL 설계 규칙

#### ✅ 올바른 설계

```
GET    /users           # 유저 목록 조회
GET    /users/1         # id=1인 유저 조회
POST   /users           # 유저 생성
PUT    /users/1         # id=1인 유저 전체 수정
PATCH  /users/1         # id=1인 유저 일부 수정
DELETE /users/1         # id=1인 유저 삭제

GET    /users/1/posts   # id=1인 유저의 게시글 목록
GET    /users/1/posts/5 # id=1인 유저의 게시글 중 id=5인 것
```

#### ❌ 잘못된 설계

```
GET  /getUsers          # URL에 동사 사용 금지
POST /createUser        # 행위는 HTTP 메서드로 표현
GET  /user/delete?id=1  # DELETE 메서드를 사용해야 함
GET  /Users             # URL은 소문자 사용
```

---

### 3.4 요청과 응답 형식 (JSON)

현대 REST API는 대부분 **JSON(JavaScript Object Notation)** 형식으로 데이터를 교환합니다.

**요청 예시 (POST /users)**

```http
POST /users HTTP/1.1
Content-Type: application/json

{
  "name": "홍길동",
  "email": "hong@example.com",
  "password": "securepassword123"
}
```

**응답 예시 (성공: 201 Created)**

```http
HTTP/1.1 201 Created
Content-Type: application/json

{
  "id": 42,
  "name": "홍길동",
  "email": "hong@example.com",
  "created_at": "2024-01-15T09:30:00Z"
}
```

**응답 예시 (실패: 400 Bad Request)**

```http
HTTP/1.1 400 Bad Request
Content-Type: application/json

{
  "error": "VALIDATION_ERROR",
  "message": "email 필드는 필수입니다.",
  "field": "email"
}
```

---

### 3.5 쿼리 파라미터와 경로 파라미터

#### 경로 파라미터 (Path Parameter)

특정 자원을 식별할 때 사용합니다.

```
GET /users/1        → id가 1인 유저
GET /posts/42       → id가 42인 게시글
```

#### 쿼리 파라미터 (Query Parameter)

조회 조건, 필터링, 정렬, 페이지네이션 등에 사용합니다.

```
GET /users?page=2&limit=20
GET /posts?category=tech&sort=latest
GET /products?min_price=1000&max_price=5000
```

---

### 3.6 인증(Authentication)과 인가(Authorization)

| 구분 | 의미 | 예시 |
|---|---|---|
| **인증 (Authentication)** | "누구인가"를 확인하는 과정 | 로그인, 토큰 검증 |
| **인가 (Authorization)** | "무엇을 할 수 있는가"를 확인하는 과정 | 관리자 전용 기능 접근 허가 |

실무에서 가장 널리 사용되는 방식은 **JWT(JSON Web Token)** 기반 인증입니다.

```
1. 클라이언트가 로그인 (POST /auth/login)
2. 서버가 JWT 토큰 발급 및 반환
3. 이후 요청마다 헤더에 토큰 포함
   Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
4. 서버가 토큰 검증 후 요청 처리
```

---

### 3.7 REST API 응답 설계 가이드

일관성 있는 응답 구조를 설계하는 것이 중요합니다. 팀 내 컨벤션에 따라 다를 수 있으나, 대표적인 패턴은 다음과 같습니다.

**성공 응답 패턴**

```json
{
  "success": true,
  "data": {
    "id": 1,
    "name": "홍길동"
  }
}
```

**목록 응답 패턴 (페이지네이션 포함)**

```json
{
  "success": true,
  "data": [
    { "id": 1, "name": "홍길동" },
    { "id": 2, "name": "김철수" }
  ],
  "pagination": {
    "total": 100,
    "page": 1,
    "limit": 20,
    "total_pages": 5
  }
}
```

**에러 응답 패턴**

```json
{
  "success": false,
  "error": {
    "code": "NOT_FOUND",
    "message": "해당 유저를 찾을 수 없습니다."
  }
}
```

---

## 4. 세 개념의 연결 구조

세 가지 개념이 실제 요청 흐름에서 어떻게 연결되는지 확인합니다.

```
[클라이언트]
     │
     │  HTTP 요청 (GET /users/1)
     ▼
[백엔드 서버]
     │  ① HTTP 요청 수신
     │  ② URL 파싱 → REST 라우팅
     │  ③ 인증/인가 검사
     │  ④ 비즈니스 로직 처리
     │  ⑤ SQL 쿼리 실행
     ▼
[데이터베이스]
     │  SELECT * FROM users WHERE id = 1;
     │
     ▼
[백엔드 서버]
     │  ⑥ 결과 수신 및 가공
     │  ⑦ JSON 응답 생성
     ▼
[클라이언트]
     HTTP 응답 (200 OK, JSON 바디)
```

**실제 코드 예시 (Node.js / Express)**

```javascript
// GET /users/:id 엔드포인트
app.get('/users/:id', async (req, res) => {
  const { id } = req.params;  // 경로 파라미터 추출

  try {
    // DB 조회
    const user = await db.query(
      'SELECT id, name, email FROM users WHERE id = $1',
      [id]
    );

    if (!user.rows.length) {
      return res.status(404).json({   // 404 Not Found
        success: false,
        error: { code: 'NOT_FOUND', message: '유저를 찾을 수 없습니다.' }
      });
    }

    res.status(200).json({            // 200 OK
      success: true,
      data: user.rows[0]
    });

  } catch (err) {
    res.status(500).json({            // 500 Internal Server Error
      success: false,
      error: { code: 'SERVER_ERROR', message: '서버 오류가 발생했습니다.' }
    });
  }
});
```

---

## 빠른 참조 (Quick Reference)

### HTTP 상태 코드

| 코드 | 의미 | 사용 상황 |
|---|---|---|
| `200` | OK | 조회 성공 |
| `201` | Created | 생성 성공 |
| `204` | No Content | 삭제 성공 (바디 없음) |
| `400` | Bad Request | 요청 형식 오류 |
| `401` | Unauthorized | 인증 필요 |
| `403` | Forbidden | 권한 없음 |
| `404` | Not Found | 자원 없음 |
| `500` | Internal Server Error | 서버 오류 |

### REST URL 설계 요약

| 메서드 | URL | 동작 |
|---|---|---|
| `GET` | `/resources` | 목록 조회 |
| `GET` | `/resources/:id` | 단건 조회 |
| `POST` | `/resources` | 생성 |
| `PUT` | `/resources/:id` | 전체 수정 |
| `PATCH` | `/resources/:id` | 부분 수정 |
| `DELETE` | `/resources/:id` | 삭제 |

### SQL CRUD 요약

| 동작 | SQL |
|---|---|
| 조회 | `SELECT * FROM table WHERE 조건;` |
| 삽입 | `INSERT INTO table (컬럼) VALUES (값);` |
| 수정 | `UPDATE table SET 컬럼=값 WHERE 조건;` |
| 삭제 | `DELETE FROM table WHERE 조건;` |

---

> 본 문서에서 다룬 내용은 백엔드 개발의 출발점입니다.  
> 실무 투입 후에는 각 항목을 더 깊이 있게 학습하고, 팀의 코드베이스와 컨벤션을 우선적으로 파악하시기 바랍니다.
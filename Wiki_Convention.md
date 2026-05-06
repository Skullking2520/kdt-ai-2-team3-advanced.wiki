## 🎨 코딩 컨벤션 (Python/uv)

### 🖥️ Python / uv


| 항목 | 규칙 | 비고 |
| :--- | :--- | :--- |
| **언어** | Python 3.12+ | uv 환경 최적화 |
| **패키지 관리** | `uv` | `pyproject.toml` 중심 관리 |
| **네이밍** | `snake_case` (함수/변수), `PascalCase` (클래스) | PEP 8 준수 |
| **상수** | `UPPER_SNAKE_CASE` | (예: `DEFAULT_TIMEOUT`) |
| **소스 파일** | `snake_case.py` | (예: `auth_handler.py`, `main.py`) |
| **문서 파일** | `kebab-case` | (예: `system-arch.md`) |
| **주석** | Docstring (`""" ... """`) 사용 | 함수/클래스 하단 위치 |
| **DB 키워드** | 소문자, 복수형 사용 | (예: `products`, `accounts`) |
| **패키지/폴더** | `snake_case` | (예: `database_utils/`) |

### 📛 네이밍 상세


| 항목 | 규칙 | 예시 |
| :--- | :--- | :--- |
| **함수/변수** | `snake_case` | `fetch_data_by_id()` |
| **클래스** | `PascalCase` | `DataValidator()` |
| **DB 컬럼** | `snake_case` | `updated_at`, `is_active` |
| **단어 축약** | 앞 단어 축약 가능, 뒤는 완전한 단어 유지 | `resv_count` (Reservation Count) |
| **축약 예외** | 의미가 모호하거나 표준 약어 없으면 금지 | `user_info` ✅, `usr_inf` ❌ |
| **비동기 함수** | 동사 앞에 `async` 명시 | `async def call_api():` |

### 🧪 테스트


| 항목 | 규칙 | 예시 |
| :--- | :--- | :--- |
| **테스트 폴더** | `tests/` | 루트 디렉토리 |
| **테스트 파일** | `test_*.py` | `test_services.py` |
| **실행 도구** | `uv run pytest` | 최신 의존성 환경 유지 |

특정 파일만 실행: uv run pytest tests/test_auth.py

특정 키워드로 실행: uv run pytest -k "login" (이름에 login이 포함된 테스트만 실행)

패키지 경로 인식: 
만약 src/ 폴더 구조를 사용 중이라면 pyproject.toml에 pythonpath = ["src"]를 추가해야 테스트 코드에서 본문을 정상적으로 import 할 수 있습니다.

### 🛠️ uv 및 Lint/Formatter 설정

- **Linter/Formatter**: `ruff` 사용 (uv와 연동하여 최단 시간 처리)
- **명령어**:
  - 코드 검사: `uv run ruff check .`
  - 자동 교정: `uv run ruff format .`
- **의존성 추가**: `uv add [package_name]`

참고로 js/ts 컨벤션은 다음 링크를 참고하세요. (https://github.com/boostcampwm2025/web25-ittda/wiki/%ED%8C%80-%EC%BB%A8%EB%B2%A4%EC%85%98)

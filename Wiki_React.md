# React 핵심 개념 온보딩 가이드

> 대상 독자: React를 처음 접하는 신입 프론트엔드 개발자  
> 전제 조건: HTML / CSS / JS 기초 및 프로젝트 구조 이해 완료

---

## 목차

1. React란 무엇인가?
2. JSX
3. 컴포넌트 (Component)
4. Props
5. State와 useState
6. 이벤트 처리
7. 조건부 렌더링
8. 리스트 렌더링
9. useEffect
10. 컴포넌트 분리 및 파일 구조
11. 실전 체크리스트

---

## 1. React란 무엇인가?

**React**는 Meta(구 Facebook)가 개발한 **UI 구축을 위한 JavaScript 라이브러리**입니다.

### 왜 React를 사용하는가?

순수 JS로 UI를 개발하면, 데이터가 바뀔 때마다 개발자가 직접 DOM을 찾아 수동으로 업데이트해야 합니다.

```js
// 순수 JS 방식: 직접 DOM을 조작해야 함
const count = 1;
document.getElementById('count').textContent = count;
```

React는 **데이터(State)가 바뀌면 화면을 자동으로 다시 그려줍니다.**  
개발자는 "어떻게 업데이트할지"가 아니라 **"어떤 상태일 때 어떻게 보일지"** 만 선언하면 됩니다.
데이터(State) 변경 → React가 감지 → 필요한 부분만 자동으로 화면 업데이트

### React의 핵심 개념 3가지

| 개념 | 한 줄 설명 |
|---|---|
| **컴포넌트** | UI를 독립적인 조각으로 분리한 단위 |
| **Props** | 부모 컴포넌트가 자식에게 전달하는 데이터 |
| **State** | 컴포넌트 내부에서 관리하는 동적 데이터 |

---

## 2. JSX

**JSX(JavaScript XML)**는 JS 파일 안에서 HTML처럼 UI를 작성할 수 있게 해주는 문법입니다.  
React 컴포넌트의 반환값은 대부분 JSX로 작성됩니다.

```jsx
// JSX 예시
function Hello() {
  const name = '홍길동';

  return (
    <div>
      <h1>안녕하세요, {name}님!</h1>
      <p>오늘도 좋은 하루 되세요.</p>
    </div>
  );
}
```

### JSX 작성 규칙

| 규칙 | 설명 | 예시 |
|---|---|---|
| 단일 루트 요소 | 반환값은 반드시 하나의 부모 요소로 감싸야 합니다 | `<div>...</div>` 또는 `<>...</>` |
| JS 표현식 삽입 | 중괄호 `{}` 안에 JS 값을 삽입할 수 있습니다 | `{name}`, `{1 + 1}` |
| `class` → `className` | HTML의 `class` 속성은 JSX에서 `className`으로 작성합니다 | `<div className="box">` |
| 자기 닫힘 태그 | 자식이 없는 태그는 반드시 `/>`로 닫아야 합니다 | `<img />`, `<input />` |
| `style`은 객체로 | 인라인 스타일은 문자열이 아닌 JS 객체로 전달합니다 | `style={{ color: 'red' }}` |

```jsx
// 올바른 JSX 작성 예시
function Example() {
  const isLoggedIn = true;

  return (
    // 루트 요소가 불필요한 경우 빈 태그(<Fragment>)로 감쌀 수 있습니다
    <>
      <img src="/logo.png" alt="로고" />
      <p className="description" style={{ fontSize: '16px' }}>
        {isLoggedIn ? '로그인됨' : '로그아웃됨'}
      </p>
    </>
  );
}
```

---

## 3. 컴포넌트 (Component)

컴포넌트는 **UI를 구성하는 독립적인 단위**입니다.  
React 앱은 수많은 컴포넌트를 조합하여 하나의 화면을 구성합니다.

```txt
App
├── Header
├── Main
│   ├── ProductList
│   │   ├── ProductCard
│   │   └── ProductCard
│   └── Sidebar
└── Footer
```

### 함수형 컴포넌트 (Function Component)

현재 React 개발의 **표준 방식**입니다. 반드시 이 방식을 사용하십시오.

```jsx
// 컴포넌트명은 반드시 대문자로 시작해야 합니다
function WelcomeMessage() {
  return (
    <div>
      <h2>환영합니다!</h2>
    </div>
  );
}

export default WelcomeMessage;
```

### 컴포넌트 조합

```jsx
import WelcomeMessage from './WelcomeMessage';

function App() {
  return (
    <div>
      <WelcomeMessage />
      <WelcomeMessage />
    </div>
  );
}
```

> 컴포넌트명이 소문자면 React는 이를 HTML 태그로 인식합니다.  
> **컴포넌트명은 반드시 대문자로 시작해야 합니다.**

---

## 4. Props

**Props(Properties)**는 **부모 컴포넌트가 자식 컴포넌트에게 데이터를 전달하는 수단**입니다.  
HTML의 속성(attribute)과 유사한 방식으로 전달합니다.

```jsx
// 부모 컴포넌트
function App() {
  return (
    <div>
      <UserCard name="홍길동" age={28} isAdmin={true} />
      <UserCard name="김철수" age={35} isAdmin={false} />
    </div>
  );
}
```

```jsx
// 자식 컴포넌트: props 객체로 데이터를 수신합니다
function UserCard(props) {
  return (
    <div>
      <p>이름: {props.name}</p>
      <p>나이: {props.age}</p>
      {props.isAdmin && <span>관리자</span>}
    </div>
  );
}
```

### 구조 분해 할당(Destructuring)을 활용한 간결한 작성법

```jsx
// 실무에서 더 자주 사용되는 방식입니다
function UserCard({ name, age, isAdmin }) {
  return (
    <div>
      <p>이름: {name}</p>
      <p>나이: {age}</p>
      {isAdmin && <span>관리자</span>}
    </div>
  );
}
```

### Props의 핵심 특성

- Props는 **읽기 전용(Read-only)**입니다. 자식 컴포넌트는 전달받은 props를 절대 직접 수정할 수 없습니다.
- 데이터는 항상 **부모 → 자식 방향**으로만 흐릅니다(단방향 데이터 흐름).

---

## 5. State와 useState

**State**는 **컴포넌트 내부에서 관리되는 동적 데이터**입니다.  
State가 변경되면 React는 해당 컴포넌트를 자동으로 다시 렌더링합니다.

### useState Hook

```jsx
import { useState } from 'react';

function Counter() {
  // [현재 값, 값을 변경하는 함수] = useState(초기값)
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>현재 카운트: {count}</p>
      <button onClick={() => setCount(count + 1)}>증가</button>
      <button onClick={() => setCount(count - 1)}>감소</button>
      <button onClick={() => setCount(0)}>초기화</button>
    </div>
  );
}
```

### State 사용 시 반드시 지켜야 할 규칙

**State는 반드시 setter 함수로만 변경해야 합니다.**

```jsx
// ❌ 잘못된 방법: 직접 수정 시 화면이 업데이트되지 않습니다
count = count + 1;

// ✅ 올바른 방법: setter 함수 사용
setCount(count + 1);
```

**객체 또는 배열 State는 새로운 객체/배열로 교체해야 합니다.**

```jsx
const [user, setUser] = useState({ name: '홍길동', age: 28 });

// ❌ 잘못된 방법: 기존 객체를 직접 수정
user.age = 29;
setUser(user);

// ✅ 올바른 방법: 스프레드 연산자로 새 객체 생성
setUser({ ...user, age: 29 });
```

```jsx
const [items, setItems] = useState(['사과', '바나나']);

// ✅ 배열에 항목 추가: 새 배열 생성
setItems([...items, '오렌지']);

// ✅ 배열에서 항목 제거: filter 사용
setItems(items.filter(item => item !== '바나나'));
```

### 입력 폼과 State 연동

```jsx
function LoginForm() {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');

  return (
    <div>
      <input
        type="email"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
        placeholder="이메일"
      />
      <input
        type="password"
        value={password}
        onChange={(e) => setPassword(e.target.value)}
        placeholder="비밀번호"
      />
      <p>입력된 이메일: {email}</p>
    </div>
  );
}
```

---

## 6. 이벤트 처리

React의 이벤트 속성은 HTML과 유사하지만, **camelCase로 작성**합니다.

| HTML | React JSX |
|---|---|
| `onclick` | `onClick` |
| `onchange` | `onChange` |
| `onsubmit` | `onSubmit` |
| `onkeydown` | `onKeyDown` |

```jsx
function EventExample() {
  // 이벤트 핸들러는 보통 handle + 이벤트명 형식으로 명명합니다
  const handleClick = () => {
    console.log('버튼이 클릭되었습니다.');
  };

  const handleChange = (e) => {
    // e.target.value: 입력 요소의 현재 값
    console.log('입력값:', e.target.value);
  };

  return (
    <div>
      <button onClick={handleClick}>클릭</button>
      <input onChange={handleChange} />
    </div>
  );
}
```

> 이벤트 핸들러를 JSX에 전달할 때는 **함수 자체**를 전달해야 합니다.  
> `onClick={handleClick}` ← 올바름  
> `onClick={handleClick()}` ← 잘못됨 (렌더링 즉시 실행됨)

---

## 7. 조건부 렌더링

조건에 따라 다른 UI를 표시하는 방법입니다.

### 삼항 연산자 (Ternary Operator)

```jsx
function StatusBadge({ isOnline }) {
  return (
    <span>
      {isOnline ? '온라인' : '오프라인'}
    </span>
  );
}
```

### 논리 AND 연산자 (`&&`)

조건이 참일 때만 렌더링하고, 거짓일 때는 아무것도 표시하지 않을 경우 사용합니다.

```jsx
function Notification({ hasNewMessage }) {
  return (
    <div>
      <h1>대시보드</h1>
      {hasNewMessage && <p>새 메시지가 있습니다.</p>}
    </div>
  );
}
```

### 조기 반환 (Early Return)

컴포넌트 로직이 복잡한 경우 조기 반환을 사용하면 가독성이 높아집니다.

```jsx
function UserProfile({ user }) {
  if (!user) {
    return <p>사용자 정보를 불러오는 중입니다...</p>;
  }

  return (
    <div>
      <h2>{user.name}</h2>
      <p>{user.email}</p>
    </div>
  );
}
```

---

## 8. 리스트 렌더링

배열 데이터를 화면에 반복 출력할 때는 `Array.map()`을 사용합니다.

```jsx
function ProductList() {
  const products = [
    { id: 1, name: '노트북', price: 1200000 },
    { id: 2, name: '마우스', price: 35000 },
    { id: 3, name: '키보드', price: 89000 },
  ];

  return (
    <ul>
      {products.map((product) => (
        // key prop은 반드시 필요합니다
        <li key={product.id}>
          {product.name} - {product.price.toLocaleString()}원
        </li>
      ))}
    </ul>
  );
}
```

### `key` prop의 중요성

리스트를 렌더링할 때 **각 항목에 반드시 고유한 `key` prop을 부여**해야 합니다.  
React는 `key`를 통해 어떤 항목이 변경·추가·삭제되었는지 효율적으로 판단합니다.

```jsx
// ❌ key 없음: React 경고 발생 및 성능 저하
{items.map((item) => <li>{item.name}</li>)}

// ❌ 배열 index를 key로 사용: 항목 순서 변경 시 버그 유발 가능
{items.map((item, index) => <li key={index}>{item.name}</li>)}

// ✅ 고유한 ID를 key로 사용
{items.map((item) => <li key={item.id}>{item.name}</li>)}
```

---

## 9. useEffect

**useEffect**는 컴포넌트가 렌더링된 이후 **부수 효과(Side Effect)**를 처리하는 Hook입니다.  
API 호출, 타이머 설정, 외부 데이터 구독 등에 사용합니다.

```jsx
import { useState, useEffect } from 'react';

useEffect(() => {
  // 실행할 코드
}, [의존성 배열]);
```

### 의존성 배열(Dependency Array)에 따른 실행 시점

| 의존성 배열 | 실행 시점 |
|---|---|
| 생략 | 모든 렌더링 후 실행 (거의 사용하지 않음) |
| `[]` (빈 배열) | 컴포넌트가 처음 화면에 나타날 때(마운트) **1회만** 실행 |
| `[value]` | 처음 + `value`가 변경될 때마다 실행 |

### API 호출 예시 (가장 일반적인 사용 패턴)

```jsx
import { useState, useEffect } from 'react';

function UserList() {
  const [users, setUsers] = useState([]);
  const [isLoading, setIsLoading] = useState(true);

  useEffect(() => {
    // 컴포넌트가 마운트될 때 API를 호출합니다
    fetch('https://jsonplaceholder.typicode.com/users')
      .then((response) => response.json())
      .then((data) => {
        setUsers(data);
        setIsLoading(false);
      });
  }, []); // 빈 배열: 마운트 시 1회만 실행

  if (isLoading) {
    return <p>로딩 중...</p>;
  }

  return (
    <ul>
      {users.map((user) => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

### 특정 값이 변경될 때 실행

```jsx
function SearchResult({ query }) {
  const [results, setResults] = useState([]);

  useEffect(() => {
    if (!query) return;

    fetch(`/api/search?q=${query}`)
      .then((res) => res.json())
      .then((data) => setResults(data));

  }, [query]); // query가 변경될 때마다 재실행

  return (
    <ul>
      {results.map((item) => (
        <li key={item.id}>{item.title}</li>
      ))}
    </ul>
  );
}
```

---

## 10. 컴포넌트 분리 및 파일 구조

컴포넌트는 **재사용 가능성**과 **역할의 단일성**을 기준으로 분리합니다.

### 파일 작성 규칙

- 파일 1개당 컴포넌트 1개를 원칙으로 합니다.
- 파일명은 컴포넌트명과 동일하게 작성합니다 (PascalCase).
- 확장자는 `.jsx`를 사용합니다.

```txt
src/
├── components/          # 여러 페이지에서 재사용되는 공통 컴포넌트
│   ├── Button.jsx
│   ├── Header.jsx
│   └── UserCard.jsx
├── pages/               # 라우트에 대응하는 페이지 컴포넌트
│   ├── Home.jsx
│   └── UserDetail.jsx
├── App.jsx
└── main.jsx
```

### import / export

```jsx
// Button.jsx: 컴포넌트를 내보냅니다
function Button({ label, onClick }) {
  return (
    <button onClick={onClick}>
      {label}
    </button>
  );
}

export default Button;
```

```jsx
// App.jsx: 컴포넌트를 가져옵니다
import Button from './components/Button';

function App() {
  return (
    <div>
      <Button label="확인" onClick={() => alert('확인!')} />
      <Button label="취소" onClick={() => alert('취소!')} />
    </div>
  );
}

export default App;
```

### 언제 컴포넌트를 분리해야 하는가?

아래 조건 중 하나라도 해당하면 분리를 고려하십시오.

- 동일한 UI가 **2곳 이상**에서 반복 사용되는 경우
- 하나의 컴포넌트 파일이 **지나치게 길어지는** 경우 (일반적으로 200줄 초과)
- 명확하게 **다른 역할**을 하는 UI 영역이 한 파일 안에 혼재하는 경우

---

## 11. 실전 체크리스트

React 코드를 작성하기 전 반드시 숙지해야 할 사항을 정리합니다.

### 컴포넌트

- [ ] 컴포넌트명이 **대문자**로 시작하는가?
- [ ] JSX 반환값이 **단일 루트 요소**로 감싸져 있는가?
- [ ] `class` 대신 **`className`** 을 사용하는가?
- [ ] 자기 닫힘 태그(`<img />`, `<input />`)를 올바르게 닫고 있는가?

### State

- [ ] State 변경 시 **setter 함수**를 사용하는가?
- [ ] 객체/배열 State 변경 시 **새로운 참조**를 생성하는가? (`...spread`)
- [ ] 화면에 반영되어야 하는 동적 데이터를 일반 변수가 아닌 **`useState`** 로 관리하는가?

### 리스트 렌더링

- [ ] `map()` 사용 시 각 항목에 **고유한 `key`** 를 부여하는가?
- [ ] `key`로 **배열 index 대신 고유 ID**를 사용하는가?

### useEffect

- [ ] API 호출 등 마운트 시 1회 실행 로직에 **빈 의존성 배열 `[]`** 을 전달하는가?
- [ ] 의존성 배열에 Effect 내부에서 사용하는 **모든 변수를 포함**하는가?

### 파일 구조

- [ ] 컴포넌트 파일명이 **PascalCase**인가? (예: `UserCard.jsx`)
- [ ] 재사용 컴포넌트는 `components/`, 페이지 컴포넌트는 `pages/` 에 위치하는가?

---

## 참고 자료

- [React 공식 문서 (한국어)](https://ko.react.dev)
- [React 공식 튜토리얼](https://ko.react.dev/learn/tutorial-tic-tac-toe)
- [useState 레퍼런스](https://ko.react.dev/reference/react/useState)
- [useEffect 레퍼런스](https://ko.react.dev/reference/react/useEffect)
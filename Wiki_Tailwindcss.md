# Tailwind CSS 핵심 개념 온보딩 가이드

> 대상 독자: CSS 및 React를 처음 접하는 신입 프론트엔드 개발자  
> 전제 조건: HTML / CSS 기초 및 React 컴포넌트 구조 이해 완료

---

## 목차

1. Tailwind CSS란 무엇인가?
2. 설치 및 설정
3. 유틸리티 클래스 개념
4. 레이아웃: Flexbox와 Grid
5. 간격: Spacing (margin / padding)
6. 크기: Width / Height
7. Typography (텍스트)
8. 색상 (Colors)
9. 테두리와 모서리 (Border / Rounded)
10. 그림자 (Shadow)]
11. 반응형 디자인 (Responsive)
12. 상태 변형: Hover / Focus
13. 조건부 클래스 적용 (React 실무 패턴)
14. 자주 쓰는 컴포넌트 패턴 예시
15. 실전 체크리스트

---

## 1. Tailwind CSS란 무엇인가?

**Tailwind CSS**는 미리 정의된 짧은 클래스명을 HTML/JSX에 직접 조합하여 스타일을 적용하는 **유틸리티 퍼스트(Utility-First) CSS 프레임워크**입니다.

### 기존 CSS 방식과의 비교

**기존 방식**: 클래스명을 정하고, 별도 CSS 파일에 스타일을 작성합니다.

```css
/* Button.css */
.button {
  background-color: #3b82f6;
  color: white;
  padding: 8px 16px;
  border-radius: 6px;
}
```

```jsx
<button className="button">확인</button>
```

**Tailwind 방식**: CSS 파일 없이, 클래스명 조합만으로 스타일을 완성합니다.

```jsx
<button className="bg-blue-500 text-white px-4 py-2 rounded-md">확인</button>
```

### Tailwind를 사용하는 이유

| 항목 | 설명 |
|---|---|
| **빠른 개발 속도** | CSS 파일을 별도로 작성하지 않아도 됩니다 |
| **네이밍 고민 불필요** | 클래스명을 직접 지을 필요가 없습니다 |
| **일관된 디자인 시스템** | 미리 정의된 값(간격, 색상, 폰트 등)을 사용하여 일관성이 유지됩니다 |
| **불필요한 CSS 제거** | 빌드 시 실제로 사용된 클래스만 포함되어 파일 크기가 작습니다 |

---

## 2. 설치 및 설정

### Vite + React 프로젝트 기준

```bash
# Tailwind CSS 및 관련 패키지 설치
pnpm add -D tailwindcss @tailwindcss/vite
```

### `vite.config.js` 설정

```js
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import tailwindcss from '@tailwindcss/vite'

export default defineConfig({
  plugins: [
    react(),
    tailwindcss(),
  ],
})
```

### `src/index.css` 설정

기존 내용을 모두 지우고 아래 한 줄만 작성합니다.

```css
@import "tailwindcss";
```

### `src/main.jsx`에서 CSS 파일 import 확인

```jsx
import './index.css'
```

설치 완료 후 개발 서버를 재시작하십시오.

```bash
pnpm dev
```

---

## 3. 유틸리티 클래스 개념

Tailwind의 모든 클래스는 **하나의 CSS 속성 하나의 값**에 대응합니다.

```
클래스명 구조:  [속성 약어]-[값]

예시:
  text-lg       →  font-size: 1.125rem
  font-bold     →  font-weight: 700
  bg-red-500    →  background-color: #ef4444
  p-4           →  padding: 1rem
  mt-2          →  margin-top: 0.5rem
  rounded-lg    →  border-radius: 0.5rem
```

여러 클래스를 **공백으로 나열**하여 조합합니다.

```jsx
<div className="flex items-center justify-between bg-white p-4 rounded-xl shadow-md">
  <p className="text-lg font-semibold text-gray-800">제목</p>
  <button className="bg-blue-500 text-white px-3 py-1 rounded-md text-sm">
    버튼
  </button>
</div>
```

> **VS Code 사용자**: `Tailwind CSS IntelliSense` 확장 프로그램을 설치하면  
> 클래스 자동완성 및 실제 CSS 값 미리보기를 사용할 수 있습니다. **필수 설치를 권장합니다.**

---

## 4. 레이아웃: Flexbox와 Grid

### Flexbox

```jsx
{/* flex: display: flex */}
<div className="flex">
  <div>항목 1</div>
  <div>항목 2</div>
  <div>항목 3</div>
</div>
```

| 클래스 | CSS | 설명 |
|---|---|---|
| `flex` | `display: flex` | Flex 컨테이너 활성화 |
| `flex-col` | `flex-direction: column` | 세로 방향 정렬 |
| `items-center` | `align-items: center` | 교차 축 중앙 정렬 |
| `items-start` | `align-items: flex-start` | 교차 축 시작 정렬 |
| `justify-center` | `justify-content: center` | 주 축 중앙 정렬 |
| `justify-between` | `justify-content: space-between` | 양 끝 정렬 |
| `justify-end` | `justify-content: flex-end` | 주 축 끝 정렬 |
| `gap-4` | `gap: 1rem` | 항목 간 간격 |
| `flex-1` | `flex: 1 1 0%` | 남은 공간 채우기 |
| `flex-wrap` | `flex-wrap: wrap` | 줄 바꿈 허용 |

```jsx
{/* 자주 쓰는 패턴: 수평 중앙 정렬 */}
<div className="flex items-center justify-center gap-4">
  <span>왼쪽</span>
  <span>오른쪽</span>
</div>

{/* 자주 쓰는 패턴: 헤더 레이아웃 */}
<header className="flex items-center justify-between px-6 py-4">
  <h1>로고</h1>
  <nav>메뉴</nav>
</header>
```

### Grid

```jsx
{/* 3열 그리드 */}
<div className="grid grid-cols-3 gap-4">
  <div>카드 1</div>
  <div>카드 2</div>
  <div>카드 3</div>
</div>
```

| 클래스 | 설명 |
|---|---|
| `grid` | Grid 컨테이너 활성화 |
| `grid-cols-2` | 2열 그리드 |
| `grid-cols-3` | 3열 그리드 |
| `grid-cols-4` | 4열 그리드 |
| `col-span-2` | 2열 차지 |
| `gap-4` | 행·열 간격 |
| `gap-x-4` | 열 간격만 |
| `gap-y-2` | 행 간격만 |

---

## 5. 간격: Spacing (margin / padding)

Tailwind의 간격 단위는 **숫자 × 0.25rem** 입니다.

| 숫자 | 실제 크기 |
|---|---|
| `1` | 0.25rem (4px) |
| `2` | 0.5rem (8px) |
| `4` | 1rem (16px) |
| `6` | 1.5rem (24px) |
| `8` | 2rem (32px) |

### Padding

```
p-4        →  padding 전체
px-4       →  padding 좌우 (left + right)
py-4       →  padding 상하 (top + bottom)
pt-4       →  padding-top
pr-4       →  padding-right
pb-4       →  padding-bottom
pl-4       →  padding-left
```

### Margin

```
m-4        →  margin 전체
mx-4       →  margin 좌우
my-4       →  margin 상하
mt-4       →  margin-top
mr-4       →  margin-right
mb-4       →  margin-bottom
ml-4       →  margin-left
mx-auto    →  margin 좌우 auto (수평 중앙 정렬)
```

```jsx
{/* 실사용 예시 */}
<section className="px-6 py-12">
  <h2 className="mb-4 text-2xl font-bold">섹션 제목</h2>
  <p className="mb-8 text-gray-600">설명 텍스트</p>
  <button className="px-6 py-3 bg-blue-500 text-white rounded-lg">
    시작하기
  </button>
</section>
```

---

## 6. 크기: Width / Height

### Width

| 클래스 | 값 |
|---|---|
| `w-4` | 1rem |
| `w-full` | 100% |
| `w-1/2` | 50% |
| `w-1/3` | 33.333% |
| `w-screen` | 100vw |
| `w-auto` | auto |
| `max-w-md` | max-width: 28rem |
| `max-w-xl` | max-width: 36rem |
| `max-w-screen-lg` | max-width: 1024px |

### Height

| 클래스 | 값 |
|---|---|
| `h-4` | 1rem |
| `h-full` | 100% |
| `h-screen` | 100vh |
| `h-auto` | auto |
| `min-h-screen` | min-height: 100vh |

```jsx
{/* 전체 화면 높이, 중앙 정렬 레이아웃 */}
<div className="min-h-screen flex items-center justify-center">
  <div className="w-full max-w-md p-8 bg-white rounded-xl shadow-lg">
    콘텐츠
  </div>
</div>
```

---

## 7. Typography (텍스트)

### 폰트 크기

| 클래스 | 크기 |
|---|---|
| `text-xs` | 0.75rem |
| `text-sm` | 0.875rem |
| `text-base` | 1rem (기본값) |
| `text-lg` | 1.125rem |
| `text-xl` | 1.25rem |
| `text-2xl` | 1.5rem |
| `text-3xl` | 1.875rem |
| `text-4xl` | 2.25rem |

### 폰트 굵기

| 클래스 | 굵기 |
|---|---|
| `font-normal` | 400 |
| `font-medium` | 500 |
| `font-semibold` | 600 |
| `font-bold` | 700 |

### 텍스트 정렬 / 기타

```
text-left       →  왼쪽 정렬
text-center     →  중앙 정렬
text-right      →  오른쪽 정렬
leading-tight   →  line-height: 1.25
leading-normal  →  line-height: 1.5
leading-loose   →  line-height: 2
tracking-wide   →  letter-spacing: 넓게
truncate        →  텍스트 말줄임 (...)
```

```jsx
<h1 className="text-3xl font-bold text-gray-900 text-center">
  페이지 제목
</h1>
<p className="text-sm text-gray-500 leading-relaxed mt-2">
  보조 설명 텍스트입니다.
</p>
```

---

## 8. 색상 (Colors)

Tailwind의 색상 체계는 **색상명 + 단계(숫자)** 로 구성됩니다.  
숫자가 낮을수록 밝고, 높을수록 어둡습니다. (50 ~ 950)

### 주요 색상명

`slate` `gray` `zinc` `red` `orange` `amber` `yellow` `green` `teal` `blue` `indigo` `violet` `purple` `pink`

### 색상 적용 속성

```
text-{색상}-{단계}          →  글자색
bg-{색상}-{단계}            →  배경색
border-{색상}-{단계}        →  테두리색
placeholder-{색상}-{단계}   →  placeholder 색
```

```jsx
{/* 색상 조합 예시 */}
<div className="bg-blue-50 border border-blue-200 rounded-lg p-4">
  <p className="text-blue-800 font-medium">안내 메시지</p>
  <p className="text-blue-600 text-sm mt-1">자세한 설명이 이 곳에 표시됩니다.</p>
</div>

<div className="bg-red-50 border border-red-200 rounded-lg p-4">
  <p className="text-red-800 font-medium">오류 메시지</p>
</div>
```

### 자주 사용되는 기본 색상 조합

| 용도 | 추천 조합 |
|---|---|
| 기본 텍스트 | `text-gray-900` |
| 보조 텍스트 | `text-gray-500` |
| 배경 | `bg-white`, `bg-gray-50` |
| 주요 버튼 | `bg-blue-500 text-white` |
| 위험/삭제 버튼 | `bg-red-500 text-white` |
| 비활성 버튼 | `bg-gray-200 text-gray-500` |

---

## 9. 테두리와 모서리 (Border / Rounded)

### 테두리

```
border          →  border: 1px solid
border-2        →  border: 2px solid
border-t        →  border-top만 적용
border-b        →  border-bottom만 적용
border-gray-200 →  테두리 색상 지정
```

### 모서리 둥글기

| 클래스 | 크기 |
|---|---|
| `rounded-sm` | 2px |
| `rounded` | 4px |
| `rounded-md` | 6px |
| `rounded-lg` | 8px |
| `rounded-xl` | 12px |
| `rounded-2xl` | 16px |
| `rounded-full` | 9999px (원형) |

```jsx
{/* 카드 컴포넌트 */}
<div className="border border-gray-200 rounded-xl p-6 bg-white">
  카드 내용
</div>

{/* 아바타 이미지 원형 처리 */}
<img className="w-10 h-10 rounded-full object-cover" src="/avatar.jpg" alt="프로필" />
```

---

## 10. 그림자 (Shadow)

| 클래스 | 설명 |
|---|---|
| `shadow-sm` | 매우 작은 그림자 |
| `shadow` | 기본 그림자 |
| `shadow-md` | 중간 그림자 |
| `shadow-lg` | 큰 그림자 |
| `shadow-xl` | 매우 큰 그림자 |
| `shadow-none` | 그림자 제거 |

```jsx
<div className="bg-white rounded-xl shadow-md p-6">
  그림자가 적용된 카드
</div>
```

---

## 11. 반응형 디자인 (Responsive)

Tailwind는 **모바일 우선(Mobile First)** 방식입니다.  
접두사 없이 작성한 클래스는 **모든 화면 크기에 적용**되며,  
접두사를 붙이면 **해당 크기 이상에서만 적용**됩니다.

### 브레이크포인트 접두사

| 접두사 | 최소 너비 | 대상 기기 |
|---|---|---|
| (없음) | 0px | 모든 기기 (모바일 기본) |
| `sm:` | 640px | 소형 태블릿 이상 |
| `md:` | 768px | 태블릿 이상 |
| `lg:` | 1024px | 데스크톱 이상 |
| `xl:` | 1280px | 대형 데스크톱 이상 |

```jsx
{/* 모바일: 1열, 태블릿: 2열, 데스크톱: 3열 */}
<div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
  <div>카드 1</div>
  <div>카드 2</div>
  <div>카드 3</div>
</div>

{/* 모바일: 세로, 데스크톱: 가로 */}
<div className="flex flex-col md:flex-row gap-4">
  <aside className="w-full md:w-64">사이드바</aside>
  <main className="flex-1">메인 콘텐츠</main>
</div>
```

---

## 12. 상태 변형: Hover / Focus

클래스 앞에 `hover:` 또는 `focus:` 접두사를 붙여 상태별 스타일을 지정합니다.

```jsx
{/* 버튼 hover 효과 */}
<button className="bg-blue-500 hover:bg-blue-600 text-white px-4 py-2 rounded-md transition-colors">
  버튼
</button>

{/* 입력창 focus 효과 */}
<input
  className="border border-gray-300 focus:border-blue-500 focus:outline-none rounded-md px-3 py-2"
  type="text"
/>

{/* hover 시 텍스트 색상 변경 */}
<a className="text-gray-600 hover:text-blue-500 transition-colors" href="#">
  링크
</a>
```

### 트랜지션 (부드러운 전환)

```
transition          →  기본 트랜지션 (color, background 등)
transition-colors   →  색상 관련 트랜지션
transition-all      →  모든 속성 트랜지션
duration-150        →  150ms
duration-300        →  300ms
ease-in-out         →  가속·감속 곡선
```

---

## 13. 조건부 클래스 적용 (React 실무 패턴)

React에서 State나 Props에 따라 클래스를 동적으로 적용하는 방법입니다.

### 삼항 연산자 사용

```jsx
function Button({ variant = 'primary' }) {
  return (
    <button
      className={`px-4 py-2 rounded-md font-medium ${
        variant === 'primary'
          ? 'bg-blue-500 text-white'
          : 'bg-gray-100 text-gray-700'
      }`}
    >
      버튼
    </button>
  );
}
```

### clsx 라이브러리 사용 (권장)

클래스가 많아지면 삼항 연산자만으로는 가독성이 떨어집니다.  
`clsx` 라이브러리를 사용하면 조건부 클래스를 깔끔하게 작성할 수 있습니다.

```bash
pnpm add clsx
```

```jsx
import clsx from 'clsx';

function Button({ variant = 'primary', disabled = false, children }) {
  return (
    <button
      disabled={disabled}
      className={clsx(
        // 항상 적용되는 클래스
        'px-4 py-2 rounded-md font-medium transition-colors',
        // variant에 따른 조건부 클래스
        {
          'bg-blue-500 hover:bg-blue-600 text-white': variant === 'primary',
          'bg-gray-100 hover:bg-gray-200 text-gray-700': variant === 'secondary',
          'bg-red-500 hover:bg-red-600 text-white': variant === 'danger',
        },
        // disabled 상태
        {
          'opacity-50 cursor-not-allowed': disabled,
        }
      )}
    >
      {children}
    </button>
  );
}
```

---

## 14. 자주 쓰는 컴포넌트 패턴 예시

### 카드 (Card)

```jsx
function Card({ title, description }) {
  return (
    <div className="bg-white border border-gray-200 rounded-xl shadow-sm p-6 hover:shadow-md transition-shadow">
      <h3 className="text-lg font-semibold text-gray-900 mb-2">{title}</h3>
      <p className="text-sm text-gray-500 leading-relaxed">{description}</p>
    </div>
  );
}
```

### 입력 폼 (Input)

```jsx
function Input({ label, placeholder, type = 'text' }) {
  return (
    <div className="flex flex-col gap-1">
      <label className="text-sm font-medium text-gray-700">{label}</label>
      <input
        type={type}
        placeholder={placeholder}
        className="border border-gray-300 rounded-md px-3 py-2 text-sm focus:outline-none focus:border-blue-500 focus:ring-1 focus:ring-blue-500 transition"
      />
    </div>
  );
}
```

### 뱃지 (Badge)

```jsx
function Badge({ label, color = 'blue' }) {
  const colorMap = {
    blue: 'bg-blue-100 text-blue-700',
    green: 'bg-green-100 text-green-700',
    red: 'bg-red-100 text-red-700',
    gray: 'bg-gray-100 text-gray-600',
  };

  return (
    <span className={`inline-block px-2 py-0.5 rounded-full text-xs font-medium ${colorMap[color]}`}>
      {label}
    </span>
  );
}
```

### 페이지 레이아웃 기본 구조

```jsx
function Layout({ children }) {
  return (
    <div className="min-h-screen bg-gray-50">
      <header className="bg-white border-b border-gray-200 px-6 py-4 flex items-center justify-between">
        <h1 className="text-xl font-bold text-gray-900">서비스명</h1>
        <nav className="flex items-center gap-4 text-sm text-gray-600">
          <a href="#" className="hover:text-gray-900 transition-colors">메뉴 1</a>
          <a href="#" className="hover:text-gray-900 transition-colors">메뉴 2</a>
        </nav>
      </header>

      <main className="max-w-screen-lg mx-auto px-6 py-10">
        {children}
      </main>

      <footer className="border-t border-gray-200 text-center py-6 text-sm text-gray-400">
        © 2025 서비스명
      </footer>
    </div>
  );
}
```

---

## 15. 실전 체크리스트

### 설치 확인

- [ ] `tailwindcss` 패키지가 `devDependencies`에 설치되어 있는가?
- [ ] `vite.config.js`에 Tailwind 플러그인이 등록되어 있는가?
- [ ] `index.css`에 `@import "tailwindcss"` 가 선언되어 있는가?
- [ ] `main.jsx`에서 `index.css`를 import하고 있는가?
- [ ] VS Code에 `Tailwind CSS IntelliSense` 확장이 설치되어 있는가?

### 클래스 작성

- [ ] 레이아웃 구성 시 `flex` 또는 `grid`를 먼저 선언하는가?
- [ ] 간격은 임의의 px 값 대신 Tailwind 간격 단위(`p-4`, `m-2` 등)를 사용하는가?
- [ ] 반응형 구현 시 모바일 기준 클래스를 먼저 작성하고, `md:` `lg:` 접두사로 확장하는가?
- [ ] `hover:` `focus:` 등 상태 변형 클래스에 `transition` 클래스를 함께 사용하는가?

### React 조합

- [ ] 조건부 클래스 적용 시 `clsx` 라이브러리를 사용하는가?
- [ ] 반복 사용되는 스타일 조합은 컴포넌트로 분리하였는가?

---

## 참고 자료

- [Tailwind CSS 공식 문서](https://tailwindcss.com/docs)
- [Tailwind CSS 치트시트](https://nerdcave.com/tailwind-cheat-sheet)
- [clsx 라이브러리](https://github.com/lukeed/clsx)
- [Tailwind CSS IntelliSense (VS Code)](https://marketplace.visualstudio.com/items?itemName=bradlc.vscode-tailwindcss)
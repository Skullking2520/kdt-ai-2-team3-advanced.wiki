# Vite 실무 입문 가이드 (React + Tailwind CSS)

> 대상: HTML, CSS, JavaScript, React, Tailwind CSS 기초를 배운 신입 개발자  
> 목표: 프론트엔드 프로젝트에 바로 투입될 수 있도록 Vite의 핵심 개념과 명령어를 익힌다.

---

# 0. 웹 개발에서 빌드란?

웹 개발에서 빌드(Build)란 개발자가 작성한 소스 코드(HTML, CSS, JS, React, Vue 등)를 브라우저나 서버가 이해하고 실행할 수 있는 정적 파일(Optimized HTML, CSS, JS) 형태로 변환하고 묶는 일련의 과정입니다.단순히 코드를 기계어로 바꾸는 컴파일(Compile)을 넘어, 코드 최적화, 파일 압축, 의존성 해결 등 배포 가능한 상태로 만드는 조립 과정입니다.

컴파일 및 변환: 최신 자바스크립트 문법(ES6+)을 구형 브라우저에서도 작동하도록 변환(Babel)하고, TypeScript를 JavaScript로 변환합니다.

번들링(Bundling): 수백 개의 JS, CSS 파일을 몇 개의 파일로 묶어 브라우저의 로딩 속도를 높입니다.

최적화(Optimization): 코드의 공백을 제거하고 변수명을 줄여(Minify) 파일 크기를 최소화합니다.

에셋 처리: 이미지, 폰트 등의 경로를 설정하고 최적화합니다.

결과물: dist 또는 build 폴더 안에 브라우저가 바로 읽을 수 있는 index.html, main.js, style.css 등이 생성됩니다.

다른 분야(임베디드, 데스크톱 앱) 빌드는 주로 "실행 파일 생성"이 목적이라면, 웹 빌드는 "정적 파일 조립 및 최적화"가 목적이라는 점에서 차이가 있습니다.

# 1. Vite란?

## 정의

Vite(프랑스어로 "빠르다")는 프론트엔드 개발을 위한 빌드 도구이다.

기존의 복잡한 Webpack 설정 없이 다음 기능을 매우 빠르게 제공한다.

- 개발 서버 실행
- 코드 변경 시 즉시 반영(HMR)
- 프로덕션 빌드
- 코드 최적화

## 왜 사용하는가?

- 설정이 매우 간단
- 개발 서버 시작 속도가 빠름
- React, Vue, TypeScript 지원
- 배포용 빌드 자동 최적화

---

# 2. 프로젝트 생성

## React 프로젝트 생성

```bash
# React + JS 프로젝트 생성
npm create vite@latest my-app

# React + TS 프로젝트 생성
npm create vite@latest my-app -- --template react-ts
```

개발 서버 실행

```bash
cd my-app
npm install
npm run dev
```

기본 포트: 5173

브라우저에서 http://localhost:5173 접속

# 주요 명령어 

```bash
# 개발 서버 실행
npm run dev

# 빌드 (배포용)
npm run build

# 빌드 결과 미리보기
npm run preview
```

vite.config.js 예시

```js
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import tailwindcss from '@tailwindcss/vite';

export default defineConfig({
  plugins: [react(), tailwindcss()],
});
```

패키지 추가 설치 예시

```bash
npm install axios
npm install react-router-dom
npm install zustand
npm install -D eslint
```

package.json scripts

```json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  }
}
```

# 기본 폴더 구조

```txt
my-app/
├── node_modules/
├── public/
├── src/
│   ├── assets/
│   ├── components/
│   ├── pages/
│   ├── hooks/
│   ├── services/
│   ├── utils/
│   ├── App.jsx # 최상위 컴포넌트
│   ├── main.jsx # React 앱 시작점
│   └── index.css
├── .gitignore
├── index.html
├── package.json
├── vite.config.js
└── package-lock.json
```

# 환경변수

환경 변수 (.env)

```bash
VITE_API_URL=https://api.example.com
```

사용 방법

```js
const apiUrl = import.meta.env.VITE_API_URL;
```

Vite에서 VITE_ 접두사는 클라이언트 사이드(브라우저) 코드에 노출해도 안전한 환경 변수를 정의하는 규칙입니다. VITE_로 시작하는 변수만 import.meta.env를 통해 소스 코드에서 접근 가능하며, 실수로 비밀키가 브라우저에 노출되는 것을 방지합니다.

핵심 특징 및 사용법

보안: VITE_가 붙지 않은 변수는 클라이언트 코드에서 undefined로 처리됩니다.

접근 방법: 코드 내에서 import.meta.env.VITE_변수명으로 호출합니다.

사용 예시: .env 파일에 VITE_API_URL=https://example.com 정의 후, JS/TS 파일에서 console.log(import.meta.env.VITE_API_URL) 사용.

커스텀: vite.config.js의 envPrefix 옵션으로 접두사를 변경할 수 있습니다.

Vite는 빌드 시 이 변수들을 정적으로 치환하여 브라우저에 전달합니다.

api 호출 예시

```js
import axios from 'axios'; // 최근 보안 이슈때문에 fetch 권장

export const api = axios.create({
  baseURL: import.meta.env.VITE_API_URL,
});

const response = await api.get('/users'); // 사용
```

cf) 경로 관리의 React Router, 상태 관리 라이브러리인 Zustand 공부 추천

# 빌드 결과

npm run build시 생성결과

```txt
dist/
├── assets/
├── index.html
```

이 폴더를 서버에 배포한다. dist폴더 역시 .gitignore 대상이다.

# import alias 설정

```js
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import path from 'path';

export default defineConfig({
  plugins: [react()],
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src'),
    },
  },
});

// 사용: import Header from '@/components/Header';
```

# 핵심 요약

Vite는 프론트엔드 빌드 도구

npm run dev로 개발 서버 실행

npm run build로 배포용 빌드

public/은 정적 파일

src/는 소스 코드

.env 변수는 VITE_ 접두사 필수

빌드 결과는 dist/

# (심화) 1. Vite의 핵심 번들링/빌드 원리 2가지

① 개발 환경 (Dev Server): 네이티브 ESM (No-Bundle)기존 번들러(Webpack)는 애플리케이션 전체를 번들링한 후 서버를 시작하지만, Vite는 그렇지 않습니다.

네이티브 ESM: 브라우저가 ES 모듈(import/export)을 이해하는 점을 활용해, 소스 코드를 변환하지 않고 브라우저에 그대로 전달합니다.

esbuild 기반 종속성 프리번들링: node_modules에 있는 무거운 라이브러리들은 esbuild를 사용해 미리 한번에 번들링하여 초기 로딩 속도를 높입니다.

결과: 소스 코드가 수천 개라도 서버 시작이 즉각적(Instant)입니다.

② 프로덕션 빌드 (Build): Rollup 기반 최적화 (Optimized Bundle)상용 환경에서는 HTTP 요청 수를 줄이기 위해 번들링이 필수입니다. 

Vite는 번들링 및 최적화에 업계 표준인 Rollup을 사용합니다.

고도화된 최적화: Tree Shaking (사용하지 않는 코드 제거), 코드 분할(Code Splitting), 비동기 청크 로딩 등 최적화된 결과물을 생성합니다.

CSS 처리: CSS 파일도 개별적으로 처리하여 코드 분할 시 최적화합니다.

# (심화) 2. Vite의 Tree Shaking 핵심 원리

Tree Shaking은 "나무를 흔들어 죽은 잎사귀를 떨어뜨리듯", 사용하지 않는 코드를 빌드 결과물에서 제거하는 기술입니다.

정적 분석 (Static Analysis): Vite는 ES 모듈의 정적 구조(import/export)를 분석합니다. 즉, 코드를 실행하지 않고도 어떤 모듈이 사용되는지 파악합니다.

Dead Code Elimination: import { a } from './module'으로 a만 가져왔다면, module.js 내의 b, c 함수는 사용되지 않는 코드로 간주되어 최종 번들에서 삭제됩니다.

Side Effect 관리: 라이브러리가 부작용(Side Effect, 예: 전역 변수 변경)이 없음을 package.json의 "sideEffects": false로 명시하면, Rollup이 더 공격적으로 코드를 제거할 수 있습니다.

💡 Tree Shaking 효과를 보려면?반드시 ES 모듈(import/export)을 사용해야 합니다. CommonJS(require)는 동적이기 때문에 Tree Shaking이 불가능합니다.

import * as _ from 'lodash' (Bad) 보다는 import { debounce } from 'lodash' (Good) 형태의 개별 임포트를 해야 합니다.

참고로 Vite 팀은 현재 Rollup의 플러그인 생태계를 유지하면서 Rust로 작성되어 더 빠른 Rolldown이라는 새로운 번들러를 개발 중입니다. 이는 향후 Vite의 개발 및 빌드 단계를 모두 하나로 통합할 예정입니다.

# (심화) 3. Hot Module Replacement

Vite의 HMR(Hot Module Replacement, 핫 모듈 교체)은 개발 중 코드 수정 시 브라우저 전체를 새로고침(Reload)하지 않고, 변경된 모듈만 즉시 교체하여 반영하는 기능입니다. 네이티브 ESM 기반으로 작동하여 프로젝트 규모와 관계없이 매우 빠르며, 애플리케이션의 상태(State)를 유지한 채 UI만 업데이트하여 개발 생산성을 크게 높여줍니다.

Vite HMR의 핵심 특징 및 작동 원리

즉각적인 반영: 파일을 수정하고 저장하면, 변경된 모듈만 다시 빌드되어 브라우저로 전송됩니다.

상태 유지: 페이지 전체가 새로고침되지 않으므로, 입력 폼 내용이나 컴포넌트의 상태가 초기화되지 않습니다.

네이티브 ESM 활용: Vite는 브라우저의 네이티브 ESM(ES Modules)을 활용해 소스 코드를 제공하며, 변경된 파일만 브라우저가 다시 요청하게 함으로써 매우 빠릅니다.

웹소켓(WebSocket) 통신: 개발 서버와 브라우저 사이의 웹소켓을 통해 파일 변경 사항을 주고받습니다.

HMR 경계 (Boundary): 변경된 모듈과 가장 가까운 HMR 경계만 무효화(invalidate)하여 효율적인 업데이트를 수행합니다. Vite는 Vue, React(Fast Refresh) 등 주요 프레임워크에 최적화된 HMR 기능을 기본으로 제공합니다.
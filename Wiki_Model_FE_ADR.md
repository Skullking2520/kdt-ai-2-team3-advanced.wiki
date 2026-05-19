```markdown
# ADR 001: Frontend Technology Stack Selection for AI-Powered Web Application

## 상태 (Status)
수락됨

## 맥락 (Context)
* 본 프로젝트는 사용자에게 AI 모델(KcELECTRA 및 Qwen 3 1.7b)의 추론 결과를 실시간에 준하게 제공하는 웹 애플리케이션이다.
* 백엔드(FastAPI) 및 모델 서빙 레이어(Hugging Face Endpoints)와의 비동기 통신이 원활하게 이루어져야 하며, 데이터 상태 변화에 따른 즉각적인 UI 렌더링이 필요하다.
* 초기 개발 속도를 극대화하고 고성능의 결과물을 도출하기 위해, 빌드 도구 및 디자인 시스템 선택에 있어서 오버헤드가 적고 생산성이 높은 기술 스택이 요구된다.

## 결정 (Decision)
프론트엔드 프레젠테이션 레이어(Presentation Layer)의 기술 스택으로 **React, TailwindCSS, Vite**를 채택한다.
* **React**: 컴포넌트 기반 아키텍처를 통한 UI 재사용성 확보 및 비동기 API 요청(Async API Request)에 따른 상태 관리를 효율적으로 수행하기 위함이다.
* **TailwindCSS**: 유틸리티 퍼스트(Utility-first) 개념을 활용하여 별도의 CSS 파일 관리 없이 신속한 스타일링을 구현하고 일관된 디자인 시스템을 유지한다.
* **Vite**: Webpack 대비 압도적으로 빠른 HMR(Hot Module Replacement) 및 빌드 속도를 활용하여 개발 생산성을 극대화한다.

## 대안 (Alternatives)
1. **Next.js (App Router) + Styled-Components + Webpack**
   * **장점:** 서버 사이드 렌더링(SSR)을 통한 SEO 최적화 및 강력한 프레임워크 기능 제공.
   * **단점:** AI 추론 결과를 비동기 JSON responses로 받아 표현하는 본 시스템의 특성상 SSR의 이점이 크지 않으며, Webpack의 느린 빌드 속도 및 Styled-Components의 런타임 오버헤드가 단점으로 작용함.
2. **Vanilla JS + Bootstrap + Rollup**
   * **장점:** 프레임워크 의존성이 없어 가볍고 표준에 가까운 개발 가능.
   * **단점:** 상태 관리 및 대규모 UI 컴포넌트 구조화가 복잡해지며, 복잡한 비동기 데이터 흐름을 처리하는 데 있어 생산성이 저하됨.

## 결과 (Consequences)
* **긍정적 영향:**
  * Vite의 빠른 번들링으로 개발 피드백 루프가 단축된다.
  * React의 풍부한 생태계를 활용하여 FastAPI와의 비동기 통신(Axios/Fetch 등) 및 데이터 바인딩을 안정적으로 구현할 수 있다.
  * TailwindCSS 도입으로 스타일 관련 코드가 축소되고 UI 수정이 용이해진다.
* **부정적 영향:**
  * Client-Side Rendering(CSR) 기반이므로, 향후 서비스 확장 시 검색 엔진 최적화(SEO)가 필요할 경우 추가적인 SSR 전환 비용이 발생할 수 있다.
  * TailwindCSS의 특성상 HTML 마크업 내 클래스명이 길어져 가독성을 해칠 우려가 있으므로, 적절한 컴포넌트 분리가 강제된다.

```
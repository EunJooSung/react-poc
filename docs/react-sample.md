# React 공통 프레임워크 & MFE 설계 고려사항

> 기준: **React 19**, **React Compiler**, **RSC(React Server Components)**

---

## Part 1. 공통 프레임워크 설계

### 1. 빌드/프레임워크 선택
- **CRA 는 공식 deprecated (2025.02)** → 신규/리뉴얼 프로젝트에서 사용 금지
- 선택지:
  - **Next.js (App Router)** — RSC, Server Actions, 라우팅, 캐싱까지 통합
  - **Remix / React Router v7 (framework mode)** — 웹 표준 중심, 폼/로더 모델
  - **Vite + React** — SPA 전용, 가벼움
- SSR/SEO/데이터 페칭이 필요하면 Next.js 또는 Remix, 순수 SPA 라면 Vite

### 2. 계층 분리
- **Server Components / Client Components** 경계가 가장 중요한 1차 분리선
  - 데이터 페칭/민감 로직 → Server
  - 인터랙션/상태 → Client (`"use client"`)
- 도메인 레이어: UI / 비즈니스 / 데이터(API) 분리는 여전히 유효
- `forwardRef` 는 불필요 (React 19 부터 `ref` 가 일반 prop)

### 3. 데이터 페칭 & 비동기
- **Server Components + `fetch`** 를 1차로 사용 (캐싱/중복 제거 자동화)
- Client 측에서는:
  - **`use()` 훅** 으로 Promise/Context 를 직접 소비
  - **TanStack Query / SWR** 이 사실상 표준 (캐시/재검증/낙관적 업데이트)
- 커스텀 `useFetch` 훅을 직접 만드는 시대는 지났음 — 라이브러리로 위임

### 4. 폼 & 변형(Mutation)
- **Server Actions** (`"use server"`) + **`useActionState`** 로 통합
- **`useFormStatus`** 로 제출 상태를 자식 컴포넌트에서 구독
- **`useOptimistic`** 으로 낙관적 업데이트를 선언적으로
- 공통 프레임워크는 Action 래퍼 + 에러 직렬화 규약을 제공

### 5. 로딩 / 에러 / Suspense
- **Suspense + ErrorBoundary** 가 기본 패턴
- 로딩 상태를 `isLoading` boolean 으로 배선하는 방식은 지양
- 라우트 단위 `loading.tsx`, `error.tsx` (Next.js App Router)
- 공통 `<Skeleton>`, `<ErrorFallback>` 디자인 시스템화

### 6. 상태 관리
- **서버 상태** → TanStack Query / SWR / RSC (Redux 아님)
- **클라이언트 전역 상태** → **Zustand / Jotai** (가볍고 RSC/Selector 친화)
- **URL 상태** → 라우터의 search params 적극 활용 (`nuqs` 같은 헬퍼)
- Redux 는 복잡한 도메인 머신이 있을 때만 (RTK + RTK Query)

### 7. 성능 / 렌더링
- **React Compiler** 도입 시 `useMemo` / `useCallback` / `React.memo` 수동 사용 거의 불필요
- 공통 프레임워크의 "메모이제이션 가이드"는 컴파일러 규약(Rules of React) 준수로 대체
- **`preload`, `preinit`, `prefetchDNS`** 같은 리소스 힌트 API 내장 활용
- **문서 메타데이터**(`<title>`, `<meta>`, `<link>`)는 React 19 내장 — `react-helmet` 제거

### 8. 스타일 / 디자인 시스템
- RSC 호환성 중요 → **Tailwind**, **vanilla-extract**, **CSS Modules** 선호
- Runtime CSS-in-JS (Emotion/styled-components) 은 RSC 와 마찰 큼
- Headless UI (**Radix**, **Ark**, **React Aria**) + 스타일 어댑터 패턴

### 9. 타입 & 검증
- **TypeScript 기본 전제**
- 경계(Boundary)에서의 검증: **Zod** / **Valibot** / **ArkType**
- Server Action 입력/응답, API 응답, URL 파라미터 모두 스키마화
- 타입을 한쪽에서 정의하고 양쪽에서 공유 (end-to-end typesafe)

### 10. 개발자 경험 (DX)
- 절대 경로 import (`tsconfig paths`)
- **Storybook 8+** (CSF3, Vitest 통합)
- **MSW (Mock Service Worker)** 로 API 모킹
- **Vitest** + **React Testing Library** + **Playwright** 조합
- 테스트 유틸(`renderWithProviders`) 공통 제공

---

## Part 2. MFE (Micro Frontend) 설계

### 1. 경계 설계
- **도메인 기반 분할** (Conway's Law)
- 한 MFE = 한 팀 독립 배포
- 공유 디자인 시스템 vs 도메인 코드 명확히 분리

### 2. 통합 전략

- **Run-time (Webpack)**: Module Federation 2.0 — 생태계 성숙, 타입 지원 개선
- **Run-time (Vite)**: Native Federation, `@originjs/vite-plugin-federation` — ESM 네이티브
- **Server 조합**: Next.js Multi-Zones (App Router) — SSR/RSC 친화
- **Edge 조합**: Cloudflare Workers, Fragment Gateway — Edge-side composition
- **표준 기반**: Web Components, Import Maps — 프레임워크 중립

- **RSC 를 쓰는 MFE** 는 "서버 경계"가 추가 관심사 → Next.js Multi-Zones 또는 독립 배포 후 Gateway 조합

### 3. 상태 관리 규칙
- **원칙: 상태는 MFE 내부에 가둔다**
- 계층:
  - **전역 공유**(인증/테마/권한) → Shell 이 소유, Context 또는 Observable 로 배포
  - **도메인 간 동기화** → 이벤트 기반 (상태 공유 ≠ 상태 복제)
  - **로컬** → MFE 내부 자유 선택 (Zustand/Jotai 권장)
- **스토어 공유는 안티패턴** — 결합도 폭증

### 4. 메시지 브로커 / 이벤트 버스
- **Pub/Sub 비동기 통신** 권장 (직접 함수 호출 금지)
- 구현: `CustomEvent` + `BroadcastChannel`, RxJS Subject, 전용 EventBus
- 핵심 규칙:
  - **이벤트 스키마 버전 관리** — Zod/TypeScript 로 Contract as Code
  - **명명 규약**: `domain.action.result` (예: `cart.item.added`)
  - **페이로드 최소화** — ID 만 전달, 필요시 조회
  - Observability 필수 (이벤트 로그/트레이싱)

### 5. 계약 (Contract) 관리
- MFE 간 인터페이스는 **공개 API 처럼** 취급
- **Contract Test** (Pact, Schemathesis 패턴)
- 이벤트/Props/URL 스키마 모두 버저닝
- Breaking change → 버전 네고시에이션 또는 deprecation 주기

### 6. 공통 플랫폼
- **디자인 시스템** — 버전 고정, 배포 주기 분리, RSC 호환 스타일링
- **인증/권한** — Shell 주입, MFE 는 소비만
- **에러 바운더리** — MFE 단위 격리
- **로깅/모니터링/트레이싱** — 공통 SDK, correlation ID
- **i18n, 피처 플래그, A/B 테스트** — 플랫폼 레벨 제공

### 7. 런타임 성능
- **공유 의존성 전략** — React / 디자인 시스템 중복 로딩 방지
  - Module Federation `shared` (singleton, strict version)
  - Import Maps 기반 단일 인스턴스 보장
- **React 19 단일 인스턴스** 필수 (RSC/Hooks 상태 공유 일관성)
- 번들 크기/로드 타이밍 예산(Budget) 설정
- Streaming SSR / Partial Hydration 기반 로딩 최적화

### 8. 거버넌스
- **CODEOWNERS**, 팀별 독립 CI/CD
- 공통 플랫폼 팀 vs 도메인 팀 책임 분계
- RFC 프로세스로 공통 계약 변경

---

## 결론: 우선순위 핵심

### 기술 스택 기본값 (2025–2026)
- **Next.js (App Router) + TypeScript + Tailwind + TanStack Query + Zustand + Zod**
- **React Compiler** 도입으로 수동 메모이제이션 제거
- **RSC + Server Actions** 로 데이터 페칭/변형 단순화
- MFE 는 **Module Federation 2.0** 또는 **Multi-Zones**

### MFE 실패 방지 2대 원칙
1. **상태 격리** — 공유는 최소화, 필요하면 이벤트로
2. **계약 버저닝** — 이벤트/Props/URL 모두 스키마로 관리

### 단계별 도입 로드맵
1. 프레임워크 기반 정립 (Next.js/RSC, TS, 디자인 시스템, Zod)
2. 디자인 시스템 분리 배포 (npm + 버전 정책)
3. 첫 MFE 를 Shell + 1개 도메인으로 PoC
4. 이벤트 버스 + 계약 관리 도구 구축 (Zod 스키마 레지스트리)
5. 점진적 도메인 분리 + 독립 CI/CD
# tsconfig in monorepo
작성자: 채종민

## 😤 문제

> “어떤 문제가 있었나요”

monorepo 사용 중이기 때문에, React 프로젝트도 있고, 리액트가 아닌 프로젝트가 한 폴더에 있다.  
그런데 각 프로젝트마다 필요한 TypeScript 설정이 달라서, 하나의 `tsconfig.json`으로는 타입 오류나 불필요한 설정 충돌이 발생했다.

예를 들어, React가 필요한 프로젝트는 `jsx`, `react` 타입이나 DOM 관련 설정이 필요하지만, React를 사용하지 않는 프로젝트에서는 그런 옵션은 불필요하다.
```bash
📦 monorepo-root/
├── 📄 tsconfig.json             # ✅ TypeScript 설정
│
├── 📁 packages/
│   └── 📁 epubjs/               # 📦 TypeScript 기반 유틸/라이브러리 프로젝트
│
└── 📁 apps/
    └── 📁 web/                  # 💻 React 기반 웹 앱
```

## 😎 해결책

> “해결책은 무엇인가요”

TypeScript 설정을 다음과 같이 **분리**했다:

- `tsconfig.json`: 공통 설정 
- `tsconfig.ts.json`: React가 **필요하지 않은 프로젝트용 설정**
- `tsconfig.react.json`: React가 **필요한 프로젝트용 설정**

tsconfig.ts.json와 tsconfig.react.json은 tsconfig.json을 상속한다.
```ts
//예: tsconfig.ts.json
{
  "extends": "./tsconfig.json",
}
```


각 프로젝트 루트에서 자신에게 맞는 설정 파일을 선택적으로 `extends` 하도록 구성했다.



```ts
// 예: React 프로젝트
{
  "extends": "../../tsconfig.react.json",
  "compilerOptions": {
    "outDir": "dist"
  },
  "include": ["src"]
}

// 예: Non-React 프로젝트
{
  "extends": "../../tsconfig.ts.json",
  "compilerOptions": {
    "outDir": "dist"
  },
  "include": ["src"]
}
```

## 🤔 이유

> “왜 이런 해결책 사용했나요”

- `tsconfig.json`을 공통 설정 전용으로 분리해두면, 중복을 줄이면서도 일관성을 유지할 수 있다.
- `tsconfig.react.json`, `tsconfig.ts.json`처럼 환경별 설정 파일을 나누면 React 유무에 따라 필요한 설정만 적용할 수 있어, 타입 충돌이나 불필요한 의존성을 방지할 수 있다.
- monorepo에서는 이런 설정 분리가 프로젝트 유지 보수성과 확장성을 높여준다.


## 🤩 적용

> “어떻게 적용했나요”
```
📦 monorepo-root/
├── 📄 tsconfig.json             # ✅ 모든 프로젝트가 공통으로 사용하는 설정
│
├── 📄 tsconfig.react.json       # ✅ React 프로젝트용 설정 (예: apps/web 전용) # extends: ./tsconfig.json
├── 📄 tsconfig.ts.json          # ✅ 타입스크립트 일반 프로젝트용 설정 (예: packages/epubjs) # extends: ./tsconfig.json
│
├── 📁 packages/
│   └── 📁 epubjs/               # 📦 TypeScript 기반 유틸/라이브러리 프로젝트
│       ├── 📄 tsconfig.json     # extends: ../../tsconfig.ts.json
│
└── 📁 apps/
    └── 📁 web/                  # 💻 React 기반 웹 앱
        ├── 📄 tsconfig.json     # extends: ../../tsconfig.react.json
```
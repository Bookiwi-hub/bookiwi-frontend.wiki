# Build Internal Package in Turborepo
작성자: 채종민

## 😤 문제

> “어떤 문제가 있었나요”

`turborepo`에서 내부 패키지인 `@bookiwi/epubjs` 빌드 실패

```
📦 monorepo-root/
│
├── 📄 turbo.json/
├── 📁 packages/
│   └── 📁 epubjs/               # 📦 epub 관련 내부 패키지
│
└── 📁 apps/
    └── 📁 web/                  # 북키위 웹앱
```

![빌드 오류](https://github.com/user-attachments/assets/996d1998-e5dc-468d-8dea-85b226dfc56f)


## 🧐 문제 원인

> “문제 원인이 무엇인가요”

`turborepo`는 각 패키지의 `build` 명령이 실행된 후 **어떤 파일이 생성되는지(outputs)** 를 추적한다.
하지만 `@bookiwi/epubjs` 패키지에는 `build` 명령 이후 생성되는 파일 경로가 `turbo.json`의 `outputs`에 지정되지 않아서, turborepo가 **"아무것도 생성되지 않았다"고 판단**하고 경고 및 오류를 발생시킨 것.

```json
{
  "$schema": "https://turbo.build/schema.json",
  "ui": "tui",
  "tasks": {
    "build": {
      "dependsOn": ["^build"],
      "inputs": ["$TURBO_DEFAULT$", ".env*"],
      "outputs": []
    },


```

## 😎 해결책

> “해결책은 무엇인가요”

`turbo.json`의 `pipeline.build.outputs`에 해당 패키지의 빌드 결과물이 생성되는 디렉터리를 명시해줬다.



## 🤩 적용

> “어떻게 적용했나요”
```jsonc
//turbo.json
{
  "$schema": "https://turbo.build/schema.json",
  "ui": "tui",
  "tasks": {
    "build": {
      "dependsOn": ["^build"],
      "inputs": ["$TURBO_DEFAULT$", ".env*"],
      "outputs": ["dist/**"]
    },

```
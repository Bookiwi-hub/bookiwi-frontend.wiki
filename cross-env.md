# cross-env
작성자: 채종민

## 😤 문제

> “어떤 문제가 있었나요”

build 오류 발생

## 🧐 문제 원인

> “문제 원인이 무엇인가요”

```json
"build": "NODE_ENV=production webpack --progress",
```
NODE_ENV=production을 설정하고 webpack을 실행.

이 방식은 Unix 계열 (Linux, macOS)에서는 잘 작동하지만,
Windows에서는 NODE_ENV=production 같은 방식이 동작하지 않는다.


## 😎 해결책

> “해결책은 무엇인가요”

```bash
pnpm add cross-env
```

```json
"build": "cross-env NODE_ENV=production webpack --progress",
```


## 🤔 이유

> “왜 이런 해결책 사용했나요”

cross-env는 운영체제에 상관없이 환경 변수를 설정할 수 있도록 도와주는 도구

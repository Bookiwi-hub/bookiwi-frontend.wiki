# Generate js file during build Issue
작성자: 채종민

## 😤 문제

> “어떤 문제가 있었나요”

build 시 자바스크립트 파일이 프로젝트 폴더 내에 생성되는 이슈가 발생

## 🧐 문제 원인

> “문제 원인이 무엇인가요”

타입스크립트 컴파일 시 자바스크립트를 생성함.


## 😎 해결책

> “해결책은 무엇인가요”
tsconfig.json에 noEmit 옵션 true 설정

```json
"noEmit": true,
```


## 🤔 이유

> “왜 이런 해결책 사용했나요”

noEmit은 TypeScript가 컴파일은 하되, 타입만 검사하고 실제로 JavaScript 파일을 생성하지 않도록 하는 설정

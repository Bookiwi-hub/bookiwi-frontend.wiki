# useReducer instead of useState  for Complex State
작성자: 채종민

## ⚠️문제

"어떤 문제가 있었나요"

"키위 등록" 모달에서 다음과 같은 여러 개의 상태를 관리해야 했습니다:
```
step  
kiwiName  
kiwiDescription  
kiwiDetailDescription  
passwordProtected  
password  
confirmPassword  
passwordError  
nameError  
selectedFile  
fileError  
shareCode  
copied
```
## 🛒 후보 방법들

### 1. 각 항목마다 useState 사용한 방법

```tsx
const [kiwiName, setKiwiName] = useState('');
const [kiwiDescription, setKiwiDescription] = useState('');
const [password, setPassword] = useState('');
const [passwordError, setPasswordError] = useState('');
// ...

```
많은 상태를 각각 useState로 선언하면 다음과 같은 문제가 생겼습니다:

- useState 선언이 많아져 코드가 길고 반복적입니다.
- 각각의 상태 업데이트 함수(setKiwiName, setPassword, ...)도 많아져 가독성과 유지보수성이 떨어집니다.
- 상태를 Props로 내려줄 때도 propdml 개수가 많아지고 drilling이 심화되어, 컴포넌트 간 의존성이 높아지고 가독성이 저하되었습니다.



### 2. 객체로 묶어서 useState를 사용하는 방법

```tsx
const [formState, setFormState] = useState({
  kiwiName: '',
  kiwiDescription: '',
  password: '',
  passwordError: '',
  // ...
});

```
객체로 묶어서 useState를 사용해도 ...prev 코드 반복으로 인해 상태 업데이트 함수가 매우 길어졌으며 조건 로직이 많아질 수록 코드 가독성과 복잡도가 늘어나 유지 보수가 어려웠습니다.



## 🔧 해결 도구: useReducer

### useReducer란?

useReducer는 복잡한 상태 업데이트 로직을 깔끔하게 관리할 수 있도록 도와주는 React Hook입니다. useState의 대안으로, 특히 상태가 여러 값으로 구성되거나 업데이트가 연관된 경우 유용합니다.

```ts
const [state, dispatch] = useReducer(reducer, initialState);
```
reducer는 상태를 업데이트하는 함수이며, dispatch를 통해 명시적인 액션을 발생시켜 상태를 변경합니다.

```ts
export const reducer = (state, action) => {
  switch (action.type) {
    case "SET_KIWI_NAME":
      return { ...state, kiwiName: action.payload };
    case "SET_PASSWORD_ERROR":
      return { ...state, passwordError: action.payload };
    ...
  }
};

```

## ✨ 적용

```tsx
const [state, dispatch] = useReducer(createKiwiReducer, initialState);

<input
  value={state.kiwiName}
  onChange={(e) => dispatch({ type: "SET_KIWI_NAME", payload: e.target.value })}
/>

```

### 장점
도입 후 다음과 같은 이점이 있었습니다:

- 상태를 하나의 객체로 관리하여 코드 구조가 단순해짐
- 로직을 한데 모아 관리하기 때문에 유지보수 용이
- 상태 로직이 명확하게 액션 중심으로 분리되어 상태 흐름이 명확해지고 디버깅 용이
- 단일 dispatch 함수로 Props 전달이 간결해짐
- 상태 초기화, 유효성 검사 등도 리듀서 내부에서 처리 가능
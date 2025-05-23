# Fixing Success Screen Appearing After Cancel Using AbortController

작성자: 채종민

## ⚠️ 문제

![abort](https://github.com/user-attachments/assets/2bdf89f7-4c14-46a5-82d9-da83408c70fe)

Epub 파일을 파싱하고 API 통신을 통해 키위를 생성하는 중, 사용자가 **'취소' 버튼을 클릭**하면 초기 화면으로 돌아가야 하지만, **일정 시간이 지난 후 성공 화면으로 전환되는 에러**가 발생했습니다. 즉, 원하지 않은 UI 업데이트가 발생했습니다.

## 🧐 문제 원인

'취소' 버튼을 눌러도 이미 실행 중이던 비동기 함수(`handleSubmit`)가 계속 실행되고 있었고, 이 함수 내 `dispatch({ type: ..., payload: Step.Complete })`가 호출되어 성공 화면으로 전환되고 있었습니다.

즉, 사용자의 **의도와 무관하게 비동기 함수가 완료되어 UI가 잘못 업데이트**되는 것이 문제였습니다.

### 🔥 문제 코드

```ts
const handleCancel = () => {
  dispatch({ type: ActionTypes.SET_STEP, payload: Step.BasicInfo }); // 초기 화면으로 이동
};
```

`handleCancel`을 눌렀을 때는 초기 화면으로 이동하지만…

```ts
const handleSubmit = async () => {
  dispatch({ type: ActionTypes.SET_STEP, payload: Step.Processing }); // 로딩 화면 이동

  try {
    // API 요청
    ...
    dispatch({ type: ActionTypes.SET_STEP, payload: Step.Complete }); // 성공 화면 이동
  }
};
```

비동기 작업인 `handleSubmit`이 완료되면 여전히 **성공 화면으로 전환**되고 있었습니다.

---

## 😎 해결책

### 💡 AbortController 사용하기

#### AbortController란?

`AbortController`는 \*\*비동기 작업(fetch 등)을 중단(abort)\*\*할 수 있게 해주는 Web API입니다. 이를 통해 사용자가 요청을 취소하거나 컴포넌트가 언마운트될 때 **의도적으로 비동기 흐름을 멈출 수** 있습니다.

```ts
const controller = new AbortController();
fetch('/some-api', { signal: controller.signal });

// 중단
controller.abort();
```

#### 이런 경우에 유용해요:

* 페이지를 떠날 때 네트워크 요청 중단
* 사용자 입력 중 취소 버튼 눌렀을 때
* 특정 조건에서 요청을 무효화하고 싶을 때

---

## ✨ 적용

```ts
const abortControllerRef = useRef<AbortController | null>(null);

const handleAbort = () => {
  abortControllerRef.current?.abort();
  dispatch({ type: ActionTypes.SET_STEP, payload: Step.BasicInfo });
};

const handleSubmit = async () => {
  dispatch({ type: ActionTypes.SET_STEP, payload: Step.Processing });

  const controller = new AbortController();
  abortControllerRef.current = controller;

  try {
    // 예시 API 함수
    const response = await fetch('/api/submit', {
      method: 'POST',
      body: JSON.stringify(data),
      signal: controller.signal,
    });

    if (controller.signal.aborted) return;

    dispatch({ type: ActionTypes.SET_STEP, payload: Step.Complete }); // 완료 화면 이동
  }
};
```

---

## 🤩 요약

* **문제:** 사용자가 로딩 중 취소했는데도 성공 화면으로 전환됨
* **원인:** `handleSubmit`의 비동기 흐름이 계속 진행되어 UI 상태 변경
* **해결:** `AbortController`를 도입하여 취소 시 요청을 명시적으로 중단



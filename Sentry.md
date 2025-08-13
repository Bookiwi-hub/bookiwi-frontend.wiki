좋아요, 그럼 방금 드린 포맷을 유지하면서 **실제 기술 블로그 글처럼 스토리와 맥락을 살린 버전**으로 풀어드릴게요.

---

# Sentry 도입

작성자: 채종민

---

## ⚠️ 문제

테스터들에게 버그 제보가 들어올 때면 참 곤란합니다.

예를 들어,
> "책을 읽다가 갑자기 에러가 났어"

제보자의 보고는 이렇게 추상적인 경우가 많았습니다.

제보자는 언제, 어떤 상황에서 오류가 발생했는지 명확히 설명하기 어려워합니다.

결국 에러의 원인을 추측하기 어려워지고, 대응은 늦어집니다.

---

## 💡 아이디어

사용자 환경에서 발생하는 오류를 실시간으로 포착하고,
발생 당시의 브라우저·OS 정보와 사용자의 행동 흐름까지 기록할 수 있는 장치가 필요했습니다.

### Sentry

<img width="381" height="132" alt="sentry" src="https://github.com/user-attachments/assets/fd725ec0-3861-4210-9ee3-b4208440ba4e" />


Sentry를 도입하면, "어떤 기기에서", "어떤 브라우저 버전에서", "어떤 상황에서" 오류가 발생했는지
자동으로 기록해주고, 에러 발생 즉시 알림도 받을 수도 있습니다.


---

## 💎 구현

### 1. 설치 및 초기 세팅

```bash
pnpm add @sentry/react
```

```tsx
//main.tsx
// tanstackRouter 용 
Sentry.init({
  dsn: "...",

  // Setting this option to true will send default PII data to Sentry.
  // For example, automatic IP address collection on events
  sendDefaultPii: true,

  integrations: [Sentry.tanstackRouterBrowserTracingIntegration(router)],
  // Tracing
  tracesSampleRate: 1.0, //  Capture 100% of the transactions
  // Set 'tracePropagationTargets' to control for which URLs distributed tracing should be enabled
  tracePropagationTargets: [],
});

// Render the app
const rootElement = document.getElementById("app");
if (rootElement && !rootElement.innerHTML) {
  const root = ReactDOM.createRoot(rootElement);
  root.render(
    <StrictMode>
      <RouterProvider router={router} />
    </StrictMode>,
  );
}
```





## 💊 요약 정리

* **문제**: 재현이 어려운 사용자 환경 오류로 디버깅 지연
* **해결**: Sentry로 실시간 에러 수집 및 분석
* **효과**: 에러 대응 속도가 약 2배 향상


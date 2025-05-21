# Settings Reset Bug when moving to next section

작성자: 채종민

## ❓❗ 문제

> “어떤 문제가 있었나요”

글자 크기, 두께, 문단 간격, 글꼴 등의 설정 값들이 다음 섹션으로 넘어갈 때 초기값으로 리셋되는 버그가 발생했습니다.

## 🧐 문제 원인

> “문제 원인이 무엇인가요”

handleRendered 이벤트 핸들러가 초기에만 등록되고, 이후 설정 상태 값(fontSize, fontFamily, fontWeight, lineHeight)이 변경되어도 핸들러가 다시 등록되지 않아 이전 값으로 계속 동작하는 문제가 발생했습니다.

### 설정 값 적용 코드

```ts
const useRendered = () => {
  ...

  // 설정 상태들
  const { fontSize, fontFamily, fontWeight, lineHeight } = useSettings();

  const handleRendered = async (section: Section, iframeView: IframeView) => {
     ...

    await updateCustomStyle(contents, {
      fontSize,
      fontFamily,
      fontWeight,
      lineHeight,
    });
  };

  return handleRendered;
};
```


### 이벤트 등록 코드

이벤트 핸들러는 callback ref를 통해 처음 한 번만 등록되고, 이후 상태 값 변경과는 무관하게 계속 초기 상태를 참조합니다.

callback ref 자세한 사항은 아래 글 참고  
[Callback ref for DOM interaction instead of useRef & useEffect](https://github.com/Bookiwi-hub/bookiwi-frontend/wiki/Callback-ref-for-DOM-interaction-instead-of-useRef-%26-useEffect)

```ts
function ReaderContents(props: ComponentPropsWithoutRef<"div">) {
  ...
  const handleRendered = useRendered();
  ...
  const setViewerRef = useCallback(
    (node: HTMLDivElement | null) => {
      if (!node || !book) return () => {};

      // callbackRef를 사용해 책 페이지 들어왔을 때 한 번만 돌아가는 함수

      ...

      // 책 섹션 렌더링 완료 시 이벤트 등록(커스텀 스타일 적용 및 섹션 업데이트)
      // 페이지 진입 시 책을 받아와 한 번만 이벤트를 등록한다.
      rendition.on("rendered", handleRendered);

      ...

    },
    [book],
  );

  return <div ref={setViewerRef} {...props} />;
}
```
### 문제 정리
- handleRendered는 등록 시점의 상태 값만 가지고 있음
- 설정이 변경돼도 이벤트 핸들러는 갱신되지 않음


```ts
// handleRendered 
await updateCustomStyle(contents, {
      fontSize, // 등록될 때의 값으로 함수가 이벤트 핸들러로 등록된다.
      fontFamily,
      fontWeight,
      lineHeight,
    });

// ReaderContents
rendition.on("rendered", handleRendered);
```


## 😎 해결책

> “해결책은 무엇인가요”

설정 값이 변경될 때마다 handleRendered 이벤트 핸들러를 제거 후 다시 등록하도록 수정했습니다.


### 구현

```tsx
  useEffect(() => {
    const handleRendered = async () => {

      await updateCustomStyle(contents, {
        fontSize,
        fontFamily,
        fontWeight,
        lineHeight,
      });
    };

    book?.rendition?.on("rendered", handleRendered);

    return () => {
      book?.rendition?.off("rendered", handleRendered);
    };
```
상태 값(fontSize, fontFamily 등)을 의존성 배열에 추가하여 값이 변경될 때마다 핸들러가 재등록됩니다.

## 🤩 요약

- 이벤트 핸들러를 업데이트 해주지 않아 초기 상태로 계속 업데이트 하는 문제가 발생
- 상태 값이 바뀔 때마다 이벤트 핸들러를 해제 후 재등록하여 문제 해결

```ts
rendition.on("rendered", handleRendered);
```

상태 값이 변경 될 때마다 이벤트 핸들러를 재등록한다.

```tsx
// ❌ 문제 원인
rendition.on("rendered", handleRendered); // 상태 값 변경과 무관

// ✅ 해결 방법
useEffect(() => {
  book?.rendition?.on("rendered", handleRendered);
  return () => {
    book?.rendition?.off("rendered", handleRendered);
  };
}, [fontSize, fontFamily, fontWeight, lineHeight]);

```


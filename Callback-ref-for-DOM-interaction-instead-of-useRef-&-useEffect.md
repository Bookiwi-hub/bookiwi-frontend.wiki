# Callback ref for DOM interaction instead of useRef & useEffect

작성자: 채종민

DOM과 상호작용하기 위해 useRef와 useEffect를 사용하는 대신 useCallback을 활용한다.

## ref prop은 함수
모든 ref prop은 그저 함수다. 컴포넌트가 렌더링 된 후에 호출되는 함수다.
```tsx
//예시

<input
  ref={(node) => {
    ref.current = node;
  }}
  defaultValue="Hello world"
/>
```

단점은 위의 예시의 경우 렌더링마다 매번 이 함수를 실행한다.  
이를 해결하기 위해 useCallback을 사용한다.

## useCallback

ref는 참조 안정성을 사용한다.  
즉 같은 reference를 전달하면 실행하지 않는다.

```tsx
const ref = React.useCallback((node) => {
  node?.focus();
}, []);

return <input ref={ref} defaultValue="Hello world" />;
```

이렇게 되면 DOM이 처음 생성 시 한번만 실행된다.

## Clean Up

요소가 제거될 때 ref가 반환하는 값이 클린업 함수로 사용된다.

```tsx
function Example() {
  const setButtonRef = useCallback((node) => {
    if (!node) return;
    // 이벤트 리스너 등록
    const handleClick = () => {
      console.log("버튼이 클릭되었습니다");
    };

    node.addEventListener("click", handleClick);

    // 요소가 제거될 때 실행될 함수
    return () => {
      // 이벤트 리스너 제거
      node.removeEventListener("click", handleClick);
    };
  }, []);

  return <button ref={setButtonRef}>클릭하세요</button>;
}

```

## 적용

### 기존 코드

DOM 요소에 Epub 컨텐츠를 렌더링 하는 코드.

```tsx
import { useEffect, useRef, ComponentPropsWithoutRef } from "react";

import { useReader } from "./context";

function ReaderContents(props: ComponentPropsWithoutRef<"div">) {
  const viewerRef = useRef<HTMLDivElement>(null);
  const { book } = useReader();

  useEffect(() => {
    if (!viewerRef.current || !book) return;
    book.renderTo(viewerRef.current, {
      width: "100%",
      height: "100%",
      allowScriptedContent: true,
    });

    // Display the first page
    book.rendition.display();
  }, [book]);

  return <div ref={viewerRef} {...props} />;
}

export { ReaderContents };
```

### callback ref 적용

```tsx
import { useCallback, ComponentPropsWithoutRef } from "react";

import { useReader } from "./context";

function ReaderContents(props: ComponentPropsWithoutRef<"div">) {
  const { book } = useReader();

  const setViewerRef = useCallback(
    (node: HTMLDivElement | null) => {
      // DOM 요소가 없거나 book이 없으면 아무것도 하지 않음
      if (!node || !book) return;

      // Render the book in the viewer
      book.renderTo(node, {
        width: "100%",
        height: "100%",
        allowScriptedContent: true,
      });

      // Display the first page
      book.rendition.display();
    },
    [book],
  );

  return <div ref={setViewerRef} {...props} />;
}

export { ReaderContents };

```

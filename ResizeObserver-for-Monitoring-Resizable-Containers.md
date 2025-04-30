# ResizeObserver for Monitoring Resizable Containers

작성자: 채종민

## ⚠️문제
"어떤 문제가 있었나요"

![10-38-06](https://github.com/user-attachments/assets/2474efe7-489c-4893-a8a8-a20ac19388f0)

책 사이즈가 바뀌었을 때 책 내용이 그에 맞게 변하지 않는 문제 발생


## 🔧 해결 도구: ResizeObserver 


### [ResizeObserver](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserver) 

Element 요소의 크기 변화를 관찰하고 콜백을 실행하는 Web API


### window.resize() 메소드와의 차이

Window의 resize 이벤트는 브라우저의 크기 변화를 감지하고 ResizeObserver 는 브라우저가 아닌 특정 요소자체의 크기 변화를 감지한다.  

### 사용 방법

#### 생성

```js
// 관찰자 초기화
const ro = new ResizeObserver(callback)

// 관찰할 대상(요소) 등록
ro.observe(element)
```

#### 콜백
관찰할 대상이 등록되거나 크기 변화가 생기면 관찰자는 콜백을 실행.
콜백은 2개의 인수(entries, observer)를 가진다.

```js
const ro = new ResizeObserver((entries, observer) => {})
ro.observe(element)
```

#### entries

entries는 ResizeObserverEntry 인스턴스의 배열로, .observe() 메소드로 관찰하는 대상들을 의미.
ResizeObserverEntry는 다음 속성들을 포함한다.

- contentRect(legacy): 관찰 대상의 사각형 정보([DOMRectReadOnly](https://developer.mozilla.org/en-US/docs/Web/API/DOMRectReadOnly))  
- target(legacy): 관찰 대상 요소([Element](https://developer.mozilla.org/en-US/docs/Web/API/Element))  
- contentBoxSize: 관찰 대상의 content-box(content) 크기  
- borderBoxSize: 관찰 대상의 border-box(content + padding + border) 크기  

```js
const ro = new ResizeObserver((entries, observer) => {
  entries.forEach(entry => {
    console.log(entry)
  })
})

ro.observe(element1)
ro.observe(element2)
// ...
```

#### observer 인자
콜백이 실행되는 해당 인스턴스를 참조.

#### observe 메소드
대상 요소의 관찰을 시작합니다.

```js
const r1 = new ResizeObserver(callback)

const div = document.querySelector('div')
const button = document.querySelector('button')
const textarea = document.querySelector('textarea')

ro.observe(div) // DIV 요소 관찰
ro.observe(button) // BUTTON 요소 관찰
ro.observe(textarea) // TEXTAREA 요소 관찰
```

#### unobserve 메소드
대상 요소의 관찰을 중지.

```JS
ro.unobserve(button) // Nothing..
ro.unobserve(div) // BUTTON 요소 관찰 중지
```

#### disconnect
ResizeObserver 인스턴스가 관찰하는 모든 요소의 관찰을 중지.

```JS
ro.disconnect() // `ro2`가 관찰하는 모든 요소(BUTTON, TEXTAREA) 관찰 중지
```

## ✨ 적용

```tsx
function ReaderContents(props: ComponentPropsWithoutRef<"div">) {
  const { book } = useReader();
  const prevSize = useRef(0);

  const setViewerRef = useCallback(
    (node: HTMLDivElement | null) => {
      if (!node || !book) return () => {};

      const rendition = book.renderTo(node, {
        width: "100%",
        height: "100%",
        allowScriptedContent: true, // 자바스크립트 실행 허용
      });

      rendition.display();

      // ResizeObserver 사용
      // 사이즈가 변하면 재계산하도록 하는 코드
      const observer = new ResizeObserver(([e]) => {
        const size = e?.contentRect.width ?? 0;

        if (size !== 0 && prevSize.current !== 0 && size !== prevSize.current) {
          rendition.resize();
        }

        prevSize.current = size;
      });

      observer.observe(node);

      return () => {
        observer.disconnect();
      };
    },
    [book],
  );

  return <div ref={setViewerRef} {...props} />;
}
```
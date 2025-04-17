# Insert Separator between child components using React.Children and reduce method

## ⚠️문제
"어떤 문제가 있었나요"

[Resizable Split View](https://github.com/Bookiwi-hub/bookiwi-frontend/wiki/resizable) 구현 중 각 Pane들 사이에 구분선을 추가해야 하는 상황.

```tsx
<SplitViewPaneGroup>
  <SplitViewPane>
    <Pane1 />
  </SplitViewPane>
  {/* 여기에 구분선을 자동으로 넣어주고 싶다 */}
  {/* 구분선은 구분선 위아래 컴포넌트 정보를 가지고 있어야 한다. */}
  <SplitViewPane>
    <Pane2 />
  </SplitViewPane>
  {/* 여기에 구분선을 자동으로 넣어주고 싶다 */}
  {/* 구분선은 구분선 위아래 컴포넌트 정보를 가지고 있어야 한다. */}
  <SplitViewPane>
    <Pane3 />
  </SplitViewPane>
</SplitViewPaneGroup>;
```
 
1. `SplitViewPaneGroup` 안에 있는 Pane들 사이에 있어야 한다.
2. 구분선은 위아래 컴포넌트 정보를 가지고 있어야 한다.


## 🔧 해결 도구: React.Children & reduce


### Children.toArray(children)

`Children.toArray(children)`은 children을 1차원 배열(flat array)로 변환해서 리턴해준다

#### 예시
```tsx

function Box({ children }) {
  console.log(children);
  console.log(React.Children.toArray(children));
  return children;
}
const fruits = [
  { id: 1, name: "apple" },
  { id: 2, name: "kiwi" },
];

export default function App() {
  return (
    <Box>
      <div name="banana">banana</div>
      {fruits.map(fruit => (
        <div key={`${fruit.id}_${fruit.name}`} name={fruit.name}>
          {fruit.name}
        </div>
      ))}
    </Box>
  );
}
```

```ts
// console.log(children);
[
  Object1, // banana
  [
    Object2, // apple
    Object3, // kiwi
  ],
];
```

```ts
console.log(React.Children.toArray(children));
[
  Object1, // banana
  Object2, // apple
  Object3, // kiwi
];
```

### reduce 

배열의 요소들을 누적(accumulate)하여 하나의 값으로 줄인다.

```javascript
array.reduce((accumulator, currentValue, currentIndex, array) => {
  // 로직
}, initialValue);
```

- `accumulator`: 누적된 값
- `currentValue`: 현재 처리 중인 배열 요소
- `currentIndex`: 현재 처리 중인 배열 요소의 인덱스
- `array`: reduce가 호출된 배열
- `initialValue`: 초기값 (선택적)


#### 예제: 숫자 합계 구하기

```js
const numbers = [1, 2, 3, 4, 5];

const sum = numbers.reduce((acc, cur) => acc + cur, 0);

console.log(sum); // 15
```

## ✨ 적용

```tsx
function SplitViewPaneGroup({ children, className }: SplitViewGroupProps) {
  const { vertical } = useSplitViewContext();

  // 자식 컴포넌트 배열로 변환
  const childList = Children.toArray(children);

  if (!childList.length) return null;
  // PaneId Prop 추출
  const paneIds = childList
    .filter(
      (c): c is ReactElement<{ paneId: string }> =>
        isValidElement(c) &&
        c.props !== null &&
        typeof c.props === "object" &&
        "paneId" in c.props &&
        typeof c.props.paneId === "string",
    )
    .map((c) => c.props.paneId);

  return (
    <div className={cn("flex size-full", vertical && "flex-col", className)}>
      {childList.reduce((prevPanes, CurrentPane, i) => (
        <>
          {prevPanes} // 지금까지 누적된 panes 
          <SplitViewSeparator // 구분선
            prevPaneId={paneIds[i - 1] ?? ""}
            currentPaneId={paneIds[i] ?? ""}
          />
          {CurrentPane} // 현재 pane
        </>
      ))}
    </div>
  );
}
```



```typescript
{
  childList.reduce((prevViews, CurrentView, i) => (
    <>
      {prevViews}
      <SplitViewSeparator
        prevPaneId={paneIds[i - 1] ?? ""}
        currentPaneId={paneIds[i] ?? ""}
      />
      {CurrentView}
    </>
  ));
}
```

이 코드에서 reduce는 다음과 같이 작동:  
1. childList는 SplitViewPaneGroup의 자식 컴포넌트들을 담고 있는 배열입니다.
2. prevViews는 이전까지 누적된 JSX 요소들을 나타냅니다.
3. CurrentView는 현재 처리 중인 자식 컴포넌트입니다.
4. i는 현재 인덱스입니다.

이 reduce는 다음과 같은 작업을 수행:  
- 각 자식 컴포넌트 사이에 SplitViewSeparator를 삽입
- 이전까지 누적된 뷰들(prevViews)과 현재 뷰(CurrentView)를 결합
- 최종적으로 모든 자식 컴포넌트와 그 사이의 구분선을 포함하는 하나의 JSX 트리를 생성

예를 들어, 3개의 자식 컴포넌트가 있다면 아래와 같이 변형된다.

```jsx
<>
  <Child1 />
  <SplitViewSeparator prevPaneId="pane1" currentPaneId="pane2" />
  <Child2 />
  <SplitViewSeparator prevPaneId="pane2" currentPaneId="pane3" />
  <Child3 />
</>
```
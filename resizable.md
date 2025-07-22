# Resizable Split View

작성자: 채종민

## ✨결과

<img src="https://github.com/user-attachments/assets/5d8c6e73-b6ea-48d1-922f-48255027aa24" alt="21-42-07" width="800"/>

## ⚠️문제

"어떤 문제가 있었나요"

북키위 특성상 **메모 기능을 자주 이용**해야 한다. (다른 사용자들과 함께 소통하면서 책을 읽는 앱이기 때문)

기존 앱들은 메모 기능을 위해 모달 창이나 사이드 창을 띄운다.

기존의 방식은 사용자가 매번 창을 띄웠다가 닫아야 하므로 불편하다.

코멘트 사용량을 늘리기 위해선 어떻게 해야할까?


## 💡 해결 방법: Split View

### Split View

Split View란 화면을 오른쪽, 왼쪽으로 분할하는 UI 디자인 방식이다.

[애플의 휴먼 인터페이스 가이드](https://developer.apple.com/kr/design/human-interface-guidelines/split-views)는 계층적 정보를 표현할 때 Split View를 추천한다.

> You use a split view to support navigation through a hierarchy of information.

Primary Pane(왼쪽): 요약된 정보를 표시  
Secondary Pane(오른쪽): 자세한 정보를 표시

### 예시

#### 1. 구글 이미지 검색

Primary Pane: 이미지 검색 결과 목록  
Secondary Pane: 클릭한 이미지의 확대 보기 및 상세 정보

<img src="https://github.com/user-attachments/assets/fec5ddab-e61d-483a-bcf0-cd9ab9ef6d60" width="700" />

#### 2. Cursor Ai

Primary Pane: 코드  
Secondary Pane: 코드에 대해 AI와 나눈 대화

![image](https://github.com/user-attachments/assets/3c8bae85-9a3c-4d19-9b66-8cde2bf58d73)

### 적용

문장과 그 문장에 남겨진 메모는 계층적 정보로 Split View 사용이 적절하다.

Primary Pane: 책 페이지(문장)  
Secondary Pane: 사용자들이 남긴 메모

![image](https://github.com/user-attachments/assets/fafbe213-d1f3-4eba-a52d-5462bb79a651)

### 효과

Split View는 문맥 전환을 감소시키며, 작업 흐름의 효율성을 개선한다.

사용자는 책과 메모를 한 화면에서 확인한다.
메모 기능을 위해 책을 이탈하지 않기 때문에 사용자는 책의 문맥을 잃지 않고 독서할 수 있다.
매번 모달이나 새 창을 띄우고 닫았던 기존 방식보다 훨씬 향상된 독서 경험을 제공한다.

## ✅요구사항

1. Primary Pane에는 책을 렌더링하고 Secondary Pane에는 하이라이트와 메모 정보를 렌더링 할 수 있게 한다.
2. 이 두 개의 Pane의 크기를 사용자의 취향에 맞게 조절할 수 있게 한다.
3. 비정상적인 크기 조절 액션을 막기 위해 크기 조절의 limit를 준다.

## 💡구현 아이디어

1. Pane의 이름을 key, 크기를 value로 가진 Map 객체 상태 생성
2. React Context를 사용하여 Map 객체를 Pane과 구분선에 전달
3. 구분선에 이벤트를 등록해 Pane 크기 변경

![image](https://github.com/user-attachments/assets/e782b525-b987-4caa-afc2-500bb56e7b03)

## 구현 모습

```tsx
<SplitViewProvider> //context provider
    <SplitViewPaneGroup> // Pane group - Pane 사이에 handler 배치

        <SplitViewPane // 등록할 Pane
          paneId={BOOK_PANE_ID}
          preferredSize={window.innerWidth}
          minSize={BOOK_PANE_SIZE_MIN}
          maxSize={window.innerWidth - ANNOTATION_PANE_SIZE_MIN}
        >
            <Book/> // 책이 렌더링이 되는 곳
        </SplitViewPane>

        <SplitViewPane
        paneId={ANNOTATION_PANE_ID}
        preferredSize={ANNOTATION_PANE_SIZE_MIN}
        minSize={ANNOTATION_PANE_SIZE_MIN}
        maxSize={window.innerWidth - BOOK_PANE_SIZE_MIN}
        >
            <Annotation/> // 메모와 관련된 정보
        </SplitViewPane>

    </SplitViewPaneGroup>
</SplitViewContextProvider>

```

## Context

```tsx
export function SplitViewProvider({
  children,
  vertical = false,
}: SplitViewProps) {
  const [paneMap, setPaneMap] = useState(new Map<string, PaneType>());

  // 새 Pane 등록 함수
  const registerPane = useCallback((paneId: string, pane: PaneType) => {
    setPaneMap((map) => {
      map.set(paneId, pane);
      return new Map(map); // 새 맵 객체 생성하여 리렌더링 트리거
    });
  }, []);

  const contextValue = useMemo(
    () => ({ paneMap, registerPane, vertical }),
    [registerPane, paneMap, vertical]
  );

  return (
    <SplitViewContext.Provider value={contextValue}>
      {children}
    </SplitViewContext.Provider>
  );
}
```

## PaneGroup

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

### 각 자식 컴포넌트 사이에 `SplitViewSeparator`를 삽입 

[Insert Separator between child components using React.Children and reduce method](https://github.com/Bookiwi-hub/bookiwi-frontend/wiki/children-reduce)

`Children.toArray(children)`은 자식 컴포넌트를 배열로 반환한다.
`reduce`는 배열의 요소들을 누적하여 하나의 값으로 줄인다.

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

- `childList`는 SplitViewPaneGroup의 자식 컴포넌트들을 담고 있는 배열.
- 이전까지 누적된 뷰들(`prevPanes`)과 현재 뷰(`CurrentPane`)를 결합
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

## useSplitViewPane

```tsx
const useSplitViewPane = (
  paneId: string,
  {
    preferredSize = 0,
    minSize = 0,
    maxSize = Number.POSITIVE_INFINITY,
  }: UseSplitViewPrams
) => {
  // 크기 상태와 조절 함수 생성
  const [size, setSize] = useState(preferredSize);

  // 크기 조절 함수 - delta 값만큼 현재 크기를 변경하되 min/max 범위 내에서 제한
  const resize = useCallback(
    (delta: number) => {
      setSize((prev) => prev && clamp(prev + delta, minSize, maxSize)); // 움직인 거리만큼 현재 크기에 더하는 함수!
    },
    [maxSize, minSize]
  );

  // 최소/최대 크기가 같으면 크기 조절 불가능
  const resizePane = useMemo(
    () => (minSize === maxSize ? () => {} : resize),
    [minSize, maxSize, resize]
  );

  // Pane 객체 생성 (메모이제이션으로 불필요한 리렌더링 방지)
  const pane = useMemo(
    () => ({
      resize: resizePane,
      size,
      setSize,
    }),
    [resizePane, size]
  );

  // Pane SplitViewContext에 등록
  const { registerPane } = useSplitViewContext();

  useEffect(() => {
    registerPane(paneId, pane);
  }, [paneId, registerPane, pane]);

  return { size };
};
```

## Pane

```tsx
function SplitViewPane({
  children,
  className,
  preferredSize,
  minSize,
  maxSize,
  paneId,
  ...props
}: SplitViewItemProps) {
  const { vertical } = useSplitViewContext();

  const { size } = useSplitView(paneId, {
    preferredSize,
    minSize,
    maxSize,
  });

  return (
    <div
      id={`${paneId}`}
      className={cn("", size && "shrink-0", className)}
      style={{
        [vertical ? "height" : "width"]: size, // size 값을 Pane의 크기로 한다!
      }}
      {...props}
    >
      {children}
    </div>
  );
}
```

## Separator

![image](https://github.com/user-attachments/assets/cd3509c0-5507-40b0-b5fc-f53bbd8b26ff)

```tsx
function SplitViewSeparator({
  prevPaneId,
  currentPaneId,
}: SplitViewSeparatorProps) {
  // 호버 및 활성 상태 관리
  const [hover, setHover] = useState(false);
  const [active, setActive] = useState(false);

  const { paneMap, vertical } = useSplitViewContext();

  // viewKeys로 viewMap에서 view 객체들을 찾음
  const panes = [paneMap.get(prevPaneId), paneMap.get(currentPaneId)];

  const handleMouseDown = () => {
    setActive(true);

    const handleMouseMove = (e: MouseEvent) => {
      // 수직/수평에 따른 마우스 이동 거리 계산
      const delta = vertical ? e.movementY : e.movementX;

      // 연결된 모든 뷰에 크기 변경 적용
      // 첫 번째 뷰는 양수로, 두 번째 뷰는 음수로 적용 (서로 반대 방향)
      panes.forEach((p, i) => {
        p?.resize(delta * (-1) ** i);
      });
    };

    const handleMouseUp = () => {
      // mousedown 상태에서는 mouseleave가 발생하지 않으므로 여기서 처리
      setHover(false);
      setActive(false);

      window.removeEventListener("mousemove", handleMouseMove);
      window.removeEventListener("mouseup", handleMouseUp);
    };

    // 전역 이벤트 리스너 등록
    window.addEventListener("mousemove", handleMouseMove);
    window.addEventListener("mouseup", handleMouseUp);
  };

  return (
    <div
      className={cn(
        "relative z-30 shrink-0 flex items-center justify-center",
        vertical ? "cursor-ns-resize" : "cursor-ew-resize" // 수직/수평에 따른 커서 스타일
      )}
      style={{
        // 수직/수평에 따른 크기 설정
        [vertical ? "height" : "width"]: SEPARATOR_SIZE,
        [vertical ? "marginBlock" : "marginInline"]: -SEPARATOR_SIZE / 2, // 마진을 음수로 설정하여 겹치는 효과
      }}
      onMouseEnter={() => setHover(true)}
      onMouseLeave={() => setHover(false)}
      onMouseDown={handleMouseDown}
    >
      {/* 구분선 시각적 표시 */}
      <Separator
        orientation={vertical ? "horizontal" : "vertical"}
        className={cn(
          "pointer-events-none size-full",
          (hover || active) && "bg-primary/30"
        )}
      />
      {/* 드래그 중일 때 전체 화면에 투명 오버레이 추가 (다른 요소의 이벤트 차단) */}
      {active && <Overlay className="!bg-transparent" />}
    </div>
  );
}
```

### Overlay

```ts
{
  /* 드래그 중일 때 전체 화면에 투명 오버레이 추가 (다른 요소의 이벤트 차단) */
}
{
  active && <Overlay className="!bg-transparent" />;
}
```

드래그 가능한 UI 요소를 구현할 때, 드래그 작업 중에 화면에 투명 오버레이를 적용하는 패턴은 자주 사용된다.

오버레이가 없다면:

- 이벤트 간섭: 드래그 중에 마우스 이벤트가 다른 UI 요소에서 의도하지 않은 작업을 유발할 수 있다
- 드래그 작업 중단: 상호작용 가능한 요소 위로 드래그하면 크기 조정 작업의 연속성이 깨질 수 있다
- 텍스트 선택 문제: 텍스트 위로 마우스를 이동하면 크기 조정 대신 텍스트 선택 동작이 트리거 된다.

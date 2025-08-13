# Floating Text Selection Menu by DOM Range and DOMRect

작성자: 채종민

연관 다음 아티클: [Selection 객체의 참조 불변으로 인한 리렌더링 에러](https://github.com/Bookiwi-hub/bookiwi-frontend/wiki/Persistent-Selection-Object-References)

## ✨결과

![text select menu](https://github.com/user-attachments/assets/e0529986-51e2-49c1-b7a7-a82682699055)

## ⚠️문제

책을 읽는 도중 특정 문장에 하이라이트를 치거나 메모를 남길 수 있어야 합니다.

## 💡 해결 방법: Floating Text Selection Menu

문장을 드래그 했을 때, 문장 위로 하이라이트를 칠 건지, 메모를 남길 건지 선택할 수 있는 메뉴를 띄워서 사용자가 선택할 수 있게 합니다.

## ✅ 요구사항


- 위에서 아래로 드래그 했을 경우:
  - 가장 밑에 있는 문장 아래에 메뉴를 띄운다.
  - 문장 끝에 맞춰서 메뉴를 띄운다.
- 아래에서 위로 드래그 했을 경우:
  - 가장 위에 있는 문장 위로 메뉴를 띄운다.
  - 문장 앞에 맞춰서 메뉴를 띄운다.

![image](https://github.com/user-attachments/assets/86dd9443-b9a1-4d41-b8a9-9d0061717318)


## 💡 구현 아이디어

### calculateAnchorOffset 

앵커 기준으로 요소가 위치를 잡을 수 있게 offset을 반환하는 util 함수

```ts
calculateAnchorOffset :(viewportSize: number, viewSize: number, anchor: Anchor) => number
```

- anchor.mode가 align이면 앵커와 겹치고 avoid면 앵커를 피한다.
- anchor.position이 after면 앵커가 요소의 뒷쪽에 있게 되고 before면 요소의 앞쪽에 있게 된다.



![image](https://github.com/user-attachments/assets/dc0b27b2-5c9d-4da9-bd62-f061d82b1fca)

### Selected TextAnchor
[Selection](https://github.com/Bookiwi-hub/bookiwi-frontend/wiki/Selection-WEB-API)과 `calculateAnchorOffset` 을 활용해 선택된 텍스트를 앵커로 position top과 left 값을 받는다.

#### 메뉴 y축 위치
- position top은 avoid 모드
- 위에서 아래로 드래그면 Before position
- 아래에서 위로 드래그면 Afeter position

![image](https://github.com/user-attachments/assets/4e117e70-5306-4407-a23c-19dbe8d3c98a)

#### 메뉴 x축 위치
- position top은 align 모드
- 위에서 아래로 드래그면 Afeter  position
- 아래에서 위로 드래그면 Before position

![image](https://github.com/user-attachments/assets/610d3496-6f39-48f1-8f26-1877c90e6b35)





## 🎉 구현 코드

### calculateAnchorOffset 

화면 크기가 부족해 원하는 postion에 못할 경우 다른 포지션에 할당하고 다른 포지션도 가능하지 않으면 최대한 가까운 offset을 반환합니다. 

```ts

export enum AnchorPosition {
  Before,
  After,
}

export enum AnchorMode {
  AVOID,
  ALIGN,
}
interface Anchor {
  offset: number;
  size: number;
  mode: AnchorMode;
  position: AnchorPosition;
}

export const calculateAnchorOffset = (
  viewportSize: number,
  viewSize: number,
  anchor: Anchor,
) => {
  const afterAnchorOffset =
    anchor.mode === AnchorMode.ALIGN
      ? anchor.offset + anchor.size
      : anchor.offset;
  const beforeAnchorOffset =
    anchor.mode === AnchorMode.ALIGN
      ? anchor.offset
      : anchor.offset + anchor.size;
  switch (anchor.position) {
    case AnchorPosition.Before: {
      // 1. 앵커 이후에 배치 가능한 경우 (happy case)
      if (viewSize <= viewportSize - beforeAnchorOffset) {
        return beforeAnchorOffset;
      }

      // 2. 앵커 이전에 배치 가능한 경우 (ok case)
      if (viewSize <= afterAnchorOffset) {
        return afterAnchorOffset - viewSize;
      }

      // 3. 공간이 부족한 경우 최대한 오른쪽에 붙인다 (sad case)
      return Math.max(viewportSize - viewSize, 0);
    }

    case AnchorPosition.After: {
      // 1. 앵커 이전에 배치 가능한 경우 (happy case)
      if (viewSize <= afterAnchorOffset) {
        return afterAnchorOffset - viewSize;
      }

      // 2. 앵커 이후에 배치 가능한 경우 (ok case)
      if (viewSize <= viewportSize - beforeAnchorOffset) {
        return beforeAnchorOffset;
      }

      // 3. 공간이 부족한 경우 최대한 왼쪽에 붙인다  (sad case)
      return 0;
    }

    default:
      return 0;
  }
};

```
### isForwardSelection 

드래그 방향을 체크하는 함수 [Detecting Selection Direction with Range and Selection](https://github.com/Bookiwi-hub/bookiwi-frontend/wiki/Detecting-Selection-Direction)

```ts
export const isForwardSelection = (selection: Selection) => {
  if (selection.anchorNode && selection.focusNode) {
    const range = document.createRange();
    range.setStart(selection.anchorNode, selection.anchorOffset);
    range.setEnd(selection.focusNode, selection.focusOffset);

    return !range.collapsed;
  }

  return true;
};

```
### useSelectionMenuOffset 

화면 크기를 계산하고 calculateAnchorOffset을 사용해 offset을 반환하는 훅

```ts
const useSelectionMenuOffset = (): TextSelectionPosition | null => {
  const currentView = useAtomValue(currentViewAtom);
  const selection = useAtomValue(selectionAtom);

  if (!currentView || !selection) {
    return null;
  }

  const viewElement = currentView.element;
  const containerElement = viewElement.parentElement;

  if (!viewElement || !containerElement) {
    return null;
  }

  const viewRect = viewElement.getBoundingClientRect();
  const containerRect = containerElement.getBoundingClientRect();

  if (!containerRect || !viewRect) {
    return null;
  }

  const forward = isForwardSelection(selection);
  const range = selection.getRangeAt(0);

  if (!range) {
    return null;
  }

  const rects = [...range.getClientRects()].filter((r) => Math.round(r.width));
  const anchorRect = forward ? rects[rects.length - 1] : rects[0];
  const endContainer = forward ? range.endContainer : range.startContainer;

  if (!anchorRect || !endContainer) {
    return null;
  }

  const currentLineHeight = parseFloat(
    getComputedStyle(endContainer.parentElement!).lineHeight,
  );
  const lineHeight = Number.isNaN(currentLineHeight)
    ? anchorRect.height
    : currentLineHeight;

  const leftOffset = calculateAnchorOffset(containerRect.width, 80, {
    offset: anchorRect.left + viewRect.left - containerRect.left,
    size: anchorRect.width,
    mode: AnchorMode.ALIGN,
    position: forward ? AnchorPosition.After : AnchorPosition.Before,
  });
  const topOffset = calculateAnchorOffset(containerRect.height, 80, {
    offset: anchorRect.top - (lineHeight - anchorRect.height) / 2,
    size: lineHeight,
    mode: AnchorMode.AVOID,
    position: forward ? AnchorPosition.Before : AnchorPosition.After,
  });
  return {
    leftOffset,
    topOffset,
  };
};

export default useSelectionMenuOffset;

```

```ts
// 책이 렌더링되는 epubjs iframe, 섹션의 모든 페이지가 올라가 있어서 크기가 크다.
const viewElement = currentView.element;
// 현재 현재 페이지 크기를 가진 컨테이너
const containerElement = viewElement.parentElement;
```


```ts

// 드래그 방향 결정
const forward = isForwardSelection(selection);
// 선택한 텍스트 Range 객체
const range = selection.getRangeAt(0);

// 각 줄 별로 DOMRect 객체를 받고 크기가 없는 DOMRect은 제외한다.
const rects = [...range.getClientRects()].filter((r) => Math.round(r.width));
// 드래그 방향에 따라 가장 밑에 있는 문장 또는 가장 위에 있는 문장 선택
const anchorRect = forward ? rects[rects.length - 1] : rects[0];

```

### TextSelectionMenu 

offsets에 따라 absolute로  렌더링합니다. 

```tsx
function TextSelectionMenu() {

  // calculateAnchorOffset 이용해서 top,left offset 계산
  const offsets = useSelectionMenuOffset();

  return (
    <>
      <Overlay className="!z-20 !bg-transparent" onClick={hide} />

      <div
        role="toolbar"
        className="absolute z-30"
        style={{
          left: offsets.leftOffset,
          top: offsets.topOffset,
        }}
      >
        Text Selection Menu
      </div>
    </>
  );
}

```

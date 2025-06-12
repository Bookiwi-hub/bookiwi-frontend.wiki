# DOMRect for Element Positioning and Sizing

작성자: 채종민

## ⚠️ 문제

텍스트를 드래그했을 때, 선택한 텍스트 기준으로 책 범위 내에 메뉴를 띄우기 위한 작업을 진행했습니다. 이를 위해 텍스트 위치 정보와 컨테이너(책)의 위치 정보가 필요했고, 이 문제를 해결하기 위해 DOMRect를 활용했습니다.

## 🔧 해결 도구: DOMRect 

### DOMRect이란?
DOMRect는 DOM 요소의 위치와 크기를 담고 있는 객체입니다. 이는 브라우저 렌더링 기준에서 요소가 뷰포트(viewport) 내에서 어디에 위치해 있는지를 알려줍니다.

텍스트 선택 UI처럼 정확한 위치 계산이 필요한 경우에 매우 유용하며, 다음 두 가지 주요 API로 얻을 수 있습니다.


#### getBoundingClientRect: 요소의 전체 크기와 위치

- 선택한 요소의 바깥 테두리(bounding box) 를 기준으로 하나의 사각형(DOMRect) 정보를 반환합니다.
- 요소가 한 줄이든 여러 줄이든 하나의 박스로 처리됩니다.
- 반환값에는 top, left, right, bottom, width, height 속성이 포함되어 있으며, 모두 뷰포트 기준 픽셀(px) 단위입니다.

```js
const rect = element.getBoundingClientRect();
console.log(rect.top, rect.left, rect.width, rect.height);
```


#### getClientRects: 텍스트 라인별 위치

- 텍스트가 여러 줄에 걸쳐 있을 경우, 줄마다 별도의 DOMRect를 반환합니다.
- 특히 Range 객체에서 유용하며, 문단 내에서 드래그한 텍스트가 여러 줄이면 각 줄의 위치를 세밀하게 계산할 수 있습니다.
- 이로 인해 getBoundingClientRect()보다 정밀한 조작이 가능합니다.



## 🎉 적용

### Text Selection Menu top offset 구하는 코드

- [Floating Text Selection Menu by DOM Range and DOMRect](https://github.com/Bookiwi-hub/bookiwi-frontend/wiki/Text-Selection-Menu)
- [isForwardSelection](https://github.com/Bookiwi-hub/bookiwi-frontend/wiki/Detecting-Selection-Direction)

```ts
// 드래그 방향 결정
const forward = isForwardSelection(selection);
// 선택한 텍스트 Range 객체
const range = selection.getRangeAt(0);

// 드래그 방향에 따라 가장 밑에 있는 문장 또는 가장 위에 있는 문장 선택
const anchorRect = forward ? rects[rects.length - 1] : rects[0];

// 기준이 될 문장 DomRect
const anchorRect = forward ? rects[rects.length - 1] : rects[0];

// 컨테이너 DomRect
const containerRect = containerElement.getBoundingClientRect();

//
const topOffset = calculateAnchorOffset(containerRect.height, 80, {
  offset: anchorRect.top - (lineHeight - anchorRect.height) / 2,
  size: lineHeight,
  mode: AnchorMode.AVOID,
  position: forward ? AnchorPosition.Before : AnchorPosition.After,
});
```

## 📑 요약

getBoundingClientRect()와 getClientRects()으로 DOMRect 객체를 받아 요소의 위치 및 크기 정보를 얻을 수 있습니다.

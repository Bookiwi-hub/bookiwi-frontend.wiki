# Detecting Text Select Direction with Range and Selection

작성자: 채종민

## ⚠️ 문제

텍스트를 드래그해서 메뉴를 띄울 때, 드래그 방향에 따라서 메뉴 위치가 바뀌어야 합니다.

* **위에서 아래로 드래그**: 메뉴가 선택 영역의 **가장 아래 문장 밑에** 떠야 합니다.
* **아래에서 위로 드래그**: 메뉴가 선택 영역의 **가장 위 문장 위에** 떠야 합니다.

이를 위해선 드래그의 방향(정방향 or 역방향)을 판별할 수 있어야 합니다.

---

## 🔧 해결 도구: `Range`와 `Selection`

### `Range`란?

`document.createRange()`로 생성할 수 있는 DOM 객체로, 선택된 영역을 프로그래밍적으로 조작할 수 있게 해줍니다.

* `setStart(node, offset)`과 `setEnd(node, offset)`으로 범위를 설정
* `collapsed`: start와 end가 같으면 `true`, 다르면 `false`

### `Selection`이란?

[Selection Web API](https://github.com/Bookiwi-hub/bookiwi-frontend/wiki/Selection-WEB-API)


사용자가 텍스트를 드래그하거나 선택할 때 브라우저가 자동으로 생성하는 객체입니다.

* `anchorNode`: 드래그를 **시작한 노드**
* `focusNode`: 드래그를 **끝낸 노드**
* 드래그 방향에 따라 anchor와 focus의 위치가 바뀝니다.

  * 위에서 아래로 드래그: anchor가 앞, focus가 뒤
  * 아래에서 위로 드래그: anchor가 뒤, focus가 앞



## ✨ 적용

```ts
const isForwardSelection = (selection: Selection) => {
  // 선택 영역의 시작점(anchor)과 끝점(focus)이 모두 존재하는지 확인
  if (selection.anchorNode && selection.focusNode) {
    // Range 객체를 생성하여 실제 선택된 영역을 판단할 준비
    const range = document.createRange();

    // Range의 시작점을 사용자가 드래그를 시작한 지점(anchor)으로 설정
    range.setStart(selection.anchorNode, selection.anchorOffset);

    // Range의 끝점을 사용자가 드래그를 마친 지점(focus)으로 설정
    range.setEnd(selection.focusNode, selection.focusOffset);

    // range.collapsed는 시작점과 끝점이 같으면 true를 반환
    // 즉, anchor가 focus보다 뒤에 있으면 range가 자동으로 접혀(collapsed) true가 됨
    // → 드래그가 역방향(아래에서 위로)인 경우
    return !range.collapsed; // collapsed가 true면 false 반환 → 역방향 드래그
  }

  // anchor 또는 focus가 없을 경우 기본값으로 정방향(true) 반환
  return true;
};

```





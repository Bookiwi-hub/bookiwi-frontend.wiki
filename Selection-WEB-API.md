# Selection WEB API for Text Select

작성자: 채종민

## ⚠️문제

"어떤 문제가 있었나요"

요구사항
- 책 문장을 드래그하면 문장 위로 메뉴가 떠야 한다.
- 메뉴에는 하이라이트 버튼과 메모 버튼이 있어야 한다.
- 하이라이트 버튼 -> 문장에 하이라이트를 치고 문장을 저장한다.
- 메모 버튼 -> 메모를 남기고 메모와 문장을 저장한다.

필요한 정보
- 드래그 한 문장의 위치 정보: 그 문장 위로 메뉴를 띄우기 위해
- 드래그 한 문장의 텍스트: 저장하기 위해
- 

## 🔧 해결 도구: Selection WEB API

### Selection Web API란?
Selection Web API는 웹 페이지 상에서의 **텍스트 선택 영역(selection)**을 표현하는 Selection 객체를 다루는 API입니다. 주로 다음과 같은 작업에 사용됩니다:

- 사용자가 어떤 텍스트를 선택했는지 가져오기
- 선택 영역을 새로 설정하거나 변경하기
- 선택된 영역 안의 텍스트를 수정하거나 하이라이팅 하기
- 커서 위치(캐럿)의 위치를 파악하거나 제어하기


### Selection 객채

사용자가 선택한 텍스트(혹은 위치)를 나타내는 Selection 객체를 반환합니다.
```js
const selection = window.getSelection();
```
반환되는 Selection 객체는 여러 속성과 메서드를 제공합니다.

### 주요 속성

| 속성           | 설명                                                                                      |
| -------------- | ----------------------------------------------------------------------------------------- |
| `anchorNode`    | 선택 영역의 시작 노드 (사용자가 선택한 영역의 시작 위치를 포함하는 DOM 노드)              |
| `anchorOffset`  | `anchorNode` 내에서의 문자 위치(오프셋, 0부터 시작)                                       |
| `focusNode`     | 선택 영역의 끝 노드 (사용자가 선택한 영역의 끝 위치를 포함하는 DOM 노드)                  |
| `focusOffset`   | `focusNode` 내에서의 문자 위치(오프셋)                                                    |
| `isCollapsed`   | 선택 영역이 축소되어 텍스트 선택 없이 커서만 존재하는지 여부 (`true`: 커서만 있음)         |
| `rangeCount`    | 선택 영역 내 Range 객체의 개수 (대부분 1개)                                              |
| `type`          | 선택 유형 (`None`: 선택 없음, `Caret`: 커서만 있음, `Range`: 텍스트가 선택됨)             |
| `extentNode`    | 선택 영역의 현재 끝점 노드 (focusNode와 같음, IE 호환용)                                 |
| `extentOffset`  | 선택 영역의 현재 끝점 오프셋 (focusOffset과 같음, IE 호환용)                             |

### 주요 메서드

| 메서드                      | 설명                                                                                  |
| --------------------------- | ------------------------------------------------------------------------------------- |
| `getRangeAt(index)`          | 선택된 영역 중 index번째 Range 객체를 반환 (index는 0부터 시작)                       |
| `addRange(range)`            | Range 객체를 현재 선택 영역에 추가                                                    |
| `removeRange(range)`         | 현재 선택 영역에서 특정 Range 객체를 제거                                            |
| `removeAllRanges()`          | 모든 선택 영역 제거 (선택 상태 초기화)                                               |
| `collapse(node, offset)`     | 선택 영역을 특정 위치(노드와 오프셋)로 축소, 커서만 있는 상태로 만듦                   |
| `collapseToStart()`          | 선택 영역을 시작 위치로 축소 (커서가 선택 영역 시작점에 위치)                         |
| `collapseToEnd()`            | 선택 영역을 끝 위치로 축소 (커서가 선택 영역 끝점에 위치)                             |
| `extend(node, offset)`       | 선택 영역의 끝점을 특정 노드와 오프셋까지 확장 (드래그 선택 확장과 유사)               |
| `selectAllChildren(node)`    | 지정한 노드 내 모든 자식 요소를 선택                                                  |
| `containsNode(node, allowPartial)` | 특정 노드가 선택 영역 내에 포함되는지 확인. `allowPartial`이 true면 부분 포함도 인정 |
| `deleteFromDocument()`       | 선택 영역 내 내용을 DOM에서 삭제                                                      |
| `toString()`                 | 선택된 영역 내 텍스트를 문자열로 반환                                                 |


### 예제 코드
#### 선택한 텍스트 가져오기
```js
const selection = window.getSelection();
console.log(selection.toString());  // 선택한 텍스트 출력
```
#### 선택 영역의 시작/끝 위치 확인
```js
const selection = window.getSelection();
console.log(selection.anchorNode, selection.anchorOffset);
console.log(selection.focusNode, selection.focusOffset);
```
#### 특정 요소 안의 텍스트 선택하기
```js
const range = document.createRange();
const element = document.getElementById("myText");
range.selectNodeContents(element);

const selection = window.getSelection();
selection.removeAllRanges(); // 기존 선택 제거
selection.addRange(range);   // 새로 선택
```
#### 선택된 텍스트 삭제하기
```js
const selection = window.getSelection();
if (!selection.isCollapsed) {
  selection.deleteFromDocument();
}
```
### Selection vs Range
Selection: 사용자가 웹 페이지에서 선택한 텍스트 전체를 표현하는 객체  


Range: 선택 영역 내에서의 **구체적인 시작점과 끝점(start/end node/offset)**을 표현하는 객체
→ 하나의 Selection은 여러 개의 Range를 가질 수 있음 (대부분은 하나)








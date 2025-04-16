# Resizable Split View 

작성자: 채종민

## ⚠️문제

“어떤 문제가 있었나요”

기존 어플들은 책에 메모를 남기거나 확인 할 때 모달이나 사이드 창을 띄운다.

다른 유저들과 함께 소통하면서 책을 읽는 북키위 특성 상 메모 기능을 자주 이용하게 된다. 

기존의 방식은 사용자가 매번 창을 띄웠다가 닫아야 하기 때문에 불편하다.

## 💡 해결 방법: Split View

Split View란 화면을 오른쪽, 왼쪽으로 분할하는 UI 디자인 방식이다.

[애플의 휴먼 인터페이스 가이드](https://developer.apple.com/kr/design/human-interface-guidelines/split-views)는 계층적 정보를 표현할 때 Split View를 추천한다.

> You use a split view to support navigation through a hierarchy of information.

프라이머리 패널(왼쪽): 요약된 정보를 표시
세컨더리 패널(오른쪽): 자세한 정보를 표시

대표적인 예: 구글 이미지 검색

<img width="482" alt="split-view-google" src="https://github.com/user-attachments/assets/900cf48e-9205-4ccf-a213-76aed9ccd6f9" />

문장과 그 문장에 남겨진 메모는 계층적 정보로 Split View 활용이 적절하다.

Primary View에는 사용자가 읽고 있는 페이지와 문장, Secondary View에는 그 페이지에 남겨진 메모를 표현한다. 

![image](https://github.com/user-attachments/assets/62bc4089-0dc4-4e9c-823c-c5f8839c2c52)

Split view는 문맥 전환 감소시키며, 작업 흐름 효율성을 개선한다.

사용자는 메모 기능을 사용하기 위해 책을 이탈하지 않아도 된다.

그러므로 자신이 읽던 책의 문맥을 잃지 않기 때문에 독서 경험이 향상된다.

## 요구사항

1. Primary View에는 책을 렌더링하고 Secondary View에는 하이라이트와 메모 정보를 렌더링 할 수 있게 한다.
2. 이 두개의 View를 사용자의 취향에 맞게 조절할 수 있게 한다.
3. 비정상적인 크기 조절 액션을 막기 위해 크기 조절의 limit를 준다.

https://github.com/user-attachments/assets/e4bbbc17-6e77-4181-a5f7-0a72895d6659

 
## 구현 아이디어

- context를 사용하여 context 하위의 view들을 등록해 사이즈를 조절한다.

```tsx
<SplitViewProvider> //context provider
    <SplitViewGroup> // split view group
        <SplitViewItem> // 등록할 view들
            <Reader/> // 책이 렌더링이 되는 곳
        </SplitViewItem>
        <SplitViewItem>
            <Annotation/> // 메모와 관련된 정보를 보여주는 곳
        </SplitViewItem>
    </SplitViewGroup>
</SplitViewContextProvider>

```
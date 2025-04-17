# Resizable Split View 

작성자: 채종민

## ⚠️문제

“어떤 문제가 있었나요”

북키위 특성상 **메모 기능을 자주 이용**하게 된다.(다른 유저들과 함께 소통하면서 책을 읽는 어플이기 때문)

기존 어플들은 메모 기능을 위해 모달 창이나 사이드 창을 띄운다.

기존의 방식은 사용자가 매번 창을 띄웠다가 닫아야 하기 때문에 불편하다.

## 💡 해결 방법: Split View

### Split View 

Split View란 화면을 오른쪽, 왼쪽으로 분할하는 UI 디자인 방식이다.

[애플의 휴먼 인터페이스 가이드](https://developer.apple.com/kr/design/human-interface-guidelines/split-views)는 계층적 정보를 표현할 때 Split View를 추천한다.

> You use a split view to support navigation through a hierarchy of information.

프라이머리 뷰(왼쪽): 요약된 정보를 표시
세컨더리 뷰(오른쪽): 자세한 정보를 표시

### 예시

#### 1. 구글 이미지 검색

프라이머리 뷰: 이미지 검색 결과 목록
세컨더리 뷰: 클릭한 이미지의 확대보기 및 상세 정보

<img width="482" alt="split-view-google" src="https://github.com/user-attachments/assets/900cf48e-9205-4ccf-a213-76aed9ccd6f9" />

#### 2. Cursor Ai

프라이머리 뷰: 코드
세컨더리 뷰: 코드에 대해 AI와 나눈 대화

![image](https://github.com/user-attachments/assets/7b7c23a4-30a9-49a4-ada0-cb4681566db8)

### 적용

문장과 그 문장에 남겨진 메모는 계층적 정보로 Split View 사용이 적절하다.

프라이머리 뷰: 책 페이지(문장)
세컨더리 뷰: 유저들이 남긴 메모

![image](https://github.com/user-attachments/assets/62bc4089-0dc4-4e9c-823c-c5f8839c2c52)

### 효과 
Split view는 문맥 전환 감소시키며, 작업 흐름 효율성을 개선한다.

사용자는 책과 메모를 한 화면에서 확인한다.
메모 기능을 위해 책을 이탈하지 않기 때문에 사용자는 책의 문맥을 잃지 않고 독서 할 수 있다.
매번 모달이나 새 창을 띄우고 닫았던 기존 방식보다 훨씬 향상된 독서 경험을 제공한다. 

## 요구사항

1. Primary View에는 책을 렌더링하고 Secondary View에는 하이라이트와 메모 정보를 렌더링 할 수 있게 한다.
2. 이 두개의 View를 사용자의 취향에 맞게 조절할 수 있게 한다.
3. 비정상적인 크기 조절 액션을 막기 위해 크기 조절의 limit를 준다.

https://github.com/user-attachments/assets/e4bbbc17-6e77-4181-a5f7-0a72895d6659

 
## 구현 아이디어

1. React Context를 사용하여 Split View를 적용할 View를 Context 하위 요소로 배치한다.
2. View의 목록과 각 View의 사이즈를 Map 객체에 저장하고 Context에 전달한다.
2. View 사이에 구분선을 두고, 구분선에 드래그 이벤트가 발생할 때마다 각 view의 사이즈를 조정한다.

![image](https://github.com/user-attachments/assets/e18ce066-12f6-4c30-8de4-a38105a16524)


```tsx
<SplitViewProvider> //context provider
    <SplitViewGroup> // 등록할 view group
        <SplitViewItem> // 등록할 view들
            <View1/> // 책이 렌더링이 되는 곳
        </SplitViewItem>
        <SplitViewItem>
            <View2/> // 메모와 관련된 정보를 보여주는 곳
        </SplitViewItem>
    </SplitViewGroup>
</SplitViewContextProvider>

```
# Migrating from React Context to Jotai

작성자: 채종민

## ⚠️ 문제

## 문제 상황

아래 이미지는 프로젝트에서 상태가 필요한 영역을 시각적으로 표시한 것입니다.

![image](https://github.com/user-attachments/assets/db6f9745-a271-4609-a81c-e83347e2868d)

그림과 같이 다양한 상태값들이 여러 컴포넌트에서 사용되고 있으며, 서로 멀리 떨어져 있는 컴포넌트에서도 같은 상태값을 참조하고 있습니다.

이러한 상황에서는 상태를 페이지 최상단 컴포넌트에 선언하고 props를 통해 하위로 계속 전달해야 했습니다. 이로 인해 다음과 같은 문제가 발생했습니다:

- 지나치게 많은 props 전달로 인해 코드 가독성이 떨어짐
- Prop drilling이 발생해 컴포넌트 구조가 복잡해지고 유지보수 어려움 증가
- 상태 하나만 바뀌어도 관련된 하위 컴포넌트가 모두 리렌더링되어 성능 저하

이러한 문제를 해결하기 위해 React Context를 도입했습니다.

## React Context

### React Context란?

React Context는 컴포넌트 트리 전체에 데이터를 공유할 수 있도록 도와주는 기능입니다. props 없이도 데이터를 하위 컴포넌트로 전달할 수 있어, 전역적인 상태 관리가 필요한 상황에 유용합니다.

### React Context 문제

Context를 도입함으로써 prop drilling 문제는 해결되었지만, 새로운 문제들이 발생했습니다:

1. 보일러플레이트 코드 증가
Context 생성, Provider 설정, useContext 사용 등 반복적인 설정이 필요했습니다. 상태가 많아질수록 Context도 많아지고 코드도 복잡해졌습니다.

2. Context 객체에 많은 상태들로 인해 불필요한 리렌더링
사용해야 하는 상태 값이 많아. 하나의 Context 객체에 여러 상태값을 묶어서 관리하고 있습니다. 그러나 이러한 경우 상태값 중 하나만 바뀌어도 해당 Context를 구독하고 있는 모든 컴포넌트가 리렌더링됩니다.
이는 성능 최적화 측면에서 큰 부담이 되었습니다.


## 💡 해결방법: Jotai

### Jotai란?

[Jotai](https://jotai.org/)는 atom 단위로 상태를 관리하는 "bottom-up" 방식의 React 상태 관리 라이브러리입니다.

### Joati 도입 이유

bookiwi 프로젝트에는 atom 단위로 상태를 관리할 수 있는 Jotai의 bottom-up 방식이 적합하다고 판단했습니다.
 
#### 1. kiwi 페이지 내부에서만 사용되는 전역 상태들이 많다.

집중식 스토어  
Zustand처럼 중앙 집중식 스토어는 해당 상태를 참조하는 컴포넌트가 없어도 상태는 메모리에 계속 남아있습니다. Zustand는 내부적으로 전역 저장소(store)를 생성해서 상태를 유지합니다. 이 저장소는 앱이 실행되는 동안 메모리에 상주하게 되며, 참조 여부와 관계없이 상태를 보존합니다. 이는 초기화가 필요하거나, 사이드이펙트가 발생할 여지가 있습니다.

Bottom-up, 분산형 atom 기반   
Jotai는 필요한 위치에서 필요한 atom을 정의해서 사용할 수 있습니다. 그리고 참조하는 컴포넌트가 사라지면 상태도 사라지게 됩니다. 마치 React의 useState가 전역에서도 가능한 느낌입니다. 그러므로 페이지 단위로 상태를 격리하고 싶은 경우에 유용합니다.

#### 2. 상태를 atom 단위로 쪼갤 수 있다

atom 조합 예시   

```ts
// 최소 단위 아톰
export const isSinglePageAtom = atom<boolean>(false);
export const fontFamilyAtom = atom<string | null>(null);
export const fontSizeAtom = atom<number | null>(null);
export const lineHeightAtom = atom<number | null>(null);
export const fontWeightAtom = atom<number | null>(null);

// 조합 아톰
export const typographyAtom = atom<Typography, [Typography], void>(
  (get) => ({
    fontFamily: get(fontFamilyAtom),
    fontSize: get(fontSizeAtom),
    lineHeight: get(lineHeightAtom),
    fontWeight: get(fontWeightAtom),
  }),
  (get, set, newSettings: Typography) => {
    set(fontFamilyAtom, newSettings.fontFamily);
    set(fontSizeAtom, newSettings.fontSize);
    set(lineHeightAtom, newSettings.lineHeight);
    set(fontWeightAtom, newSettings.fontWeight);
  },
);
```

위와 같이 설정 값 각각을 atom으로 선언하고 다양한 조합을 만들 수 있습니다. 이로 인해 필요한 상태를 만들어서 컴포넌트에 맞게 사용할 수 있어 편리합니다. 컴포넌트 입장에서는 꼭 필요한 atom만 선택적으로 구독할 수 있어, 불필요한 리렌더링을 방지할 수 있다는 점도 장점입니다.


상태 변경 로직 설정 예시  
```ts
export const setIsSinglePageAtom = atom(
  null,
  async (get, set, newIsSinglePage: boolean) => {
    set(isSinglePageAtom, newIsSinglePage);
    const book = get(bookAtom);
    const participantId = get(participantIdAtom);
    if (!participantId || !book) return;
    book.rendition.spread(newIsSinglePage ? "none" : "auto");
    await updateIDBSettings(get(settingsAtom), participantId);
  },
);

export const setFontFamilyAtom = atom(
  null,
  async (get, set, newFontFamily: string | null) => {
    set(fontFamilyAtom, newFontFamily);
    const participantId = get(participantIdAtom);
    const book = get(bookAtom);
    if (!participantId || !book) return;
    const contents = book.rendition.getContents()[0];
    if (!contents) return;
    await updateCustomStyle(contents, {
      fontFamily: newFontFamily,
      fontSize: get(fontSizeAtom),
      fontWeight: get(fontWeightAtom),
      lineHeight: get(lineHeightAtom),
    });
    await updateIDBSettings(get(settingsAtom), participantId);
  },
);
```
같은 설정에 대한 상태값이지만 상태 변경할 때 부가 작업이 필요하며 수행할 동작이 매우 상이합니다. 이런 경우 atom 별로 세세하게 관리할 수 있어 코드가 깔끔해집니다.

#### 3. 리렌더링

각 atom이 독립적으로 구독되므로, 하나의 상태 변경이 전체 리렌더링으로 이어지지 않습니다.
필요한 컴포넌트만 해당 atom의 상태가 변경될 때 리렌더링되어 성능이 향상됩니다.

#### 4. 코드 간결성

Context Provider 설정이나 복잡한 훅 호출 없이 간단히 atom을 생성하고 사용하기 때문에 코드가 훨씬 간결해집니다.

#### 5. 작은 크기의 라이브러리

Jotai는 작은 용량으로 빠른 성능을 제공하여 프로젝트에 부담을 주지 않습니다.

## 🎉 성과

1. File 12개, Folder 3개, code 350 줄 감소
2. 리렌더링 50% 감소


- prop drilling 문제 완벽 해소
atom 단위로 상태를 관리하며 컴포넌트 간 불필요한 props 전달 없이 상태 공유가 가능해졌습니다.

- 리렌더링 최적화로 성능 향상
컴포넌트는 자신이 구독한 atom 상태 변경에만 반응하여, 불필요한 리렌더링을 줄일 수 있었습니다.

- 코드 가독성 및 유지보수성 개선
Context 대비 보일러플레이트가 줄고, 상태 변경 로직이 atom 내부에 명확하게 분리되어 유지보수가 쉬워졌습니다.

- 상태 격리 및 메모리 효율성 향상
페이지 단위 상태 격리가 가능해 필요 없는 상태가 메모리에 남아있지 않도록 관리할 수 있었습니다.

- 유연한 상태 조합 및 관리
atom 조합 기능을 활용해 복잡한 상태도 손쉽게 다룰 수 있게 되었습니다.

물론입니다! 위 내용을 바탕으로 자연스럽게 이어지는 요약 파트를 아래와 같이 작성해보았습니다:

## ✅ 요약

기존에는 React Context를 통해 전역 상태 관리를 수행했지만, 보일러플레이트 증가와 불필요한 리렌더링 문제로 인해 한계를 느꼈습니다. 이를 해결하고자 **atom 단위로 상태를 관리할 수 있는 Jotai**를 도입하게 되었습니다.

Jotai는 필요한 위치에서 필요한 만큼만 상태를 선언하고 사용할 수 있어 **페이지 단위로 상태를 격리**하기에 매우 적합합니다. 또한 상태 단위를 작게 쪼갤 수 있어 **성능 최적화와 유지보수성** 측면에서도 유리합니다.



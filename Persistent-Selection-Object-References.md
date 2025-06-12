## Fixing React’s Re-render Failures Caused by Unchanging Selection References with Derived atoms

작성자: 채종민

## ⚠️ 문제

텍스트 선택([Selection](https://github.com/Bookiwi-hub/bookiwi-frontend/wiki/Selection-WEB-API)) 정보를 Jotai를 이용해 상태로 저장했습니다. 그런데 새로운 텍스트를 선택했을 때 리렌더링이 발생하지 않는 버그가 발생했습니다.

## 🧐 문제원인

### 불변하는 Selection 객체 참조값
Selection 객체는 브라우저가 관리하는 단일 객체이며, 여러 번 호출해도 같은 객체의 참조값(주소)이 반환됩니다. 즉 Selection 객체의 참조값(메모리 주소)은 window.getSelection()을 여러 번 호출해도 변하지 않습니다. 이 객체의 내부 상태(예: anchorNode, focusNode 등)만 변경될 수 있습니다.

### 리렌더링 조건

Jotai의 atom은 참조형 데이터(예: Selection 객체)를 상태로 저장할 경우, 내부적으로 객체의 참조를 비교해 변경 여부를 판단합니다. 따라서 **동일한 참조값(selection)**이 들어오면, 컴포넌트는 리렌더링되지 않습니다.


## 💡 해결방법: 참조값 변경

리렌더링을 유도하려면, Selection 객체를 새로운 객체로 감싸거나 변경된 참조로 전달해야 합니다.

## 🛒 후보1: useStae를 활용한 방법

```ts
const selectionAtom = atom<Selection>();

const useTextSelect = () => {
  const setSelection = useSetAtom(selectionAtom);
  const [, render] = useState({});
  ...

      if (hasSelection(selection)) {
        render({}); // 강제 리렌더링
        setSelection(selection);
      }
    });
  };
...
```

### 🙅 문제점

useState를 사용기 때문에 리렌더링 최적화가 되지 않았습니다. 컴포넌트 내에서 상태 값을 실제로 사용하지 않더라도, useState의 상태 변경 함수(setState)를 호출하면 React는 무조건 컴포넌트를 리렌더링합니다. 따라서 상태를 사용하지 않고 변경만 하는 방식은 불필요한 리렌더링을 초래하여 최적화에 부적합합니다.


## 🛒 후보2: 객체 타입으로 변경

```ts

// 객체로 감싸기
export const selectionAtom = atom<{ selection: Selection }>();

const useTextSelect = () => {
  const setSelection = useSetAtom(selectionAtom);
  const [, render] = useState({});
  ...

      if (hasSelection(selection)) {
        // 새 객체를 만들어 참조값을 변경
        setSelection({selection});
      }
    });
  };
...
```

### 🙅 문제점

사용하는 곳에서 구조분해 필요 → 코드 길어지고 가독성 저하

```ts
const selectionAtomValue = useAtomValue(selectionAtom);
const selection = selectionAtomValue?.selection;
```


## ✨ 궁극적 해결: 파생 아톰(Derived Atom) 사용

```ts
// 내부 상태를 위한 객체 atom
const selectionObjectAtom = atom<{ selection: Selection | null } | null>(
  null,
);

// 실제 사용될 파생 atom
const selectionAtom = atom<Selection | null, [Selection | null], void>(
  (get) => {
    const selectionObject = get(selectionObjectAtom);
    return selectionObject?.selection ?? null;
  },
  (get, set, selection: Selection | null) => {
    set(selectionObjectAtom, { selection });
  },
);
```
### 장점

이 방식을 사용하면 외부에서 사용할 때는 깔끔한 API로 Selection 객체만 다루면서, 내부적으로는 매번 새로운 객체를 만들어 참조 변경을 보장할 수 있습니다.


- 내부적으로 참조값이 바뀌므로 리렌더링이 잘 일어납니다.
- Jotai의 파생 atom 기능을 활용해 캡슐화와 최적화를 동시에 달성할 수 있습니다.

### 사용 예시

```ts
export const selectionAtom = atom<Selection>();

const useTextSelect = () => {
  const setSelection = useSetAtom(selectionAtom);
  const [, render] = useState({});
  ...

      if (hasSelection(selection)) {
        setSelection(selection);
      }
    });
  };
...
```

```ts
const [selection, setSelection] = useAtom(selectionAtom);
const selection = useAtomValue(selectionAtom);
```



## 📝 문제 및 요약

- 브라우저의 `Selection` 객체는 내부 상태는 변해도 참조값(메모리 주소)은 변하지 않았다.  
- **참조값이 같으면 리렌더링이 발생하지 않는다.

| 방법            | 장점                                | 단점                          |
|-----------------|-----------------------------------|-------------------------------|
| `useState` 활용  | 간단하게 강제 리렌더링 가능          | 불필요한 리렌더링 빈발, 성능 저하 가능성 |
| 객체로 감싸기   | 참조값 변경으로 리렌더링 유도 가능    | 상태 접근 시 구조분해 필요, 코드가 다소 복잡해짐 |
| **파생 아톰** | 내부 참조 변경과 외부 깔끔한 API 제공 | 가장 깔끔하고 최적화된 방식              |




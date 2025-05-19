
# Optimizing a Slider with Throttling and Memoization

작성자: 채종민

## ⚠️ 문제

Slider를 통해 페이지를 이동할 때 느리고 버벅거리는 현상이 발생하여 사용자 경험이 저하되고 있다.

![slider](https://github.com/user-attachments/assets/6a8be77f-5231-4c63-9c51-32fce46497fd)

## 🧐 문제 원인

Slider를 움직일 때마다 아래 코드가 실행되어 렌더링이 과도하게 발생한다.

```tsx
const handleChangeSlider = (value: number[]) => {
  if (!book || !value[0]) return;
  const cfi = book.locations.cfiFromPercentage(value[0] / 100);
  book.rendition.display(cfi);
};
```

```tsx
<Slider onValueChange={handleChangeSlider} />
```

`onValueChange` 이벤트가 발생할 때마다 `rendition.display()`가 계속 호출되어 성능 이슈가 발생하는 것이다.


## 😎 해결책

Slider의 `onChange` 함수에 **Throttling**을 적용하고, 컴포넌트 리렌더링 시에도 클로저가 유지되도록 **Memoization**을 적용한다.


## ⏱️ Throttling

### Throttling이란?

함수를 일정 시간 간격으로만 실행되도록 제한하는 기법이다.  
빠르게 반복 호출되는 함수의 실행 횟수를 줄여 성능 저하를 방지할 수 있다.

### Throttling을 선택한 이유

- `Slider`는 사용자가 빠르게 움직일 수 있는 UI 컴포넌트이다.
- 그에 따라 이벤트가 과도하게 발생하므로, 호출 빈도를 제한할 필요가 있다.
- 단일 입력만 처리하면 되는 `Slider`의 특성상 Throttling이 적합하다.

---

## 🛠️ Throttle 함수 구현

```ts
export const throttle = <T extends (...args: any[]) => any>(
  func: T,
  wait: number,
): ((...args: Parameters<T>) => void) => {
  let isThrottled = false;
  let lastArgs: Parameters<T> | null = null;

  return (...args: Parameters<T>) => {
    if (isThrottled) {
      lastArgs = args;
      return;
    }

    func(...args);
    isThrottled = true;

    setTimeout(() => {
      isThrottled = false;
      if (lastArgs) {
        func(...lastArgs);
        lastArgs = null;
      }
    }, wait);
  };
};
```

### 예시

```ts
const throttledScroll = throttle(() => {
  updateScrollPosition();
}, 300);

window.addEventListener('scroll', throttledScroll);
```

## ⚛️ React 컴포넌트에서의 문제

### 문제 코드

```tsx
const handleChangeSlider = throttle((value: number[]) => {
  if (!book || !value[0]) return;
  const cfi = book.locations.cfiFromPercentage(value[0] / 100);
  book.rendition.display(cfi);
}, 200);
```

컴포넌트가 리렌더링될 때마다 `throttle()`이 새로 호출되어 클로저가 초기화된다.  
이는 `isThrottled`와 `lastArgs` 상태를 잃어버리므로, 쓰로틀링이 정상 동작하지 않는다.


## 💡 해결 방법: Memoization

`useMemo()`를 사용해 `throttle()`을 한 번만 생성되도록 한다.

```tsx
const throttledDisplay = useMemo(() => {
  if (!book) return null;
  return throttle((value: number) => {
    if (!book || !value) return;
    const cfi = book.locations.cfiFromPercentage(value / 100);
    book.rendition.display(cfi);
  }, 200);
}, [book]);

const handleChangeSlider = (value: number[]) => {
  if (throttledDisplay) throttledDisplay(value[0]);
};
```

## 🎉 결과

- Slider 이동 시 성능 저하 없이 부드럽게 동작
- 불필요한 렌더링 방지
- UX 개선


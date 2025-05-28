# Data Inconsistency Caused by Tanstack Router Caching

작성자: 채종민

## ⚠️ 문제

![cache](https://github.com/user-attachments/assets/0627ea2d-bfd0-4cfa-99e3-6b22d72a1c2b)

키위를 생성한 후 다른 페이지로 이동했다가 다시 돌아오면, 이전 결과가 그대로 보인다.

## 🧐 문제원인

키위 생성에 성공하면 상태가 업데이트되어 화면에 반영된다.
하지만 다른 페이지로 이동한 뒤 다시 돌아오면, 이전의 결과가 그대로 남아 있다.
이는 Tanstack Router의 로더가 데이터를 캐시하고 그 캐시된 데이터를 재사용하기 때문이다.

```ts
export const Route = createFileRoute("/my-kiwis/")({
  loader: async () => {
    const kiwi = await getKiwisFromIndexedDB();
    return kiwi;
  },
  head: () => ({
    meta: [
      {
        title: "Bookiwi | 내 키위 컬렉션",
      },
    ],
  }),
  component: MyKiwisPage,
});

```



## 💡 해결방법: 라우터 로더 무효화

키위 생성이 완료된 후, 라우터의 로더를 무효화(invalidate) 하여 데이터를 다시 불러오게 한다.

## ✨적용

```ts
import { useRouter } from "@tanstack/react-router";

function CreateKiwiModalDialog({ open, setOpen }: ModalProps) {
  const router = useRouter();
  ...
  const handleSubmit = async () => {
   ... 
   // 새 키위 생성 성공
   await router.invalidate();
  
  }


}

```

## 📝 요약

* **문제**: 키위를 생성한 후 다른 페이지로 이동했다가 다시 돌아오면, 캐시된 이전 데이터가 보여짐
* **원인**: Tanstack Router의 `loader`가 데이터를 캐시하고 이를 재사용하기 때문
* **해결책**: 키위 생성 성공 후 `router.invalidate()`를 호출하여 해당 경로의 데이터를 다시 로드함
* **결과**: 사용자가 항상 최신 데이터를 확인할 수 있도록 보장함



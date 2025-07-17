# 🚫 Supabase Storage 파일 삭제 실패: URL에서 잘못된 파일 경로 추출 문제 해결하기

**작성자: 채종민**



## ⚠️ 문제

Supabase Storage에 있는 EPUB 파일과 커버 이미지를 삭제하는 과정에서 오류가 발생했습니다.


## 🧐 문제 원인

사용자로부터 전달받은 Supabase Storage의 URL에서 파일 경로를 추출하는 과정에 문제가 있었습니다.

Supabase Storage의 URL은 다음과 같은 형태입니다:

```
https://project-ref.supabase.co/storage/v1/object/public/bucket-name/file-path
```

예를 들어, 파일명이 `beyond good and evil.epub`이라면 Supabase는 아래와 같은 URL을 제공합니다:

```
https://project-ref.supabase.co/storage/v1/object/public/epub/beyond%20good%20and%20evil.epub
```

하지만 Supabase에 실제로 저장된 파일 이름은 업로드 시점에 리네이밍된 다음과 같은 형태입니다:

```
beyond good and evil-1752558871238-3wvskf.epub
```

즉, 사용자가 가진 URL만으로는 실제 Supabase 내부에 저장된 정확한 filePath를 유추할 수 없고, 이로 인해 삭제 요청이 실패합니다.


## 😎 해결책: `decodeURIComponent` 적용하기

### `decodeURIComponent`란?

`decodeURIComponent()`는 브라우저에서 URL 인코딩된 문자열을 디코딩해주는 JavaScript 내장 함수입니다.
예를 들어, `%20`은 공백(스페이스) 문자로 디코딩됩니다.

```ts
decodeURIComponent("beyond%20good%20and%20evil.epub")
// 결과: "beyond good and evil.epub"
```

이 함수를 통해 인코딩된 URL 경로를 읽을 수 있는 형태로 변환할 수 있습니다.


### 최종코드

```ts
export const extractFilePathFromUrl = (
  url: string,
  bucketName: string,
): string | null => {
  try {
    const urlObj = new URL(url);
    const pathParts = urlObj.pathname.split("/");

    const publicIndex = pathParts.findIndex((part) => part === "public");
    const bucketIndex = pathParts.findIndex((part) => part === bucketName);

    let filePath: string | null = null;

    if (publicIndex !== -1 && bucketIndex !== -1 && bucketIndex > publicIndex) {
      // bucketName 이후의 모든 경로를 합쳐 파일 경로로 사용
      filePath = pathParts.slice(bucketIndex + 1).join("/");
    } else {
      // fallback: URL의 마지막 요소를 파일명으로 간주
      filePath = pathParts[pathParts.length - 1] || null;
    }

    if (filePath) {
      try {
        return decodeURIComponent(filePath);
      } catch (decodeError) {
        console.error("URL 디코딩 실패:", decodeError);
        return filePath; // 디코딩 실패 시 원본 그대로 반환
      }
    }

    return null;
  } catch (error) {
    console.error("파일 경로 추출 실패:", error);
    return null;
  }
};
```


## 🤩 요약

* Supabase Storage에서 파일 삭제 시 URL에서 올바른 file path를 추출하지 못해 오류 발생.
* 사용자로부터 전달받은 URL은 %20 등으로 인코딩되어 있고, 업로드 시 리네이밍된 파일 이름과 다르다.
* 이를 해결하기 위해 `decodeURIComponent`를 활용하여 URL에서 정확한 파일 경로를 추출.


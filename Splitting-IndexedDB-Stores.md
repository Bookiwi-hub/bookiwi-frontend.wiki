# Solving Overfetching in IndexedDB by Splitting Object Stores

작성자: 채종민

## ❓ 문제

indexed DB에서 데이터를 가져올 때 **오버패칭** 문제가 발생했습니다.

### 오버패칭이란?

필요한 정보만 가져오면 되는데도, 관련 없는 데이터까지 함께 불러오는 현상입니다.

### 문제 상황

- 키위에 대한 정보만 받아오면 될 때에도 epub 파일까지 불러옴.
- 참가자의 독서 기록만 업데이트해도 되는데, 키위 전체 정보를 불러와 새로 저장해야 함

## 🔍 문제 원인

**1.IndexedDB의 제한된 쿼리 기능**  
**2.단일 Object Store 구조**  

IndexedDB는 세밀한 쿼리 기능을 제공하진 않는데, 모든 데이터를 하나의 store(Kiwi)에 저장했기 때문에 발생했습니다.

```ts
interface Kiwi {
  id: string;
  name: string;
  description: string;
  ... 
  // 키위 관련 정보들...
  ...
  file: File; // epub 파일
  participants: { // 참가자 정보
    id: string;
    ... 
    settings: {
      isSinglePage: boolean;
      fontFamily: string | null;
      fontSize: number | null;
      lineHeight: number | null;
      fontWeight: number | null;
    };
    record: {
      currentCfi: string | null;
      percentage: number | null;
      bookmarks: { cfi: string; createdAt: string }[];
    };
    lastActivityAt: string;
  }[];
}
```

### 특정 필드만 가져오는 기능을 제공하지 않는다.

indexed DB는 이렇게 일부만을 가져오는 기능을 제공하지 않기 때문에 모든 필드를 전부 가져와야 합니다. 

예를 들어, `my-kiwis` 페이지에서는 키위 리스트를 나열하고 관련 정보를 보여준다. 그러므로 무거운 epub 파일을 불러올 필요가 없음에도 불러와야 했습니다.

이는 오버패칭으로 앱 성능에 악영향을 끼칠 수 있습니다.


### 스토어에 특정 필드만 업데이트 하는 기능을 제공하지 않는다.

indexed DB는 특정 필드만 수정하는 기능을 제공하지 않기 때문에  제공하지 않기 때문에 모든 필드를 전부 가져와야 합니다.
 
예를 들어, 책을 읽는 중에 settings 필드를 업데이트 하려고 한다면 레코드 전체를 새로 생성해서 넣어줘야만 합니다. 그러므로 settings를 바꾸기 위해 키위 전체에 대한 데이터를 다시 불러와서 새 객체를 만들어 put 요청을 해야했습니다. 이는 요청 횟수도 늘어나고 오버패칭이 발생합니다.  

이는 앱 성능에 악영향을 줄 수 있습니다.



## 💡 해결 방법: Object Store 분리

도메인 별로 Object Store를 분리해, 필요한 데이터만 효율적으로 조회하고 저장하도록 구조를 변경했습니다.

### `KiwiStore`

키위의 기본 정보만 저장

```ts
interface KiwiIDBData {
  id: string;
  name: string;
  description: string;
  maxParticipants: number;
  detailDescription: string;
  password: string | null;
  shareCode: string;
  createdAt: string;
  coverImage: Blob | null;
  bookMetadata: {
    title: string;
    author: string;
    publisher: string;
    toc: NavItem[];
  };
  epubId: string;
  adminId: string;
  participantIds: string[];
}
```

### `EpubStore`

epub 파일 관련 정보만 저장 

```ts
interface EpubIDBData {
  id: string;
  kiwiId: string;
  file: File;
  locations: string;
}
```
### 참가자 스토어

참가자 정보 및 설정만 저장 

```ts
interface ParticipantIDBData {
  id: string;
  kiwiId: string;
  userId: string;
  name: string;
  profileImage: string;
  color: string;
  settings: {
    isSinglePage: boolean;
    fontFamily: string | null;
    fontSize: number | null;
    lineHeight: number | null;
    fontWeight: number | null;
  };
  record: {
    currentCfi: string | null;
    percentage: number | null;
    bookmarks: { cfi: string; createdAt: string }[];
  };
  lastActivityAt: string;
}
```

각 스토어는 연결된 스토어의 id 값을 참조해 index나 id 값으로 쉽게 연계할 수 있도록 했다.



## ✨ 성과

### 오버패칭 최소화
- `my-kiwis` 키위 리스트 페이지에서는 kiwiStore만 패칭
- 파일이 필요한 곳에서만 epubStore 사용

### 효울적인 업데이트
- 책 읽는 중에는 participantStore만 사용

### 유지보수성 향상
- 저장소가 역할별로 명확하게 분리 → 코드 유지보수성 향상


## ✍️ 요약
IndexedDB 하나의 스토어에 모든 데이터를 넣으면 필요한 정보만 가져오거나 일부만 수정하기 어려워 오버패칭 문제가 발생합니다. 이를 해결하기 위해 데이터를 역할별로 나눠 여러 스토어에 분리 저장하면, 필요한 데이터만 읽고 쓸 수 있어 성능을 개선할 수 있습니다.
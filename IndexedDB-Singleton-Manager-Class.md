# IndexedDB with a Singleton Manager Class

작성자: 채종민

## ⚠️문제 상황

- 사용자는 **오프라인 상태에서도 책을 읽을 수 있어야 한다**.
- 그러나 현재 **백엔드 서버가 구현되지 않아**, 우선적으로 클라이언트 기반의 **이북 리더기 MVP를 개발**해야 한다.

### 💡 해결 방법: IndexedDB 

네트워크 통신 없이 사용 할 수 있는 데이터베이스인 IndexedDB 사용 결정.

#### IndexedDB란?

IndexedDB는 브라우저에서 제공하는 **비동기 기반의 NoSQL 데이터베이스**입니다.  
다음과 같은 특징이 있어 오프라인 환경에 적합합니다:

- 네트워크 없이도 데이터 저장/조회 가능
- 구조화된 데이터를 저장할 수 있음 (객체 저장 가능)
- 대용량 데이터도 무리 없이 처리 가능

따라서, 클라이언트 로컬에 데이터를 저장할 수 있는 **IndexedDB를 도입**하기로 결정.





## ⚠️문제 상황2

- IndexedDB API는 **코드가 길고 복잡**해, 컴포넌트 내에서 직접 사용하면 유지보수가 어려움.
- 여러 컴포넌트에서 사용 시 **여러 개의 인스턴스가 생성될 우려**가 있었다.

### 💡 해결 방법: Manager Class & 싱글톤 패턴

- IndexedDB의 모든 동작을 캡슐화한 **`IndexedDBManager` 클래스를 생성**한다.
- 해당 클래스의 인스턴스를 생성하고 import해 사용하는 방식의 **싱글톤 패턴**으로 관리한다.

이를 통해 로직을 중앙 집중화하고, **사용을 간결하게 추상화**할 수 있었다.


## ✨ 구현

### IndexedDBManager 

```ts

// managers/indedex-db.ts

class IndexedDBManager {
  private db: IDBDatabase | null = null;
  ...

  constructor(config) {
    if (!indexedDB) {
      throw new IndexDBError("IndexedDB is not supported");
    }
    ...
    // IndexedDB 데이터베이스 인스턴스 생성
   }
   
   // 메소드들
   async transaction<T>( ...

   async add(...
   
   async put<T>(

   async get<T>(...

   async remove(...

   async clear(...

   async getAll<T>(...
   
   async getAllKeys(...

   async count(...

   async getByIndex<T>(...

   async forEach<T>(...
   
   async withCursor<T>(...

...
}
  

const idb = new IndexedDBManager(config);

export default idb;

```

### 사용 예시

```tsx
import idb from "#/managers/indexed-db";

  // 새 키위 + 새 책 생성
  ...

  await idb.add("kiwis", kiwiDB);
  await idb.add("bookData", bookData);

```

## ✅ 성과

- 책 파일을 로컬에서 받아 사용할 수 있게 되었다.
- 약 100줄의 코드를 2줄로 단순화 함

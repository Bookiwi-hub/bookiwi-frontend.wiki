# Solving "Database Not Initialized" in IndexedDB with Promises

작성자: 채종민

## ⚠️ 문제

IndexedDB가 완전히 초기화되기 전에 트랜잭션이 실행되면서 "Database Not Initialized" 에러가 발생했다.

예를 들어 아래 코드에서 transaction() 메소드가 호출되었을 때, 아직 indexedDB.open()의 onsuccess 콜백이 실행되지 않아 this.db가 null 상태였기 때문에 오류가 발생했다.
```ts

// managers/indedex-db.ts

class IndexedDBManager {
  private db: IDBDatabase | null = null;
  ...

  constructor(config) {
    ...
    // IndexedDB 데이터베이스 인스턴스 생성해 연다.
    const request = indexedDB.open(config.name, config.version);
    request.onsuccess = (event) => {
        this.db = (event.target as IDBOpenDBRequest).result;
    };
   }
   
   // 메소드들
  async transaction<T>(
    storeName: string,
    mode: IDBTransactionMode,
    callback: (store: IDBObjectStore) => IDBRequest<T>,
  ): Promise<T> {
    try {
      // 오류 발생!
      if (!this.db) {
        throw new IndexDBError("Database is not initialized");
      }
      const tx = this.db.transaction(storeName, mode);

   async add(...
  
   async get<T>(...
   ....
...
}
  

const idb = new IndexedDBManager(config);

export default idb;

```


## 💡 해결책

db가 완전히 초기화됐는지를 추적할 수 있도록 initPromise라는 Promise 타입의 프로퍼티를 만들어, 생성자에서 데이터베이스가 성공적으로 열린 시점에 resolve되도록 설정한다.

그 후, transaction() 등의 메소드에서 initPromise가 resolve될 때까지 대기한 다음에 트랜잭션을 실행하게 하면, 초기화 전에 발생하는 에러를 방지할 수 있다.


## ✨ 적용

```ts
class IndexedDBManager {
  private db: IDBDatabase | null = null;
  private initPromise: Promise<void>;
  ...

  constructor(config) {
    ...
    // IndexedDB 데이터베이스 인스턴스 생성해 연다.
    this.initPromise = new Promise((resolve, reject) => {
      const request = indexedDB.open(config.name, config.version);

      request.onsuccess = (event) => {
          this.db = (event.target as IDBOpenDBRequest).result;
          resolve();
      };
    }
    
   }
   
   // 메소드들
  async transaction<T>(
    storeName: string,
    mode: IDBTransactionMode,
    callback: (store: IDBObjectStore) => IDBRequest<T>,
  ): Promise<T> {
    try {
      // 데이터베이스 초기화 완료까지 대기
      await this.waitForInit();
      ....
      const tx = this.db.transaction(storeName, mode);

   async add(...
  
   async get<T>(...
   ....
...
}
  

const idb = new IndexedDBManager(config);

export default idb;

```



## 🤩 요약


IndexedDB는 비동기적으로 초기화되므로, db 인스턴스가 준비되기 전에 접근하려 하면 오류가 발생한다.

이 문제를 방지하려면 초기화가 완료될 때까지 기다리는 로직이 필요하다.

initPromise를 이용해 데이터베이스 초기화 완료 시점을 보장할 수 있다.

이를 통해 안정적인 트랜잭션 실행이 가능해진다.
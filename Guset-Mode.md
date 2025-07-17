# 로그인 없이 체험하는 게스트 모드


## ⚠️문제

Bookiwi는 로그인 한 후에만 이용할 수 있는 어플리케이션입니다. 
왜냐하면 특정 계정으로 소셜 이북 리더기 방인 키위에 입장해서 하이라이트를 남기고 코멘트를 남겨야하기 때문입니다.  
그러나 로그인하기 전에는 Bookiwi를 사용해 볼 수 없는 건 아래와 같은 문제를 발생 시킵니다.

1. 새로운 어플리케이션을 사용하기 위해 회원가입을 해야하는 것이 부담스러움
2. 로그인 과정이 귀찮아서 사용해 보고 싶은 의욕이 사라짐

## 💡 해결 방법: Guest Mode

로그인 없이 체험할 수 있는 Guest Mode를 만든다.

### 요구사항

- 게스트 모드로 로그인할 수 있는 버튼
- 게스트 모드로 로그인 한 경우 창을 닫으면 로그인이 플려야 한다.
- 게스트 모드인지를 판단할 수 있어야 한다.
- 게스트 모드의 데이터는 한 번 사용하고 사라질 정보이기 때문에 원격 데이터베이스에 저장하지 않는다.
- 게스트 모드로 들어온 경우 소셜 이북 리더기를 체험할 수 있는 키위를 제공.
- 일반 로그인 유저와 동일한 독서 경험을 제공해야 함
- 게스트 모드는 키위를 만들거나 공유받을 수 없다.

## 💡구현 아이디어

### 세션 로그인

<img width="583" height="455" alt="image" src="https://github.com/user-attachments/assets/49c44042-94fe-4606-9ce0-685b1afdadef" />


#### 로그인이 부담스러운 사용자에게 귀여운 디자인으로 게스트 모드로 유인합니다.  
 ✅  게스트 모드로 로그인할 수 있는 버튼  
#### 임시 사용자 정보를 세션에 저장하여 창을 닫을 경우 로그인이 해제되게 합니다.  
 ✅ 게스트 모드로 로그인 한 경우 창을 닫으면 로그인이 플려야 한다.  
#### 세션에 저장된 정보가 있으면 게스트 모드로 판단합니다.  
 ✅ 게스트 모드인지를 판단할 수 있어야 한다.  

### IndexedDB

<img width="318" height="345" alt="image" src="https://github.com/user-attachments/assets/f9cd0631-d341-47f9-910c-3505099aa0f8" />

#### IndexedDB에 사용해 체험을 위한 키위를 저장
 ✅ 게스트 모드로 들어온 경우 소셜 이북 리더기를 체험할 수 있는 키위를 제공.

<img width="308" height="440" alt="image" src="https://github.com/user-attachments/assets/f0f3dff5-b5b5-4d34-9501-3313e946baf4" />


#### 하이라이트, 댓글, 북마크를 IndexedDB에 저장
 ✅ 게스트 모드의 데이터는 한 번 사용하고 사라질 정보이기 때문에 원격 데이터베이스에 저장하지 않는다.
 ✅ 로그인 유저와 동일한 독서 경험을 제공해야 함

### Handle Exeption

<img width="522" height="112" alt="image" src="https://github.com/user-attachments/assets/510d7806-e662-411f-9036-30bb058a6a15" />

#### 키위 만들기 또는 가져오기 버튼을 눌렀을 때 Toast 에러를 띄운다.
 ✅ 게스트 모드는 키위를 만들거나 공유받을 수 없다.


## 🔧 구현

### UserManager
```ts
class UserManager {
  private currentUser: User | null = null;

  private readonly GUEST_SESSION_KEY = "bookiwi_guest_user";

  loginAsGuestMode(user: User) {
    sessionStorage.setItem(this.GUEST_SESSION_KEY, JSON.stringify(user));
    this.currentUser = user;
  }

  private logoutAsGuestMode() {
    sessionStorage.removeItem(this.GUEST_SESSION_KEY);
    this.currentUser = null;
  }

  private getGuestFromSession(): User | null {
    try {
      const guestData = sessionStorage.getItem(this.GUEST_SESSION_KEY);
      return guestData ? JSON.parse(guestData) : null;
    } catch {
      return null;
    }
  }

  async isLoggedIn() {
    // 먼저 세션에서 게스트 정보 확인
    const guestUser = this.getGuestFromSession();
    if (guestUser) {
      this.currentUser = guestUser;
      return true;
    }

    // 게스트가 아니면 일반 사용자 인증 확인
    try {
      this.currentUser = await supabaseManager.auth.getUser();
      return true;
    } catch {
      return false;
    }
  }

  get user() {
    return this.currentUser;
  }

  get userId() {
    return this.currentUser?.id;
  }

  get isGuest() {
    return !!this.getGuestFromSession();
  }

  async logout() {
    const guestUser = this.getGuestFromSession();
    if (guestUser) {
      this.logoutAsGuestMode();
    } else {
      await supabaseManager.auth.signOut();
      this.currentUser = null;
    }
  }
}
```

API

```ts
export const addHighlight = async (newHighlight: NewHighlight) => {
  try {
    if (userManager.isGuest) {
      // indexedDB 저장
      const result = await addGuestHighlight(newHighlight);
      return result;
    }
    const result = await supabaseManager.reader.addHighlight(newHighlight);
    return result;
  } catch (error) {
    toast.error("하이라이트 추가에 실패했습니다.");
    return { id: null };
  }
};

```


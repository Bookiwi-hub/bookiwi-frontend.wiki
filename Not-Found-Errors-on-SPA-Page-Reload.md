# Not Found Errors on SPA Page Reload 

작성자: 채종민

## 😤 문제

> “어떤 문제가 있었나요”

Netlify로 배포한 사이트에서 새로고침을 할 경우 Not Found가 뜬다.

## 🧐 문제 원인

> “문제 원인이 무엇인가요”

### SPA
북키위는 SPA(Single Page Application)이다.  
SPA는 하나의 html 파일(index.html)을 가지며 자바스크립트를 사용하여 클라이언트 측에서 동적으로 콘텐츠를 생성하고 업데이트 한다.

![image](https://github.com/user-attachments/assets/807ed4a1-fff1-4976-a024-582c804b1701)


### Not Found
새로고침 시 서버에 해당 페이지(예를 들어 book-room.html)를 요청하지만 해당 페이지는 존재하지 않아서 Not Found 오류가 발생한다.  

![image](https://github.com/user-attachments/assets/f9b1a53b-9034-421f-ada8-667aca4fbc4b)




## 😎 해결책

> “해결책은 무엇인가요”

### 아이디어
![image](https://github.com/user-attachments/assets/b1314223-6292-4624-b240-32e5461b6584)

모든 요청을 index.html로 리다이렉트한다.  
서버는 항상 메인 HTML 파일을 제공하고, 클라이언트가 현재 URL을 기반으로 적절한 화면을 렌더링할 수 있게 된다.


### 구현

프로젝트의 public 폴더에 _redirects 파일을 생성하고 다음 내용을 추가합니다:

/* /index.html 200

## 🤩 요약

![image](https://github.com/user-attachments/assets/5053980c-5d34-4501-90e9-27d28e694ed2)


# GPT API for AI Chat

작성자: 채종민

## ✨결과

<img width="50%" height="50%" alt="AI 채팅" src="https://github.com/user-attachments/assets/16c8c4d2-24ed-43c7-9b3e-ec546865892a" />


## ⚠️문제

독서 중 궁금한 점이 있거나 리서치가 필요한 경우 다른 창에 가서 검색하고 와야 한다.
이는 사용자의 독서 흐름을 깨어 집중력이 떨어지고 발생시키고 이로 인해서 사용자 경험은 저하된다.

## 💡 아이디어

북키위는 "독서의 즐거움"을 비전으로 가지고 있습니다.
이를 위해 다른 사람과 함께 독서하는 경험을 제공하는 소셜 기능을 도입했습니다.
즉 북키위에서는 감상과 공유를 한 곳에서 이루어집니다.
그러나 오늘날 사람들 일상에 긴밀하게 함께하는 존재가 있습니다.
바로 AI인데요. 박사 수준이라고 마케팅되는 AI와 함께 읽을 수 있다면 독서가 더 즐겁지 않을까요?
모르는 문장이 있거나 질문이 있을 때 질문 할 수도 있고, 의견을 물을 수도 있습니다.
이제 감상, 공유, 검색이 한 곳에서 이루어집니다.


## ✅요구사항


## 독서 중 언제든지 AI와 대화하기 편한 UI를 제공해야 한다.
- SplitView에 제공
- 코멘트 / Ai Chat을 탭으로 전환

## AI와 대화하고 싶은 문장을 드래그하여 Context에 집어 넣은 채 프롬프트를 넣을 수 있다.
- Tesxt Selection Menu에 버튼 추가(ctrl + I)
- 선택한 문장이 AI 채팅 상단에 표시해 준다.

## AI Chat
- GPT API 사용
- 대화 나누는 형식
- 응답 기다리는 동안 "생각 중" 메시지에 표시
- 응답 실패 시 다시 시도 버튼 메시지에 표시


## 💎 구현

### STEP 1

[OpenAI API KEY](https://platform.openai.com/api-keys)

위 링크에서 OpenAI API KEY를 발급 받는다.
당연히 이 키는 오픈되어선 안 된다.

### SETP 2

[Open API models](https://platform.openai.com/docs/models)

위에서 사용할 모델을 고른 후, 
`https://api.openai.com/v1/models`
이 주소로 요청을 보냅니다.

요청 보낼 때 HTTP Bearer authentication에 API KEY가 필요합니다.

예시
```
curl https://api.openai.com/v1/responses \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -d '{
    "model": "gpt-4.1",
    "input": "Tell me a three sentence bedtime story about a unicorn."
  }'

```

### 코드

```ts
  const response = await fetch("https://api.openai.com/v1/chat/completions", {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      Authorization: `Bearer ${apiKey}`,
    },
    body: JSON.stringify({
      model: "gpt-5-nano",
      messages,
    }),
    abortSignal,
  });
```

#### messages
여기서 messages는 아래와 같이 role과 content 프로퍼티 객체를 배열에 담아 넣어준다.

```ts
  { role: "user", content: userMessage }
  { role: "system", content: aiMessage}
```

#### abortSignal
응답 기다리는 중 취소할 수 있도록 abortController의 signal를 사용한다. 페이지를 나간다거나, SplitView를 닫는다거나, 다른 대화로 이동 시 활용된다.

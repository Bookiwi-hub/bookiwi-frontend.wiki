# React Native에서 이미지 사용하며 당황한 경험 기록 🖼💦

React Native를 처음 사용하면서 가장 기본적인 컴포넌트인 Image부터 사용 방식이 달라서 당황했다.

당황한 이유는, KiwiCard라는 간단한 컴포넌트를 만들며, props로 이미지 주소를 내려주고 mock 데이터로 로컬 이미지를 사용했는데

기존 React에서 사용하던 방식으로 하려고 하니 되지 않았기 때문이었다. 

## 👀 원인 분석
React Native에서는 로컬 이미지 사용 시 require()를 반드시 사용해야 하는데, require()는 문자열 변수를 받을 수 없고, 반드시 정적인 경로만 가능했다. 

```
// ❌ 동적 경로 - 작동 안 함
const imagePath = './assets/book.png';
<Image source={require(imagePath)} />

// ✅ 정적 경로 - 작동함
<Image source={require('./assets/book.png')} />
```

mock 데이터라 로컬 이미지를 썼지만, 실제로는 API에서 이미지 URL을 받아오게 될 예정이었다.

처음에는 require만 되면 URL은 어떻게 하지? 라는 의문이 들었지만…

공식 문서를 찾아보니 다행히도 uri 속성을 사용하면 URL도 지원된다는 사실을 알게 됐다.

그리고 props type으로는 rn에서 지원해주는 ImageSourcePropType을 사용해서 

키위 카드
```ts

import { Image, Text, ImageSourcePropType } from "react-native";

import {
  Card,
  CardContent,
  CardDescription,
  CardFooter,
  CardHeader,
  CardTitle,
} from "@/components/ui/card";

interface KiwiCardProps {
  image: ImageSourcePropType;
  title: string;
  description: string;
  participants: number;
  progress: number;
}

export default function KiwiCard({
  image,
  title,
  description,
  participants,
  progress,
}: KiwiCardProps) {
  return (
    <Card className="w-full max-w-64 h-80">
      <CardHeader>
        <CardTitle>{title}</CardTitle>
        <CardDescription>{description}</CardDescription>
      </CardHeader>
      <CardContent className="flex-1">
        <Image source={image} className="w-full h-full" resizeMode="cover" />
      </CardContent>
      <CardFooter>
        <Text>{participants}명 참여</Text>
        <Text>{progress}% 읽음</Text>
      </CardFooter>
    </Card>
  );
}
```

사용처
``` ts
 <KiwiCard
   image={require("../../../assets/images/book-cover-ex.png")}
   title="운수 나쁜 날"
   description="운수 나쁜 날 책 설명"
   participants={10}
   progress={50}
 />
```
이렇게도 가능하다는 점을 알게 되었다.

별거 아니지만 이제 react-native 시작한 기념으루 ~_~ 작성하게 되었습니다ㅎㅎ😘
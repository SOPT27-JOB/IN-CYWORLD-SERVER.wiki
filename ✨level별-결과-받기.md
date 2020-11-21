
|메소드 | 경로 | 설명 |
|------------| -------|-----------|
| GET | /result/:levelNum  | 레벨 별 결과 화면 |
* level별 결과 받기
* levelNum은 사용자의 레벨(유형 번호), 정수 값


## Request Header

```json
{
    "Content-Type": "application/json"
}
```

## Request Body

```json
None
```

#### ㅤ
## Response
### < Success >
```json
{
    "status": 200,
    "success": true,
    "message": "Request 성공",
    "data": {
        "id": 4,
        "imageUrl": "https://sopt-server-27.s3.ap-northeast-2.amazonaws.com/4.jpg",
        "videoUrl": "https://www.youtube.com/embed/YJCeL6gAPAU",
        "title" : "LV.4 우리가 GG 쳤어요..!",
        "guide": "(이걸 이렇게 맞춘다고? 그런데 그 일이 실제로 일어났습니다. 하라는 공부는 안하고 많이 놀았군요. 당신을 90년대생 밈 장인으로 인정합니다👍🏼)
이미 90년대생 밈 장인인 당신에게는 밈 고전, '귀 막고 당연하지'를 추천드릴게요. 영상을 보며 2000년대를 추억하긔~~"
    }
}
```

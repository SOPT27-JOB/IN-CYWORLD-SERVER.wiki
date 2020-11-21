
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
        "imageUrl": "http://placeimg.com/640/640",
        "videoUrl": "https://www.youtube.com/watch?v=mnbxbkuR51k&ab_channel=NAIN%EB%82%98%EC%9D%B8",
        "text": "만렙!"
    }
}
```

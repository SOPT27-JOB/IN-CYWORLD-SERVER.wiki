
|메소드 | 경로 | 설명 |
|------------| -------|-----------|
| GET | /:levelNum  | 레벨 별 결과 화면 |
* level별 결과 받기
* levelNum은 사용자의 레벨(유형 번호), 정수 값

### Request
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
    "message": "마니또 매칭 성공",
    "data": {
        "myManito": {
            "userIdx": 2,
            "id": "adka12df",
            "pwd": "bobae123",
            "name": "최상일",
            "gender": "남자",
            "profileMsg": "아~ 고기 먹고 싶다",
            "profileImg": "https://~.amazonaws.com/~.png"
        }
    }
}
```

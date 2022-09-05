# API 명세서 
<br>

## 1.회원
### 생성 (create)
<br><br><br>


# 2. 게시판
## 생성
```java
POST /board
```

#### Request

```javascript
{
  "userId" : "24"
  "title" : "게시판1",
  "content" : "안녕하세요 반갑습니다."
}
```
<br> 

#### Response <br>

* HEADERS
```
content-type  : application/json
Status Code : 200
```
* BODY (raw)
```
{
    "id": 17,
    "title": "제목1",
    "content": "본문1",
    "createDate": "2022-09-05T14:21:21.545397",
    "modifyDate": null,
    "user": {
        "id": 2,
        "login_Id": "matt2",
        "login_Pw": "1234",
        "nickname": "닉네임2"
    }
}
```


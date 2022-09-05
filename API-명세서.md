<br>

# 1.회원
## 회원가입
```java
POST /users
```
<br>

* Request

```javascript
{
    "loginId":"id_123",
    "pw":"1234",
    "nickname":"짱구"
}
```
<br>

* Response <br>

```
SUCCESS {"content-type" : "application/json", "Status Code" : "200"}
```
```
{
    "id": 17
}
```
<br><br>

## 로그인
```java
POST /login
```
<br>

* Request

```javascript
{
    "loginId":"id_123",
    "pw":1234
}
```
<br>

* Response <br>

```
SUCCESS {"content-type" : "application/json", "Status Code" : "200"}
```
```
{
    "userId": 19,
    "nickname": "짱구"
}
```
<br><br>

## 회원 조회
```java
GET /users
```
<br>

* Request

> none

<br>

* Response <br>

```
SUCCESS {"content-type" : "application/json", "Status Code" : "200"}
```
```
{
    "count": 2,
    "data": [
        {
            "id": 1,
            "login_Id": "askdf123",
            "login_Pw": "pw567",
            "nickname": "닉네임1"
        },
        {
            "id": 19,
            "login_Id": "id_123",
            "login_Pw": "1234",
            "nickname": "짱구"
        }
    ]
}
```
<br><br>
## 회원정보 수정
```java
PATCH /users
```
<br>

* Request

```javascript
{
    "userId":19,
    "nickname":"짱아"
}
```
<br>

* Response <br>

```
SUCCESS {"content-type" : "application/json", "Status Code" : "200"}
```
```
{
    "id": 19,
    "nickname": "짱아"
}
```
<br><br>
## 회원탈퇴
```java
DELETE /users
```
<br>

* Request

```javascript
{
    "loginId":"id_123",
    "pw":"1234"
}
```
<br>

* Response <br>

```
SUCCESS {"content-type" : "application/json", "Status Code" : "200"}
```
```
{
    "id": 19
}
```


# 2. 게시판
## 생성
```java
POST /board
```
<br>

* Request

```javascript
{
  "userId" : "24"
  "title" : "게시판1",
  "content" : "안녕하세요 반갑습니다."
}
```
<br>

* Response <br>

```
SUCCESS {"content-type" : "application/json", "Status Code" : "200"}
```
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
<br><br>

## 수정
```java
PATCH /board/{boardId}
```
<br>

* Request

```javascript
{
  "title" : "수정 제목1",
  "content" : "내용 수정하겠습니다~~"
}
```
<br>

* Response <br>

```
SUCCESS {"content-type" : "application/json", "Status Code" : "200"}
```
```
{
    "id": 15
}
```
<br><br>

## 삭제
```java
DELETE /board/{boardId}
```
<br>

* Request
> none
<br>

* Response <br>
```
SUCCESS {"content-type" : "application/json", "Status Code" : "200"}
```
```
{
    "id": 15
}
```
<br>

## 조회 - 게시판 전체 조회
```java
GET /board
```
<br>

* Request
> none
<br>

* Response <br>

```
SUCCESS {"content-type" : "application/json", "Status Code" : "200"}
```
```
{
   [
    {
        "id": 16,
        "title": "제목1",
        "content": "123456",
        "createDate": "2022-09-05T14:14:51.205895",
        "modifyDate": null,
        "userDto": {
            "id": 1
        }
    },
    {
        "id": 17,
        "title": "제목1",
        "content": "본문1",
        "createDate": "2022-09-05T14:21:21.545397",
        "modifyDate": null,
        "userDto": {
            "id": 2
        }
    }
  ]
}
```
<br><br>

## 조회 - 게시판 세부 내용 조회
```java
GET /board/{boardId}
```
<br>

* Request
> none
<br>

* Response <br>

```
SUCCESS {"content-type" : "application/json", "Status Code" : "200"}
{
    "id": 16,
    "userId": 1,
    "nickname": "닉네임1",
    "title": "헬린이 단백질 추천좀요",
    "content": "어떤 단백질 추천하세요?",
    "commentDtosList": [
        {
            "id": 18,
            "userId": 1,
            "nickname": "닉네임1",
            "content": "웨이프로틴을 추천합니다"
        }
    ]
}
```



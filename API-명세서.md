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
<br><br>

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
<br><br><br>
# 3. 댓글
## 댓글 저장
```java
POST /board/{boardId}
```
<br>

* Request

```javascript
{
    "userId":1,
    "content":"오 정말 좋은 글이네요"
}
```
<br>

* Response <br>

```
SUCCESS {"content-type" : "application/json", "Status Code" : "200"}
```
```
{
    "commentId": 20,
    "content": "오 정말 좋은 글이네요"
}
```
<br><br>
## 삭제
```java
DELETE /board/{boardId}/{commentId}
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
    "id": 20
}
```
<br><br>
## 수정
```java
PATCH /board/{boardId}/{commentId}
```
<br>

* Request

```javascript
{
    "content" : "댓글 수정할게요"
}
```
<br>

* Response <br>

```
SUCCESS {"content-type" : "application/json", "Status Code" : "200"}
```
```
{
    "id": 22
}
```
<br><br><br>
# 4. 운동 로그
## 운동 저장
```java
POST /calendar/{date}
```
<br>

* Request

```javascript
{
    "userId" : 1,
    "time" : "30:45",
    "list" : [
        {
            "content":" 벤치프레스",
            "detailLog":"20kg",
            "number":"20"
        },
        {
            "content":"데드리프트",
            "detailLog":"60kg",
            "number":"15"
        }
    ]
}
```
<br>

* Response <br>

```
SUCCESS {"content-type" : "application/json", "Status Code" : "200"}
```
```
{
    "userId": 1,
    "time": "30:45",
    "list": [
        {
            "content": " 벤치프레스",
            "detailLog": "20kg",
            "number": 20
        },
        {
            "content": "데드리프트",
            "detailLog": "60kg",
            "number": 15
        }
    ]
}
```
<br><br>

## day에 따른 하루 운동 기록 조회
```java
GET /calendar/{date}/{userId}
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
        "exerciseLogId": 27,
        "content": " 벤치프레스",
        "detailLog": "20kg",
        "number": 20,
        "date": 20220905,
        "time": "30:45"
    },
    {
        "exerciseLogId": 28,
        "content": "데드리프트",
        "detailLog": "60kg",
        "number": 15,
        "date": 20220905,
        "time": "30:45"
    }
]
}
```
<br><br> 

## 수정

```java
PATCH /calendar/{exerciseLogId}
```
<br>
* Request
```javascript
{
    "id" : 1,
    "content" : "벤치프레스 수정",
    "detailLog": "20kg",
    "number" : "20",
    "time" : "30:30",
    "date" : 20220905
}
```

* Response <br>

```
SUCCESS {"content-type" : "application/json", "Status Code" : "200"}
```
```
{
    "id" : 1
}
```

## 삭제

```java
DELETE /calendar/{exerciseLogId}
```
<br>
* Request
> none

<br>

* Response <br>

```
SUCCESS {"content-type" : "application/json", "Status Code" : "200"}
```
<br>

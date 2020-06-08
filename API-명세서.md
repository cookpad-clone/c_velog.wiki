# API 명세서

## 목차
[1] Users
1. [GET `/api/users/{userId}`](#사용자-가져오기)
2. [GET `/api/users`](#사용자-리스트-가져오기)
3. [POST `/api/users`](#사용자-회원가입)
4. [DELETE `/api/users/{userId}`](#사용자-회원탈퇴)


[2] Boards
1. [Get `/api/boards/{boardId}`](#게시물-가져오기)
2. [Get `/api/boards`](#게시물-리스트-가져오기)
3. [Get `/api/boards/{userId}`](#유저-게시물-리스트-가져오기)
4. [Get `/api/boards/{series}`](#시리즈-게시물-리스트-가져오기)
5. [Get `/api/boards/{tag}`](#태그-게시물-리스트-가져오기)
6. [Post `/api/boards`](#게시물-업로드)
7. [DELETE `/api/boards/{boardId}`](#게시글-삭제)

## 사용자 가져오기

| method | url |
| --- | --- |
| GET | `/api/users/{userId}` |

### Request cURL
* curl -X GET http://localhost/api/users/1

### Request

### Response
```json
{
  "data": {
    "name": "haha"
  }
}
```

## 사용자 리스트 가져오기

| method | url |
| --- | --- |
| GET | `/api/users` |

### Request cURL
* curl -X GET http://localhost/api/users

### Request


### Response
```json
{
  "data": [
    {
      "name": "haha"
    },
    {
      "name": "soso"
    }
  ]
}
```

## 사용자 회원가입

| method | url |
| --- | --- |
| POST | `/api/users` |

### Request cURL

```shell script
curl --location --request POST 'http://localhost:8080/api/users' \
--header 'Content-Type: application/json' \
--header 'Cookie: Cookie_4=value' \
--data-raw '{
  "name": "haha"
}'
```

### Request

```
{
  "name": "haha"
}
```

### Response
```
{
  exe
}
```

## 사용자 회원탈퇴

| method | url |
| --- | --- |
| DELETE | `/api/users/{userId}` |

## Request cURL

```shell script
curl --location --request DELETE 'http://localhost:8080/api/users/1'
```

### Request

### Response
```

## 게시물 가져오기

| method | url |
| --- | --- |
| GET| `/api/boards/{boardId}` |

## Request cURL

```shell script
curl --location --request GET 'http://localhost:8080/api/boards/1`
```

### Request

### Response
```json
{
  "data": [
    {
      "userId": "1"
    },
    {
      "content": "안녕하십니까 벨로그 주인장입니다."
    },
    {
      "serires":"시리즈1"
    },
    {
      "tag" : [{"name":"태그이름1"}, {"name":"태그이름2"}]
    },
  ]
}
```



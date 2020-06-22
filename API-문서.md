## 목록

### 로그인

- [로그인](#깃헙-로그인)



### 이슈

- [이슈 목록](#이슈-목록)
- [이슈 조회](#이슈-조회)
- [이슈 수정](#이슈-수정)
- [이슈 삭제](#이슈-삭제)



### 댓글

- [댓글 생성](#댓글-생성)
- [댓글 수정](#댓글-수정)
- [댓글 삭제](#댓글-삭제)





### 깃헙 로그인

- GET : `http://15.164.138.255/api/github-login`



---



### 이슈 목록

#### 요청

- GET : `http://15.164.138.255/api/issues`

#### 응답

```json
{
  "success": true,
  "response": [
    {
      "id": 9,
      "title": "이슈생성 테스트입니다",
      "isOpen": true,
      "author": {
        "userId": "sunny1234",
        "avatarUrl": "url"
      },
      "labels": [
        
      ],
      "createdTimeAt": "2020-06-22 12:32:12",
      "modifiedTimeAt": "2020-06-22 12:32:12"
    },
  ....
  ],
  "error": null
}
```



### 이슈 조회

#### 요청

- GET : `http://15.164.138.255/api/issues/id`
- `id` 는 issue의 id를 의미

#### 응답

```json
{
  "success": true,
  "response": {
    "id": 3,
    "title": "세번째 이슈입니다",
    "isOpen": true,
    "createdTimeAt": "2020-06-21 17:46:25",
    "modifiedTimeAt": "2020-06-21 17:46:25",
    "author": {
      "userId": "sunny1234",
      "avatarUrl": "url"
    },
    "comments": [
      
    ],
    "labels": [
      
    ]
  },
  "error": null
}
```



### 이슈 생성

#### 요청

- POST : `http://15.164.138.255/api/issues`

- body

  ```json
  {
      "title" : "제목",
      "contents" : "내용",
      "userId" : "아이디"
  }
  ```

  

#### 응답

- 생성된 이슈의`id`  반환

  ```json
  {
      "success": true,
      "response": {
          "id": 10
      },
      "error": null
  }
  ```



### 이슈 수정

#### 요청

- PUT : `http://15.164.138.255/api/issues/{id}`

- 해당 `id` 의 이슈 수정을 요청합니다.

- body

  ```json
  {
      "title" : "수정합니다1"
  }
  ```

  

#### 응답

```json
{
    "success": true,
    "response": true,
    "error": null
}
```



### 이슈 삭제

#### 요청

- DELETE : `http://15.164.138.255/api/issues/{id}`
- issue id를 기반으로 삭제(closed) 상태로 변경

#### 응답

```json
{
    "success": true,
    "response": true,
    "error": null
}
```



---



### 댓글 생성

#### 요청

- POST :`http://15.164.138.255/api/issues/{id}/comments`

- `{id}` 는 issue의 id를 의미

- body

  ```json
  {
      "contents" : "댓글 생성 2",
      "authorId" : "sunny1234"
  }
  ```

  - authorId는 향 후 없어질 예정 (Interceptor가 처리할 생각)



#### 응답

```json
{
    "success": true,
    "response": {
        "id": 7,
        "contents": "댓글 생성 2",
        "author": {
            "userId": "sunny1234",
            "avatarUrl": "url"
        },
        "createdTimeAt": "2020-06-22 15:02:58",
        "modifiedTimeAt": "2020-06-22 15:02:58"
    },
    "error": null
}
```



### 댓글 수정

#### 요청

- PUT : `http://15.164.138.255/api/comments/{id}`
- `{id}` 는 comments의 id

- body

  ```json
  {
      "contents" : "12번 댓글 수정해주세요"
  }
  ```



#### 응답

```json
{
    "success": true,
    "response": {
        "id": 3,
        "contents": "수정해주세요",
        "author": {
            "userId": "sunny1234",
            "avatarUrl": "url"
        },
        "createdTimeAt": "2020-06-21 17:46:25",
        "modifiedTimeAt": "2020-06-22 15:05:18"
    },
    "error": null
}
```



### 댓글 삭제

#### 응답

- DELETE : `http://15.164.138.255/api/comments/{id}`
- `{id}` 는 comments의 id



#### 응답

```json
{
    "success": true,
    "response": true,
    "error": null
}
```
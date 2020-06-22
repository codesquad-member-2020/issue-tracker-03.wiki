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



### 라벨

- [라벨 목록](#라벨-목록)
- [라벨 생성](#라벨-생성)
- [라벨 조회](#라벨-조회)
- [라벨 수정](#라벨-수정)
- [라벨 삭제](#라벨-삭제)



### 마일스톤

- [마일스톤 목록](#마일스톤-목록)
- [마일스톤 생성](#마일스톤-생성)
- [마일스톤 수정](#마일스톤-수정)
- [마일스톤 삭제](#마일스톤-삭제)



### 이슈 라벨

- [이슈 라벨 생성](#이슈에서-라벨-생성)
- [이슈 라벨 삭제](#이슈에서-라벨-삭제)



---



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

#### 요청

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



---

### 라벨 목록

#### 요청

- GET :`http://15.164.138.255/api/labels`



#### 응답

```json
{
    "success": true,
    "response": [
        {
            "id": 1,
            "name": "bug",
            "description": "Something isn't working",
            "color": "#d73a4a"
        },
        {
            "id": 2,
            "name": "documentation",
            "description": "Improvements or additions to documentation",
            "color": "#0075ca"
        },
        {
            "id": 3,
            "name": "question",
            "description": "Further information is requested",
            "color": "#d876e3"
        },
        {
            "id": 4,
            "name": "invalid",
            "description": "This doesn't seem right",
            "color": "#e4e669"
        },
        {
            "id": 5,
            "name": "help wanted",
            "description": "Extra attention is needed",
            "color": "#008672"
        }
    ],
    "error": null
}
```



### 라벨 생성

#### 요청

- POST :`http://15.164.138.255/api/labels`

- body

  ```json
  {
      "name" : "필수",
      "description" : "선택사항",
      "color" : "필수"
  }
  ```

  - 필수가 없을 경우 아래와 같은 오류가 발생합니다.

  ```json
  {
      "success": false,
      "response": null,
      "error": {
          "message": "[라벨 이름을 입력해주세요, 라벨 색을 입력해주세요]",
          "status": 400
      }
  }
  ```

#### 응답

```json
{
    "success": true,
    "response": {
        "labelId": 6
    },
    "error": null
}
```



### 라벨 수정

#### 요청

- PUT : `http://15.164.138.255/api/labels/{id}`

- 여기서 `{id}`는 해당 라벨의 id 필드를 말합니다.

- 요청 body

  ```json
  {
      "name" : "수정할 이름",
      "description" : "수정될 설명",
      "color" : "수정할 색"
  }
  ```

  - **이름과 색은 필수입니다.**

#### 응답

```json
{
    "success": true,
    "response": true,
    "error": null
}
```



### 라벨 삭제

#### 요청

- DELETE : `http://15.164.138.255/api/labels/{id}`
- 여기서 id는 해당 라벨의 id 필드를 말합니다.



#### 응답

```json
{
    "success": true,
    "response": true,
    "error": null
}
```



---

### 마일스톤 목록

#### 요청

- GET :`http://15.164.138.255/api/milestones`

#### 응답

```json
{
    "success": true,
    "response": {
        "milestones": []
    },
    "error": null
}
```





### 마일스톤 생성

#### 요청

- POST : `http://15.164.138.255/api/milestones`

- body

  ```json
  {
    "name" : "이름",
    "description" : "설명",
    "dueDate" : "yyyy-mm-dd"
  }
  ```



#### 응답

 ```json
{
    "success": true,
    "response": {
        "milestoneId": 1
    },
    "error": null
}
 ```





### 마일스톤 수정

#### 요청

- PUT : `http://15.164.138.255/api/milestones/{id}`
- Id는 마일스톤의 id를 의미합니다

- body

  ```json
  {
      "name" : "수정해주세여?",
      "description" : "수정",
      "dueDate" : "2020-12-12"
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



### 마일스톤 삭제

#### 요청

- DELETE : `http://15.164.138.255/api/milestones/{id}`



#### 응답

```json
{
    "success": true,
    "response": true,
    "error": null
}
```





---



### 이슈에서 라벨 생성

#### 요청

- POST : `http://15.164.138.255/api/issues/{issueId}/labels/{labelId}`

#### 응답

```json
{
    "success": true,
    "response": {
        "issueLabelId": 4,
        "issueId": 4,
        "labelId": 1
    },
    "error": null
}
```
- 어떠한 이슈(issueId)에, 특정 라벨(labelId)이 추가되었다는 의미


### 이슈에서 라벨 삭제

#### 요청

- DELETE : `http://15.164.138.255/api/issues/{issueId}/labels/{labelId}`

#### 응답

```json
{
    "success": true,
    "response": true,
    "error": null
}
```
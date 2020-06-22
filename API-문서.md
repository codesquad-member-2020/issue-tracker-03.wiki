### 목록

- [로그인](#깃헙-로그인)
- [이슈 목록](#이슈-목록)
- [이슈 조회](#이슈-조회)



### 깃헙 로그인
- GET : `http://15.164.138.255/api/github-login`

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


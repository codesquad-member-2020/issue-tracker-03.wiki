### 깃헙 로그인
- GET : `http://15.164.138.255/api/github-login`

### 이슈 목록
#### 요청
- GET : `http://15.164.138.255/api/issues`

#### 응답
```json
// 20200622142511
// http://localhost:8080/issues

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
    {
      "id": 1,
      "title": "첫번째 이슈입니다",
      "isOpen": true,
      "author": {
        "userId": "sunny1234",
        "avatarUrl": "url"
      },
      "labels": [
        {
          "id": 1,
          "name": "bug",
          "description": "Something isn't working",
          "color": "#d73a4a"
        }
      ],
      "createdTimeAt": "2020-06-21 17:46:25",
      "modifiedTimeAt": "2020-06-21 17:46:25"
    },
    {
      "id": 2,
      "title": "두번째 이슈입니다",
      "isOpen": true,
      "author": {
        "userId": "sunny1234",
        "avatarUrl": "url"
      },
      "labels": [
        
      ],
      "createdTimeAt": "2020-06-21 17:46:25",
      "modifiedTimeAt": "2020-06-21 17:46:25"
    },
    {
      "id": 3,
      "title": "세번째 이슈입니다",
      "isOpen": true,
      "author": {
        "userId": "sunny1234",
        "avatarUrl": "url"
      },
      "labels": [
        
      ],
      "createdTimeAt": "2020-06-21 17:46:25",
      "modifiedTimeAt": "2020-06-21 17:46:25"
    },
    {
      "id": 4,
      "title": "네번째 이슈입니다",
      "isOpen": true,
      "author": {
        "userId": "sunny1234",
        "avatarUrl": "url"
      },
      "labels": [
        
      ],
      "createdTimeAt": "2020-06-21 17:46:25",
      "modifiedTimeAt": "2020-06-21 17:46:25"
    }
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
// 20200622142625
// http://localhost:8080/issues/3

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

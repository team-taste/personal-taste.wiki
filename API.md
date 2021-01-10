## Error Response [공통]

#### response body field
|name|required|description|
|----|--------|-----------|
|error_code|O|서버에서 정의한 에러 코드(http status와 별개)|
|error_message|O|에러 메시지|

#### body example
```json
{ 
    "error_code" : "NOT_FOUND",
    "error_message" : "찾을 수 없습니다."
}
```

---

## USER
### user 생성
POST `/api/v1/users`

#### request body field
|name|required|description|
|----|--------|-----------|
|user.email|O|email|
|user.name|O|이름|
|user.password|O|password|
|user.age|X|나이|
|user.gender|X|성별|

### user 탈퇴
DELETE `/api/v1/users/{user-id}`

### user 로그인
### user 로그아웃

---

## USER_TASTE
### 사용자 취향 조회
GET `/api/v1/user-tastes`

#### request header
|name|required|description|
|----|--------|-----------|
|user-id|O|user-id|

#### response body field
|name|required|description|
|----|--------|-----------|
|user_tastes[].taste_name|O|취향 이름|
|user_tastes[].option_name|O|선택지 이름|
|user_tastes[].active_y_n|O|활성화 여부|

```json
{
    "user_tastes" :[
        { 
            "taste_name" : "탕수육 소스",
            "option_name" : "찍먹",
            "active_y_n" : true
        },
        {   
            "taste_name" : "콜라 취향",
            "option_name" : "펩시",
            "active_y_n" : true
        },
        ...
    ]
}
```


### 사용자 취향 추가
POST `/api/v1/user-tastes`

#### request header
|name|required|description|
|----|--------|-----------|
|user-id|O|user-id|

#### request body field
|name|required|description|
|----|--------|-----------|
|taste_option_ids|O|취향 목록|

#### body example
```json
{"taste_option_ids": [1, 3, 4, 5] }
```

#### response body field
|name|required|description|
|----|--------|-----------|
|user_option_ids|O|사용자 취향 id 목록|

#### body example
```json
{"user_option_ids": [3, 6, 22, 4] }
```

### 사용자 취향 삭제
DELETE `/api/v1/user-tastes`

#### request header
|name|required|description|
|----|--------|-----------|
|user-id|O|user-id|

#### request body field
|name|required|description|
|----|--------|-----------|
|taste_option_ids|O|취향 목록|


#### response body field
|name|required|description|
|----|--------|-----------|
|user_option_ids|O|사용자 취향 id 목록|

#### body example
```json
{"user_option_ids": [3, 6, 22, 4] }
```

---

## TASTE
### 취향 목록 조회

GET `/api/v1/tastes`

#### response body field
|name|required|description|
|----|--------|-----------|
|tastes[]|O|취향 목록|
|tastes[].id|O|취향 id|
|tastes[].name|O|취향 이름|
|tastes[].taste_options[]|O|취향 선택지 목록|
|tastes[].taste_options[].id|O|취향 선택지 id|
|tastes[].taste_options[].name|O|취향 선택지 이름|

#### body example
```json
{
  "tastes": [
    {
      "id": 1,
      "name": "sauce",
      "taste_options": [
        {
          "id": 1,
          "name": "dip"
        },
        {
          "id": 2,
          "name": "pour"
        }
      ]
    },
    {
      "id": 2,
      "name": "coke",
      "taste_options": [
        {
          "id": 3,
          "name": "coca"
        },
        {
          "id": 4,
          "name": "pepsi"
        }
      ]
    }
  ]
}
```

### 취향 단건 조회
여기서 취향 선택지 목록을 확인할 수 있다.

GET `/api/v1/tastes/{taste_id}`

#### response body field
|name|required|description|
|----|--------|-----------|
|taste|O|취향 객체|
|taste.id|O|취향 id|
|taste.name|O|취향 이름|
|taste.taste_options[]|O|취향 선택지 목록|
|taste.taste_options[].id|O|취향 선택지 id|
|taste.taste_options[].name|O|취향 선택지 이름|

#### body example
```json
{
  "taste": {
    "id": 1,
    "name": "sauce",
    "taste_options": [
      {
        "id": 1,
        "name": "dip"
      },
      {
        "id": 2,
        "name": "pour"
      }
    ]
  }
}
```


### 취향 추가

POST `/api/v1/tastes`

#### request body field
|name|required|description|
|----|--------|-----------|
|taste|O|취향 객체|
|taste.name|O|취향 이름|
|taste.priority|O|취향 우선순위|

#### body example
```json
{
   "taste": {
      "name": "먹기",
      "priority": 1
   }
}
```

### 취향 삭제

DELETE `/api/v1/tastes/{taste_id}`

---

## TASTE_OPTION
~취향 선택지 조회~
### 취향 선택지 추가

POST `/api/v1/tastes/{taste_id}/options`

#### request body field
|name|required|description|
|----|--------|-----------|
|name|O|취향 선택지 이름

#### body example
```json
{"name": "찍먹"}
```

### 취향 선택지 삭제

DELETE `/api/v1/tastes/{taste_id}/options/{taste_option_id}`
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
### user 탈퇴
### user 로그인
### user 로그아웃

---

## USER_TASTE
### 사용자 취향 조회
### 사용자 취향 추가
### 사용자 취향 삭제

---

## TASTE
### 취향 목록 조회
### 취향 추가
### 취향 삭제

---

## TASTE_OPTION
### 취향 선택지 조회
### 취향 선택지 추가
### 취향 선택지 삭제
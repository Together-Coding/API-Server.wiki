# 1. User 

## 1-1. 회원가입

- 회원가입

### URL

- `POST /auth/signup`

### Request

| param        | type | required | description                 |
|--------------|------|----------|-----------------------------|
| email        | body | true     | 이메일                       |
| password     | body | true     | 비밀번호(영어, 숫자 포함 8~20자리 |
| name         | body | true     | 이름                 |

#### Request 예시

```json
{
    "email": "testing@gmail.com",
    "password": "abcABC123!@#",
    "name": "홍길동"
}
```

#### Response 예시

- 성공(200)

## 1-2. 로그인

- 사용자의 정보로 로그인한다.

## URL

- `POST /auth/signin`

### Request 예시

```json
{
   "email" : "test@gmail.com",
   "password" : "1q2w3eQWE!@#"
}
```

### Response 예시

```text
eyJhbGciOiJIUzI1NiJ9.eyJpYXQiOjE2NDg1NDA3NjYsImV4cCI6MTY1MTEzMjc2Niwic3ViIjoiMzI5QG5hdmVyLmNvbSJ9.nN_yyOcOwLncc-OHPMRBXdngtTHaOdEJulG5_HHKRq0
```

### 코드 예시

- localStorage에 담아서 다음 요청부터 Authorization에 Bearer Token으로 보내주세요.

```code
const accessToken = localStorage.getItem("ACCESS_TOKEN");
  if (accessToken && accessToken !== null) {
    headers.append("Authorization", "Bearer " + accessToken);
  }

```
---

# 1. User 

## 1-1. 회원가입

- 회원가입

### URL

- `POST /auth/user`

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

- `POST /auth/login`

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

# 2. Course

## 2-1. 수업 개설

- 수업 개설

### URL

- `POST /api/course`

### Request

| param        | type | required | description                 |
|--------------|------|----------|-----------------------------|
| name        | body | true     | 코스 이름                       |
| password     | body | true     | 코스 비밀번호 |
| teacherName   | body | true     | 코스 강사메일                 |
| description   | body | true     | 코스 설명                 |
| participants   | body | true     | 참여자 이메일 배열                 |

#### Request 예시

```json
{
    "name": "컴퓨터 공학 종합 설계",
    "password": "1234",
    "teacherName": "teacher@naver.com",
    "description": "컴퓨터 공학과 졸업작품",
    "participant": ["student1@naver.com", "student2@naver.com", "student3@naver.com"]
}
```

#### Response 예시

- 성공(200)

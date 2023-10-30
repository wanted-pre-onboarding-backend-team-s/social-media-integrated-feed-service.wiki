# API 명세

## 사용자
### 회원가입
**Request**
```
POST /join HTTP/1.1
Content-Type: application/json
Accept: application/json
Host: localhost:8080

{
  "username": "wanted",
  "email": "wanted@wanted.com",
  "password": "abcde1234!"
}
```

**Reponse**
```
HTTP/1.1 200 OK
Content-Type: application/json

{
  "status": 200,
  "data": {
    "username": "wanted",
    "code": "392641"
  }
}
```

### 가입승인

**Request**
```
PATCH /join HTTP/1.1
Content-Type: application/json
Accept: application/json
Host: localhost:8080

{
  "username": "wanted",
  "password": "abcde1234!",
  "code": "392641"
}
```

**Reponse**
```
HTTP/1.1 200 OK
Content-Type: application/json

{
  "status": 204,
  "data": null
}
```

### 로그인

**Request**
```
POST /login HTTP/1.1
Content-Type: application/json
Accept: application/json
Host: localhost:8080

{
  "username": "wanted",
  "password": "abcde1234!"
}
```

**Reponse**
```
HTTP/1.1 200 OK
Content-Type: application/json

...
```

## 피드
### 피드 목록 조회
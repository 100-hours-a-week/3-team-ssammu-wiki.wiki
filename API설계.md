# AI API 설계 문서

## 개요
본 문서는 AI 기반 커리어 탐색 서비스의 기능 구현을 위한 API 설계를 명확히 문서화합니다. 명확하게 정의된 API는 서비스의 확장성, 유지보수 용이성 및 타 서비스와의 통합을 원활하게 합니다.

## API 엔드포인트 목록

| 엔드포인트 | Method | 설명 |
| --- | --- | --- |
| `/feedback/interview` | POST | 사용자의 CS 면접 답변에 대한 피드백 제공 |
| `/resume/extract` | POST | 이력서(PDF)에서 주요 정보 추출 |

---

## API 상세 명세

### 1. CS 면접 피드백 API

- **엔드포인트:** `/feedback/interview`
- **Method:** POST

#### 요청 예시

```http
POST /feedback/interview
Content-Type: application/json

{
  "question": "상태 관리 라이브러리에는 어떤 것들이 있고 각각의 특징은 무엇인가요?",
  "user_answer": "사용자의 답변"
}
```

#### 응답

- 성공 (200)

```json
{
  "message": "feedback_success",
  "data": "모델이 생성한 피드백 내용"
}
```

- 입력 오류 (400)

```json
{
  "message": "invalid_request",
  "data": null
}
```

- 서버 오류 (500)

```json
{
  "message": "internal_server_error",
  "data": null
}
```

---

### 2. 이력서 정보 추출 API

- **엔드포인트:** `/resume/extract`
- **Method:** POST

#### 요청 예시

```http
POST /resume/extract
Content-Type: multipart/form-data

file: resume.pdf
```

#### 응답

- 성공 (200)

```json
{
  "message": "extraction_success",
  "data": {
    "name": "홍길동",
    "email": "hong@example.com",
    "skills": ["Python", "FastAPI", "Machine Learning"]
  }
}
```

---

## 서비스 아키텍처 연동 구조

```
프론트엔드/UI
    │
    ▼ HTTP 요청
백엔드 서버
    │
    ▼ RESTful API 호출
AI 서버 (본 API)
    │
    ▼ 모델 추론 요청
AI 모델
```

본 API는 AI 서버와 서비스 프론트엔드 및 백엔드 간의 명확한 인터페이스를 제공하여 서비스 구성 요소 간의 명확한 경계를 설정합니다. API를 통해 AI 모델의 예측 및 데이터 처리 기능을 독립적이고 유연하게 활용할 수 있습니다.


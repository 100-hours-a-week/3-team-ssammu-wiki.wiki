# AI API 설계 문서


## API 엔드포인트 목록

| 엔드포인트 | Method | 설명 | 실시간 여부 |
| --- | --- | --- | --- |
| `/feedback/interview` | POST | 사용자의 CS 면접 답변에 대한 피드백 제공 | O |
| `/resume/extract` | POST | 이력서(PDF)에서 주요 정보 추출 | X |
| `/resume/draft` | POST | 사용자 정보를 바탕으로 이력서 초안(docx) 생성 | O |

---

## API 상세 명세

### 1. CS 면접 피드백 API
- **엔드포인트:** `/feedback/interview`
- **Method:** POST

#### 요청 예시
```json
{
  "question": "상태 관리 라이브러리에는 어떤 것들이 있고 각각의 특징은 무엇인가요?",
  "user_answer": "사용자의 답변"
}
```

#### 응답 예시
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
#### 호출 예시 
```http
POST /feedback/interview
```
요청 본문:
```json
{
  "question": "상태 관리 라이브러리의 특징은 무엇인가요",
  "user_answer": "Redux와 MobX가 있습니다."
}
```
응답:
```json
{
  "message": "feedback_success",
  "data": "Redux는... MobX는..."
}
```

---

### 2. 이력서 정보 추출 API
- **엔드포인트:** `/resume/extract`
- **Method:** POST

#### 요청 예시
```json
{
"id": 1,
"file_url": "https://your-s3-bucket.s3.amazonaws.com/yourfile.pdf"
}
```

#### 응답 예시
- 성공 (200)
```json
{
	"message": "extraction_success",
	"data": {
	"certification_count": 2,
	"project_count": 3,
	"major_type": "컴퓨터공학",
	"company_type": "스타트업",
	"work_period": "2년 6개월",
	"position": "백엔드 개발자",
	"extra_info": "FastAPI, PostgreSQL, Docker 등 웹 백엔드 개발 경험"
	}
}
```

- 입력 오류 (400)
```json
{
  "message": "invalid_file_type",
  "data": null
}
```

- 서버 오류 (500)
```json
{
  "message": "llm_response_decode_failed",
  "data": "LLM 응답 오류: JSON 디코딩 실패"
}
```

#### 호출 예시
```http
POST /resume/extract
```
요청: multipart/form-data (PDF 파일)
응답:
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
<img width="1443" alt="image" src="https://github.com/user-attachments/assets/8cb61f21-4060-4cd0-843b-2292b0a26683" />

---

### 3. 이력서 초안 작성 API
- **엔드포인트:** `/resume/draft`
- **Method:** POST

#### 요청 예시
```json
{
  "certification_count": 2,
  "project_count": 3,
  "major_type": "MAJOR",
  "company_type": "MID_SIZED",
  "work_period": "12",
  "Position": "백엔드",
  "extra_info": "AWS, Docker, Kubernetes 경험이 있습니다."
}
```

#### 응답 예시
- 성공 (200)
```json
{
  "message": "resume_draft_success",
  "data": {
    "file_url": "https://example.com/uploaded/resume_draft.docx",
    "file_name": "resume_draft.docx"
  }
}
```
- 입력 오류 (400)
```json
{
  "message": "invalid_request",
  "data": {
    "error": "missing_required_fields",
    "details": "certification_count, project_count 필드가 누락되었습니다."
  }
}
```
- 서버 오류 (500)
```json
{
  "message": "internal_server_error",
  "data": {
    "error": "unexpected_exception",
    "details": "An unexpected error occurred while generating the resume draft."
  }
}
```

#### 호출 예시
```http
POST /resume/draft
```
요청 본문:
```json
{
  "certification_count": 2,
  "project_count": 3,
  "major_type": "MAJOR",
  "company_type": "MID_SIZED",
  "work_period": "12",
  "Position": "백엔드",
  "extra_info": "AWS, Docker, Kubernetes 경험이 있습니다."
}
```
응답:
```json
{
  "message": "resume_draft_success",
  "data": {
    "file_url": "https://example.com/uploaded/resume_draft.docx",
    "file_name": "resume_draft.docx"
  }
}
```

---

### 서비스 아키텍처 내 API 연동 구조

<details> <summary>Mermaid 코드 보기</summary>
sequenceDiagram
    participant User as 사용자 (브라우저)
    participant FE as 프론트엔드
    participant BE as 백엔드 서버
    participant AI as AI 서버 (FastAPI)
    participant LLM as vLLM 엔진 (LLM 모델)

    User->>FE: 면접 질문 선택 + 답변 입력
    FE->>BE: HTTP 요청 (질문 ID + 사용자 답변)
    BE->>BE: 질문 정보 DB 조회
    BE->>AI: POST /feedback (질문 + 답변 전달)
    AI->>LLM: Prompt 구성 후 추론 요청
    LLM-->>AI: 피드백 결과 반환
    AI-->>BE: 생성된 피드백 응답
    BE-->>FE: 최종 피드백 결과 반환
    FE-->>User: 피드백 표시
</details>


본 API는 AI 서버와 프론트엔드/백엔드 간 명확한 인터페이스를 제공하며, 서비스 각 구성 요소의 역할을 분리하여 유지보수성과 확장성을 높임.

---


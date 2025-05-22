# AI API 설계 문서
[Google Sheet](https://docs.google.com/spreadsheets/d/12BiYNxOtyii34lp7HksIZql1dtmLOMj_MyaASQTjXZo/edit?usp=sharing)

## API 엔드포인트 목록

| 엔드포인트 | Method | 설명 | 실시간 여부 |
| --- | --- | --- | --- |
| `/feedback/interview` | POST | 사용자의 CS 면접 답변에 대한 피드백 제공 | O |
| `/resume/extract` | POST | 이력서(PDF)에서 주요 정보 추출 | X |
| `/resume/draft` | POST | 사용자 정보를 바탕으로 이력서 초안(docx) 생성 | O |

---

## API 상세 명세

### 1. CS 면접 피드백 API
- **엔드포인트:** `/generate-feedback`
- **Method:** POST
- **기능설명:** 사용자의 CS 면접 질문 답변에 대해 AI 모델이 피드백을 제공함. 

### 파라미터 설명
| 필드명   | 타입         | 필수 | 설명                                |
|----------|--------------|------|-------------------------------------|
| type     | VARCHAR(10)  | X   | 문제 유형 (BACKEND, FRONTEND, AI, DEVOPS) |
| question | String       | O   | 직무별 면접 질문                   |
| answer   | VARCHAR(500) | O   | 사용자 입력 답변                   |

#### 호출 예시 
```http
POST /generate-feedback
```

#### 요청 예시
```json
{
  "type": "BACKEND", 
  "question": "상태 관리 라이브러리에는 어떤 것들이 있고 각각의 특징은 무엇인가요?",
  "user_answer": "Redux와 MobX가 있습니다."
}
```

#### 응답 예시
- 성공 (200)
```json
{
  "message": "feedback_success",
  "data": "답변이 너무 단편적입니다. 상태 관리 라이브러리의 특징(예: 불변성, 옵저버 패턴, 단방향 데이터 흐름 등)을 설명하고, 각각의 장단점을 간단히 비교해주는 것이 좋습니다."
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
- **기능 설명:** 사용자가 업로드한 이력서(PDF)에서 주요 정보를 추출한다.

#### 호출 예시
```http
POST /resume/extract
```

#### 요청 예시
```json
{
"file_url": "https://your-s3-bucket.s3.amazonaws.com/yourfile.pdf"
}
```

| 필드명  | 타입         | 필수 | 설명                            |
|---------|--------------|------|---------------------------------|
| file_url | VARCHAR(512) | O   | GCS에 업로드된 PDF 이력서의 URL |

#### 응답 예시
- 성공 (200)
```json
{
	"message": "extraction_success",
	"data": {
	"certification_count": 2,
	"project_count": 3,
	"major_type": "컴퓨터공학",
	"company_name": "스타트업",
	"work_period": 12,
	"position": "백엔드 개발자",
	"extra_info": "FastAPI, PostgreSQL, Docker 등 웹 백엔드 개발 경험"
	}
}
```
| 필드명                | 타입     | 설명                                                   |
|------------------------|----------|--------------------------------------------------------|
| certification_count    | INT      | 이력서 내 자격증 개수                                  |
| project_count          | INT      | 이력서에 언급된 프로젝트 수                             |
| major_type             | STRING   | 전공자 여부 또는 전공명 (예: "컴퓨터공학")               |
| company_type           | STRING   | 경력 회사 유형 (예: 스타트업, 대기업, 중견기업 등)       |
| work_period            | STRING   | 총 경력 기간 (사람이 읽기 쉬운 표현, 예: "2년 6개월")     |
| position               | STRING   | 사용자가 맡았던 직무 또는 역할 (예: 백엔드 개발자)        |
| additional_experiences | STRING   | 기술 스택, 업무 경험 등 기타 어필 정보 (자유 서술형)     |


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

<img width="1443" alt="image" src="https://github.com/user-attachments/assets/8cb61f21-4060-4cd0-843b-2292b0a26683" />

---

### 3. 이력서 초안 작성 API
- **엔드포인트:** `/resume/draft`
- **Method:** POST
- **기능 설명:** 사용자 정보를 받아서 이력서 초안(docx)을 작성해줌. 

#### 호출 예시
```http
POST /resume/draft
```

#### 요청 예시
```json
{
  "email": "kakao@naver.com",
  "preferred_job": "백엔드",
  "certification_count": 2,
  "project_count": 3,
  "major_type": "MAJOR",
  "company_type": "MID_SIZED",
  "work_period": 12, 
  "Position": "백엔드",
  "additional_experience": "AWS, Docker, Kubernetes 경험이 있습니다."
}
```
| 필드명                | 타입      | 필수 | 설명                                           |
|------------------------|-----------|------|------------------------------------------------|
| email                  | STRING    | O   | 이메일                                        |                                
| preferred_job          | STRING    | X   | 선호 직무                                      |                                
| certification_count    | INT       | O   | 자격증 개수                                    |
| project_count          | INT       | O   | 프로젝트 개수                                  |
| major_type             | VARCHAR   | O   | 비/전공자 유무 (MAJOR / NON_MAJOR)             |
| company_type           | VARCHAR   | X   | 기업 구분 (ENTERPRISE, MID_SIZED, SME, STARTUP) |
| work_period            | INT       | X   | 근무 기간 (개월 단위)                           |
| position               | VARCHAR   | X   | 직무                                            |
| additional_experiences | VARCHAR   | X   | 기타 어필 사항                                  |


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
| 필드명    | 타입     | 설명                                                        |
|-----------|----------|-------------------------------------------------------------|
| file_url  | STRING   | 생성된 이력서 초안 파일의 S3 URL 또는 다운로드 가능한 링크   |
| file_name | STRING   | 이력서 파일의 이름 (예: "resume_draft.docx")                |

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

---

### 서비스 아키텍처 내 API 연동 구조

```mermaid
sequenceDiagram
    participant User as 사용자 (브라우저)
    participant FE as 프론트엔드
    participant BE as 백엔드 서버
    participant AI as AI 서버 (FastAPI)
    participant LLM as vLLM 엔진 (LLM 모델)

    User->>FE: 직무별 면접 질문에 대한 답변 입력
    FE->>BE: POST /feedback/interview (사용자 답변)
    FE->>BE: 질문 정보 DB 조회
    BE->>AI: POST /generate-feedback (질문 + 사용자 답변)
    AI->>LLM: Prompt 구성 후 추론 요청
    LLM-->>AI: 피드백 결과 반환
    AI-->>BE: 생성된 피드백 응답
    BE-->>FE: 최종 피드백 결과 반환
    FE-->>User: 피드백 표시
```


본 API는 AI 서버와 프론트엔드/백엔드 간 명확한 인터페이스를 제공하며, 서비스 각 구성 요소의 역할을 분리하여 유지보수성과 확장성을 높임.

---


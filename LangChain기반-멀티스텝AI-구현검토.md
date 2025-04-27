## 이력서 정보 추출

### 왜 LangChain이 필요한가?

- 기능 요약

> 💡  
> 1. 사용자가 업로드한 PDF 이력서를 텍스트로 변환  
> 2. 변환된 텍스트를 LangChain + LLM 으로 전달  
> 3. 자격증 수, 프로젝트 수, 전공 유무, 경력(회사 종류, 기간, 직무), 기타 사항을 자연어 기반으로 추론  
> 4. 추론 결과를 JSON으로 반환

---

### LLM 기반 추론이 정규식 기반 파싱보다 효과적인 이유

1. **추출 대상 정보가 자연어 속에 숨겨져 있음**  
   - 프로젝트 수, 자격증 수, 경력 기간 등은 이력서에 직접적으로 숫자로 표현되어 있지 않음  
   - 예: “삼성전자에서 3년간 백엔드 개발 경험” → 사람은 ‘36개월’로 이해 가능하지만 정규표현식으로는 추론 불가  
   - ⇒ LLM이 문맥을 이해해서 유연하게 추출할 수 있음

2. **PDF 이력서 텍스트는 구조가 불안정함**  
   - 줄바꿈이 애매하거나  
   - 표가 깨지거나  
   - 섹션이 섞이는 경우가 많음  
   - 전통적인 파싱(re, split)으로는 처리 어려움  
   - ⇒ LLM은 텍스트 의미 기반으로 추론하므로 유연하며, 정보 누락 시 `null` 반환도 가능

3. **LangChain을 쓰면 출력 포맷을 통제할 수 있음**  
   - Prompt template 관리  
   - Chain 흐름 구조화  
   - Output schema 및 파싱 설정 (예: `StructuredOutputParser`)  
   - ⇒ 유지보수성과 확장성이 뛰어남 (항목이 늘어나도 관리 용이)

4. **사용자마다 이력서 형식이 달라도 적용 가능**  
   - 어떤 사용자는 “프로젝트”를 bullet으로  
   - 어떤 사용자는 “경력 요약”에 자연스럽게 녹여서 서술함  
   - ⇒ LLM은 다양한 표현을 이해하고 추론할 수 있으므로 비정형 이력서에 적합

=> **요약**: LangChain + LLM은 정규식 기반 파싱보다 훨씬 효율적이며, 확장성 있는 아키텍처를 제공함.

---

### 실제 구현한 코드

```python
llm = ChatOpenAI(temperature=0, model="gpt-3.5-turbo")

template = """
다음은 이력서 텍스트야. 이 텍스트를 바탕으로 다음 정보를 JSON 형식으로 추출해줘:

- 이메일 주소 (없으면 null)
- 프로젝트 개수
- 자격증 개수
- 총 경력 기간 (개월 단위, 없으면 0)

아래 이력서를 분석해줘:
-------------------------
{text}
-------------------------
"""

prompt = PromptTemplate(input_variables=["text"], template=template)
chain = LLMChain(llm=llm, prompt=prompt)

doc = fitz.open("코딩몬스터-표준이력서.pdf")
text = "\n".join([page.get_text() for page in doc])

result = chain.run(text=text)
print(result)

# 추출 결과:
{
  "이메일 주소": "youtube@codingmonster.tv",
  "프로젝트 개수": 6,
  "자격증 개수": 1,
  "총 경력 기간": 27
}
```

## 이력서 초안 작성

이력서 초안 작성 기능은 사용자로부터 받은 입력 정보를 바탕으로 .docx 형식의 이력서 템플릿을 자동으로 생성하는 기능임. 이 기능은 LangChain 또는 LLM 기반 멀티스텝 체인을 도입하지 않고, 단일 단계의 Python 코드로 구현됨.

### 왜 LangChain이 필요하지 않은가?
1. 사용자 입력 정보가 정형적이고 단순함

```python
{
  "certification_count": 2,
  "project_count": 3,
  "major_type": "MAJOR",
  "company_type": "MID_SIZED",
  "work_period": "12",
  "position": "백엔드",
  "extra_info": "AWS, Docker, Kubernetes 경험이 있습니다."
}
```

- 대부분 숫자형 혹은 enum 형식이기 때문에 GPT의 창의적 추론이 필요 없음
- 조건문과 반복문만으로 .docx 문서 구조와 빈칸을 생성하기에 충분함

2. 시간/비용/응답 속도 측면에서 LangChain은 오버스펙
- LLM 사용 시 응답 지연 + API 비용 발생
- 단순 템플릿 로직임에도 불구하고 복잡한 체인 구조 도입은 개발·운영 부담 가중
- 지금처럼 정형 입력 → 템플릿 렌더링이면 LLM은 불필요
	
3. Python 내장 기능과 python-docx만으로도 충분함
- Word 문서 작성, 표 생성, 줄바꿈, 빈칸 삽입 등 모두 가능
- 조건문과 반복문으로 입력 개수에 따라 자동 생성 가능
- LLM 호출 없이도 실시간 반응성과 정확도 확보 가능

### 실제 구현한 코드
```python

# 간단한 사용자 입력값
user_input = {
    "certification_count": 2,
    "project_count": 3,
    "major_type": "MAJOR",           # 전공 여부
    "company_type": "MID_SIZED",     # 회사 규모
    "work_period": "12",             # 경력 개월 수
    "position": "백엔드",
    "extra_info": "AWS, Docker, Kubernetes 경험이 있습니다."
}

def create_prompt_resume(data):
    doc = Document()
    doc.add_heading("이력서 초안 (자동 생성 템플릿)", level=0)

    # 기본 정보
    doc.add_heading("기본 정보", level=1)
    doc.add_paragraph("이름: ____________________")
    doc.add_paragraph("이메일: ____________________")
    doc.add_paragraph("전화번호: ____________________")
    doc.add_paragraph(f"지원 포지션: {data['position']}")
    doc.add_paragraph(f"전공 여부: {'전공자' if data['major_type'] == 'MAJOR' else '비전공자'}")
    doc.add_paragraph(f"회사 유형: {data['company_type']}")
    doc.add_paragraph(f"총 경력 기간: {int(data['work_period']) // 12}년 {int(data['work_period']) % 12}개월")
    doc.add_paragraph(f"기타 기술 및 경험: {data['extra_info']}")

    # 경력 섹션
    if int(data["work_period"]) > 0:
        doc.add_heading("경력 사항", level=1)
        year = int(data["work_period"]) // 12
        for i in range(max(year, 1)):
            doc.add_paragraph(f"[경력 {i+1}]")
            doc.add_paragraph("회사명: ____________________")
            doc.add_paragraph("직무명: ____________________")
            doc.add_paragraph("근무기간: ________ ~ ________")
            doc.add_paragraph("담당 업무 요약:")
            doc.add_paragraph("• ____________________")
            doc.add_paragraph("• ____________________")
            doc.add_paragraph("")

    # 프로젝트 섹션
    doc.add_heading("프로젝트 경험", level=1)
    for i in range(data["project_count"]):
        doc.add_paragraph(f"[프로젝트 {i+1}]")
        doc.add_paragraph("제목: ____________________")
        doc.add_paragraph("기간: ________ ~ ________")
        doc.add_paragraph("프로젝트 요약:")
        doc.add_paragraph("• ____________________")
        doc.add_paragraph("맡은 역할:")
        doc.add_paragraph("• ____________________")
        doc.add_paragraph("성과:")
        doc.add_paragraph("• ____________________")
        doc.add_paragraph("")

    # 자격증 섹션
    doc.add_heading("자격증", level=1)
    for i in range(data["certification_count"]):
        doc.add_paragraph(f"- 자격증 {i+1}: ____________________")

    # 저장
    filename = f"resume_prompt_{datetime.now().strftime('%Y%m%d_%H%M%S')}.docx"
    doc.save(filename)
    return filename
```
<img width="614" alt="스크린샷 2025-04-22 오후 1 25 05" src="https://github.com/user-attachments/assets/93dd1fe2-e8a3-4535-8bc4-ee1010e8435f" />

향후 확장 가능성
- 현재는 단순 템플릿 자동 완성이지만, 추후 다음과 같은 LangChain 기반 확장 가능:
- LLM + PromptTemplate 기반 자기소개 자동 생성 체인
- 사용자 키워드 기반 프로젝트 성과 문장화 체인
- Resume 전체를 조립하는 DocumentAssemblyChain 구성

=> **요약**: 지금은 LLM 없이도 충분하지만, 향후 확장성을 고려해 모듈화된 구조로 개발하는 것이 유리함.

## **LangChain 기반 최신 이슈 정리 파이프라인 설계 및 활용 정리**

### 1. LangChain 기반 AI 추론 흐름도

- 전체 체인 흐름 설명
    
    
    | **단계** | **설명** |
    | --- | --- |
    | 1 | 사용자가 지정한 기업 이름(corp_name)을 기반으로 벡터DB(ChromaDB)에서 의미 기반 검색 수행 |
    | 2 | 검색 결과로 나온 뉴스/공시 텍스트를 하나의 context로 통합 |
    | 3 | 이 context를 기반으로 LLM에 요약 요청 (프롬프트 기반) |
    | 4 | 요약 결과를 반환하여 ‘최신 이슈’ 콘텐츠 생성 |
- 체인 내 LangChain 컴포넌트 및 역할
    - SentenceTransformerEmbeddings
        
        → ChromaDB에 의미 기반 검색을 가능하게 하기 위해 문장 임베딩 수행
        
    - Chroma.as_retriever()
        
        → 검색(Query) 단계에서 의미 기반으로 문서를 찾아주는 Retriever 역할 수행
        

### 2. 사용된 도구 및 외부 리소스

| **도구/리소스** | **사용 목적** | **세부 설명** |
| --- | --- | --- |
| SentenceTransformerEmbeddings | 의미 기반 검색 임베딩 모델 | "snunlp/KR-SBERT-V40K-klueNLI-augSTS" 모델 사용 |
| ChromaDB | 벡터 저장 및 검색 | 뉴스/공시 임베딩 저장 후 의미 검색에 활용 |
| vLLM 서버 (OpenAI API 호환) | 요약 생성용 LLM 서버 | http://localhost:8000/v1/chat/completions에 POST 요청 |

### 3. 실제 구현한 주요 코드

(1) 벡터DB + Retriever 설정

```python
embedding_function = SentenceTransformerEmbeddings(
    model_name="snunlp/KR-SBERT-V40K-klueNLI-augSTS"
)

chroma = Chroma(
    persist_directory="db/chroma",
    embedding_function=embedding_function
)

retriever = chroma.as_retriever(
    search_kwargs={
        "filter": {"corp": corp_name},
        "k": 8
    }
)
docs = retriever.get_relevant_documents(search_query)
```

(2) 요약 요청 프롬프트 구성 및 LLM 호출

```python
prompt = (
    f"너는 취업준비생들의 관점에서 기업 분석을 도와주는 역할이야.\n"
    f"다음은 {corp_name}의 최근 뉴스 및 공시 정보야.\n"
    f"'사업 전략', '채용 계획', '인사 정책', '미래 성장성', '경쟁력'에 관련된 내용을 중심으로, "
    f"취업 준비생이 관심 가질 만한 주요 내용을 간결하고 이해하기 쉽게 요약해줘.\n\n"
    f"{context}"
)

result = call_vllm(prompt)
```

### 4. LangChain 체인을 도입한 이유 및 장점

| **항목** | **설명** |
| --- | --- |
| **답변 정확도 향상** | 의미 기반 검색(semantic retrieval)을 통해, 단순 키워드 매칭보다 문맥적으로 더 관련성 높은 뉴스/공시를 요약에 사용함 |
| **복잡한 작업 자동화** | 문서 검색 → context 구성 → 요약 요청 흐름을 하나의 체인처럼 구성해 자동화 |
| **서비스 기능과의 연관성** | ‘최신 이슈 탭’에서 사용자가 진짜 관심 가질 만한 채용/미래성장성 위주 요약을 제공하는 데 최적화됨 |
| **확장성 확보** | 추후 ‘경쟁사 비교 요약’, ‘3개월 트렌드 변화 요약’ 등 다양한 추가 체인 확장이 가능함 |

### 5. 향후 확장 가능성

- 현재는 “의미 기반 검색 + 단일 요약” 구조지만,
- 앞으로 멀티스텝 체인을 구성할 수 있음:
    - 예: ① 의미 기반 검색 → ② 필터링(인사/성장성) → ③ 문단별 요약 → ④ 최종 요약 통합
- LangChain의 ConversationalRetrievalChain, MapReduceDocumentsChain 등을 사용하면 가능

⇒ 요약 : 이번 ‘최신 이슈 정리’ 기능은 LangChain을 활용하여 문서 검색과 요약 흐름을 체계화했고, 의미 기반 검색과 LLM 요약을 결합함으로써 답변 품질과 확장성을 모두 확보함.

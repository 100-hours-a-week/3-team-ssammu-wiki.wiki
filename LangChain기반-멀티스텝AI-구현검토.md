## 이력서 정보 추출

### 왜 LangChain이 필요한가?

- 기능 요약

> 💡  
> 1. 사용자가 업로드한 PDF 이력서를 텍스트로 변환  
> 2. 변환된 텍스트를 LangChain + LLM 으로 전달  
> 3. 자격증 수, 프로젝트 수, 전공 유무, 경력(회사 종류, 기간, 직무), 기타 사항을 자연어 기반으로 추론  
> 4. 추론 결과를 JSON으로 반환

	- LLM 기반 추론이 정규식 기반 파싱보다 효과적인 이유

	1.	추출 대상 정보가 자연어 속에 숨겨져 있음
	•	프로젝트 수, 자격증 수, 경력 기간 등은 이력서에 직접적으로 숫자로 표현되어 있지 않음.
예: “삼성전자에서 3년간 백엔드 개발 경험” → 이를 사람이면 쉽게 ‘36개월’로 인식하지만, 정규표현식으론 힘듦.
⇒ LLM이 문맥을 이해해서 유연하게 추출할 수 있음.
	2.	PDF 이력서 텍스트는 구조가 불안정함.
	•	pdf를 텍스트로 변환하면
	•	줄바꿈이 애매하거나
	•	표가 깨지거나
	•	섹션이 섞이는 경우가 많음
	•	전통적인 파싱(re, split)은 이런 구조적 불안정성을 처리하기 어려움
⇒ LLM은 “텍스트 의미” 기반으로 추론하므로 훨씬 유연함. 또 필요한 정보가 누락 시 null 반환 로직을 따로 설정할 수 있어 예외 대응이 쉬움.
	3.	LangChain을 쓰면 출력 포맷 통제 가능
	•	prompt template 관리
	•	chain 흐름 구조화
	•	output schema & parsing 설정 (StructuredOutputParser) 가능
⇒ 유지보수성과 확장성이 높아짐 (나중에 추출 항목 늘려도 체계적으로 관리 가능)
	4.	사용자마다 이력서 형식이 달라도 적용 가능
	•	어떤 사용자는 “프로젝트”를 bullet으로
	•	어떤 사용자는 “경력 요약”에 자연스럽게 녹여서 씀
⇒ LLM은 다양한 표현을 이해하고 “추론”을 하기 때문에, 비정형 이력서에도 적용 가능.

요약: LangChain + LLM이 정규식 기반 파싱보다 훨씬 효율적이며, 확장성 있는 아키텍처를 제공함.
	•	실제 구현한 코드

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


이력서 초안 작성

이력서 초안 작성 기능은 사용자로부터 받은 입력 정보를 바탕으로 .docx 형식의 이력서 템플릿을 자동으로 생성하는 기능임. 이 기능의 경우, LangChain 또는 LLM 기반 멀티스텝 체인을 도입하지 않고, 단일 단계의 Python 코드로 구현함.

왜 LangChain이 필요하지 않은가?
	1.	사용자 입력 정보가 정형적이고 단순함.
	•	사용자가 입력하는 정보는 아래와 같이 대부분 숫자형 또는 선택형 데이터로 구성된다.

{
  "certification_count": 2,
  "project_count": 3,
  "major_type": "MAJOR",
  "company_type": "MID_SIZED",
  "work_period": "12",
  "position": "백엔드",
  "extra_info": "AWS, Docker, Kubernetes 경험이 있습니다."
}

•	이처럼 입력값은 정형적이고 명확하며, LLM의 창의적 추론이 필요한 자기소개 문단 생성, 프로젝트 성과 요약 등의 자연어 생성 요소가 포함돼 있지 않음. 따라서 조건문과 반복문만으로 .docx에 필요한 구조와 빈칸을 자동 생성하는 데에 충분함.



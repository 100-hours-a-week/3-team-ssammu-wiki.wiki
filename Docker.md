# 4단계 - Docker 컨테이너화 배포

# 📐 컨테이너 구조 다이어그램
![CareerBee_Docker drawio](https://github.com/user-attachments/assets/d1d7d425-21e5-453f-82ad-b7d443c8dfd6)

<h3>🧱 주요 구성 요소(AWS)</h3>
<ul>
<li><strong>VPC (SSMU-DEV)</strong>
<ul>
<li>CIDR: <code>192.168.0.0/16</code></li>
</ul>
</li>
<li><strong>Public Subnet</strong>
<ul>
<li>리전: <code>ap-northeast-2</code>, 가용 영역: <code>ap-northeast-2a</code>, <code>ap-northeast-2c</code></li>
<li>SUBNET-SSMU-DEV-PUBLIC-AZONE: <code>192.168.10.0/24</code></li>
<li>SUBNET-SSMU-DEV-PUBLIC-CZONE: <code>192.168.110.0/24</code></li>
</ul>
</li>
<li><strong>EC2 (FE + BE)</strong>
<ul>
<li>프론트/백엔드 서버가 각각 Docker 컨테이너로 구동되는 인스턴스</li>
<li><code>docker-compose</code>명령어를 이용해 서버를 가동</li>
</ul>
</li>
<li><strong>EC2 (OpenVPN)</strong>
<ul>
<li>OpenVPN AMI로 생성한 인스턴스</li>
<li>고정 퍼블릭 IP가 할당되어 있으며, 보안 접속용 VPN 게이트웨이 역할</li>
<li>개발자는 이 인스턴스를 통해 프라이빗 인스턴스에 접근</li>
</ul>
</li>
<li><strong>Route53</strong>
<ul>
<li>도메인 관리 섯비스</li>
<li>사용자 요청을 ALB를 통해 EC2 인스턴스로 전달(도메인과 연결됨)</li>
</ul>
</li>
<li><strong>S3 Bucket(images)</strong>
<ul>
<li>정적 리소스(이미지, 파일 등) 저장 용도로 연동</li>
<li>향후 애플리케이션 로그 및 분석 데이터를 적재하는 용도로도 확장 가능</li>
</ul>
</li>
<li><strong>Developer</strong>
<ul>
<li>GitHub Actions를 통해 빌드된 Docker 이미지를 ECR에 Push</li>
<li>OpenVPN을 통해 인스턴스에 접근하여 <code>docker-compose pull</code> → <code>up -d</code> 명령으로 배포 수행</li>
</ul>
</li>
</ul>
<h3>🧱 주요 구성 요소 (GCP)</h3>
<ul>
<li><strong>VPC (SSMU-AI)</strong>
<ul>
<li>CIDR: <code>10.0.0.0/16</code></li>
</ul>
</li>
<li><strong>Public Subnet (SUBNET-SSMU-AI-PUBLIC)</strong>
<ul>
<li>CIDR: <code>10.0.10.0/24</code></li>
</ul>
</li>
</ul>

<ul>
<li><strong>GCP Compute Engine – AI 서버 (Standard VM)</strong>
<ul>
<li>Chroma DB/FastAPI 서버가 각각 Docker 컨테이너로 구동되는 인스턴스</li>
</ul>
</li>
<li><strong>GCP Compute Engine – GPU 서버 (AI 모델 전용)</strong>
<ul>
<li>AI 모델 (LLM 기반 추론 서버)을 구동하는 인스턴스</li>
</ul>
</li>
</ul>
<hr>
<h1>⚓ 컨테이너 배포 전략 설계</h1>
<h2><strong>🧩</strong> 도입 배경 및 필요성</h2>
<ul>
<li><strong>환경 일관성 확보</strong>: 개발자의 로컬 환경과 서버 환경 간의 차이(예: OS, 패키지 버전, 설정 파일 등)로 인해 발생할 수 있는 실행 오류를 제거</li>
<li><strong>배포 속도 개선</strong>: 이미지 단위 배포로 평균 배포 시간 15~20분 → 5분 이내로 단축</li>
<li><strong>운영 자동화 기반 마련</strong>: GitHub Actions + ECR 연계로 자동화 가능한 구조 도입</li>
<li><strong>의존성 관리 용이</strong>: 각 서비스 런타임을 컨테이너 내부에서 독립적으로 구성 가능</li>
<li><strong>확장성 확보</strong>: 향후 ECS 또는 Kubernetes 환경으로의 전환도 유연하게 대응 가능</li>
</ul>
<h3>🪓 <strong>FE/BE/AI 서비스 단위 컨테이너화의 필요성</strong></h3>
<ul>
<li>
<p>현재 우리 서비스는 스프린트 기간 내 다음과 같은 기능 업데이트가 예정되어 있으며, 각각의 기능이 안정적이고 독립적으로 운영되어야 한다:</p>
<p>1️⃣ <strong>이력서 초안 자동 작성 기능</strong> – 백엔드 및 AI 서버 연동 중심</p>
<p>2️⃣ <strong>일일 CS 대회 및 랭킹 시스템</strong> – 정확한 시간에 배포되어야 하는 백엔드 중심 기능</p>
<p>3️⃣ <strong>IT 기업 추천 및 시각화</strong> – 프론트엔드 및 AI 연계 필요</p>
<p>4️⃣ <strong>면접 질문 큐레이팅 및 답변 첨삭 기능</strong> – FastAPI 기반 AI 분석 로직이 별도로 구동됨</p>
<p>이처럼 프론트엔드, 백엔드, AI 분석 로직이 명확히 분리되어 있으며,
컨테이너화를 통해 다음과 같은 이점을 얻을 수 있다:</p>
<ul>
<li><strong>독립적인 빌드 및 배포</strong>: 예를 들어 AI 분석 모델만 업데이트하더라도 다른 컴포넌트는 영향을 받지 않음</li>
<li><strong>장애 전파 차단</strong>: 하나의 컨테이너에 장애가 발생하더라도 다른 서비스는 영향을 받지 않음</li>
<li><strong>무중단 배포 및 빠른 롤백</strong>: 컨테이너 이미지 기반 배포로 짧은 다운타임 내 배포 가능</li>
<li><strong>정시 운영 기능에 대한 신뢰도 확보</strong>: 일일 대회와 같은 이벤트 중심 기능이 특정 시간에 맞춰 실행되어야 하는 경우, 백엔드의 실행 환경을 고정하고, 컨테이너 단위로 배포함으로써 실행 시점의 예측 가능성과 안정성을 확보</li>
</ul>
</li>
</ul>
<h2>도입 범위</h2>

서비스 | 도입 여부 | 도입 이유
-- | -- | --
프론트엔드 (Next.js + Vite) | ✅ | 정적 리소스를 이미지로 패키징하여 빌드 → 전송 구조 단순화
백엔드 (Spring Boot) | ✅ | .jar 실행 환경을 Docker 이미지화하여 배포 편의성 향상
AI 서버 (FastAPI) | ✅ | Python + Uvicorn 환경 및 의존성 패키지를 포함한 이미지 구성으로 실행 안정성 확보
DB (MySQL) | ❌ | RDS 인스턴스 사용 → Docker로 컨테이너화하지 않음
DB (Chroma) | ✅ | 벡터 검색용 DB로 FastAPI와 함께 GCP VM에 Docker 컨테이너로 배포되어 빠른 통신 및 리소스 분리 확보


<blockquote>
<p>특히 FastAPI 기반 AI 서버는 의존성 설치만 해도 수 분이 소요될 수 있으나, Docker 이미지 내에서 미리 설치되므로 매 배포 시마다 절감 효과가 크다.</p>
</blockquote>
<h2><strong>왜 실질적으로 빠른가?</strong></h2>
<ul>
<li><strong>Docker는 미리 빌드된 환경을 가져온다</strong>
<ul>
<li>기존에는 서버마다 라이브러리 설치 및 설정을 반복</li>
<li>Docker는 이미지 내에 이 모든 환경이 미리 설정되어 있어 <code>pull</code>과 <code>run</code>만으로 즉시 실행</li>
</ul>
</li>
<li><strong>단일 파트만 빠르게 재배포 가능</strong>
<ul>
<li>예를 들어 AI 서버만 수정했을 때 전체 재배포가 필요 없이 해당 컨테이너만 재실행</li>
</ul>
</li>
</ul>
<hr>
<!-- notionvc: 318d322d-59a8-4f4b-9c4f-e921a354600a -->

---

> 📌 본 페이지는 **2025년 4월 24일**에 마지막으로 업데이트되었습니다.
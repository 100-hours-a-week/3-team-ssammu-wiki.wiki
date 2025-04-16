# 📑 목차

- [아키텍처 다이어그램](#수작업-배포-아키텍처-다이어그램)
- [배포 절차 설명서](#배포-절차-설명서)
- [도입 배경 및 한계 분석](#도입-배경-및-한계-분석)

<details>
<summary>수작업 배포 아키텍처 다이어그램</summary>
<div markdown="1">
![SSMU_MVP](https://github.com/user-attachments/assets/75131a90-32fa-4313-921e-b2f9c4568dc2)
</dir>
</details>

<details>
<summary>배포 절차 설명서</summary>
<div markdown="1">
<h1>빅뱅 배포</h1>
<h2>1. 배포 개요</h2>
<ul>
<li><strong>배포 방식</strong>: 일괄 수작업 배포 (Big Bang)</li>
<li><strong>배포 환경</strong>: GCP Compute Engine 기반 OpenVPN 인스턴스, FE &amp; BE 인스턴스, AI 서버 인스턴스, DB 인스턴스 (총 4개)</li>
<li><strong>배포 대상</strong>: 프론트엔드, 백엔드, AI, DB 모두 GCE에 수동 배포</li>
<li><strong>접속 방식</strong>: OpenVPN을 통해 Nat Subnet &amp; Private Subnet 상의 인스턴스에 접근</li>
<li><strong>도구</strong>: SSH, Git, GCP</li>
</ul>
<hr>
<h2>2. 담당자 역할</h2>

역할 | 담당자 | 설명
-- | -- | --
배포 총괄 | 팀 리더(무무) | 전체 배포 진행 상황 파악 및 오류 발생 시 롤백 결정
프론트 배포 준비 | FE 담당자(에밀리) | 프론트엔드 코드 작성 및 GitHub에 업로드
백엔드 배포 준비 | BE 담당자(무무) | 백엔드 코드 작성 및 GitHub에 업로드, DB 상태 확인, 데이터 백업
네트워크 상태 확인 | 클라우드 담당자(모건) | 리소스 상태 확인, OpenVPN, 도메인, 보안 그룹 등 설정 확인
AI 서버 배포 준비 | AI 담당자 | GCP AI 서버 구축 및 GitHub에 코드 업로드
배포 진행 | 클라우드 담당자(모건, 준) | 푸시된 소스코드 확인, FE/BE/AI 애플리케이션 최신화

## 3. 배포 절차

| 단계 | 절차 | 상세 설명 |
| --- | --- | --- |
| 1 | 사전 점검 | GCE 인스턴스 상태, OpenVPN 접속, 도메인 상태 확인<br>DB 백업 수행 (Service DB) |
| 2 | 소스코드 푸시 | 로컬에서 FE/BE/AI 서버 변경사항을 각 GitHub 저장소에 푸시<br>저장소는 Private으로 유지하며 SSH 키 기반 접근 허용 |
| 3 | GCE 접속 및 코드 클론 | 각 인스턴스(GCE)에 SSH 접속<br>`git clone <repo_url>` 또는 기존 디렉토리에서 `git pull` 수행 |
| 4 | 프론트엔드 배포 | GCE 서비스 인스턴스에서 프론트엔드 repo clone<br>프론트 코드 빌드 수행<br>빌드된 정적 파일을 Nginx 루트 디렉토리(`/var/www/html` 등)로 복사 |
| 5 | 백엔드 배포 | GCE 서비스 인스턴스에서 백엔드 repo clone<br>백엔드 코드 빌드 수행<br>실행 중인 백엔드 프로세스 종료 (PID 확인 후 `kill`)<br>새 JAR 파일 실행 |
| 6 | AI 서버 배포 | GCE AI 인스턴스에서 FastAPI repo clone<br>Python 가상환경 설정 및 의존성 설치<br>실행 중인 AI 서버 프로세스 종료 (PID 확인 후 `kill`)<br>FastAPI 서버 실행 |
| 7 | 로그 확인 | 각 서비스별 실행 로그 확인 |
| 8 | 배포 확인 | 도메인 접속 확인 (GCP 방화벽 설정 포함)<br>주요 기능 테스트 수행 |
| 9 | 완료 보고 | 담당자별 완료 보고<br>배포 총괄자가 최종 배포 완료 여부 확인 후 공유 |

## 4. 예상 소요 시간 및 다운타임

- **총 소요 시간**: 약 20~30분 (각 파트 병렬 수행 시 더 단축 가능)
- **다운타임:** 서비스 프로세스 교체 구간에 약 2~3분 발생

## 5. 사용 명령어 요약

```bash
# GCP VM 접속
ssh -i ~/.ssh/gcp-ssmu-dev-key ubuntu@<GCP-VM-IP>

# GitHub에서 코드 클론(프론트엔드)
git clone git@github.com:your-org/frontend.git
cd frontend
npm install && npm run build

# 정적 파일 복사 (프론트엔드)
sudo cp -r dist/* /var/www/html/

# GitHub에서 코드 클론(백엔드)
git clone git@github.com:your-org/backend.git

# 백엔드 빌드 및 실행
cd ~/backend
./gradlew build
pkill -f 'app.jar'
nohup java -jar build/libs/app.jar &

# GitHub에서 코드 클론(AI 서버)
git clone git@github.com:your-org/ai-server.git

# FastAPI 실행 (AI 서버)
cd ~/ai-server
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
pkill -f 'uvicorn'
uvicorn main:app --host 0.0.0.0 --port 80 &
```

<hr>
<h2>6. 체크리스트 (배포 전/후)</h2>
<ul>
<li>[ ]  OpenVPN 접속 정상 여부 확인</li>
<li>[ ]  GCE 서버 4종 상태 확인 (SERVICE / DB / OpenVPN / AI)</li>
<li>[ ]  DB 백업 수행 완료 여부</li>
<li>[ ]  프론트/백/AI 소스 코드 GitHub 반영 완료 여부</li>
<li>[ ]  각 인스턴스 내 소스 코드 최신화 확인</li>
<li>[ ]  프론트/백/AI 빌드 및 실행 성공 여부</li>
<li>[ ]  도메인 접속 및 HTTPS 동작 확인</li>
<li>[ ]  주요 기능 이상 여부 확인</li>
</ul>

<hr>
<h2>참고 사항</h2>
<ul>
<li>서버 네이밍: <code>GCP-SSMU-DEV-*</code></li>
<li>도메인: Route53 + 가비아 등록 도메인 사용</li>
<li>VPC: Public-NAT-Private 구성, OpenVPN은 Public 서브넷에 위치</li>
<li>GCP VM은 Public IP 기반 직접 호출 구조 (HTTPS 인증은 추후 고려 가능)</li>
<li>DB 인스턴스는 Compute Engine에 DBMS 엔진 직접 설치 방식 사용</li>
</ul>
<!-- notionvc: 439a98a5-2b6d-49bc-8ea1-62ac761183e1 -->
</dir>
</details>

<details>
<summary>도입 배경 및 한계 분석</summary>
<div markdown="1">
## ✅ 도입 배경

- 개발 초기 단계에서는 자동화 도입보다는 환경 구성과 서비스 기능 개발에 집중해야 한다고 판단.
- 팀 내에서 빠른 피드백과 배포를 위해 GCP Compute Engine 기반의 수동 배포(Big Bang 방식)를 선택했다.
- 리소스 수가 적고 팀 내 DevOps 경험을 축적하는 단계에서 명시적인 수작업 절차는 통제 가능한 리스크로 판단된다.
- **FTP나 SCP 방식 대신 GitHub에서 직접 `git clone` / `pull`을 수행하는 방식**을 채택함으로써, 다음과 같은 이점을 확보했다:
  - 빌드 결과물 대신 **소스 코드 자체를 전송**하여 로컬과 서버 간 코드 일관성을 유지할 수 있음
  - Git 기반 배포는 **변경 이력 관리, 커밋 단위의 협업**, **CI/CD로의 확장성**에서도 이점을 가짐
  - 반면, FTP 방식은 수동 파일 업로드 중 누락/오류 위험이 존재하고, 코드 변경 이력 추적이 어려움
- **OpenVPN을 통한 Private Subnet 접근**, **DBMS 직접 설치**, **수동 로그 확인** 등의 방식은 **전체 배포 과정을 팀이 직접 통제하고 이해할 수 있는 구조**를 제공했다.
- **비용 최적화 또한 중요한 고려사항이었다.** GCP에서는 신규 계정당 $300 상당의 크레딧을 제공하기 때문에, 초기에 과도한 비용을 들이지 않고도 VM 기반의 실제 운영 환경을 구성할 수 있다.

## ⚠️ 한계 및 문제점
### 📌 기술적 한계
- **높은 다운타임 가능성**: 수동 프로세스 중에는 서비스가 중단되며, 사용자가 실시간으로 영향을 받을 수 있다.
- **운영 환경 불일치 가능성**: 로컬에서 실행한 것과 실제 서버에서 실행한 것이 다를 수 있으며, 그 차이를 확인하고 대응하기 어렵다.
- **롤백 구조 미흡**: 문제가 발생했을 때 이전 상태로 쉽게 되돌릴 수 있는 체계(예: 버전 스냅샷, 태그 기반 배포 등)가 없다.

### 📌 운영 및 관리 측면 한계
- **확장성 부족**: 단일 서버에 모든 서비스(FE/BE)를 배포하기 때문에, 트래픽이 증가하거나 인스턴스 하나가 장애를 일으킬 경우 전체 서비스가 중단될 수 있다.
- **히스토리/자동화 부재**: 누가 언제 어떤 방식으로 배포했는지에 대한 기록이 명확하지 않고, 운영 자동화도 전무한 상태이다.
</dir>
</details>
<html>
<body>
<!--StartFragment--><h1>배포 절차 설명서</h1>
<h1>빅뱅 배포</h1>
<h3>1. 배포 개요</h3>
<ul>
<li><strong>배포 방식</strong>: 일괄 수작업 배포 (Big Bang)</li>
<li><strong>배포 환경</strong>: GCP Compute Engine 기반 OpenVPN 인스턴스, FE &amp; BE 인스턴스, AI 서버 인스턴스, DB 인스턴스 (총 4개)</li>
<li><strong>배포 대상</strong>: 프론트엔드, 백엔드, AI, DB 모두 GCE에 수동 배포</li>
<li><strong>접속 방식</strong>: OpenVPN을 통해 Nat Subnet &amp; Private Subnet 상의 인스턴스에 접근</li>
<li><strong>도구</strong>: SSH, Git, GCP</li>
</ul>
<hr>
<h3>2. 담당자 역할</h3>

역할 | 담당자 | 설명
-- | -- | --
배포 총괄 | 팀 리더(무무) | 전체 배포 진행 상황 파악 및 오류 발생 시 롤백 결정
프론트 배포 준비 | FE 담당자(에밀리) | 프론트엔드 코드 작성 및 GitHub에 업로드
백엔드 배포 준비 | BE 담당자(무무) | 백엔드 코드 작성 및 GitHub에 업로드, DB 상태 확인, 데이터 백업
네트워크 | 클라우드 담당자 | OpenVPN, 도메인, 보안 그룹 등 설정 확인
AI 서버 | AI 담당자 | GCP AI 서버 구축 및 GitHub에 코드 업로드


<ul>
<li>DB 백업 수행 (Service DB) |
| 2 | 소스코드 푸시 | - 로컬에서 FE/BE/AI 서버 변경사항을 각 GitHub 저장소에 푸시</li>
<li>저장소는 Private으로 유지하며 SSH 키 기반 접근 허용 |
| 3 | GCE 접속 및 코드 클론 | - 각 인스턴스(GCE)에 SSH 접속</li>
<li><code>git clone &lt;repo_url&gt;</code> 또는 기존 디렉토리에서 <code>git pull</code> 수행 |
| 4 | 프론트엔드 배포 | - GCE 서비스 인스턴스에서 프론트엔드 repo clone</li>
<li>프론트 코드 빌드 수행</li>
<li>빌드된 정적 파일을 Nginx 루트 디렉토리(<code>/var/www/html</code> 등)로 복사 |
| 5 | 백엔드 배포 | - GCE 서비스 인스턴스에서 백엔드 repo clone</li>
<li>백엔드 코드 빌드 수행</li>
<li>실행 중인 백엔드 프로세스 종료 (PID 확인 후 <code>kill</code>)</li>
<li>새 JAR 파일 실행 |
| 6 | AI 서버 배포 | - GCE AI 인스턴스에서 FastAPI repo clone</li>
<li>Python 가상환경 설정 및 의존성 설치</li>
<li>실행 중인 AI 서버 프로세스 종료 (PID 확인 후 <code>kill</code>)</li>
<li>FastAPI 서버 실행 |
| 7 | 로그 확인 | - 각 서비스별 실행 로그 확인 |
| 8 | 배포 확인 | - 도메인 접속 확인 (GCP 방화벽 설정 포함)</li>
<li>주요 기능 테스트 수행 |
| 9 | 완료 보고 | - 담당자별 완료 보고</li>
<li>배포 총괄자가 최종 배포 완료 여부 확인 후 공유 |</li>
</ul>
<hr>
<h3>4. 예상 소요 시간 및 다운타임</h3>
<ul>
<li><strong>총 소요 시간</strong>: 약 20~30분 (각 파트 병렬 수행 시 더 단축 가능)</li>
<li><strong>다운타임:</strong> 서비스 프로세스 교체 구간에 약 2~3분 발생</li>
</ul>
<hr>
<h3>5. 사용 명령어 요약</h3>
<pre><code># GCP VM 접속
ssh -i KEYPAIR-GCP.pem ubuntu@&lt;GCP-IP&gt;

# GitHub에서 코드 클론(프론트엔드)
git clone git@github.com:your-org/frontend.git
cd frontend
npm install &amp;&amp; npm run build

# 정적 파일 복사 (프론트엔드)
sudo cp -r dist/* /var/www/html/

# GitHub에서 코드 클론(백엔드)
git clone git@github.com:your-org/backend.git

# 백엔드 빌드 및 실행
cd ~/backend
./gradlew build
pkill -f 'spring-server'
nohup java -jar build/libs/app.jar &amp;

# GitHub에서 코드 클론(AI 서버)
git clone git@github.com:your-org/ai-server.git

# FastAPI 실행 (AI 서버)
cd ~/ai-server
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
pkill -f 'uvicorn'
uvicorn main:app --host 0.0.0.0 --port 80 &amp;
</code></pre>
<hr>
<h3>6. 체크리스트 (배포 전/후)</h3>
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
<h3>7. 특이사항 및 한계</h3>
<ul>
<li>수동 배포 과정에서 다운타임이 직접 발생할 수 있으며, 실시간 트래픽이 존재할 경우 사용자 영향 있음</li>
<li>GitHub clone 및 프로세스 재시작 타이밍 조율 실패 시 서비스 일시적 불안정 가능성</li>
<li>단일 서버 장애 시 전체 서비스 중단 위험 존재</li>
<li>배포 히스토리 및 롤백 구조 미흡 (커밋 태그 또는 시스템 스냅샷 필요)</li>
<li>수동 관리이므로 추후 오토스케일링, 헬스체크, 무중단 배포 전략 도입 필요</li>
</ul>
<hr>
<h3>참고 사항</h3>
<ul>
<li>서버 네이밍: <code>GCP-SSMU-DEV-*</code></li>
<li>도메인: Route53 + 가비아 등록 도메인 사용</li>
<li>VPC: NAT-Public-Private 구성, OpenVPN은 Public 서브넷에 위치</li>
<li>GCP VM은 Public IP 기반 직접 호출 구조 (HTTPS 인증은 추후 고려 가능)</li>
<li>DB 인스턴스는 Compute Engine에 DBMS 엔진 직접 설치 방식 사용</li>
</ul>
<!-- notionvc: 5e35d122-acc4-4021-a19a-371aaf2fc05b --><!--EndFragment-->
</body>
</html>
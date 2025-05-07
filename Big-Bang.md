# 💡 도입 배경

### 1. GCP 기반 인프라 선택 이유

- **협업에 유리한 환경**: 로컬에서 발생할 수 있는 환경 불일치, 포트 충돌, 보안 설정 이슈 등을 회피하고, 클라우드 환경에서 일관된 개발 및 배포 환경 제공
- **비용 절감**: GCP는 신규 사용자에게 $300 크레딧을 제공하여, 예산이 제한된 초기 팀에 적합
- **IaaS 학습 기회 제공**: VM, 방화벽, IP 구성, 서브넷 등 클라우드 인프라 구성에 대한 실습 기반 마련
- **AWS 전환 고려**: AWS와 유사한 구조 덕분에, 향후 마이그레이션 시 전환 부담이 적음

### 2. Big Bang 방식 수동 배포 채택 배경

- **빠른 MVP 출시**: 초기에는 기능 개발과 피드백 확보가 핵심이기 때문에 자동화보다는 수작업 배포를 통해 각 서비스 흐름을 명확히 이해
- **팀 내 인프라 이해도 증진**: 배포 과정 전체를 직접 경험함으로써 구성원들이 서비스 인프라 전반에 대한 감각과 책임 의식을 가질 수 있음

> 💡 Big Bang 배포란? 모든 컴포넌트를 한 번에 수동으로 설치 및 배포하는 전략으로, 초기 서비스 개발 및 팀 숙련도 향상에 적합한 방식이다.
> 

## 🖥️ GCP Compute Engine 단일 인스턴스 배포 구조

- 하나의 인스턴스에 **프론트엔드(Next.js)**, **백엔드(Spring Boot)**, **AI 서버(FastAPI)**, **DB(MySQL)** 을 모두 구성하여 배포
- **도메인 연결** 및 **정적 리소스 서빙**을 위해 `Nginx` 웹서버를 도입

## 🌍 도메인 및 DNS 설정

- 도메인은 가비아에서 구매, GCP Cloud DNS를 통해 네임서버 설정 및 A레코드로 고정 IP와 연동
- Cloud DNS는 GCP와 네이티브하게 통합되어, 복잡한 외부 DNS 설정 없이 도메인 관리 가능
- 서브도메인(`fe.domain.com`, [`api.domain.com`](http://api.domain.com) 등) 을 설정하여 구조적 URL 구성 가능
- 특히 **OAuth2 기반 로그인**을 도입한 서비스 특성 상, **Redirect URI에 사용할 고정 도메인 확보가 필수적**임

### 📑 서브도메인 매핑 정책
서비스 영역 | 서브도메인 | 포트/라우팅 방식 | 설명
-- | -- | -- | --
프론트엔드 (Next.js) | www.careerbee.co.kr | 80, 443 (Nginx 정적 서빙) | Nginx를 통해 /var/www/html 경로에 있는 빌드 파일 제공
백엔드 (Spring Boot) | api.careerbee.co.kr | 8080 (직접 접근 또는 Nginx를 통한 라우팅) | REST API 요청 처리
AI 서버 (FastAPI) | ai.careerbee.co.kr | 8000 (직접 접근 또는 Nginx를 통한 라우팅) | AI 모델 응답 처리용 API
DB (MySQL) | - (내부용) | 3306 (내부 접속) | 외부 비공개, 서버 내 서비스 간 접근만 허용



## 🌐 Nginx 도입 배경 및 구성 방식

- **프론트엔드 정적 리소스(HTML/CSS/JS) 서빙**을 위해 경량 웹 서버 필요
- Nginx는 높은 성능과 안정성, 리버스 프록시 기능까지 지원해 초기 구성에 적합
- `/var/www/html` 경로에 빌드된 정적 리소스를 배치하고, `index.html`을 기본 엔트리로 설정
- 백엔드 및 AI API 요청은 이후 Nginx 리버스 프록시 또는 별도 포트로 분리 운영 가능

## 📦 정적 파일 저장 전략

- 프로필 이미지, 기업 이미지 등 개발 초기부터 정적 리소스를 활용하는 우리 서비스의 특성을 반영하여 GCP Cloud Storage를 사용하여 저장
- DB 또는 로컬에 이진수(바이트 배열) 형태로 저장하는 방식은 관리와 확장에 불리함
- URL만 DB에 저장함으로써, 스토리지와 연동된 효율적인 미디어 관리 가능

# 📜 배포 절차 설명서

## 1. 배포 개요

- **배포 방식**: 일괄 수작업 배포 (Big Bang)
- **배포 환경**: GCP Compute Engine 인스턴스 (총 1개)
- **배포 대상**: 프론트엔드, 백엔드, AI 서버, DB 전부 단일 인스턴스에서 운영
- **접속 방식**: SSH를 통한 직접 접속
- **도구**: SSH, Git, Nginx, Python (venv), Java (Gradle), MySQL

---

## 2. 담당자 역할


역할 | 담당자 | 설명
-- | -- | --
배포 총괄 | 팀 리더(무무) | 전체 배포 흐름 관리, 타임라인 조율 및 오류 발생 시 롤백 여부 결정
소스 코드 준비 및 전송 | 각 파트별 담당자(에밀리, 무무, 엘리나·다인) | FE/BE/AI 각 파트의 최신 코드를 클라우드 담당자 PC에서 준비 후 인스턴스로 전송 (scp)
프론트 빌드 및 배포 | 클라우드 담당자(모건, 준) | GCE에서 프론트엔드 코드 빌드 → 정적 리소스 복사 및 Nginx 설정 확인 및 재시작
백엔드 빌드 및 배포 | 클라우드 담당자(모건, 준) | GCE에서 Gradle 빌드 → 기존 JAR 종료 후 새로운 JAR 실행 (nohup)
AI 서버 빌드 및 배포 | 클라우드 담당자(모건, 준) | GCE에서 Python 가상환경 활성화 → 의존성 설치 및 Uvicorn 프로세스 교체
도메인 및 인프라 점검 | 클라우드 담당자(모건, 준) | 도메인 연결 상태, 인스턴스 리소스(CPU, 디스크 등), 보안 그룹/방화벽 상태 확인
기능 테스트 및 완료 보고 | 각 파트별 담당자(에밀리, 무무, 엘리나·다인) | FE/BE/AI 각 파트의 주요 기능 작동 여부 확인 후 완료 보고

---

## 3. 배포 절차


단계 | 절차 | 상세 설명
-- | -- | --
1 | 사전 점검 | GCE 인스턴스 상태(CPU/메모리/디스크), 도메인 연결 상태, 방화벽 설정 확인
2 | 소스 코드 전송 | 클라우드 담당자 PC에서 FE/BE/AI 소스코드를 각각 GCE 인스턴스로 scp 복사
3 | GCE 접속 | 인스턴스(GCE)에 SSH 접속
4 | 프론트엔드 빌드 및 배포 | Node.js 및 Nginx 설치 후, 프론트엔트 빌드 수행(pnpm install && pnpm build) → 빌드 된 정적 리소스를 Nginx 루트 디렉토리(/var/www/html 등)로 복사
5 | 백엔드 빌드 및 배포 | JDK 환경에서 Gradle 빌드 수행 (./gradlew build) → 실행 중인 백엔드 프로세스 종료 ( pkill) 후 최신 JAR 파일 실행
6 | AI 서버 배포 | Python 가상환경 진입 → 필요 시 의존성 설치 (pip install -r requirements.txt) → 실행 중인 프로세스 교체
7 | 로그 확인 | 각 서버 로그(nohup, uvicorn, nginx 등) 확인하여 정상 작동 여부 점검
8 | 도메인 접근 확인 | FE/BE/AI 경로가 연결된 도메인 주소로 접근 가능 여부 확인 및 주요 기능 테스트 수행  
9 | 완료 보고 | 담당자별 완료 보고, 배포 총괄자가 최종 배포 완료 여부 확인 후 공유


---

## 4. 예상 소요 시간 및 다운타임

- **총 배포 시간**: 약 20~30분 (병렬 진행 시 15분 내외)
- **서비스 중단 가능성**: 각 서버/파일 교체 구간에 2~3분 이내의 다운타임 발생 가능
- **배포 시간대 권장**:
    
    ⏰ **새벽 2시~5시 (트래픽 최소 시간대)**
    
    → 우리 서비스의 주요 타겟이 직장인/구직자이므로 출퇴근·점심시간 외 시간대에 진행
    

## 5. 배포 체크리스트 (배포 전/후)


구분 | 항목 | 확인
-- | -- | --
배포 전 | GCE 인스턴스 상태 확인 (CPU/메모리/디스크) |  
  | 도메인 연결 및 DNS 전파 완료 여부 확인 |  
  | 방화벽 설정 (80/443/8000/3306 포트 등) 정상 적용 여부 |  
  | FE/BE/AI 최신 코드 클라우드 담당자 PC에 준비 |  
배포 중 | scp를 통해 FE/BE/AI 소스코드를 인스턴스에 복사 |  
  | SSH 접속 후 빌드 수행 (npm run build, ./gradlew build, pip install ...) |  
  | FE → 정적 파일 복사 + Nginx 재시작 |  
  | BE → 기존 프로세스 종료 후 JAR 재실행 |  
  | AI → 가상환경 활성화 및 Uvicorn 재실행 |  
  | MySQL 실행 상태 및 연결 테스트 |  
배포 후 | 도메인 접근 시 FE 정상 렌더링 여부 |  
  | 주요 API 동작 확인 (회원가입, 로그인, DB 반영 등) |  
  | AI 서버 연동 기능 테스트 |  
  | MySQL DB 상태 및 데이터 확인 (SELECT * FROM ...) |  
  | 담당자 완료 보고 및 최종 승인 |  


---

## 6. 사용 명령어 요약

### 📁 디렉토리 구조 (배포 담당자 로컬)

```bash
배포 담당자 로컬
└── deploy/
    ├── scripts/
    │   ├── deploy.sh
    │   └── rollback.sh
    ├── frontend/
    │   └── dist/
    ├── backend/
    │   └── build/libs/app.jar
    └── ai-server/
        └── ...

```

---

### 🔐 파일 전송 방식: SCP

| 항목 | FTP | SCP |
| --- | --- | --- |
| **보안** | 암호화 없음 | **SSH 기반 암호화 전송** |
| **자동화 연계** | GUI 친화, 자동화 어려움 | **CLI 기반 자동화에 최적화** |
| **방화벽 설정** | Passive 모드 포트 다수 개방 필요 | **기본 22번 포트만 허용** |

> ✅ MVP/테스트 환경에서는 보안성과 편의성을 고려하여 SCP 사용을 선택
> 

---

### 📦 `deploy.sh` – 배포 스크립트
※ 모든 명령어는 deploy/scripts 디렉토리 기준

```bash
#!/bin/bash

SERVER_USER=ssmu-morgan
SERVER_IP=34.64.180.54
SSH_KEY=~/.ssh/gcp-ssmu-dev-key
JAR_NAME=careerbee-0.0.1-SNAPSHOT.jar
PROFILE=dev

# 백엔드 JAR 빌드 아티팩트 경로
LOCAL_JAR_PATH=../backend/3-team-CareerBee-be/build/libs/$JAR_NAME
REMOTE_RELEASE_DIR=~/release
REMOTE_APP_LINK=~/app.jar

TIMESTAMP=$(date +%Y%m%d%H%M%S)
REMOTE_JAR_PATH=$REMOTE_RELEASE_DIR/app-$TIMESTAMP.jar

echo "[1] 백엔드 JAR 전송 중..."
scp -i $SSH_KEY $LOCAL_JAR_PATH $SERVER_USER@$SERVER_IP:$REMOTE_JAR_PATH


echo "[2] 프론트엔드 정적 파일 전송 중..."
scp -i $SSH_KEY -r ../frontend/dist/* $SERVER_USER@$SERVER_IP:/var/www/html/


echo "[3] AI 서버 소스코드 전송 중..."
scp -i $SSH_KEY -r ../ai-server $SERVER_USER@$SERVER_IP:~/ai-server/


echo "[4] 백엔드 실행 중단 및 재시작..."
ssh -i $SSH_KEY $SERVER_USER@$SERVER_IP <<EOF
  pkill -f '$JAR_NAME' || echo "기존 백엔드 없음"
  mkdir -p $REMOTE_RELEASE_DIR ~/logs
  ln -sf $REMOTE_JAR_PATH $REMOTE_APP_LINK
  nohup java -jar -Dspring.profiles.active=$PROFILE $REMOTE_APP_LINK > ~/logs/backend.log 2>&1 &
EOF


echo "[5] AI 서버 재시작..."
ssh -i $SSH_KEY $SERVER_USER@$SERVER_IP <<EOF
  cd ~/ai-server
  python3 -m venv venv && source venv/bin/activate || source venv/bin/activate
  pip install -r requirements.txt
  pkill -f 'uvicorn' || echo "기존 AI 없음"
  nohup uvicorn main:app --host 0.0.0.0 --port 8000 > ~/logs/ai.log 2>&1 &
EOF


echo "✅ 배포 완료"


```

---

### 🔁 `rollback.sh` – 롤백 스크립트

```bash
#!/bin/bash

SERVER_USER=ubuntu
SERVER_IP=<GCP-VM-IP>
SSH_KEY=~/.ssh/gcp-ssmu-dev-key

echo "[1] 최신 이전 버전으로 롤백 중..."

ssh -i $SSH_KEY $SERVER_USER@$SERVER_IP <<EOF
  PREV_JAR=\$(ls -t ~/release/app-*.jar | sed -n 2p)
  if [ -z "\$PREV_JAR" ]; then
    echo "❌ 롤백 가능한 이전 버전이 없습니다."
    exit 1
  fi
  echo "🔁 롤백 대상: \$PREV_JAR"
  pkill -f 'app.jar'
  ln -sf \$PREV_JAR ~/app.jar
  nohup java -jar ~/app.jar > ~/logs/backend_rollback.log 2>&1 &
EOF

echo "✅ 롤백 완료"

```

---

### 📌 스크립트 실행 방법

```bash
# 배포 실행
cd deploy/scripts
bash deploy.sh

# 롤백 실행
bash rollback.sh
```

---

### ✅ 추가 고려사항

- **왜 `rollback.sh`에 백엔드만 있는가?**
    - 개발 파트의 특성을 고려하였다.

| 항목 | 설명 |
| --- | --- |
| **백엔드** | `.jar` 파일 단위로 버전 스냅샷을 보관하기 쉬움 → `~/release/` 디렉토리에 타임스탬프 버전 유지 가능 |
| **프론트엔드** | `dist/` 정적 파일은 버전 관리가 되지 않으므로, 롤백 시 별도 백업 정책이 필요함 |
| **AI 서버** | Python 환경은 `main.py` 수정 내용이 git 관리되지 않거나, 의존성에 따라 예기치 않은 동작 발생 가능 → 단순 롤백보다 **재배포가 일반적** |

> 따라서 백엔드처럼 롤백이 명확하게 필요한 경우만 롤백 스크립트를 따로 관리하고,
나머지는 문제가 발생하면 다시 빌드된 최신 버전으로 재배포하는 방식이 현 상황에서 더 안정적이라고 판단
> 
## 7. 장애 대응 시나리오

### 🛠️ 장애 발생 시 대응 시나리오 요약표

| 서비스 영역 | 주요 증상 | 즉시 조치 | 담당자 | 복구 방법 |
|-------------|-----------|------------|---------|------------|
| **프론트엔드** (React.js) | 화면 비정상 렌더링, 404 오류, JS 실행 오류 등 | 브라우저 콘솔 확인, 배포된 `index.html` 및 정적 파일 확인 | FE (에밀리) | `dist/` 재빌드 후 Nginx 재시작 및 정적 파일 재배포 |
| **백엔드** (Spring Boot) | API 500 오류, 응답 없음 | `backend.log` 확인, 백엔드 프로세스 상태 점검 | BE (무무) | `rollback.sh` 실행 → 이전 `.jar`로 복구 |
| **AI 서버** (FastAPI) | 기능 응답 지연 또는 502/504 오류 | `ai.log` 확인, `uvicorn` 상태 점검 | AI (엘리나, 다인) | 가상환경(`venv`) 재실행, 필요 시 `main.py` 수정 후 재시작 |
| **DB** (MySQL) | 로그인, 저장, 조회 기능 실패 / DB 연결 오류 | `mysql` 상태 확인, 3306 포트 접근 점검 | BE (무무), 클라우드 (준) | `systemctl restart mysql`, 필요 시 `mysqldump` 기반 복구 |
| **전체 인스턴스** (GCE) | 모든 서비스 응답 불가, SSH 접속 불가 | GCP Console로 인스턴스 접근 시도 | 클라우드 (모건) | VM 재시작 또는 새로운 인스턴스에서 재배포 진행 |


---

# **🖼️ 수작업 배포 아키텍처 다이어그램**

![SSMU-MVP](https://github.com/user-attachments/assets/2783918f-01ff-4bbc-b1b2-e446349be538)

---

### 🧱 주요 구성 요소

- **VPC (SSMU-DEV)**
    - CIDR: `192.168.0.0/16`
- **Public Subnet (SUBNET-SSMU-DEV-PUBLIC-Azone)**
    - CIDR: `192.168.10.0/24`
    - GCP 리전: `asia-northeast3a`
- **Compute Engine (FE + BE + AI + DB)**
    - 머신 유형: `g2-standard-4`
      - vCPU: 4개, 메모리(RAM): 16GB
    - 프론트/백엔드, AI 처리 로직, 데이터베이스가 모두 포함된 단일 VM
    - 퍼블릭 IP가 할당되어 있고, Cloud DNS를 통해 도메인으로 접근 가능
    - 사용자 요청과 개발자 배포 모두 이 인스턴스를 중심으로 이루어짐
- **Cloud DNS**
    - 사용자 요청을 퍼블릭 IP로 전달
    - 도메인 기반 접근이 가능하도록 설정
- **Cloud Storage**
    - 정적 리소스(이미지, 파일 등) 저장 용도로 연동
- **Dev**
    - 개발자는 외부에서 `scp`, `ssh`을 통해 직접 서버에 배포

---

# **⚠️한계**점 및 문제점 + 해결 방안

### 🧍 사용자 입장에서의 문제점

| 문제 | 설명 | ✅ 해결 방안 |
| --- | --- | --- |
| **느린 응답 속도** | 단일 VM에서 모든 트래픽 처리로 인해 병목 발생(동시 접속 시 성능 저하) | 서비스들을 Nginx 기반 포트 분리로 우선 대응하고, 장기적으로는 GKE, Cloud Run 등 분산 인프라로 전환 |
| **잦은 중단** | 설정 충돌, 수동 배포 중단 등으로 인한 예기치 않은 오류(서버 다운) | 배포 전 프로세스 점검 및 로그 확인을 철저히 하며, 헬스체크 기반 자동 복구 구조 도입 |
| **보안 미흡** | HTTPS 미적용, 포트 과다 노출로 인해 정보 유출 위험 | Let's Encrypt를 통한 SSL 적용, 외부 포트는 Nginx로 통합하고 방화벽 정책을 엄격히 설정 |
| **다운타임 발생** | 배포 중 서비스 접속 불가 | 새벽 시간 배포 및 Nginx의 무중단 설정 적용, 이후 Blue/Green 방식 도입으로 무중단 배포 실현 |
| **사용자 신뢰 저하** | 장애 시 느린 대응, 반복된 문제로 사용자 경험(신뢰) 저하 | 빠른 복구 절차 매뉴얼화 및 장애 감지 알림 시스템 도입으로 대응 시간 최소화 |

### 👨‍💻 개발자 입장에서의 문제점

| 문제 | 설명 | ✅ 해결 방안 |
| --- | --- | --- |
| **수동 배포 부담** | 반복적인 `scp`, `ssh` 수동 배포로 인한 실수 가능성 | 배포 스크립트를 정비하고, GitHub Actions 등 CI/CD 자동화로 전환 |
| **환경 불일치** | 로컬/운영 환경 차이로 실행 오류 발생 | `.env` 환경 통일 및 Docker 기반 실행 환경으로 일관성 확보 |
| **디버깅 어려움** | 로그 분산 및 부족으로 장애 원인 추적 어려움 | 로그 경로를 통일하고, Cloud Logging, Sentry 등 도구로 모니터링 강화 |
| **테스트 자동화 미비** | 릴리즈 전 수동 테스트만 존재 | 간단한 셸 테스트부터 시작해 CI 파이프라인 내 테스트 자동화 구현 |
| **확장성 부족** | 모든 기능이 하나의 서버에 집중되어 있어, 기능/트래픽 증가에 따른 시스템 대응 한계 | Nginx에서 기능을 분리하고, 점진적으로 GKE 또는 Cloud Run 기반의 유연한 구조로 이전 |
| **롤백 체계 미흡** | FE/AI는 되돌릴 구조 없이 재배포만 가능 | 프론트는 dist/ 백업 및 symlink 활용, AI는 Docker 이미지 및 git 버전 관리로 일관된 롤백 구조 확립 |
| **백업 전략 없음** | DB/정적 리소스 손실 시 복구 불가 | `mysqldump` + 이미지 ZIP 백업을 시작으로, Cloud SQL 및 Cloud Storage의 정기 백업 구조 도입 |
| **보안 취약** | SSH 키 공유, 포트 노출 등으로 보안 위험 증가 | GCP OS Login으로 사용자별 SSH 분리, IAM 권한 제어, VPC 내부망 활용 |
| **모니터링 부재** | 장애 발생 인지 지연, 서버 상태를 실시간으로 파악하기 어려움 | `top`, `tail` 등 기본 명령어 자동화 후, Cloud Monitoring, Slack Alert 연동으로 실시간 대응 체계 구축 |

> 📌 본 페이지는 **2025년 5월 7일**에 마지막으로 업데이트되었습니다.
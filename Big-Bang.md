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

| 역할 | 담당자 | 설명 |
| --- | --- | --- |
| 배포 총괄 | 팀 리더(무무) | 전체 배포 진행 상황 파악 및 오류 발생 시 롤백 결정 |
| 프론트 배포 준비 | FE 담당자(에밀리) | 프론트엔드 코드 최신화 및 빌드 |
| 백엔드 배포 준비 | BE 담당자(무무) | 백엔드 코드 최신화 및 빌드, DB 상태 확인 |
| AI 서버 배포 준비 | AI 담당자(엘리나, 다인) | FastAPI 서버 의존성 정리 및 실행 |
| 배포 진행 | 클라우드 담당자(모건, 준) | 도메인 연결, 보안 그룹, 인스턴스 상태 확인 |

---

## 3. 배포 절차

단계 | 절차 | 상세 설명
-- | -- | --
1 | 사전 점검 | GCE 인스턴스 상태, 도메인 상태 확인, 보안 그룹 확인
2 | 로컬 빌드 | 로컬에서 FE/BE/AI 설정 최신화 및 빌드
3 | GCE 접속 | 인스턴스(GCE)에 SSH 접속
4 | 프론트엔드 배포 | Nginx 설치 후, 빌드 된 정적 리소스를 Nginx 루트 디렉토리(/var/www/html 등)로 복사
5 | 백엔드 배포 | 실행 중인 백엔드 프로세스 종료 (PID 확인 후 kill)<br>최신 JAR 파일 실행
6 | AI 서버 배포 | FastAPI용 venv 구성 및 실행 중인 프로세스 교체
7 | 로그 확인 | 각 서버 로그(nohup, uvicorn, nginx 등) 확인하여 정상 작동 여부 점검
8 | 도메인 접근 확인 | FE/BE/AI 경로가 연결된 도메인 주소로 접근 가능 여부 확인<br>주요 기능 테스트 수행
9 | 완료 보고 | 담당자별 완료 보고, 배포 총괄자가 최종 배포 완료 여부 확인 후 공유

---

## 4. 예상 소요 시간 및 다운타임

- **총 배포 시간**: 약 20~30분 (병렬 진행 시 15분 내외)
- **서비스 중단 가능성**: 각 서버/파일 교체 구간에 2~3분 이내의 다운타임 발생 가능
- **배포 시간대 권장**:
    
    ⏰ **새벽 2시~5시 (트래픽 최소 시간대)**
    
    → 우리 서비스의 주요 타겟이 직장인/구직자이므로 출퇴근·점심시간 외 시간대에 진행
    

## 5. 배포 체크리스트 (배포 전/후)

| 구분 | 항목 | 확인 |
| --- | --- | --- |
| 배포 전 | GCE 인스턴스 상태 확인 (CPU/메모리/디스크) |  |
|  | 도메인 연결 및 DNS 전파 완료 여부 확인 |  |
|  | 방화벽 설정 (80/443/8000/3306 포트 등) 정상 적용 여부 |  |
|  | FE/BE/AI 최신 코드 로컬에서 빌드 완료 |  |
| 배포 중 | SSH 접속 후 디렉토리 정리 및 최신 코드 반영 |  |
|  | FE → 정적 파일 복사 + Nginx 재시작 |  |
|  | BE → 기존 프로세스 종료 후 JAR 재실행 |  |
|  | AI → 가상환경 활성화 및 Uvicorn 재실행 |  |
|  | MySQL 실행 상태 및 연결 테스트 |  |
| 배포 후 | 도메인 접근 시 FE 정상 렌더링 여부 |  |
|  | 주요 API 동작 확인 (회원가입, 로그인, DB 쓰기 등) |  |
|  | AI 서버 연동 기능 테스트 |  |
|  | MySQL DB 상태 및 데이터 확인 (`SELECT * FROM ...`) |  |
|  | 전 파트 담당자 완료 보고 및 최종 승인 |  |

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
!/bin/bash

SERVER_USER=ubuntu
SERVER_IP=<GCP-VM-IP>
SSH_KEY=~/.ssh/gcp-ssmu-dev-key

echo "[1] 백엔드 JAR 전송 중..."
scp -i $SSH_KEY ../backend/build/libs/app.jar $SERVER_USER@$SERVER_IP:~/release/app-$(date +%Y%m%d%H%M%S).jar

echo "[2] 프론트엔드 정적 파일 전송 중..."
scp -i $SSH_KEY -r ../frontend/dist/* $SERVER_USER@$SERVER_IP:/var/www/html/

echo "[3] AI 서버 소스코드 전송 중..."
scp -i $SSH_KEY -r ../ai-server $SERVER_USER@$SERVER_IP:~/ai-server/

echo "[4] 백엔드 실행 중단 및 재시작..."
ssh -i $SSH_KEY $SERVER_USER@$SERVER_IP <<EOF
  pkill -f 'app.jar' || echo "기존 백엔드 없음"
  ln -sf \$(ls -t ~/release/app-*.jar | head -n 1) ~/app.jar
  nohup java -jar ~/app.jar > ~/logs/backend.log 2>&1 &
EOF

echo "[5] AI 서버 재시작..."
ssh -i $SSH_KEY $SERVER_USER@$SERVER_IP <<EOF
  cd ~/ai-server
  source venv/bin/activate || python3 -m venv venv && source venv/bin/activate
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

# **⚠️한계**점 및 문제점

### 🧍 사용자 입장에서의 문제점

- **느린 응답 속도**: 단일 VM에 모든 서비스가 몰려있어, 동시 접속 시 성능 저하
- **잦은 오류 및 중단**: 수동 설정 및 배포로 인해 서버가 자주 멈추거나 예기치 않게 꺼질 수 있음
- **보안 우려**: HTTPS 미적용 또는 인증 구조가 미흡해 개인정보 보호에 대한 신뢰가 낮음
- **다운 타임:** 업데이트 배포 중 일정 시간 동안 접속할 수 없음

### 👨‍💻 개발자 입장에서의 문제점

- **수동 배포 부담**: scp를 이용한 배포는 번거롭고 실수 가능성이 높습니다.
- **환경 관리 불안정**: 개발자 로컬 환경과 운영 환경 간 설정 차이로 인해 문제가 발생하기 쉽습니다.
- **디버깅 불편**: 로그 시스템이 없어 문제가 발생해도 원인을 빠르게 파악하기 어렵습니다.
- **테스트 자동화 미비**: 릴리즈 전에 자동화된 테스트가 없어 장애 발생 가능성이 큽니다.
- **확장성 제약**: 모든 기능이 하나의 서버에 집중되어 있어, 기능 추가나 트래픽 증가 대응이 어렵습니다.

> 📌 본 페이지는 **2025년 4월 18일**에 마지막으로 업데이트되었습니다.

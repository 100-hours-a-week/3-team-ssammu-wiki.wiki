# 📐 컨테이너 구조 다이어그램
![CareerBee_Docker drawio](https://github.com/user-attachments/assets/ee1de79f-dc2e-46ff-90cc-fba2ee03a46d)



### 🧱 주요 구성 요소(AWS)

- **VPC (SSMU-DEV)**
    - CIDR: `192.168.0.0/16`
- **Public Subnet**
    - 리전: `ap-northeast-2`, 가용 영역: `ap-northeast-2a`, `ap-northeast-2c`
    - SUBNET-SSMU-DEV-PUBLIC-AZONE: `192.168.10.0/24`
    - SUBNET-SSMU-DEV-PUBLIC-CZONE: `192.168.110.0/24`
- **Nat Subnet**
  - 리전: `ap-northeast-2`, 가용 영역: `ap-northeast-2a`, `ap-northeast-2c`
  - SUBNET-SSMU-DEV-NAT-AZONE: `192.168.20.0/24`
  - SUBNET-SSMU-DEV-NAT-CZONE: `192.168.120.0/24`
- **Private Subnet**
  - 리전: `ap-northeast-2`, 가용 영역: `ap-northeast-2a`, `ap-northeast-2c`
  - SUBNET-SSMU-DEV-PRIVATE-AZONE: `192.168.30.0/24`
  - SUBNET-SSMU-DEV-PRIVATE-CZONE: `192.168.130.0/24`
- **EC2 (FE + BE)**
    - 프론트/백엔드 서버가 각각 Docker 컨테이너로 구동되는 인스턴스
    - `t3.medium`2대 사용(Auto-Scaling Group)
    - `docker-compose`명령어를 이용해 서버를 가동
    - FE는 Nginx 컨테이너와 함께 구동되며, 정적 파일을 서비스하는 역할 수행
    - **Docker 네트워크 구성**: `bridge` 기반 커스텀 네트워크 `app-net` 사용하여 FE/BE 간 내부 통신 가능
- **EC2 (OpenVPN)**
    - OpenVPN AMI로 생성한 인스턴스
    - `t3.micro` 사용
    - 고정 퍼블릭 IP가 할당되어 있으며, 보안 접속용 VPN 게이트웨이 역할
    - 개발자는 이 인스턴스를 통해 프라이빗 인스턴스에 접근
- **EC2 (Database)**
    - 백엔드 서버에서 사용하는 관계형 데이터베이스 서비스를 설치할 인스턴스
    - `t3.micro` 2대 사용(데이터베이스 이중화 - Read Replica)
    - `docker run`명령어를 이용해 데이터베이스 서버(RDBMS)를 가동
    - 별도의 private subnet에 위치하여 데이터 보존성과 안정성 확보
- **Route53**
    - 도메인 관리 서비스
    - 사용자 요청을 ALB를 통해 EC2 인스턴스로 전달(도메인과 연결됨)
- **S3 Bucket(images)**
    - 정적 리소스(이미지, 파일 등) 저장 용도로 연동
    - 향후 애플리케이션 로그 및 분석 데이터를 적재하는 용도로도 확장 가능
- **Developer**
    - GitHub Actions를 통해 빌드된 Docker 이미지를 ECR에 Push
    - OpenVPN을 통해 인스턴스에 접근하여 `docker-compose pull` → `up -d` 명령으로 배포 수행

### 🧱 주요 구성 요소 (GCP)

- **VPC (SSMU-AI)**
    - CIDR: `10.0.0.0/16`
- **Public Subnet (SUBNET-SSMU-AI-PUBLIC)**
    - CIDR: `10.0.10.0/24`
- **GCP Compute Engine – AI 서버 (Standard VM)**
    - Chroma DB/FastAPI 서버가 각각 Docker 컨테이너로 구동되는 인스턴스
    - `e2-medium` 사용
    - **Docker 네트워크 구성**: 사용자 정의 네트워크 `ai-net`을 활용하여 FastAPI ↔ ChromaDB 간 통신 구현
- **GCP Compute Engine – GPU 서버 (AI 모델 전용)**
    - AI 모델 (LLM 기반 추론 서버)을 구동하는 인스턴스
    - `g2-standard-8` 사용

---

# ⚓ 컨테이너 배포 전략 설계

## **🧩** 도입 배경 및 필요성

- **환경 일관성 확보**: 개발자의 로컬 환경과 서버 환경 간의 차이(예: OS, 패키지 버전, 설정 파일 등)로 인해 발생할 수 있는 실행 오류를 제거
- **배포 속도 개선**: 이미지 단위 배포로 평균 배포 시간 15~20분 → 5분 이내로 단축
- **운영 자동화 기반 마련**: GitHub Actions + ECR 연계로 자동화 가능한 구조 도입
- **의존성 관리 용이**: 각 서비스 런타임을 컨테이너 내부에서 독립적으로 구성 가능
- **확장성 확보**: 향후 ECS 또는 Kubernetes 환경으로의 전환도 유연하게 대응 가능

### **🧳 FE/BE/AI 서비스 단위 컨테이너화의 필요성**

- 현재 우리 서비스는 스프린트 기간 내 다음과 같은 기능 업데이트가 예정되어 있으며, 각각의 기능이 안정적이고 독립적으로 운영되어야 한다:
    
    1️⃣ **이력서 초안 자동 작성 기능** – 백엔드 및 AI 서버 연동 중심
    
    2️⃣ **일일 CS 대회 및 랭킹 시스템** – 정확한 시간에 배포되어야 하는 백엔드 중심 기능
    
    3️⃣ **IT 기업 추천 및 시각화** – 프론트엔드 및 AI 연계 필요
    
    4️⃣ **면접 질문 큐레이팅 및 답변 첨삭 기능** – FastAPI 기반 AI 분석 로직이 별도로 구동됨
    
    이처럼 프론트엔드, 백엔드, AI 분석 로직이 명확히 분리되어 있으며,
    컨테이너화를 통해 다음과 같은 이점을 얻을 수 있다:
    
    - **독립적인 빌드 및 배포**: 예를 들어 AI 분석 모델만 업데이트하더라도 다른 컴포넌트는 영향을 받지 않음
    - **장애 전파 차단**: 하나의 컨테이너에 장애가 발생하더라도 다른 서비스는 영향을 받지 않음
    - **무중단 배포 및 빠른 롤백**: 컨테이너 이미지 기반 배포로 짧은 다운타임 내 배포 가능
    - **정시 운영 기능에 대한 신뢰도 확보**: 일일 대회와 같은 이벤트 중심 기능이 특정 시간에 맞춰 실행되어야 하는 경우, 백엔드의 실행 환경을 고정하고, 컨테이너 단위로 배포함으로써 실행 시점의 예측 가능성과 안정성을 확보

## 도입 범위

| 서비스 | 도입 여부 | 도입 이유 |
| --- | --- | --- |
| 프론트엔드 (Next.js + Vite) | ✅ | 정적 리소스를 이미지로 패키징하여 빌드 → 전송 구조 단순화 |
| 백엔드 (Spring Boot) | ✅ | `.jar` 실행 환경을 Docker 이미지화하여 배포 편의성 향상 |
| AI 서버 (FastAPI) | ✅ | Python + Uvicorn 환경 및 의존성 패키지를 포함한 이미지 구성으로 실행 안정성 확보 |
| DB (MySQL) | ❌ | RDS 인스턴스 사용 → Docker로 컨테이너화하지 않음 |
| DB (Chroma) | ✅ | 벡터 검색용 DB로 FastAPI와 함께 GCP VM에 Docker 컨테이너로 배포되어 빠른 통신 및 리소스 분리 확보 |

## ⏱️ **Big Bang 배포 vs Docker 기반 배포 소요 시간 비교**

| 항목 | Big Bang 배포 (기존) | Docker 기반 배포 (ECR + Compose) |
| --- | --- | --- |
| **프론트 전송 및 적용** | scp 전송 + Nginx 재시작 (3~5분) | `docker-compose pull` + `up -d` (30초~1분) |
| **백엔드 교체 및 실행** | scp 전송 + PID kill + JAR 실행 (5~7분) | `docker-compose pull` + `up -d` (1분 내외) |
| **AI 서버 재시작** | venv 설정 + 의존성 설치 + uvicorn 실행 (5분 이상) | `docker-compose pull` + `up -d` (30초~1분) |
| **로그 확인 및 전체 확인** | 수동 로그 `tail`/`grep` (2~3분) | 컨테이너 상태 확인 (`docker ps`, logs) (1분 이내) |
| **총 소요 시간** | 평균 20~30분 | 평균 2~5분 |

> 특히 FastAPI 기반 AI 서버는 의존성 설치만 해도 수 분이 소요될 수 있으나, Docker 이미지 내에서 미리 설치되므로 매 배포 시마다 절감 효과가 크다.
> 

## **왜 실질적으로 빠른가?**

- **Docker는 미리 빌드된 환경을 가져온다**
    - 기존에는 서버마다 라이브러리 설치 및 설정을 반복
    - Docker는 이미지 내에 이 모든 환경이 미리 설정되어 있어 `pull`과 `run`만으로 즉시 실행
- **단일 파트만 빠르게 재배포 가능**
    - 예를 들어 AI 서버만 수정했을 때 전체 재배포가 필요 없이 해당 컨테이너만 재실행

## 🖼️ 이미지 관리 전략

### **레지스트리 도입 - AWS Elastic Container Registry**

| 항목 | ECR 선택 이유 |
| --- | --- |
| **보안 및 권한 제어** | AWS IAM을 통한 세분화된 접근 제어 가능 – 개발자별 Push/Pull 권한 설정 가능 |
| **요금 및 효율** | Docker Hub와 달리 Pull rate 제한 없음 – 비공개 이미지에 최적 |
| **성능** | EC2와 동일한 리전 내 레지스트리이므로 이미지 Pull 속도 빠름 |
| **CI/CD 통합** | GitHub Actions + AWS ECR 공식 액션 연동으로 자동화 쉬움 |
| **아키텍처 통합성** | 하나의 AWS 계정 내에서 빌드, 배포, 이미지 보관까지 통합 관리 가능 |

### 🏷️ **태깅 전략**

| 태그 명 | 용도 | 생성 시점 | 비고 |
| --- | --- | --- | --- |
| `dev-<커밋해시>` | 개발 환경 테스트용 | `dev` 브랜치 빌드 시 | QA 서버 등에 사용, 커밋 기반 추적 가능 |
| `prod-<릴리즈버전>` | 운영 환경 반영 | `main` 배포 승인 시 | 운영 환경에서 사용하는 고정 버전 |

## 🚀 배포 전략 선택 – Rolling Update vs Blue-Green

> 두 배포 전략은 컨테이너 기반 시스템에서 무중단 배포를 실현하기 위한 대표적인 방식이다. 다음은 각 방식의 개요이다:
> 
> - **Rolling Update**: 전체 인스턴스를 순차적으로 교체하는 방식. 트래픽은 항상 일부 인스턴스를 통해 유지되므로 다운타임이 거의 없음
> - **Blue-Green Deployment**: 현재 운영 중인 버전(Blue)과 신규 배포 버전(Green)을 병렬로 유지한 뒤, 트래픽을 Green으로 전환하는 방식. 장애 발생 시 Blue로 롤백 가능

| 전략 | 장점 | 단점 | 우리 서비스와의 적합성 |
| --- | --- | --- | --- |
| **Rolling Update** | 점진적 업데이트 - 다운타임 최소화 - 자원 효율적 | 중간 단계에서 오류 발생 시 롤백 어려움  | - 빠르게 성장하며 기능이 자주 추가되는 우리 서비스 개발 흐름에 적합<br> - 실험적 기능 추가 시 유연하게 대응 가능 |
| **Blue-Green Deployment** | 완전한 이전 버전 보존 - 배포 실패 시 손쉬운 롤백 가능 | 자원 두 배 사용 | - 리소스 제약이 있는 현재 구조에서는 다소 부담<br> - EC2, GCE 기반 배포 구조와 잘 맞지 않음 |

🔹 따라서 **Rolling Update** 전략을 우선 적용하고, 최종적으로 Kubernetes 환경으로 전환 시 Helm 또는 ArgoCD 기능을 통한 Blue-Green 전략은 후일 부가적으로 고려한다.

## ♻️ 롤백 전략(ECR 태그 기반)

- 각 빌드 시점마다 `prod-<릴리즈버전>` 형식의 고정 태그와 함께 `rollback-<timestamp>` 형태의 태그도 함께 관리함
- 장애 발생 시, 이전 정상 작동했던 태그를 기준으로 `docker-compose.yml`의 이미지 태그를 수정
- GitHub Actions 워크플로우 내에서 과거 태그로 `pull` 후 재배포하는 스크립트를 추가 가능:

```bash
# 예시: 이전 버전으로 롤백
IMAGE_TAG=prod-1.0.1

docker pull 123456789012.dkr.ecr.ap-northeast-2.amazonaws.com/careerbee-be:$IMAGE_TAG
docker tag 123456789012.dkr.ecr.ap-northeast-2.amazonaws.com/careerbee-be:$IMAGE_TAG careerbee-be:rollback
docker-compose down && docker-compose up -d
```

- 또는 아래와 같은 직접 실행 방식도 가능:

```bash
docker stop careerbee-be # 백엔드 서버 종료
docker rm careerbee-be
docker run -d --name careerbee-be -p 8080:8080 careerbee-be:rollback
```

- Slack이나 GitHub Actions 주석을 통해 롤백 시점과 커밋 정보를 자동 기록할 수 있도록 구성

# 📋 기술 구성 명세

| 항목 | 내용 |
| --- | --- |
| 컨테이너 수 | 총 4개 AWS: 2개 (FE, BE) / GCP: 2개(FastAPI, ChromaDB) |
| 배포 방식 | 인스턴스 내부 Docker Compose 기반 배포 |
| 베이스 이미지 | FE: `node:18-alpine`, BE: `openjdk:17-alpine`, AI: `python:3.11` |
| 주요 Dockerfile 설정 | `WORKDIR`, `COPY`, `RUN`, `CMD` 및 healthcheck 등 포함 |
| 포트 설정 | FE: `80`/`443`, BE: `8080`, AI: `8000` |
| 환경변수 관리 | `.env` 파일 또는 `docker-compose.yml` 내 `environment:` 블록 활용 |
| 로그 저장 | `volumes:`로 인스턴스 로컬에 로그 파일 마운트 |
| Docker 네트워크 구성 | AWS: `bridge` 기반 커스텀 네트워크(`app-net`) 구성<br> GCP: FastAPI ↔ ChromaDB 간 `ai-net` 사용자 정의 네트워크 지정 → 내부 DNS로 서비스명 기반 통신 가능 |

## **🧾 Docker Compose 파일 예시**

- AWS - `docker-compose.yml`

  ```yaml
  version: '3.8'
  services:
    nginx:
      image: nginx:alpine
      ports:
        - "80:80"
      volumes:
        - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
        - ./frontend/dist:/usr/share/nginx/html:ro
      depends_on:
        - frontend
      networks:
        - app-net
    frontend:
      image: 123456789012.dkr.ecr.ap-northeast-2.amazonaws.com/careerbee-fe:prod-1.0.0
      ports:
        - "80:80"
      restart: always
      networks:
        - app-net

    backend:
      image: 123456789012.dkr.ecr.ap-northeast-2.amazonaws.com/careerbee-be:prod-1.0.0
      ports:
        - "8080:8080"
      restart: always
      environment:
        - SPRING_PROFILES_ACTIVE=prod
        - DB_HOST=rds.careerbee.ap-northeast-2.rds.amazonaws.com
      networks:
        - app-net

  networks:
    app-net:
      driver: bridge
  ```

- GCP - `docker-compose.yml`
    
    ```yaml
    version: '3.8'
    services:
      ai:
        image: gcr.io/careerbee-ai/fastapi:prod-1.0.0
        ports:
          - "8000:8000"
        restart: always
        environment:
          - MODEL_PATH=/models/careerbee_model.pt
          - API_KEY=${AI_API_KEY}
        networks:
          - ai-net
    
      chromadb:
        image: chromadb/chroma:latest
        ports:
          - "8001:8000"
        volumes:
          - chroma-data:/chroma/.chroma/index
        networks:
          - ai-net
    
    networks:
      ai-net:
        driver: bridge
    
    volumes:
      chroma-data:
    ```
    

## 📂 Dockerfile 예시

### ✅ FE (Next.js + Vite)

```
FROM node:18-alpine
WORKDIR /app
COPY . .
RUN npm install && npm run build
CMD ["npx", "serve", "-s", "dist"]
```

### ✅ BE (Spring Boot)

```
FROM openjdk:17-alpine
ARG JAR_FILE=build/libs/*.jar
COPY ${JAR_FILE} app.jar
ENTRYPOINT ["java", "-jar", "/app.jar"]
```

### ✅ AI (FastAPI)

```
FROM python:3.11
WORKDIR /app
COPY . .
RUN pip install --no-cache-dir -r requirements.txt
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

---

# 👷🏻‍♂️ Docker 컨테이너 환경의 CI/CD

> 📌 기존에도 **Self-hosted Runner** 기반의 CI/CD가 구축되어 있었으나, Docker 기반 CI/CD는 다음과 같은 점에서 차별적인 개선 효과가 기대된다:
> 
> - **CI/CD의 배포 일관성 향상**: 이전에는 서버에 직접 배포 스크립트를 실행하며 `.jar`, 정적 리소스, Python 가상환경 등을 수동으로 제어해야 했으나, Docker 기반에서는 컨테이너 단위로 통일된 배포 환경을 구성할 수 있음
> - **의존성 설치 불필요**: 기존에는 백엔드/AI 서버에서 각각 Java/Python 의존성을 설치하고 실행 환경을 설정했지만, Docker 이미지는 빌드시 이미 모든 환경이 포함되므로 `pull`과 `run`만으로 실행됨
> - **무중단 배포 및 롤백**: 이미지 단위 배포이므로 서비스 중단 없이 빠르게 재배포 및 롤백 가능
> - **운영 서버 측 자동화 용이성**: `docker-compose pull && up -d` 명령으로 전체 서비스 일괄 갱신 가능하며, 이를 Webhook 또는 SSH 자동화로 연결할 수 있음

### 🔄 CI/CD 통합 흐름도

```
[1] GitHub Push or PR 발생
        ↓
[2] GitHub Actions 실행
    - 빌드 (FE/BE/AI)
    - 테스트 및 Lint
    - ECR에 Docker 이미지 Push
        ↓
[3] Slack 알림 전송
    - 상태: 성공/실패
    - 커밋, 작성자, 빌드 소요 시간 등 포함
        ↓
[4] 운영 서버(EC2/GCP) 접속
    - docker-compose pull
    - docker-compose up -d
        ↓
[5] 배포 완료 및 로그 확인
    - docker ps
    - docker logs
```

## 🔔 Slack 연동을 통한 CI/CD 알림 설정

- **Slack 연동 목적**: 배포 성공/실패 여부, 커밋 정보, 빌드 시간 등을 Slack으로 전달하여 실시간 대응 가능
- **적용 위치**: GitHub Actions 내 워크플로우 마지막 단계에 삽입

### 🏁 스크립트 예시(GitHub Actions)

```yaml
name: CI/CD Pipeline

on:
  push:
    branches:
      - main
      - dev
          
  pull_request:
    branches:
      - main
      - dev
          

env:
  ECR_REGISTRY: 123456789012.dkr.ecr.ap-northeast-2.amazonaws.com
  SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v3

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v2

      - name: Login to Amazon ECR
        uses: aws-actions/amazon-ecr-login@v1

      - name: Build and Push FE Image
        run: |
          docker build -t $ECR_REGISTRY/careerbee-fe:prod-1.0.0 ./frontend
          docker push $ECR_REGISTRY/careerbee-fe:prod-1.0.0

      - name: Build and Push BE Image
        run: |
          docker build -t $ECR_REGISTRY/careerbee-be:prod-1.0.0 ./backend
          docker push $ECR_REGISTRY/careerbee-be:prod-1.0.0

      - name: Build and Push AI Image
        run: |
          docker build -t $ECR_REGISTRY/careerbee-ai:prod-1.0.0 ./ai
          docker push $ECR_REGISTRY/careerbee-ai:prod-1.0.0

      - name: Notify to Slack
        if: always()
        uses: 8398a7/action-slack@v3
        with:
          status: ${{ job.status }}
          fields: repo,message,commit,author,job,took
        env:
          SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}
```

> 운영 배포 시점과 연동하여 Slack 채널로 빠르게 알림이 가므로, 장애 대응 시간 최소화 및 배포 승인 커뮤니케이션에 용이함
> 

## ⚙️ 배포 플로우 요약

- GitHub Actions:
    - 브랜치 또는 PR 기준 자동 빌드 → ECR에 이미지 Push
    - 태그 전략 기반으로 버전 구분 (예: `prod-1.2.3`)
- EC2 서버:
    - `docker-compose pull` → `docker-compose up -d`
    - 변경된 서비스만 이미지 갱신 가능 (무중단 배포 기반)
        
        
        | 구분 | docker pull | docker-compose pull |
        | --- | --- | --- |
        | 대상 | **개별 이미지** 지정 필요 | `docker-compose.yml`에 정의된 **모든 서비스의 이미지**를 한 번에 |
        | 사용 위치 | 터미널에서 직접 | Docker Compose 기반 프로젝트 디렉토리 |
        | 예시 | `docker pull nginx:latest` | `docker-compose pull` |
        | 장점 | 특정 이미지만 빠르게 가져올 수 있음 | 다수의 컨테이너 서비스를 동시에 업데이트 가능 |
        | 활용 시점 | 수동 업데이트, 개별 테스트 | CI/CD 또는 운영 환경에서의 **전체 서비스 업데이트 시** |

# 💰 비용 예측

| 구성 요소 | 예상 비용 (월간) | 설명 |
| --- | --- | --- |
| **EC2 t3.medium (FE/BE) X 2** | 약 $30~35 | 서울 리전 기준, 온디맨드 요금 + EBS 포함 |
| **EC2 t3.micro (VPN)** | 약 $5 | 개발자 전용 VPN 서버, 트래픽 낮음 |
| **ECR 스토리지** | 약 $3 | 이미지 저장량에 따라 달라짐 (GB당 요금 적용) |
| **RDS (MySQL)** | 약 $64 | `db.t3.micro` 기준, Multi-AZ & RDS Proxy 포함 |
| **S3 (정적 리소스 저장)** | 약 $1~3 | 저장 및 트래픽 양에 따라 유동적 |
| **Route53 도메인 + 호스팅 존** | 약 $2 | 1 도메인 기준 |
| **GCP GCE Standard (AI 서버)** | 약 $30~40 | `e2-medium` 기준, Chroma + FastAPI 컨테이너 운영 |
| **GCP GPU 인스턴스** | 약 $167 | `g2-standard-8`(vCPUs: 8, RAM: 32 GiB, GPUs: 1) 기준, 모델 추론 서버 |
| **NAT Gateway** | 약 $40 | 시간당 $0.065 + GB당 $0.09 트래픽 요금 발생 (기본 요금 기준) |

> 💡 예상 총합 (월): 약 $350 수준(주 45시간 운영 기준)

---

> 📌 본 페이지는 **2025년 4월 24일**에 마지막으로 업데이트되었습니다.
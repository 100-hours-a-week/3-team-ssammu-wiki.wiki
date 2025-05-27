# **☁️ Cloud Infrastructure Wiki**

이 위키는 서비스의 클라우드 인프라 아키텍처, CI/CD 자동화, 보안, 운영, IaC 등 전반적인 구성요소를 문서화한 공간입니다.  
각 항목은 실무 적용을 전제로 설계되었으며, 실제 구성 시 참고 가능한 정책, 구성 예시, 도구 기준, 시나리오 등을 포함합니다.

---

## 🧭 프로젝트 방향성

이 프로젝트는 GCP 기반 단일 인스턴스 수동 배포(Big Bang)에서 시작해,  
점진적으로 **CI/CD 자동화 → MSA 분리 → 모니터링/보안 도입 → EKS 기반 고가용성 아키텍처 구축**으로 발전하는 구조입니다.

모든 단계는 **실제 구성 경험을 통해 도구의 필요성과 효율성을 검증**하는 데 초점을 맞추고 있으며,  
최종적으로는 **풀 오토메이션 기반의 운영 가능한 클라우드 플랫폼 구축**이 목표입니다.

---

## 🧱 단계별 설계 문서

### 💥 [Big Bang 수동 배포 설계](./Big-Bang)
- GCP VM 수동 배포 구성 (FE/BE/AI 통합)
- Nginx 설치, 도메인 연결, Cloud DNS 구성
- deploy.sh, rollback.sh 스크립트 기반 수작업 운영

### 👷🏻‍♂️ [CI 파이프라인 구축](./Continuous-Integration)
- GitHub Actions 기반 자동화된 Lint/Build/Test 파이프라인 구성
- 브랜치 전략에 따른 조건부 실행
- GCS에 아티팩트 업로드 → CD와 연동

### 🌏 [CD 파이프라인 구축](./Continuous-Deployment)
- GCE 내부 Self-Hosted Runner 설치
- deploy.sh로 GCS에서 자동 다운로드 후 실행
- 운영환경 기준 자동화된 서비스 교체 및 재시작

### 🐳 [Docker 컨테이너 기반 환경 설계](./Docker)
- AWS(프론트/백엔드), GCP(ChromaDB + FastAPI)로 서비스 분산 → Docker Compose 및 네트워크 정의 기반의 환경 일관성 확보
- GitHub Actions + ECR로 CI/CD 자동화 → 태그 전략 기반 이미지 관리 및 Slack 연동
- `docker-compose pull → up -d`를 중심으로 무중단 배포 + 태그 기반 수동 롤백 스크립트 제공

### ☸️ [Kubeadm 오케스트레이션](./Kubernetes)
- AWS(워커노드), GCP(마스터노드)에 kubeadm 기반 Kubernetes 클러스터 구성
- Calico 네트워크, containerd 런타임 적용 및 NGINX Ingress 기반 외부 접근 구성
- AWS ALB, Route53, WAF 연계 및 ArgoCD + GitHub Actions로 배포 자동화, 보안·모니터링 체계 구축

### 🏄🏻 [Kubernetes(AWS ECS or EKS)기반 배포 자동화](./EKS)
- AWS EKS를 기반으로 Kubernetes 클러스터를 구축하고, 운영 자동화 및 고가용성·확장성을 확보
- GitHub Actions와 ArgoCD를 통한 GitOps 기반 CI/CD 파이프라인을 구현하여 무중단 블루-그린 배포 지원
- FluentBit 기반 로그 수집 및 CloudWatch/Kinesis/S3 연동으로 로그 장기 보관 및 모니터링 체계 구축
---

## **📐 01. 아키텍처 개요**

- GCP 기반 초기 단일 VM 구성 → EKS 기반 마이크로서비스로 전환
- 공통 인프라 요소: VPC, Subnet, IGW, Bastion, RDS, S3
- 네트워크 구조: Public/Private Subnet 분리, 보안 그룹 구성
- 서비스 흐름: Load Balancer → 컨테이너 서비스 → DB/API 호출

---


## **🧪 02. 환경 구성**

| 환경 | 목적 | 특징 |
|------|------|------|
| Dev | 개발 | 빠른 실험, 브랜치 단위 배포 |
| Staging | 테스트 | 운영 환경 유사 구성, QA 검증 |
| Prod | 운영 | 고가용성, 보안 강화, 실사용자 대상 |


예시:
- S3 버킷: `myapp-dev-*`, `myapp-stg-*`, `myapp-prod-*`
- EKS 클러스터: `eks-dev`, `eks-stg`, `eks-prod`
- DB 인스턴스: 스테이징은 RDS 테스트 클래스 사용

---

## **🚀 03. 배포 전략 및 CI/CD**

### **파이프라인 개요**
**배포 플로우**
```
개발자 Git Push
       ↓
GitHub Actions (CI)
   - Lint
   - Test
   - Build
   - Docker 이미지 Build & Push
       ↓
Helm Chart 업데이트
       ↓
Argo CD 자동 동기화 (GitOps)
       ↓
EKS에 자동 배포
```

| 단계 | 도구 | 기능 |
|------|------|------|
| CI | GitHub Actions | 코드 품질 점검, 이미지 빌드 |
| CD | Argo CD | GitOps 방식 배포, Health 기반 롤백 |
| 패키징 | Helm | 버전 관리, 환경 별 설정 분리 |

### **배포 전략**

- **Staging**: Rolling update
- **Production**: Blue-Green 또는 Canary

---

## 📦 04. IaC 구성 전략 (Terraform)

- 디렉토리 분리: `modules`, `environments`, `backend.tf`
- 환경 분리: `dev`, `stg`, `prod` 별 workspace
- 상태 관리: S3 + DynamoDB 기반 원격 백엔드

```bash
terraform/
├── modules/
│   ├── vpc/
│   └── eks/
├── environments/
│   ├── dev/
│   └── prod/
└── backend.tf
```

---

## 🩺 05. 모니터링 및 부하테스트 구성
### 모니터링
| 목적     | 도구                    |
|----------|-------------------------|
| Metrics  | GCP Cloud Monitoring, Scouter |
| Logs     | Sentry         |
| Alerting | Sentry + Discord 연동 |

### 부하테스트 
- [MVP](./MVP-Loadtest)

---

## 🔒 06. 보안 정책

- IAM: Least Privilege 원칙, Role 기반 접근 제어
- Secrets: AWS Secrets Manager or SOPS
- 네트워크: 보안 그룹 제한, Bastion 전용 접근

---

## 💥 07. 장애 대응 및 백업

- RTO(복구 시간) 1시간, RPO(복구 시점) 5분 목표
- RDS 스냅샷 자동화, S3 버전 관리
- DR(장애 복구) 시나리오: 스크립트 기반 리전 재구성

---

## 🛠️ 08. 사용 도구 및 버전

| 도구            | 버전   | 설명             |
|-----------------|--------|------------------|
| Terraform       | 1.6.x  | IaC 구성         |
| Helm            | 3.x    | Kubernetes 패키징 |
| Argo CD         | 2.x    | GitOps CD        |
| GitHub Actions  | 최신   | CI               |
| Prometheus      | 2.x    | 모니터링 시스템  |
| Grafana         | 9.x    | 시각화 대시보드  |
| Trivy           | 최신   | 컨테이너 보안 스캔 |

---

## 📎 참고 문서

- [Argo CD 공식 문서](https://argo-cd.readthedocs.io/)
- [Terraform 베스트 프랙티스](https://developer.hashicorp.com/terraform)
- [GitHub Actions 공식 문서](https://docs.github.com/en/actions)
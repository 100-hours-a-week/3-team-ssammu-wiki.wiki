# 1. 기존 시스템의 한계

## 1.1 Docker Compose 기반 운영의 문제

- **오케스트레이션 기능 부재**
    
    EC2 오토스케일은 가능했으나, 컨테이너 단위 헬스체크 및 자동 복구 미지원
    
- **배포 및 롤백 자동화 부족**
    
    수동 배포로 인한 오류 가능성 존재, 버전 관리 및 롤백 체계 부재
    
- **네트워크 제어 한계**
    
    ALB 레벨 분산만 가능, 세부적인 서비스 간 통신 정책 적용 불가
    
- **모니터링 및 장애 대응 부족**
    
    Compose 자체에 상태 감시 기능이 없어 수작업 점검
    
- **보안 정책 미흡**
    
    서비스 간 트래픽 통제, 인증/인가 정책 미흡
    
- **대규모 확장성 한계**
    
    수백 개 이상의 컨테이너를 관리하기에 비효율적
    

---

# 2. Kubernetes 도입 필요성

## 2.1 오케스트레이션 도구 도입 배경

- 단일 서버 운영의 한계를 넘어서 다수의 컨테이너를 안정적으로 운영하기 위해 Kubernetes 기반 오케스트레이션 필요
- 서비스 트래픽 증가 및 다양한 마이크로서비스 아키텍처 도입으로 인해 멀티 노드 확장 및 부하 분산 요구
- 무중단 배포(Rolling Update), 장애 복구(Self-healing), 오토스케일링(Auto-scaling) 등 고급 운영 기능 필수

---

## 2.2 kubeadm 선택 이유

- 컨테이너 수 증가 및 서비스 확장 안정적 지원
- 무중단 배포 및 자동 복구 기능 확보
- Kubernetes는 확장성, 자동화, 복구 능력이 우수
- kubeadm은 공식 표준 도구로 세밀한 커스터마이징 가능

## 2.3 kubeadm vs 다른 Kubernetes 설치 도구 비교

| 항목 | kubeadm | kOps | Rancher | eksctl |
| --- | --- | --- | --- | --- |
| 설치 환경 | 온프레미스, AWS, GCP 모두 지원 | AWS EC2 기반 최적화 | 멀티 클라우드 지원 (UI 기반 설치) | AWS EKS 전용 |
| 제어 범위 | 세밀한 설치 및 커스터마이징 가능 | 중간 (기본 구성 자동화) | 제한적 (Rancher 컨트롤러 의존) | 제한적 (EKS 관리) |
| 복잡도 | 다소 높음 (직접 설정 필요) | 중간 (명령어 기반 자동화) | 쉬움 (GUI 사용) | 매우 쉬움 (eksctl 명령만) |
| 주요 특징 | 표준 설치, 구성 세밀 제어 | AWS 인프라 최적화, 빠른 설치 | UI 기반 클러스터 관리 | AWS EKS 통합 및 자동화 |
| 클라우드 종속성 | 없음 (자체 클라우드 선택 가능) | AWS 종속 | 클라우드 무관 | AWS 종속 |
| 운영 자동화 | 별도 구성 필요 (Helm, ArgoCD) | 일부 지원 | Rancher 자체 기능 제공 | AWS 관리형 통합 |
| 사용 사례 | 세밀한 제어가 필요한 프로젝트 | AWS 기반 중대형 프로젝트 | 다양한 클라우드 환경 통합 관리 | AWS에서 빠른 POC 또는 운영 클러스터 구축 |

## 2.4 kubeadm 선택 결론

- kubeadm은 설치 복잡도는 다소 높지만, 클라우드 종속 없이 다양한 인프라 환경에서 Kubernetes를 표준 방식으로 설치할 수 있다.
- 세밀한 구성 제어가 가능하며, Helm, ArgoCD 등 별도 도구를 통해 운영 자동화를 구축할 수 있다.
- AWS EKS, Rancher와 달리 특정 관리형 서비스에 의존하지 않기 때문에, 장기적인 유연성과 확장성 확보에 유리하다.

---

# 3. Kubernetes Core 구성

## 3.1 기본 구성 요소

- kubeadm init / kubeadm join
- Pod Network: Calico 적용
- 컨테이너 런타임: containerd 사용
- DNS 시스템: CoreDNS

## 3.2 추가 구성요소

- **CCM (Cloud Controller Manager):**
    - 클라우드 인프라와 Kubernetes API 연동
    - Node, Load Balancer, Volume 연동 처리
- ConfigMap (CM):
    - 서비스 구성 값(환경변수, 설정파일 등)을 관리하는 Kubernetes 리소스
    - Deployment, Pod 등에 동적 설정 주입 가능🛠️ 오케스트레이션 구성 (Kubernetes Core)
    - Master Node 초기화: `kubeadm init`
    - Worker Node 등록: `kubeadm join`
    - Pod 네트워크 설치: Calico 적용
    - 컨테이너 런타임: containerd 사용
    - DNS 시스템: CoreDNS 적용

---

# 4. Pod 네트워크 구성

## 4.1 CNI 플러그인 비교

| 항목 | Calico | Flannel | Cilium | Weave |
| --- | --- | --- | --- | --- |
| 네트워크 모델 | L3 기반, BGP 지원 | L2 VXLAN 기반 | eBPF 기반 고성능 네트워킹 | L2 오버레이 |
| 네트워크 정책 지원 | 완벽 지원 | 제한적 | 고급 정책 지원 (L7까지 가능) | 일부 지원 |
| 설치 복잡도 | 중간 | 쉬움 | 중간 | 쉬움 |
| 성능 | 우수 (IP-in-IP, BGP) | 기본 성능 | 매우 우수 (eBPF) | 기본 성능 |
| 커뮤니티 지원 | 활발 | 활발 | 활발 | 중간 |
| 사용 사례 | 대규모, 보안 정책 필수 환경 | 단순 소규모 환경 | 고성능 클러스터 | 소규모 환경 |

## 4.2 CNI 플러그인 선택 결론

- Kubernetes NetworkPolicy를 완전 지원해야 하고,
- AWS-GCP 멀티 클라우드 환경에서도 안정적인 운영이 필요하다.
- 성능과 보안 정책 모두 균형이 필요한 프로젝트 특성상, Calico가 가장 적합하다.

---

# 5. 컨테이너 런타임

## 5.1 컨테이너 런타임 비교

| 항목 | containerd | Docker | CRI-O |
| --- | --- | --- | --- |
| 지원 표준 | Kubernetes CRI 지원 | Docker-Shim 필요 (deprecated) | Kubernetes CRI 완전 지원 |
| 설치 복잡도 | 중간 | 쉬움 | 중간 |
| 성능 최적화 | 우수 | 중간 | 우수 |
| 커뮤니티 지원 | 매우 활발 | 매우 활발 | 활발 |
| 기타 특징 | 가볍고 모듈화 | 전체 데몬(dockerd) 필요 | RedHat 기반 배포에 강점 |

## 5.2 컨테이너 런타임 선택 결론

- Kubernetes 1.24 이후 Docker-shim이 제거되면서,
- Kubernetes CRI 표준을 직접 지원하는 containerd가 가장 합리적인 선택이다.
- 경량성과 성능 최적화 관점에서 containerd를 기본 런타임으로 채택한다.

# 6. 아키텍처 다이어그램

![SSMU-쿠버네티스](https://github.com/user-attachments/assets/334fae08-32fd-40cc-b616-d865f287b131)

# 7. Kubeadm 클러스터 아키텍처 구성

- Master Node (GCP)
- Worker Node (AWS 2a, 2c)
- Ingress Controller (NGINX)
- ALB → Ingress → Service → Pod 흐름
- Storage: AWS EBS, GCP PD
- Peering 연결로 AWS↔GCP 통신
- Calico 네트워크 사용

## 7.1 kubeadm init 명령어 예시

```bash
kubeadm init \\
  --apiserver-advertise-address=10.0.0.10 \\
  --pod-network-cidr=192.168.0.0/16 \\
  --service-cidr=10.96.0.0/12 \\
  --control-plane-endpoint "kubernetes.example.com:6443"
```

## 7.2 kubeadm join 명령어 예시

```bash
kubeadm join kubernetes.example.com:6443 \
  --token abcdef.0123456789abcdef \
  --discovery-token-ca-cert-hash sha256:xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

## 7.3 Deployment YAML 예시

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: frontend
  template:
    metadata:
      labels:
        app: frontend
    spec:
      containers:
      - name: frontend
        image: 123456789012.dkr.ecr.ap-northeast-2.amazonaws.com/frontend:latest
        ports:
        - containerPort: 80
        env:
        - name: ENV
          value: production
```

---

# 8. Kubernetes 클러스터 구성

## 8.1 AWS Kubernetes 클러스터 구성

- Master Node (kubeadm init): Private Subnet에 배치
  - 인스턴스 타입: t3.medium (vCPU 2, RAM 4GB)
- Worker Nodes (kubeadm join): AZ별(2a, 2c) 분산 배치
  - 인스턴스 타입: m5.large (vCPU 2, RAM 8GB) × 2대
- Pod 네트워크: Calico 적용
- Storage:
    - EBS 기반
    - PVC 자동 프로비저닝
- Ingress Controller: NGINX Ingress Controller 설치
- ALB 연결: HTTPS 트래픽 수신 (AWS ACM 인증서 사용)
- ECR: 애플리케이션 컨테이너 이미지 저장
- S3: etcd 백업, 로깅 데이터 저장
- Slack 알림 연동: Prometheus Alertmanager 사용 가능

## 8.2 GCP Kubernetes 클러스터 구성

- Master Node (kubeadm init): 프라이빗 서브넷에 배치
- Worker Nodes:
    - CPU 서버 (`e2-medium`, vCPU 2, RAM 4GB)
    - GPU 서버 (`g2-standard-8`, vCPU 8, RAM 32GB, NVIDIA L4)
- Pod 네트워크: Calico 적용 (AWS 클러스터와 일관성)
- Storage:
    - Persistent Disk (PD) 사용
    - PVC 동적 프로비저닝
- GCS (Google Cloud Storage):
    - etcd 스냅샷 및 애플리케이션 데이터 저장
- Ingress Controller: NGINX Ingress Controller 설치
- External Load Balancer: (없음, ALB를 통해 AWS 쪽만 사용)

---

# 9. 네트워크 및 서브넷 구성

## 9.1 AWS 인프라 기본 구성

- VPC: 192.168.0.0/16
- Public Subnet: 192.168.10.0/24 (OpenVPN 서버, ALB 배치)
- Private Subnet 1: 192.168.20.0/24 (Kubernetes 워커노드 배치)
- Private Subnet 2: 192.168.30.0/24 (DB 전용 워커노드 배치)
- 인터넷 게이트웨이(IGW): 퍼블릭 서브넷 인터넷 연결
- NAT 게이트웨이: 프라이빗 서브넷 아웃바운드 트래픽 경유
- Route Table: 퍼블릭/프라이빗 별도 구성
- Peering 연결: AWS ↔ GCP 트래픽 연동

## 9.2 GCP 인프라 기본 구성

- VPC: 10.0.0.0/16
- Private Subnet 1: 10.0.20.0/24 (Kubernetes CPU 워커노드, GPU 워커노드 배치)
- Route Table: AWS Peering을 위한 경로 추가
- Peering 연결: GCP ↔ AWS 사설 네트워크 연결

---

# 10. VPC 연결 방식

## 10.1 VPC 간 연결 방법 비교

| 항목 | VPC Peering | VPN | AWS Transit Gateway | Direct Connect |
| --- | --- | --- | --- | --- |
| 설정 난이도 | 쉬움 | 보통 | 복잡 | 매우 복잡 |
| 네트워크 품질 | 매우 우수 (사설망) | 중간 (공용 인터넷 경유) | 매우 우수 | 최고 (전용선) |
| 비용 | 낮음 (데이터 전송 요금만 부과) | 중간 (VPN 시간당 요금) | 높음 (Transit GW 요금) | 매우 높음 (전용선 비용) |
| 대역폭 | 리전 제한 없음 (사설망 기준) | 인터넷 품질 의존 | 고대역폭 지원 | 초고대역폭 지원 |
| 관리 복잡성 | 낮음 | 보통 (IPSec 관리 필요) | 높음 (Transit GW 설정 필요) | 매우 높음 (전용선 설치 필요) |
| 보안성 | 매우 우수 (VPC 내부 통신) | 기본 암호화 제공 | 매우 우수 | 최고 |

---

## 10.2 VPC 연결 선택 결론

- AWS VPC와 GCP VPC 간 통신은 **VPC Peering**을 선택했다.
- VPC Peering은 별도 암호화 터널 없이 사설망 통신이 가능하며, 성능과 보안이 모두 우수하다.
- VPN 대비 지연 시간이 낮고, 관리가 단순하며, 비용 또한 상대적으로 저렴하다.
- Transit Gateway나 Direct Connect는 현재 트래픽 규모와 비용 효율성 측면에서 과도한 선택이므로 배제하였다.

---

# 11. Route53 사용 이유 및 선택 결론

## 11.1 Route53 사용 이유

- AWS 네이티브 서비스로, ALB와 연동이 자연스럽다.
- 레코드 관리(A, CNAME) 및 헬스체크 기능을 쉽게 설정할 수 있다.
- 멀티 리전, 멀티 AZ 환경에서도 글로벌 DNS 라우팅이 가능하다.
- 도메인 구매, 관리까지 통합 가능하여 관리 편의성이 높다.

---

## 11.2 Route53 선택 결론

- 외부 트래픽을 ALB에 안정적으로 연결하고, 글로벌 확장성을 고려해

**AWS Route53**을 DNS 관리 서비스로 선택하였다.

- 클라우드 네이티브 연동성과 운영 편의성을 고려하면 타 DNS 서비스보다 효율적이다.

---

# 12. AWS WAF 사용 이유 및 선택 결론

## 12.1 WAF 사용 이유

- ALB에 적용하여 Web Application Firewall 기능을 제공
- SQL Injection, XSS 등 주요 웹 공격을 사전에 차단
- IP 필터링, GeoIP 차단, Rate Limit 정책 설정 가능
- WAF Rule을 통한 커스터마이징 가능
- AWS Shield와 연계하여 DDoS 방어 기능 강화 가능

---

## 12.2 WAF 선택 결론

- 웹 서비스 보안을 강화하고 ALB 앞단에서 악성 트래픽을 사전 차단하기 위해

**AWS WAF**를 적용하였다.

- 특히 무중단 서비스 운영을 목표로 하고 있기 때문에, 초기 공격 탐지 및 차단은 필수적이었다.

---

# 13. 운영 시나리오 예시

## 13.1 워커노드 장애 복구 흐름

1. 특정 워커노드 장애 발생
2. Kubernetes Scheduler가 Pod를 다른 노드에 자동 재배치
3. ALB → Ingress → 새로운 Pod로 트래픽 정상 전달
4. 무중단 서비스 유지

---

## 13.2 롤링 업데이트 흐름

1. 새로운 이미지 배포(Push)
2. ArgoCD가 변경 감지
3. Kubernetes Deployment Rolling Update 진행
4. 무중단 배포 완료

---

# 14. kubeadm 사용 한계 및 주의사항

- 자동 업그레이드, 자동 복구 기능 기본 제공 안함
- 수동 인증서 갱신 필요
- 스토리지, AZ 간 제한 존재
- HA 구성 필요 (향후 예정)
- 보안 정책 수동 관리 필요

---

# 15. 보안 아키텍처 설계

- **Git 보안**: gitleaks, truffleHog를 통한 키 유출 검사
- **빌드 보안**: Trivy로 이미지 취약점 스캔
- **컨테이너 보안**: 최소 권한 USER 명시, 경량 이미지 사용
- **Kubernetes 보안**: RBAC 최소 권한 적용, Secret 암호화, NetworkPolicy 적용
- **API 접근 보안**: OpenVPN 기반 접근 제한, API 인증 적용

---

# 16. 인그레스 및 외부 접근 경로

- **Ingress Controller**: NGINX Ingress Controller 적용
- **트래픽 흐름**: ALB → NGINX Ingress → Kubernetes Service
- **HTTPS 적용 계획**: AWS ACM 발급 인증서 적용
- **고가용성 구성**: Ingress Pod 2개 이상 운영

## 16.1 Ingress Controller 도입 및 선택 이유

- Kubernetes 환경에서 외부 트래픽을 안정적으로 수신하고, 서비스 간 라우팅을 유연하게 구성하기 위해 Ingress Controller가 필요하다.
- HTTPS 인증서 발급 자동화(cert-manager 연동) 및 고가용성(HA) 구성을 고려하여 Ingress Controller를 선택하였다.

## 16.2 주요 Ingress Controller 비교

| 항목 | NGINX Ingress Controller | Traefik | HAProxy Ingress | AWS ALB Ingress Controller |
| --- | --- | --- | --- | --- |
| 설치 및 운영 난이도 | 중간 (문서 및 사례 풍부) | 쉬움 (자동화 중심) | 중간 (고성능 지향) | 쉬움 (AWS EKS 최적화) |
| 확장성 | 높음 (커스터마이징 가능) | 높음 | 중간 | 낮음 (AWS 종속) |
| 기능 지원 | 다양한 라우팅, TLS, Rewrite 지원 | 경량화된 부가기능 제공 | 고성능 로드밸런싱 특화 | AWS ALB 기능 연동 |
| 커뮤니티 지원 | 매우 활발 | 활발 | 중간 | AWS 공식 지원 |
| 클라우드 종속성 | 없음 | 없음 | 없음 | AWS 종속 |
| 사용 사례 | 범용 Kubernetes 클러스터 | 경량 Kubernetes 환경 | 고성능 요구 환경 | AWS EKS 전용 운영 |

## 16.3 Ingress Controller 선택 결론

- 다양한 라우팅 규칙 및 TLS 인증서 자동화(cert-manager 연동)가 필요한 요구사항을 충족해야 했다.
- 프로젝트는 AWS 기반이지만 GCP AI 서버 연계 및 향후 멀티 클라우드 확장을 고려하여, 특정 클라우드 종속이 없는 솔루션을 선택할 필요가 있었다.
- 운영 사례가 풍부하고, 커스터마이징 유연성이 뛰어난 NGINX Ingress Controller가 가장 적합하다.

---

# 17. 스토리지 아키텍처

- 기본 스토리지: AWS EBS
- StorageClass + PVC 동적 프로비저닝 적용
- DB 워커노드 별도 구성 → StatefulSet으로 DB 서비스 운영
- DB 데이터는 EBS Persistent Volume에 저장

## 17.1 스토리지 선택 (StorageClass)

| 항목 | EBS | EFS | HostPath |
| --- | --- | --- | --- |
| 유형 | 블록 스토리지 | 공유 파일 스토리지 | 노드 로컬 디스크 |
| 성능 | 고성능 (IOPS 설정 가능) | 공유성 중시 | 단일 노드 한정 |
| 복구 용이성 | 쉬움 | 쉬움 | 복잡 |
| 사용 제약 | 리전 종속성 | NFS 방식 특성상 IOPS 낮음 | 노드 종속성 심함 |
| 사용 사례 | DB, 고성능 워크로드 | 공유 파일 워크로드 | 개발/테스트 전용 |

## 17.2 스토리지 선택 결론

- DB 서버를 StatefulSet으로 운영하고, IOPS 성능 확보가 필요하기 때문에,
- EBS를 기본 스토리지로 설정한다.
- HostPath는 제외하고, EFS는 필요 시 추가 공유 스토리지로 검토한다.

---

# 18. 모니터링 및 로깅 시스템

- AWS CloudWatch Metrics + Logs 활용
- GCP Monitoring + Cloud Logging 활용
- Slack 알림: Alertmanager 및 CloudWatch Alarm 연동
- 필요 시 Prometheus + Grafana Stack 도입 가능성

## 18.1 모니터링 도구 비교

| 항목 | CloudWatch/GCP Monitoring | Prometheus | Datadog |
| --- | --- | --- | --- |
| 설치/운영 | 클라우드 서비스 기본 제공 | 직접 설치 필요 | SaaS 기반 사용료 발생 |
| 설정 편의성 | 쉬움 | 중간 (YAML 설정) | 쉬움 (웹 설정) |
| 커스터마이징 | 제한적 | 매우 자유로움 | 중간 |
| 비용 | 종량제 과금 | 인프라 비용 외 추가 없음 | 사용량 기반 요금 |
| 통합성 | AWS/GCP 서비스와 통합 | 다양한 커스터마이징 가능 | 다양한 SaaS 연동 지원 |

## 18.2 모니터링 선택 결론

- 초기 비용과 관리 복잡도를 줄이기 위해,
- AWS CloudWatch와 GCP Monitoring 기본 기능을 활용하여 모니터링 체계를 구축한다.
- 필요 시 확장성 확보를 위해 Prometheus Stack 추가를 검토한다.

---

# 19. 운영 자동화 (CI/CD, GitOps)

- CI/CD: GitHub Actions 활용 (Build → Push → Deploy 자동화)
- GitOps: ArgoCD를 통한 Git 상태 기반 클러스터 동기화
- Slack Webhook 연동을 통한 알림 처리

## 19.1 CI/CD 도구 비교

| 항목 | GitHub Actions | GitLab CI | Jenkins |
| --- | --- | --- | --- |
| 설치/운영 | SaaS 기반, 서버 불필요 | 자체 서버 운영 가능 | 자체 서버 필수 |
| 설정 편의성 | 쉬움 (YAML 설정) | 쉬움 (YAML 설정) | 복잡 (플러그인 설정 필요) |
| 통합성 | GitHub와 기본 통합 | GitLab과 통합 | 자유 통합 가능 |
| 확장성 | 중간 (Marketplace 제공) | 중간 | 높음 (플러그인 풍부) |
| 유지보수 비용 | 없음 (GitHub 관리) | 서버 유지 필요 | 서버 유지 필요 |

## 19.2 CI/CD 선택 결론

- 이미 GitHub을 코드 관리에 사용하고 있으며,
- 별도 서버 운영 부담 없이 간편하게 자동화를 구축할 수 있어 GitHub Actions를 선택하였다.
- Jenkins는 유지보수 부담이 크고, GitLab CI는 인프라 환경이 맞지 않았다.

---

# 20. 클러스터 백업 및 복구 방안

- **etcd 백업**: 주기적 스냅샷 저장 및 S3 업로드
- **PVC 백업**: Velero 기반 Volume 스냅샷
- **복구 리허설**: 월 1회 복구 테스트 진행
- **DB 데이터**: StatefulSet PVC 백업 및 수동 복구 절차 수립

---

# 21. 비용 최적화 전략

- EC2 인스턴스: 오토스케일 그룹 운영, 스팟 인스턴스 활용
- 스토리지: S3/GCS 수명주기 정책 적용
- 모니터링/로그: 수집 기간 최소화 및 최적화
- 예산 경보 설정: AWS Cost Explorer, GCP Billing 알림 설정

---

# 22. 향후 확장 로드맵

- 마스터 노드 고가용성(HA) 구성 예정
- AWS + GCP 멀티 클러스터 연동 검토
- ArgoCD를 통한 다중 프로젝트 GitOps 운영
- GPU 워크로드 자동 스케일링 강화 예정

---

> 📌 본 페이지는 2025년 4월 28일에 마지막으로 업데이트되었습니다.
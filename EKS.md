# 💼 개요

본 단계에서는 기존 kubeadm 기반 수동 클러스터를 넘어, AWS의 매니지드 Kubernetes 서비스(EKS)를 도입하여 **운영의 자동화, 확장성, 안정성**을 확보합니다.

# 🎯 핵심 목표

- **Kubernetes의 고도화된 기능**을 통해 복잡한 서비스 구조 운영
- **오토스케일링, 헬스체크, 롤링 업데이트 등 운영 자동화 기능** 도입
- EKS와 CI/CD, 보안, 스토리지, 서비스 디스커버리 연계
- **다중 AWS 계정(Dev/Prod)** 분리 및 **멀티 VPC 네트워크(Transit Gateway)** 구성
- **GPU 노드/AI 워크로드 별도 분리** 및 **PVC 기반 데이터 지속성** 확보

---

## 도입 배경 및 필요성

### 🚧 기존 Kubeadm 기반 구조의 한계

| 항목 | Kubeadm (EC2 수동 구성) | EKS (Fully-managed Kubernetes) |
| --- | --- | --- |
| 클러스터 관리 | 수동 업그레이드 / 관리 부담 큼 | AWS에서 자동 패치 및 관리 |
| 고가용성 | Master Node 장애 시 수동 조치 필요 | Control Plane 자동 다중화 (HA 구성) |
| Auto Scaling | 직접 노드 그룹 구성 필요 | Managed Node Group 및 HPA 지원 |
| 네트워크 구성 | VPC 내 수동 설정 필요 | VPC-CNI 플러그인 및 ALB 연동 지원 |
| 보안 및 IAM 통합 | 인증 체계 별도 구성 필요 | IAM, RBAC, OIDC 연동 내장 |
### 💡 우리 서비스에 필요한 이유

- **AI 면접 피드백**, **CS 문제 대회 운영** 등 **실시간 가용성**이 매우 중요
- 복잡한 **백엔드 + AI 워크로드**를 마이크로서비스 단위로 관리 필요
- 향후 **GPU 노드 확장** 및 **비용 최적화(Spot, Fargate)** 필요
- **로그 장기 저장 및 장애 대응 체계 구축** 필요
## ❓ 왜 ECS를 선택하지 않았나?

### ECS vs EKS 비교

항목 | ECS | EKS
-- | -- | --
생태계 연동성 | AWS 네이티브 도구 중심 | CNCF 표준, ArgoCD/Helm/Kustomize 연동
멀티 클라우드 이식성 | AWS 종속적 | GKE, AKS, 온프레미스 K8s 호환성
보안 격리 | Task 수준 | 네임스페이스 + RBAC + NetworkPolicy
비용 구조 | 단순 과금 | Spot/Fargate 혼합 유연
배포 전략 | 단순 Task 재시작 | Rolling, Blue-Green, Canary (Argo Rollouts)

---

# 🔧 아키텍처 설계

## 🖼️ EKS 아키텍처 다이어그램
![CareerBee_EKS drawio](https://github.com/user-attachments/assets/51051c09-9613-447b-b325-c5dbd2ff1644)


## 👥 클러스터 구성

- 클러스터: `careerbee-cluster`
- 네임스페이스: `sys`, `frontend`, `backend`, `ai`, `monitoring`
- **멀티 IAM 계정 전략:** shared(dev), prod 분리
- **GPU 전용 Node Group:** AI 워크로드용 (FastAPI)
- **일반 Node Group(Worker Node):** FE(Next.js), BE(SpringBoot)
- **다중 VPC 구성:** Dev VPC, Prod VPC 분리 운영

---

## 🌐 네트워크 트래픽 흐름

- Public Subnet → ALB (Ingress Controller)
- Ingress 리소스 → Blue/Green Service → Blue/Green Pods
- CoreDNS를 통한 Service Discovery (`<svc>.<ns>.svc.cluster.local`)
- 내부통신: FE → BE → AI 순차 호출
- 데이터베이스 연결: RDS(Prod/Dev 각각 운영)

## 📶 네트워크 통제 - NetworkPolicy

### NetworkPolicy란?

- Kubernetes에서 **Pod 간 네트워크 통신을 제어하는 정책**
- 기본적으로 모든 Pod는 서로 통신이 가능하지만, **NetworkPolicy를 적용하면 특정 통신만 허용**
- **보안 강화**, **서비스 분리**, **최소 권한 원칙 적용**에 필수적

### 활용 예시

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-backend-to-db
  namespace: backend
spec:
  podSelector:
    matchLabels:
      role: db
  ingress:
  - from:
    - podSelector:
        matchLabels:
          role: backend
```

- 이 예시는 "role=backend"인 Pod만 "role=db"인 Pod로 접근을 허용
- 프론트엔드에서 DB에 직접 접근하는 것을 차단하고, 백엔드만 접근하게 만드는 보안 구조를 구현 가능
---
## ⚡ Kubernetes 오토스케일링 기능 요약

종류 | 기능 | 설명
-- | -- | --
HPA (Horizontal Pod Autoscaler) | Pod 수 자동 조절 | CPU, Memory, Custom Metrics 기반으로 Pod 늘리고 줄임
VPA (Vertical Pod Autoscaler) | Pod 리소스 요청/제한 자동 조정 | Pod CPU/Memory 요청량을 동적으로 조정 (단, 재시작 필요)
CA (Cluster Autoscaler) | 노드 수 자동 조정 | 전체 클러스터 노드(EC2 인스턴스) 수를 자동 확장/축소
KEDA (Event-driven Autoscaler) | 외부 이벤트 기반 스케일링 | Kafka, SQS, Redis 등 이벤트 트래픽량 기반 Pod 수 조정 가능
HPA Custom Metrics | 사용자 정의 지표 기반 스케일링 | 예: Redis 큐 길이, DB 커넥션 수 등으로 스케일링 가능

✅ EKS에서도 모두 구현 가능

✅ Custom Metrics는 별도 어댑터 설치(Prometheus Adapter 등)가 필요 (FluentBit, CloudWatch만으로는 부족)

---
## 🗄️ Storage (Persistent Volume)

- PVC → PV → EBS 구조
- AI 데이터 및 모델 영속성 보장

**PVC 예시:**

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: chroma-data-pvc
  namespace: ai
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 100Gi
  storageClassName: gp2
```

---

## 📋 Kubernetes 리소스 명세

- Deployment, HPA, ConfigMap, Secret, PVC를 각 네임스페이스별로 배포
- Monitoring 네임스페이스에 FluentBit DaemonSet + ConfigMap + ServiceAccount 운영

### Deployment 예시 (Backend)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
  namespace: backend
spec:
  replicas: 3
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
    spec:
      containers:
      - name: backend
        image: 123456789012.dkr.ecr.ap-northeast-2.amazonaws.com/careerbee-be:prod-1.0.0
        ports:
        - containerPort: 8080
        livenessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /ready
            port: 8080
          initialDelaySeconds: 5
          periodSeconds: 10
```

### HPA 예시

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: backend-hpa
  namespace: backend
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: backend
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
```

### ConfigMap 예시

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: backend-config
  namespace: backend
data:
  SPRING_PROFILES_ACTIVE: prod
  DB_HOST: rds.careerbee.ap-northeast-2.rds.amazonaws.com
```

---

# 🚀 배포 및 운영 전략

## 👷🏻‍♂️ CI/CD 흐름 (GitOps 기반)

- GitHub Actions
  - Docker Build → ECR Push
  - Helm values.yaml 업데이트 → Git Push
- ArgoCD
  - GitOps 감지 → EKS 클러스터 자동 Sync
- Slack 알림: 개발자에게 Slack을 통한 빌드/배포 성공 여부 알림 전송

---

## 👀 로깅 및 모니터링

- 로그 수집: FluentBit DaemonSet으로 각 노드에서 로그 수집 → CloudWatch Logs로 전송
- 로그 스트리밍: CloudWatch Logs → Kinesis Firehose → S3 버킷에 적재 (장기 보관 및 분석)
- 메트릭 수집: Kubernetes 메트릭 서버 + Prometheus Operator 설치 → Pod, Node, HPA 상태 수집
- 알람: CloudWatch Alarm 연동 → Slack 알림

---

## 🌓 블루-그린 배포

- 블루와 그린 환경을 병렬로 운영해 무중단으로 새 버전을 롤아웃하는 배포 방식

### ⚖️ Kubernetes 배포 방식 비교

항목 | Rolling Update | Blue-Green Deployment | Canary Deployment
-- | -- | -- | --
개요 | 기존 Pod를 순차적으로 교체 | 기존(Blue)과 신규(Green)을 병렬 운영 후 전환 | 신규 버전을 일부 트래픽에만 적용 후 점진 확대
장점 | 리소스 절약, 다운타임 최소화 | 완벽한 롤백 가능, 장애 대응 빠름 | 세밀한 품질 검증, 위험 최소화
단점 | 교체 중 오류 시 롤백 복잡 | 리소스 두 배 필요 (Blue/Green 유지) | 트래픽 분배/모니터링 체계 필요


### 블루-그린 배포 선택 이유

- **무중단 사용자 경험 보장**: 기존 버전을 그대로 유지하면서 신규 버전을 배포하므로 트래픽 절반 이상이 항상 정상 환경(Blue 또는 Green)을 통해 처리
    - 주요 서비스 중단 없이 신규 기능을 테스트할 수 있어 SLA(Service Level Agreement, 서비스 제공자가 고객에게 약속하는 가용성·성능·지원 수준 등 품질 기준) 확보에 유리하다
- **즉각적 롤백 지원**: 새로운 배포에서 문제가 발견될 경우, 로드 밸런서 설정만으로 트래픽을 이전 환경으로 돌려 즉시 복귀 가능
    - 문제 파악 및 복구 속도를 극대화해 운영 리스크를 최소화
- **버전별 트래픽 분리**: Blue/Green 환경에 각각 별도의 버전을 운영해 로그·모니터링 지표를 독립 수집한다
    - 신규 버전 안정성을 검증한 뒤 점진적으로 트래픽 전환하면서 퍼포먼스를 검토

---

## 🦑 **ArgoCD (GitOps)**

- **선언적 인프라 관리**: Git에 모든 매니페스트를 저장하고 변경 이력을 버전 관리
    - Git 상태가 곧 클러스터 상태가 되어 일관성을 보장
- **자동 동기화 및 Drift 복구**
    - Drift(구성 드리프트)란 Git에 선언된 리소스 상태와 실제 클러스터 내 리소스 상태 간 불일치를 의미
    - ArgoCD는 이 불일치를 자동 탐지하고 Git 상태로 복구하여, 원하는 선언적 상태를 지속적으로 유지
- **쉽고 안전한 롤백**: 모든 배포 이력이 Git 커밋 단위로 남아 있어, 특정 커밋으로 즉시 롤백
    - CI 파이프라인과 연동해 PR이 머지되기 전 실제 적용 결과를 미리 검증해 충돌, 오류, 리소스 변경 영향을 사전에 파악하고 해결
- **멀티 클러스터 관리**: 단일 ArgoCD 인스턴스로 여러 클러스터(EKS, GKE 등)를 통합 관리할 수 있어, 멀티 클러스터 운영 복잡도를 대폭 감소

---

<h2>☸️ Helm Chart 예시</h2>
<h3>구조</h3>
<pre><code class="language-yaml">careerbee-chart/
├── Chart.yaml             # 차트 메타데이터
├── values.yaml            # 기본 값 정의
├── templates/
│   ├── deployment.yaml    # Deployment 리소스 템플릿
│   ├── service.yaml       # Service 리소스 템플릿
│   ├── hpa.yaml           # HPA 템플릿
│   ├── ingress.yaml       # Ingress 리소스
│   └── _helpers.tpl       # 템플릿 헬퍼 함수
</code></pre>
<h3><strong><code>Chart.yaml</code></strong></h3>
<pre><code class="language-yaml">apiVersion: v2
name: careerbee
description: CareerBee 서비스 Helm 차트
version: 0.1.0
appVersion: &quot;1.0.0&quot;
</code></pre>
<h3><strong><code>values.yaml</code></strong></h3>
<pre><code class="language-yaml">replicaCount: 3
image:
  repository: 123456789012.dkr.ecr.ap-northeast-2.amazonaws.com/careerbee-be
  tag: prod-1.0.1
service:
  type: LoadBalancer
  port: 80
resources:
  limits:
    cpu: 500m
    memory: 512Mi
  requests:
    cpu: 250m
    memory: 256Mi
hpa:
  enabled: true
  minReplicas: 2
  maxReplicas: 10
  targetCPUUtilizationPercentage: 70
ingress:
  host: careerbee.dev.example.com
</code></pre>
<h3><code>templates/deployment.yaml</code></h3>
<pre><code class="language-yaml">yaml
복사편집
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include &quot;careerbee.fullname&quot; . }}
  labels:
    app: {{ include &quot;careerbee.name&quot; . }}
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      app: {{ include &quot;careerbee.name&quot; . }}
  template:
    metadata:
      labels:
        app: {{ include &quot;careerbee.name&quot; . }}
    spec:
      containers:
        - name: {{ include &quot;careerbee.name&quot; . }}
          image: &quot;{{ .Values.image.repository }}:{{ .Values.image.tag }}&quot;
          ports:
            - containerPort: 8080
          resources:
            limits:
              cpu: {{ .Values.resources.limits.cpu }}
              memory: {{ .Values.resources.limits.memory }}
            requests:
              cpu: {{ .Values.resources.requests.cpu }}
              memory: {{ .Values.resources.requests.memory }}
          livenessProbe:
            httpGet:
              path: /health
              port: 8080
            initialDelaySeconds: 30
            periodSeconds: 10
          readinessProbe:
            httpGet:
              path: /ready
              port: 8080
            initialDelaySeconds: 5
            periodSeconds: 10

</code></pre>
<h3><code>templates/service.yaml</code></h3>
<pre><code class="language-yaml">apiVersion: v1
kind: Service
metadata:
  name: {{ include &quot;careerbee.fullname&quot; . }}
spec:
  type: {{ .Values.service.type }}
  ports:
    - port: {{ .Values.service.port }}
      targetPort: 8080
      protocol: TCP
  selector:
    app: {{ include &quot;careerbee.name&quot; . }}
</code></pre>
<h3><code>templates/hpa.yaml</code></h3>
<pre><code class="language-yaml">{{- if .Values.hpa.enabled }}
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: {{ include &quot;careerbee.fullname&quot; . }}-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: {{ include &quot;careerbee.fullname&quot; . }}
  minReplicas: {{ .Values.hpa.minReplicas }}
  maxReplicas: {{ .Values.hpa.maxReplicas }}
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: {{ .Values.hpa.targetCPUUtilizationPercentage }}
{{- end }}
</code></pre>
<h3><code>templates/ingress.yaml</code></h3>
<pre><code class="language-yaml">apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: {{ include &quot;careerbee.fullname&quot; . }}
  annotations:
    kubernetes.io/ingress.class: nginx
spec:
  rules:
    - host: {{ .Values.ingress.host }}
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: {{ include &quot;careerbee.fullname&quot; . }}
                port:
                  number: {{ .Values.service.port }}

</code></pre>
<blockquote>
<p>values.yaml 안에 ingress.host 값도 추가돼 있어야 정상 동작</p>
</blockquote>
<h3><code>templates/_helpers.tpl</code></h3>
<pre><code class="language-yaml">{{/*
Generate a name for resources
*/}}
{{- define &quot;careerbee.name&quot; -}}
careerbee
{{- end }}

{{/*
Generate a fullname for resources
*/}}
{{- define &quot;careerbee.fullname&quot; -}}
{{ .Release.Name }}-{{ include &quot;careerbee.name&quot; . }}
{{- end }}
</code></pre>
<hr>
<h1>💰 비용 예측</h1>

구성 요소 | 예상 비용 (월간) | 설명
-- | -- | --
EC2 t3.medium (Worker Node, FE/BE) X 4 | 약 $60~65 | EKS 클러스터 Worker Node로 사용 (FE/BE 마이크로서비스 운영)
EC2 t3.micro (OpenVPN) | 약 $5 | 개발자 전용 VPN 서버 (Private Subnet 접근용)
EKS(Cluster) X 2 | 약 $36 | Dev/Prod 별로 EKS 클러스터 2개 운영 (Control Plane 관리비: $0.10/시간)
ECR 스토리지 | 약 $3 | Docker 이미지 저장소 (ECR GB당 과금)
S3 (정적 리소스 저장) | 약 $1~3 | 이미지, 로그 백업용 S3 버킷 (저장량/트래픽에 따라 가변)
VPC X 3 + NAT Gateway + Transit Gateway | 약 $90 | Dev/Prod/Shared용 VPC 3개 + Transit 연결용 기본 비용
Elastic Load Balancer(ALB) X 2 | 약 $30~40 | Public ALB 2개 (Dev/Prod용 Ingress Controller 앞단 배치)
EC2 GPU 인스턴스(AI) X 2 | 약 $267 | g5g.2xlarge, FastAPI inferencing 서버 + AI 모델
NAT Gateway | 약 $40 | Private Subnet의 인터넷 통신용 (시간당 + 트래픽당 요금)
Transit Gateway | 약 $50 | Dev VPC - Prod VPC - 외부망 연동 트래픽 라우팅
RDS(MySQL) X 2 | 약 $200 | 운영용 RDS (Multi-AZ 활성화), Dev/Prod 각 1개


<blockquote>
<p>💡 예상 총합 (월): 약 $790 수준(주 45시간 운영 기준)</p>
</blockquote>

---
> 📌 본 페이지는 **2025년 4월 29일**에 마지막으로 업데이트되었습니다.
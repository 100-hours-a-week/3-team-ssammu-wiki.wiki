<h1>CD 파이프라인 흐름도</h1>

<h1>CD 설계 설명서</h1>
<h2>🎯 목적</h2>
<ul>
<li>코드 변경 시 운영 서버에 자동 반영되도록 하여 <strong>배포 효율성</strong>, <strong>신뢰성</strong>, <strong>확장성</strong> 확보</li>
<li>수동 배포의 실수/지연/불일치 문제를 해소하기 위해 CD(지속적 배포) 파이프라인 도입</li>
</ul>
<h3>❓ 왜 CD(지속적 배포)가 필요한가?</h3>

항목 | 수동 배포 | CD(지속적 배포)
-- | -- | --
효율성 | 배포할 때마다 수동 명령어 입력 필요 |  
→ 반복적이고 소모적 | 푸시 후 자동으로 배포되어 반복 작업 제거 |  
속도 | 배포 속도 담당자 역량에 의존 |  
→ 병목 발생 가능 | 일관된 속도로 자동 배포 가능 → 릴리즈 주기 단축 |  
신뢰성 | 작업자 실수(파일 누락, 순서 오류 등) 발생 가능 | 스크립트 기반 자동 처리로 신뢰도 상승
확장성 | 서버/환경 수 증가 시 수작업 관리 한계 발생 | 환경 수에 관계없이 일관된 배포 가능
모니터링 | 배포 실패 여부 확인 어려움 | 실패 시 롤백, 알림, 상태 체크 가능


<ul>
<li>GCP의 Cloud Deploy는 GKE와 같은 Kubernetes 기반 서비스에만 사용 가능하므로, GCE 환경에서는 대체가 어려움</li>
<li>대신 <strong>GitHub Self-Hosted Runner</strong>를 GCE 내부에 설치하여 SSH 접근 없이도 내부 리소스에 직접 접근 가능한 CD 파이프라인을 구현함</li>
<li>MVP 이후 단계부터는 AWS 전환을 통해 CD 전략을 실현하고, 점진적 인프라 고도화를 도모함</li>
<li>EC2 + Docker 기반은 단일 서버 환경에서 운영 단순화를 위한 중간 전환 전략으로 활용</li>
<li>ECR + ECS는 관리 포인트가 적고 CI/CD 구성도 단순해 MVP 확장기 초반에 적절</li>
<li>EKS는 운영 복잡도가 있지만, 롤링 배포/오토스케일링/서비스 격리 측면에서 가장 유연한 구조 제공</li>
</ul>
<hr>
<h2>1️⃣ Big Bang 직후 CD 도입 <strong>(Self-Hosted GitHub Runner)</strong></h2>
<h3>📌 CD 전략 및 설계 개요</h3>
<ul>
<li><strong>도입 이유</strong>: GCP 환경에서 Cloud Deploy가 GKE(쿠버네티스 환경)에만 적용 가능하므로, GCE 인스턴스에 GitHub Actions Runner를 직접 설치하여 내부에서 배포 스크립트를 실행할 수 있도록 구성</li>
<li><strong>사용 도구</strong>: GitHub Actions (Self-Hosted Runner)</li>
</ul>
<h3>🚦 배포 전략</h3>
<ul>
<li><strong>Shell Script 기반 배포 자동화</strong>
<ul>
<li><code>git pull → build → 서비스 재시작</code> 흐름을 Runner 내부에서 수행</li>
<li>외부에서 SSH 접속 없이도 CD 구성 가능</li>
</ul>
</li>
</ul>
<h3>⚙️ GitHub Actions 흐름</h3>
<pre><code>GitHub Push → Self-Hosted Runner 트리거 → 빌드 스크립트 실행 → GCE 내부 서비스 재시작
</code></pre>
<h3>🔧 주요 파일</h3>
<ul>
<li><code>github-actions.yml</code>: Push 이벤트 기반 빌드 트리거</li>
<li><code>deploy.sh</code>: 빌드, 프로세스 종료 및 실행 포함된 배포 스크립트</li>
</ul>
<blockquote>
<p>🔐 프라이빗 서브넷 환경에서도 VPN 터널 없이 배포가 가능하며, 개발 초기 단계에서 직접 로그 확인, 리소스 접근 등의 흐름이 자연스럽게 이어질 수 있다는 점에서 유용함</p>
</blockquote>
<hr>
<h2>2️⃣ EC2 + Docker 기반 CD 설계</h2>
<h3>📌 도입 배경</h3>
<ul>
<li>GCP 환경 이후 AWS로 마이그레이션하면서, EC2를 활용한 배포 구조로 전환</li>
<li>EC2에서 직접 실행 중인 프로세스 관리를 간소화하고, Docker를 통해 컨테이너 기반 배포로 점진적으로 전환</li>
</ul>
<h3>🚦 배포 전략</h3>
<ul>
<li>로컬 GitHub Actions에서 Docker 이미지 빌드 후 EC2에 자동 배포</li>
<li>수동 <code>docker run</code> 대신 <strong>CodeDeploy와 연계</strong>하여 배포 자동화</li>
<li>CodeDeploy 배포 후 스크립트에서 컨테이너 정지 및 재시작 포함</li>
</ul>
<h3>⚙️ GitHub Actions 흐름</h3>
<pre><code>Push → GitHub Actions → Docker Build → S3 업로드 → CodeDeploy 트리거 → EC2에서 Docker run 자동 수행
</code></pre>
<h3>🔧 주요 파일</h3>
<ul>
<li><code>github-actions.yml</code>: Docker build + S3 업로드 + CodeDeploy 트리거</li>
<li><code>appspec.yml</code>: 배포 중 실행될 컨테이너 제어 스크립트 정의</li>
</ul>
<hr>
<h2>3️⃣ ECR + ECS 기반 CD 설계</h2>
<h3>📌 도입 배경</h3>
<ul>
<li>ECS + EC2 구조를 통해 블루그린 배포 지원</li>
</ul>
<h3>🚦 배포 전략</h3>
<ul>
<li><strong>Blue-Green Deployment (CodeDeploy 연동)</strong></li>
<li>상태 체크 후 실패 시 <strong>자동 롤백</strong> 가능</li>
</ul>
<h3>⚙️ GitHub Actions 흐름</h3>
<pre><code>Push → GitHub Actions → Docker Build &amp; ECR Push → ECS 서비스 업데이트 → 상태 체크
</code></pre>
<h3>🔧 주요 파일</h3>
<ul>
<li><code>github-actions.yml</code>: Build + ECR Push + Update-Service</li>
<li><code>task-definition.json</code>: 컨테이너 이미지 태그 관리</li>
<li><code>appspec.yml</code>, <code>hooks</code>: ECS + CodeDeploy 연동 설정</li>
</ul>
<hr>
<h2>4️⃣ EKS 기반 CD 설계 (GitOps 확장 포함)</h2>
<h3>📌 도입 배경</h3>
<ul>
<li>대규모 트래픽 대응, 자원 자동화 운영 필요성 증가</li>
</ul>
<h3>🚦 배포 전략</h3>
<ul>
<li><strong>Canary / Progressive Delivery</strong></li>
<li>Helm + Argo Rollouts 기반의 점진적 릴리즈 적용 고려</li>
</ul>
<h3>⚙️ GitHub Actions 흐름</h3>
<pre><code>Push → GitHub Actions → Helm upgrade → 상태 모니터링 → 실패 시 롤백
</code></pre>
<h3>🔧 주요 도구 및 구성</h3>
<ul>
<li><code>Helm Chart</code>, <code>values.yaml</code>, <code>argo-rollouts</code></li>
<li><code>github-actions.yml</code>: Lint + Helm Upgrade + 테스트 포함</li>
</ul>
<hr>
<h3>✅ 정리</h3>
<ul>
<li>각 CD 방식은 팀의 DevOps 숙련도, 트래픽 규모, 서비스 분리도에 따라 순차 도입이 적합함</li>
<li>초기에는 GitHub Actions Self-Hosted Runner를 활용하여 GCE 기반 수동 배포 환경을 자동화</li>
<li>AWS로 마이그레이션하면서 CodeDeploy → Docker → ECS/EKS로 점진 확장하여 안정성과 유연성을 확보하는 전략을 채택함</li>
</ul>
<!-- notionvc: f36ffafb-3743-46bc-8359-652efcd6158a -->
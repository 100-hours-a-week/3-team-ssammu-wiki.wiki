# 1. CI 도입 배경

### 🚧 기존 문제점

- **수동 배포**로 인한 실수 발생
    
    개발자가 직접 SSH로 VM에 접속하고 `scp`로 파일을 전송하는 방식은 반복적이고 오류 가능성이 높음
    
- **코드 품질 관리 부재**
    
    일관된 테스트나 린트 과정을 거치지 않고 코드가 병합되는 경우가 발생
    
- **협업 및 가시성 부족**
    
    누가 어떤 코드를 언제 어떤 환경에 반영했는지 추적이 어려움
    

---

# 2. CI의 정의 및 목표

### ✅ CI(지속적 통합, Continuous Integration)란?

> 여러 개발자가 변경한 코드를 주기적으로 통합하고, 빌드 및 테스트 자동화를 통해 품질을 유지하는 개발 방법론입니다.
> 

### 🎯 도입 목표

- **자동화된 빌드·테스트 파이프라인 구축**
    
    푸시(Push) 또는 PR 시점에 자동으로 동작하여 코드 품질 유지
    
- **일관된 개발 환경 유지**
    
    모든 브랜치/커밋에서 동일한 환경에서 테스트 및 분석 수행
    
- **문제 조기 발견 및 빠른 피드백**
    
    테스트 실패, 린트 오류 등을 빠르게 감지하고 수정 유도
    
- **배포 안정성 확보**
    
    빌드 결과를 Cloud Storage 등에 안전하게 저장하여 배포 안정성 강화
    

---

# 3. 소스 관리 및 CI 도구 선정과 이유

### ✅ 1) GitHub을 사용하는 이유

현재 우리 팀은 소스코드 관리 및 협업 도구로 **GitHub**을 사용하고 있습니다. 그 이유는 다음과 같습니다:

| 항목 | 설명 |
| --- | --- |
| **업계 표준 도구** | 대부분의 오픈소스 프로젝트와 스타트업, 기업 개발팀이 사용 중이며, 협업 관행이 잘 정립돼 있음 |
| **PR 기반 협업** | Pull Request를 통해 코드 리뷰, 승인, 머지 과정이 투명하고 체계적으로 관리됨 |
| **가시성 및 추적성** | 커밋/PR/리뷰/릴리즈 기록이 명확하게 남아 팀 내 히스토리 관리가 용이 |
| **확장 가능한 생태계** | Actions, Dependabot, 보안 검사 등 다양한 자동화 기능을 설정 없이 바로 사용 가능 |
| **보안 및 권한 관리** | 조직별 권한 설정, 브랜치 보호, 비밀 값 관리 등 협업 시 필요한 보안 기능이 완비 |
| **비용 효율성** | Private 저장소도 무료 제공되며, 팀 규모가 작아도 부담 없이 사용 가능 |

> GitHub은 단순한 코드 저장소를 넘어서 효율적인 협업 플랫폼으로 기능하고 있으며, CI/CD와도 밀접하게 통합되어 있어 유지관리 부담이 적습니다.
> 

---

### ✅ 2) CI 도구 비교 및 선택: GitHub Actions

GitHub과 완전히 통합되는 CI 도구로는 **GitHub Actions**를 선택했습니다. 아래는 주요 CI 도구와의 비교입니다:

| 항목 | GitHub Actions | GitLab CI/CD | Jenkins |
| --- | --- | --- | --- |
| **GitHub 통합성** | ✅ 완전 통합, 별도 연동 불필요 | 🔶 외부 연동 필요 | ❌ 수동 연동 및 설정 필요 |
| **설정 방식** | `.yml` 기반으로 직관적 | `.gitlab-ci.yml` | Groovy 스크립트 또는 UI 설정 |
| **학습 곡선** | ✅ 낮음 | 중간 | ❌ 높음 |
| **확장성** | GitHub Marketplace에서 수천 개 액션 제공 | 일부 오픈소스 지원 | 플러그인 많지만 복잡 |
| **보안 연동** | GitHub 계정 및 조직 권한과 통합 | 별도 인증 필요 | 별도 설정 필요 |
| **비용** | ✅ Private 저장소도 무료 tier 지원 | 무료 tier 제한 존재 | 서버 직접 운영 필요 |
| **GCP 연동** | 공식 액션 및 `gcloud` CLI 지원으로 간편 | 매뉴얼 설정 필요 | 플러그인 또는 Shell 스크립트 작성 필요 |

> GitHub Actions는 GitHub 기반의 워크플로우를 가장 자연스럽고 쉽게 자동화할 수 있는 CI 도구입니다.
> 
> 
> 별도 CI 서버 없이도 빠르게 구축 가능하며, GCP 및 타 서비스와의 연동도 간단하다는 점에서 실무 적용성과 효율성이 매우 뛰어납니다.
> 

---

# 4. 브랜치 전략

| 브랜치 이름 | 용도 | 병합 방식 | 브랜치 생성 기준 | 파이프라인 설명 |
| --- | --- | --- | --- | --- |
| `main` | 운영 기준 안정화된 코드 스냅샷 - 운영 릴리즈 후 merge됨 | Push, PR + 리뷰 후 병합 | - |  |
| `release/x.y.z` | 운영 배포 브랜치 | Push, PR + 리뷰 후 병합 | `dev` | build → test → lint → artifact |
| `dev` | 통합 테스트 브랜치 | Push, PR + 리뷰 후 병합 | `main` | build → test → lint → artifact|
| `feature/*` | 기능 개발 브랜치 | Push | `dev` | lint |
| `hotfix/*` | 운영 중 긴급 수정 | Push | `release` | build → test → lint |

## 브랜치 흐름도 요약
```
(feature/회원가입) → dev → release/1.0.0 → main
                          ↑         ↓
                     hotfix/*     운영 기준 스냅샷
```

## 운영 시 유의사항
`release` 브랜치는 운영 배포 전 QA 최종 공간입니다. 검수 후에만 `main`에 병합합니다.

`main`은 운영 배포 이력이 축적된 스냅샷 저장소 역할을 하며, 직접 배포에는 관여하지 않습니다.

긴급 수정 시에는 반드시 `hotfix/*`를 사용하며, `release`와 `dev`에 모두 병합합니다.

---

# 5. CI 파이프라인 정의

### 🪜단계 정의

초기 설계는 아래와 같이 나눠보면 좋아요:

1. **Build**: 종속성 설치, 빌드 (ex. `npm install`, `npm run build`)
2. **Test**: 유닛 및 통합 테스트 수행 (ex. `npm run test`)
3. **Lint** : 코드 스타일 점검 (ex. `eslint`)
4. **Artifact Upload**: 빌드 결과물을 GCS에 업로드하여 버전 관리 및 롤백 대비

### **📦 GCS 저장 경로 형식 (커밋 해시 기준 버전 관리)**

| **서비스** | **저장 경로 예시** | **설명** |
| --- | --- | --- |
| **Backend** | gs://careerbee-deploy-artifacts/backend/app-<commit>.jar | 각 커밋마다 JAR 파일 저장 |
| **Frontend** | gs://careerbee-deploy-artifacts/frontend/<commit>/ | 정적 리소스 디렉토리 전체 저장 |
| **AI Server** | gs://careerbee-deploy-artifacts/ai/ai-<commit>.zip | 소스, 가상환경 포함 압축 파일 저장 |

> artifact는 빌드된 실행 파일 또는 정적 파일을 의미하며, 커밋 해시를 기준으로 저장되어 **롤백 시 정확한 시점 복원이 가능**합니다.
> 

---

### 🔹 `feature/*` 브랜치 파이프라인

| 항목 | 내용 |
| --- | --- |
| **Trigger** | `push` |
| **주요 단계** | `checkout → install → lint` |
| **배포 여부** | ❌ 없음 |
| **기능** | 개발 중 빠른 피드백용 (단계 실패 시 PR 방지) |

---

### 🔸 `dev` 브랜치 파이프라인

| 항목 | 내용 |
| --- | --- |
| **Trigger** | `push`, `pull_request`  (PR 대상이 dev일 경우) |
| **주요 단계** | `checkout → install → build → test → lint` |
| **배포 여부** | ❌ 없음 |
| **기능** | 통합 품질 점검 및 QA 환경 대응  |

---

### 🟢 `release/x.y.z` 브랜치 파이프라인

| 항목 | 내용 |
| --- | --- |
| **Trigger** | `push`, `pull_request`  (PR 대상이 release일 경우) |
| **주요 단계** | `checkout → install → build → test → lint` |
| **배포 여부** | ✅ 운영 환경 자동 반영 |
| **기능** | 실서비스 반영, 안정성 확보 최우선 |

---

### 🔴 `**hotfix/*` 브랜치 파이프라인**

| **항목** | **내용** |
| --- | --- |
| **Trigger** | `push` |
| **주요 단계** | `checkout → install → build → test → lint` |
| **배포 여부** | ❌ **없음 (main 병합 시 자동 배포 진행)** |
| **기능** | 긴급 수정 사항에 대해 release 수준의 품질 체크 및 빠른 배포 지원 |

---

# **6. 파이프라인 다이어그램**
<img width="670" alt="스크린샷 2025-04-23 11 37 14" src="https://github.com/user-attachments/assets/6e12a2e6-3026-4f33-a478-2a7265e8be9d" />

- 모든 브랜치는 Push 또는 PR 시 GitHub Actions CI가 자동 실행됩니다.
- `feature` 브랜치는 Lint만 수행하며, `dev/release`에서는 Build, Test, Lint가 실행됩니다.
- `main` 브랜치에서는 빌드 산출물이 GCS에 업로드되어 CD 파이프라인과 연계됩니다.

---

# 7. GitHub Actions 설정 파일 예시

```yaml
name: CI Pipeline

# 📌 1. 어떤 이벤트에서 실행할지 설정
on:
  push:
    branches:
      - 'main'       # 운영 브랜치
      - 'dev'        # 통합 테스트 브랜치
      - 'feature/**' # 기능 개발 브랜치
      - 'hotfix/**'  # 긴급 수정 브랜치
  pull_request:
    branches:
      - 'main'
      - 'dev'

# 📌 2. 공통 환경 변수
env:
  NODE_VERSION: '18'
  GCS_BUCKET: ${{ secrets.GCS_BUCKET_NAME }}     # GCS 버킷 이름 (Secrets에 저장 필요)
  GCP_SA_KEY: ${{ secrets.GCP_SA_KEY }}          # GCP 서비스 계정 키 (JSON)
  COMMIT_HASH: ${{ github.sha }}                 # 현재 커밋 해시 (배포 시 버전 추적용)

jobs:
  ci:
    runs-on: ubuntu-latest  # GitHub에서 제공하는 리눅스 환경 사용

    steps:
      # 📦 코드 체크아웃
      - name: 📦 Checkout code
        uses: actions/checkout@v3

      # ⚙️ Node.js 설치
      - name: ⚙️ Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: ${{ env.NODE_VERSION }}

      # 📥 Node 패키지 설치
      - name: 📥 Install dependencies
        run: npm ci

      # ✅ [feature 브랜치 전용] Lint만 수행
      - name: 🧹 Lint (feature only)
        if: startsWith(github.ref, 'refs/heads/feature/')
        run: npm run lint

      # ⏩ feature 브랜치에서는 빌드/테스트 생략
      - name: ⏩ Skip build/test (feature only)
        if: startsWith(github.ref, 'refs/heads/feature/')
        run: echo "Skip build/test for feature/*"

      # ✅ [main/dev/hotfix] 공통 빌드 및 테스트

      # 🛠 프로젝트 빌드
      - name: 🛠 Build project
        if: "!startsWith(github.ref, 'refs/heads/feature/')"
        run: npm run build

      # 🧪 백엔드 테스트
      - name: 🧪 Run Backend tests
        if: "!startsWith(github.ref, 'refs/heads/feature/')"
        run: npm run test:backend

      # 🧪 프론트엔드 테스트
      - name: 🧪 Run Frontend tests
        if: "!startsWith(github.ref, 'refs/heads/feature/')"
        run: npm run test:frontend

      # 🧪 AI 서버 테스트 (Python)
      - name: 🧪 Run AI tests
        if: "!startsWith(github.ref, 'refs/heads/feature/')"
        run: |
          cd ai
          python -m venv venv
          source venv/bin/activate
          pip install -r requirements.txt
          pytest

      # 🧹 린트 실행 (공통)
      - name: 🧹 Lint
        if: "!startsWith(github.ref, 'refs/heads/feature/')"
        run: npm run lint

      # ☁️ 배포 단계 (main 브랜치 한정)

      - name: 📦 Package backend
        if: github.ref == 'refs/heads/main'
        run: zip -r app-${COMMIT_HASH:7}.zip dist/

      - name: ☁️ Upload backend to GCS
        if: github.ref == 'refs/heads/main'
        uses: google-github-actions/upload-cloud-storage@v1
        with:
          path: app-${COMMIT_HASH:7}.zip
          destination: ${{ env.GCS_BUCKET }}/backend/
          credentials: ${{ env.GCP_SA_KEY }}

      - name: 📦 Package frontend
        if: github.ref == 'refs/heads/main'
        run: |
          mkdir -p packaged/frontend-${COMMIT_HASH:7}
          cp -r dist/* packaged/frontend-${COMMIT_HASH:7}/

      - name: ☁️ Upload frontend to GCS
        if: github.ref == 'refs/heads/main'
        uses: google-github-actions/upload-cloud-storage@v1
        with:
          path: packaged/frontend-${COMMIT_HASH:7}
          destination: ${{ env.GCS_BUCKET }}/frontend/${{ env.COMMIT_HASH }}
          credentials: ${{ env.GCP_SA_KEY }}

      - name: 📦 Package AI
        if: github.ref == 'refs/heads/main'
        run: zip -r ai-${COMMIT_HASH:7}.zip ai/ venv/ requirements.txt main.py

      - name: ☁️ Upload AI to GCS
        if: github.ref == 'refs/heads/main'
        uses: google-github-actions/upload-cloud-storage@v1
        with:
          path: ai-${COMMIT_HASH:7}.zip
          destination: ${{ env.GCS_BUCKET }}/ai/
          credentials: ${{ env.GCP_SA_KEY }}
```

---

### **📁 프로젝트 디렉토리 구조 및 구성 파일 정리**

```jsx
📦 root/
├── backend/                    # 백엔드 애플리케이션 소스
│   ├── dist/                  # 빌드 산출물 (ex. app-<commit>.zip)
│   └── tests/                 # 백엔드 유닛/통합 테스트 코드
│
├── frontend/                  # 프론트엔드 애플리케이션 소스
│   ├── dist/                  # 정적 파일 빌드 산출물 (GCS에 업로드됨)
│   └── __tests__/             # 프론트엔드 컴포넌트 테스트 코드
│
├── ai/                        # AI 서버 관련 소스
│   ├── main.py               # AI 서버 진입점
│   ├── requirements.txt      # Python 종속성 명세
│   ├── venv/                 # Python 가상환경 (CI에서 생성)
│   └── tests/                # pytest 기반 테스트 코드
│
├── package.json               # 공통 빌드 및 테스트 스크립트 정의
├── .eslintrc.json             # 린트 규칙 설정
│
├── .github/
│   └── workflows/
│       └── ci.yml            # GitHub Actions CI 파이프라인 설정 파일
```

---

### **🧾 주요 파일 및 폴더 설명**

| **경로** | **항목** | **설명** |
| --- | --- | --- |
| /.github/workflows/ci.yml | GitHub Actions 설정 파일 | 브랜치별 CI 실행 정의 (build/test/lint/deploy) |
| /package.json | 빌드/테스트 스크립트 | test:backend, test:frontend, lint 등 명령어 정의 |
| /backend/dist/ | 빌드 산출물 | 압축 후 GCS에 업로드됨 |
| /frontend/dist/ | 정적 파일 빌드 결과 | GCS에 전체 폴더 업로드 |
| /ai/ | AI 서버 | 실행 파일(main.py), 가상환경(venv), 테스트 코드 포함 |
| /ai/tests/ | pytest 테스트 | pytest가 인식하는 Python 테스트 파일들 |
| /.eslintrc.json | 린트 설정 | ESLint 규칙 정의 |

---

# 8. GitHub Secrets 목록

| 이름 | 설명 |
| --- | --- |
| `GCS_BUCKET_NAME` | 산출물 저장용 GCS 버킷 이름 |
| `GCP_SA_KEY` | 서비스 계정 키 (JSON 전체 내용) |

---

# 9. 예상되는 문제점 및 한계

### 🕐 1) **CI 실행 시간 증가**

- `dev`/`main` 브랜치의 경우 빌드, 테스트, 린트까지 포함되므로 PR마다 **전체 파이프라인 실행에 수분 이상 소요**
- 점점 프로젝트가 커지면 더 느려질 수 있음

**대응 방향**: 캐싱 전략 (`actions/cache`), step 병렬 처리, 테스트 분리 실행 도입 예정

---

### 💸 2) **GitHub Actions 실행 시간 제한 및 요금**

- 무료 tier에는 월별 실행 시간 제한이 존재함 (2,000분/월)
- 다수의 병렬 브랜치나 빈번한 Push 발생 시 **과금 발생 가능성**

**대응 방향**: Lint만 실행하는 브랜치 구분, 필요한 조건에서만 full CI 실행

---
> 📌 본 페이지는 2025년 5월 12일에 마지막으로 업데이트되었습니다.
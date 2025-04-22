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
| `main` | 운영 배포 브랜치 | Push, PR + 리뷰 후 병합 | - | build → test → lint → artifact |
| `dev` | 통합 테스트 브랜치 | Push, PR + 리뷰 후 병합 | `main` | build → test → lint |
| `feature/*` | 기능 개발 브랜치 | Push | `dev` | lint |

---

# 5. 파이프라인 정의

### 🪜 단계 정의

1. **Build**: 종속성 설치, 빌드 (ex. `npm install`, `npm run build`)
2. **Test**: 유닛 및 통합 테스트 수행 (ex. `npm run test`)
3. **Lint** : 코드 스타일 점검 (ex. `eslint`)
4. **Artifact Upload**: 빌드 결과물 GCS로 업로드하여 버전 관리 및 롤백 대비

### **📦 GCS 저장 경로 형식 (커밋 해시 기준 버전 관리)**

| **서비스** | **저장 경로 예시** | **설명** |
| --- | --- | --- |
| **Backend** | gs://careerbee-deploy-artifacts/backend/app-<commit>.jar | 각 커밋마다 JAR 파일 저장 |
| **Frontend** | gs://careerbee-deploy-artifacts/frontend/<commit>/ | 정적 리소스 디렉토리 전체 저장 |
| **AI Server** | gs://careerbee-deploy-artifacts/ai/ai-<commit>.zip | 소스, 가상환경 포함 압축 파일 저장 |

> artifact는 빌드된 실행 파일 또는 정적 파일을 의미하며, 커밋 해시를 기준으로 저장되어 **롤백 시 정확한 시점 복원이 가능**합니다.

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

### 🟢 `main` 브랜치 파이프라인

| 항목 | 내용 |
| --- | --- |
| **Trigger** | `push`, `pull_request`  (PR 대상이 main일 경우) |
| **주요 단계** | `checkout → install → build → test → lint` |
| **배포 여부** | ✅ 운영 환경 자동 반영 |
| **기능** | 실서비스 반영, 안정성 확보 최우선 |

---

# **6. 파이프라인 다이어그램**
![SSMU-CI](https://github.com/user-attachments/assets/ecdc4b1e-097a-43e0-9008-f0106ae702d1)
- 모든 브랜치는 Push 또는 PR 시 GitHub Actions CI가 자동 실행됩니다.
- feature 브랜치는 Lint만 수행하며, dev/main에서는 Build, Test, Lint가 실행됩니다.
- main 브랜치에서는 빌드 산출물이 GCS에 업로드되어 CD 파이프라인과 연계됩니다.

---

# 7. GitHub Actions 설정 파일 예시
```yaml
name: CI Pipeline

on:
  push:
    branches:
      - 'main'
      - 'dev'
      - 'feature/**'
  pull_request:
    branches:
      - 'main'
      - 'dev'

env:
  NODE_VERSION: '18'
  GCS_BUCKET: ${{ secrets.GCS_BUCKET_NAME }}
  GCP_SA_KEY: ${{ secrets.GCP_SA_KEY }}
  COMMIT_HASH: ${{ github.sha }}

jobs:
  ci:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: ${{ env.NODE_VERSION }}

      - name: Install dependencies
        run: npm ci

      # Lint only for feature/*
      - name: Run lint (feature only)
        if: startsWith(github.ref, 'refs/heads/feature/')
        run: npm run lint

      - name: Skip build/test (feature only)
        if: startsWith(github.ref, 'refs/heads/feature/')
        run: echo "Skipping build and test for feature branch."

      # Full steps for dev/main
      - name: 🛠 Build project
        if: "!startsWith(github.ref, 'refs/heads/feature/')"
        run: npm run build

      - name: 🧪 Run tests
        if: "!startsWith(github.ref, 'refs/heads/feature/')"
        run: npm test

      - name: 🧹 Run lint
        if: "!startsWith(github.ref, 'refs/heads/feature/')"
        run: npm run lint

      # ===== 롤백 대응: main 브랜치에 한해 GCS 업로드 =====

      - name: 📦 Package build artifact (Backend)
        if: github.ref == 'refs/heads/main'
        run: |
          mkdir -p packaged
          zip -r packaged/app-${COMMIT_HASH:7}.zip dist/

      - name: ☁️ Upload Backend artifact to GCS
        if: github.ref == 'refs/heads/main'
        uses: google-github-actions/upload-cloud-storage@v1
        with:
          path: packaged/app-${COMMIT_HASH:7}.zip
          destination: ${{ env.GCS_BUCKET }}/backend/
          credentials: ${{ env.GCP_SA_KEY }}

      - name: 📦 Package frontend static files
        if: github.ref == 'refs/heads/main'
        run: |
          mkdir -p packaged/frontend-${COMMIT_HASH:7}
          cp -r dist/* packaged/frontend-${COMMIT_HASH:7}/

      - name: ☁️ Upload Frontend static files to GCS
        if: github.ref == 'refs/heads/main'
        uses: google-github-actions/upload-cloud-storage@v1
        with:
          path: packaged/frontend-${COMMIT_HASH:7}
          destination: ${{ env.GCS_BUCKET }}/frontend/${{ env.COMMIT_HASH }}
          credentials: ${{ env.GCP_SA_KEY }}

      - name: 📦 Package AI server code (zip)
        if: github.ref == 'refs/heads/main'
        run: |
          mkdir -p packaged
          zip -r packaged/ai-${COMMIT_HASH:7}.zip ai/ venv/ requirements.txt main.py

      - name: ☁️ Upload AI server artifact to GCS
        if: github.ref == 'refs/heads/main'
        uses: google-github-actions/upload-cloud-storage@v1
        with:
          path: packaged/ai-${COMMIT_HASH:7}.zip
          destination: ${{ env.GCS_BUCKET }}/ai/
          credentials: ${{ env.GCP_SA_KEY }}
```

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
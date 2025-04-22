# 🎨 CD 파이프라인 흐름도
![CareerBee_CD_파이프라인(MVP) drawio](https://github.com/user-attachments/assets/80e4c9b0-c8e7-4a1c-9f00-7ee08f8e4f15)

## 전체 동작 요약
```
GitHub Push
    ↓
GitHub Actions (CI)
    ↓
백엔드 JAR / 프론트 정적 파일 / AI 소스 GCS 업로드
    ↓
Self-Hosted Runner
    ↓
deploy.sh 실행
    ↓
백엔드 JAR 교체 및 실행
프론트 정적 파일 복사
AI 서버 재시작
```

<h1>📄 CD 설계 설명서</h1>
<h3>❓ 왜 CD(지속적 배포)가 필요한가?</h3>

항목 | 수동 배포 | CD(지속적 배포)
-- | -- | --
효율성 | 배포할 때마다 수동 명령어 입력 필요<br> → 반복적이고 소모적 | 푸시 후 자동으로 배포되어 반복 작업 제거 |  
속도 | 배포 속도 담당자 역량에 의존<br> → 병목 발생 가능 | 일관된 속도로 자동 배포 가능 → 릴리즈 주기 단축 |  
신뢰성 | 작업자 실수(파일 누락, 순서 오류 등) 발생 가능 | 스크립트 기반 자동 처리로 신뢰도 상승
확장성 | 서버/환경 수 증가 시 수작업 관리 한계 발생 | 환경 수에 관계없이 일관된 배포 가능
모니터링 | 배포 실패 여부 확인 어려움 | 실패 시 롤백, 알림, 상태 체크 가능


<h3>💡 기대 효과</h3>
<ul>
<li><strong>수작업 대비 배포 시간 대폭 감소</strong> (15분 → 3~5분)</li>
<li><strong>GCS 활용</strong>으로 빌드 산출물 버전 관리 및 외부 노출 최소화</li>
<li>다운타임 최소화 (각 프로세스 교체 시 1~2분 이내)</li>
<li><strong>롤백 자동화 기반 확보</strong></li>
<li><strong>CI-CD 구조 분리</strong>로 역할 명확화 및 보안/유지보수 용이성 상승</li>
</ul>
<h1>CD 스크립트</h1>
<h2>GitHub Actions</h2>
<pre><code class="language-yaml">name: CD on Self-Hosted Runner

on:
  workflow_dispatch:  # 또는 push, deploy tag 등

jobs:
  deploy:
    runs-on: self-hosted
    steps:
      - name: Run deploy.sh from local repo
        run: |
          chmod +x ./scripts/deploy.sh
          ./scripts/deploy.sh
</code></pre>
## GCS 기반 자동 배포 스크립트 (Self-Hosted Runner용)
```bash
!/bin/bash

# 📍 경로 설정
GCS_BUCKET_NAME=careerbee-deploy-artifacts
RELEASE_DIR=~/release
BACKEND_DIR=$RELEASE_DIR/backend
FRONTEND_DIR=$RELEASE_DIR/frontend
AI_DIR=$RELEASE_DIR/ai

LOG_DIR=~/logs
mkdir -p $BACKEND_DIR $FRONTEND_DIR $AI_DIR $LOG_DIR

echo GCS에서 최신 빌드 파일 다운로드

echo 백엔드 JAR 다운로드...
gsutil cp gs://$GCS_BUCKET_NAME/backend/app-latest.jar $BACKEND_DIR/app.jar

echo 프론트엔드 정적 파일 다운로드...
gsutil -m cp -r gs://$GCS_BUCKET_NAME/frontend/* $FRONTEND_DIR/

echo AI 서버 압축 파일 다운로드 및 해제...
gsutil cp gs://$GCS_BUCKET_NAME/ai/ai-latest.zip $AI_DIR/
unzip -o $AI_DIR/ai-latest.zip -d $AI_DIR/

echo 백엔드 프로세스 교체
pkill -f 'app.jar' || echo 기존 백엔드 프로세스 없음
nohup java -jar $BACKEND_DIR/app.jar $LOG_DIR/backend.log

echo 프론트엔드 정적 파일 덮어쓰기
sudo cp -r $FRONTEND_DIR/* /var/www/html/

echo AI 서버 재시작
cd $AI_DIR
source venv/bin/activate || python3 -m venv venv source venv/bin/activate
pip install -r requirements.txt
pkill -f 'uvicorn' || echo 기존 AI 프로세스 없음
nohup uvicorn main:app --host 0.0.0.0 --port 8000 $LOG_DIR/ai.log

echo ✅ 배포 완료

```
# ⚠️ 롤백 전략 및 스크립트
## ✅ 왜 롤백 파이프라인이 필요한가?

- GitHub Actions 상에서 **빌드와 배포는 성공했더라도**, 실제 배포된 서비스에서 문제가 발생할 수 있음
  - ex) 로그인 실패, AI 응답 오류, 환경변수 누락 등
- GCS에 Git <strong>커밋 해시 기준으로 버전된 산출물</strong>을 업로드함으로써,
  👉 서비스 장애 발생 시 특정 버전으로 빠르게 복원 가능

> 즉, GitHub Actions에는 성공이라 표기되지만 사용자는 장애를 겪는 경우에도 빠르게 대응 가능하도록 하는 사후 복구 전략


## GCS 버전 관리 전략

항목 | 저장 경로 예시 | 설명
-- | -- | --
Backend | gs://careerbee-deploy-artifacts/backend/app-<commit>.jar | 커밋 기준으로 JAR 버전 보관
Frontend | gs://careerbee-deploy-artifacts/frontend/<commit>/ | 정적 리소스 전체 디렉토리 보관
AI Server | gs://careerbee-deploy-artifacts/ai/ai-<commit>.zip | 압축된 소스 코드 및 venv 포함

## 롤백 파이프라인 흐름도
![CareerBee_RollBack drawio (1)](https://github.com/user-attachments/assets/51af9886-9329-460b-8443-a56b8792988c)


- 서비스 배포 이후 장애 발생 시, 개발자는 GCS에 저장된 이전 커밋 기반의 빌드 산출물을 기준으로 빠르게 롤백을 진행한다

1. Cloud Storage에서는 가장 최근 성공한 커밋 해시 기준으로 버전을 확인

2. Compute Engine에 SSH 접속하여 `./rollback.sh <커밋해시>`를 실행

> Self-Hosted Runner 환경 내 자동화된 GitHub Actions 기반 배포 시스템과 연계되어 있기 때문에, 롤백 이후에도 동일한 배포 플로우를 따라 자동화된 재배포가 가능

## `rollback.sh`
``` bash

# 🔁 롤백 대상 커밋 해시 수동 지정
COMMIT_HASH=$1

if [ -z "$COMMIT_HASH" ]; then
  echo "롤백할 커밋 해시를 인자로 입력하세요"
  echo "예: ./rollback.sh 1a2b3c4d"
  exit 1
fi

GCS_BUCKET_NAME=careerbee-deploy-artifacts
RELEASE_DIR=~/release
BACKEND_DIR=$RELEASE_DIR/backend
FRONTEND_DIR=$RELEASE_DIR/frontend
AI_DIR=$RELEASE_DIR/ai
LOG_DIR=~/logs

mkdir -p $BACKEND_DIR $FRONTEND_DIR $AI_DIR $LOG_DIR

echo "🔄 GCS에서 커밋 $COMMIT_HASH 기준으로 빌드 파일 다운로드"

echo "🔁 백엔드 JAR 다운로드..."
gsutil cp gs://$GCS_BUCKET_NAME/backend/app-${COMMIT_HASH}.jar $BACKEND_DIR/app.jar

echo "🔁 프론트엔드 정적 파일 다운로드..."
gsutil -m cp -r gs://$GCS_BUCKET_NAME/frontend/${COMMIT_HASH}/* $FRONTEND_DIR/

echo "🔁 AI 서버 압축 파일 다운로드 및 해제..."
gsutil cp gs://$GCS_BUCKET_NAME/ai/ai-${COMMIT_HASH}.zip $AI_DIR/
unzip -o $AI_DIR/ai-${COMMIT_HASH}.zip -d $AI_DIR/

echo "🔁 백엔드 재시작"
pkill -f 'app.jar' || echo "기존 백엔드 없음"
nohup java -jar $BACKEND_DIR/app.jar > $LOG_DIR/backend_rollback.log 2>&1 &

echo "🔁 프론트엔드 재배포"
sudo cp -r $FRONTEND_DIR/* /var/www/html/

echo "🔁 AI 서버 재시작"
cd $AI_DIR
source venv/bin/activate || python3 -m venv venv &amp;&amp; source venv/bin/activate
pip install -r requirements.txt
pkill -f 'uvicorn' || echo "기존 AI 없음"
nohup uvicorn main:app --host 0.0.0.0 --port 8000 > $LOG_DIR/ai_rollback.log 2>&1 &

echo "✅ 롤백 완료 - 커밋 $COMMIT_HASH"

```

## 📌 롤백 시나리오 요약
상황 | 대응 전략
-- | --
배포 이후 로그인 오류 등 기능 장애 발생 | `./rollback.sh <문제 없는 커밋 해시>` 실행
배포 직후 사이트 접속 안됨 | GCS에서 이전 버전 다운로드 → 서비스 교체
FastAPI 오류 | AI 서버만 롤백 가능 (다른 서비스는 유지)


<!-- notionvc: 30af3e61-6224-4d04-9d83-93fda06d4eea -->
> 📌 본 페이지는 **2025년 4월 22일**에 마지막으로 업데이트되었습니다.


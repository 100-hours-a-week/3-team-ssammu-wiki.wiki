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
효율성 | 배포할 때마다 수동 명령어 입력 필요 |  
→ 반복적이고 소모적 | 푸시 후 자동으로 배포되어 반복 작업 제거 |  
속도 | 배포 속도 담당자 역량에 의존 |  
→ 병목 발생 가능 | 일관된 속도로 자동 배포 가능 → 릴리즈 주기 단축 |  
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
<h2><code>deploy.sh</code> – GCS 기반 자동 배포 스크립트 (Self-Hosted Runner용)</h2>
<pre><code class="language-yaml">#!/bin/bash

# 📍 경로 설정
GCS_BUCKET_NAME=careerbee-deploy-artifacts
RELEASE_DIR=~/release
BACKEND_DIR=$RELEASE_DIR/backend
FRONTEND_DIR=$RELEASE_DIR/frontend
AI_DIR=$RELEASE_DIR/ai

LOG_DIR=~/logs
mkdir -p $BACKEND_DIR $FRONTEND_DIR $AI_DIR $LOG_DIR

echo &quot;✅ [1] GCS에서 최신 빌드 파일 다운로드&quot;

echo &quot;📦 백엔드 JAR 다운로드...&quot;
gsutil cp gs://$GCS_BUCKET_NAME/backend/app-latest.jar $BACKEND_DIR/app.jar

echo &quot;📦 프론트엔드 정적 파일 다운로드...&quot;
gsutil -m cp -r gs://$GCS_BUCKET_NAME/frontend/* $FRONTEND_DIR/

echo &quot;📦 AI 서버 압축 파일 다운로드 및 해제...&quot;
gsutil cp gs://$GCS_BUCKET_NAME/ai/ai-latest.zip $AI_DIR/
unzip -o $AI_DIR/ai-latest.zip -d $AI_DIR/

echo &quot;🛠️ [2] 백엔드 프로세스 교체&quot;
pkill -f 'app.jar' || echo &quot;기존 백엔드 프로세스 없음&quot;
nohup java -jar $BACKEND_DIR/app.jar &gt; $LOG_DIR/backend.log 2&gt;&amp;1 &amp;

echo &quot;🛠️ [3] 프론트엔드 정적 파일 덮어쓰기&quot;
sudo cp -r $FRONTEND_DIR/* /var/www/html/

echo &quot;🛠️ [4] AI 서버 재시작&quot;
cd $AI_DIR
source venv/bin/activate || python3 -m venv venv &amp;&amp; source venv/bin/activate
pip install -r requirements.txt
pkill -f 'uvicorn' || echo &quot;기존 AI 프로세스 없음&quot;
nohup uvicorn main:app --host 0.0.0.0 --port 8000 &gt; $LOG_DIR/ai.log 2&gt;&amp;1 &amp;

echo &quot;✅ 배포 완료&quot;

</code></pre>
<!-- notionvc: 690aa3fc-e367-43a5-a1f7-514b3bfe5bff -->
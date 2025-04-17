# 🎨 CD 파이프라인 흐름도
![CareerBee_CD_파이프라인 drawio](https://github.com/user-attachments/assets/a64ff9fc-0bfd-4649-8be2-8230ecfaf76e)

## 전체 동작 요약
```
GitHub Push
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





<h3>📌 CD 도입 이유</h3>
<ul>
<li>Big Bang 배포를 수차례 반복하면서, 다음과 같은 한계와 비효율을 체감함:
<ul>
<li>빌드된 파일을 수동 전송(SCP)</li>
<li>배포 시점마다 반복되는 명령어 입력 및 프로세스 관리</li>
<li>담당자에 따라 배포 품질 편차 발생 가능</li>
</ul>
</li>
</ul>
<h3>✅ 단일 인스턴스 기반 CD 구조 설계</h3>
<ul>
<li>GCP Compute Engine은 VM 기반으로, Cloud Deploy(GKE 전용)는 적용 불가</li>
<li>대신 <strong>GitHub Self-Hosted Runner</strong>를 GCE 내부에 설치하여 <strong>외부 SSH 없이도 CI/CD 파이프라인을 실행할 수 있는 구조</strong>를 구성함</li>
</ul>
<h3>🔧 주요 구성 요소</h3>
<ul>
<li><code>github-actions.yml</code>: Push 이벤트 기반으로 셀프 호스트 러너에서 스크립트 실행</li>
<li><code>deploy.sh</code>: 빌드 결과물 전송(SCP) + 기존 프로세스 종료 + 재실행</li>
<li><code>rollback.sh</code>: <code>.jar</code> 파일 롤백을 위한 스냅샷 기반 복구 스크립트</li>
</ul>
<h3>💡 기대 효과</h3>
<ul>
<li>수작업 배포 대비 평균 배포 시간 1/4 수준으로 감소</li>
<li>다운타임 최소화 (각 서비스(FE/BE/AI) 중단 시간 1~2분 이내 유지)</li>
<li>백엔드 롤백 가능성 확보 및 자동화 기반 배포 신뢰도 상승</li>
<li>추후 AWS CodeDeploy, ECS 등으로의 전환을 위한 중간 자동화 학습 단계 확보</li>
</ul>
<!-- notionvc: d435c356-adab-496d-b7bf-3813df64d093 -->

---

> 📌 본 페이지는 2025년 4월 17일에 마지막으로 업데이트되었습니다.
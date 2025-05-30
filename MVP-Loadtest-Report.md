# **✅ 테스트 목적**

- 본 테스트는 **서비스의 최대 동시 사용자 처리 한계**와, **지도 및 상세페이지 요청에 따른 병목 구간**을 파악하기 위함입니다.
- 특히, 급격한 사용자 증가 상황(spike)과 점진적 증가(ramp-up) 시나리오에서의 응답 시간, 오류율, 처리량(RPS)을 분석합니다.

# 🖥️ 테스트 환경 사양

- 테스트 대상: AWS EC2 `t3.large` (2vCPU, 8GB)
- OS: Ubuntu 22.04
- Backend: Spring Boot
- DB: MySQL (RDS)

# 📋 시나리오 - 지도 & 상세페이지 병목 검증

## 🎯 1. **지도 진입 + 마커 이미지 요청 병렬 부하**

- 가상의 "사용자 1명"은 지도 페이지에 접속하여 특정 위치 범위 내 회사들을 불러온다(`/api/v1/companies`)
    
    → 기업 간단정보 조회 요청(`/api/v1/companies/{companyId}/summary`)
    
- 각 요청 완료 시간(레이턴시)과 실패율 기록.

🔹**테스트 조건**:

- 사용자 수: 0 → 30 → 100 → 300 → 500명 단계적 증가
- 시간: 6분
- 시나리오 종류: Ramp-up(점진적 증가) / Spike
<details>
<summary><h3>결과(모건)</h3></summary>

- Ramp-up
![loadtest_rampup(MVP)](https://github.com/user-attachments/assets/0fa58ffa-1bb6-4565-95d2-2d799f5b22c2)

- Spike
![loadtest_spike(MVP)png](https://github.com/user-attachments/assets/cd67b02c-f8c7-4b67-a80c-73474d228212)

항목 | Ramp-up 시나리오 | Spike 시나리오
-- | -- | --
최대 RPS (Requests/sec) | 약 240 RPS | 약 250 RPS
최대 사용자 수 | 500명 | 500명
95th Percentile Latency | 최고 약 900ms | 최고 약 17,000ms (17초)
50th Percentile Latency | 일반적으로 <200ms, 사용자 증가 시점에 일시적 spike 발생 | 약 1000~3000ms, 급격한 증가 존재
실패율 | 없음 (Fail/s = 0 유지) | 없음 (Fail/s = 0 유지)
부하 증폭 반응 | 점진적 응답 시간 상승, 안정적 수렴 | 급격한 부하에서 지연 폭발적으로 증가


</details>

## 🎯 2. **혼합 시나리오: 지도 진입 → 마커 클릭 → 상세페이지 진입 반복**

- 1명의 사용자가 다음을 반복:
    1. 지도 진입 및 회사 목록 불러오기 (`/api/v1/companies`)
    2. 마커 클릭(`/api/v1/comapanies/{companyId}/summary`)
    3. 10초 대기 → 상세페이지 진입(`/api/v1/comapanies/{companyId}`)

🔹**테스트 조건**:

- 사용자 수: 100 → 300 → 500명 단계적 증가
- 시간: 6분
- 시나리오 종류: Ramp-up(점진적 증가) / Spike

<details>
<summary><h3>결과(모건)</h3></summary>

- Ramp-up
![loadtest_rampup(details)](https://github.com/user-attachments/assets/dda2d783-c96a-4689-b88e-8af765940ab0)



- Spike
![loadtest_spike(details)](https://github.com/user-attachments/assets/fdd48e32-9f91-4cf7-8dce-ddab40246a68)


항목 | Ramp-up 시나리오 | Spike 시나리오
-- | -- | --
최대 RPS (Requests/sec) | 약 250 RPS | 약 250 RPS
최대 사용자 수 | 500명 | 500명
95th Percentile Latency | 최고 약 950ms | 최고 약 18,000ms (18초)
50th Percentile Latency | 일반적으로 <200ms, 사용자 증가 시점에 일시적 spike 발생 | 약 1000~3000ms, 급격한 증가 존재
실패율 | 없음 (Fail/s 지표 0 유지) | 없음 (Fail/s 지표 0 유지)
부하 증폭 반응 | 점진적 응답 시간 상승, 안정적 수렴 | 급격한 부하에서 지연 폭발적으로 증가


</details>

## **📌 종합 분석**
![MVP_loadtest_CPU](https://github.com/user-attachments/assets/5fc4f2a7-1506-4db4-92e9-cbf44f376804)


- CPU 사용률은 최대 50%로, 물리적 리소스는 여유 있는 편
- **Ramp-up 시나리오**는 안정적인 성능 유지에 도움이 되었으며, 응답 시간의 급격한 변동 없이 자연스러운 스케일링이 관측됨.
- **Spike 시나리오**에서는 사용자가 갑자기 증가했을 때, 서버의 처리 능력은 버티긴 했으나 **응답 지연이 폭발적으로 증가**.
- 두 테스트 모두 실패율(HTTP 에러)은 **0%로 매우 우수**.

# 🕵🏻 결론

- 전체 테스트 결과 최대 500명의 사용자 요청을 오류 없이 처리할 수 있는 안정성은 확보
- 물리적 리소스는 여유 있는 편이지만, Spike 환경에서는 평균 95th Latency가 **17~18초**까지 급증하므로 향후 리소스 최적화, 캐시 전략 도입 등이 필요

# 📋 시나리오 2 - 서비스 주요 API 엔드포인트 별 최대 부하 시나리오
- 테스트 대상 API 엔드포인트 3가지를 뽑아 테스트 수행
- 🔹**테스트 조건**:
  - 사용자 수: 1200명까지 단계적 증가 
  - 시간: 6분
  - 시나리오 종류: Ramp-up(점진적 증가)

1. 지도 상 랜덤한 지점 기준 반경 500m 이내 기업 목록 조회(`/api/v1/companies?latitude=${latitude}&longitude=${longitude}&radius=500`)
    <details>
    <summary><h3>결과(모건)</h3></summary>
    - CPU 사용률 1200명 기준 최대 82%
  
    ![map_cpu](https://github.com/user-attachments/assets/4444002e-31fe-4591-a3bc-f199c9a31e39)

    - Error Rate, RPS, Response Time
    ![loadtest_companies(1200)](https://github.com/user-attachments/assets/b6884bb7-4249-4f6b-955e-7a43602f21b1)


    항목 | 내용
    -- | --
    성능 한계점 (Threshold) | RPS가 600명부터 250에서 상승하지 않음 → 리소스 병목 발생
    안정적 처리 가능 사용자 수 | 1000명 이하 (RPS 약 250, 응답시간 1000ms 이하)
    SQL 성능 | 안정적 (평균 15~16ms) → 백엔드 쿼리 병목 없음
    </details>

2. 무작위 기업의 간단 정보 조회(`/api/v1/companies/{companyId}/summary`)
    <details>
    <summary><h3>결과(모건)</h3></summary>
    - CPU 사용률 1200명 기준 최대 43%

    ![summary_cpu](https://github.com/user-attachments/assets/9b7b6fea-1bff-4b22-9df2-69e61076d88f)

    - Error Rate, RPS, Response Time
    ![loadtest_summary(1200)](https://github.com/user-attachments/assets/c79d913f-a836-460e-9f75-e8e24ef3bcad)


    항목 | 내용
    -- | --
    성능 한계점 (Threshold) | RPS가 1200명부터 떨어짐 → 리소스 병목 발생
    안정적 처리 가능 사용자 수 | 1000명 이하 (RPS 약 250, 응답시간 1000ms 이하)
    시스템 한계 돌입 시점 | 1000명 초과 → 에러 발생 시작
    SQL 성능 | 안정적 (평균 15~16ms) → 백엔드 쿼리 병목 없음

    </details>

3. 무작위 기업의 상세 정보 조회(`/api/v1/companies/{companyId}`)

    <details>
    <summary><h3>결과(모건)</h3></summary>
    - CPU 사용률 최고 90%
    <img width="1576" alt="details_cpu" src="https://github.com/user-attachments/assets/685b5264-66d5-4129-a6e3-85cc9386b72b" />

    - Error Rate, RPS, Response Time
    ![loadtest_details(1200)](https://github.com/user-attachments/assets/b9d9747f-c287-4024-9fd9-6acf0a7adbd5)


    항목 | 내용
    -- | --
    성능 한계점 (Threshold) | RPS가 400명부터 떨어짐 → 리소스 병목 발생
    안정적 처리 가능 사용자 수 | 400명 이하 (RPS 약 180, 응답시간 1000ms 이하)
    시스템 한계 돌입 시점 | 400명 초과 → 에러 발생 시작
    SQL 성능 | 안정적 (평균 15~16ms) → 백엔드 쿼리 병목 없음

    </details>

## 🕵🏻 결론

- 각 엔드포인트 테스트 결과 상세 정보 조회 기능(`/api/v1/companies/{companyId}`)의 성능 한계점이 나머지보다 2배 정도 낮게 나옴
- **DB 병목이 없었음**에도 이러한 현상이 나타난 것으로 보아, CPU 사용량 또는 **애플리케이션 로직의 문제**로 추정(동기 I/O 블로킹, GC, 응답 JSON의 크기 등)

> 📌 본 페이지는 **2025년 5월 30일**에 마지막으로 업데이트되었습니다.
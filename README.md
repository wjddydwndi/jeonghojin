# 정호진 (Jung Hojin)

> Backend Engineer | Remittance / FinTech | Java · Spring Boot · MariaDB(Galera) · Redis

---

## 👤 Profile
- **Year of Birth**: 1992
- **Gender**: 남성
- **Contact**: wjddydwndi@gmail.com

---

## 🎓 Education
- **한국방송통신대학교** | 컴퓨터과학 학사 (2022 – 2025)
- **김포대학교** | 호텔조리과 전문학사 (2008 – 2011)

---

## ⭐ Core Competencies
- 해외 송금 서비스 개발·운영 경험 기반으로 **송금 트랜잭잭션 처리 로직 개선**, **대외기관 연동**, **변경사항 반영**
- **AML/FDS 룰 기반 필터링**, **한국은행 ORIS 통합한도 연동** 등 규제/정책 변화 대응 기능 구현  
  - 정책 변경 시 룰/상태 기준 보완으로 안정적 반영
- 장애 발생 시 **원인 분석 → 재처리 기준 수립 → 예외/상태 관리 보완**까지 대응 체계를 정리하고, **재발 방지 중심 개선** 수행

---

## 💼 Experience

### SBI Cosmoney | 연구개발 주임연구원 (2021.02 – 현재)
**회사/서비스**: 해외 송금 서비스

#### 해외송금 트랜잭션 처리 개선·운영 및 대외 연동·정책 반영
- 해외송금 트랜잭션 처리 로직 개선 및 예외 케이스 처리 보완
- 송금 **상태 전이 기반** 처리 안정화 및 실패 건 후속 처리·재처리 흐름 운영
- 금융결제원 오픈뱅킹·해외 중계기관(Inficare) 연동 변경사항 반영, 국가/파트너 확장 대응
- 신규 송금 정책(규제/운영 정책) 반영에 따른 처리 로직 및 상태 관리 기준 보완
- 장애 원인 분석 및 재처리 수행, 장애 대응 절차 매뉴얼 정리·공유

#### AML/FDS 룰 기반 송금 필터링 개발
- AML/FDS 정책 대응을 위한 송금 트랜잭션 **룰 기반 필터링** 로직 구현
- DB 테이블 기반 룰 설정 관리 구조 운영(정책 변경 시 코드 수정 최소화)

#### 한국은행 ORIS 통합한도 시스템 연동
- 한국은행 통합한도 정책 도입에 따른 **ORIS 사전 보고 연계** 로직 구현 및 운영
- 외부 연동 장애 시 미보고 건 상태값 관리 및 추후 재보고 가능 흐름 적용·개선

#### 월렛 기반 국내송금 서비스 신규 개발 (출시 준비)
- 선불전자지급수단 라이선스 기반 월렛(충전·잔액·차감) 기능 도입, 국내송금 서비스 신규 개발
- 거래 내역 누적 기반 잔액 산정 구조에서 충전·차감 및 송금 처리 흐름 구성
- 거래별 고유 식별값 기반 DB 제약 + 애플리케이션 검증 병행으로 중복 거래 방지

#### 해외송금 운영 어드민 개발
- 운영 지원을 위한 관리자 어드민 및 정산·통계 조회 기능 개발
- 원본 트랜잭션 직접 조회 대신 조회 전용 집계 테이블 + 배치 집계로 대량 데이터 환경 성능 저하 최소화

---

### 주식회사 구루멘토링 | 웹 개발자/연구원 (2019.07 – 2021.01)
- 육군 부대 출입통제 시스템 개발 프로젝트 참여(현장 요구 반영, 차량 출입 관리 기능 및 장비 연동 로직 구현)
- 고전번역원 산하 웹사이트 유지보수 및 사용자 기능 개선
- 공공기관 웹사이트 고도화 및 커스터마이징 개발 수행
- 정부 보안 가이드라인 기반 소스코드 보안 점검 및 시큐어코딩 적용

---

## 🧾 Certifications
- 정보처리기사 | 한국산업인력공단 (2023.12)
- SQL개발자(SQLD) | 한국데이터베이스진흥센터 (2023.10)
- 네트워크관리사 2급 (2020.05)

---

## 🛠 Skills
- **Backend**: Java, Spring Boot, JPA, MyBatis
- **DB**: MySQL, MariaDB (Galera Cluster)
- **Cache/Infra**: Redis
- **Web**: JavaScript, jQuery
- **API**: REST API

---

## 🔗 References
> 아래 링크는 예시입니다. URL을 실제 문서/위키/포스트 주소로 교체해 사용하세요.

| Category | Link Name | URL |
|---|---|---|
| Incident | [Incident Response & Performance Improvements](https://YOUR-LINK-HERE) | https://YOUR-LINK-HERE |
| Incident | [Incident 1 - Batch Continuity](https://YOUR-LINK-HERE) | https://YOUR-LINK-HERE |
| Incident | [Incident 2 - Galera Deadlock & Stale Connection](https://YOUR-LINK-HERE) | https://YOUR-LINK-HERE |
| Incident | [Incident 3 - Transactional Fix (Read Timeout)](https://YOUR-LINK-HERE) | https://YOUR-LINK-HERE |
| Improvement | [Improvement 1 - Push Scheduling Bottleneck](https://YOUR-LINK-HERE) | https://YOUR-LINK-HERE |
| Improvement | [Improvement 2 - Marketing Stats Table & Event Sync](https://YOUR-LINK-HERE) | https://YOUR-LINK-HERE |

---

## [🧩 Incident Response & Performance Improvements](https://YOUR-LINK-HERE)
> 운영 환경에서 발생한 장애를 **원인 분석 → 영향 범위 차단 → 재처리 기준 수립 → 구조 개선**까지 연결해 재발을 줄이는 방식으로 대응했습니다.

### Incident 1) 송금 상태확정·알림 결합 구조로 발생한 배치 연속성 장애
- **Problem**
  - 송금 상태 확정(DB 업데이트)과 앱푸시 발송이 단일 루프에서 직렬 결합되어, **푸시 1건 예외가 배치 전체 중단**으로 전파
- **Impact**
  - 파트너 완료 건이 내부에 ‘진행 중’으로 잔류 → **상태 불일치 및 CS 리스크 증가**
- **Action**
  - 처리 단계를 **[상태 반영] / [푸시 발송]**으로 분리(Separation of Concerns)
  - **건별 예외 격리**로 장애 영향 국소화
  - **발송 상태 DB 관리** 적용
- **Result**
  - 배치 연속성 확보, 단일 실패가 전체 중단으로 확산되는 구조 제거

### Incident 2) 송금·인증 트랜잭션 락 경합으로 인한 Galera Deadlock/Lock Wait 및 Stale Connection 연쇄 장애
- **Problem**
  - Galera Cluster에서 고경합 UPSERT 구간의 Deadlock/Lock Wait 누적으로 **DB 세션 대기 증가·처리량 급감**
  - 전사 API 지연/불가로 확산
- **Impact**
  - DB 강제 재기동 후에도 WAS Connection Pool에 **Stale Connection** 잔존 → 타임아웃 지속(2차 장애)로 복구 지연
- **Action**
  - UPSERT 로직 분해: **존재 확인 후 INSERT/UPDATE 분기**, 중복키 예외 흡수로 경합 완화
  - 재기동 절차 정립: **DB / WAS / 외부 모듈** 관점에서 복구 순서 및 체크 포인트 표준화
- **Result**
  - 락 경합 완화 및 자동 회복력 강화(재기동 후 잔존 커넥션으로 인한 2차 장애 예방)

### Incident 3) 대외 연동 트랜잭션 미적용으로 인한 DB 커넥션 병목 및 Read Timeout 장애
- **Problem**
  - A 모듈 → B 모듈 환불 요청에서 간헐적 Read Timeout 발생
  - 은행 처리는 완료되었으나 A 모듈 미수신으로 **환불 데이터 불일치**
- **Root Cause**
  - B 모듈 환불 로직의 `@Transactional` 누락으로 DB 접근 단계마다 커넥션을 반납·재획득 → 커넥션 풀 점유 및 대기 증가
- **Action**
  - 환불 로직에 **명시적 트랜잭션 적용**(단일 커넥션 공유)
  - 유사 로직(송금/입금예정 등록 등) 추적 후 동일 패턴 전수 점검·조치
- **Result**
  - 병목 제거 및 처리 속도 정상화, 모듈 간 타임아웃/불일치 재발 위험 축소

---

## [🚀 Performance Improvement](https://YOUR-LINK-HERE)

### Improvement 1) 스냅샷 기반 앱푸시 예약·발송 지연 및 병목 개선
- **Problem**
  - 대량 발송 구간에서 직렬 배치 처리(조회→FCM→업데이트→대기)로 발송 지연 누적
  - 타겟 데이터 적재 지연까지 겹치며 **정시 발송 실패 / 주기 지연**
- **Bottleneck**
  - 단일 스레드 동기 처리 + 강제 대기 + 타겟팅 대량 INSERT 결합
  - 네트워크 응답 대기 및 DB 커넥션/쿼리 병목으로 처리량 한계 지속
- **Action**
  - 전용 스레드풀 기반 **비동기 병렬 발송** 적용
  - 통계 테이블 기반 타겟팅 / 쿼리 최적화로 적재 지연 완화
  - 예약 최소 여유시간 기준 설정 및 UI 검증 적용(정시성·누락 방지)
- **Result**
  - 발송 처리시간 단축, 정시성 확보, 발송 누락 방지

### Improvement 2) 마케팅 통계 테이블 분리 및 이벤트 기반 실시간 동기화 적용
- **Problem**
  - 누적 송금 트랜잭션 직접 조회하는 마케팅/통계 쿼리로 **대량 조회 부하·타임아웃 위험**
  - 핵심 송금 처리 성능에 영향을 줄 수 있는 구조적 리스크 상존
- **Constraint**
  - 원본 테이블 의존으로 전체 데이터 기반 마케팅 기능(송금 패턴 분석, 실시간 환율 타겟팅 등) 구현이 부하 제약으로 제한
- **Action**
  - 조회 전용 마케팅 통계 테이블 분리
  - 송금 완료 시점 유저 단위 **이벤트성 즉시 업데이트(실시간 동기화)** 적용
  - 기존 고객 데이터는 배치로 점진 이관

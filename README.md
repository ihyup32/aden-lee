# Aden Lee · Backend Developer

> 대용량 트래픽 플랫폼을 설계·운영하고, 장애의 원인을 끝까지 추적하는 20년 차 개발자

- **경력** 2006.09 ~ 현재 (약 20년)
- **주력 분야** 대용량 검색 · 메시징 플랫폼 백엔드, AWS 기반 서비스 운영, PL
- **대표 성과**
  - 삼성 Wallet 실시간 색인 로직 개선으로 **개인카드 생성 실패율 99% 절감**
  - 12억 대 이상을 대상으로 하는 삼성전자 Push Message Service **6년간 PL**로 프로젝트 종료까지 리딩
  - 중국 데이터 규제 대응을 위한 **글로벌 / 중국 AWS 인프라 분리**

## Tech Stack

| 분야 | 기술 |
| --- | --- |
| Language | Java, Python, C, C++, C# |
| Backend | Spring Boot, Spring Batch, REST API |
| Data / Search | Elasticsearch, MySQL, Redshift, Redis (Cache, Pub/Sub), MongoDB, Oracle |
| Messaging | Kafka, MSK Connector, MQTT, FCM |
| Cloud | AWS (S3, MSK, CloudWatch, Lambda, WAF, CodeDeploy, EC2) |
| DevOps | GitHub Actions, GitLab Runner, Jenkins, CircleCI, Docker |
| Monitoring | Kibana, Grafana, Scouter |
| Test / Quality | JUnit, Cypress, SoapUI, 정적분석 도구 |
| Mobile / Front | Android, Ionic, React |
| Collaboration / AI | Jira, Cline AI |

## Career Summary

| 기간 | 프로젝트 | 역할 |
| --- | --- | --- |
| 2024.05 ~ 현재 | 삼성전자 Wallet 개발·운영 | Search 파트 PL / 백엔드 |
| 2018.01 ~ 2024.01 | 삼성전자 Push Message Service(SMP) 개발·운영 | PL / 백엔드 |
| 2018.01 ~ 2019.01 | 삼천리 공유자전거(Cookie Bike) | API / 하이브리드 앱 (병행) |
| 2015.04 ~ 2018.01 | 무버(Mover) 서비스 | 기획 / Android / API |
| 2006.09 ~ 2015.03 | 휴대폰 SW, IoT, 공공·재난 서비스 등 | Android / 서버 개발 |

---

## 삼성전자 Wallet 개발·운영

`2024.05 ~ 현재` · Search 파트 PL / 백엔드 개발

결제, 신분증, 디지털키, 항공권, 기차표, 혜택, 프로모션 등을 관리하는 삼성 Wallet 통합 플랫폼 중 **비결제 영역의 검색(Search) 서비스**를 담당합니다.

**Tech** Java · Spring Boot · Spring Batch · MySQL · Redshift · Redis · Elasticsearch · Kafka · MSK Connector · AWS S3 · Docker · GitHub Actions · Jenkins · Kibana · Grafana · Scouter · Jira · Cline AI

### 주요 역할

- **PL** : 2주 스프린트 개발 요건 정리 및 유관부서 협의, Search 주간회의 리딩
- **Search API** : 신규 요건 API 개발·유지보수, API 스펙 관리 및 단말·유관부서 가이드
- 대용량 데이터·트래픽에 따른 서버 부하 및 장애 대응을 위한 상시 리팩토링
- 혜택 · Trip 신규 프로젝트 개발 참여, 외부 파트너 연동 개발
- **Search Consumer / Batch** : 신규 요건 색인 개발, AI를 활용한 부하 로직 분석·개선
- **VOC** : 프로모션 및 개인카드 노출 문의, Elasticsearch 색인 확인
- **운영** : 긴급 장애 대응, 타 파트 이슈로 인한 Hotfix 모니터링 및 조치
- **품질** : 정적분석 도구 기반 코드 품질 관리, Cline AI 활용 코드리뷰·리팩토링·부하테스트

### 성과 및 개선

- 실시간 색인 로직 개선으로 **개인카드 생성 실패율 99% 절감**
- **지연 색인 도입** : 실시간성이 불필요한 데이터를 분리 색인하여 ES 부하 감소
- Tips / Finder 키워드 랭킹의 실시간 색인을 `Log → S3 → Batch → Redshift` 집계 방식으로 전환하여 ES 부하 요소 제거
- DB 설계 구조 개선으로 Consumer 중복 메시지 유입 및 반복 색인 제거, **Kafka Lag 해소**
- 응답 지연 API 검출 및 로직 개선
- 프로모션 관련 불필요 색인 분석·제거로 ES 효율화
- 파트너 목록 **자모 · 초성 검색** 도입
- API Response 로그 구조 고도화로 Kibana 검색 효율 향상 및 로그 용량 최적화

### 장애 대응 사례

- 타 파트 개발 이슈로 색인 문서 용량이 비정상 증가하여 발생한 **서비스 전면 장애** → 원인 분석 및 개선안 제안
- 사용자 급증에 따른 장애 발생 시 즉시 스케일 아웃 / 업으로 장애 시간 최소화
- 글로벌 스포츠 이벤트 기간 특별 프로모션 비노출 이슈 원인 분석 및 대응
- 제휴 프로모션 운영 환경 베타 테스트 중 타겟 유저 파일 색인 누락 이슈 원인 분석 및 해결

---

## 삼성전자 Push Message Service (SMP) 개발·운영

`2018.01 ~ 2024.01 (6년)` · PL / 백엔드 개발

앱 정보를 기반으로 마케터가 글로벌 사용자에게 보내는 마케팅 푸시와 앱 관리자용 메시징 서비스를 통합한 **대용량 메시징 플랫폼** (2023년 기준 타겟 대상 **12억 대 이상**)

**Tech** Java · Spring Boot · Spring Batch · MySQL · Redshift · Redis (Pub/Sub, Cache) · React · AWS (S3, CloudWatch, Lambda, WAF) · GitHub Actions · GitLab · CircleCI · JUnit · Cypress · Docker · Jira

### 주요 역할

- **PL** : 월 스프린트 기획서·스토리보드 분석 및 설계, Jira 태스크 등록·배분
- REST API 개발, MR 기반 크로스 리뷰, 테스트 케이스 작성 및 JUnit 개발
- 고객사 VOC 대응 및 비정기 Hotfix 배포
- Redshift 데이터 작업으로 Dev 테스트용 단말 타게팅 지원
- 고객사 커뮤니케이션 및 요청 사항 모니터링
- 프론트엔드 업무 과부하 시 React 개발 지원

### 성과 및 개선

- 중국 데이터 국외 저장 금지 정책에 따라 **글로벌 / 중국 AWS 인프라(포털, DB, API) 분리**
- Redis Pub/Sub 기반 모듈 간 캐시 동기화, 자주 쓰는 쿼리 캐싱으로 Redshift 부하 감소
- FCM Legacy 지원 종료 대응 : **FCM v1 / Legacy 병행** 사용 가능하도록 마이그레이션
- Local Container 기반 API로 프론트엔드 E2E 테스트의 DB 의존성 제거
- MySQL JSON 함수 활용 쿼리로 JSON 컬럼 조회 성능 개선
- **CI/CD 전환** : Jenkins → GitLab Runner + CodeDeploy + S3 → GitHub Actions (PR마다 전체 API JUnit 자동 실행)
- 프론트엔드 리뉴얼에 따른 API 리팩토링, Hotfix 프로세스 효율화
- 공격 로그 탐지 시 WAF에 자동 등록하는 `CloudWatch → Lambda(Python) → WAF` 구성 PoC

### 장애 대응 사례

- 인증되지 않은 애플리케이션 수백 건 생성 → 공격으로 판단, 관리자 발급 인증키 기반 가입으로 변경하고 미승인 앱 존재 시 추가 가입 차단
- 인증 없이 열려 있던 업로드 API(사진, FCM 키)의 보안 취약점 발견 → 인증 후 업로드 방식 제안
- UTF-8 BOM 파일 업로드 후 쿼리 오류 → 첫 줄 `﻿` 문자 제거 처리로 해결
- 중국 내 FCM 미지원 이슈 → 테스트 단말 타겟 모수를 중국 / 글로벌로 분리

---

## 삼천리 공유자전거 (Cookie Bike) 개발·운영

`2018.01 ~ 2019.01` · Push Message Service 프로젝트와 병행

- 인천 지역 공유자전거 플랫폼의 REST API 및 하이브리드 앱 개발
- **Tech** Java · Spring Boot · MySQL · Ionic · Android · iOS

## 무버 (Mover) 서비스 개발

`2015.04 ~ 2018.01`

- 사용자 기반 배송대행 · 구매대행 · 요청 수행 플랫폼
- 서비스 기획, Android 앱 개발, API 개발, 해외결제 모듈(PayPal, Braintree, NicePay) PoC
- **Tech** Java · Spring Boot · MySQL · Android · AWS

---

## 이전 경력 요약 (2006.09 ~ 2015.03)

| 기간 | 프로젝트 | 내용 |
| --- | --- | --- |
| 2014.12 ~ 2015.03 | 삼성 스마트TV IMS 운영 | REST API 개발, SoapUI 테스트 스크립트 개발 (C#, Oracle, MariaDB) |
| 2014.04 ~ 2014.09 | Doormera IoT 도어벨 | MQTT 기반 Push 서버, API 서버, 관리자 웹 구축 (AWS EC2/S3, Java, Spring, MySQL, Android) |
| 2013.11 ~ 2014.02 | MapGallery 앱 | 위치 기반 사진 관리 Android 앱 개발 및 기획 |
| 2012.06 ~ 2012.11 | 서울지방조달청 모바일 국가재난안전센터 시범구축 | Android 앱 개발 |
| 2011.08 ~ 2012.05 | 중소기업청 연구과제 위치기반 재난경보 서비스 | Android 앱 · REST API 개발 (MongoDB), 소방방재청 정부과제 제안에 기여 |
| 2011.08 ~ 2012.02 | 동탄보건소 만성질환시스템 유지보수 | 요구사항 반영 및 유지보수 (Nexaweb, Java, Oracle) |
| 2006.09 ~ 2011.08 | LG · 삼성 휴대폰 소프트웨어 개발 | 피처폰 내부 SW, LG Android SW (C, C++, Java) |

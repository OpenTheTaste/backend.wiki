<div align="center">
  <img width="854" height="480" alt="메인" src="https://github.com/user-attachments/assets/9ebf6899-4d90-4158-aef9-a37ee5234140" />
</div>

<br>

## 🎯 프로젝트 개요

- 동영상 트랜스코딩 및 OTT 서비스
- 프로젝트명: O+T (Open The Taste)
- 개발 기간: 2026.02.04(수) ~ 2026.03.20(금)

<br>

## 👨‍⚕️ 서비스 기획 배경
현대 OTT 사용자는 방대한 콘텐츠 속에서 무엇을 볼지 결정하는 데 피로감을 느낍니다. 
<br>
O+T는 매력적인 숏폼(Short-form) 콘텐츠를 선행 제공하고, 사용자의 흥미가 유발된 순간 본편(Long-form)으로의 즉각적인 전환(CTA)을 지원하여 끊김 없는 시청 경험을 제공합니다.       

<br>

## 🛠 기술 스택
   * **Backend:** Java 21, Spring Boot 3.x, QueryDSL, FastAPI (Python)
   * **Database:** MySQL 8.0 (RDS)
   * **Media:** FFmpeg, HLS (Adaptive Bitrate Streaming)
   * **Infra:** AWS (EC2, S3, Lambda, ALB, ECS, ASG, NAT, CloudFront(CDN), Route53), RabbitMQ
   * **Observability:** Prometheus, Grafana, Loki

<br>

## 🍒 O+T 위키

### 1. 🎥 영상 처리
* [🎥 트랜스코딩 구조](🎥-트랜스코딩-구조)
* [🎥 트랜스코딩 프로세스](🎥-트랜스코딩-프로세스)
* [🎥 트랜스코딩 상태 관리](🎥-트랜스코딩-상태-관리)
* [🎥 트랜스코딩 예외 처리](🎥-트랜스코딩-예외-처리)
* [🎥 영상 업로드](🎥-영상-업로드)

### 2. 💾 데이터베이스
* [💾 데이터베이스 모델](💾-데이터베이스-모델)

### 3. ☁️ 인프라 및 아키텍처
* [☁️ 인프라 구조](☁️-인프라-구조)
* [☁️ CDN 구성](☁️-CDN-구성)
* [☁️ 트랜스코딩 서버 구성](☁️-트랜스코딩-서버-구성)
* [☁️ S3 관리 전략](☁️-S3-관리-전략)
* [📂 멀티모듈 & 소프트웨어 아키텍처](📂-멀티모듈-&-소프트웨어-아키텍처)

### 4. 💡 기술 도입 및 상세
* [🐇 RabbitMQ 사용 이유](🐇-RabbitMQ-사용-이유)
* [🤷-소셜-로그인-&-JWT-도입-이유](🤷-소셜-로그인-&-JWT-도입-이유)
* [🚨 아웃박스 스케줄러 다중 서버 중복 실행 방지](🚨-아웃박스-스케줄러-다중-서버-중복-실행-방지)
* [🛸 사용자 커스텀 추천 (feat. 레이더 차트)](🛸-사용자-커스텀-추천-(feat.-레이더-차트))



### 5. 🧪 성능 테스트
* [🧪 k6 부하 테스트 — 플레이리스트 API](https://github.com/OpenTheTaste/backend/wiki/🧪-k6-부하-테스트)


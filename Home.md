Welcome to the backend wiki!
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

## 📚 위키 목차

### 1. 🎥 영상 트랜스코딩
* [🎥 트랜스코딩 구조](🎥-트랜스코딩-구조)
* [🎥 트랜스코딩 프로세스](🎥-트랜스코딩-프로세스)
* [🎥 트랜스코딩 상태 관리](🎥-트랜스코딩-상태-관리)
* [🎥 트랜스코딩 예외 처리](🎥-트랜스코딩-예외-처리)


### 2. 💾 데이터베이스
* [데이터베이스 ERD 및 모델링](Database-ERD)

### 3. 🌐 API 명세서Welcome to the backend wiki!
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

## 📚 위키 목차

### 1. 🎥 영상 트랜스코딩
* [🎥 트랜스코딩 구조](🎥-트랜스코딩-구조)
* [🎥 트랜스코딩 프로세스](🎥-트랜스코딩-프로세스)
* [🎥 트랜스코딩 상태 관리](🎥-트랜스코딩-상태-관리)
* [🎥 트랜스코딩 예외 처리](🎥-트랜스코딩-예외-처리)


### 2. 💾 데이터베이스
* [데이터베이스 ERD 및 모델링](Database-ERD)
 

### 4. 💻 기술 도입
* [🐇 RabbitMQ 사용 이유](🐇-RabbitMQ-사용-이유)
* [📂 멀티모듈 & 아키텍처](📂-멀티모듈-&-아키텍처)
* [🤷 소셜 로그인 & JWT 도입 이유](🤷-소셜-로그인-&-JWT-도입-이유)
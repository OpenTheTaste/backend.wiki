### 1. 구조

  - Client → Route53 → CloudFront
  - CloudFront → S3(Origin)
  - 백엔드(API) → 인증/권한 확인 후 Signed Cookie 발급
  - 사용자는 쿠키 기반으로 HLS(m3u8/ts) 요청

  ### 2. Signed Cookie 선택 이유

  - Signed URL 대비 다수 세그먼트(HLS) 요청 처리에 유리
  - 재생 중 매 요청마다 URL 재서명 부담 감소
  - 정책(만료/경로/IP 조건) 기반 통제가 쉬움

  ### 3. 보안 정책

  - S3 Public Access Block 활성화
  - CloudFront OAC/OAI로 오리진 접근 제한
  - 쿠키 TTL 최소화(짧은 만료)
  - HTTPS 강제
  - 키 로테이션 및 비밀값 안전 저장(SSM/Secrets Manager)

  ### 4. 운영 포인트

  - 캐시 정책: 정적 파일은 길게, m3u8은 짧게
  - 무효화(Invalidation): 배포 시 필요한 경로만 선택적 반영
  - 모니터링: CloudFront 요청량/에러율(4xx/5xx)/캐시 적중률 추적

  ### 5. 기대 성능/비용 효과

  - 캐시 적중률 상승 시 오리진 요청 감소
  - 사용자 지역 분산 환경에서 평균 응답시간 단축
  - 동일 트래픽 대비 인프라 부담 완화 및 운영 안정성 향상
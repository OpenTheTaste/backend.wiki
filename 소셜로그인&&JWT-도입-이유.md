# 카카오 소셜 로그인 & JWT 인증 구현

## 개요

O+T는 **카카오 OAuth2 로그인 + JWT 기반 인증**을 사용합니다.  
이 문서는 인증 방식을 선택한 이유와 전체 플로우, 실제 구현 구조를 기록합니다.

---

## 1. 인증 방식 선택 이유

### 1.1 소셜 로그인 (카카오)

자체 회원가입/로그인 폼을 구현하지 않고 카카오 OAuth2를 사용합니다.

- 별도의 비밀번호 관리 불필요
- 카카오 계정의 닉네임, 이메일을 그대로 수집 가능 (비즈앱 전환 필요)
- 현재 서비스는 카카오 Id, 닉네임, 이메일만 필요하기 때문에 **추가 회원가입 절차 없음**

### 1.2 세션 vs JWT

| 항목 | 세션 | JWT (선택) |
|------|------|-----------|
| 서버 상태 | Stateful (서버가 세션 저장) | **Stateless** (서버가 저장 안 함) |
| 확장성 | 서버 증설 시 세션 공유 문제 | **수평 확장에 유리** |
| 보안 | 서버 관리라 안전 | 클라이언트 관리 → 토큰 보안 처리 필요 |
| 적합성 | 소규모 단일 서버 | **3개 서버 분리 구조에 적합** |

3개 서버(api-user, api-admin, transcoder)가 같은 JWT 시크릿을 공유하는 구조이기 때문에 세션 공유 없이 각 서버에서 독립적으로 토큰을 검증할 수 있습니다.

### 1.3 토큰 전달 방식: 쿠키

리다이렉션 기반의 OAuth2 플로우 특성상 응답 Body에 토큰을 담을 수 없습니다.  
로그인 성공 후 `302 Redirect`로 프론트로 이동하기 때문에 **쿠키로 토큰을 전달**합니다.

```
# 카카오 로그인은 리다이렉션 기반 → Body 없음 → 쿠키 사용
쿠키에 담을 수 없는 방식: 메모리 저장 (새로고침 시 소멸), localStorage (XSS 취약)
```

| 쿠키 옵션 | 설정값 | 이유 |
|-----------|--------|------|
| `HttpOnly` | true | JS에서 쿠키 접근 불가 → XSS 방어 |
| `Secure` | true (배포) | HTTPS 환경에서만 전송 |
| `SameSite` | Strict | CSRF 방어 |

---

## 2. 카카오 로그인 전체 플로우

```
사용자                   백엔드 (api-user)              카카오 인증 서버
  │                           │                              │
  │── GET /oauth2/authorization/kakao ──▶│                  │
  │                           │                              │
  │                     스프링 시큐리티가                      │
  │                     인가 요청 URL 구성                     │
  │◀──── 302 Redirect ────────│                              │
  │                                                          │
  │─────────── https://kauth.kakao.com/oauth/authorize ─────▶│
  │                                                          │
  │◀───── 카카오 로그인 페이지 응답 ──────────────────────────│
  │                                                          │
  │──────── 사용자 로그인 + 동의 (닉네임, 이메일) ──────────────▶│
  │                                                          │
  │◀── 302 Redirect + 인가코드 ──────────────────────────────│
  │    (GET /login/oauth2/code/kakao?code=xxxxx)             │
  │                                                          │
  │──── GET /login/oauth2/code/kakao?code=xxxxx ───▶│        │
  │                           │                              │
  │              OAuth2LoginAuthenticationFilter가           │
  │              인가코드 → Access Token 자동 교환 ────────────▶│
  │                           │                              │
  │                           │◀────── 카카오 Access Token ──│
  │                           │                              │
  │                    user-info-uri로 사용자 정보 조회 ────────▶│
  │                           │◀──── 유저 정보(id, 닉네임, 이메일)│
  │                           │                              │
  │              CustomOAuth2UserService.loadUser()          │
  │              → DB 조회 / 신규 회원이면 INSERT             │
  │              → OAuth2User에 memberId, isNewMember 적재   │
  │                           │
  │              OAuth2SuccessHandler.onAuthenticationSuccess()
  │              → Access Token (30분) 생성                  │
  │              → Refresh Token (14일) 생성                 │
  │              → Refresh Token DB 저장                     │
  │              → CloudFront Signed Cookie 발급             │
  │              → 쿠키에 토큰 적재 후 프론트로 Redirect        │
  │                           │
  │◀── 302 Redirect + Set-Cookie (accessToken, refreshToken) │
```

---

## 3. 주요 클래스 구조

```
apps/api-user/
└── auth/
    ├── controller/
    │   └── AuthController.java          # /auth/reissue, /auth/logout
    ├── service/
    │   ├── AuthService.java             # 토큰 재발급, 로그아웃
    │   └── KakaoAuthService.java        # 카카오 회원 조회/생성, 회원 탈퇴
    ├── oauth2/
    │   ├── CustomOAuth2UserService.java  # 카카오 응답 파싱 + DB 저장
    │   ├── userinfo/
    │   │   └── KakaoUserInfo.java        # 카카오 attributes 파싱
    │   └── handler/
    │       ├── OAuth2SuccessHandler.java # JWT 발급 + 쿠키 세팅 + 리다이렉트
    │       └── OAuth2FailureHandler.java # 로그인 실패 처리
    └── cdn/
        └── CloudFrontSignedCookieService.java  # CloudFront 서명 쿠키 발급

modules/common-security/
└── jwt/
    └── JwtTokenProvider.java            # Access/Refresh JWT 생성 & 검증
```

---

## 4. 핵심 구현 상세

### 4.1 CustomOAuth2UserService

카카오에서 받은 사용자 정보를 파싱하고, DB에 회원을 저장하는 역할입니다.  
`DefaultOAuth2UserService.loadUser()`를 확장하여 구현합니다.

```java
@Override
public OAuth2User loadUser(OAuth2UserRequest userRequest) {
    // 1. 카카오 user-info-uri 호출하여 attributes 채운 OAuth2User 생성
    OAuth2User oAuth2User = super.loadUser(userRequest);

    // 2. 카카오 응답 파싱
    KakaoUserInfo kakaoUserInfo = new KakaoUserInfo(oAuth2User.getAttributes());

    // 3. DB 조회 → 없으면 INSERT (신규 회원)
    Member member = kakaoAuthService.findOrCreateMember(kakaoUserInfo);

    // 4. 신규 회원 여부 판별
    boolean isNewMember = kakaoAuthService.isNewMember(member);

    // 5. 스프링 시큐리티에 넘길 객체에 memberId, isNewMember만 추가
    //    payload에 민감 정보 적재 금지
    Map<String, Object> attributes = new HashMap<>(oAuth2User.getAttributes());
    attributes.put("memberId", member.getId());
    attributes.put("isNewMember", isNewMember);

    return new DefaultOAuth2User(
            List.of(new SimpleGrantedAuthority(member.getRole().getKey())),
            attributes,
            "id"
    );
}
```

### 4.2 OAuth2SuccessHandler

로그인 성공 시 스프링 시큐리티가 자동으로 호출하는 핸들러입니다.

```java
@Override
public void onAuthenticationSuccess(..., Authentication authentication) throws IOException {
    OAuth2User principal = (OAuth2User) authentication.getPrincipal();

    Long memberId = ((Number) principal.getAttribute("memberId")).longValue();
    List<String> authorities = principal.getAuthorities().stream()
            .map(GrantedAuthority::getAuthority)
            .toList();

    // 1. JWT 발급
    String accessToken  = jwtTokenProvider.createAccessToken(memberId, authorities);
    String refreshToken = jwtTokenProvider.createRefreshToken(memberId, authorities);

    // 2. Refresh Token DB 저장
    kakaoAuthService.saveRefreshToken(memberId, refreshToken);

    // 3. 토큰 쿠키에 적재 (HttpOnly)
    cookieUtil.addCookie(response, "accessToken",  accessToken,  accessTokenExpiry / 1000);
    cookieUtil.addCookie(response, "refreshToken", refreshToken, refreshTokenExpiry / 1000);

    // 4. CloudFront Signed Cookie 발급 (영상 스트리밍 접근 권한)
    cloudFrontSignedCookieService.addSignedCookies(response);

    // 5. 프론트엔드로 리다이렉트
    getRedirectStrategy().sendRedirect(request, response, frontedUrl);
}
```

### 4.3 JwtTokenProvider

Access Token과 Refresh Token을 `type` claim으로 구별합니다.

```java
// claim 구조
// sub   : memberId
// auth  : ["ROLE_MEMBER"]
// type  : "access" | "refresh"
// iat   : 발급 시각
// exp   : 만료 시각

public String createAccessToken(Long memberId, List<String> authorities) {
    return createToken(memberId, authorities, accessTokenExpiry, "access");
}

public String createRefreshToken(Long memberId, List<String> authorities) {
    return createToken(memberId, authorities, refreshTokenExpiry, "refresh");
}
```

### 4.4 토큰 만료 시간

```yaml
jwt:
  access-token-expiry: 1800000      # 30분
  refresh-token-expiry: 1209600000  # 14일
```

---

## 5. 토큰 재발급 (Refresh Token Rotation)

Access Token 만료 시 Refresh Token으로 새 토큰 쌍을 발급받습니다.  
재발급 시 **기존 Refresh Token을 폐기하고 새 Refresh Token을 DB에 저장**하는 Rotation 방식을 사용합니다.

```
POST /auth/reissue
쿠키: refreshToken=xxxxx

1. refreshToken 유효성 검증 (서명, 만료, type 확인)
2. DB에 저장된 refreshToken과 일치 여부 확인 (탈취 감지)
3. 새 accessToken + refreshToken 발급
4. 기존 refreshToken 폐기 (clearRefreshToken)
5. 새 refreshToken DB 저장
6. 쿠키 갱신 후 204 응답
```

```java
public TokenResponse reissue(String refreshToken) {
    // 1. 유효성 검증
    ErrorCode errorCode = jwtTokenProvider.validateAndGetErrorCode(refreshToken);
    if (errorCode != null) throw new BusinessException(errorCode);

    // 2. refresh 타입 확인
    if (!jwtTokenProvider.isRefreshToken(refreshToken))
        throw new BusinessException(ErrorCode.INVALID_TOKEN);

    // 3. DB 토큰 일치 확인
    Long memberId = jwtTokenProvider.getMemberId(refreshToken);
    Member member = findMemberById(memberId);
    if (!refreshToken.equals(member.getRefreshToken()))
        throw new BusinessException(ErrorCode.INVALID_TOKEN);

    // 4. 재발급 + Rotation
    String newAccessToken  = jwtTokenProvider.createAccessToken(memberId, authorities);
    String newRefreshToken = jwtTokenProvider.createRefreshToken(memberId, authorities);
    member.clearRefreshToken();
    member.updateRefreshToken(newRefreshToken);

    return new TokenResponse(newAccessToken, newRefreshToken);
}
```

---

## 6. 로그아웃

```
POST /auth/logout

1. DB에서 Refresh Token 삭제 (clearRefreshToken)
2. accessToken, refreshToken 쿠키 삭제
3. CloudFront Signed Cookie 삭제
4. 204 No Content 응답
```

---

## 7. 회원 탈퇴

카카오 Access Token을 DB에 저장하지 않기 때문에 **서비스 앱의 어드민 키**를 사용하여 카카오 연결 해제를 요청합니다.

```
DELETE /member/me

1. 카카오 연결 해제 API 호출
   POST https://kapi.kakao.com/v1/user/unlink
   Authorization: KakaoAK ${KAKAO_ADMIN_KEY}
   body: target_id_type=user_id&target_id={kakaoId}

2. 카카오 연결 해제 성공 → 서비스 DB 회원 삭제(soft-delete 또는 상태 변경)
3. 토큰 쿠키 삭제
```

---

## 8. application.yml 주요 설정

```yaml
# 카카오 OAuth2 설정
spring:
  security:
    oauth2:
      client:
        registration:
          kakao:
            client-id: ${KAKAO_CLIENT_ID}
            client-secret: ${KAKAO_CLIENT_SECRET}
            authorization-grant-type: authorization_code
            redirect-uri: "{baseUrl}/login/oauth2/code/{registrationId}"
            client-authentication-method: client_secret_post
            scope:
              - profile_nickname
              - account_email
        provider:
          kakao:
            authorization-uri: https://kauth.kakao.com/oauth/authorize
            token-uri: https://kauth.kakao.com/oauth/token
            user-info-uri: https://kapi.kakao.com/v2/user/me
            user-name-attribute: id

# JWT 설정
jwt:
  secret: ${JWT_SECRET_BASE64}
  access-token-expiry: 1800000       # 30분
  refresh-token-expiry: 1209600000   # 14일

# 카카오 어드민 (회원탈퇴용)
kakao:
  unlink-url: ${KAKAO_UNLINK_URL}
  admin-key: ${KAKAO_ADMIN_KEY}
```

---

## 9. Security 설정 요약 (SecurityConfig)

```java
http
    .csrf(disable)
    .formLogin(disable)           // 카카오 OAuth2 + JWT 기반
    .httpBasic(disable)           // Basic 인증 미사용
    .sessionManagement(STATELESS) // JWT 기반이라 세션 유지 안 함

    // 인증 불필요 경로
    .authorizeHttpRequests(auth -> auth
        .requestMatchers(
            "/oauth2/**",
            "/login/oauth2/**",
            "/auth/reissue",
            "/actuator/**",
            "/swagger-ui/**"
        ).permitAll()
        .anyRequest().authenticated()
    )

    // JWT 필터 등록
    .addFilterBefore(jwtAuthenticationFilter, UsernamePasswordAuthenticationFilter.class)

    // OAuth2 로그인 설정
    .oauth2Login(oauth2 -> oauth2
        .userInfoEndpoint(u -> u.userService(customOAuth2UserService))
        .successHandler(oAuth2SuccessHandler)
        .failureHandler(oAuth2FailureHandler)
    );
```

---

## 10. 카카오 개발자 콘솔 초기 설정

카카오 로그인을 사용하려면 아래 설정이 사전에 완료되어야 합니다.

1. [카카오 개발자 콘솔](https://developers.kakao.com/)에서 앱 생성
2. **비즈앱 전환** — 이메일 수집을 위해 필수
3. **REST API 키** 복사 → `KAKAO_CLIENT_ID`
4. **Client Secret** 키 복사 → `KAKAO_CLIENT_SECRET`  
   (토큰 교환 요청 시 파라미터로 포함, 자동 활성화 상태 확인)
5. **Redirect URI 등록**
   ```
   개발: http://localhost:8080/login/oauth2/code/kakao
   배포: https://api.openthetaste.cloud/login/oauth2/code/kakao
   ```
6. **카카오 로그인 사용 설정** ON → OpenID Connect ON  
   (미설정 시 `KOE004` 에러 발생)

---

## 11. 에러 코드

| 코드 | HTTP | 설명 |
|------|------|------|
| `A001` | 401 | 인증 필요 (토큰 없음) |
| `A002` | 401 | 유효하지 않은 토큰 |
| `A003` | 401 | 만료된 토큰 |
| `A004` | 403 | 접근 권한 없음 |
| `A005` | 502 | 카카오 연결 해제 실패 |
| `A006`~`A009` | 500 | CloudFront Signed Cookie 발급 실패 |

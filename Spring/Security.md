## 보안 필터 체인 구조

### `DelegatingFilterProxy`

### `FilterChainProxy`

### `SecurityFilterChain` 빈 등록(Security 6)

### 주요 필터 순서

### 다중 `SecurityFilterChain`

## 인증 처리 흐름

### `Authentication`

### `AuthenticationManager`·`AuthenticationProvider`

### `UserDetails`·`UserDetailsService`

### `SecurityContext`·`SecurityContextHolder`

### 인증 예외 처리(`AuthenticationEntryPoint`)

## 인가 설정

### `authorizeHttpRequests`

### `requestMatchers`

### 권한(Role vs Authority)

### 메서드 보안(`@PreAuthorize`)

### 접근 거부 처리(`AccessDeniedHandler`)

## 비밀번호 인코딩

### `PasswordEncoder`

### BCrypt

### `DelegatingPasswordEncoder`

### 비밀번호 저장 원칙

## 세션 기반 로그인

### 폼 로그인

### 세션 생성 정책(`SessionCreationPolicy`)

### 로그아웃 처리

### Remember-me

### 동시 세션 제어

## JWT 인증 구현

### JWT 인증 필터 작성

### 토큰 발급·검증

### 무상태(stateless) 설정

### Refresh 토큰 처리

### 토큰 예외 처리

## CORS·CSRF 설정

### CORS 설정(`CorsConfigurationSource`)

### CSRF 보호 개념

### CSRF 비활성화 기준

### Preflight 요청 처리

## OAuth2 로그인

### OAuth2 Client 설정

### 소셜 로그인 흐름

### `OAuth2UserService`

### 로그인 성공 후 처리

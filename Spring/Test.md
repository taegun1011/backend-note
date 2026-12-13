## 테스트 환경 구성

### `spring-boot-starter-test`

### `@SpringBootTest`

### 웹 환경 설정(`webEnvironment`)
- MOCK (기본값): **모의** 서블릿 컨테이너 생성
- RANDOM_PORT, DEFINED_PORT: 포트를 사용하는 **실제** 서블릿 컨테이너 생성
- NONE: 서블릿 컨테이너 생성 안함
- 유용한 도구
	- TestRestTemplate: 실제 서버에 대한 REST 호출
	- WebTestClient: 위 두 도구 기능 지원하고 더 현대적. webflux 의존성 필요

### 테스트용 프로파일

### 테스트 프로퍼티(`@TestPropertySource`)

## 슬라이스 테스트

### `@WebMvcTest`

### `@DataJpaTest`

### `@JsonTest`

### 슬라이스 테스트 vs 통합 테스트

## MockMvc

### MockMvc 개념
- 요청 모의 및 결과 확인
- `webEnvironment`MOCK에서 사용 가능

### 요청 생성(`perform`)

### 응답 검증(`andExpect`)

### JSON 응답 검증

### 인증 정보 주입(`@WithMockUser`)

## 목 빈 주입

### `@MockBean`

### `@SpyBean`

### `@MockitoBean`(Boot 3.4+)

## 테스트 DB 구성

### H2 인메모리 DB

### `@AutoConfigureTestDatabase`

### Testcontainers

### 테스트 데이터 준비(`@Sql`)

## 테스트 컨텍스트 캐싱

### 컨텍스트 캐싱 원리

### 캐시 무효화 요인

### 테스트 속도 개선

## 테스트 트랜잭션

### 테스트의 기본 롤백

### 테스트에서 `@Transactional` 사용 시 주의점
- 운영 코드와 동일한 방식으로 트랜잭션 경계를 설정할 수 있음
- 테스트가 끝나면 **자동으로 롤백** (기본 설정)

### `@Rollback`
- 테스트 코드 트랜잭션 롤백 설정
- 기본값 true → 롤백을 원하지 않을 경우 `@Rollback(false)`

### 롤백되지 않는 경우

### Best practice
- Rollback 등 유사 설정이 반복될 경우 클래스 레벨에 `@TransactionConfiguration` + 일부 메소드만 오버라이드
- 트랜잭션 테스트와 비 트랜잭션 테스트 클래스를 구분
	- 트랜잭션 포함한 테스트는 주로 통합 테스트로 작성
- 같은 클래스 내에 작성할 경우 `NEVER` 전파 속성 사용

"웹 계층 담당하는 기술" 이라고 생각하면 됨
## DispatcherServlet 요청 흐름

### DispatcherServlet 역할(프론트 컨트롤러)

### HandlerMapping

### HandlerAdapter

### ViewResolver

### 요청 처리 전체 흐름
[![Spring - MVC Framework - GeeksforGeeks](https://media.geeksforgeeks.org/wp-content/uploads/20231106150237/Spring-MVC-Framework-Control-flow-Diagram.png)


## 컨트롤러·요청 매핑

### `@Controller` vs `@RestController`

### `@RequestMapping`·`@GetMapping` 등

### 경로 변수(`@PathVariable`)

### 쿼리 파라미터(`@RequestParam`)

### 컨트롤러 메서드 반환 타입

## 요청 데이터 바인딩

### `@RequestBody`

### `@ModelAttribute`

### `@RequestHeader`·`@CookieValue`

### 타입 변환(Converter, Formatter)

### 데이터 바인딩 과정

## 응답 처리·메시지 컨버터

### `ResponseEntity`

### `@ResponseBody`

### `HttpMessageConverter`

### JSON 직렬화(Jackson)

### 상태코드 지정

### Jackson 설정(날짜 포맷 등)

## 요청 검증

### Bean Validation(`jakarta.validation`)

### `@Valid` vs `@Validated`

### 검증 애노테이션(`@NotNull`, `@NotBlank`, `@Size` 등)

### 검증 실패 처리(`BindingResult`, `MethodArgumentNotValidException`)

### 커스텀 검증기

### 그룹 검증

## 예외 처리

### `@ExceptionHandler`

### `@ControllerAdvice`·`@RestControllerAdvice`

### `ResponseStatusException`

### 표준 에러 응답 설계

### `ProblemDetail`

### 기본 오류 처리(`BasicErrorController`)

## 필터 vs 인터셉터

### Servlet Filter

### `HandlerInterceptor`

### 필터 vs 인터셉터 차이

### 실행 순서

### 사용 사례(인증, 로깅)

## 파일 업로드

### `MultipartFile`

### 업로드 크기 제한 설정

### 파일 저장

### 파일 다운로드 응답

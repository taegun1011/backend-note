---
참고서적: 토비의 스프링
---
## Spring 생태계 개요

### Spring Framework vs Spring Boot

### 주요 Spring 프로젝트

### POJO 기반 개발

## IoC·DI

### 제어의 역전(IoC)

### 의존관계 주입(DI)
- IoC라는 용어가 내포하는 의미는 너무 포괄적
- 스프링이 제공하는 IoC를 명확하게 표현하기 위한 용어
- 의존관계 (A ⇢ B)란
	- A가 B를 사용한다, 구현한다, ...
	- A는 B의 변경에 영향을 받는다
	- **B는 A를 모른다**(변경에 영향 받지 않는다)

### 의존관계 검색(DL)
- lookup
- DI 컨테이너에게 직접 필요한 의존관계를 요청 (`getBean`)
- DI와 다르게, **검색하는 주체는 스프링 Bean일 필요가 없다**

### DI를 쓰는 이유
- [[Core#컨테이너(ApplicationContext)|DI 컨테이너]]가 **인터페이스**를 통해 중간에 의존관계를 주입한다
	- **결합도**를 낮춘다 = 한쪽 클래스가 변경되어도 다른 한쪽이 영향받지 않는다
	- 의존관계가 런타임에 결정된다
- 의존관계 설정 위치가 일원화된다
	- 교체, 기능 추가 등이 간편해진다

## 컨테이너(ApplicationContext)

### BeanFactory vs ApplicationContext
- Bean: 스프링이 제어권을 갖고 생명주기를 관리하는 오브젝트
- BeanFactory: [[Core#IoC·DI|IoC]] 기본 기능(Bean을 생성하고 관계를 설정)하는 클래스
	- **애플리케이션 내 모든 Bean에 대한 종합 팩토리**
		- [[2.디자인 패턴#팩토리|팩토리 패턴]]
	- `configuration metadata`
		- IoC 설정에 필요한 정보를 담고있는 클래스/파일
		- BeanFactory가 읽어서 사용한다
	- 별도 설정을 하지 않으면 Bean을 [[2.디자인 패턴#싱글톤|싱글톤]]으로 생성한다
		- 매번 새로 생성하도록 설정 가능
		- 왜?
			- 일반적으로 JavaEE 기술 기반의 서버 환경에서 사용
			- 수많은 요청을 처리 → 매번 새로 만들면 부하
	- **중요) 일반적인 싱글톤 구현 방식을 사용하는 것은 아님**
		- `싱글톤 레지스트리` → 스프링 자체적으로 싱글톤 **형태의** 오브젝트를 생성/관리하는 기능
		- 싱글톤의 단점 (private 생성자, 테스트 제한, 객체지향 무시 등)이 해소된다
- ApplicationContext(= 스프링 컨테이너)
	- `interface ApplicationContext extends BeanFactory`
	- BeanFactory 기능에 더하여, 애플리케이션 전반에 걸쳐 모든 구성요소의 제어작업을 담당
	- e.g.
		- 자동생성
		- 오브젝트에 대한 후처리
		- 정보의 조합
		- 설정 방식의 다변화
		- 인터셉팅
	- 'IoC 엔진'


- 컨테이너, 스프링 컨테이너, IoC 컨테이너: 추상적인 개념 (역할)
- BeanFactory, ApplicationContext: 스프링 내에서 실제 해당 기능을 정의한 인터페이스
### ApplicationContext 구현체

### 빈 정의(BeanDefinition)

### 컨테이너 초기화 과정

## 빈 등록 방식

### 컴포넌트 스캔(`@Component`)

### `@Configuration`·`@Bean`
- Bean 얻기
	- `ApplicationContext.getBean(메소드명, 가져올 클래스)`

### 스테레오타입 애노테이션(`@Service`, `@Repository`, `@Controller`)

### 빈 이름 규칙

### `@Import`

## 의존성 주입 방식

### 생성자 주입

### 세터 주입
- XML 방식의 의존관계 설정에서는 편리함

### 필드 주입

### 생성자 주입을 권장하는 이유

### `@Autowired`

### 같은 타입 빈 선택(`@Qualifier`, `@Primary`)

## 빈 라이프사이클

### 생성·초기화·소멸 흐름

### `@PostConstruct`
- JavaEE 표준 애너테이션 (스프링 전용 아님)
- 의존성 주입을 마친 뒤 `@PostConstruct`가 부여된 메소드를 실행
- 생성자와 별도 → 프로퍼티까지 모두 준비된 후에 실행

### `@PreDestroy`

### `InitializingBean`·`DisposableBean`

### `BeanPostProcessor`

## 빈 스코프
빈이 생성되고 존재하고 적용되는 범위
### singleton
- **기본** 스코프
- 컨테이너 내에 **1개** 인스턴스만 만들어진다
- 임의로 제거하지 않는 한 **컨테이너가 종료될 때까지 유지**된다

### prototype
- 컨테이너에 빈을 요청할 때마다 매번 새로운 인스턴스를 만든다

### request·session 스코프
- request: 웹에서 새로운 HTTP 요청이 들어올 때마다 새 인스턴스가 생성된다
- session: 인스턴스가 웹의 세션과 비슷하게 관리된다

### 싱글톤 빈과 무상태 설계

### 프로토타입 빈 주입 문제

## 순환 참조·빈 충돌

### 순환 참조

### 순환 참조 해결 방법

### `NoUniqueBeanDefinitionException`

### 빈 오버라이딩

## 서비스 추상화
- PSA (Portable Service Abstraction)
- 비즈니스 로직에 포함된 특수 기능이 특정 기술에 종속되지 않도록, 공통 인터페이스로 감싸서 구현체를 바꿔 끼울 수 있게 하는 설계
- e.g.
	- 메세지 전송: `JmsTemplate`
	- 트랜잭션 관리:  `PlatformTransactionManager`
	- 메일 발송: `MailSender`
	- DB 연결: `DataSource`
- 구조 유연성을 확보하기 위해서는 DI까지 활용해야 함

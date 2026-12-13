## AOP 개념

### AOP 개념과 필요성

### 횡단 관심사

### 핵심 로직과 부가 로직 분리

### 위빙(Weaving)

## 프록시 패턴

### 프록시 패턴 개념
- 타겟 클래스의 호출을 가로채서 부가 기능을 수행하는 객체
	- 원래 동작은 내부에서 타겟 클래스에 위임
- 프록시 역할을 수행하려면 동일 인터페이스를 구현해야 함
- "프록시 패턴"에 프록시, 데코레이터가 포함된다 

### 프록시와 데코레이터 차이
- 프록시: 접근 제어 위주
- 데코레이터: 기능 추가 위주

### Spring의 프록시 기반 AOP

## JDK 동적 프록시 vs CGLIB

### JDK 동적 프록시(인터페이스 기반)
- 일반적인 프록시 패턴은 타겟 클래스를 알고 있어야 하므로, 동일한 부가기능을 여러 클래스에 적용하기 위해서는 타겟마다 프록시 작성이 필요 → 반복 + 불필요 메소드까지 구현
- 자바 리플렉션 기능을 활용해 아래처럼 필요한 메소드만 가로채는 동적 프록시 생성이 가능
```java
SomeTarget proxiedTarget = (SomeTarget)Proxy.newProxyInstance(
	getClass().getClassLoader(), // 클래스로더
	new Class[] { SomeTarget.class } // 구현할 인터페이스 목록
	new SomeHandler(new SomeTarget()) // InvocationHandler 구현. 일반적으로 타겟을 전달
);

/** InvocationHandler */
@Override
public Object invoke(Object proxy,  // 프록시 인스턴스
					 Method method, // 원래 실행되는 메소드
					 Object[] args  // 전달받은 인자 원본
					) {
	// method, args (필요하면 proxy까지)라는 원본 소스를 가지고 원하는 부가 기능을 구현한다
	return method.invoke(target, args);
	// target.method(args); 와 동일
}
```
→ 한계: 이렇게 만든 프록시는 스프링 빈으로 등록할 수 없음

- FactoryBean (`@Bean` 어노테이션으로 대체 가능)
```java
public interface FactoryBean<T> {  
    T getObject();  
    Class<?> getObjectType();  
    boolean isSingleton();
}
```
- 다른 클래스의 빈 등록을 대리해주는 빈
- 팩토리 빈의 제공 API를 활용해 동적으로 프록시를 생성하고 빈으로 등록할 수 있다
	- 생성자 등으로 타겟 클래스 정보를 받아둔다
	- getObject: 빈으로 등록되는 인스턴스를 지정 → 등록할 프록시를 구현
	- getObjectType: 빈의 타입을 지정 → 프록시할 클래스 정보를 반환
→ 한계: 하나의 프록시 팩토리 빈은 하나의 프록시 빈만 등록할 수 있다

- ProxyFactoryBean
	- 스프링에서 제공하는 프록시 팩토리 빈
	- InvocationHandler 대신 **`MethodInterceptor`** 를 사용
		- **프록시가 타겟 클래스를 몰라도 된다**
```java
/** MethodInterceptor */
@Override
public Object invoke(MethodInvocation invocation
					) {
	return invocation.proceed();
	// 내부에서 target, method, arg 같은 정보를 담고있다
	// target.method(args); 와 동일
}

ProxyFactoryBean pfBean = new ProxyFactoryBean();
pfBean.setTarget(new SomeTarget());
pfBean.addAdvice(new SomeAdvice());
// add → 여러 개 등록할 수 있다
// MethodInterceptor는 Advice를 상속
```
- Advice는 '기능'에만 집중해야 한다 → '적용 지점'은 다른 객체가 담당해야 함 (Pointcut)
	- 일반적으로 둘을 묶은 Advisor를 사용
→ 한계: 마찬가지로 하나의 ProxyFactoryBean은 하나의 타겟만 등록(setTarget)할 수 있다

- 빈 후처리기 `DefaultAdvisorAutoProxyCreator`
	- 빈 후처리기 자체도 빈 → 스프링에 등록하면 알아서 사용됨

### CGLIB(클래스 기반)
바이트코드 생성 기능을 제공하는 오픈소스 프레임워크

### Spring Boot의 기본 프록시 방식

## Aspect·Advice·Pointcut

### Aspect
여러 클래스가 공유하는 횡단 관심사를 구현하는 모듈
advisor도 aspect에 속함

### Advice
부가 기능 자체

### Pointcut
적용할 위치
- ClassFilter / MethodMatcher로 결정

### JoinPoint
어드바이스가 적용**될 수 있는 위치**

### Pointcut 표현식(`execution`, `@annotation`)
- execution: 복잡해보이지만 "메소드 풀 시그니처를 문자열로 비교"하는 것과 유사
풀 시그니처 → Class.getMethod() 출력 결과
`public int springbook.learningtest.spring.pointcut.Target.minus(int,int) throws java.lang.RuntimeException`

- 반환값, 메소드명, 시그니처는 필수
- 와일드카드로 대체 가능 → 가장 포괄적인 포인트컷 = `execution(* *(..))`
- 클래스 이름을 조금이라도 설정하려면 패키지도 지정해야 함 `*..`
- **클래스명은 인터페이스, 슈퍼클래스 타입까지 인정됨**

- @annotation: 지정 어노테이션이 설정된 타입, 메소드, 파라미터에 대해 동작
### `@Aspect` 선언

## 어드바이스 종류와 실행 순서

### `@Before`

### `@After`

### `@AfterReturning`

### `@AfterThrowing`

### `@Around`

### 여러 Aspect의 실행 순서(`@Order`)

## 프록시의 한계

### 내부 호출(self-invocation) 문제
- 같은 타깃 오브젝트의 메소드를 호출할 때는 적용되지 않음

### `final`·`private` 메서드 제약

### 프록시 적용 대상(빈만)

### 해결 방법
- 스프링 API를 통해 프록시 생성을 강제
	- 코드가 복잡해지고 스프링의 장점을 해치므로 권장되지 않음
- AspectJ
	- 바이트코드를 직접 조작
	- 동작 원리와 설정 방법이 복잡하여 꼭 필요한 경우에만 사용을 검토
		- 단 스프링에서는 간단한 설정 변경을 통해 AOP를 AspectJ 기반으로 전환하는 기능을 지원

## 실무 활용 사례

### 로깅·실행 시간 측정

### 권한 검사

### 커스텀 애노테이션 기반 AOP

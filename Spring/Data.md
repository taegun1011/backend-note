---
참고서적:
  - 토비의 스프링
---
## JDBC·DataSource·커넥션 풀
### JDBC 기본 흐름

### `DataSource`
- DB 커넥션 관련 기능을 추상화한 인터페이스
- 잘 구현된 클래스들이 많아 직접 구현할 일 거의 없음
- 로컬 개발용: `SimpleDriverDataSource`

### 커넥션 풀 개념
- Connection 객체를 지정한 수만큼 미리 생성해서 보유한다. 매번 새로 생성하는 비용을 절감할 수 있다
- close()를 통한 자원 반납이 필수
	- DataSource.getConnection() 이후 반납을 하지 않으면 커넥션이 모두 고갈되어 DB 연결이 불가능
- 반납 코드 구현하기
	- 쿼리 실행 중 예외가 발생하면 close 호출이 불가 → finally에서 호출
	- 커넥션 획득 자체가 실패하면 close 호출이 불가 → null 확인이 우선
	- PreparedStatement, ResultSet 같은 객체를 함께 사용하면 동일한 작업이 필요 (생성의 역순)
	- close 중 예외 발생 시 다음 자원 close 호출이 불가 → 추가 catch가 필수
- 결과물
	- ```java
	  Connection conn;
	  PreparedStatement ps;
	  
	  try {
	    conn = dataSource.getConnection();
	    ps = conn.prepareStatement(...);
	    ps.executeQuery();
	  } catch (SQLException e) {
	    throw e;
	  } finally {
	    if (ps != null) {
	      try {
	        ps.close();
	      } catch (SQLException e) {}
	    }
	    if (conn != null) {
	      try {
	        conn.close();
	      } catch (SQLException e) {}
	    }
	  }
	  ```

## HikariCP

## 커넥션 풀 주요 설정(`maximumPoolSize` 등)

## `JdbcTemplate`
- 위의 자원 반납 코드는 필수 → 쿼리를 실행하는 모든 메소드에 포함되어야 함
- 하나라도 실수하면 장애가 발생하기 십상 & 코드 중복이 많아 문제 식별도 어려움
- 반복되는 기능을 OCP 원칙에 의거하여 '템플릿'으로 추출
	- 사용자 (= 클라이언트, JdbcTemplate 호출자)는 달라지는 부분 (쿼리)만 바꾼다
- 확장성을 고려한 설계
	- 기본 [[2.디자인 패턴#전략|전략패턴]]
		- **`Strategy` 인터페이스를 구현**해 Context에 전달한다 = 매 쿼리마다 구현체 **클래스가 필요**
		- 쿼리에 DTO 등 추가 데이터가 사용될 경우 전략 구현체에 전달할 방법 (생성자 + 인스턴스 변수 등)이 필요
	- 개선
		- 구현체 클래스를 **메소드 내부의 클래스 (또는 람다)** 로 작성한다
			- 어차피 해당 메소드에서만 사용됨
			- 로컬 클래스 특성상 선언된 메소드의 변수 (DTO)에도 접근 가능
				- 해당 변수는 final 선언 또는 effectively final (값 바꾸는 코드가 없음)이여야 함
			-  `템플릿/콜백 패턴`이라고도 부름
				- 익명 클래스 → 콜백 (템플릿이 호출할, '바뀌는 부분')
				- **사용자는 템플릿에 콜백 생성에 필요한 정보만 전달** → 템플릿이 내부에서 콜백 생성해서 컨텍스트 처리 + 콜백 상호작용
				- 전략 패턴을 기반으로 스프링에서 주로 활용하는 기법
					- "DI 방식의 전략 패턴"
				- 스프링에서 제공하는 XxxTemplate, XxxCallback은 대부분 템플릿/콜백 패턴
		- 제너릭
			- 
	- 코드 예시 (토비의 스프링 3.1 3장)
- 활용
	- `update(String query)`
	- `queryForXxx(String query, Object... params)`
	- `queryForObject(String query, RowMapper<T> mapper, Object... args)`
		- 조회 결과가 없으면 `EmptyResultDataAccessException`
- SQLException 예외변환

## 선언적 트랜잭션
### 선언적 vs 프로그래밍 방식 트랜잭션
- 프로그래밍 방식
	- 비즈니스 코드 안에서 트랜잭션 시작·커밋·롤백을 직접 호출한다
	- 사용 도구: `PlatformTransactionManager`, `TransactionTemplate`
	- 장점: 트랜잭션 범위를 코드 단위로 세밀하게 제어할 수 있다
	- 단점: 비즈니스 로직과 트랜잭션 코드가 섞이고, 서비스마다 비슷한 코드가 반복된다
- 선언적 방식
	- 트랜잭션 적용 대상과 속성(전파, 격리 수준, 롤백 규칙 등)을 코드 밖에서 선언한다
	- 대표: `@Transactional`. 스프링이 AOP 프록시로 경계 설정 코드를 대신 실행한다
	- 장점: 비즈니스 코드에는 로직만 남고, 트랜잭션 설정이 한곳에 모인다
	- 단점: 경계가 보통 메서드 단위라서 메서드 안의 일부 구간만 묶기는 어렵다
- 실무에서는 선언적 방식이 기본이고, 세밀한 제어가 필요한 곳에만 `TransactionTemplate`을 쓴다

### `@Transactional` 사용법

### `PlatformTransactionManager`
- 스프링이 제공하는 **트랜잭션 경계 설정을 위한 인터페이스**
- 도입 배경
	- 트랜잭션은 DB에 국한된 개념이 아님
	- JDBC, JPA, 하이버네이트, JMS (메세징시스템 API), JTA (글로벌 트랜잭션 관리 API)... 모두 트랜잭션 관리 기능을 제공
	- 각자 관리 방식이 다르다 (Connection, TransactionManager, Session ...)
	- 트랜잭션 관리 기능은 서비스 계층이 담당해야함 [[트랜잭션#트랜잭션 경계 설계#서비스 계층에 트랜잭션 적용|(관련 설명)]]
	- **따라서 트랜잭션 관리가 필요한 경우, DAO 등 infra 계층을 추상화해도 사용 기술에 따라 서비스 계층을 바꿔야 한다**
- `PlatformTransactionManager`를 사용하면 기술에 무관하게 공통된 API로 트랜잭션을 관리할 수 있다
- 주요 사용
	- 생성: 트랜잭션 관리에 사용할 기술에 따라 **생성자주입** 권장
	- 대표 구현체
		- DataSourceTransactionManager
		- JpaTransactionManager
	- 트랜잭션 획득: `TransactionStatus getTransaction(TransactionDefinition)`
		- 전파 속성·격리 수준·타임아웃·readOnly를 담는 객체
	- 커밋, 롤백:
		- `PlatformTransactionManager.commit(TransactionStatus)`
		- `PlatformTransactionManager.rollback(TransactionStatus)`
- 참고사항
	- commit(status)는 rollback-only로 표시된 트랜잭션이면 커밋 대신 롤백
		- 새 트랜잭션이 아니면(참여 중이면) 커밋을 건너뜀
		- commit()이 예외를 던진 뒤에 rollback()을 부르면 IllegalTransactionStateException 발생

### `TransactionTemplate`

### Boot의 트랜잭션 매니저 자동 설정

## @Transactional 동작 원리

### 프록시 기반 트랜잭션 처리
[[AOP#프록시 패턴|프록시]] 내부에서 아래 코드를 수행

```java
TransactionStatus status = this.transactionManager.getTransaction(new DefaultTransactionDefinition());
try {
	// 원래 수행하려는 
	Object ret = method.invoke(target, args);
	this.transactionManager.commit(status);
	return ret;
} catch (RuntimeException e) {
    this.transactionManager.rollback(status);
    throw e.getTargetException();
}
```

### 트랜잭션 동기화
- 트랜잭션이 관리될 컨텍스트 (e.g. JDBC Connection)을 매번 새로 생성하지 않고, 최초 호출 시 생성 후 특수 저장소 (**ThreadLocal**)에 저장한다
- 이후 호출에서는 저장된 컨텍스트를 가져와 같은 트랜잭션 범위에서 작업을 수행한다
- 트랜잭션이 모두 종료되면 컨텍스트를 제거해 동기화를 마친다
- 스프링 지원
	- `TransactionSynchronizationManager`: 스프링이 제공하는 트랜잭션 동기화 관리 클래스
	- `JdbcTemplate`
		- auto commit 활성화: API 호출 시 자체적으로 커넥션을 생성하고 하나의 트랜잭션으로 동작
		- **트랜잭션 동기화 저장소에 컨텍스트가 있을 경우: 별도 기능 추가 없이 해당 커넥션 내부의 트랜잭션에서 동작**
- **동기화 단위는 스레드**

### 애노테이션 적용 위치와 우선순위
- 적용 위치: 타입, 메소드
- 아래 순서로 확인해서 가장 먼저 발견되는 애너테이션의 속성을 적용
	1. 타깃(원본) 메소드
	2. 타깃 클래스
	3. 선언 메소드 (인터페이스)
	4. 선언 타입
- 예시
	- ```java
	  // 1
	  public interface Service {
	     // 2
	     void method();
	  }
	  
	  // 3
	  public class ServiceImpl implements Service {
	      // 4
	      @Override
	      public void method() {
		    ...
	      }
	  }
	  ```
	- 4 → 3 → 2 → 1
- 추천 전략
	- 타입 레벨에 공통 (portion이 가장 높은) 속성을 정의 (애너테이션 최소화)
	- 개별 설정이 필요한 메소드에만 애너테이션을 통해 오버라이드
	- 트랜잭션 대상을 정확히 관리할 수 있다면 선언 메소드/타입에 설정하는 게 베스트지만, 일반적으로는 **타깃에 직접 설정**하는 편을 권장

## 전파 속성

### `REQUIRED`
- 기본값
- 없으면 생성, 있으면 참여

### `REQUIRES_NEW`
- 기존 트랜잭션이 있든 없든 새로 생성
- **독립적인 트랜잭션이 보장**되어야 하는 동작에 적용

### `NESTED`
- `Required` 와 유사하게 동작 (없으면 생성, 있으면 참여)
- 존재하는 트랜잭션에 참여한 경우, **예외가 발생하면 해당 트랜잭션 구간만 롤백**
	- '부모' 트랜잭션은 영향 X

### `SUPPORTS`
- 진행 중인 트랜잭션이 존재하면 트랜잭션 사용

### `NOT_SUPPORTED`
- 있든 없든 생성하거나 참여하지 않음
- 특정 메소드에서만 AOP 기본값을 덮어쓰는 용도로 활용

### `MANDATORY`
- 이미 있는 트랜잭션에 참여
- 없으면 예외

### `NEVER`
- 트랜잭션이 있으면 **예외 발생**

### 전파 속성 사용 사례

## 격리 수준 설정

### `isolation` 속성
- 기본값: `ISOLATION_DEFAULT`
	- DB나 Datasource에 설정된 격리수준을 따름
- Datasource 격리수준을 따르는 걸 권장하나, 기본 격리수준과 다른 동작이 필요한 경우 isolation 지정

### DB 기본 격리 수준
[[6.격리 수준·락|격리 수준]]

### 격리 수준 선택 기준

## 롤백 규칙

### 기본 롤백 규칙(RuntimeException)

### checked 예외와 롤백

### `rollbackFor`·`noRollbackFor`

### rollback-only 표시

### `UnexpectedRollbackException`

## readOnly·타임아웃

### `readOnly` 속성
- 트랜잭션 내에서 데이터 조작 시 예외 발생
- DB, ORM 동작에 따라 성능 향상이 발생할 수 있음
- 새로운 트랜잭션이 시작됐을 때만 유효
	- `REQUIRED`, `REQUIRED_NEW`(, `NESTED`?)

### 읽기 전용 최적화

### `timeout` 속성
- 트랜잭션을 수행하는 제한시간
- 기본값: 제한 없음
- 새로운 트랜잭션이 시작됐을 때만 유효
	- `REQUIRED`, `REQUIRED_NEW`(, `NESTED`?)

### 읽기 전용 트랜잭션에서 쓰기 시도

## 트랜잭션 경계 설계

### 서비스 계층에 트랜잭션 적용
1. 트랜잭션 관리를 인프라 계층 (DAO 등)에서 담당하면 여러 차례 접근에 원자성을 보장할 수가 없다
	- 여러 번의 DAO 호출 시에 원자성이 요구될 수 있다
	- JDBC는 트랜잭션을 지원하지만, 기본적으로 범위가 한 개 커넥션 내부에만 존재한다
2. 선언적 트랜잭션을 여러 계층에 적용하면 관리가 어렵다
- **따라서 서비스 계층에서 명시적으로 트랜잭션 경계를 관리해줘야 한다**

### 트랜잭션 범위 최소화

### 외부 호출과 트랜잭션 분리

## Spring Data JPA 기본

### Spring Data JPA·JPA·Hibernate의 관계

### `JpaRepository`

### CRUD 메서드

### 엔티티 설정(`jakarta.persistence`)

### `ddl-auto` 설정

### 쿼리 로그 확인

## 쿼리 메서드·@Query

### 쿼리 메서드 네이밍 규칙

### `@Query`(JPQL)

### 네이티브 쿼리

### 파라미터 바인딩(`@Param`)

### DTO 프로젝션

### `@Modifying` 벌크 연산

## 페이징·정렬

### `Pageable`

### `Page` vs `Slice`

### `Sort`

### 페이징 count 쿼리

### `Page`를 DTO로 변환

## 연관관계·조회 최적화

### N+1 문제

### fetch join(`@Query`)

### `@EntityGraph`

### `default_batch_fetch_size`

### Open Session In View(OSIV)

## Auditing

### `@EnableJpaAuditing`

### `@CreatedDate`·`@LastModifiedDate`

### `@CreatedBy`·`@LastModifiedBy`

### `AuditorAware`

### `@MappedSuperclass` 공통 엔티티

## MyBatis 연동

### `mybatis-spring-boot-starter`

### Mapper 인터페이스(`@Mapper`, `@MapperScan`)

### Mapper XML 위치 설정

### 카멜케이스 매핑 설정

### SqlSession과 Spring 트랜잭션 연동

### JPA와 MyBatis 병행 시 주의점

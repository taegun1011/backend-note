JDK: 개발환경 위주
JRE: 실행환경 위주
DTO: 계층 간 값 전달로만 쓰이는 객체
VO: "값"을 표현하는 객체 → DTO와 다르게 로직이 있어도 자연스럽다

### 팁
- null 체크는 가능하면 `Objects.requireNonNull(obj)` 사용
	- null이면 NPE를 던진다

- Comparator → Interface 설계 GOAT
	- default, static, ...

- Interface의 default 메소드는 override 가능

- 모델 → DTO 매핑이 복잡한 경우 MapStruct를 검토

- 의존성 주입에 인터페이스를 사용하지 않아도 되는 경우
	- 구현체마다 성격이 많이 다른 경우 (MyBatis, JPA, JDBC, ...)
	- 어차피 구현체가 바뀌면 코드도 다 바뀐다
	- 강결합을 허용하고 클래스로 바로 주입

- 전략패턴 기반으로 '정책'을 정의하는 클래스는 XxxPolicy 가 네이밍컨벤션

- 확장을 고려한 코드 작성 시 (e.g. Enum), '조용한 실패' 방지를 위해 등록되지 않은 값은 예외를 던지게 하는 게 좋다
	- ```java
	  public enum Level {
	    ...
	    
	    public static Level valueOf(int value) {
		  return switch(value) {
		    case 1 -> BRONZE;
		    case 2 -> SILVER;
		    case 3 -> GOLD;
		    
		    // 이런거
		    default: throw new IllegalArgumentException()
		  }
	    }
	  }
	  ```

- 테스트 변수로 '리터럴' vs 프로덕션 상수?
	- 예시 코드: 테스트에서 '가입을 위한 최소 나이'를 어떻게 나타낼 것인가
	- ```java
	  public class Constants {
		  public final static int MINIMUM_AGE_FOR_ENROLLMENT = 20;
	  }
	  
	  @Test
	  void some_test() {
		  // given - 리터럴
		  User u1 = User.withAge(19);
		  
		  // given - 상수
		  User u2 = User.withAge(Constants.MINIMUM_AGE_ENROLLMENT - 1);
		  
		  // when & then
		  assertThrows(
			  () -> userService.addAll(List.of(u1, u2)),
			  IllegalStateException.class
		  )
	  }
	  ```
	- '동일 값'을 보장해야 한다 → 리터럴
	- **(권장)'동일 동작'을 보장해야 한다 → 상수**
		- **왜? 경계값을 나타내기에 좋다**
		- 이 점을 고려하면 e2e 테스트 클래스도 같은 프로젝트에 넣는 걸 고려..

- 하나의 테스트 스위트에서만 사용할 클래스라면 테스트 클래스 내에 static inner 클래스로 작성하라

- 테스트 클래스 타입 클래스 vs 인터페이스?
	- 인터페이스로 추상화된 '기능'에 관심 → 인터페이스
	- 구현 기술까지 관심 → 클래스
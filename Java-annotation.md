## [annotation이란?]
다른 프로그램에게 유용한 정보를 제공하기 위해 사용되는 것으로 주석과 같은 의미를 가진다.  
  
1. <u>**컴파일러 지시**</u> : 컴파일러에게 특정 동작을 수행하라는 지시를 할 수 있다.  
    - 예를 들어, `@Override` 주석은 메소드가 부모 클래스의 메소드를 오버라이드한다는 것을 컴파일러에게 알려준다. 만약 이를 무시하고 메소드 이름을 잘못 작성하면 컴파일러는 오류를 발생시킨다.  
  
2. <u>**코드 분석**</u> : 정적 코드 분석 도구가 코드를 보다 효과적으로 분석하는 데 도움이 된다.  
    - 예를 들어 `@Deprecated` 은 개발자가 해당 메소드, 클래스, 혹은 필드를 더 이상 사용하지 않는 것이 좋다는 것을 나타냄. 이 어노테이션이 붙은 요소를 사용하는 경우, 컴파일러는 경고를 발생시킴.  이렇게 개발자는 더 이상 사용되지 않거나, 다른 방식으로 대체되어야 하는 요소를 쉽게 인식할 수 있다.  
  
3. <u>런타임 처리</u> : 런타임에 코드의 동작을 변경하는 데 사용.
    - 예를 들어, 스프링 프레임워크에서는 `@Autowired`, `@Service` 등의 주석을 사용하여 의존성 주입, 서비스 레이어 선언 등을 수행  
  
4. <u>프레임워크 통합</u> : 많은 자바 프레임워크에서는 주석을 사용하여 코드와 프레임워크를 통합.  
    - 예를 들어, JUnit에서는 `@Test` 주석을 사용하여 테스트 메소드를 선언  
    - Hibernate에서는 `@Entity`, `@Table` 등의 주석을 사용하여 데이터베이스 테이블과 객체를 매핑  
  
---  
  
## [사용자 정의 annotation 만드는 방법]

1. 어노테이션 선언: `@interface` 키워드를 사용하여 어노테이션을 선언. 예를 들어, `public @interface MyAnnotation {...}`과 같이 선언할 수 있다.  
  
2. 어노테이션 요소 정의: 어노테이션 내부에는 요소를 정의할 수 있다. 이 요소들은 실제로는 값을 반환하는 함수. 예를 들어, `public String value();`와 같이 선언  
  
3. 메타 어노테이션 사용: 메타 어노테이션은 어노테이션에 대한 정보를 제공하는 어노테이션이다. 가장 일반적으로 사용되는 메타 어노테이션은 @Target과 @Retention  
    - `@Target` : 어노테이션이 적용될 수 있는 요소를 지정. 예를 들어, 클래스, 메서드, 필드 등  
    - `@Retention` : 어노테이션이 유지되는 기간을 지정. 소스 코드, 클래스 파일, 런타임 등에서 유지될 수 있다.  
  
- MyAnnotation이라는 사용자 정의 어노테이션을 선언하는 예제
```java
import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;

@Target(ElementType.METHOD) // 어노테이션이 메서드에 적용될 수 있음을 지정
@Retention(RetentionPolicy.RUNTIME) // 어노테이션이 런타임에도 유지됨을 지정
public @interface MyAnnotation {
    String value() default ""; // value라는 이름의 요소를 가진 어노테이션(기본값 ; 빈 문자열)
}
```
  
- 사용자 정의 어노테이션 사용 예시  
```java
public class MyClass {
    @MyAnnotation(value = "Hello, World!") // value 요소에 "Hello, World!"라는 값 지정
    public void myMethod() {
        // ...
    }
}
```
  

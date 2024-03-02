## [Java에서 람다(Lambda)가 등장한 배경]
  
### <Big data 시대로 접어들면서 데이터를 더 빠르고 정확하게 처리해야만 했다. 그런데 Java 8 이전의 Java는 여기에 어려움이 있었다.>

만약 1~10까지의 정수 중 짝수인 것들의 합을 구하는 Java 코드는 아래와 같다.  
```java
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);
int sum = 0;

for(int number : numbers) {
    if(number % 2 == 0) {
        sum += number;
    }
}

System.out.println(sum); // 결과: 30
```
  
Java 7에서 메서드를 1급 객체로 사용하기 위해 `익명 클래스`를 사용해서 위와 동일한 결과를 보여주는 코드는 아래와 같다.  
```java
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);
final int[] sum = {0}; // 배열을 사용하여 람다 내에서 값을 변경할 수 있도록 함

numbers.forEach(new Consumer<Integer>() {
    @Override
    public void accept(Integer number) {
        if (number % 2 == 0) {
            sum[0] += number;
        }
    }
});

System.out.println(sum[0]);
```
  
자바7을 사용하는 경우, 메서드를 1급 객체로 사용할 수는 없었고 익명클래스를 통해서만 가능했다. 그런데 익명 클래스는 직관적인 이해가 쉽지도 않고 코드 양도 많다.  
  
자바는 데이터를 처리할 때 자바8 이전에는 1급 객체가 primitive type, reference type밖에 없었다. 이는 개발자들이 method를 인수로 전달하거나 메서드에서 동작을 반환하는데 제한이 있었음을 의미한다. Java Collections 프레임워크의 개선이 필요해졌다.  
  
### <자바에서도 메서드를 1급 객체로 취급할 수 있는 기법이 필요하게 되었다.>
  
<img width="1031" alt="image" src="https://github.com/upqnu/scwhim/assets/101033614/9607ef20-89e4-4bfc-8dbd-e25e929fc16c">
  
위 2개의 코드는 1에서 10까지의 숫자 중 짝수의 합만 구하는 코드이다. 왼쪽이 Java, 오른쪽이 Python이다. 위 코드에서 주어진 숫자는 10개에 조건은 1개 뿐이지만, 만약 1억명의 고객에 중 10개의 조건을 통과하는 고객을 찾으려고 한다면? Java는 익명클래스를 쓰던, 쓰지 않던 Python보다 코드의 양이 훨씬 증가할 것이다.  
  
Scala, Python, JavaScript와 같은 함수형 프로그래밍 언어는 오랫동안 함수 개념을 일급 시민으로 받아들여 개발자가 더욱 간결하고 표현력이 풍부한 코드를 작성할 수 있었다. 따라서 자바에서도 메서드를 1급 객체로 취급할 수 있는 기법이 필요하게 되었다.  
  
### <그래서 자바 8부터 람다(Lambda)가 도입되었다.>
  
```java
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);

int sum = numbers.stream().filter(number -> number % 2 == 0).mapToInt(number -> number.intValue()).sum(); // (1) mapToInt에서 기본적인 람다식 형태 사용
// int sum = numbers.stream().filter(number -> number % 2 == 0).mapToInt(Integer::intValue).sum(); // (2) mapToInt에서 메서드 참조(Method Reference) 사용

System.out.println(sum); // 결과: 30
```
  
람다는 메서드를 일급 객체로 취급하려는 자바의 노력이 꽃 피웠다고 생각한다. 이를 잘 이해하기 위해서는 람다식을 기능적으로 지원하는 Default 메서드, 함수형 인터페이스를 이해해야 한다.  
  
#### (1. default 메서드)
  
스트림 API에는 여러 default 메서드가 있다. 이 메서드들은 스트림에 대한 연산을 정의하며, 람다 표현식을 인자로 받아 동작한다. 이런 default 메서드들 덕분에 람다식을 이용해 데이터를 간결하게 처리할 수 있게 되었다. 위 코드에서는 주어진 리스트에서 짝수만을 걸러내어 그 합을 구하는 역할을 하며, 이는 filter와 sum이라는 두 가지 default 메서드를 통해 이루어진다.  
  
- `filter(Predicate<? super T> predicate)` : 이 메서드는 `Stream<T>` 인터페이스의 default 메서드. 이 메서드는 `Predicate` 함수형 인터페이스의 조건에 맞는 요소만을 걸러서 새로운 스트림을 반환. 위 코드에서는 `number -> number % 2 == 0` 람다 표현식을 통해 짝수만을 걸러내는 역할을 하였다.
- `mapToInt(Integer::intValue)` : 스트림 API의 중간 연산 중 하나로, `Stream` 인터페이스의 메서드. 이 메서드는 스트림의 각 요소를 `Integer`에서 `int`로 매핑 후, 그 결과로 구성된 `IntStream`을 반환. (이 `IntStream`은 `int` 값을 처리하는데 특화된 스트림으로, `IntStream` 인터페이스는 `int` 값에 대한 여러 연산을 제공. 이 메서드를 이용하면 boxing비용을 피할 수 있어서 성능을 향상시킬 수 있다.)
- `sum()` : 이 메서드는 `IntStream` 인터페이스의 메서드 (단, 특정 함수형 인터페이스의 default 메서드는 아님). `IntStream`은 `Stream<Integer>`를 특수화한 인터페이스로, int 형식의 요소를 처리하는데 특화되어 있다. `sum()` 메서드는 스트림의 모든 요소를 더한 결과를 반환한다. 위 코드에서는 짝수만 걸러낸 후 그 합을 구하는 역할을 하였다.
  
#### (2. 함수형 인터페이스 functional interface)
  
자바 8에서는 단 하나의 추상 메서드를 가진 인터페이스를 함수형 인터페이스라고 부르며, 람다 표현식을 이용해 이 인터페이스의 인스턴스를 쉽게 생성할 수 있다. 왜 단 하나의 추상 메서드만 가져야 할까? 람다 표현식은 메서드 하나를 표현하기 때문! 즉, 람다를 받는 함수형 인터페이스는 메서드 하나만 가지고 있어야 한다.  
  
더 자세히 설명하자면~  
-  2개 이상의 추상 메서드를 가지는 인터페이스는 람다 표현식을 사용할 수 없다. 람다 표현식은 메서드 하나를 표현하는 것이므로, 2개 이상의 추상 메서드를 가진다면 어떤 메서드를 구현해야 하는지 애매해지기 때문. 따라서 람다 표현식을 사용할 때는 단일 추상 메서드를 가진 함수형 인터페이스를 사용해야 한다.
-  반환 타입이 그 외 다른 클래스나 인터페이스로 쓰는 것이 적합하지 않은 이유는 람다 표현식이 메서드를 표현하는 문법이므로, 그 결과는 메서드를 호출할 수 있는 형태, 즉 함수형 인터페이스 형태여야 하기 때문. 일반 클래스나 인터페이스는 메서드를 호출하는 방법이 명확하지 않을 뿐만 아니라, 필요 이상의 정보나 기능을 가지고 있을 수 있어 람다 표현식의 간결함과 직관성을 해칠 수 있다.)  
  
위와 같은 필요로 인해 Java가 미리 만들어놓은 함수형 인터페이스는 무려 43개. 이 중 Runnable, Supplier, Consumer, Function, Predicate을 이해해두면 좋지만, 함수형 인터페이스를 모두 다 외울 필요는 없다.  
  
위 코드에서는  
- `filter(Predicate<? super T> predicate)` : 이 메서드는 `Stream<T>`를 반환. 이 메서드는 함수형 인터페이스 `Predicate<T>`의 인스턴스를 인자로 받는다. `Predicate<T>` 인터페이스는 `boolean test(T t)`라는 하나의 추상 메서드를 가지고 있다. 여기서는 람다 표현식 `number -> number % 2 == 0`(즉, 주어진 숫자가 짝수인지 여부)으로 `Predicate<Integer>`의 인스턴스를 생성하고 있다.
- `mapToInt(ToIntFunction<? super T> mapper)` : 이 메서드는 `IntStream`을 반환. `ToIntFunction<T>`는 `int applyAsInt(T value)`라는 하나의 추상 메서드를 가지는 함수형 인터페이스.
- `sum()` : 이 메서드는 `int`를 반환다. 이 메서드는 특정 함수형 인터페이스를 사용하지 않으며, `IntStream` 인터페이스의 메서드로서 스트림의 모든 요소의 합을 구한다.
  
### <람다식을 더욱 효과적으로 사용할 수 있게 도와주는 기능적인 요소는 Stream API 이다.>
  
위 코드에서 람다식은 스트림 API를 통해 표현되고 있다. 스트림 API는  
- Java 8에 추가된 Stream API를 활용하면 다양한 데이터 소스를 표준화된 방법으로 다룰 수 있어서 Collection 프레임워크를 통해 관리하는 데이티의 처리를 위해 주로 사용
- Stream API의 활용을 통해 수집된 다양한 데이터를 활용하는데 있어서 간결하고 가독성 있는 처리가 가능
  
Stream API의 다양한 기능들은 대부분 람다를 필요로 하기 때문에 람다를 이해하고 사용할 수 있어야 한다.

### <메서드 레퍼런스 method reference>
  
위 코드에서 주석처리된 (2)번에서 `Integer::intValue`가 바로 메서드 레퍼런스의 예이다. 메서드 레퍼런스를 사용하는 이유는  
- 메서드 시그니처 유지하면서도
- 코드의 중복을 최소화하여
  
코드의 가독성과 간결성을 높이기 때문. 위 코드에서 (2)에서 메서드 레퍼런스를 사용하여 (1)보다 코드가 간결해진 것을 확인할 수 있다.  
  

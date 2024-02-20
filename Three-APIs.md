## [API 1 : 두 수를 입력하면 두 수의 덧셈,뺄셈,곱셉의 결과를 출력하는 GET API]
  
<최초 작성 API>  
```java
@RestController
public class FruitController {

    @GetMapping("/api/v1/calc")
    public FruitCalculateResponse addTwoNumbers(
            @RequestParam("num1") int num1,
            @RequestParam("num2") int num2) {

        int add = num1 + num2;
        int minus = num1 - num2;
        int multiply = num1 * num2;
        FruitCalculateResponse response = new FruitCalculateResponse(add, minus, multiply);
        response.setAdd(add);
        response.setMinus(minus);
        response.setMultiply(multiply);
        return response;
    }

// ...

/*---------------*/

public class FruitCalculateResponse {
    private int add;
    private int minus;
    private int multiply;

    public FruitCalculateResponse(int add, int minus, int multiply) {
        this.add = add;
        this.minus = minus;
        this.multiply = multiply;
    }

    public int getAdd() {
        return add;
    }

    public int getMinus() {
        return minus;
    }

    public int getMultiply() {
        return multiply;
    }

    public void setAdd(int add) {
        this.add = add;
    }

    public void setMinus(int minus) {
        this.minus = minus;
    }

    public void setMultiply(int multiply) {
        this.multiply = multiply;
    }
}
```
  
두 수를 입력받은 후 덧셈,뺄셈,곱셉의 결과를 동시에 출력해야 하므로 FruitCalculateResponse 타입에 3가지 연산의 결과를 담을 수 있도록 작성하였다.  
  
<수정한 API>
@RequestParam으로 입력받지 않고 request를 객체로 받아 구현한 코드는 아래와 같다.
```java
@RestController
public class FruitController {
    @GetMapping("/api/v1/calc")
    public FruitCalculateResponse addTwoNumbers(
            FruitCalculateRequest request) {
        int add = request.getNum1() + request.getNum2();
        int minus = request.getNum1() - request.getNum2();
        int multiply = request.getNum1() * request.getNum2();
        FruitCalculateResponse response = new FruitCalculateResponse(add, minus, multiply);
        response.setAdd(add);
        response.setMinus(minus);
        response.setMultiply(multiply);
        return response;
    }

//...

/*---------------*/

public class FruitCalculateRequest {

    private final int num1;
    private final int num2;

    public FruitCalculateRequest(int num1, int num2) {
        this.num1 = num1;
        this.num2 = num2;
    }

    public int getNum1() {
        return num1;
    }

    public int getNum2() {
        return num2;
    }
}
```
  
수정 전 API에서 사용했던 FruitCalculateResponse를 그대로 사용하고 두 숫자의 입력을 FruitCalculateRequest 타입으로 받을 수 있도록 수정하였다.  
  
두 번째 API는 FruitCalculateRequest 객체를 사용하여 요청 매개변수를 처리합니다. 이 방식은 매개변수가 많아질 때 코드를 깔끔하게 유지할 수 있습니다. 또한, 요청 객체를 사용하면 유효성 검사, 기본값 설정 등 추가적인 로직을 적용하기 쉽습니다.

두 숫자의 합, 차, 곱을 계산하는 간단한 기능에 대해서는 첫 번째 API와 같이 `@RequestParam`을 사용하여 개별 요청 매개변수를 처리하는 것만으로도 충분하다. 하지만, 요청 매개변수가 많아지거나 복잡해질 경우 두 번째 API와 같이 FruitCalculateRequest 객체를 사용하여 요청 매개변수를 처리하는 것이 더 나은 선택일 수 있다. 이는 코드의 가독성과 유지 관리 측면에서 이점이 있고, 유효성 검사, 기본값 설정 등 추가적인 로직을 적용하기 쉽다.  
  
---  
  
## [API 2 : 날짜를 입력하면 무슨 요일인지 알려주는 GET API]
  
작성한 코드는 아래와 같다.  
```java
    @GetMapping("/api/vi/day-of-the-week")
    public String getDay(@RequestParam("date") String date) {
        LocalDate localDate = LocalDate.parse(date);
        DayOfWeek dayOfWeek = localDate.getDayOfWeek();
        return dayOfWeek.toString();
    }
```
  
String으로 입력받은 날짜(예: 2024-02-02)를 LocalDate 타입으로 parse한 이후, 그 값을 DayOfWeek 타입으로 다시 바꾼 뒤, toString()으로 출력한다.  
  
---  
  
## [API 3 : 여러 개의 수를 받은 후 모든 수의 합을 출력하는 POST API]
  
```java
@RestController
public class FruitController {
// ...
    @PostMapping("/api/v1/sumOfNumbers")
    public int getSumOfNumbers(@RequestBody SumRequest request) {
        int sum = 0;
        List<Integer> numbers = request.getNumbers();
        for (int i : numbers) {
            sum += i;
        }

        return sum;
    }
}

/*---------------*/

public class SumRequest {

    private final List<Integer> numbers = new ArrayList<>();

    public List<Integer> getNumbers() {
        return numbers;
    }
}
```

입력받을 숫자가 몇 개인지 알 수 없어서 숫자를 담을 객체를 만들어서 활용해야겠다고 생각했다. SumRequest 클래스에서 입력받은 숫자를 API에 넘겨주도록 코드를 작성했다.  
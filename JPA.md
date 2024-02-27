## JPA 도입해서 Layered Architecture 수정
  
### [1. application.yml에 JPA 설정 추가]
  
기존 설정에 아래와 같이 jpa 설정을 추가했다.  
```
spring:
  jpa:
    hibernate:
      ddl-auto: none
    properties:
      hibernate:
        show_sql: true
        format_sql: true
        dialect: org.hibernate.dialect.MySQL8Dialect
```
  
### [2. entity 클래스 작성]
  
Fruit 클래스를 아래와 같이 작성했다. Fruit 입고내역을 DB에 저장할 때 판매상태(isSold)는 false로 설정된다.  
```java
@Entity
public class Fruit {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, length = 50)
    private String name;

    @Column(nullable = false, name = "warehousing_date")
    private LocalDate warehousingDate;
    private Long price;
    private boolean isSold;

    protected Fruit() {}

    public Fruit(String name, LocalDate warehousingDate, long price) {
        this.name = name;
        this.warehousingDate = warehousingDate;
        this.price = price;
        this.isSold = false;
    }

    public long getId() {
        return id;
    }

    public String getName() {
        return name;
    }

    public LocalDate getWarehousingDate() {
        return warehousingDate;
    }

    public long getPrice() {
        return price;
    }

    public boolean isSold() {
        return isSold;
    }

    public void updateSellingState(boolean isSold) {
        this.isSold = isSold;
    }
}
```
  
### [3. APIs]
  
기존 SQL 문법을 직접 활용하던 코드와 JPA 활용코드 분리를 위해 Service, Controller는 별도로 생성하였다.  
![image](https://github.com/upqnu/library/assets/101033614/1330dc1e-1c61-4d1e-ab5c-0cbd4de80f57)  
  
아래 API들의 코드듣 왼쪽부터 controller - service - 필요시, repository 또는 관련 메서드 순이다.  
  
#### (1) 과일 정보 저장
  
![image](https://github.com/upqnu/library/assets/101033614/51e6804f-def3-4173-95a3-00421cc8c149)  
  
#### (2) 과일 판매 기록
  
![image](https://github.com/upqnu/library/assets/101033614/726654d6-ffb5-459c-8195-d9cfd79aea37)  
  
#### (3) 과일별 판매,미판매 금액 합계
  
findAll 메서드를 통해 DB의 모든 과일 정보를 가져와서 판매-미판매 금액을 보고 싶은 과일의 레코드만 따로 뽑아낸 후 각각의 합계 금액을 반환한다.  
![image](https://github.com/upqnu/library/assets/101033614/330667d6-0703-475e-ba36-36cd384ca766)  
  
#### (4) 판매된 과일의 갯수
  
모든 과일 정보를 가져와서 @RequestParam으로 입력된 과일 이름과 일치하는 레코드만 따로 뽑아낸 후 판매된 과일의 갯수만 반환한다.  
![image](https://github.com/upqnu/library/assets/101033614/ae748a45-eaff-43f1-b9d7-2475de2eb74f)  
  
#### (5) 판매되지 않은 특정 금액 이상 혹은 특점 금액 이하의 과일 목록
  
모든 과일 정보를 가져와서 @RequestParam으로 입력된 과일 이름과 일치하는 레코드만 따로 뽑아낸 후, 미판매 레코드에서 입력된 금액 이상 또는 이하의 가격인 것만 반환한다.  
![image](https://github.com/upqnu/library/assets/101033614/889e90af-9e13-41da-b0f6-585a9bdc0175)  
  
#### (6) 모든 과일 리스트
  
![image](https://github.com/upqnu/library/assets/101033614/479df42d-847a-4e52-8b38-33040ae25f2c)  
  
#### (7) 과일 정보 삭제
  
@RequestParam으로 입력되는 id, 과일 이름이 모두 맞게 매칭된 경우에만 해당 과일 입고정보를 삭제할 수 있다. (과일 이름만 입력해서 해당 과일의 모든 입고정보를 삭제하는 것은 비현실적이라고 생각했음)  
![image](https://github.com/upqnu/library/assets/101033614/044d2ce5-a165-4ea9-b124-01409afdcf8d)  
  
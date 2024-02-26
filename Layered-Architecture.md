## Layered Architecture
  
이전의 과제를 Controller - Service - Repository의 Layered Architecture로 나눠서 리팩토링하는 과제를 받았다.  
이미 이전 과제의 API를 FruitController 클래스에서 만들었기 때문에 Service, Repository 클래스에 각각 비즈니스 로직과 DB와의 통신을 분리했다.  
  
### [1. Service 클래스 만으로 리팩토링 - 2일차 과제 대상]
  
아래 화면 캡처의 왼편은 Controller에 미리 작성되어 있던 API인데, service 클래스에서 대부분의 로직을 가져가면서 필요없는 부분을 주석처리하였다.  
오른편이 새롭게 생성한 Service 클래스의 비즈니스 로직이다.  
  
  
![image](https://github.com/upqnu/library/assets/101033614/cea485fc-c9c9-41b9-a7c5-79c242c368e7)  
  
### [2. Service 및 Repository 클래스로 리팩토링 - 4일차 과제 대상]
  
```JdbcTemplate```을 Controller -> Service -> Repository순으로 메서드의 파라미터로 넘겨주게 되었는데,  
사실 ```JdbcTemplate```은 Repository에만 사용하므로, 아래 캡처와 같이 Controller - Service - Repository의 생성자가 ```JdbcTemplate```을 받도록 먼저 코드를 수정했다.  
  
  
![image](https://github.com/upqnu/library/assets/101033614/fc3e0201-cf18-4339-8440-d51ccb2c5efa)  
  
#### [1. 과일정보 저장(POST)]
  
강의에서 리팩토링 과정이 너무 잘 설명되어 있어 그대로 따라서 진행했다. 일단 Controller에서 대부분의 로직을 Service로 가져간다. 더 이상 필요 없는 부분은 아래와 같이 주석처리하였다.  
  
  
![image](https://github.com/upqnu/library/assets/101033614/c07489c6-4fb1-48f4-b98f-d8d3d08b7f44)  
  
Service에서는 SQL로 처리할 부분을 Repository로 넘겨주고 해당 부분은 주석처리를 하였다.  
  
  
![image](https://github.com/upqnu/library/assets/101033614/283fbfdd-9e74-454d-9ae3-93ca99d7e213)  
  
Repository에서는 입력된 과일의 이름, 입고날짜, 가격을 SQL을 사용하여 DB에 저장한다. 최초로 Repository를 작성했을 때, saveFruitInfo 메서드의 반환타입을 FruitInfoResponse, 즉 요청에 대한 응답의 타입으로 지정했으나  
과일 정보가 DB에 잘 저장된다면 void 타입으로 반환해도 무방하다고 생각하고 메서드를 수정하였다.  
  
  
![image](https://github.com/upqnu/library/assets/101033614/baef53d4-cf7d-4af7-b65e-c38fe8126245)  
  
#### [2~3. 과일 판매 기록(PUT) / 과일별 판매,미판매 금액 합계(GET)]
  
위 1번 과일정보 저장(POST)과는 API의 목적이 다르다는 점만 빼고는 리팩토링하는 과정은 동일하다고 보면 된다.  
다만 각 API는 2번의 SQL 사용하는데, Repository에서는 SQL 1개별로 메서드 1개를 작성한 것만 다르다.  
(아래 왼편 캡처가 과일 판매 기록(PUT), 오른쪽이 과일별 판매,미판매 금액 합계(GET)이다)
  
  
![image](https://github.com/upqnu/library/assets/101033614/3535e832-528d-4c87-ac95-3b0bc1338eb5)  
  
---  
  
### [3. Repository 나누기]
  
우선 FruitRepository 인터페이스를 생성하고, 이전의 repository 클래스에서 구현했던 메서드의 구현부가 빠진 추상 메서드를 작성했다.  
    
<img width="696" alt="image" src="https://github.com/upqnu/library/assets/101033614/18e5a207-2e81-472c-b44a-493a24ce3ab1">  
  
  
FruitRepository 인터페이스를 구현한 FruitMySQLRepository, FruitMemoryRepository 클래스를 생성하고, 추상 메서드의 구현부는 이전과 동일하게 작성하였다.  
이것이 스프링 컨테이너가 2개의 리포지토리 클래스 중 하나를 선택하여 FruitService를 만들어주는 - 의존성 주입을 통한 제어의 역전이다.  
(FruitMySQLRepository 클래스에 @Primary를 설정하여 FruitMemoryRepository보다 우선 적용되도록 함. FruitMemoryRepository는 어떻게 다르게 구현할 지는 생각하지 않아서, FruitMySQLRepository와 거의 동일하게 작성하지 화면캡처는 생략)  
  
<img width="839" alt="image" src="https://github.com/upqnu/library/assets/101033614/30562015-c135-483b-8b39-7720359906cc">  
  
  
FruitRepository가 있어야 FruitService를 만들 수 있고, FruitService가 있어야 FruitController를 만들 수 있도록 아래와 같이 의존성을 주입받는 부분을 수정하였다.  
  
<img width="1474" alt="image" src="https://github.com/upqnu/library/assets/101033614/99c76b4a-1e14-47cb-ad07-9e250c280883">  
  
  
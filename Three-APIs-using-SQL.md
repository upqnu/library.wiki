과제 제출 시간을 불과 20분 남긴 상태라서 일단 과제 작성한 것을 화면 캡처로 공유하고~ 추후 각각에 대한 설명을 붙이겠다...고 했는데 설명을 붙였다.  
(갑작스럽게 스케쥴 생길 것을 대비해 ...과제는 미리 해놔야겠다는 TIL ...)  
  
***

  
### 과제 1 - 과일정보 저장
  
먼저 SQL에서 fruit 테이블을 생성했다.  
  
<img width="714" alt="image" src="https://github.com/upqnu/library/assets/101033614/2d59ef5c-ab27-46ff-8ad4-badfc6da5213">  
  
Request, Response에 필요한 Dto 클래스를 아래와 같이 생성했다.  
  
<img width="1471" alt="image" src="https://github.com/upqnu/library/assets/101033614/950eaab2-bf8d-429b-bb43-4327d7f6454b">  
  
입력된 과일의 이름, 입고일자, 가격을 fruit테이블에 저장하는 SQL문 작성 후 jdbcTemplate의 update 메서드를 사용하여 저장 완료, 이후 응답을 반환한다.  
  
<img width="1094" alt="image" src="https://github.com/upqnu/library/assets/101033614/489308bb-f660-4a30-80bc-44bc0f0c8c5f">  
  
아래와 같이 postman 테스트에 성공하였고, fruit 테이블에 입고된 과일정보를 입력하였다.  
  
<img width="1467" alt="image" src="https://github.com/upqnu/library/assets/101033614/de1b9b06-7c06-4725-a763-d91c0e25a158">  
  
---  
### 과제 2 - 과일 판매 기록
  
응답의 타입이 크게 상관없는 것으로 생각했다. 그래서 판매가 기록된 id를 응답하도록 작성하였다.  
  
jdbcTemplate.query의 첫번째 매개변수는 SQL문, 2번째는 RowMapper 인터페이스의 구현체, 3번째는 SQL placeholder - 즉, ?에 대입될 값이다.  
RowMapper는 (rs, rowNum) -> 0로, ResultSet에서 데이터를 가져와 객체로 매핑하는 역할을 한다. 이 경우, RowMapper는 실제로 아무런 데이터도 매핑하지 않고 0을 반환한다.  
.isEmpty()는 List를 반환한다. 따라서, isEmpty() 메소드는 해당 List가 비어있는지 - 즉 쿼리의 결과가 없는지 확인한다.  
정리하면, jdbcTemplate.query는 주어진 id값을 가진 레코드가 DB에 존재하는지를 확인하고, 존재하지 않으면 true - 존재하면 false를 반환한다.  
이는 boolean 타입의 inputtedId 변수에 저장되어 후속 로직에서 사용된다.  
  
<img width="1419" alt="image" src="https://github.com/upqnu/library/assets/101033614/96816140-f94a-4f2b-901c-23a5580b7372">  
  
<img width="1467" alt="image" src="https://github.com/upqnu/library/assets/101033614/6a71971f-7070-42ab-8dfd-e69f731aef76">  
  
아래와 같이 몇몇 입고된 과일은 판매되었다고 수정하였다.  
  
<img width="721" alt="image" src="https://github.com/upqnu/library/assets/101033614/6865ec8b-e780-4a31-9a97-d04718815a87">  
  
---  
### 과제 3 - 과일별 판매,미판매 합계금액 집계
  
jdbcTemplate.queryForObject 메서드는 첫번째 매개변수를 SQL문, 두번째는 SQL문 placeholder - 즉, ?에 대입될 값, 세번째는 반환받을 결과의 타입으로 받는다.  
이 메서드는 query의 결과를 단일 객체로 반환받을 때 사용하는데, query의 결과가 Long타입인 price 합계이므로 Long타입으로 반환받는 것이다.  
  
<img width="1470" alt="image" src="https://github.com/upqnu/library/assets/101033614/69252486-e088-4a56-99db-ca48589ed68e">  
  
<img width="1463" alt="image" src="https://github.com/upqnu/library/assets/101033614/5c6af29c-c997-479e-af8e-5b674de24450">  
  
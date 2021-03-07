### ORM (Object Relational Mapping)

- 객체와 관계형 데이터베이스의 데이터를 자동으로 매핑해주는 것을 말함

    ⇒ 객체는 클래스이고, 관계형 데이터베이스는 테이블이므로 불일치함

    ⇒ ORM은 객체간의 관계를 바탕으로 SQL을 자동으로 생성하여 이런 불일치를 해결함

- 대표적인 ORM 오픈소스: Hibernate, JPA
- ORM은 SQL문이 아닌 RDB 데이터 그 자체와 매핑하기 때문에 SQL문을 직접 작성할 필요가 없음

    ⇒ 해당 객체와 필요한 SQL문을 알아서 만들어줌

### SQL Mapper

- Mybatis는 SQL Mapper를 지원해주는 프레임워크
- SQL 문을 직접 작성하여 객체와 데이터를 매핑함

    ⇒ SQL문을 이용하여 RDB에 접근, 데이터를 객체화 시켜줌

### JPA의 장단점

<장점>

1. RDB 종류에 상관없이 사용가능
2. 기본적인 CRUD 제공과 페이징 처리 등이 구현되어 있어 로직에만 신경쓸 수 있음
3. 테이블 생성, 변경 등 엔티티 관리가 편리함

<단점>

1. 연관관계에 대한 이해가 꼭 필요함
2. 잘못 코딩하면 성능 문제와 여러 문제가 발생할 수 있음

### Mybatis의 장단점

<장점>

1. SQL 쿼리를 직접 사용하므로 복잡한 조인, 튜닝 등을 좀더 수월하게 할 수 있음
2. SQL 세부적인 내용 변셩시 편리함
3. 동적 쿼리 사용시 JPA 보다 간편하게 구현 가능

<단점>

1. 데이터베이스 설정 변경 시 수정할 부분이 너무 많음
2. mapper 작성부터 인터페이스 설계까지 JPA보다 많은 설계와 파일이 필요함
3. 특정 DB에 종속적임

(참조)

[https://gmlwjd9405.github.io/2019/02/01/orm.html](https://gmlwjd9405.github.io/2019/02/01/orm.html)

[https://dreaming-soohyun.tistory.com/entry/JPA와-MyBatis의-차이-ORM과-SQL-Mapper?category=819762](https://dreaming-soohyun.tistory.com/entry/JPA%EC%99%80-MyBatis%EC%9D%98-%EC%B0%A8%EC%9D%B4-ORM%EA%B3%BC-SQL-Mapper?category=819762)
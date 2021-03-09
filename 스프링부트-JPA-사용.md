### 의존성 등록

gradle에 

"org.springframework.boot:spring-boot-stater-data-jpa"

의존성 등록

### Entity 클래스 생성

- @Entity : 테이블과 연결될 클래스임을 나타냄
- 기본값으로 카멜케이스 이름을 '_'로 테이블 이름을 매핑

    ⇒ USER_MANAGE = UserManage.java

- @id : 해당 테이블의 PK
- @Column : 테이블 칼럼, 굳이 선언하지 않아도 됨, 선언하는 경우는 기본값 외에 추가로 변경이 필요한 옵션이 있는 경우
- @Builder : 해당 클래스의 빌더 패턴 클래스를 생성
- Entity 클래스에선 절대 setter 함수를 만들지 않음

    ⇒  getter / setter 를 무작정 생성하면 클래스의 인스턴스 값들이 언제 변경되는지 명확하게 알 수 없기 때문에...

### JpaRepository 생성

- DAO 역할을 하는 DB Layer 접근자
- 인터페이스 생성 후 JpaRepository<Entity Class, PK 타입>를 상속하면 기본적인 CRUD가 자동으로 생성됨

    ⇒ ex> public interface MainRepository extends JpaRepository<MainEntity, Long>{}

- @Repository 어노테이션을 추가할 필요가 없다.
- Entity 클래스와 Entity Repository 클래스는 함께 위치해야 한다.


(참조)

[https://velog.io/@swchoi0329/Spring-Boot에서-JPA-사용하기](https://velog.io/@swchoi0329/Spring-Boot%EC%97%90%EC%84%9C-JPA-%EC%82%AC%EC%9A%A9%ED%95%98%EA%B8%B0)
# [Day 44]  LG CNS AM Inspire Camp 7기 TIL
작성일: 2026.12.23 (수) | 과목: AM(Application Modernization)기반의 MSA 기술 I

## 오늘 학습한 주제

- 아키텍처가 무엇이고 왜 처음에 잘 정해야 하는지
- 작은 서비스를 모놀리식으로 시작하는 이유
- 서비스가 커졌을 때 모놀리식에서 생기는 문제
- 스케일 업과 스케일 아웃
- SOA와 ESB, 그리고 MSA가 나오기까지의 과정
- SOA와 MSA의 차이
- 서비스를 나누는 기준
- MSA가 맞는 상황과 맞지 않는 상황, 얻는 것과 잃는 것
- 모놀리식 쇼핑몰에 주문 기능 구현하기

---

## 아키텍처란

아키텍처는 시스템을 어떤 구성 요소로 나누고, 그 사이의 관계를 어떻게 맺을지 정하는 설계 구조다. 

- 무엇을 한 덩어리로 묶을지
- DB를 어떻게 구성할지
- 각 서비스가 서로의 데이터를 어떻게 가져올지
- 
정해야 한다

아키텍처는 한번 정하면 바꾸기가 어렵다. 예를 들어 운영 중에 DB를 나누려면 데이터를 옮겨야 하는데, 옮기는 동안에도 새 데이터가 계속 쌓인다. DB를 나눠야 할 정도면 이미 규모가 큰 서비스일 테니 더 까다롭다. 그래서 처음에 잘 고르고, 나중에 바뀔 수 있다는 것까지 생각해서 설계해야 한다.

## 앞으로 만들 서비스는 쇼핑몰

17일 동안 쇼핑몰 하나를 만들고, 상황이 바뀔 때마다 서비스를 쪼개고 붙이면서 키워 나간다. 기본 도메인은 회원, 상품, 주문이고 여기에 결제 같은 기능이 붙을 수 있다.

쇼핑몰을 고른 이유는 세 가지다.

- 다들 써본 적이 있어서 도메인을 이해하기 쉽다.
- 도메인마다 성격이 다르다. 상품은 조회가 많고, 주문은 한정판 판매처럼 특정 순간에 트래픽이 몰리고, 회원 정보는 가입한 뒤로 잘 바뀌지 않는다.
- MSA에서 겪는 어려운 문제가 거의 다 나온다. 주문이 들어오면 재고도 같이 줄어야 하는데 서로 다른 서비스라면 정합성을 맞춰야 하고, 중간에 실패하면 앞에서 한 일을 되돌려야 한다.

## 처음에는 모놀리식으로 시작한다

가정한 상황은 이렇다. 개발자가 3명인 작은 회사이고, 석 달 뒤에 쇼핑몰을 열어야 한다. 뭐가 팔릴지, 손님이 얼마나 올지 전혀 모른다. 돈도 넉넉하지 않고, 빨리 만들어서 빨리 고쳐야 한다.

이럴 때는 서버 한 대에 회원, 상품, 주문을 다 넣고 DB도 하나만 두는 구조가 맞다.

도메인이 딱 나눠져 보이는데도 처음부터 MSA로 하지 않는 이유는 다음과 같다.

- 어떤 기능에 사용자가 몰릴지 모르니 어디를 떼어내야 할지 알 수 없다.
- 서버를 여러 개로 나누면 유지비가 더 든다.
- 적은 인원으로 여러 서비스를 관리하기 힘들다. MSA는 팀끼리 서로의 코드를 몰라도 API 명세만 보고 일할 수 있는 게 장점인데, 3명이면 그럴 필요가 없다.
- MSA가 풀어 주는 문제가 아직 생기지 않았다.

큰 서비스들도 대부분 모놀리식으로 시작해서, 커진 다음에 필요한 부분부터 떼어냈다고 한다.

## 서비스가 잘되면 생기는 문제

사용자가 갑자기 10배로 늘었다고 해 보자. 회원 쪽은 가입이나 로그인을 자주 하지 않으니 부담이 적고, 상품은 조회가 대부분이다. 문제는 결제까지 이어지는 주문 쪽이다. 트래픽도 몰리고 정합성도 중요하다.

이때 모놀리식에서는 이런 문제가 생긴다.

- 한 줄만 고쳐도 전체를 다시 빌드하고 배포해야 한다. 서비스가 커질수록 이 시간이 길어진다.
- 주문만 바쁜데 주문만 늘릴 수가 없다. 필요 없는 부분까지 같이 늘려야 해서 자원이 낭비된다.
- 한 곳에서 난 장애가 서비스 전체를 멈추게 할 수 있다.
- 개발자가 늘어나면 한 코드에서 여러 명이 작업하게 되어 충돌이 잦아지고, 배포할 때마다 서로 조율해야 한다.

## 감당할 수 있는 규모를 키우는 방법

### 스케일 업

서버 한 대의 CPU나 메모리를 늘려서 성능 자체를 키우는 방식이다. 코드를 고치지 않아도 되고 돈만 쓰면 된다. 대신 하드웨어 사양에 한계가 있고, 올라갈수록 비용이 크게 뛴다. 여전히 한 대뿐이라 그 서버가 죽으면 서비스 전체가 멈춘다.

### 스케일 아웃

같은 애플리케이션을 여러 서버에 띄우고, 앞에 로드 밸런서를 둬서 요청을 나눠 보내는 방식이다. 한 대가 죽어도 나머지가 요청을 받을 수 있다.

그래도 남는 문제가 있다.

- DB는 여전히 하나라서 병목과 부하가 DB로 몰린다.
- 재고가 1개 남았는데 서로 다른 서버에서 주문 두 건이 다 성공해 버리는 식으로 정합성이 깨질 수 있다.
- 일부 기능만 늘릴 수 없고 전체가 통째로 복제된다.

| 구분 | 스케일 업 | 스케일 아웃 |
|---|---|---|
| 방법 | 서버 한 대를 더 좋게 | 서버 여러 대로 분산 |
| 코드 수정 없이 가능한지 | O | 분산 환경을 고려해야 함 |
| 한 대가 죽어도 버티는지 | X | O |
| 필요한 기능만 늘릴 수 있는지 | X | X |
| 주로 걸리는 한계 | 사양과 비용 | DB 병목, 정합성 |

## MSA가 나오기까지

모놀리식에서 MSA로 한 번에 넘어간 게 아니라, 앞 단계의 문제를 풀려다가 다음 단계가 나온 흐름이었다.

| 시기 | 있었던 일 |
|---|---|
| 1990년대 | 인터넷 사용자가 많지 않아서 모놀리식으로 충분했다. 필요하면 스케일 업을 했다. |
| 2000년대 초반 | 인터넷이 대중화되면서 사용자가 늘었다. 스케일 아웃과 분산 서버 문제를 푸는 기술들이 나왔다. |
| 2000년대 | 큰 조직에서 중복되는 기능을 묶으려고 SOA와 ESB가 나왔다. 아마존의 사내 서비스 지침도 이 시기에 나왔다. |
| 2010년대 | 마이크로서비스라는 말이 쓰이기 시작했고, 2014년에 마틴 파울러와 제임스 루이스가 개념을 정리했다. 2015년쯤 스프링 클라우드와 쿠버네티스가 나왔다. |
| 2020년대 | MSA가 대중화됐고, 한편으로는 모듈형 모놀리식도 다시 주목받고 있다. |

모놀리식은 하나의 돌덩어리라는 뜻에서 온 말이다. 모든 기능이 한 애플리케이션에 들어 있는 구조를 가리킨다. 처음부터 이렇게 부른 게 아니라, 마이크로서비스를 설명하면서 그 반대쪽 구조를 부르는 이름으로 자리 잡았다고 배웠다.

### SOA와 ESB

SOA는 Service Oriented Architecture의 줄임말이다. 큰 회사에서는 인사, 회계, 영업, 물류 같은 부서마다 시스템이 따로 있는데, 고객 조회처럼 똑같은 기능이 시스템마다 중복해서 들어가 있었다. 이런 공통 기능을 하나의 서비스로 떼어내서 같이 쓰자는 게 SOA다.

ESB는 그 서비스들을 가운데에서 연결하고 관리하는 시스템이다. 하는 일이 꽤 많다.

- 요청을 알맞은 곳으로 보내는 라우팅
- 시스템마다 다른 데이터 형식 변환
- HTTP 요청을 메시지나 파일 전송으로 바꾸는 식의 프로토콜 변환
- 전체 흐름 제어

문제는 역할이 ESB에 너무 몰렸다는 점이다. ESB가 병목이 됐고, ESB가 죽으면 연결된 시스템이 전부 멈췄다. 스케일 업에서 봤던 한 대가 죽으면 다 죽는 문제가 다시 나타난 셈이다.

### 아마존의 서비스 지침

MSA의 실질적인 출발점으로 볼 수 있다고 한다. 주요 내용은 이렇다.

- 다른 팀의 DB를 직접 읽지 않는다.
- 다른 팀이 안에서 어떻게 일하는지는 몰라도 된다.
- 서비스를 만든 팀이 운영까지 맡는다.

이때는 아직 마이크로서비스라는 말을 쓰지 않았다. 이후에 DDD 개념이 더해지고, 운영 방법은 넷플릭스 같은 곳에서 채워지면서 지금의 모습이 됐다.

## MSA란

한 시스템을 비즈니스 기능 단위의 작은 서비스로 나누고, 각자 따로 배포하고 각자 데이터를 갖게 하는 구조다. 각 서비스가 독립된 하나의 서비스라서, 우리가 검색 사이트에 검색해서 결과를 받아 오듯이 다른 서비스에 요청을 보내 데이터를 받아 온다고 생각하면 이해하기 쉽다.

정해진 요청과 응답 형식만 지키면 안에서 어떻게 처리하는지는 팀 자유다. 그래서 주문은 자바, 상품은 파이썬, 회원은 노드로 만들어도 된다. 한번 나눈 서비스를 더 나눌 수도 있다. 주문에서도 한정판 판매나 예약 주문은 일반 주문과 트래픽 양상이 다르니 따로 떼어낼 수 있다.

### SOA와 MSA의 차이

둘 다 서비스를 나눈다는 점은 비슷하지만 목적이 다르다.

| 구분 | SOA | MSA |
|---|---|---|
| 목적 | 여러 시스템의 통합과 재사용 | 독립적인 배포와 확장 |
| 서비스 크기 | 공통 기능을 묶어서 큰 편 | 비즈니스 기능 단위로 작게 |
| 통신 | 가운데 있는 ESB가 흐름을 제어 | 서비스끼리 직접 요청하거나 여러 방식으로 통신 |
| 데이터 | 공통 서비스는 DB를 같이 쓰고, 부서별 DB가 따로 있기도 함 | 서비스마다 자기 DB를 갖는 게 기본 |
| 표준 | 중앙에서 정한 표준이 중요 | 약속한 형식만 지키면 팀 자율 |
| 주로 쓰는 곳 | 금융, 공공, 대기업 내부 시스템 | 사용자가 많은 외부 서비스 |

SOA는 옛날 방식이라 사라진 줄 알았는데, 가운데에서 전부 통제하기 때문에 정합성 면에서 유리해서 금융이나 공공 쪽 업무 시스템에서는 지금도 많이 쓴다고 한다. 잘 돌아가는 시스템을 위험을 안고 바꿀 이유가 적은 것도 있다.

## 서비스를 나누는 기준

- 비즈니스 경계로 나눈다. 회원, 상품, 주문처럼 기능 단위로 나누는 것이고, 이 경계를 바운디드 컨텍스트라고 한다.
- 따로 배포해도 문제가 없는지 본다. 회원에 프로필 사진 기능을 추가해도 상품이나 주문에는 영향이 없으니 나눌 수 있다.
- 자기만의 데이터를 갖는지 본다. 주문은 회원과 상품에 어느 정도 기대지만, 회원 id와 상품 id만 알고 있으면 된다.

경계가 항상 깔끔하게 떨어지지는 않는다. 예를 들어 회원이 구매한 상품 목록은 어느 서비스가 맡아야 할지 애매하다. 이런 부분은 나누기 전에 미리 따져 봐야 한다.

## MSA가 맞는 상황과 맞지 않는 상황

| 상황 | MSA가 맞는지 |
|---|---|
| 기능마다 사용량이 크게 다르다 | O |
| 기능마다 바뀌는 속도가 다르다 | O |
| 개발자가 많아서 역할을 나눠 일해야 한다 | O |
| 자동 배포와 모니터링을 할 역량이 있다 | O |
| 기능 사이의 경계가 모호하다 | X |
| 팀이 작다 | X |
| 여러 데이터를 한 번에 정확히 맞춰야 한다 | X |

기능들이 다 같이 바빠진다면 그냥 스케일 아웃을 하면 된다. 주문만 따로 늘리고 싶은 것처럼 사용량 차이가 클 때 MSA가 의미가 있다.

경계가 모호한 예로는 게임이 나왔다. 아이템과 스킬이 둘 다 이펙트를 쓰는데, 이펙트를 어느 쪽에 둬야 할지 정하기 어렵다.

## MSA로 얻는 것과 잃는 것

| 얻는 것 | 잃는 것 |
|---|---|
| 서비스마다 따로 배포하고 늘릴 수 있다 | 어떤 서비스가 어디에 몇 개 떠 있는지 알기 어렵다 |
| 서비스마다 원하는 기술을 쓸 수 있다 | 공통 설정이나 API 키가 여러 서버에 중복되고, 보안 문제로 이어질 수 있다 |
| 서비스마다 자기 DB를 갖는다 | 조인 한 번이면 되던 일이 어려워지고, 데이터를 중복 저장하기도 한다 |
| 한 서비스가 죽어도 나머지는 살아 있다 | 요청이 중간에 실패했을 때 한 번에 롤백되지 않는다 |
| 팀이 자율적으로 움직인다 | 전체 흐름을 아는 사람이 없어진다 |
| 작은 단위로 자주 배포할 수 있다 | 관리할 서버와 로그, 모니터링 대상이 많아진다 |

데이터를 중복 저장하는 예로는 배송이 있다. 배송에는 회원 이름만 있으면 되는데 매번 회원 서비스에 요청하기는 번거로우니, 배송 DB에도 이름을 저장해 두는 식이다.

롤백 문제도 중요하다. 모놀리식에서는 `@Transactional`을 붙이면 중간에 실패했을 때 전체가 되돌아간다. MSA에서는 다른 서비스의 DB까지 한꺼번에 되돌릴 수 없어서, 이미 처리한 일을 취소하는 요청을 따로 보내야 한다. 이걸 보상 트랜잭션이라고 한다.

## 실제로는 섞어 쓰고 단계적으로 바꾼다

- 금융이나 공공처럼 정확성이 최우선인 곳은 SOA와 ESB를 많이 쓴다.
- 사용자가 많지 않은 내부 시스템이나 프로토타입은 모놀리식으로 만드는 경우가 많다.
- 사용자가 많고 기능을 계속 붙여야 하는 큰 서비스는 MSA를 많이 쓴다.

수업에서도 모놀리식으로 시작해서 트래픽이 몰리는 부분을 먼저 떼어내고, 더 커지면 또 떼어내는 순서로 간다. MSA는 목표가 아니라 상황에 따라 고르는 선택지다.

---

## 실습: 모놀리식 쇼핑몰에 주문 기능 만들기

회원과 상품 기능은 완성돼 있고, 주문만 뼈대가 있는 상태에서 시작했다. 

패키지는 `common`, `member`, `product`, `order`로 도메인별로 나뉘어 있다. 주문 요청은 아래 순서로 처리된다.

`OrderController` → `OrderService` → `OrderRepository` → DB

### 상품 엔티티 먼저 읽어 보기

주문을 만들기 전에 이미 완성된 `Product`를 먼저 봤다.

- `@Entity`는 클래스를 DB 테이블과 연결한다.
- `@NoArgsConstructor(access = AccessLevel.PROTECTED)`는 JPA가 쓸 빈 생성자를 만들면서, 다른 패키지에서 `new Product()`를 함부로 못 쓰게 막는다.
- 객체는 `of`라는 정적 메서드로 만든다. `id`는 DB가 매기니까 받지 않는다.
- setter가 없다. 재고는 `decreaseStock`으로만 줄일 수 있어서 재고 부족 검사를 꼭 거치게 된다.

<details>
<summary>Product.java 코드 보기</summary>

```java
@Entity
@Table(name = "products")
@Getter
@NoArgsConstructor(access = AccessLevel.PROTECTED)
public class Product {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String name;

    @Column(nullable = false)
    private int price;

    @Column(nullable = false)
    private int stock;

    public static Product of(String name, int price, int stock) {
        Product product = new Product();
        product.name = name;
        product.price = price;
        product.stock = stock;
        return product;
    }

    public void decreaseStock(int quantity) {
        if (stock < quantity) {
            throw new BusinessException("재고가 부족합니다");
        }
        stock -= quantity;
    }
}
```

</details>

### 주문 엔티티

주문에는 누가, 무엇을, 몇 개 샀는지와 총액, 주문 시각이 들어간다.

- 회원 한 명이 주문을 여러 번 할 수 있고 상품 하나도 여러 주문에 들어갈 수 있다. 주문 입장에서는 둘 다 다대일이라 `@ManyToOne`을 쓴다.
- `FetchType.LAZY`는 지연 로딩이다. 회원이나 상품 정보를 실제로 쓸 때 DB에서 가져온다.
- `@JoinColumn`으로 주문 테이블에 `member_id`, `product_id` 컬럼을 만들어 연결한다.
- `@Column(name = "total_price")`처럼 컬럼 이름을 직접 적었다. 자바 필드는 `totalPrice`, DB 컬럼은 `total_price`로 표기 방식이 다르다는 게 코드에서 바로 보인다.
- `order`는 SQL 예약어라서 테이블 이름을 `orders`로 했다.
- 총액은 밖에서 받지 않고 `of` 안에서 상품 가격과 수량을 곱해 구한다. 그래야 가격과 안 맞는 총액이 들어가지 않는다.

<details>
<summary>Order.java 코드 보기</summary>

```java
@Entity
@Table(name = "orders")
@Getter
@NoArgsConstructor(access = AccessLevel.PROTECTED)
public class Order {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "member_id", nullable = false)
    private Member member;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "product_id", nullable = false)
    private Product product;

    @Column(name = "quantity", nullable = false)
    private int quantity;

    @Column(name = "total_price", nullable = false)
    private int totalPrice;

    @Column(name = "created_at", nullable = false)
    private LocalDateTime createdAt;

    public static Order of(Member member, Product product, int quantity) {
        Order order = new Order();
        order.member = member;
        order.product = product;
        order.quantity = quantity;
        order.totalPrice = product.getPrice() * quantity;
        order.createdAt = LocalDateTime.now();
        return order;
    }
}
```

</details>

### 주문 리포지토리

Spring Data JPA는 메서드 이름을 읽어서 쿼리를 만들어 준다. `findByMemberId`라고 선언만 하면 `Order`의 `member` 안에 있는 `id`로 주문을 찾는다. 이름을 기준으로 만들기 때문에 엔티티의 필드 이름과 맞아야 한다.

`save`나 `findById` 같은 기본 메서드는 `JpaRepository`에 이미 있어서 따로 만들지 않아도 된다.

<details>
<summary>OrderRepository.java 코드 보기</summary>

```java
public interface OrderRepository extends JpaRepository<Order, Long> {

    List<Order> findByMemberId(Long memberId);
}
```

</details>

### 주문 응답 DTO

엔티티를 그대로 응답으로 보내지 않고 필요한 값만 골라서 `OrderResponse`에 옮겨 담는다. `Order` 안에는 회원과 상품이 통째로 연결돼 있어서, 그대로 내보내면 필요 없는 회원 정보까지 나갈 수 있고 지연 로딩 때문에 JSON으로 바꾸다가 오류가 날 수도 있다.

`record`는 값을 담기만 하는 클래스를 짧게 쓰는 문법이다. 괄호 안에 항목을 적으면 필드와 생성자가 자동으로 만들어진다.

<details>
<summary>OrderResponse.java 코드 보기</summary>

```java
public record OrderResponse(
        Long id,
        Long memberId,
        Long productId,
        String productName,
        int quantity,
        int totalPrice,
        LocalDateTime createdAt) {

    public static OrderResponse from(Order order) {
        return new OrderResponse(
                order.getId(),
                order.getMember().getId(),
                order.getProduct().getId(),
                order.getProduct().getName(),
                order.getQuantity(),
                order.getTotalPrice(),
                order.getCreatedAt());
    }
}
```

</details>

### 주문 서비스

주문 생성은 회원 확인 → 상품 확인 → 처리 시간 흉내 → 재고 차감 → 주문 저장 순서로 진행된다.

- 회원이나 상품이 없으면 `orElseThrow`로 `NotFoundException`을 던진다.
- `@Transactional`을 붙여서 전체를 한 트랜잭션으로 묶었다. 재고를 줄인 뒤에 주문 저장이 실패하면 줄인 재고도 같이 되돌아간다.
- `product`를 다시 `save`하지 않아도 된다. 트랜잭션이 끝날 때 JPA가 바뀐 재고를 알아채고 DB에 반영한다.
- 조회 메서드에는 `@Transactional(readOnly = true)`를 붙여서 읽기만 한다는 걸 나타냈다.
- `simulateProcessingTime`은 결제 확인처럼 시간이 걸리는 일을 0.2초 기다리는 것으로 흉내 낸 메서드다. 부하 실습에서 이 시간이 쌓인다.

<details>
<summary>OrderService.java 코드 보기</summary>

```java
@Service
@RequiredArgsConstructor
public class OrderService {

    private final MemberRepository memberRepository;
    private final ProductRepository productRepository;
    private final OrderRepository orderRepository;

    @Transactional
    public OrderResponse create(OrderRequest req) {
        var member = memberRepository.findById(req.memberId())
                .orElseThrow(() -> new NotFoundException("회원이 없습니다"));
        var product = productRepository.findById(req.productId())
                .orElseThrow(() -> new NotFoundException("상품이 없습니다"));
        simulateProcessingTime();
        product.decreaseStock(req.quantity());
        var order = Order.of(member, product, req.quantity());
        orderRepository.save(order);
        return OrderResponse.from(order);
    }

    @Transactional(readOnly = true)
    public List<OrderResponse> listByMember(Long memberId) {
        return orderRepository.findByMemberId(memberId).stream()
                .map(OrderResponse::from)
                .toList();
    }

    private void simulateProcessingTime() {
        try {
            Thread.sleep(200);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }
}
```

</details>

### 주문 컨트롤러

- `POST /orders`는 주문을 만들고 201로 응답한다.
- `GET /orders?memberId=1`은 회원별 주문 목록을 돌려준다.
- `@Valid`를 붙여야 `OrderRequest`에 적어 둔 검증 규칙이 실제로 동작한다. 검증이 없으면 수량에 음수를 넣었을 때 재고가 오히려 늘어날 수도 있다.

<details>
<summary>OrderController.java 코드 보기</summary>

```java
@RestController
@RequestMapping("/orders")
@RequiredArgsConstructor
public class OrderController {

    private final OrderService orderService;

    @PostMapping
    public ResponseEntity<OrderResponse> create(@Valid @RequestBody OrderRequest req) {
        var response = orderService.create(req);
        return ResponseEntity.status(201).body(response);
    }

    @GetMapping
    public List<OrderResponse> listByMember(@RequestParam Long memberId) {
        return orderService.listByMember(memberId);
    }
}
```

</details>

### 동작 확인 기준

`requests.http`에서 요청을 보내 확인한다.

| 요청 | 나와야 하는 결과 |
|---|---|
| 정상 주문 | 201 응답 |
| 주문 후 상품 조회 | 주문한 수량만큼 재고 감소 |
| 재고보다 많은 수량 주문 | 재고 부족 오류 |
| 없는 회원으로 주문 | 회원이 없다는 오류 |
| 회원별 주문 조회 | 200과 주문 목록 |

### 부하 실습에서 보려는 것

주문 기능을 만든 다음에는 주문에만 부하를 줘 보는 실습이 이어진다. 앞에서 배운 모놀리식의 문제를 직접 확인하고, 서비스를 어떻게 쪼갤지 정할 근거를 만드는 과정이다.

- 상품에 원산지 항목 하나만 추가해도 전체를 다시 빌드하고 다시 띄워야 한다.
- 주문 요청이 몰리면 상관없는 상품 조회까지 느려진다.
- 포트 8090으로 하나를 더 띄우면 주문만 늘어나는 게 아니라 회원과 상품까지 통째로 복제된다.

<details>
<summary>부하 실습 명령어 보기</summary>

```powershell
# 터미널 1: 주문 요청만 한꺼번에 보내기
.\scripts\load-orders.ps1

# 터미널 2: 부하 전과 부하 중에 상품 목록 조회 시간 재기
.\scripts\measure-products.ps1

# 터미널 3: 포트를 바꿔서 하나 더 띄우기
.\gradlew.bat bootRun --args='--server.port=8090'
```

</details>

---

#LGCNS #LGCNS7기 #LGCNS7기TIL #내일배움카드 #K-DT

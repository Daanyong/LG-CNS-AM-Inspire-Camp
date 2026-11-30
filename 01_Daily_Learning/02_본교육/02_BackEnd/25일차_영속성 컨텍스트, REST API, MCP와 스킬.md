# [Day 24]  LG CNS AM Inspire Camp 7기 TIL
작성일: 2026.11.30 (월) | 과목: AI 서비스 개발을 위한 백엔드

## 오늘 학습한 주제

- 영속성 컨텍스트 보조 설명 (엔티티 매니저, 생명주기, 1차 캐시, 변경 감지)
- 컨트롤러와 서비스에서 업데이트 방식이 다른 이유, save 때 쿼리가 두 번 나가는 이유
- REST API 개념, SSR과 CSR, HTTP 메서드, 무상태
- `@RestController`, `@RequestBody`, Jackson 변환
- 생성자 주입과 `@RequiredArgsConstructor`
- User CRUD REST API 만들기와 Postman 테스트
- HTTP 상태 코드
- 사용자 정의 예외와 `@RestControllerAdvice` 전역 예외 처리
- 경로 변수 매핑 모호성 문제
- Context7 MCP, Playwright MCP, npm과 npx 차이
- 스킬 개념과 Karpathy 가이드라인 스킬 적용

---

## 1. 영속성 컨텍스트

### 엔티티 매니저 팩토리와 엔티티 매니저

- 스프링 부트가 엔티티 매니저 팩토리를 자동으로 만들어 준다. 실행 로그에 초기화 메시지가 나온다.
- 팩토리는 애플리케이션 전체에서 하나만 만들어 공유한다. 만드는 비용이 크고 스레드에 안전하다.
- 엔티티 매니저는 요청이나 트랜잭션마다 하나씩 만들고 공유하면 안 된다.
- 하이버네이트를 직접 쓰면 팩토리 생성, 매니저 생성, 트랜잭션 시작, 커밋이나 롤백, 종료를 다 직접 해야 하는데 스프링 데이터 JPA와 `@Transactional` 이 대신 해준다.

### 영속성 컨텍스트 구조

- 엔티티 매니저를 만들면 같이 생기는 논리적인 개념이다. 구현은 하이버네이트가 하고, 힙 메모리에 있는 일반 객체들의 묶음이다.
- 안에 들어 있는 것들
  - 1차 캐시: PK를 키로 엔티티를 맵으로 저장
  - 스냅샷: 컨텍스트에 들어올 때 찍어두는 복사본
  - 쓰기 지연 SQL 저장소: 보낼 쿼리를 모아두는 큐
- 스냅샷까지 들고 있어서 엔티티가 많으면 메모리를 많이 쓴다.

### 엔티티 생명주기

- 비영속: 그냥 자바 객체. 값을 바꿔도 DB와 상관없다.
- 영속: 컨텍스트에서 관리되는 상태. `persist` 나 `find` 로 조회하면 된다. 변경 감지 같은 기능이 이때부터 동작한다.
- 준영속: 컨텍스트에서 분리된 상태. `detach`, `clear`, `close` 로 되고 `merge` 로 다시 영속이 된다. 변경 감지가 안 되고 지연 로딩도 안 돼서 LazyInitializationException 이 날 수 있다.
- 삭제: `remove` 하면 삭제 예약 상태가 되고 실제 DELETE 는 flush 때 나간다.

### 1차 캐시와 변경 감지

- `find` 를 하면 1차 캐시에서 먼저 찾고, 없으면 DB에서 조회해서 캐시에 저장한다. 같은 트랜잭션에서 같은 id 로 또 조회하면 SQL 이 안 나가고 같은 객체를 돌려준다.
- 변경 감지는 커밋 때 flush 가 호출되고, 엔티티와 스냅샷을 비교해서 달라진 게 있으면 UPDATE 를 쓰기 지연 저장소에 넣었다가 DB로 보내는 방식이다. 값이 같으면 UPDATE 가 안 나간다. 금요일 테스트에서 같은 이름으로 했을 때 쿼리가 안 나갔던 이유다.
- 영속 상태에서만 동작한다.

### 컨트롤러와 서비스의 차이, save 쿼리 두 번

- 서비스에 `@Transactional` 을 걸면 안에서 조회한 엔티티가 영속 상태라 setter 만 불러도 UPDATE 가 나간다.
- 컨트롤러에서 레포지토리를 바로 부르면 조회한 엔티티가 준영속이라 setter 후에 `save` 를 꼭 불러야 한다.
- 트랜잭션 없이 조회하고 `save` 를 부르면 SELECT 가 두 번 나간다. id 가 있으면 `save` 가 내부에서 `merge` 를 부르는데, `merge` 가 PK로 DB를 한 번 더 조회하기 때문이다. `@DynamicUpdate` 덕분에 UPDATE 는 바뀐 컬럼만 나간다.
- 오늘은 1차로 컨트롤러 + 레포지토리 + 엔티티로 만들고, 2차에서 서비스와 DTO를 붙이는 순서로 간다.

---

## 2. REST API 개념

- API는 프로그램끼리 데이터를 주고받는 규격이고, REST는 HTTP에 맞게 자원을 공개하는 아키텍처다. 언어에 상관없이 JSON 같은 표준 포맷으로 주고받는다. 예전에는 SOAP과 XML이라 복잡했다.
- SSR은 서버가 HTML 을 다 그려서 주는 방식이고, CSR은 서버가 JSON 데이터만 주고 클라이언트가 화면을 그리는 방식이다. 그래서 자바스크립트 역할이 커졌고 React 같은 게 나왔다. 
- URI는 동사보다 명사로 설계한다.
- HTTP 메서드는 GET 조회, POST 등록, PUT 전체 수정, PATCH 부분 수정, DELETE 삭제다. 삭제를 GET 으로 하면 CSRF 방어가 무력화돼서 절대 안 된다.
- HTTP는 연결을 끊는 무상태 프로토콜이라 쿠키와 세션 같은 보조 수단이 필요했다. REST API는 상태를 안 가지는 게 원칙이라 세션 대신 토큰으로 인증한다.
- HATEOAS는 응답에 데이터와 함께 관련 링크도 같이 주는 방식이다.

---

## 3. 스프링에서 REST API 만들기

- `@RestController` 는 `@Controller` 와 `@ResponseBody` 를 합친 것이다.
- 자바 객체를 JSON 으로 바꾸는 직렬화, JSON 을 객체로 바꾸는 역직렬화는 Jackson 이 한다. 스타터 웹에 의존성이 같이 들어 있다.
- 응답은 `@ResponseBody` 가 변환한 JSON 을 바디에 실어주고, 요청은 `@RequestBody` 가 JSON 을 객체로 바꿔서 인자에 넣어준다.
- `@PostMapping`, `@GetMapping` 같은 축약 매핑을 쓰고, 공통 경로는 클래스 위 `@RequestMapping("/api/users")` 에 한 번만 쓴다.

### 생성자 주입

- 필드에 `@Autowired` 를 쓰는 건 세터 주입 쪽이다. 생성자 주입은 테스트에서 가짜 객체를 넣기 쉽다.
- 필드를 `final` 로 두면 초기화를 빼먹었을 때 컴파일 에러가 난다.
- 필드가 늘 때마다 생성자를 고치는 게 귀찮으니까 롬복 `@RequiredArgsConstructor` 로 final 필드 생성자를 자동으로 만든다. `@Autowired` 도 생성자도 없는데 주입이 잘 되는 코드는 이 방식이다.

---

## 4. 실습: User REST API

<details>
<summary>UserEntity, UserRepository</summary>

```java
@Entity
@Table(name = "users")
@Getter @Setter
@DynamicUpdate
public class UserEntity {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable= false)
    private String name;

    @Column(unique = true, nullable= false)
    private String email;

    @Column(nullable = false, updatable = false)
    @CreationTimestamp
    private LocalDateTime createdAt;

}
```

```java
public interface UserRepository extends JpaRepository<UserEntity,Long> {
    Optional<UserEntity> findByEmail(String email);
    List<UserEntity> findByNameContaining(String name);
}
```

</details>

- 등록은 POST 에 `@RequestBody` 로 받아서 `save`, 목록은 GET 에 `findAll`, 단건 조회는 `/{id}` 에 `@PathVariable` 을 쓴다. URL은 문자열인데 `Long` 으로 받으면 알아서 변환해준다.
- 단건 조회는 `Optional` 의 `orElseThrow` 로 없으면 예외를 던진다.
- Postman 테스트에서 확인한 것
  - POST 로 등록할 때 Body 는 raw JSON 으로 보낸다.
  - GET 으로 잘못 보내면 405, Body 없이 보내면 400
  - 이메일 유니크 컬럼에 중복 등록하면 500. 이럴 땐 응답 말고 서버 로그를 봐야 한다.

<details>
<summary>UserRestController 등록, 목록, 단건 조회</summary>

```java
@RestController
@RequestMapping("/api/users")
@RequiredArgsConstructor
public class UserRestController {
    private final UserRepository userRepository;

    //Constructor Injection
//    public UserRestController(UserRepository userRepository) {
//        System.out.println("UserRepository 구현클래스명 = " + userRepository.getClass().getName());
//        this.userRepository = userRepository;
//    }

    //User 등록
    @PostMapping
    public UserEntity create(@RequestBody UserEntity user){
//        UserEntity savedUser = userRepository.save(user);
//        return savedUser;
        return userRepository.save(user);
    }

    //User 목록조회
    @GetMapping
    public List<UserEntity> getUsers(){
//        List<UserEntity> userEntityList = userRepository.findAll();
//        return userEntityList;
        return userRepository.findAll();
    }

    //Id(PK)로 User 조회
    @GetMapping("/{id}")
    public UserEntity getUserById(@PathVariable Long id){
        Optional<UserEntity> optionalUser = userRepository.findById(id);
        //orElseThrow(Supplier) T get() : () -> X
        // X extends Throwable
        UserEntity user = optionalUser.orElseThrow(
                () -> new BusinessException("User Not Found", HttpStatus.NOT_FOUND));
        return user;

        //return userRepository.findById(id)
        //           .orElseThrow(() -> new BusinessException("User Not Found", HttpStatus.NOT_FOUND));
    }
```

</details>

### 이메일 조회 경로 문제

- `/{id}` 와 `/{email}` 을 둘 다 만들면 Ambiguous handler methods 에러가 난다. URL은 다 문자열이라 타입으로 구분이 안 된다.
- 해결은 `/email/{email}` 처럼 단어를 붙이거나 `/{email}/` 처럼 뒤에 슬래시를 붙이는 것이다. 스프링 부트 3부터 슬래시 유무를 다르게 본다. 슬래시 없이 요청하면 `{id}` 쪽으로 들어가서 문자열을 `Long` 으로 바꾸다가 실패한다.

### 수정과 삭제

- 수정은 이름만 바뀌니까 PATCH 로 한다. 이메일로 조회하고 setter 로 이름을 바꾼 뒤 `save` 를 호출한다. 컨트롤러는 준영속이라 `save` 가 필수다.
- 삭제는 DELETE 로 한다. 응답 바디는 정해진 게 없고 클라이언트와 약속하기 나름이다.

<details>
<summary>이메일 조회, 수정, 삭제 코드</summary>

```java
    @GetMapping("/{email}/")
    public UserEntity getUserByEmail(@PathVariable String email){
        return userRepository.findByEmail(email)
                .orElseThrow(() -> new BusinessException("User Not Found", HttpStatus.NOT_FOUND));
    }


    @PatchMapping("/{email}/")
    public UserEntity updateUser(@PathVariable String email,@RequestBody UserEntity userDetail){
        UserEntity userByEmail = userRepository.findByEmail(email)
                .orElseThrow(() -> new BusinessException("User Not Found", HttpStatus.NOT_FOUND));
        // setter method 호출
        userByEmail.setName(userDetail.getName());
        return userRepository.save(userByEmail);
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<?> deleteUser(@PathVariable Long id) {
        UserEntity user = userRepository.findById(id)
                .orElseThrow(() -> new BusinessException("User Not Found", HttpStatus.NOT_FOUND));
        userRepository.delete(user);
        // userRepository.deleteById(id);

        // return ResponseEntity.ok(user);
        return ResponseEntity.ok("Id = " + id + " User가 삭제 되었습니다.");
    }
```

</details>

---

## 5. HTTP 상태 코드

- 2xx 는 정상이다. 200, 등록 성공은 201, 응답 내용이 없으면 204
- 4xx 는 클라이언트 문제다. 400 입력 오류, 401 인증 실패, 403 권한 없음, 404 자원 없음, 405 메서드 불일치, 409 중복
- 5xx 는 서버 문제다. 500, 502, 503
- 스프링에서는 `HttpStatus` 로 쓴다.

---

## 6. 전역 예외 처리

- 없는 id 를 조회하면 우리가 만든 예외가 던져지는데 응답은 500 으로 나온다. 스프링 부트가 이 예외를 어떻게 처리할지 모르기 때문이다. 스택 트레이스가 응답에 노출되는 것도 보안상 위험하다.
- 컨트롤러 안에 `@ExceptionHandler` 를 쓰면 그 컨트롤러에서만 적용된다. `@RestControllerAdvice` 를 쓰면 모든 컨트롤러에 전역으로 적용된다. AOP 의 어드바이스 개념으로, 공통 로직을 가로채서 처리해준다.
- 에러 정보는 상태 코드, 메시지, 발생 시각만 담은 ErrorObject 로 내려준다.
- ErrorObject만 리턴하면 바디에는 404 가 적혀도 실제 응답 코드는 200 으로 나간다. 클라이언트는 상태 코드를 보고 분기하니까 `ResponseEntity` 로 감싸서 상태 코드, 헤더, 바디를 같이 내려줘야 한다. 헤더는 나중에 토큰 인증에서 쓴다.

<details>
<summary>BusinessException, ErrorObject, 전역 예외 처리 코드</summary>

```java
@Getter
public class BusinessException extends RuntimeException {	
    private static final long serialVersionUID = 1L;
    private String message;
    private HttpStatus httpStatus;

    public BusinessException(String message) {
        //417
        this(message, HttpStatus.EXPECTATION_FAILED);
    }

    public BusinessException(String message, HttpStatus httpStatus) {
        this.message = message;
        this.httpStatus = httpStatus;
    }  
```

```java
@Data
public class ErrorObject {
    private Integer statusCode;
    private String message;
    private String timestamp;

    public String getTimestamp() {
        LocalDateTime ldt = LocalDateTime.now();
        return DateTimeFormatter.ofPattern(
                "yyyy-MM-dd HH:mm:ss E a", 
                Locale.KOREA).format(ldt);
    }
}
```

```java
@RestControllerAdvice
@Slf4j
public class DefaultExceptionAdvice {

    //ResponseEntity = status code + header + body
    @ExceptionHandler(BusinessException.class)
    public ResponseEntity<ErrorObject> handleResourceNotFoundException(BusinessException ex) {
        ErrorObject errorObject = new ErrorObject();
        errorObject.setStatusCode(ex.getHttpStatus().value());
        errorObject.setMessage(ex.getMessage());

        log.error(ex.getMessage(), ex);

        return new ResponseEntity<ErrorObject>(errorObject, HttpStatusCode.valueOf(ex.getHttpStatus().value()));
    }
```

</details>

---

#LGCNS #LGCNS7기 #LGCNS7기TIL #내일배움카드 #K-DT

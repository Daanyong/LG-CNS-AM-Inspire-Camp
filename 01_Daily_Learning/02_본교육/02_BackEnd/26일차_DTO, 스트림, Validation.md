# [Day 26]  LG CNS AM Inspire Camp 7기 TIL
작성일: 2026.12.01 (화) | 과목: AI 서비스 개발을 위한 백엔드

## 오늘 학습한 주제

- DTO가 왜 필요한가
- 스트림 API 개념
- 함수형 인터페이스 정리
- `@Transactional(readOnly = true)`
- Student 엔티티와 레포지토리
- 입력값 검증
- Student DTO
- 서비스 계층 추가
- 초기 데이터 러너
- ErrorCode enum으로 에러 메시지 관리
- Student 컨트롤러 (등록)
- 검증 오류를 어드바이스에서 처리
- 조회 구현
- 수정 구현과 더티 체킹
- 삭제 구현
- 수정, 삭제 컨트롤러와 응답 상태 코드
- Postman으로 확인한 것들
- CORS

---

## 1. DTO가 왜 필요한가

엔티티를 API 입출력으로 쓰면 안 되는 이유는 이렇다.

- API 스펙과 DB 스키마가 서로 묶여버린다. 엔티티 필드명이나 타입을 바꾸면 외부 API 스펙도 같이 깨지고, 반대로 응답 필드를 바꾸려다가 DB 스키마까지 건드리게 될 수 있다. API 스펙은 고정되어야 하는데 엔티티는 테이블 구조에 맞춰 바뀌는 애다.
- 민감한 정보가 노출될 수 있다. 유저 엔티티의 패스워드나 role 같은 것들이 그대로 JSON에 나간다. `@JsonIgnore` 같은 걸로 막을 수는 있지만 임시방편에 가깝다.
- 양방향 연관관계에서 문제가 생긴다. 학생이 학과를 참조하고 학과도 학생을 참조하면 Jackson이 JSON으로 직렬화하다가 서로를 계속 따라가면서 순환 참조(무한 루프)가 터진다.
- 지연 로딩 문제도 있다. 트랜잭션이 끝난 뒤 컨트롤러에서 직렬화할 때 지연 로딩이 실행되면 `LazyInitializationException`이 난다.
- 영속성 컨텍스트를 가진 엔티티가 여러 계층까지 흘러가면서 책임이 섞인다.

DTO는 Data Transfer Object, 말 그대로 계층 사이에서 데이터를 주고받는 용도의 평범한 자바 객체다. 엔티티는 DB 테이블과 매핑되는 클래스고, DTO는 API 데이터 전송용이라서 API 스펙이 바뀌면 DTO만 바꾸면 된다.

DTO 작성 규칙

- 요청용과 응답용을 나눈다. 예: `CreateRequest`, `UpdateRequest`, `Response`
- 실제로 API에 노출하고 싶은 필드만 담는다
- 입력값 검증 어노테이션을 DTO 필드에 붙인다
- 날짜 포맷 같은 JSON 포맷 처리도 DTO에서 할 수 있다 (`@JsonFormat` 등)

엔티티와 DTO를 변환하는 방법은 크게 세 가지가 있다.

- 팩토리 메서드를 직접 만들기
- 스트림 API로 목록을 변환
- MapStruct 같은 외부 라이브러리 사용

오늘은 팩토리 메서드와 스트림 API로 직접 구현했다.

---

## 2. 스트림 API 개념

### 왜 나왔나

- 기존 컬렉션 API(List, Set, Map)는 데이터를 저장하고 관리하는 자료구조에 초점이 맞춰져 있었다. 데이터를 가공, 조회, 집계하는 기능은 거의 없어서 개발자가 for문을 직접 돌려야 했다.
- 컬렉션은 외부 반복이다. 개발자가 직접 for문을 돌려야 한다. 스트림은 내부 반복이라서 스트림이 알아서 순회해주고, 우리는 "이렇게 필터링해라", "이렇게 변환해라", "정렬해라" 같은 명령만 주면 된다.
- 필터링, 정렬, 중복 제거, 변환 같은 걸 파이프라인으로 이어서 조합할 수 있고 코드가 간결해진다.
- `parallelStream`을 쓰면 병렬 처리도 가능하다. 예를 들어 만 건을 이천 건씩 다섯 그룹으로 나눠서 동시에 처리하는 식이다.

### 특징

- 원본 데이터는 바꾸지 않고, 가공한 결과를 새로 만들어서 반환한다
- 재사용이 안 된다. 쓸 때마다 새로 스트림을 생성해야 한다
- 중간 연산(`filter`, `map`, `sorted` 등)과 최종 연산(`collect`, `toList`, `forEach`, `count` 등)이 있는데, 중간 연산은 최종 연산을 만나기 전까지 실제로 실행되지 않는다. 이걸 지연 연산이라고 한다.

### SQL에 count, sum, max 같은 집계 함수가 있는데 왜 앱에서 또 하나

- 데이터 출처가 항상 RDB는 아니다. NoSQL이나 몽고DB일 수도 있고, 외부 API 응답이나 로그 파일일 수도 있다. 이런 경우에는 가져온 데이터를 애플리케이션 단에서 필터링하고 집계해야 한다.
- 이미 한 번 조회해서 메모리에 있는 데이터를 또 집계하려고 DB를 다시 부를 필요가 없다.
- 이런 상황을 염두에 두고 만든 API가 스트림 API라고 이해했다.

### 기본형 스트림 (IntStream, LongStream, DoubleStream)

- 박싱: `int`를 `Integer`로 자동 변환하는 것 (자바 5부터 오토박싱)
- 언박싱: `Integer`를 `int`로 되돌리는 것
- 이 변환이 반복되면 병렬 처리나 대량 집계에서 시간이 꽤 걸린다. 그래서 숫자만 다룰 땐 `IntStream`, 더 큰 정수는 `LongStream`, 소수점이 있으면 `DoubleStream`처럼 기본형에 특화된 스트림을 따로 만들어 둔 것이다. `sum`, `average`, `max`, `min` 같은 메서드도 여기에 있다.

### 컬렉션을 스트림으로 바꾸는 방법

- `list.stream()`: 일반 스트림
- `list.parallelStream()`: 병렬 스트림

---

## 3. 함수형 인터페이스 정리

스트림 메서드들이 이 인터페이스들을 인자로 받는다. 입력과 출력만 기억하면 된다.

| 인터페이스 | 입력 | 출력 | 설명 |
| --- | --- | --- | --- |
| Predicate | T | boolean | 조건 판별. `filter`에서 사용 |
| Consumer | T | 없음 | 받아서 소비만 함. `forEach`에서 사용 |
| Supplier | 없음 | T | 입력 없이 값만 공급 |
| Function | T | R | 입력과 출력 타입이 다름. `map`에서 사용 |
| UnaryOperator | T | T | 입출력 타입이 같음 |
| BinaryOperator | T, T | T | 입력 두 개, 출력 하나 (타입 전부 같음) |

- `Function`의 추상 메서드는 `apply`인데, 메서드 이름보다 `T -> R`이라는 모양이 중요하다
- 스트림 메서드를 보다가 "인자가 불리언 반환이네? Predicate구나", "입출력이 다 있고 타입이 달라? Function이네" 하고 바로 알아볼 수 있어야 한다

---

## 4. `@Transactional(readOnly = true)`

AI한테 물어보고 정리한 내용이다.

- 조회 전용 메서드에 쓴다
- 더티 체킹이 비활성화된다. 엔티티를 바꿔도 트랜잭션 종료 시점에 업데이트 쿼리가 나가지 않게 최적화된다
- 변경 감지를 위해 엔티티의 초기 상태를 스냅샷으로 들고 있는데 그 비용이 줄어든다. 조회 대상이 많을수록 성능에 도움이 된다
- JDBC 드라이버 같은 곳에 읽기 전용이라는 힌트를 전달할 수 있다
- 데이터를 변경하지 않는다는 의도가 코드에 드러나고, 실수로 쓰기 작업을 하는 걸 막아준다 (완전 차단은 아님)
- 권장 패턴: 클래스 레벨에 `readOnly = true`를 걸고, 등록, 수정, 삭제 메서드에만 `@Transactional`을 따로 붙인다. 그 반대(클래스 전체에 `@Transactional`, 조회 메서드에만 `readOnly`)보다 이 방식이 낫다고 한다. 조회가 더 많기 때문.

---

## 5. Student 엔티티와 레포지토리

엔티티

- 필드는 `id`(PK, 자동 생성), `name`(null 불가, 중복 가능), `studentNumber`(학번, null 불가, 유니크)
- 빌더 패턴을 쓰려면 기본 생성자, 모든 필드를 받는 생성자가 같이 있어야 한다. 그래서 `@NoArgsConstructor`, `@AllArgsConstructor`, `@Builder`, getter, setter를 같이 붙였다
- 필드명을 `studentNumber`로 일부러 지어서 나중에 Request 필드명과 비교하기 쉽게 했다

레포지토리

- `JpaRepository<Student, Long>`을 상속받는 인터페이스. 인터페이스라서 `@Repository`는 안 붙여도 된다
- 학번으로 단건 조회 (유니크라서 하나)
- 학번이 존재하는지 확인하는 메서드 (등록, 수정할 때 중복 체크용)
- 이름으로 목록 조회

<details>
<summary>Student, StudentRepository 코드</summary>

```java
@Entity
@Table(name = "students")
@NoArgsConstructor
@AllArgsConstructor
@Builder
@Getter
@Setter
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "student_id")
    private Long id;

    @Column(nullable = false)
    private String name;

    @Column(unique = true, nullable = false)
    private String studentNumber;
}
```

```java
//StudentRepository 인터페이스
public interface StudentRepository extends JpaRepository<Student, Long> {
    Optional<Student> findByStudentNumber(String studentNumber);

    boolean existsByStudentNumber(String studentNumber);

    List<Student> findByName(String studentName);
}
```

</details>

---

## 6. 입력값 검증

### 의존성과 구조

- `spring-boot-starter-validation` 의존성을 추가하면 된다
- JPA는 표준 스펙이고 Hibernate가 구현체인 것과 똑같은 관계다. 자바 빈 검증 표준 스펙이 Jakarta Validation이고, 이걸 구현한 구현체가 Hibernate Validator다. starter 의존성 안을 따라가 보면 Hibernate Validator가 들어 있다.
- 우리가 코드에서 직접 쓰는 건 표준 스펙에 있는 어노테이션들이고, Hibernate Validator 클래스를 직접 가져다 쓰진 않는다
- 스프링에서 제공하는 검증 관련 클래스(`Errors`, `BindingResult`)는 직접 쓴다

### 자주 보는 제약 어노테이션

- `@NotNull`: null 불가
- `@NotEmpty`: null이나 빈 문자열 불가
- `@NotBlank`: null, 빈 문자열, 공백만 있는 문자열 불가
- `@Size`: 길이 제한 (min, max)
- `@Min`, `@Max`: 숫자 최소, 최대
- `@Email`: 이메일 형식
- `@Future`, `@Past`: 미래, 과거 날짜
- `@Pattern`: 정규표현식 (카드번호, 전화번호 패턴 같은 것)
- `@Positive`: 양수
- `@Digits`: 숫자 자릿수

### `@NotEmpty`와 `@NotBlank` 차이

- `@NotEmpty`는 공백 한 칸(" ")은 값이 있다고 보고 통과시킨다
- `@NotBlank`는 앞뒤 공백을 제거(trim)하고 나서 값이 있는지 확인해서, 공백만 있으면 통과를 못 한다. 더 엄격하다
- 직접 실험해봤다. 이름은 `@NotEmpty`, 학번은 `@NotBlank`로 두고 둘 다 공백 한 칸을 넣고 보냈더니 학번만 오류가 났다. 그래서 이름도 `@NotBlank`로 바꿨다
- 자바 `String`에도 `isEmpty()`와 `isBlank()`(자바 11)가 있는데 같은 차이다

### `@Valid`

- 필드에 제약 어노테이션만 붙인다고 검증이 실행되는 게 아니다
- 컨트롤러 메서드 파라미터 앞에 Jakarta Validation의 `@Valid`를 붙여야 내부적으로 검증기가 동작한다
- 검증에 실패하면 어떤 필드가 무슨 이유로 실패했는지에 대한 정보가 생기는데, 이걸 담는 게 스프링의 `Errors`와 그 하위 `BindingResult`다

### 검증을 서버에서도 해야 하는 이유

- 클라이언트 JS 코드는 개발자 도구로 다 볼 수 있어서 검증 로직이 그대로 노출된다. 서버에서 한 번 더 안전하게 확인해야 한다
- API를 부르는 쪽이 항상 화면(클라이언트)은 아니다. 마이크로서비스 구조에서는 다른 REST API가 이 API를 호출할 수도 있다. 호출당하는 API 쪽에서는 입력 검증을 반드시 해야 한다

---

## 7. Student DTO

Request와 Response를 하나의 `StudentDTO` 클래스 안에 static 내부 클래스로 같이 만들었다. 파일이 따로 안 늘어나서 편하다.

- 외부에서 쓸 땐 `StudentDTO.Request`, `StudentDTO.Response`로 쓴다
- Lombok `@Data`는 getter, setter, toString 등을 한 번에 만들어준다
- `@Builder`를 쓰면 빌더 패턴이 적용돼서 안쪽에 `...Builder` 내부 클래스가 생기고, 필드명과 같은 이름의 메서드를 체이닝하다가 `build()`로 마무리한다
- 빌더를 쓰려면 기본 생성자와 전체 생성자도 있어야 한다
- Request에는 검증 어노테이션을 붙이고, Response에는 id, 이름, 학번을 담는다 (Request에는 id가 없음)
- Response에는 엔티티를 받아서 Response로 바꿔주는 정적 팩토리 메서드 `fromEntity`를 만들어둔다

<details>
<summary>StudentDTO 코드</summary>

```java
public class StudentDTO {
    //요청(Request)데이터를 저장하는 Static Inner 클래스
    @Data
    @NoArgsConstructor
    @AllArgsConstructor
    @Builder
    public static class Request {
        @NotBlank(message = "Student name is required")
        @Size(max = 30, message = "Student name cannot exceed 30 characters")
        private String name;

        @NotBlank(message = "Student number is required")
        @Size(max = 20, message = "Student number cannot exceed 20 characters")
        private String studentNumber;
    }//StudentDTO.Request

    //응답(Response)데이터를 저장하는 Static Inner 클래스
    @Data
    @NoArgsConstructor
    @AllArgsConstructor
    @Builder
    public static class Response {
        private Long id;
        private String name;
        private String studentNumber;

        public static Response fromEntity(Student student) {
            return Response.builder() //StudentDTO.ResponseBuilder
                    .id(student.getId())
                    .name(student.getName())
                    .studentNumber(student.getStudentNumber())
                    .build(); //StudentDTO.Response
        }
    }//StudentDTO.Response
}
```

</details>

---

## 8. 서비스 계층 추가

컨트롤러 > 서비스 > 레포지토리 > 엔티티 > DB 구조가 되고, 컨트롤러와 서비스 사이에는 DTO로 주고받는다.

- `@Service`를 붙이고 클래스 레벨에 `@Transactional(readOnly = true)`, 등록, 수정, 삭제 메서드에는 `@Transactional`을 따로 붙인다
- 의존성 주입은 필드에 `final`을 선언하고 Lombok `@RequiredArgsConstructor`로 생성자를 자동 생성하는 생성자 주입을 쓴다
- 등록 흐름
  - 요청에 들어온 학번이 이미 있는지 `existsByStudentNumber`로 확인
  - 이미 있으면 BusinessException을 던진다 (학번은 중복되면 안 되니까)
  - 없으면 Request에서 이름, 학번을 꺼내 빌더로 엔티티를 만든다 (DTO에서 엔티티로 변환)
  - `save`로 저장
  - 저장된 엔티티를 `Response.fromEntity`로 감싸서 반환
- 나중에 상세정보 테이블(전화번호, 이메일 등)이 생기면 중복 체크 항목이 더 늘어날 예정이고 지금은 학번만 체크

---

## 9. 초기 데이터 러너

앱을 실행할 때 학생 데이터가 자동으로 들어가게 러너를 만들었다.

- `ApplicationRunner`와 `CommandLineRunner` 둘 다 스프링 부트 앱이 구동되고 `SpringApplication.run`이 끝나기 직전에 실행된다. 실행 시점은 똑같다
- 차이는 인자 타입이다. `ApplicationRunner`의 `run`은 `ApplicationArguments`를 받는데, 옵션 인자를 `--키=값` 형태로 파싱해서 키로 있는지, 값이 뭔지 꺼내 쓸 수 있다. `CommandLineRunner`의 `run`은 `String... args`(가변인자, 배열처럼 전달)를 그대로 받는다
- 그래서 실행 인자에 따라 뭔가 처리해야 할 때는 `ApplicationRunner`가 편하다
- 러너 안에서는 빌더로 이름과 학번을 넣어서 학생 엔티티를 만들고, 학과별로 구분되게 학번을 줬다 (컴퓨터공학, 전기, 기계, 경영 등으로 8명 등록)
- `ddl-auto`를 `create`로 바꾸면 실행할 때마다 테이블을 지우고 새로 만들어서 러너가 매번 중복 없이 들어간다. 아니면 레코드 건수를 확인하고 있으면 넣지 않게 해야 한다
- 실행해보니 insert 쿼리가 나갔고, MariaDB에 접속해서 `select * from students`로 8건 들어간 걸 확인했다

---

## 10. ErrorCode enum으로 에러 메시지 관리

서비스에서 예외를 던질 때마다 메시지를 문자열로 직접 쓰면 서비스가 많아질수록 흩어진다. 메시지를 바꿔야 하면 서비스를 다 따라다니면서 고쳐야 한다. 그래서 에러 코드를 enum으로 모아서 한 곳에서 관리한다.

- enum은 봄, 여름, 가을, 겨울이나 엔티티 상태값(new, managed, detached, removed)처럼 정해진 종류의 값들을 상수로 정의할 때 쓴다
- 각 에러 코드는 HTTP 상태 코드와 메시지 템플릿을 가진다
- 메시지 템플릿에는 `%s` 자리를 둬서 학생인지 책인지, 어떤 값인지에 따라 바뀌게 한다
  - 리소스를 찾을 수 없음: `%s`가 3개 (리소스 이름, 조회 기준 이름, 실제 값)
  - 리소스 중복, 이미 존재함: 범용으로 쓸 수 있게 만든 것
  - 학번 중복, ISBN 중복 같은 건 자주 쓰니까 따로 만들어둔 것 (일반 중복 코드를 써도 상관없다고 하심)
- `formatMessage(Object... args)` 메서드로 가변인자를 받아서 `String.format`으로 `%s`를 채워준다. 인자가 두 개든 세 개든 템플릿에 맞춰 채워진다
- 중복일 때 상태 코드는 409(CONFLICT)를 썼다. 딱히 중복 전용 코드가 정해져 있진 않은데 충돌이라 비슷하다고 해서 이걸 썼다
- BusinessException에 생성자를 하나 추가했다. `ErrorCode`와 가변인자를 받아서 `formatMessage`로 만든 문자열을 메시지로 넣고, 상태 코드는 ErrorCode에 있는 걸 그대로 쓴다
- 장점은 오류 메시지가 한 곳에서 관리돼서 유지보수가 쉽다는 것

<details>
<summary>ErrorCode, BusinessException 코드</summary>

```java
@Getter
@RequiredArgsConstructor
public enum ErrorCode {
    // Common errors - 공통으로 사용할 수 있는 일반적인 에러 코드
    //Book not found with ISBN: 9788956746425
    RESOURCE_NOT_FOUND("%s not found with %s: %s", HttpStatus.NOT_FOUND),
    RESOURCE_DUPLICATE("%s already exists with %s: %s", HttpStatus.CONFLICT),
    RESOURCE_ALREADY_EXISTS("%s already exists: %s", HttpStatus.CONFLICT),

    // Student specific errors - 학생 관련 특수한 경우
    STUDENT_NUMBER_DUPLICATE("Student already exists with student number: %s", HttpStatus.CONFLICT),

    // Book specific errors - 도서 관련 특수한 경우
    ISBN_DUPLICATE("Book already exists with ISBN: %s", HttpStatus.CONFLICT);

    private final String messageTemplate;
    private final HttpStatus httpStatus;

    // ... 가변적인 아규먼트 (Variable Arguments)
    public String formatMessage(Object... args) {
        return String.format(messageTemplate, args);
    }
}
```

```java
public BusinessException(ErrorCode errorCode, Object... args) {
    this.message = errorCode.formatMessage(args);
    this.httpStatus = errorCode.getHttpStatus();
}
```

서비스에서 쓸 때

```java
if (studentRepository.existsByStudentNumber(request.getStudentNumber())) {
    throw new BusinessException(ErrorCode.STUDENT_NUMBER_DUPLICATE, request.getStudentNumber());
}
```

</details>

---

## 11. Student 컨트롤러 (등록)

서비스에서 예외를 다 던지고 어드바이스가 받아서 처리하기 때문에 컨트롤러는 할 일이 거의 없다.

- `@RestController`, `@RequestMapping("/api/students")`, 서비스를 `final` 필드로 두고 `@RequiredArgsConstructor`
- 등록은 `@PostMapping`, 파라미터는 `@Valid @RequestBody StudentDTO.Request request`
- 반환은 `ResponseEntity<StudentDTO.Response>`
- `ResponseEntity`는 `HttpEntity`(헤더 + 바디)를 확장해서 상태 코드까지 추가한 것. 상태 코드, 헤더, 바디 세 개를 한 번에 담아서 응답할 때 쓴다
- 등록 성공은 200이 아니라 `HttpStatus.CREATED`(201)를 줬다. 새로운 자원을 서버에 만들었을 때 쓰는 코드

<details>
<summary>등록 컨트롤러 코드</summary>

```java
@RestController
@RequestMapping("/api/students")
@RequiredArgsConstructor
public class StudentController {
    private final StudentService studentService;

    @PostMapping
    public ResponseEntity<StudentDTO.Response> createStudent(@Valid @RequestBody StudentDTO.Request request) {
        StudentDTO.Response createdStudent = studentService.createStudent(request);
        //HttpStatus.CREATED - 201
        return new ResponseEntity<>(createdStudent, HttpStatus.CREATED);
    }
}
```

</details>

---

## 12. 검증 오류를 어드바이스에서 처리

값을 비우거나 길이를 넘겨서 보내보면, 어드바이스에 처리를 추가하기 전에는 에러가 스택 트레이스 같은 형태로 그대로 나왔다. 이러면 클라이언트 입장에서 난감하다. 어떤 필드가 왜 틀렸는지 깔끔한 JSON으로 줘야 한다.

- 검증에 실패하면 `MethodArgumentNotValidException`이 발생한다. 이걸 `@ExceptionHandler`로 잡아서 처리한다
- 이 예외가 `BindingResult`를 제공한다 (`getBindingResult()`). 어떤 필드에 어떤 오류가 났는지 정보가 여기 담겨 있다
- `getAllErrors()`로 오류 목록을 꺼내서 하나씩 돌고, 필드명을 꺼내려면 `FieldError`로 캐스팅해서 `getField()`를 쓴다. 메시지는 `getDefaultMessage()`
- 응답용 객체 `ValidationErrorResponse`(static 내부 클래스)를 만들었다. 필드는 상태 코드, 전체 메시지(예: "입력값 검증 오류"), 발생 시간, 그리고 `Map<String, String>`
  - 이 맵이 키는 필드명, 값은 그 필드의 오류 메시지다
  - 예를 들어 `studentNumber`는 20자를 초과했다, `name`은 필수 입력이다 같은 식
- 응답은 `ResponseEntity.badRequest()`(400)에 이 객체를 바디로 넣는다
- 확인해보니 이름이 비었을 때, 이름과 학번이 공백일 때, 20자 또는 30자를 초과했을 때 필드별로 메시지가 깔끔하게 나왔다

<details>
<summary>어드바이스 핸들러 코드</summary>

```java
//입력항목 검증오류가 발생할때 동작하는 메서드
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ValidationErrorResponse> handleValidationExceptions(
            MethodArgumentNotValidException ex) {

        log.error(ex.getMessage(), ex);

        //MethodArgumentNotValidException이 BindingResult 를 제공한다.
        Map<String, String> errors = new HashMap<>();
        ex.getBindingResult()
                .getAllErrors()
                .forEach((error) -> {
                    String fieldName = ((FieldError) error).getField();
                    String errorMessage = error.getDefaultMessage();
                    errors.put(fieldName, errorMessage);
                });

        ValidationErrorResponse response =
                new ValidationErrorResponse(
                        400,
                        "입력항목 검증 오류",
                        LocalDateTime.now(),
                        errors
                );
        //badRequest() 400
        return ResponseEntity.badRequest().body(response);
    }
```

</details>

---

## 13. 조회 구현

### 단건 조회 (id, 학번)

- `findById`로 엔티티를 조회하고 `orElseThrow`로 없으면 BusinessException
- 에러 코드는 `RESOURCE_NOT_FOUND`고 `%s`가 3개라서 인자도 3개를 넘긴다. "Student", "id", 실제 id 값 이런 식. 학번 조회면 "Student", "studentNumber", 실제 학번
- 조회된 엔티티는 `Response.fromEntity`로 변환해서 반환

### 학번 조회 URL을 따로 구분하는 이유

- `/api/students/{id}`가 Long 타입이고 `/api/students/{studentNumber}`가 String이면 스프링이 둘을 구분하지 못한다. 경로 변수는 일단 문자열로 들어오는데 `CS001`을 Long으로 바꾸려다 변환 오류가 난다
- 그래서 `/api/students/number/{studentNumber}`처럼 중간에 구분되는 단어를 넣었다
- 직접 `/api/students/CS001`로 보내보니 id 조회로 가서 오류가 나는 걸 확인했다

### 목록 조회: 스트림으로 엔티티를 DTO로 변환

목록은 `List<Student>`를 `List<StudentDTO.Response>`로 바꿔야 한다. 먼저 단계별로 풀어서 이해했다.

- `studentRepository.findAll()`로 `List<Student>`를 받는다
- `.stream()`으로 `Stream<Student>`로 바꾼다
- `.map(...)`으로 각 엔티티를 Response로 바꾼다. `map`의 인자는 `Function<T, R>`인데 여기서 T가 `Student`고 R이 `StudentDTO.Response`다. 결과는 `Stream<Response>`
- `.toList()`로 다시 `List<Response>`로 바꾼다 (최종 연산)

한 줄로 이어서 쓰면 아래 코드가 된다.

<details>
<summary>조회 서비스 코드</summary>

```java
    public List<StudentDTO.Response> getAllStudents() {
        //1단계: List<Student>
        return studentRepository.findAll()
                //2단계: Stream<Student>
                .stream()
                //3단계: Stream<StudentDTO.Response>
                //.map(studentEntity -> StudentDTO.Response.fromEntity(studentEntity))
                .map(StudentDTO.Response::fromEntity)
                //4단계: List<StudentDTO.Response>
                .toList();
    }
```

단건 조회 예시

```java
public StudentDTO.Response getStudentById(Long id) {
    Student student = studentRepository.findById(id)
            .orElseThrow(() -> new BusinessException(ErrorCode.RESOURCE_NOT_FOUND,
                    "Student", "id", id));
    return StudentDTO.Response.fromEntity(student);
}
```

</details>

메서드 레퍼런스

- 람다에서 파라미터를 받아서 바로 그 파라미터로 메서드 하나만 호출하는 경우에 줄여 쓸 수 있다. `student -> Response.fromEntity(student)`를 `Response::fromEntity`로 쓰는 식
- `System.out::println`과 같은 원리
- 처음엔 모양이 이상해 보이는데 외우는 수밖에 없다고 하셨다 (자바스크립트나 파이썬의 `map`과 같은 역할)

JSON 응답은 배열 형태로 학생 객체들이 나온다. 테스트해보니 목록, id 조회, 학번 조회 다 잘 나왔다.

---

## 14. 수정 구현과 더티 체킹

- `@Transactional`을 붙인다 (클래스가 readOnly라서)
- id로 학생을 조회하고 없으면 `RESOURCE_NOT_FOUND`
- 요청에 들어온 학번이 기존 학번과 다를 때는 새 학번이 다른 사람과 중복되는지 다시 `existsByStudentNumber`로 확인한다. 중복이면 `STUDENT_NUMBER_DUPLICATE`
- 그 다음 setter로 이름, 학번을 바꾸면 끝이다. `save`를 호출할 필요가 없다 (아예 빼도 된다)

왜 `save`가 필요 없는가

- 서비스에 `@Transactional`이 걸려 있으면 조회한 엔티티가 영속성 컨텍스트에서 관리되는 managed 상태다
- managed 상태에서 setter로 값을 바꾸면 트랜잭션이 끝날 때 일차 캐시에 있던 초기 스냅샷과 비교해서 달라졌다고 판단하고 자동으로 update 쿼리를 날려준다. 이게 더티 체킹이다
- 반대로 트랜잭션 없이 컨트롤러에서 레포지토리를 직접 쓰면 엔티티가 detached 상태다. 그래서 `save`를 명시적으로 호출해서 managed 상태로 다시 넣어줘야 하는데, `save`는 내부적으로 `merge`를 호출해서 이 상태 전이를 해준다
- 컨트롤러에 `@Transactional`을 붙여도 제대로 안 먹혀서 소용이 없다고 하셨다
- 그래서 서비스 계층을 두고 트랜잭션을 거는 방식이 권장된다. 컨트롤러에서 바로 레포지토리를 호출하는 건 처음에 빠르게 한 사이클 돌려보기엔 좋지만 실무에선 잘 안 쓴다

---

## 15. 삭제 구현

- 삭제도 `@Transactional`
- `existsById`로 존재 여부를 확인해서 없으면 `RESOURCE_NOT_FOUND`, 있으면 `deleteById`

---

## 16. 수정, 삭제 컨트롤러와 응답 상태 코드

- 수정: `@PutMapping("/{id}")`에 `@PathVariable Long id`, `@Valid @RequestBody Request`. 정상이면 `ResponseEntity.ok(...)`로 200과 수정된 결과를 준다
- 삭제: `@DeleteMapping("/{id}")`. 삭제하고 응답으로 줄 게 없을 때는 `ResponseEntity.noContent().build()`로 204를 준다
- 정리하면 200은 정상, 201은 새로 만들어졌음, 204는 정상인데 응답 바디가 없음. 클라이언트에서 삭제 후 응답이 필요하면 삭제됐다는 메시지를 따로 줄 수도 있다

<details>
<summary>수정, 삭제 서비스와 컨트롤러 코드</summary>

```java
//Student 수정
    @Transactional
    public StudentDTO.Response updateStudent(Long id, StudentDTO.Request request) {
        // Find the student
        Student student = studentRepository.findById(id)
                .orElseThrow(() -> new BusinessException(ErrorCode.RESOURCE_NOT_FOUND,
                        "Student", "id", id));

        // 저장된 학번(student.getStudentNumber())과 요청한 학번(request.getStudentNumber())이 일치하지 않으면
        if (!student.getStudentNumber().equals(request.getStudentNumber()) &&
                //요청한 학번이 중복되는지 체크하기 위해서 해당학번으로 Student 조회
                studentRepository.existsByStudentNumber(request.getStudentNumber())) {
            throw new BusinessException(ErrorCode.STUDENT_NUMBER_DUPLICATE,
                    request.getStudentNumber());
        }

        // Setter Method를 호출하면 Dirty Checking을 해서 Update SQL이 실행됨
        student.setName(request.getName());
        student.setStudentNumber(request.getStudentNumber());

        return StudentDTO.Response.fromEntity(student);
    }

    @Transactional
    public void deleteStudent(Long id) {
        if (!studentRepository.existsById(id)) {
            throw new BusinessException(ErrorCode.RESOURCE_NOT_FOUND,
                    "Student", "id", id);
        }
        studentRepository.deleteById(id);
    }
```

```java
@PutMapping("/{id}")
    public ResponseEntity<StudentDTO.Response> updateStudent(
            @PathVariable Long id,
            @Valid @RequestBody StudentDTO.Request request) {
        StudentDTO.Response updatedStudent = studentService.updateStudent(id, request);
        return ResponseEntity.ok(updatedStudent);
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> deleteStudent(@PathVariable Long id) {
        studentService.deleteStudent(id);
        return ResponseEntity.noContent().build();
    }
```

</details>

---

## 17. Postman으로 확인한 것들

- 등록: 201 Created로 정상 등록됨
- 없는 id(10번)로 수정하면 서비스에서 BusinessException이 던져지고 어드바이스가 받아서 에러 오브젝트(코드, 메시지, 타임스탬프)가 JSON으로 나온다
- 다른 사람 학번(앨리스의 CS001)으로 수정하려고 하면 409 Conflict와 학번 중복 메시지가 나온다
- 새 이름과 중복 안 되는 학번으로 수정하면 정상 수정되고 목록에서 확인된다
- 삭제: 없는 번호는 404, 있는 번호는 204이고 바디 없음

---

## 18. CORS

클라이언트(React)와 연동하려면 서버에서 꼭 설정해줘야 한다.

- 브라우저의 Ajax(비동기 통신)는 동일 출처 정책(SOP)이 기본 원칙이다
- 출처(origin)는 프로토콜(http 또는 https) + 호스트(IP 또는 도메인) + 포트번호 세 개를 합친 것
- React 개발 서버는 3000번대(Vite면 5173) 포트고 스프링 부트(톰캣)는 8080이라 포트가 달라서 서로 다른 출처로 인식하고, 그러면 브라우저가 응답을 막는다 (블록킹)
- CORS는 교차 출처 리소스 공유의 약자고, 서로 다른 출처 사이에서 리소스를 공유할 수 있게 서버가 허용해주는 방법이다. SOP를 우회하는 방법이라고 보면 된다
- 서버에서 특정 출처(예: 3000번 포트)만 열어주는 식으로 설정한다. 전부 열면 위험하다
- 설정 방법은 두 가지
  - 컨트롤러마다 `@CrossOrigin`을 붙이기 (컨트롤러가 많으면 번거롭다)
  - 설정 클래스를 만들어서 `WebMvcConfigurer`를 구현하고 `addCorsMappings`를 오버라이딩해서 전역으로 설정하기 (예외 처리를 어드바이스로 전역 처리하는 것과 같은 느낌)

---
#LGCNS #LGCNS7기 #LGCNS7기TIL #내일배움카드 #K-DT

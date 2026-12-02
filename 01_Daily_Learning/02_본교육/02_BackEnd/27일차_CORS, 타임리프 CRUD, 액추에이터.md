# [Day 27]  LG CNS AM Inspire Camp 7기 TIL
작성일: 2026.12.02 (수) | 과목: AI 서비스 개발을 위한 백엔드

## 오늘 학습한 주제

- CORS 실습
- 정적 리소스와 WebMvcConfigurer
- 파비콘 적용
- 타임리프
- 타임리프로 사용자 관리 화면 만들기
- 에러 페이지 커스터마이징
- 액추에이터와 스프링 부트 어드민
- 스프링 시큐리티

---

## 1. CORS 실습

### 개념 정리

- 브라우저는 기본적으로 단일 출처 정책을 적용한다. 출처는 프로토콜, IP(도메인), 포트 세 개가 모두 같아야 같은 출처로 본다.
- 이 제약을 우회해서 다른 출처의 요청을 허용해 주는 방법이 CORS다.
- 노드 쪽에서는 express 서버에 `cors`라는 미들웨어를 `app.use(cors(...))` 식으로 붙여서 쓴다. 우리는 백엔드가 스프링이라 스프링 방식으로 설정한다.

### 가장 간단한 방법

- 설정 클래스에 `WebMvcConfigurer`를 구현하고 `addCorsMappings`를 오버라이딩한다.
- 여기서 허용할 경로와 출처를 정해준다. 별도 설정이 없으면 기본으로 GET과 POST만 열린다.
- PUT, PATCH, DELETE까지 열고 싶으면 `allowedMethods`에 직접 적어줘야 한다.

<details>
<summary>설정 코드</summary>

```java
@Configuration
public class WebConfig implements WebMvcConfigurer {
    @Override
    public void addCorsMappings(CorsRegistry registry) {
        registry.addMapping("/**")
                .allowedOrigins("http://localhost:3000")
                .allowedMethods("GET", "POST", "PUT", "PATCH", "DELETE");
    }
}
```

</details>

### 프리플라이트 요청

- 브라우저가 실제 요청을 보내기 전에 서버에 먼저 이런 요청 보내도 되냐고 물어보는 요청이다. 이때 쓰는 HTTP 메서드가 `OPTIONS`이다.
- 개발자가 코드로 작성하는 게 아니라 브라우저가 알아서 보낸다.
- 필요한 이유는 DELETE 같은 요청은 서버에 도착하는 순간 이미 데이터가 지워지기 때문이다. 뒤늦게 서버가 허용되지 않은 출처라고 응답해도 이미 늦으니까, 부작용이 없는 OPTIONS로 먼저 허락을 받고 승인된 경우에만 진짜 요청을 보낸다.
- 핸드셰이크랑 비슷한 개념이라고 이해했다.
- 서버는 200으로 응답하면서 아래 같은 헤더를 내려준다.
  - `Access-Control-Allow-Origin`: 허용하는 출처
  - `Access-Control-Allow-Methods`: 허용하는 HTTP 메서드
  - `Access-Control-Allow-Headers`: 허용하는 헤더 (예: Content-Type)
  - `Access-Control-Allow-Credentials`: 인증 정보 허용 여부
  - `Access-Control-Max-Age`: 3600이면 1시간 동안은 프리플라이트를 다시 안 보내도 된다는 뜻
- 허용되지 않은 출처(포트가 다르거나, IP가 다르거나, http와 https가 다르거나)에서 요청하면 403 Invalid CORS request가 나오고 아예 실행이 안 된다.

### 프리플라이트가 발생하는 경우와 안 하는 경우

안 하는 경우 (단순 요청)

- GET, HEAD, POST
- Content-Type이 `text/plain`, `application/x-www-form-urlencoded`, `multipart/form-data`인 경우 (multipart는 파일 업로드 요청)

하는 경우

- PUT, PATCH, DELETE
- Content-Type이 `application/json`인 경우. 그래서 JSON으로 보내는 POST(등록 요청)는 원래 POST라도 프리플라이트가 발생한다.
- `Authorization` 헤더 같은 커스텀 헤더를 붙이는 경우. 나중에 인증 토큰을 이 헤더에 넣어서 보내면 프리플라이트가 발생한다.
- 프리플라이트 결과 캐시 유효 시간의 기본값은 5초 정도라고 한다.

### 실습 내용

허용할 출처를 소스에 박지 않고 properties 파일에 환경변수처럼 빼놓고 `@Value`로 주입받게 했다.

- `application.properties`에 직접 정한 이름으로 `app.cors.allowed-origins`를 만들고 `http://localhost:3000`, `http://localhost:5173`을 콤마로 구분해서 적었다.
- 5173은 Vite로 리액트 프로젝트를 만들면 기본 포트다. 라이브 서버 플러그인은 5500을 쓰는데 이번엔 허용 목록에 넣지 않았다.
- `@Value`로 받을 때 필드를 `List<String>`으로 선언하면 콤마 기준으로 알아서 잘라서 리스트에 담아준다.
- 허용 출처는 `*`로 다 열지 말고 명시하는 게 좋다. 메서드도 `*` 대신 목록으로 정해주는 게 좋다.
- 리스트를 만들 때 `new ArrayList` 대신 `List.of(...)`를 쓸 수 있다.
- 헤더는 전부 허용했고, 인증에 쓰는 크리덴셜도 허용했다.
- `maxAge`를 3600초로 줘서 프리플라이트 요청이 매번 발생하는 걸 줄였다.
- `UrlBasedCorsConfigurationSource`에 경로 패턴과 설정을 등록한다. `/**`로 하면 모든 경로에 적용되고 `/users/**`처럼 쓰면 특정 경로만 적용할 수 있다.
- 마지막으로 `CorsFilter`를 빈으로 등록하는데, 시큐리티를 추가하더라도 CORS 필터가 먼저 동작해야 해서 `@Order(Ordered.HIGHEST_PRECEDENCE)`로 우선순위를 가장 높게 줬다.
- 프론트엔드를 붙일 때는 반드시 백엔드에서 이 설정을 해야 요청이 막히지 않는다.

<details>
<summary>application.properties와 CorsConfig 코드</summary>

```properties
app.cors.allowed-origins=http://localhost:3000,http://localhost:5173
```

```java

/**
 * CORS(Cross-Origin Resource Sharing) 설정 클래스.
 * 허용할 Origin은 application.properties 의 app.cors.allowed-origins 에서 주입받는다.
 */
@Configuration
public class CorsConfig {

    /** preflight(OPTIONS) 응답을 브라우저가 캐시하는 시간(초) */
    private static final long PREFLIGHT_MAX_AGE_SECONDS = 3600L;

    /** 허용할 Origin 목록 ( application.properties 에서 쉼표로 구분하여 설정 ) */
    @Value("${app.cors.allowed-origins}")
    private List<String> allowedOrigins;

    @Bean
    public FilterRegistrationBean<CorsFilter> corsFilterRegistration() {
        CorsConfiguration configuration = new CorsConfiguration();
        //와일드카드(*) 대신 허용할 Origin을 명시한다
        configuration.setAllowedOrigins(allowedOrigins);
        configuration.setAllowedMethods(List.of("GET", "POST", "PUT", "PATCH", "DELETE"));
        //Spring이 실제 요청된 헤더를 그대로 반영해 준다
        configuration.setAllowedHeaders(List.of("*"));
        configuration.setAllowCredentials(true);
        //preflight 요청이 매번 발생하는 것을 줄인다
        configuration.setMaxAge(PREFLIGHT_MAX_AGE_SECONDS);

        UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
        source.registerCorsConfiguration("/**", configuration);

        FilterRegistrationBean<CorsFilter> bean =
                new FilterRegistrationBean<>(new CorsFilter(source));
        //Spring Security를 추가하더라도 CORS 필터가 먼저 동작하도록 한다
        bean.setOrder(Ordered.HIGHEST_PRECEDENCE);
        return bean;
    }
}
```

</details>

---

## 2. 정적 리소스와 WebMvcConfigurer

### static 폴더

- `resources/static`이 정적 페이지의 기본 폴더(도큐먼트 루트)다.
- `static/index.html`은 웰컴 파일이라서 `localhost:8080`만 쳐도 열린다. `static/hello.html`은 `localhost:8080/hello.html`로 접근한다.
- `spring.mvc.static-path-pattern` 같은 설정으로 정적 리소스 경로 패턴을 바꿀 수도 있는데, 이러면 URL에 그 패턴이 붙어야 한다. 우리는 기본값으로 쓰기로 했다.

### 새 폴더를 만들면 자동 인식이 안 된다

- `resources/mobile` 폴더를 만들고 안에 `index.html`을 복사해서 내용을 mobile로 바꿔봤다.
- `localhost:8080/mobile/index.html`로 들어가 봤는데 경로를 인식하지 못했다. 스프링 부트는 resources 아래에 폴더를 만든다고 자동으로 인식해 주지 않는다.
- 해결은 `WebConfig`를 만들고 `WebMvcConfigurer`의 `addResourceHandlers`를 오버라이딩해서 경로를 연결해 주는 것이다.
  - `addResourceHandler("/mobile/**")`: 브라우저에서 이런 패턴의 요청이 오면
  - `addResourceLocations("classpath:/mobile/")`: 실제로는 이 위치의 파일을 찾아서 응답한다
- 그러니까 브라우저 경로와 실제 폴더를 연결해 주는 설정이다.
- 왜 `classpath:`인지는 `target` 폴더를 열어보면 알 수 있다. 빌드된 `target/classes` 바로 아래에 `mobile` 폴더가 있고, 이 `classes`가 클래스패스의 루트다. 그래서 클래스패스 기준으로 경로를 적는다.

<details>
<summary>WebConfig 코드</summary>

```java
@Configuration
public class WebConfig implements WebMvcConfigurer {
    @Override
    public void addResourceHandlers(ResourceHandlerRegistry registry) {
        registry.addResourceHandler("/mobile/**") // 해당 경로가 요청이 된다면 ->
                //반드시 mobile 다음에 / 을 주어야 한다.
                .addResourceLocations("classpath:/mobile/") // target->classes->mobile이 classpath와 매핑
                .setCachePeriod(20);//20초
    }
}
```

</details>

### WebMvcConfigurer로 커스터마이징할 수 있는 것들

AI한테 물어보면서 대략적으로 훑어봤다. 오버라이딩할 메서드가 엄청 많다.

- `addInterceptors`: 컨트롤러 실행 전후에 끼어들어서 처리한다. 로그인 권한 검사, 로깅, 실행 시간 측정 같은 데 쓴다. 실행 시간 측정은 요청이 끝난 후에 계산하는 식이다.
- `addCorsMappings`: CORS 설정. 아까처럼 이걸로 해도 되고, 별도 CorsConfig 클래스를 만들어도 된다.
- `addResourceHandlers`: 정적 리소스 경로 연결. 나중에 파일 업로드할 때 업로드된 파일이 저장되는 경로를 지정할 때도 쓴다고 한다(자세한 방법은 선생님이 정리해서 다시 알려준다고 함. 수업 중에 보여준 방식은 정확한 게 아니라고 함).
- `addArgumentResolvers`: 컨트롤러 파라미터에 커스텀 어노테이션을 주입하고 싶을 때. 예를 들어 토큰이나 세션에서 현재 로그인 사용자를 꺼내주는 사용자 정의 어노테이션을 만들었다면 이걸로 처리한다.
- `addReturnValueHandlers`: 특정 타입이나 응답 방식을 커스텀하고 싶을 때.
- `addFormatters`: 특정 타입의 포맷을 따로 정하고 싶을 때.

---

## 3. 파비콘 적용

- 브라우저 탭에 나오는 작은 아이콘이 파비콘인데 우리 앱엔 아직 없었다.
- 파비콘 제너레이터 사이트에서 텍스트, 색, 폰트 크기를 정해서 만들 수 있다. 
- 다운로드하면 zip이 받아지는데, 폴더를 만들어서 압축을 풀고 안에 있는 `favicon.ico`만 `static` 폴더에 넣으면 된다.

---

## 4. 타임리프 

### 타임리프가 뭔지

- JSP를 대체하는 서버사이드 템플릿 엔진이다. JSP는 요즘 거의 안 쓴다. 스프링 부트가 타임리프를 쓰기 편하게 자동 설정을 많이 해둬서 따로 설정할 게 거의 없다.
- 핵심 특징은 내추럴 템플릿이다. JSP는 확장자가 `.jsp`라서 서버에 올려야만 볼 수 있었고 HTML 구조도 많이 깨졌다. 그래서 웹 디자이너와 협업하기 불편했다. 타임리프는 확장자가 `.html`이고 HTML 구조를 안 깨도록 만들어서, 서버를 안 띄우고 파일을 그냥 브라우저로 열어도 화면 프로토타입이 보인다.
- 웹이든 독립 실행 환경이든 둘 다 지원한다. 그리고 스프링, 스프링 시큐리티와 궁합이 좋다.
- JSP는 war로만 패키징 가능하고 undertow 같은 서블릿 엔진은 JSP를 아예 지원하지 않는다.
- 문서는 두 가지를 봐야 한다. 타임리프 코어 문서와 타임리프 스프링 문서다. 입력 검증 연동 같은 건 스프링 쪽 문서에 있다.
- 의존성은 `spring-boot-starter-thymeleaf`를 추가하면 되고, 이게 타임리프 코어와 타임리프 스프링 연동 라이브러리를 같이 끌고 온다. 우리는 3.1.x 릴리즈 버전을 쓰고 있다.
- 타임리프 페이지는 `<html>` 태그에 네임스페이스를 꼭 써야 한다. `xmlns:th="http://www.thymeleaf.org"` 때문에 태그 속성 앞에 `th:`가 붙는다.
- 템플릿 파일 위치는 `resources/templates`다.

### 컨트롤러와 첫 예제

- 이제까지 쓰던 `@RestController`는 자바 객체를 JSON으로 내려줬다. 타임리프는 `@Controller`를 쓰고, 메서드가 페이지 이름(문자열)을 반환한다. 서버에서 HTML을 그려서 보내주는 서버사이드 렌더링이다.
- 확장자는 생략해도 된다. `return "hello"` 하면 `templates/hello.html`로 포워딩한다.
- `Model`은 컨트롤러와 페이지가 데이터를 공유하는 객체다. `model.addAttribute("name", "스프링")`처럼 키와 값을 넣어두면 페이지에서 그 키로 꺼내 쓴다.
- `th:text="${name}"`처럼 태그 속성으로 쓰면 태그 사이 내용이 값으로 바뀐다.
- 태그 사이 내용 자리에 바로 쓰고 싶으면 `[[${name}]]`처럼 대괄호 두 개로 감싼다. 이건 인라인 방식이다.
- 서버를 거쳐서 열면 `스프링`이 나오고, 그냥 로컬에서 html 파일을 열면 원래 써둔 기본 텍스트가 그대로 보인다. 인라인 `[[...]]`는 로컬에서 열면 해석이 안 되고 글자 그대로 나온다. 이게 타임리프가 프로토타입을 로컬에서 볼 수 있다는 의미다.
- `ModelAndView`도 있다. 데이터(모델)와 뷰 이름을 한꺼번에 담아서 반환한다. 생성자에 뷰 이름, 모델 이름, 모델 객체 이렇게 세 개를 넣는 걸로 썼다.

<details>
<summary> 코드</summary>

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head>
    <meta charset="UTF-8">
    <title>Spring Boot Thymeleaf</title>
</head>
<body>
<h1 th:text="${name}">SpringBoot</h1>
<h1>Hello, <span th:text="${name}">Hello, SpringBoot</span></h1>
<h1>Hello, [[${name}]]</h1>
<p>[[${today}]]</p>
<p th:text="${#temporals.format(today,'yyyy-MM-dd hh:mm E a')}"></p>
</body>
</html>
```

</details>

### 표준 표현식

코어 문서의 Standard Expression Syntax 부분을 봤다. 크게 네 가지다.

- 메시지 표현식 `#{...}`: 국제화 기능에 쓴다.
  - 올림픽 사이트처럼 여러 언어를 지원해야 할 때 프로젝트를 언어별로 복사해서 만들면 하나 고칠 때마다 전부 고쳐야 해서 불가능하다.
  - 그래서 프로젝트는 하나만 두고, 화면에 뿌릴 텍스트를 `messages.properties`, 영어용, 일본어용 같은 properties 파일에 키와 값으로 저장해둔다. 페이지에서는 키만 쓰면 선택한 언어의 값이 나온다.
  - 예를 들어 `th:text="#{home.welcome}"`. 키를 못 읽으면 태그 안에 써둔 기본 텍스트가 보인다.
  - 메시지 안에 사용자 이름처럼 바뀌는 값도 넣을 수 있다.
  - `th:text`와 `th:utext`가 있는데 `th:text`를 쓰는 게 낫다고 했다(utext는 HTML을 해석해서 그대로 출력하기 때문에 위험).
- 변수 표현식 `${...}`: 변수나 메서드 호출 결과를 화면에 뿌린다. 스프링 EL로 해석된다. 예를 들어 `${session.user.name}`은 세션에 들어있는 user 객체의 `getName()` 결과다.
- 선택 변수 표현식 `*{...}`: `th:object`로 객체를 하나 정해두면 그 하위 태그에서는 `*{firstName}`처럼 속성만 바로 쓸 수 있다. `${session.user.firstName}` 같은 걸 계속 반복 안 해도 된다. `${}`와 `*{}`는 섞어서 써도 된다.
- 링크 표현식 `@{...}`: URL을 만들 때 쓴다. 주문 상세 링크처럼 id가 동적으로 바뀌는 URL은 `th:href="@{/order/details/{id}(id=${o.id})}"`처럼 변수를 조립해서 만든다. 로컬에서 열면 그냥 `href`에 써둔 값이 쓰인다.

추가로 본 것들

- 유틸리티 객체: 타임리프가 자바 클래스를 내장 객체처럼 쓰기 편하게 만들어둔 것들이다. `#temporals`, `#calendars`, `#dates`, `#uris`, `#arrays`, `#lists`, `#maps` 등이 있다.
- `#temporals`는 자바 타임의 `Temporal` 인터페이스(LocalDateTime, LocalDate의 상위 인터페이스) 기반이라서 LocalDateTime, LocalDate 모두 포맷할 수 있다. 예: `${#temporals.format(today, 'yyyy-MM-dd HH:mm:ss')}`. 요일이나 오전/오후 포맷도 줄 수 있다.
- 컨트롤러에서 `model.addAttribute("today", LocalDateTime.now())`로 넣고 페이지에서 `today`로 꺼내서 직접 해봤다. 포맷 없이 쓰면 날짜가 길게 그냥 나오고, `#temporals.format`을 쓰면 원하는 모양으로 나온다.

---

## 5. 타임리프로 사용자 관리 화면 만들기

DB에 있는 사용자 데이터를 타임리프로 렌더링해서 목록, 등록, 수정까지 해봤다. 삭제는 넘어갔다. (어제 수업에서 테이블이 drop돼서 Postman으로 `/api/users`에 POST로 샘플 데이터를 몇 건 넣고 시작했다.)

### 목록 조회

- `index.html`(static 쪽 웰컴 페이지)에 사용자 관리 링크를 `ul`, `li`로 추가했다. 링크를 클릭하면 `/users/index`로 요청이 간다.
- 컨트롤러는 `@Controller`에 `@RequestMapping("/users")`를 붙였다. 나중에 시큐리티에서 경로 기준으로 접근을 제어할 때 편하도록 경로를 `users`로 통일했다.
- 메서드에서는 `userRepository.findAll()`로 목록을 가져와서 `ModelAndView("index", "users", 목록)`으로 반환한다.
- 템플릿(`templates/index.html`)은 테이블 형태다. 제목 줄은 고정으로 쓰고, 데이터 줄 `tr`에 `th:each="user : ${users}"`를 줘서 반복한다. 이름, 이메일은 `th:text`, 생성일은 `#temporals.format`으로 포맷해서 뿌렸다.
- 여기서 `users`라는 이름은 컨트롤러의 모델 이름과 페이지의 `${users}`가 반드시 같아야 한다. 키가 중요하다.
- 원래는 엔티티를 바로 넘기지 않고 DTO를 만들어서 해야 하는데 이번엔 기초 단계라서 엔티티를 그대로 썼다.

<details>
<summary>목록 조회 코드</summary>

```java
@Controller
public class UserController {
    @Autowired
    private UserRepository userRepository;

    // 사용자 목록
    @GetMapping("/users/index")
    public ModelAndView userList() {
        List<UserEntity> userEntityList = userRepository.findAll();
        // ModelAndView -> viewName, modelName, modelObject
        return new ModelAndView("index", "users", userEntityList);
    }
}
```

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<meta charset="UTF-8">
<body>
<h2>User List</h2>
<table>
    <tr>
        <th>Name</th>
        <th>Email</th>
        <th>DateTime</th>
        <th>Edit</th>
    </tr>
    <tr th:each="user : ${users}">
        <td th:text="${user.name}"></td>
        <td th:text="${user.email}"></td>
        <td th:text="${#temporals.format(user.createdAt,'yyyy-MM-dd hh:mm E a')}"></td>
        <td><a th:href="@{/users/edit/{id}(id=${user.id})}">Update</a></td>
    </tr>
</table>
<p>
    <a href="/users/signup">Insert</a>
</p>
</body>
</html>
```

</details>

### 등록 (폼 띄우기와 등록 처리는 메서드가 두 개)

링크를 누르는 순간 등록할 수 있는 빈 폼 페이지가 먼저 떠야 하고, 그 폼에서 등록 버튼을 누르면 실제 등록이 처리된다. 

폼 띄우기 (GET)

- 컨트롤러에서 `add-user` 페이지를 반환한다.
- 이 페이지는 `th:object="${userForm}"`로 객체를 선언하고 있어서, 컨트롤러가 이 이름의 객체를 반드시 넘겨줘야 한다. 안 넘기면 에러가 난다.
- 방법은 파라미터로 `UserEntity`를 받는 것이다. 모델 이름을 따로 안 정하면 클래스 이름의 첫 글자를 소문자로 바꾼 `userEntity`가 키가 된다. 우리 페이지는 `userForm`으로 쓰고 있으니 `@ModelAttribute("userForm") UserEntity`처럼 이름을 지정해줘야 맞는다. 페이지 쪽 이름을 `userEntity`로 바꿔도 된다.

폼 구성

- `<form th:action="@{/users/add}" method="post">`로 등록 버튼을 눌렀을 때 요청 경로를 정한다. 원래 html은 `action`인데 타임리프라서 `th:action`이다.
- 입력 필드는 `th:field="*{name}"`처럼 쓴다. 이걸 쓰면 렌더링될 때 `id`, `name`, `value` 속성이 한꺼번에 만들어진다. 브라우저에서 검사로 확인해보면 `id="name" name="name"`이 만들어져 있다.
- `id`가 필요한 이유는 `label for`와 연결하기 위해서다. 라벨을 눌러도 입력창에 포커스가 간다. 만약 `id`를 빼면 warning이 뜬다.
- `name` 속성은 엔티티의 필드와 매핑된다. 입력한 값이 엔티티의 setter(`setName`, `setEmail`)를 통해 들어가고, 화면에 뿌릴 때는 getter를 통해 읽는다. 필드는 private이라서 외부 접근은 이렇게 setter와 getter를 거친다. 세터 주입 때와 비슷한 원리라고 이해했다.

등록 처리 (POST)

- 파라미터를 `@Valid @ModelAttribute("userForm") UserEntity userForm, BindingResult result` 형태로 받는다. 폼에서 넘어온 객체를 받는 것이고, `@Valid`로 입력 항목 검증도 한다.
- `result.hasErrors()`가 true면 등록하지 않고 `add-user` 페이지를 그대로 다시 보여준다. 이 페이지에 머물면서 오류 메시지를 계속 뿌린다.
- 오류가 없으면 `userRepository.save(userForm)` 후 `redirect:/users/index`를 반환한다.
- 처음에는 모델에 목록을 다시 담아서 index로 보내려고 했는데, 이건 목록 조회 메서드가 이미 하는 일과 똑같은 코드다. 그래서 `redirect:`를 쓰면 된다. `redirect:`는 스프링이 예약해둔 접두어로, 그 경로의 컨트롤러 메서드를 다시 실행시킨다. 그래서 `Model` 파라미터가 필요 없어진다.

엔티티 검증 어노테이션

- 원래는 엔티티가 아니라 DTO에 검증을 거는 게 맞지만 이번엔 그냥 엔티티에 걸었다.
- 이름은 `@NotEmpty(message = "이름은 필수 입력 항목입니다.")`로 걸었다. NotEmpty는 공백 한 칸은 허용한다.
- 이메일은 `@NotBlank`와 `@Email`을 걸었고 `@Email`은 메시지를 안 줘서 기본 메시지(올바른 형식의 이메일 주소여야 합니다)가 나온다.
- 테스트해보니 이름을 공백 한 칸으로 넣으면 통과, 이메일을 공백으로 넣으면 필수 오류, 이메일 형식이 아니면 형식 오류가 나왔다. 정상 입력하면 등록되고 바로 목록으로 간다. 한글도 잘 들어간다.

<details>
<summary>등록 코드</summary>

```java
// 엔티티에 검증 어노테이션
@Column(nullable= false)
    @NotEmpty(message = "Name(이름)은 필수 입력 항목입니다.")
    private String name;

    @Column(unique = true, nullable= false)
    @NotBlank(message = "Email 주소는 필수 입력 항목입니다.")
    @Email
    private String email;
```

```java
 // 사용자 등록 Form 로딩
    @GetMapping("/users/signup")
    public String showSignUpForm(@ModelAttribute("userForm") UserEntity user) {
        return "add-user";
    }

    @PostMapping("/users/adduser")
    public String signUpUser(
            @Valid @ModelAttribute("userForm") UserEntity user,
            BindingResult bindingResult, Model model) {
            // 입력 항목 검증 오류가 있다면 add-user.html 페이지로 포워딩 해라
            if(bindingResult.hasErrors()) {
                return "add-user";
            }
            // user 등록
            userRepository.save(user);

        return "redirect:/users/index";
    }
```

```html
<form action="#" th:action="@{/users/adduser}" th:object="${userForm}" method="post">
    <label for="name">Name</label>
    <!--th:field => id="name", name="name" value="" -->
    <input type="text" th:field="*{name}" id="name">
    <span th:if="${#fields.hasErrors('name')}" th:errors="*{name}"></span>
    <br/>
    <label for="email">Email</label>
    <!--th:field => id="email", name="email" value="" -->
    <input type="text" th:field="*{email}" id="email">
    <span th:if="${#fields.hasErrors('email')}" th:errors="*{email}"></span>
    <br/>
    <input type="submit" value="Add User">
</form>
```

</details>

### 검증 오류를 화면에 표시하기

- 어제는 어드바이스에서 BindingResult를 꺼내서 JSON으로 응답을 줬는데, 타임리프 화면에서는 페이지에 계속 머물면서 옆에 오류 메시지를 보여줘야 한다.
- `#fields`는 스프링의 BindingResult를 타임리프에서 쉽게 쓰도록 만든 유틸리티 객체다. 스프링 쪽 BindingResult가 모델로 넘어와서 `#fields`로 노출된다. 공식 문서(타임리프 스프링의 Validation and Error Messages)에서 확인했다.
- `#fields.hasErrors('name')`으로 해당 필드에 오류가 있는지 묻고, `th:errors="*{name}"`으로 그 필드의 오류 메시지를 출력한다. 메시지를 안 줬으면 어노테이션의 기본 메시지가 나온다.
- 유효성 어노테이션 중 `@Valid`는 자카르타 쪽, `@Validated`는 스프링 쪽이다. 둘 중 아무거나 써도 된다. 비슷하게 `@Transactional`도 스프링 것과 자카르타 것이 따로 있다.
- 오류가 있을 때만 스타일을 입히고 싶으면 `th:class`를 조건과 같이 쓴다. 예를 들어 `th:class="${#fields.hasErrors('name')} ? 'field-error'"`. 일반 `class`는 항상 고정으로 적용되고, `th:class`는 조건을 만족할 때만 적용하게 할 수 있다. `th:errorclass`라는 속성도 있어서 오류일 때 적용할 클래스 이름을 바로 적을 수도 있다.
- 중간에 CSS 클래스 개념을 다시 짚었다. CSS 파일에서 `.card`처럼 점과 이름으로 정의한 걸 HTML에서 `class="card"`로 가져다 쓴다. 이때 `class`가 가리키는 건 CSS 클래스 이름이다.

### 수정

흐름은 수정 링크 클릭, 먼저 DB 조회해서 수정 폼에 값 채워서 보여주기, 수정 버튼 누르면 수정 처리 순서다.

수정 폼 띄우기 (GET `/users/edit/{id}`)

- 링크의 id는 동적인 값이라서 `@PathVariable Long id`로 받는다.
- `userRepository.findById(id)`로 조회하고, 값이 없으면 `IllegalArgumentException`을 던진다. 링크가 id 기준으로 만들어지니까 거의 날 일은 없다.
- 조회한 엔티티를 `model.addAttribute("userForm", user)`로 담아서 `update-user` 페이지로 보낸다. 모델 이름은 페이지의 `th:object`와 맞춰야 한다. 그러면 입력창에 DB에서 읽어온 이름과 이메일이 채워진다.
- 이메일은 수정하면 안 되니까 `readonly` 속성을 줬다. 이름만 수정 가능하다.

수정 처리 (POST `/user/update/{id}`)

- 데이터를 변경하는 요청은 GET으로 하면 안 되고 POST로 한다.
- 파라미터는 세 개다. `@PathVariable Long id`, `@Valid @ModelAttribute("userForm") UserEntity userForm`, `BindingResult result`.
- 오류가 있으면 수정 페이지에 머물러야 하는데, 이때 폼에서 id가 사라지니까 `userForm.setId(id)`로 id를 다시 넣어준다.
- 오류가 없으면 `userRepository.save(userForm)`로 저장하고 목록으로 redirect한다. 폼에서 수정한 이름이 userForm 객체에 담겨 있어서 그대로 저장하면 값이 바뀐다.
- 테스트하다가 경로에서 `users`를 빠뜨려서 404가 났는데, 요청 처리 자체는 되어서 데이터는 변경돼 있었다. 경로를 고치고 다시 해보니 정상 동작했다.

<details>
<summary>수정 관련 코드</summary>

```java
// 사용자 수정 Form 로딩
    @GetMapping("/users/edit/{id}")
    public String showUpdateForm(@PathVariable Long id, Model model) {
        UserEntity user = userRepository.findById(id)
                .orElseThrow(()-> new IllegalArgumentException("Invalid user Id: " + id));
        // DB 정보 포함한 UserEntity를 update-user 페이지에 "userForm"이라는 이름으로 공유
        model.addAttribute("userForm", user);
        return "update-user";
    }

    // 사용자 수정 처리하기
    @PostMapping("/user/update/{id}")
    public String updateUser
            (@PathVariable Long id,
             @Valid @ModelAttribute("userForm") UserEntity user,
             BindingResult bindingResult) {
        if(bindingResult.hasErrors()) {
            user.setId(id);
            return "update-user";
        }
        userRepository.save(user);
        return "redirect:/users/index";
    }
```

```html
<form action="#" th:action="@{/user/update/{id}(id=*{id})}" th:object="${userForm}" method="post">
    <label for="name">Name</label>
    <input type="text" th:field="*{name}" id="name">
    <span th:if="${#fields.hasErrors('name')}" th:errors="*{name}"></span> <br />
    <label for="email">Email</label>
    <input type="text" th:field="*{email}" id="email" readonly>
    <span th:if="${#fields.hasErrors('email')}" th:errors="*{email}"></span> <br />
    <input type="submit" value="Update User">
</form>
```

</details>

### 타임리프를 쓰는 상황 (정리)

- 리액트 같은 CSR 방식이 일반 사용자용 화면에 많이 쓰이는데, 내부 직원이나 관리자만 쓰는 관리자 페이지는 타임리프 같은 SSR로 만드는 경우가 많다.
- SSR은 프론트와 백을 따로 안 나눠도 되고 난이도가 낮다. 그리고 토큰이 아니라 세션으로 인증할 수 있어서 세션 타임아웃을 길게 주기도 쉽다.
- CSR은 서버가 데이터만 주면 되니 서버는 간단해지지만 클라이언트가 많이 복잡해진다. 역시 장단점이 있어서 뭐가 무조건 좋은 건 아니다.

---

## 6. 에러 페이지 커스터마이징

- 없는 페이지를 요청하면 기본적으로 톰캣/스프링이 띄워주는 에러 화면이 나온다. 실제 서비스에서는 이걸 그대로 보여주지 않고 자체 에러 페이지를 띄운다.
- 규칙은 `static/error` 폴더를 만들고 안에 에러 코드와 같은 이름의 html을 넣는 것이다. `404.html`을 만들면 404 에러가 났을 때 이 페이지가 나온다.
- `4xx.html`처럼 쓰면 4로 시작하는 에러를 한꺼번에 처리하고, `500.html`처럼 특정 코드 페이지를 따로 만들 수도 있다. 패턴은 `5xx.html` 같은 식으로 맞추면 된다.
- 직접 간단한 404 페이지를 만들고 서버를 재시작해서 없는 경로로 들어가보니 내가 만든 페이지가 나왔다.

---

## 7. 액추에이터와 스프링 부트 어드민

### 액추에이터

- 운영 환경에서 앱이 잘 살아있는지 확인하고 상태를 모니터링할 수 있게 해주는 기능이다. 나중에 배포하거나 스프링 클라우드를 할 때 헬스 체크용으로 기본이 되니까 꼭 알고 있어야 한다.
- 엔드포인트 형태로 정보를 JSON으로 제공한다. 이미 의존성은 추가되어 있었다.
- `localhost:8080/actuator`로 가보면 기본으로는 `health` 정도만 열려 있다. 대부분 숨겨져 있다.
- 열어주려면 `application.properties`에 `management.endpoints.web.exposure.include`를 설정한다. 모두 열려면 `*`, 일부만 열려면 엔드포인트 id를 콤마로 적는다. 모두 여는 건 위험해서 실제로는 필요한 것만 여는 게 좋다. 그리고 이 경로는 관리자만 볼 수 있게 로그인을 걸어야 한다.
- 대표적인 엔드포인트들
  - `health`: 상태 확인
  - `beans`: 스프링 빈 목록 전체
  - `env`: 환경 변수와 프로퍼티
  - `configprops`: 설정 프로퍼티 클래스(우리가 만든 것, 하이버네이트, 잭슨 등)에 담긴 값
  - `mappings`: 컨트롤러의 경로와 메서드 매핑 정보
  - `loggers`: 로그 레벨
  - `threaddump`, `heapdump`: 스레드와 힙 덤프
  - `scheduledtasks`: 스케줄링 작업 현황
  - `caches`, `flyway`, `prometheus` 등
- JSON이 그냥 보면 읽기 어려워서 크롬 확장 프로그램 JSON Viewer 계열을 설치했다. 링크 연결도 되고 펼치고 접기도 되고 다크 모드도 지원한다. 이 김에 React Developer Tools 확장도 소개받았다. 개발자 도구에서 리액트 컴포넌트 목록을 볼 수 있어서 많이 쓴다고 한다.

<details>
<summary>설정 코드</summary>

```properties
# 전체 노출 (실습용)
# actuator endpoints
management.endpoints.web.exposure.include=*
```

</details>

### 스프링 부트 어드민

- 액추에이터가 주는 JSON을 시각화해서 보여주는 대시보드가 스프링 부트 어드민(codecentric)이다.
- 구조는 서버와 클라이언트로 나뉜다.
  - 어드민 클라이언트: 모니터링 대상이 되는 앱. 며칠째 만들고 있는 우리 앱이 이 역할이다. 의존성(`spring-boot-admin-starter-client`)을 추가하고 서버 주소를 적어준다.
  - 어드민 서버: 모니터링 화면을 제공하는 별도 프로젝트. 제공받은 어드민 서버 프로젝트를 압축 풀어서 새 창으로 열었다. pom.xml의 자바 버전이 21로 되어 있어서 17로 바꾸고 sync 하고, 프로젝트 구조에서 JDK도 17로 맞췄다.
- 서버 쪽은 할 게 거의 없다. 스타터 서버 의존성을 넣고 메인 클래스에 `@EnableAdminServer`만 붙이면 된다. 이 서버는 톰캣이 아니라 넷티 기반이라 비동기 방식이다. 포트는 8090으로 줬다(포트는 아무거나 해도 된다).
- 우리 앱의 `application.properties`에 서버 주소를 적어서 클라이언트로 등록되게 한다. 그러면 `localhost:8090` 화면의 애플리케이션 목록에 우리 앱이 뜬다.
- 파이썬에서도 비슷한 걸 pyctuator로 쓸 수 있다고 한다.

<details>
<summary>어드민 설정 코드</summary>

```java
// 어드민 서버 프로젝트 메인 클래스
@SpringBootApplication
@EnableAdminServer
public class MySpringBootAdminApplication {

	public static void main(String[] args) {
		SpringApplication.run(MySpringBootAdminApplication.class, args);
	}
}
```

```properties
# 어드민 서버 프로젝트
server.port=8090
```

```properties
# 우리 앱(어드민 클라이언트) 쪽
spring.boot.admin.client.url=http://localhost:8090
```

</details>

### 어드민 화면에서 본 것들

- 헬스 체크 상태, 활성 스레드 수와 데몬 스레드 수가 실시간으로 나온다.
- 가비지 컬렉션 횟수, 힙 영역과 힙이 아닌 영역의 메모리 사용 현황.
- Metrics: 보고 싶은 지표를 추가해서 볼 수 있다. 예를 들어 히카리 커넥션 풀의 최대 커넥션 수, 풀 사이즈 같은 것.
- Environment: 우리가 만든 환경변수뿐 아니라 시스템 프로퍼티, 시스템 환경변수 등 내부적으로 설정된 것도 많다. 우선순위는 시스템 프로퍼티가 제일 높다. 필터에 `my`를 치면 만든 설정이 나온다.
- Beans: 필터로 찾아보면 우리가 만든 레파지토리, 컨트롤러 빈이 보인다.
- Configuration Properties: 우리가 만든 properties 클래스와 하이버네이트, 잭슨 같은 서드파티 설정 클래스에 담긴 값.
- Loggers: 로그 레벨을 화면에서 바로 바꿀 수 있다. 예를 들어 우리 패키지만 debug로 낮추는 식.
- Mappings: 필터는 없어서 Ctrl+F로 찾는다. 경로가 어떤 컨트롤러 메서드에 연결되는지 나온다.
- 로그 파일, 스레드 덤프, 힙 덤프도 볼 수 있다.
- 배포 시에는 Dockerfile에 `HEALTHCHECK`를 넣어서 일정 간격(예: 30초)으로 `/actuator/health`를 호출해서 컨테이너가 살아있는지 확인한다. 타임아웃(3초)과 기동 유예 시간(예: 60초)도 설정한다. 

---

## 8. 스프링 시큐리티

### 의존성만 추가했을 때

- `spring-boot-starter-security`를 pom에 추가하고 sync, 서버를 재시작하면 `localhost:8080`에 접속하자마자 로그인 창이 뜬다. 액추에이터 화면도 로그인이 필요해진다.
- 기본 임시 유저가 하나 만들어진다. 사용자 이름은 `user`이고 비밀번호는 서버 시작할 때 콘솔 로그에 `Using generated security password: ...` 형태로 나온다. 서버를 다시 켤 때마다 바뀐다(저장해두면 안 된다). 이 유저는 메모리에 만들어지는 유저다.
- 로그인에 성공하면 `JSESSIONID`라는 쿠키가 만들어진다. 개발자 도구(F12)의 Application, Cookies에서 확인했다. 이 쿠키가 있으면 이미 로그인된 상태로 취급되고 로그인 창이 안 뜬다.
- 로그아웃 기능을 아직 안 만들었기 때문에 다시 로그인 창을 보려면 이 쿠키를 지우고 새로고침하면 된다. 테스트할 때 쿠키를 지워야 한다는 걸 기억하자.

### 폼 로그인과 토큰 인증

- 지금 방식은 폼 로그인이다. 서버가 세션을 유지하고 쿠키로 세션 id를 주고받는다. 그래서 타임리프로 만든 SSR 페이지를 보호할 때는 폼 로그인을 쓸 수 있다. 브라우저와 서버 사이에 세션이 유지되니까.
- 리액트 같은 CSR 클라이언트와 REST API 서버가 완전히 분리된 구조에서는 세션 유지가 안 돼서 폼 로그인을 못 쓰고 토큰 인증을 쓴다.
- JWT는 JSON 형식으로 토큰을 만들어서 주고받는 규격이고, 이걸 구현한 의존성이 jjwt다. 학생 예제(리액트 클라이언트)에는 JWT를 적용하고, 오늘 만든 타임리프 쪽에는 폼 인증을 쓸 계획이다.
- 시큐리티를 다 하고 나면 학생 예제로 돌아가서 일대일 연관관계 등을 한다고 한다.

---

#LGCNS #LGCNS7기 #LGCNS7기TIL #내일배움카드 #K-DT

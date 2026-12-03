# [Day 28]  LG CNS AM Inspire Camp 7기 TIL
작성일: 2026.12.03 (목) | 과목: AI 서비스 개발을 위한 백엔드

## 오늘 학습한 주제

- Spring Security
- 스트림과 함수형 프로그래밍 정리
- Spring Boot 소개 다시 읽기
- JPA 일대일 연관관계

---

## 1. Spring Security

### 1-1. 인증과 인가

- 인증은 "너 누구냐"를 확인하는 거고, 인가(권한)는 인증된 사람이 "이걸 해도 되는 사람이냐"를 확인하는 거다.
- 순서는 항상 인증이 먼저다. 인증에 실패하면 401, 인증은 됐는데 권한이 부족하면 403이 나온다.
- 보안 사고는 대부분 인증이나 권한 체크가 허술한 곳에서 터진다고 한다.
- Spring Security에서는 인증 처리는 웹 시큐리티가 하고, 권한 체크는 메서드 시큐리티가 한다고 이해하면 된다.
- 인증 방식은 크게 두 갈래로 나눠서 봤다.
  - 폼 로그인 방식 (베이직 인증 포함): 서버 사이드 렌더링(타임리프 등)이나 세션을 쓸 수 있을 때 쓰는 방식. 어제 별도 로그인 폼을 안 만들었는데도 로그인 화면이 떴던 게 Spring이 기본으로 제공하는 로그인 화면이라서 그랬다. 타임리프로 로그인 폼을 따로 만들 수도 있다.
  - 토큰 방식: REST API처럼 세션을 못 쓰는 경우에 쓰는 방식. OAuth가 API 인증 전체의 표준(프레임워크)이고, 그걸 기반으로 만들어진 JSON 형식의 웹 토큰이 JWT다. 우리는 JWT를 쓸 예정이다.

### 1-2. 인증 처리 흐름

우리가 직접 만들어야 하는 건 UserDetailsService 쪽 일부뿐이고 나머지는 이미 다 만들어져 있다.

- 브라우저에서 아이디/비밀번호를 입력하고 로그인 요청을 보낸다.
- 맨 앞단에서 인증 필터가 요청을 가로채서 아이디와 비밀번호를 꺼낸다.
- 꺼낸 값을 `UsernamePasswordAuthenticationToken`에 담는다. 이 시점은 검증이 아니라 그냥 입력값을 담아두는 단계다.
- 필터가 이 토큰을 `AuthenticationManager`에 넘긴다. 매니저는 인터페이스이고 구현체가 `ProviderManager`다. `authenticate` 메서드로 인증을 처리한다.
- `ProviderManager`가 실제 인증을 담당하는 `AuthenticationProvider`에게 위임한다. 실질적인 일은 이 프로바이더가 한다.
- 프로바이더는 `UserDetailsService`의 `loadUserByUsername`을 호출해서 저장소에서 사용자 정보를 가져온다.
- 사용자가 없으면 예외를 던지고, 있으면 `UserDetails` 객체에 담아서 돌려준다. (스프링이 기본 제공하는 구현체가 `User`다.)
- 프로바이더가 입력한 비밀번호와 `UserDetails`에 담긴 암호화된 비밀번호를 `PasswordEncoder`로 비교한다. 틀리면 예외, 맞으면 인증 성공이다.
- 인증에 성공하면 `Authentication` 객체가 만들어지고, 이걸 `SecurityContextHolder` 안의 `SecurityContext`에 저장한다. 그다음 요청부터는 컨텍스트에 `Authentication`이 있으면 이미 로그인한 상태로 판단한다.
- 성공하면 `AuthenticationSuccessHandler`, 실패하면 `AuthenticationFailureHandler`가 실행된다.

정리하면 `UserDetailsService`는 조회 담당이고, `AuthenticationProvider`가 가져온 정보로 실제 비교와 검증을 하는 담당이다.
<details>
  <summary>수업에서 사용한 이미지</summary>
  <img width="859" height="494" alt="image" src="https://github.com/user-attachments/assets/672b786a-651d-49fa-925e-b970e71f94c9" />

</details>

### 1-3. BCryptPasswordEncoder

- `PasswordEncoder` 인터페이스의 구현체고, 빈으로 등록해서 쓴다.
- 단방향 해시라서 복호화가 안 된다. 일반 암호화처럼 되돌리는 게 아니라, 로그인할 때 입력한 값을 같은 방식으로 변환해서 저장된 값과 비교하는 구조다. 비교는 `matches`가 해준다.
- 블로피시 기반 알고리즘을 변형한 방식이라고 한다. SHA-256 같은 해시는 계산이 너무 빨라서 GPU로 마구 대입하면 뚫릴 수 있으니까, 비밀번호 저장용으로는 일부러 연산을 느리게 만든 알고리즘이다. 연산 강도(cost) 기본값은 10이다.
- `encode`를 호출할 때마다 랜덤한 솔트(16바이트)가 들어가서 같은 평문이어도 결과가 매번 다르다. 미리 계산해둔 해시표로 공격하는 걸 막아준다.
- 결과 문자열은 `$버전$연산강도$` 뒤에 솔트 22글자 + 해시값 31글자 형태다. 솔트가 결과 안에 같이 들어가 있어서 DB에 솔트를 따로 저장할 필요가 없다. 솔트는 비밀 키가 아니라 계정마다 다른 랜덤값이라 노출돼도 괜찮다고 한다.
- 평문 그대로 저장하면 로그에 인코딩된 비밀번호가 BCrypt 형태가 아니라는 경고가 뜨고 인증이 안 된다. 반드시 인코딩해서 저장해야 한다.

### 1-4. 1단계: 메모리 방식 사용자로 구조 익히기

- 처음엔 DB 없이 `InMemoryUserDetailsManager`로 메모리에 사용자 두 명을 만들었다. 이 클래스는 `UserDetailsService`를 구현한 클래스고, 데모나 테스트 용도로 쓰는 거다.
- 관리자(ADMIN 롤)와 일반 사용자(USER 롤) 두 명을 만들고 비밀번호는 `encode` 해서 넣었다.
- 시큐리티 의존성만 추가했을 땐 콘솔에 기본 사용자 비밀번호가 찍혔는데, 이건 개발용으로만 써야 한다. 우리가 `UserDetailsService`를 빈으로 직접 등록하면 이 자동 생성 사용자는 안 만들어진다.
- 시큐리티 관련 클래스는 `security` 패키지를 따로 만들어서 모았다.

<details>
<summary>SecurityConfig 코드</summary>

```java
@Configuration
//웹시큐리티(인증) 활성화
@EnableWebSecurity
//메서드시큐리티(권한체크) 활성화
@EnableMethodSecurity
public class SecurityConfig {
    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }

    //UserDetailsService 인터페이스를 구현한 클래스가 InMemoryUserDetailsManager 이고,
    //인증처리 될 때 InMemoryUserDetailsManager의 UserDetails 리턴타입인 loadUserByUsername(username) 메서드가 호출됨
    @Bean
    public UserDetailsService userDetailsService(PasswordEncoder encoder) {
        //ADMIN Role
        UserDetails admin = User.withUsername("adminboot")
                .password(encoder.encode("pwd1"))
                .roles("ADMIN")
                .build();
        //User Role
        UserDetails user = User.withUsername("userboot")
                .password(encoder.encode("pwd2"))
                .roles("USER")
                .build();
        return new InMemoryUserDetailsManager(admin, user);
    }

    @Bean
    public UserDetailsService userDetailsService() {
        return new UserInfoUserDetailsService();
    }

    @Bean
    public AuthenticationProvider authenticationProvider(){
        DaoAuthenticationProvider authenticationProvider =
                new DaoAuthenticationProvider(userDetailsService());
        //authenticationProvider.setUserDetailsService(userDetailsService());
        authenticationProvider.setPasswordEncoder(passwordEncoder());
        return authenticationProvider;
    }

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        return http.csrf(csrf -> csrf.disable())
                .authorizeHttpRequests(auth -> {
                    //"/api/users/welcome" 경로는 인증 필요 없음
                    auth.requestMatchers("/api/users/welcome","/api/userinfos/new").permitAll()
                            //"/api/users/**" 경로는 인증을 해야만 접근 가능함
                            .requestMatchers("/api/users/**").authenticated();
                })
                .formLogin(withDefaults())
                .build();
    }


}
```

</details>

### 1-5. 경로별 접근 제어와 필터 체인

- `SecurityFilterChain` 빈을 만들어서 어떤 경로는 열어주고 어떤 경로는 인증을 걸지 설정한다.
- `csrf`는 토큰을 발행해서 공격을 막는 기능인데, REST API 방식에서는 안 쓰니까 disable 했다.
- `/api/users/welcome`은 인증 없이 접근 가능(`permitAll`), 나머지 `/api/users/**`는 로그인 필요(`authenticated`)로 설정했다. 회원 등록 경로도 인증 없이 해야 하니까 나중에 열어줬다.
- `formLogin(withDefaults())`는 스프링이 제공하는 기본 로그인 화면을 그대로 쓴다는 뜻이다. `withDefaults`는 정적 메서드라서 static import 해서 쓴다.
- 테스트 흐름은 이랬다.
  - 인증 없이 `/api/users/welcome`으로 가면 바로 응답이 나온다.
  - `/api/users`로 가면 로그인 화면으로 리다이렉트된다.
  - 로그아웃 기능은 안 만들었으니까 개발자 도구에서 쿠키를 지워서 다른 계정으로 다시 로그인해봤다.
- 서블릿 필터는 서블릿 API의 기능이라 스프링 빈과 바로 연결이 안 된다. 그 사이를 이어주는 다리가 `DelegatingFilterProxy`다. 서블릿 컨테이너가 관리하는 필터와 스프링 컨테이너의 빈 필터를 연결해준다.
- 요청이 오면 시큐리티 필터 여러 개가 줄줄이 서 있는 필터 체인을 먼저 통과하고, 그다음에 서블릿이 우리 컨트롤러를 호출하는 구조다.
- 필터 체인은 여러 개 만들 수 있고 우선순위도 줄 수 있다. 타임리프(세션 사용, 로그인 페이지 URL과 로그아웃 설정 필요)용 체인과 REST API(세션 안 씀)용 체인을 따로 두는 식이다. 지금은 REST API용 하나만 만들었다.

### 1-6. 메서드 시큐리티로 권한 체크

- 설정 클래스에 `@EnableMethodSecurity`를 붙여서 활성화한다.
- 컨트롤러 메서드에 `@PreAuthorize`를 붙이면 메서드가 호출되기 전에 권한이 있는지 확인한다.
- `hasRole('ADMIN')`처럼 쓰면 앞에 `ROLE_`이 자동으로 붙어서 `hasAuthority('ROLE_ADMIN')`과 같다. 롤을 정의할 때 `ROLE_`을 안 붙여도 알아서 붙여준다고 한다.
- 실습은 전체 목록 조회는 ADMIN만, 개별 조회는 USER 롤만 가능하게 걸어봤다. 일부러 반대로도 접근해서 권한 오류가 나는지 확인했다.
- 권한이 없을 때 메시지는 Access Denied로 잘 나오는데 상태 코드는 403이 아니라 500이 나왔다. 이유는 권한 예외도 우리가 만든 전역 예외 처리에서 런타임 예외로 같이 잡혀서 500으로 통일돼버렸기 때문이다. 예외 객체에 상태 코드 정보가 없어서 그냥 받아서 뿌릴 수도 없다. `instanceof`로 분기하는 것도 좋은 방법은 아니라서, 401/403은 나중에 별도 예외 처리 클래스를 추가해서 제대로 처리할 예정이다.

<details>
<summary>메서드 시큐리티 적용 컨트롤러 코드</summary>

```java
@RestController
@RequestMapping("/api/users")
@RequiredArgsConstructor
public class UserRestController {\

//User 목록조회
    @GetMapping
    //Admin Role 사용자만 접근 가능
    @PreAuthorize("hasAuthority('ROLE_ADMIN')")
    public List<UserEntity> getUsers(){
//        List<UserEntity> userEntityList = userRepository.findAll();
//        return userEntityList;
        return userRepository.findAll();
    }

    //Id(PK)로 User 조회
    @GetMapping("/{id}")
    //User Role 사용자만 접근 가능
    @PreAuthorize("hasAuthority('ROLE_USER')")
    public UserEntity getUserById(@PathVariable Long id){
        Optional<UserEntity> optionalUser = userRepository.findById(id);
        //orElseThrow(Supplier) T get() : () -> X
        // X extends Throwable
        UserEntity user = getOrElseThrow(optionalUser);
        return user;

        //return userRepository.findById(id)
        //           .orElseThrow(() -> new BusinessException("User Not Found", HttpStatus.NOT_FOUND));
    }

    //인증없이 접근할 수 있는 메서드
    @GetMapping("/welcome")
    public String welcome() {
        return "Welcome this endpoint is not secure";
    }
}
```

</details>

### 1-7. 2단계: DB 연동 인증

메모리 대신 DB 테이블에 이메일과 암호화된 비밀번호를 저장해서 인증하는 방식으로 바꿨다. 로그인 아이디로는 이메일을 쓰고, 이메일에 unique를 걸었다.

만들어야 하는 클래스는 이렇게 네 종류다. 전체 아키텍처는 그대로 두고 이것들만 끼워 넣으면 된다.

- `UserInfo` 엔티티: 테이블과 매핑되는 용도. id, name, email(unique), password, roles를 가진다. roles는 `ROLE_ADMIN,ROLE_USER`처럼 쉼표로 이어진 문자열로 저장한다.
- `UserInfoRepository`: `findByEmail`이 `Optional<UserInfo>`를 반환한다.
- `UserInfoUserDetails`: `UserDetails`를 구현한 클래스. 엔티티를 그대로 쓰면 안 되는 이유는, 시큐리티가 인증 처리할 때 쓰는 건 `UserDetails` 타입이고 거기 있는 `getUsername`, `getPassword`, `getAuthorities` 같은 메서드를 호출하기 때문이다. 그래서 생성자에서 엔티티 값을 꺼내 필드에 옮겨 담는다.
- `UserInfoUserDetailsService`: `UserDetailsService`를 구현하고 `loadUserByUsername`을 오버라이딩한다. 이메일로 조회해서 없으면 `UsernameNotFoundException`을 던진다.

- DB에는 문자열로 저장돼 있지만 시큐리티에 넘길 때는 `GrantedAuthority` 객체여야 한다.
- 쉼표로 `split` 하면 문자열 배열이 되고, `Arrays.stream`으로 스트림을 만들고, `map`으로 각 롤 이름을 `SimpleGrantedAuthority`로 바꾸고, 마지막에 리스트로 모은다.
- 여기서 `toList()`를 쓰면 안 됐다. 반환 타입은 `List<GrantedAuthority>`인데 스트림에 담긴 건 `SimpleGrantedAuthority`라서 타입이 정확히 일치하지 않아 컴파일 에러가 난다. 이럴 땐 예전 방식인 `collect(Collectors.toList())`를 써야 부모 타입으로 받을 수 있다.

회원 등록용 컨트롤러도 하나 만들었다.

- 가입 기능이 없으니까 임의로 `UserInfo`를 등록하는 API를 만들었다.
- 요청으로 온 비밀번호를 `passwordEncoder.encode`로 암호화해서 다시 세팅하고 저장한다. 저장하고 나서 "이 이메일을 가진 사용자가 추가되었다"는 메시지를 돌려준다.
- 이 경로는 인증 없이 호출해야 하니까 `SecurityConfig`에서 `permitAll`로 열어줬다.
- 포스트맨에서 POST, Body는 raw JSON으로 관리자 계정(`ROLE_ADMIN,ROLE_USER`)과 일반 사용자 계정(`ROLE_USER`)을 등록했다. DB에서 보면 비밀번호가 BCrypt 문자열로 저장된 걸 확인할 수 있다.

<details>
<summary>UserInfo, UserDetails, UserDetailsService 코드</summary>

```java
@Entity
@Getter
@Setter
@AllArgsConstructor
@NoArgsConstructor
public class UserInfo {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String name;

    // 인증할 때 사용하는 username
    @Column(unique = true, nullable = false)
    private String email;

    @Column(nullable = false)
    private String password;

    @Column(nullable = false)
    private String roles;
}
```

```java
public interface UserInfoRepository extends ListCrudRepository<UserInfo,Long> {
    //인증할 때 username은 값은 email 주소로 입력함
    Optional<UserInfo> findByEmail(String email);
}
```

```java
public class UserInfoUserDetails implements UserDetails {

    private String email;
    private String password;
    private List<GrantedAuthority> authorities;
    private UserInfo userInfo;

    public UserInfoUserDetails(UserInfo userInfo) {
        this.userInfo = userInfo;
        this.email=userInfo.getEmail();
        this.password=userInfo.getPassword();
        //roles : ROLE_ADMIN,ROLE_USER
        //1단계 : Stream<String> 이 생성됨
        this.authorities= Arrays.stream(userInfo.getRoles().split(","))
                //2단계 : Stream<String> => Stream<SimpleGrantedAuthority> 로 변환
                .map(roleName -> new SimpleGrantedAuthority(roleName))
                //.map(SimpleGrantedAuthority::new)
                // 3단계 : Stream<SimpleGrantedAuthority> => List<SimpleGrantedAuthority> 변환
                .collect(toList());
    }

    /*
        ROLE_ADMIN,ROLE_USER 문자열을 콤마를 기준으로 Split 하면 String[] Array가 생성됨
        String[] Array로 Stream<String> 객체를 생성함
        Stream<String> => Stream<SimpleGrantedAuthority> => List<GrantedAuthority>
     */

    @Override
    public Collection<? extends GrantedAuthority> getAuthorities() {
        return authorities;
    }
    /*
        getUsername과 getPassword 메서드는
        AuthenticationManager가 인증처리를 할때 호출된다.
     */
    @Override
    public String getPassword() {
        return password;
    }

    @Override
    public String getUsername() {
        return email;
    }

    public UserInfo getUserInfo() {
        return userInfo;
    }

    @Override
    public boolean isAccountNonExpired() {
        return true;
    }

    @Override
    public boolean isAccountNonLocked() {
        return true;
    }

    @Override
    public boolean isCredentialsNonExpired() {
        return true;
    }

    @Override
    public boolean isEnabled() {
        return true;
    }
}
```

```java
@Service
public class UserInfoUserDetailsService implements UserDetailsService {
    @Autowired
    private UserInfoRepository userInfoRepository;
    @Autowired
    private PasswordEncoder passwordEncoder;

    @Override
    public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
//        Optional<UserInfo> optionalUserInfo = userInfoRepository.findByEmail(username);
//        Optional<UserInfoUserDetails> optionalUserInfoUserDetails =
//                optionalUserInfo.map(userInfoEntity -> new UserInfoUserDetails(userInfoEntity));
//        UserInfoUserDetails userDetails = optionalUserInfoUserDetails
//                .orElseThrow(() -> new UsernameNotFoundException("Security User Not Found " + username));
//        return userDetails;

        return userInfoRepository.findByEmail(username)
                .map(UserInfoUserDetails::new)
                .orElseThrow(()-> new UsernameNotFoundException("Security User Not Found " + username));
    }
}
```

```java
public String addUser(UserInfo userInfo) {
        //password 인코딩하기
        userInfo.setPassword(passwordEncoder.encode(userInfo.getPassword()));
        UserInfo savedUserInfo = userInfoRepository.save(userInfo);
        return savedUserInfo.getEmail() + " user added!!";
    }
```

</details>

### 1-8. DaoAuthenticationProvider 빈 등록

- 서비스를 만들고 바로 로그인해보니 `Invalid credentials`가 떴다. 원인은 두 가지였다.
  - 메모리 방식의 `UserDetailsService` 빈이 아직 남아 있어서 그게 쓰이고 있었다. 타입이 같으니까 주석 처리하고 DB용 서비스를 빈으로 쓰게 해야 한다.
  - DB 연동에서는 `DaoAuthenticationProvider`를 직접 빈으로 등록해줘야 한다.
- 처음에 `setUserDetailsService`로 하려니까 없어졌다. 시큐리티 7부터는 setter 방식이 없어지고 생성자로 `UserDetailsService`를 받는 방식으로 바뀌었다. 예전 자료를 보고 따라 하면 안 맞을 수 있다.
- 프로바이더에 `PasswordEncoder`도 같이 세팅한다.
- 이렇게 하고 나서 관리자 계정은 목록/개별 조회가 다 되고, 일반 사용자는 개별 조회만 되고 목록 조회하면 Access Denied(코드는 아직 500)가 나오는 걸 확인했다.
- 지금 상태에선 일반 사용자 1번이 다른 학생 번호도 조회할 수 있다. 나중엔 본인 데이터만 보게 하는 권한 체크도 해야 한다.

<details>
<summary>AuthenticationProvider 빈 등록 코드</summary>

```java
    @Bean
    public AuthenticationProvider authenticationProvider(){
        DaoAuthenticationProvider authenticationProvider =
                new DaoAuthenticationProvider(userDetailsService());
        //authenticationProvider.setUserDetailsService(userDetailsService());
        authenticationProvider.setPasswordEncoder(passwordEncoder());
        return authenticationProvider;
    }
```

</details>

- `UserDetailsService`만 구현하면 DB에서 사용자 정보를 꺼내오는 방법만 알려주는 거다. 꺼내온 정보와 입력한 비밀번호를 비교해서 인증을 완료하는 건 프로바이더 몫이다.
- 자동으로 연결해주는 경우도 있지만, 직접 빈으로 등록하면 어떤 방식으로 인증할지 명시적으로 보이고, 토큰 인증이나 API 키 인증처럼 여러 인증 방식이 같이 있을 때 관리하기 좋다고 한다.

### 1-9. 생성자 주입을 권장하는 이유

- 객체가 만들어질 때 필수 의존성이 반드시 들어오도록 강제된다.
- 필드를 `final`로 선언하면 초기화를 깜빡했을 때 컴파일 시점에 바로 오류가 나서, 실행 중에 NullPointerException이 터지는 걸 막을 수 있다. 필드에 `@Autowired`를 쓰면 안 붙여도 컴파일은 되고 실행해봐야 null인 걸 알게 된다.
- 한 번 생성된 뒤에 구현체가 바뀌는 일을 막을 수 있다.
- 순환 참조(A가 B를, B가 A를 의존)도 미리 걸러진다.
- 단위 테스트에서 가짜 객체(목 객체)를 생성자로 넘길 수 있다.

---

## 2. 스트림과 함수형 프로그래밍 정리

- `map`의 인자로 들어가는 함수형 인터페이스는 `Function<T, R>`이다. T를 받아서 R을 반환한다.
- 같이 나온 것들도 구분해뒀다.
  - `Consumer`: 입력만 있고 반환은 없다(void). 받아서 소비만 한다.
  - `Supplier`: 입력은 없고 출력만 있다. 값을 제공만 한다.
  - `Predicate`: T를 받아서 boolean을 반환한다.
- 권한 변환 코드에서는 T가 롤 이름 문자열, R이 `SimpleGrantedAuthority`다. 생성자가 롤 이름을 받으니까 `SimpleGrantedAuthority::new` 메서드 참조로 짧게 쓸 수 있다. 람다로 풀면 `roleName -> new SimpleGrantedAuthority(roleName)`이다.
- 스트림 결과를 리스트로 바꿀 때 지난번엔 `toList()`를 썼는데, 이건 자바 16부터 추가된 간편 메서드다. 원래는 `collect(Collectors.toList())`로 썼고, `Collectors`가 컬렉터를 만들어주는 팩토리 클래스다. `toSet`, `toMap`, `groupingBy` 같은 것도 있다.
- 간편 `toList()`는 스트림 요소 타입 그대로의 리스트만 만들 수 있어서, 이번처럼 부모 타입 리스트로 받으려면 `Collectors.toList()`를 써야 했다.
- `Optional`에도 스트림처럼 `map`이 있다. `Optional<UserInfo>`에 `map`을 쓰면 안에 든 값만 `UserDetails`로 바꿔서 다시 `Optional`에 담는다. 값이 없으면 그대로 빈 상태가 유지되고, `orElseThrow`에 `Supplier`로 예외를 넘기면 없을 때만 예외가 터진다.
- `findByEmail`이 반환하는 `UserInfoUserDetails`가 메서드 반환 타입인 `UserDetails`가 아니어도 되는 이유는 구현 클래스라서 부모 타입으로 반환할 수 있기 때문이다.

<details>
<summary>풀어쓴 버전과 한 줄 버전 비교</summary>

```java
    @Override
    public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
//        Optional<UserInfo> optionalUserInfo = userInfoRepository.findByEmail(username);
//        Optional<UserInfoUserDetails> optionalUserInfoUserDetails =
//                optionalUserInfo.map(userInfoEntity -> new UserInfoUserDetails(userInfoEntity));
//        UserInfoUserDetails userDetails = optionalUserInfoUserDetails
//                .orElseThrow(() -> new UsernameNotFoundException("Security User Not Found " + username));
//        return userDetails;

        return userInfoRepository.findByEmail(username)
                .map(UserInfoUserDetails::new)
                .orElseThrow(()-> new UsernameNotFoundException("Security User Not Found " + username));
    }

```

</details>

---

## 3. Spring Boot 소개 다시 읽기

- 단독 실행이 가능하고 운영 수준의 스프링 기반 앱을 쉽게 만들 수 있게 해준다.
- 스프링 플랫폼과 서드파티 라이브러리에 대해 의견이 반영된(정해진) 기본 구성을 제공한다. 잭슨, 커넥션 풀 히카리, 로그백, 하이버네이트 같은 것들이다.
- 톰캣이나 제티 같은 서블릿 컨테이너가 내장돼 있어서 war로 배포할 필요 없이 jar로 묶어서 실행하면 된다.
- 스타터 의존성은 관련 의존성을 묶어서 제공해서 빌드 설정을 단순하게 해준다. 예를 들어 `starter-data-jpa` 하나만 추가해도 하이버네이트 등이 같이 들어온다.
- 자동 설정 클래스를 이미 많이 만들어뒀다. API 문서에서 보면 웹 MVC, 데이터소스, 액추에이터, 몽고, 레디스, 엘라스틱서치, 잭슨 등 외부 의존성에 대한 설정 클래스가 엄청 많다.
- 액추에이터로 메트릭, 헬스 체크, 외부화된 설정 같은 운영 기능을 바로 쓸 수 있고, XML 설정은 필요 없다.

---

## 4. JPA 일대일 연관관계

어제까지는 `Student` 엔티티 하나만 다뤘고, 오늘은 학생 상세 정보 `StudentDetail`을 추가해서 일대일 관계를 만들었다.

### 4-1. 왜 연관관계 매핑이 필요한가

- 자바 객체는 참조 변수로 서로를 찾아가고(`student.getStudentDetail()`), 테이블은 외래 키로 조인해서 찾아간다. 이 둘의 차이를 메워주는 게 JPA의 연관관계 매핑이다.
- 학생 한 명은 상세 정보 하나만, 상세 정보 하나는 학생 한 명에게만 속하니까 일대일이다.
- 한 테이블에 컬럼을 다 넣을 수도 있지만, 필수가 아닌 추가 정보를 분리해두면 기본 조회가 가벼워진다.

### 4-2. 테이블과 엔티티 설계

- `student` 테이블은 id(PK), 이름, 학번이 있다.
- `student_detail` 테이블은 id(PK), 주소, 전화번호, 이메일, 생년월일, 그리고 외래 키 `student_id`가 있다. 외래 키에 unique가 걸려 있으니까 한 학생은 상세 정보를 하나만 가질 수 있다.
- 테이블에는 외래 키가 `student_detail` 쪽에만 있다. `student` 테이블에는 상세 정보를 가리키는 컬럼이 없다.
- 그런데 엔티티에서는 양방향으로 만들었다. 학생 기본 정보를 조회한 다음 상세 정보도 볼 수 있어야 업무상 자연스럽기 때문에, `Student`도 `StudentDetail`을 참조하게 했다. 그래서 서로 연관관계를 걸어줘야 한다.
- 전화번호는 unique true, 이메일도 unique true로 중복을 막았다. 이메일은 입력된 경우에만 중복이 안 되면 되니까 nullable을 막지 않고 unique만 걸었다. (unique 컬럼에도 null은 여러 개 들어갈 수 있다.) 주소와 생년월일은 필수가 아니라서 null을 허용했다.
- 이번 변경 범위는 이랬다.
  - `Student`에 상세 정보를 참조하는 필드 추가
  - `StudentDetail` 엔티티와 레파지토리 신규
  - 상세 정보용 DTO 두 개 추가
  - 서비스: 양방향 연결, 전화번호/이메일 중복 검사, 중복 시 에러 코드 추가

### 4-3. 어노테이션 정리

- `@OneToOne`: 일대일 관계 표시
- `@JoinColumn(name = "student_id", unique = true)`: 외래 키 컬럼을 지정한다. 외래 키를 가진 쪽에 쓴다. 학생 id 값이 이 컬럼에 들어가서 학생의 PK와 매핑된다.
- `mappedBy = "student"`: 외래 키를 갖고 있지 않은 반대쪽에 쓴다. 상대 엔티티에 있는 필드명을 적어준다. 이게 있어야 `Student`에서도 외래 키 관계를 통해 상세 정보를 볼 수 있다. 이걸 안 쓰면 연결을 못 찾는다.
- 연관관계의 주인은 외래 키를 가진 쪽이다. 개념상으로는 학생이 주인 같은데, 외래 키를 `StudentDetail`이 갖고 있으니까 `StudentDetail`이 주인이고 `Student`가 주인이 아닌 쪽이다. 용어가 헷갈리는데 외래 키 소유 기준이라고 외우면 된다.

<details>
<summary>StudentDetail, Student 엔티티 연관관계 코드</summary>

```java
//StudentDetail 클래스
@Entity
@Table(name = "student_details")
@NoArgsConstructor
@AllArgsConstructor
@Builder
@Getter
@Setter
//Owner(주인) - FK(외래키)를 가진 쪽이 주인임
public class StudentDetail {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "student_detail_id")
    private Long id;

    @Column
    private String address;

    @Column(nullable = false, unique = true)
    private String phoneNumber;

    @Column(unique = true)
    private String email;

    @Column
    private LocalDate dateOfBirth;

    //1:1 지연로딩
    @OneToOne(fetch = FetchType.LAZY)
    //@JoinColumn은 FK(외래키)에 해당하는 어노테이션
    @JoinColumn(name = "student_id", unique = true)
    private Student student;
}
```

```java
    @OneToOne(fetch = FetchType.LAZY,
            mappedBy = "student",
            cascade = CascadeType.ALL)
    private StudentDetail studentDetail;
```

</details>

### 4-4. cascade와 영속성 상태

- 학생이 삭제되면 상세 정보도 같이 삭제되는 게 맞다고 생각한다. 이렇게 두 엔티티의 생명주기를 같게 가져가는 설정이 `cascade`다.
- `cascade` 종류에는 `PERSIST`, `MERGE`, `REMOVE`, `DETACH`, 그리고 전부 포함하는 `ALL`이 있다.
- 영속성 상태 흐름을 다시 정리했다.
  - 그냥 만든 자바 객체(비영속)에서 `persist`를 호출하면 영속(managed) 상태가 된다. flush 하면 쿼리가 나간다.
  - 영속 상태에서 `detach`를 하거나 영속성 컨텍스트가 닫히면 준영속(detached) 상태가 된다. 서비스에서 트랜잭션이 끝나고 엔티티를 컨트롤러로 넘기면 준영속 상태가 된다.
  - 준영속 상태의 엔티티를 다시 영속 상태로 올리는 게 `merge`다. 컨트롤러 쪽에서 엔티티를 직접 고치고 `save`를 부르는 이유가 이거고, `save`가 내부적으로 `merge`를 호출한다.
  - 영속 상태에서 `remove`를 하면 삭제 상태가 된다.
- `cascade = ALL`이라서 `Student`만 `save`하면 `StudentDetail`도 같이 저장되고, `Student`를 지우면 상세 정보도 같이 지워진다. 그래서 `StudentDetailRepository.save`를 따로 호출할 필요가 없다.

### 4-5. 즉시 로딩과 지연 로딩

패치 전략은 연관된 엔티티를 언제 DB에서 가져올지 정하는 옵션이다.

- 즉시 로딩(`EAGER`): 엔티티를 조회할 때 연관된 엔티티도 바로 같이 가져온다. `@OneToOne`, `@ManyToOne`의 기본값이다. 학생을 조회하면 `left join`으로 상세 정보까지 한 번에 가져온다. 상세 정보를 안 쓰더라도 전화번호, 이메일 같은 게 이미 메모리에 올라와 있게 된다.
- 지연 로딩(`LAZY`): 처음엔 `Student`만 조회하고, 상세 정보 자리에는 실제 객체 대신 프록시(가짜 객체)를 넣어둔다. `getStudentDetail().getPhoneNumber()`처럼 실제 값을 꺼내 쓰는 순간에 초기화되면서 쿼리가 나간다. 안 쓰면 쿼리가 안 나간다.
- 지연 로딩 장점은 필요할 때만 조회하니까 불필요한 쿼리와 메모리 사용이 줄고 초기 조회가 빠르다는 점이다. 단점은 연관 엔티티를 쓸 때마다 추가 쿼리가 나갈 수 있어서 목록 조회에서 N+1 문제로 이어질 수 있다는 점과, 트랜잭션이 끝난 뒤에 프록시에 접근하면 `LazyInitializationException`이 날 수 있다는 점이다.
- 즉시 로딩 장점은 같이 조회되니까 추가 쿼리 신경 안 써도 된다는 점인데, 쓰지 않는 데이터까지 항상 가져오고 연관관계가 많아지면 조인이 계속 늘어서 어떤 쿼리가 나갈지 예측이 어렵다. 일대다에서는 N+1 문제를 더 크게 만든다.
- 일대일은 쿼리가 하나라서 즉시 로딩이어도 큰 이슈는 없다. 그래도 일대일이든 일대다든 패치 전략은 지연 로딩으로 통일하는 게 맞다고 하셨다. 일대다는 기본이 지연이라 안 써도 되지만 명시적으로 `LAZY`를 쓰는 습관을 들이라고 한다.

### 4-6. N+1 문제

- 쿼리 1번으로 N개를 가져왔는데 연관된 것들을 가져오느라 쿼리가 N번 더 나가는 문제다.
- 예를 들어 학과 하나를 조회했는데 즉시 로딩으로 학생이 2000명 연결돼 있으면, 학생 조회 쿼리가 2000번 나갈 수 있다. 학생 4명이면 1 + 4번, 총 5번 쿼리가 나간다. 
- 데이터가 적을 땐 티가 안 나는데 많아질수록 심각해진다. 즉시 로딩이 성능이 안 좋다고 하는 이유가 이거고, 메모리도 많이 쓴다.

### 4-7. 패치 조인

- 일반 조인은 조건을 걸기 위한 조인이고, select 대상은 여전히 `Student`뿐이다. `StudentDetail`은 지연 로딩 프록시로 남아 있고 나중에 쓰면 추가 쿼리가 나간다.
- 패치 조인(`join fetch`)은 연관된 엔티티까지 한 번의 SQL로 같이 select 해서 채워진 상태로 돌려준다. JPQL 전용 기능이다. 추가 쿼리가 안 생기니까 N+1을 해결할 수 있다.
- 패치 전략 자체는 지연 로딩으로 그대로 두고 필요한 쿼리에서만 선택적으로 쓸 수 있다는 게 장점이다.
- 패치 조인은 기본이 inner join이라서 상세 정보가 없는 학생은 결과에서 빠질 수 있다. 그런 학생도 포함하려면 `left join fetch`를 써야 한다. 지금 데이터는 상세 정보가 다 있어서 그냥 `join fetch`로 충분하다.
- 주의할 점도 있다.
  - 패치 조인 대상에 별칭을 붙여서 where 조건을 거는 건 원칙적으로 안 한다.
  - 일대다에서 패치 조인을 쓰면 중복 행이 생겨서 `distinct`가 필요하고, 페이징과 같이 쓰면 DB가 아니라 메모리에서 페이징이 돼서 위험하다. 이건 일대다 할 때 다른 방법으로 풀어야 한다.
- 일반 SQL의 inner join과 비슷하게 보면 이해가 쉽다. 학생 테이블과 상세 테이블을 학생 id가 같은 것끼리 묶어서 이름, 학번, 주소, 이메일을 한 번에 가져오는 것과 같은 느낌이다.

<details>
<summary>StudentDetail 레파지토리 코드</summary>

```java
//StudentDetailRepository 인터페이스
@Repository
public interface StudentDetailRepository extends JpaRepository<StudentDetail, Long> {
    
    Optional<StudentDetail> findByStudentId(Long studentId);
    
    @Query("SELECT sd FROM StudentDetail sd JOIN FETCH sd.student WHERE sd.id = :id")
    Optional<StudentDetail> findByIdWithStudent(@Param("id") Long id);
    
    boolean existsByPhoneNumber(String phoneNumber);
    
    boolean existsByEmail(String email);
}
```

</details>

### 4-8. 초기 데이터로 직접 확인

- 데이터 초기화용 러너에서 학생 8명을 만들었다. 1~7번은 상세 정보 값을 다 채우고, 8번 학생(헬렌)은 전화번호와 이메일만 넣었다.
- 상세 정보를 먼저 만들고, 학생을 만들면서 상세 정보를 연결하고, 양방향이니까 상세 정보 쪽에도 학생을 `set` 해줘야 한다. 한쪽만 연결하면 안 된다.
- 여러 건은 `List.of`로 묶어서 `saveAll`로 한 번에 저장했다.
- `StudentDetailRepository.save`를 한 번도 안 불렀는데 상세 정보까지 DB에 들어갔다. `cascade = ALL` 때문이다.
- DB 확인 결과 `student` 테이블에는 상세 정보 관련 컬럼이 없고, `student_detail` 테이블에 `student_id` 외래 키가 있다. 8번 학생은 주소와 생년월일이 null로 들어가 있었다.

<details>
<summary>양방향 연결 후 저장하는 코드</summary>

```java
    private Student createStudentWithDetail(String name, String studentNumber,
                                            String address, String phoneNumber, String email, LocalDate dateOfBirth) {
        //StudentDetail
        StudentDetail detail = StudentDetail.builder()
                .address(address)
                .phoneNumber(phoneNumber)
                .email(email)
                .dateOfBirth(dateOfBirth)
                .build();
        //Student
        Student student = Student.builder()
                .name(name)
                .studentNumber(studentNumber)
                //양방향 연관관계 설정 Student 객체와 StudentDetail 객체를 연결
                .studentDetail(detail)
                .build();

        //양방향 연관관계 설정 StudentDetail 객체와 Student 객체를 연결
        detail.setStudent(student);
        return student;
    }
```

</details>

---

#LGCNS #LGCNS7기 #LGCNS7기TIL #내일배움카드 #K-DT

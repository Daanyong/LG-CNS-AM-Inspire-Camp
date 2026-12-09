# [Day 32]  LG CNS AM Inspire Camp 7기 TIL
작성일: 2026.12.09 (수) | 과목: AI 서비스 개발을 위한 백엔드

## 오늘 학습한 주제

- Spring Security 동작 구조 (필터 기반)
- JWT 구조랑 주의할 점
- 패키지 구조와 구현한 것들
- JwtService
- JwtAuthenticationFilter와 SecurityConfig 설정
- 401, 403 에러가 어디서 처리되는지
- 메서드 단위 권한 제어 (@PreAuthorize)
- 로그인한 사용자를 학생과 연결하기
- OWASP 간단히 훑어보기
- Docker 설치
- ECMAScript 문법 (프론트엔드 준비)

---

## 1. Spring Security 동작 구조 (필터 기반)

### 요청이 처리되는 길

- 사용자 요청은 웹 컨테이너(톰캣, 서블릿 컨테이너)로 들어온다.
- 서블릿 앞단에 필터들이 있고, 요청은 무조건 필터를 먼저 거친 다음 DispatcherServlet을 지나 컨트롤러에 도착한다.
- 스프링 시큐리티는 이 서블릿 필터 API를 써서 동작한다. 그래서 컨트롤러에 닿기 전에 여러 보안 필터가 차례대로 실행된다.
- 필터 예시는 CORS 처리하는 CorsFilter, 토큰 검증하는 JwtAuthenticationFilter(우리가 만듦), 권한 확인하는 필터 등이 있다.
- 이 필터들을 묶어서 체인으로 관리하는 게 SecurityFilterChain이고, SecurityConfig에 설정한다.

### 각 부품의 역할

| 부품 | 역할 | 우리가 만드는가 |
|---|---|---|
| AuthenticationManager | 인증 요청을 받아서 Provider에게 위임 | X (빈으로 등록만) |
| DaoAuthenticationProvider | 실제 인증 수행. 아이디 조회하고 비밀번호 비교 | X |
| UserDetailsService | 사용자 이름(이메일)으로 사용자 정보 조회 | O (UserInfoUserDetailsService) |
| UserDetails | 인증에 필요한 정보(이름, 비밀번호, 권한) 담는 객체 | O (UserInfoUserDetails) |
| PasswordEncoder | 비밀번호 암호화하고 비교. BCrypt 사용 | X (빈으로 등록) |
| SecurityContextHolder | 인증 결과(Authentication) 보관 | X |
| JwtService | 토큰 생성, 검증 | O |
| JwtAuthenticationFilter | 요청마다 토큰 검증, Authentication 만들어서 SecurityContext에 저장 | O |

### 로그인 한 번이 처리되는 과정

1. UserInfoController에서 AuthenticationManager의 authenticate를 호출한다.
2. DaoAuthenticationProvider가 UserInfoUserDetailsService의 loadUserByUsername에 이메일을 넘긴다.
3. 서비스가 repository에서 이메일로 엔티티를 찾고, UserInfoUserDetails로 감싸서 돌려준다.
4. Provider가 BCryptPasswordEncoder의 matches로 입력한 비밀번호와 저장된 해시를 비교한다.
5. 실패하면 BadCredentialsException이 나서 401로 처리하고, 성공하면 우리가 만든 JwtService가 토큰을 생성한다.

### UserInfoUserDetails를 왜 만드나

시큐리티는 우리가 만든 엔티티 안에 뭐가 들어있는지 모른다. 그런데 DaoAuthenticationProvider가 인증할 때는 username, password, 권한 정보가 필요하다. 그래서 엔티티를 생성자로 넘겨서 거기서 정보를 꺼내 저장해두는 시큐리티용 객체가 UserDetails다. 시큐리티가 이걸 꺼내서 쓴다.

- 이메일을 username 자리에 넣는다 (로그인 아이디가 이메일이라서)
- roles가 null이어도 로그인에서 오류 안 나게 null이면 빈 문자열로 방어
- roles를 쉼표로 split해서 비어있지 않은 것만 SimpleGrantedAuthority로 바꿔서 리스트로 만든다 (GrantedAuthority와 SimpleGrantedAuthority가 상속 관계지만 타입이 달라서 List로 변환이 필요)
- 엔티티를 다시 꺼낼 수 있게 getUserInfo 메서드도 같이 둔다

<details>
<summary>UserInfoUserDetails 코드</summary>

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
        //roles 가 비어 있어도 로그인 과정에서 오류가 나지 않도록 방어한다
        String roles = userInfo.getRoles() == null ? "" : userInfo.getRoles();
        this.authorities = Arrays.stream(roles.split(","))
                .map(String::trim)
                .filter(role -> !role.isEmpty())
                .map(SimpleGrantedAuthority::new)
                .collect(Collectors.toList());
    }

    @Override
    public Collection<? extends GrantedAuthority> getAuthorities() { return authorities; }

    @Override
    public String getPassword() { return password; }

    @Override
    public String getUsername() { return email; }

    public UserInfo getUserInfo() { return userInfo; }
```

</details>

<details>
<summary>UserInfoUserDetailsService 코드</summary>

```java
@Service
@RequiredArgsConstructor
public class UserInfoUserDetailsService implements UserDetailsService {

    private final UserInfoRepository repository;

    @Override
    public UserDetails loadUserByUsername(String username)
            throws UsernameNotFoundException {
        Optional<UserInfo> optionalUserInfo = repository.findByEmail(username);
        return optionalUserInfo.map(userInfo -> new UserInfoUserDetails(userInfo))
                //optionalUserInfo.map(UserInfoUserDetails::new)
                .orElseThrow(() -> new UsernameNotFoundException("user not found " + username));

    }
```

</details>

---

## 2. JWT 구조랑 주의할 점

- JWT는 헤더, 페이로드, 시그니처 세 부분으로 되어 있다. jwt.io에 가서 토큰을 붙여넣으면 바로 디코딩돼서 알고리즘(HS256), subject, 발행 시간, 만료 시간이 다 보인다.
- 그래서 토큰에 민감한 정보를 넣으면 안 된다. JWT는 내용을 숨기는 기술이 아니라 위조를 막는 기술이다. 시크릿 키로 서명을 하기 때문에 내용을 바꾸면 검증에서 걸린다.
- 시크릿 키까지 유출되면 토큰을 마음대로 만들 수 있어서 시크릿 관리가 중요하다.
- 지금은 subject에 이메일을 넣고 있는데 좋은 방법은 아니라고 한다.
- 페이로드의 각 정보 조각을 클레임이라고 부르고, 전체 묶음을 클레임들이라고 한다.

### jjwt 라이브러리 (0.12.x 버전 기준)

jjwt api 문서를 같이 봤다. 버전이 바뀌면 메서드가 많이 달라져서 버전을 확인해야 한다고 했다. 자바 말고 파이썬, 자바스크립트용도 있다고 한다.

- Jwt: 토큰을 나타내는 핵심 인터페이스. 헤더, 페이로드를 가진다.
- Jwts: Jwt 인스턴스를 만들어주는 팩토리 클래스
- `Jwts.builder()`로 JwtBuilder를 받아서 토큰을 생성한다. subject, issuedAt, expiration, claim, signWith, compact 같은 메서드를 체이닝한다. compact가 마지막에 문자열로 압축 직렬화해주는 메서드.
- `Jwts.parser()`로 파서 빌더를 받아서 올라온 토큰을 검증한다. 키를 지정하고 build한 다음 parse 계열 메서드로 파싱하면 클레임을 꺼낼 수 있다.
- 만료 시간이 지났는지 체크하기 위해 발행 시간(issuedAt)을 적어야 한다.

---

## 3. 패키지 구조와 구현한 것들

### UserInfo 엔티티

- 이메일은 중복 안 되게 unique, 비밀번호, 이름은 not null
- roles 문자열 컬럼 (쉼표로 구분해서 여러 권한 저장)
- 어드민이냐 아니냐를 알려주는 메서드가 있다.
  - roles를 `split(",")`하면 배열이 되고, `Arrays.stream`으로 스트림으로 바꾼다.
  - `map(String::trim)`은 `s -> s.trim()`을 줄인 메서드 레퍼런스.
  - `anyMatch`는 조건에 맞는 게 하나라도 있으면 true. 인자로 프레디케이트(boolean 반환 함수)를 받는다.
  - 변수 만들고 equals 비교하고 하면 엄청 길어지는데 한 줄로 끝낼 수 있다.

<details>
<summary>isAdmin 메서드 예시</summary>

```java
    public boolean isAdmin() {
        String value = roles == null ? "" : roles;

        return Arrays.stream(value.split(",")) //Stream<String>
                //.map(roleName -> roleName.trim())
                .map(String::trim)
                //.anyMatch(trimRolename -> trimRolename.equals("ROLE_ADMIN"));
                .anyMatch("ROLE_ADMIN"::equals);
    }
```

</details>

### 샘플 계정 넣는 Runner

지금 ddl-auto가 create라서 서버를 재시작하면 테이블 데이터가 다 날아간다. 그래서 UserInfoInsertRunner를 만들어서 앱 시작할 때 admin 계정이랑 일반 user 계정을 넣게 했다. 비밀번호는 PasswordEncoder로 암호화해서 저장. 빌더를 UserInfo에 걸어서 만들었다. 실행하고 테이블에 들어간 것까지 확인했다.

### DTO 4개

- SignUpRequest: 회원가입 요청. name, email, password만 받는다. role은 받지 않고 서버에서 기본값을 일반 유저로 줌 (role까지 받으면 가입하면서 admin이 될 수 있으니까)
- AuthRequest: 로그인 요청. email, password
- UserInfoResponse: 로그인한 사용자 정보 응답. 클라이언트가 권한에 따라 화면을 보여주거나 할 때 쓰는 화면 표시용이다. 실제 권한 검사는 서버에서 @PreAuthorize가 한다. 인증된 사용자의 UserDetails에서 authorities를 가져와서 스트림으로 `getAuthority` 문자열만 뽑아 리스트로 만든다.
- AuthResponse: 로그인 응답. accessToken, tokenType(Bearer), 만료까지 남은 시간(초), 이메일, 이름, roles. 토큰만 주면 만료 시간을 알 수 없고 roles를 알려면 토큰을 해석해야 하니까, 화면을 구성할 수 있게 같이 내려준다.

엔티티를 그대로 반환하지 않고 요청/응답 DTO를 따로 쓰는 것도 민감한 필드 노출을 막기 위해서라고 했다.

### UserInfoController

- `GET /api/user-info/welcome`: 인증 없이 열어둔 테스트용
- `POST /api/user-info/new`: 회원가입 (권한 필요 없음)
- `POST /api/user-info/login`: 로그인하고 토큰 발급
- `GET /api/user-info/me`: 내 정보. 인증해야만 볼 수 있음

로그인 메서드가 하는 일은 이렇다.

1. 요청 body(AuthRequest)에서 이메일, 비밀번호를 꺼낸다.
2. `UsernamePasswordAuthenticationToken`에 담아서 AuthenticationManager의 authenticate를 호출한다.
3. 인증에 성공하면 반환된 Authentication의 getPrincipal로 UserInfoUserDetails를 꺼낸다 (Object 타입이라 형변환).
4. username(이메일)을 jwtService의 generateToken에 넘겨서 토큰을 만든다.
5. 토큰, 만료 시간, 사용자 정보를 AuthResponse에 담아서 응답한다.

인증이 실패하면 시큐리티가 알아서 예외를 던지니까 우리는 authenticate만 부르면 된다.

<details>
<summary>로그인 메서드 예시</summary>

```java
    @PostMapping("/login")
    public ResponseEntity<AuthResponse> authenticateAndGetToken(@Valid @RequestBody AuthRequest authRequest) {
        Authentication authentication = authenticationManager.authenticate(
                new UsernamePasswordAuthenticationToken(
                        authRequest.getEmail(),
                        authRequest.getPassword()
                ));

        //인증에 성공하면 principal 에 UserInfoUserDetails 가 들어 있다
        UserInfoUserDetails userDetails = (UserInfoUserDetails) authentication.getPrincipal();
        String token = jwtService.generateToken(userDetails.getUsername());
        return ResponseEntity.ok(AuthResponse.of(token, jwtService.getAccessExpireSeconds(),
          
```

</details>

---

## 4. JwtService

토큰 발급과 검증을 담당하는 클래스.

### 설정값 (application.properties)

- `jwt.secret`: 서명에 쓸 시크릿. 코드나 깃에 노출되면 안 되니까 `${JWT_SECRET}` 같은 환경 변수로 받는다.
- `jwt.access-expire-seconds`: 토큰 유효 시간(초). 3600초라서 1시간.
- `jwt.allow-insecure-secret`: 약한 시크릿도 허용할지. 교육용이라 true인데 운영에서는 절대 true로 두면 안 된다.

### 시크릿 검증 로직

- HS256 알고리즘이라 시크릿이 32바이트 이상이어야 한다. 바이트 배열로 바꿔서 길이를 체크한다.
- 깃에 노출된 값 같은 알려진 약한 시크릿 목록을 Set으로 들고 있다가, `allow-insecure-secret`이 false이면 약한 시크릿이 들어왔을 때 에러를 낸다.
- 실습으로 false로 바꿨더니 서버 시작하자마자 빈 생성 단계에서 에러가 났다. (요청도 안 했는데 시작할 때 바로 터진다.) 시크릿 값 끝 숫자를 하나 바꾸니까 목록에 없는 값이라 정상 기동됐다. true로 두면 약한 시크릿 목록에 있어도 안 걸린다.
- 시크릿 문자열을 바이트 배열로 바꾼 다음 hmac 키로 만들어서 필드로 들고 있다가 서명할 때 쓴다.

### 메서드

- generateToken: 현재 시간 기준으로 발행 시간(iat), 현재 + 3600초를 만료 시간(exp)으로 넣고, subject에 이메일을 넣어서 시크릿 키로 서명한 다음 compact로 문자열 변환
- extractUsername: 토큰 파싱해서 subject(이메일) 꺼냄. 내부적으로 extractClaim에 `Claims::getSubject` 함수를 넘기는 구조
- validateToken: 토큰에서 꺼낸 이름이 userDetails의 username과 같은지, 만료 안 됐는지 체크
- 위조, 만료, 없는 사용자일 때는 JwtException, UsernameNotFoundException, IllegalArgumentException 같은 예외가 난다.

<details>
<summary>JwtService 코드</summary>

```java
public class JwtService {

    private static final SecureDigestAlgorithm<SecretKey, SecretKey> ALGORITHM = Jwts.SIG.HS256;

    //널리 알려진/샘플/이 저장소에 커밋된 실습용 기본값. 운영에서 쓰면 즉시 위조 위험.
    private static final Set<String> KNOWN_WEAK_SECRETS = Set.of(
            "5367566B59703373367639792F423F4528482B4D6251655468576D5A71347437", // 실습용 기본값(리포지토리 공개)
            "secret", "changeit", "your-256-bit-secret", "mySecretKey"
    );

    private final SecretKey key;
    private final long accessExpireSeconds;

    public JwtService(@Value("${jwt.secret}") String secret,
                      @Value("${jwt.access-expire-seconds}") long accessExpireSeconds,
                      @Value("${jwt.allow-insecure-secret:false}") boolean allowInsecureSecret) {
        validateSecret(secret, allowInsecureSecret);
        // HS256 은 최소 256비트(32바이트) 이상의 키를 요구한다
        this.key = Keys.hmacShaKeyFor(secret.getBytes(StandardCharsets.UTF_8));
        this.accessExpireSeconds = accessExpireSeconds;
    }

    private void validateSecret(String secret, boolean allowInsecureSecret) {
        boolean weak = secret == null
                || secret.isBlank()
                || secret.getBytes(StandardCharsets.UTF_8).length < 32   // HS256 최소 길이
                || KNOWN_WEAK_SECRETS.contains(secret.trim());
        if (!weak) {
            return;
        }
        String msg = "[JWT] 약한/기본 secret 이 감지되었습니다. secret 이 유출되면 누구나 토큰(관리자 포함)을 "
                + "위조할 수 있습니다. 운영에서는 환경변수 JWT_SECRET 으로 충분히 길고 무작위한 값을 주입하세요.";
        if (!allowInsecureSecret) {
            //fail-closed : 취약한 상태로 절대 기동하지 않는다
            throw new IllegalStateException(msg + " (실습용으로 계속하려면 jwt.allow-insecure-secret=true)");
        }
        log.warn("{} — jwt.allow-insecure-secret=true 로 계속합니다(실습 전용, 운영 금지).", msg);
    }

    /** 토큰 만료 시간 ( 초 ). 로그인 응답에 함께 내려준다 */
    public long getAccessExpireSeconds() {
        return accessExpireSeconds;
    }

    public String generateToken(String userName) {
        Date expireDate = Date.from(Instant.now().plusSeconds(accessExpireSeconds));

        return Jwts.builder()
                .signWith(key, ALGORITHM)
                .subject(userName)
                .issuedAt(new Date())
                .expiration(expireDate)
                .compact();
    }

    public String extractUsername(String token) {
        return extractClaim(token, Claims::getSubject);
    }

    public Date extractExpiration(String token) {
        return extractClaim(token, Claims::getExpiration);
    }

    public boolean validateToken(String token, UserDetails userDetails) {
        final String username = extractUsername(token);
        return username.equals(userDetails.getUsername()) && !isTokenExpired(token);
    }

    public <T> T extractClaim(String token, Function<Claims, T> claimsResolver) {
        final Claims claims = extractAllClaims(token);
        return claimsResolver.apply(claims);
    }

    private Claims extractAllClaims(String token) {
        return Jwts
                .parser()
                .verifyWith(key)
                .build()
                .parseSignedClaims(token)
                .getPayload();
    }

    private boolean isTokenExpired(String token) {
        return extractExpiration(token).before(new Date());
    }
}
```

</details>

---

## 5. JwtAuthenticationFilter와 SecurityConfig 설정

### 필터가 하는 일

OncePerRequestFilter를 상속해서 요청당 딱 한 번만 실행되게 만든 필터다. 스프링 빈으로 등록(@Component)하고 생성자 주입을 쓴다.

1. 요청 헤더에서 `Authorization` 값을 가져온다.
2. 값이 없거나 `Bearer `(Bearer + 공백 한 칸 = 7글자)로 시작하지 않으면 인증 정보를 넣지 않고 그냥 다음 필터로 넘긴다.
3. SecurityContext에 이미 인증 정보가 없을 때만 진행한다.
4. `substring(7)`으로 앞의 `Bearer `를 잘라서 토큰만 얻는다.
5. JwtService로 토큰에서 이메일을 꺼내고, UserDetailsService의 loadUserByUsername으로 DB에 있는 사용자인지 확인해서 UserDetails를 받아온다.
6. validateToken이 true면 `UsernamePasswordAuthenticationToken`을 만든다 (UserDetails, 비밀번호 자리는 null, 권한 목록). 요청 정보도 details에 세팅.
7. 이 Authentication을 `SecurityContextHolder.getContext().setAuthentication(...)`으로 저장한다.
8. 마지막에 `filterChain.doFilter`로 다음으로 넘긴다.

토큰이 없거나 잘못됐으면 인증 정보를 안 넣고 통과만 시키기 때문에, 인증이 필요한 경로에서는 뒤에서 걸러져서 401이 나는 구조다.

<details>
<summary>JwtAuthenticationFilter 코드 (정리)</summary>

```java
@Component
@RequiredArgsConstructor
@Slf4j
public class JwtAuthenticationFilter extends OncePerRequestFilter {

    private static final String BEARER_PREFIX = "Bearer ";

    private final JwtService jwtService;
    private final UserInfoUserDetailsService userDetailsService;

    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain filterChain)
            throws ServletException, IOException {
        //Authorization 헤더에 "Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdW"
        String authHeader = request.getHeader("Authorization");

        if (authHeader != null && authHeader.startsWith(BEARER_PREFIX)
                && SecurityContextHolder.getContext().getAuthentication() == null) {
            String token = authHeader.substring(BEARER_PREFIX.length());
            authenticate(request, token);
        }

        filterChain.doFilter(request, response);
    }

    private void authenticate(HttpServletRequest request, String token) {
        try {
            String username = jwtService.extractUsername(token);
            UserDetails userDetails = userDetailsService.loadUserByUsername(username);

            //Token 검증 성공이면
            if (jwtService.validateToken(token, userDetails)) {
                UsernamePasswordAuthenticationToken authToken =
                        new UsernamePasswordAuthenticationToken(userDetails,
                                null, userDetails.getAuthorities());
                authToken.setDetails(new WebAuthenticationDetailsSource().buildDetails(request));
                SecurityContextHolder.getContext().setAuthentication(authToken);
            }
        } catch (JwtException | UsernameNotFoundException | IllegalArgumentException ex) {
            //만료 / 위조 / 없는 사용자 : 인증하지 않고 넘어간다
            log.debug("JWT 인증 실패 : {}", ex.getMessage());
            SecurityContextHolder.clearContext();
        }
    }
}
```

</details>

### SecurityConfig에서 추가한 것

- 필터를 생성자 주입으로 받는다 (`@RequiredArgsConstructor`).
- 세션 정책을 STATELESS로 설정. 세션 생성 정책은 이렇게 있다.
  - ALWAYS: 항상 세션 생성
  - IF_REQUIRED: 필요할 때 생성 (기본값)
  - NEVER: 직접 만들진 않지만 기존 세션이 있으면 사용
  - STATELESS: 세션을 만들지도 사용하지도 않음. JWT 방식에서는 이걸 써야 한다.
- 우리가 만든 필터를 `UsernamePasswordAuthenticationFilter` 앞에 끼워 넣는다 (`addFilterBefore`). 이게 설정돼야 JWT 필터가 먼저 동작한다.
- 열어줄 경로(welcome, new, login)만 permitAll, 나머지 api는 전부 인증 필요.
- 패스워드 인코더는 BCrypt를 빈으로 등록. 이번에는 DaoAuthenticationProvider를 직접 빈으로 등록하지 않고 해봤는데 UserDetailsService랑 PasswordEncoder 빈이 있으니까 동작했다.

<details>
<summary>SecurityConfig 뼈대</summary>

```java
public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        return http
                .csrf(csrf -> csrf.disable())   // REST API 라 CSRF 토큰이 필요 없다
                .authorizeHttpRequests(auth -> auth
                        .requestMatchers(
                                "/api/userinfos/welcome","/api/userinfos/new",
                                "/api/userinfos/login").permitAll()
                        .requestMatchers("/api/**").authenticated()
                        .anyRequest().permitAll())
                //세션을 만들지 않는다 ( 토큰만으로 인증한다 )
                .sessionManagement(session ->
                        session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
                //Token을 검증하는 JwtAuthenticationFilter를 AuthenticationFilter 보다 먼저 동작하도록 설정함
                .addFilterBefore(jwtAuthenticationFilter, UsernamePasswordAuthenticationFilter.class)
                .exceptionHandling(ex -> ex
                        .authenticationEntryPoint(authenticationEntryPoint())   //401
                        .accessDeniedHandler(auditedAccessDeniedHandler()))     //403
                .build();
    }

    @Bean
    public AuthenticationManager authenticationManager(AuthenticationConfiguration config)
            throws Exception {
        return config.getAuthenticationManager();
    }

    private void writeError(HttpServletResponse response, int status, String message)
            throws java.io.IOException {
        response.setStatus(status);
        response.setContentType(MediaType.APPLICATION_JSON_VALUE);
        response.setCharacterEncoding("UTF-8");
        objectMapper.writeValue(response.getWriter(), Map.of(
                "statusCode", status,
                "message", message,
                "timestamp", LocalDateTime.now().toString()));
    }
```

</details>

---

## 6. 401, 403 에러가 어디서 처리되는지 !!!!!

### 처음에 토큰 없이 요청했을 때 생긴 의문

필터 설정 전에 `/api/departments`를 토큰 없이 호출하니까 403이 나왔다. 그런데 우리가 만든 ControllerAdvice에서 내려준 응답 형식이 아니었다.

- 인증이 필요한 경로인데 인증 안 된 상태라서 시큐리티의 ExceptionTranslationFilter에서 걸렸다.
- 로그인 방식 설정이 비어 있을 땐 기본 엔트리 포인트(Http403ForbiddenEntryPoint)가 동작해서 sendError로 403을 보낸다.
- sendError가 호출되면 톰캣이 요청을 `/error` 경로로 포워딩하고, `/error`는 anyRequest 설정에 걸리지만 열려 있어서 통과된다.
- 이때 스프링 부트의 BasicErrorController와 DefaultErrorAttributes가 timestamp, status, error, message, path가 들어간 JSON 본문을 만들어준다. 브라우저로 보면 에러 페이지(Whitelabel)가 나오고 Postman에서는 JSON이 나오는 것도 같은 이유.
- 부트 기본 설정은 error message를 안 내려주는데, 개발 중에 message가 나왔던 건 devtools 때문에 always가 자동 적용돼서라고 한다.

### ControllerAdvice가 안 먹는 이유

ControllerAdvice는 DispatcherServlet 안쪽, 즉 컨트롤러 실행 중에 난 예외만 처리한다. 그런데 시큐리티 필터는 DispatcherServlet보다 앞단에서 동작한다. 요청이 컨트롤러까지 가지도 못하고 필터에서 막혔으니까 어드바이스가 처리할 기회 자체가 없었던 거다. 요청이 어디까지 갔는지가 중요하다.

그래서 에러 처리를 두 군데에서 따로 해줘야 한다.

| 위치 | 언제 | 처리하는 곳 |
|---|---|---|
| 필터 단계 (컨트롤러 가기 전) | 토큰 없음, 토큰 위조/만료 | SecurityConfig의 AuthenticationEntryPoint (401), AccessDeniedHandler (403) |
| 컨트롤러 단계 | @PreAuthorize 권한 부족 등 | ControllerAdvice에서 인증/인가 예외 핸들러 추가 |

### 필터 쪽 (SecurityConfig)

- AuthenticationEntryPoint는 인증 실패(로그인 안 했거나 토큰 없음/유효하지 않음)일 때 401 처리.
- AccessDeniedHandler는 인증은 됐는데 권한이 부족할 때 403 처리.
- JSON을 직접 내려줘야 해서 Jackson의 ObjectMapper로 status, message, timestamp를 담아 응답에 썼다. 한글 때문에 UTF-8 인코딩 지정.
- 로그에 클라이언트 IP를 남기고 싶어서 `X-Forwarded-For` 헤더가 있으면 첫 번째 값을, 없으면 `request.getRemoteAddr()`을 썼다.
- 테스트: 토큰 끝 글자를 하나 지워서 보내보니 401과 함께 우리가 지정한 메시지가 나왔다. 아까 기본 에러와 달리 응답에 path가 없고 timestamp 형식도 다르다. 이걸로 우리 설정이 적용된 걸 구분할 수 있다.
- 토큰 만료도 마찬가지로 401. 1시간이 지나서 다시 호출했더니 "인증이 필요합니다"가 나왔고 로그인을 다시 해서 토큰을 받아야 했다.

### 컨트롤러 쪽 (ControllerAdvice)

예전에는 이 상황에서 RuntimeException 핸들러에 걸려서 메시지는 Access Denied인데 상태 코드는 500으로 나오는 문제가 있었다. 그래서 어드바이스에 인증 예외는 401, 인가 예외는 403으로 처리하는 핸들러를 따로 추가했다. 여기도 로그에 클라이언트 IP를 같이 남겼다.

테스트로 일반 사용자 토큰으로 admin 전용 API를 호출하면 403과 함께 어드바이스에서 만든 응답(상태 코드, 메시지, 타임스탬프 형식)이 나온다.

<details>
<summary>ControllerAdvice에 추가한 핸들러</summary>

```java
    //로그인 실패 ( 아이디/비밀번호 불일치 등 ) : 401
    @ExceptionHandler(AuthenticationException.class)
    protected ResponseEntity<ErrorObject> handleException(AuthenticationException e, HttpServletRequest request) {
        ErrorObject errorObject = new ErrorObject();
        errorObject.setStatusCode(HttpStatus.UNAUTHORIZED.value());
        errorObject.setMessage(e.getMessage());

        //[AUDIT] 인증 실패는 감사 대상 : 어떤 요청이 실패했는지 맥락을 함께 남긴다
        log.warn("[AUDIT] 인증 실패(401) - {} {} from {} : {}",
                request.getMethod(), request.getRequestURI(), clientIp(request), e.getMessage());

        return new ResponseEntity<>(errorObject, HttpStatus.UNAUTHORIZED);
    }

    //권한 부족 ( @PreAuthorize 통과 실패 ) : 403
    @ExceptionHandler(AccessDeniedException.class)
    protected ResponseEntity<ErrorObject> handleException(AccessDeniedException e, HttpServletRequest request) {
        ErrorObject errorObject = new ErrorObject();
        errorObject.setStatusCode(HttpStatus.FORBIDDEN.value());
        errorObject.setMessage(e.getMessage());

        //[AUDIT] 접근 거부(403)는 권한 상승 시도의 신호일 수 있어 반드시 기록한다
        log.warn("[AUDIT] 접근 거부(403) - {} {} from {} : {}",
                request.getMethod(), request.getRequestURI(), clientIp(request), e.getMessage());

        return new ResponseEntity<>(errorObject, HttpStatus.FORBIDDEN);
    }
```

</details>

### 상태 코드 정리

| 상황 | 코드 |
|---|---|
| 토큰 없이 인증 필요한 API 호출 | 401 |
| 만료되었거나 위조된 토큰 | 401 |
| 비밀번호 틀림 (로그인 실패) | 401 |
| 인증은 됐는데 권한 부족 | 403 |
| 요청 형식 오류, 검증 실패 | 400 |

---

## 7. 메서드 단위 권한 제어 (@PreAuthorize)

- SecurityConfig에 `@EnableMethodSecurity`를 선언하면 메서드에 붙인 권한 검사가 켜진다.
- 컨트롤러 클래스 전체에 걸어두고 특정 메서드만 다르게 걸 수 있는데, 클래스보다 메서드에 붙인 설정이 우선한다.
- 롤 이름은 DB에 `ROLE_ADMIN`, `ROLE_USER` 형태로 저장돼 있어야 `hasRole('ADMIN')`이 동작한다.

오늘 정한 권한 정책은 이렇다.

Student 컨트롤러
- 전체 목록 조회, 페이징 목록 조회: ADMIN만 (학생 전체 정보가 다 나오니까)
- 개별 조회: 로그인한 사용자
- 등록: ADMIN, USER 둘 다 (학생이 직접 등록할 수 있어야 해서)
- 수정: ADMIN, USER
- 삭제: ADMIN만
- 어제 문제 해결 보려고 만들었던 데모용 api들도 학생 목록이 다 나오는 거라 ADMIN만

Department 컨트롤러
- 학과 목록, 페이징 목록, id/코드 조회: 로그인했으면 학생도 볼 수 있음
- 학과별 학생 수: 민감하지 않으니까 일반 사용자도 가능
- 학과에 속한 학생 목록: ADMIN만
- 학과 생성, 수정, 삭제: ADMIN만

---

## 8. 로그인한 사용자를 학생과 연결하기

학생을 등록할 때 누가 등록했는지 같이 저장하기 위해 Student와 UserInfo를 연관관계로 묶었다.

- Student 입장에서는 여러 학생이 한 명의 UserInfo에 속하니까 ManyToOne.
- 지연 로딩으로 설정하고 JoinColumn으로 외래키를 가진다.
- 컨트롤러에서 로그인 사용자 정보를 꺼내서 서비스의 createStudent에 두 번째 인자로 넘기고, 서비스에서 학생 엔티티에 세팅한다.
- 로그인 사용자를 꺼내는 건 `@AuthenticationPrincipal`. 이 어노테이션을 파라미터에 붙이면 SecurityContext의 Authentication에서 getPrincipal로 UserInfoUserDetails를 꺼내준다. 거기서 getUserInfo를 호출하면 엔티티가 나온다.


### 등록 테스트 결과

- 일반 사용자 토큰으로 학생 등록하니까 학생 테이블의 user_info_id에 2(일반 사용자 id)가 들어갔다.
- admin 토큰으로 등록하니까 1이 들어갔다.
- 지금은 학생마다 계정이 따로 만들어져 있지 않은 샘플 데이터라 완벽한 구조는 아니지만, 토큰 정보를 활용해서 등록자를 남기는 방법을 보여주려는 거였다.

### 커스텀 어노테이션 @CurrentUser

위 과정을 컨트롤러 곳곳에서 반복하게 되면 어노테이션으로 만들 수 있다. 인터페이스 앞에 `@`를 붙여서 정의하고, 안에 `@AuthenticationPrincipal`을 메타 어노테이션으로 얹는다. 익명 사용자(로그인 안 한 상태)인 경우는 null, 아니면 userInfo를 꺼내도록 표현식을 줬다. 그러면 컨트롤러에서는 `@CurrentUser UserInfo user`로 바로 받을 수 있다.

그동안 계속 가져다 쓰기만 했는데 어노테이션도 직접 만들 수 있다는 걸 처음 알았다.

<details>
<summary>CurrentUser 어노테이션 코드</summary>

```java
@Target(ElementType.PARAMETER)          // 메서드 파라미터에만 붙일 수 있다
@Retention(RetentionPolicy.RUNTIME)     // 실행 시점까지 남아 있어야 스프링이 읽는다
@AuthenticationPrincipal(expression = "#this == 'anonymousUser' ? null : userInfo")
public @interface CurrentUser {
}
```

</details>

---

## 9. OWASP 간단히 훑어보기

- OWASP Top 10 (2025 개정판): 웹 애플리케이션 보안 위협 순위를 정리한 표준 문서
- OWASP API Security Top 10 (2023): REST API 중심으로 자주 나오는 치명적 위험 정리

기억해두면 좋은 것들

- 접근 제어 실패: 일반 사용자가 다른 사람 id를 알면 그 사람 데이터를 볼 수 있는 경우. 로그인했더라도 본인 소유인지 검증해야 한다.
- 보안 설정 오류: 기본값 방치, 설정 실수
- 공급망 보안 실패: 우리가 받는 의존성(메이븐, npm)에 취약점이 있을 수 있음. npm에는 `npm audit` 명령이 있고, 메이븐도 의존성 그래프를 파악해서 내가 실제로 뭘 내려받고 있는지 알고 있어야 한다.
- 로깅, 이상 징후 감지와 알림
- 예외 처리: 사용자 응답에 스택 트레이스 같은 걸 보여주면 안 된다.
- 인증 실패, 토큰 검증, 토큰 탈취 위험
- 엔티티를 그대로 반환하지 말고 DTO를 쓰기 (민감한 필드 노출 방지). 이번에 DTO를 따로 만든 이유.
- 요청 제한: 페이징, 업로드 파일 크기 제한, 타임아웃, 과도한 트래픽
- 외부 API를 쓸 때 검증 없이 신뢰하지 말 것, 외부 url 요청은 SSRF 주의
- 파라미터 바인딩: 지금처럼 메서드 기반 레포지토리를 쓰면 안전한 편인데, 쿼리를 문자열로 이어붙이는 방식은 위험하다.
- 입력값 검증, 정상 테스트뿐 아니라 권한 우회나 비정상 입력, 제한 초과를 검증하는 테스트도 추가하기
- CORS, 보안 헤더 점검

---

## 10. Docker 설치

### 도커 개념 메모

- 이미지: 애플리케이션과 실행에 필요한 것(예: 자바 앱이면 JVM까지)을 합쳐서 실행 가능한 형태로 만든 것. 이 이미지를 실행한 게 컨테이너.
- Docker Hub: 이미지가 올라가 있는 저장소. 메이븐 저장소, npm 저장소 같은 느낌.
- 공식 이미지가 엄청 많다. MariaDB, pgvector 같은 DB도 있고, AI 모델(큐웬, 젬마, 엔비디아 네모트론 같은 오픈소스)도 올라와 있다.
- 나중에는 우리가 만든 스프링 부트 앱을 이미지로 만들어서 허브에 올리고, AWS 서버에서 내 계정명과 이미지 이름으로 받아다 띄우게 된다.

---

## 11. ECMAScript 문법 (프론트엔드 준비)

### 객체에서의 스프레드 연산자 (`...`)

- 객체의 속성들을 그 자리에 펼쳐서 넣어준다. 배열뿐 아니라 객체에서도 쓸 수 있다.
- 같은 이름의 속성이 있으면 뒤에 오는 값이 앞의 값을 덮어쓴다.
- 새로운 속성도 추가할 수 있다.
- 여러 객체를 하나로 병합할 때 편하다.
- 리액트에서 상태를 바꿀 때 원본을 직접 고치지 않고 새 객체를 만들어서 바꾸는데, 그때 거의 이 방식을 쓴다고 한다. 화면을 다시 그릴지 판단하는 기준이 되기 때문.


### 나머지 매개변수 (rest parameter)

- 함수 매개변수 자리에 `...`을 쓰면 개수가 정해지지 않은 인자를 배열로 받을 수 있다.
- 예를 들어 sum 함수에 3개를 넘기든 4개를 넘기든 다 받는다.
- 받은 배열에 `reduce`를 쓰면 누적된다. 숫자면 합계가 되고, 문자열이면 이어붙이기가 돼서 하나의 문자열이 된다.

### 구조 분해에서의 나머지

- 구조 분해 할당에서도 `...`로 남은 속성이나 요소를 한꺼번에 받을 수 있다.
- 객체면 나머지 속성을 가진 새 객체가, 배열이면 나머지 요소를 가진 배열이 만들어진다.
- 정리하면 `...`은 매개변수, 구조 분해, 객체 병합, 배열 이어붙이기 등에서 다양하게 쓰이고, ES6에 추가된 문법이다.


### 기본값 매개변수

함수 매개변수에 `=`로 기본값을 줄 수 있다. 값이 안 들어오면 기본값이 쓰인다. 자바에는 없는 기능인데 어노테이션에서는 비슷하게 쓸 수 있다고 하셨다. (넘어가듯이 짧게 설명)

### 속성명 축약 (shorthand property)

객체를 만들 때 속성 이름과 값으로 쓰는 변수 이름이 같으면 한 번만 써도 된다

```javascript
const name = '홍길동';
const obj1 = { name: name };
const obj2 = { name };
```

### 계산된 속성명 (computed property name)

- 속성의 값이 아니라 속성의 이름(키)을 변수로 쓰고 싶을 때가 있다. 이때는 변수를 대괄호로 감싸준다.
- 이게 쓰이는 대표적인 곳이 리액트의 이벤트 핸들링이다. 인풋이 여러 개인데 변경 처리 로직은 똑같고 속성 이름만 다를 때, 핸들러를 하나만 만들고 속성 이름을 동적으로 처리한다.

이 핸들러를 풀어서 이해해보면 이렇다.

- `e.target`은 이벤트가 발생한 대상, 즉 지금 입력 중인 인풋 필드다. 구조 분해로 name과 value를 꺼낸다.
- 인풋마다 name 속성을 `name`, `email`로 줬으니까 그 이름이 `[name]` 자리에 들어간다.
- `...form`을 앞에 펼쳐주는 이유는 이름을 고칠 때 email이나 role 같은 나머지 속성들이 사라지면 안 되니까 기존 값을 유지하기 위해서다.

### 모듈 export, import

- 예전에 자바스크립트가 중요하지 않을 때는 하나의 js 파일에 다 넣고 html에서 script로 불렀는데, 역할이 커지면서 js를 파일별로 나누고 서로 불러서 쓰게 됐다. 이게 모듈 개념.
- 다른 파일에서 쓰게 하려면 export, 쓰는 쪽에서는 import를 한다.
- 네임드 export (default를 안 붙인 것): 가져올 때 반드시 중괄호로 감싸야 하고 이름이 export한 이름과 같아야 한다. 이름을 바꾸고 싶으면 `as`로 별칭을 준다.
- 디폴트 export: 파일의 대표 export라서 가져올 때 중괄호가 없고, 이름을 내 마음대로 바꿔도 된다. 파일 이름이 calculator인데 import할 때 다른 이름으로 써도 되는 게 이상했는데 이게 규칙이라고 한다.
- 한 파일에 디폴트는 하나만 둘 수 있다.

---

#LGCNS #LGCNS7기 #LGCNS7기TIL #내일배움카드 #K-DT

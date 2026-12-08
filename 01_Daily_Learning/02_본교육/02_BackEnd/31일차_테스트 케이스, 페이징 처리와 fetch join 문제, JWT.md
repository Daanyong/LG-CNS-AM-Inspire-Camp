# [Day 31]  LG CNS AM Inspire Camp 7기 TIL
작성일: 2026.12.08 (화) | 과목: AI 서비스 개발을 위한 백엔드

## 오늘 학습한 주제

- 테스트 케이스는 왜 작성하나
- 컨트롤러 테스트 마무리
- 페이징 처리
- 조인과 fetch join, 그리고 페이징과 같이 쓸 때 문제
- JWT 토큰 인증 개념

---

## 1. 테스트 케이스는 왜 작성하나

### 백엔드

- 레이어별로 나눠서 테스트 케이스를 만들면 처음엔 귀찮은데, 요구사항이 바뀌어서 수정할 때마다 포스트맨으로 하나하나 찍어보는 것보다 훨씬 빠르다. 메서드 단위로도, 클래스 전체로도 돌릴 수 있다.
- 장점
  - 문제가 생겼을 때 컨트롤러 문제인지, 로직 문제인지, 쿼리 문제인지 원인을 빠르게 좁힐 수 있다.
  - 코드를 수정했을 때 다른 데가 깨지는 부작용을 막아준다.
  - 필수는 아니지만 유지보수나 안정성이 중요한 실무, 협업, 배포 환경에서는 거의 필수에 가깝다고 했다.
  - PR이나 빌드 파이프라인에 자동으로 붙일 수 있다. 포스트맨으로 매번 확인하는 건 케이스가 많아지면 너무 번거롭다.
- 레이어별 특징
  - 리포지토리: `@DataJpaTest`로 쿼리 메서드, JPQL, 제약조건 같은 실제 DB 쿼리 동작을 DB 계층에 한정해서 빠르게 확인한다.
  - 서비스: 비즈니스 로직, 예외 처리, 트랜잭션을 확인한다. 서비스에서 리포지토리를 mocking해서 DB 없이 로직만 검증하는 방법도 있다. 그런데 우리는 CRUD가 대부분이라 실제 리포지토리를 주입받아서 DB랑 연동해서 테스트하는 방식을 쓰기로 했다. DB 연결이 어렵거나 로직만 빠르게 검증하고 싶을 때 mocking을 쓰면 된다.
  - 컨트롤러: URL 매핑, 입력값 검증 같은 API 계약을 확인한다. `@WebMvcTest`는 필요한 슬라이스만 로드해서 DB를 안 띄우니까 피드백이 빠르다.

### 프론트엔드

- 자바스크립트나 타입스크립트도 브라우저에서 손으로 클릭해보는 것 말고 테스트 코드로 검증할 수 있다. 유틸 함수, 커스텀 훅, 컴포넌트 상태와 상호작용, 서버와 통신하는 로직 등이 대상이다.
- 수동 테스트와 비교했을 때 장점
  - 로그인 폼 입력 같은 시나리오를 매번 손으로 안 해도 빠르게 반복할 수 있다.
  - 빈 배열, 경계값, 에러 메시지 같은 조건을 쉽게 재현한다.
  - 버그 발생 조건을 테스트로 남겨두면 그 자체가 기대 동작 문서가 된다.
  - 배포 전에 파이프라인에서 돌려서 문제가 있으면 머지나 배포를 막을 수 있다.
- 시각적인 부분은 E2E 테스트나 직접 확인도 필요하니까 같이 쓰는 게 좋다.
- 도구 정리
  - Vitest: Vite 기반 테스트 도구. ESM에 최적화돼서 실행이 빠르다. React에서 요즘 가장 많이 쓴다.
  - Jest: 예전부터 쓰던 라이브러리. 레거시 코드베이스에서 아직도 많이 쓴다.
  - 둘 다 `describe`, `it`, `expect`로 테스트를 쓰고 mocking도 지원한다.
  - Testing Library: 컴포넌트나 DOM 화면 기준으로 테스트하는 라이브러리. 여기에 `user-event`를 쓰면 사용자 클릭, 입력을 대신해준다.
  - MSW: 네트워크 요청을 가로채서 가짜 응답을 주는 방식. 백엔드가 아직 완성 안 됐을 때 데이터가 이렇게 온다고 가정하고 프론트를 먼저 개발할 수 있다.
  - Playwright, Cypress: 실제 브라우저에서 테스트하는 E2E 테스트 도구

### Next.js와 React 라우팅 차이

- Next.js는 디렉토리 구조 자체가 URL 경로가 돼서 라우터 설정을 따로 안 해도 된다.
- React는 `react-router-dom` 의존성을 추가하고, 어떤 경로로 요청이 오면 어떤 컴포넌트를 보여줄지 설정을 직접 해야 한다.
- Next.js는 클라이언트와 서버가 같이 있어서 서버 렌더링 흐름이나 서버, 클라이언트 경계에 대한 테스트도 더 필요하다고 한다.

---

## 2. 컨트롤러 테스트 마무리

- 목록 조회: 학과가 없으면 빈 배열이 오니까 `$` 가 배열이고 size가 0인지 검증한다.
- ID로 조회: `andDo(print())`를 추가해서 응답 JSON을 콘솔에서 눈으로 확인했다. 성공 여부만 보는 것보다 이게 직관적이다.
  - 학과 id, name이 맞는지 확인한다.
  - 응답 안의 `students` 배열에 학생이 2명 들어있는지, `students[0]`의 학번이 CS로 시작하는지 같은 걸 확인한다.
- 등록: 포스트맨에서 Body에 raw JSON을 넣고 보내던 걸 코드로 직접 쓰는 개념이다.
  - 서비스를 mock으로 만들어서 어떤 request가 오든 미리 정한 응답을 돌려주게 한다.
  - `post`로 경로를 요청하고, `contentType`을 JSON으로 주고, `content`에 JSON 문자열(학과 이름, 학과 코드)을 넣는다.
  - 응답 코드가 201인지, 반환된 값이 맞는지, 서비스 메서드가 실제로 호출됐는지를 검증한다.
- 입력값 검증 오류: 400이 나오는지, 오류 메시지가 기대한 대로 나오는지도 테스트한다.

<details>
<summary>컨트롤러 테스트</summary>

```java
        @Test
        @DisplayName("200 OK - id 로 학과와 소속 학생 목록을 조회한다")
        void getDepartmentById() throws Exception {
            given(departmentService.getDepartmentById(1L)).willReturn(csResponse());

            mockMvc.perform(get("/api/departments/{id}", 1L))
                    .andDo(print()) <-- 추가 !
                    .andExpect(status().isOk())
                    .andExpect(jsonPath("$.id").value(1))
                    .andExpect(jsonPath("$.name").value("Computer Science"))
                    .andExpect(jsonPath("$.studentCount").value(2))
                    .andExpect(jsonPath("$.students", hasSize(2)))
                    .andExpect(jsonPath("$.students[0].studentNumber").value("CS001"));
        }
```

</details>

---

## 3. 페이징 처리

### 개념

- 대량의 데이터를 한 번에 다 조회하지 않고, 원하는 크기와 위치로 나눠서 조회하는 기법이다.
- 네트워크 비용, 메모리 사용량, 사용자 경험 때문에 사실상 필수로 쓴다.

### 라이브러리 구조

- Spring Data는 저장소 종류별로 나뉘어 있다. JPA는 Spring Data JPA, 몽고DB는 Spring Data MongoDB, 레디스는 Spring Data Redis 이런 식이다.
- 모든 저장소에 공통으로 쓰는 추상적인 기능(페이징, 정렬 등)은 Spring Data Commons(core)에 따로 분리해놨다.
- 그래서 `Pageable`, `Page`, `Sort`, `PageRequest`, `Slice` 같은 건 JPA 것이 아니라 Commons 쪽 인터페이스와 클래스다. 페이징 관련 API 문서를 볼 때 JPA가 아니라 Commons의 domain 패키지를 봐야 한다.
- `CrudRepository`, `PagingAndSortingRepository`도 Commons 쪽이고, `JpaRepository`, `@Query`(JPQL), 엔티티 그래프 같은 건 JPA 전용이다.
- 이렇게 나눈 이유는 저장소가 JPA에서 몽고DB로 바뀌더라도 페이징을 쓰고 결과를 받는 방식은 똑같이 유지하려는 것이다. 바뀌는 건 쿼리 작성 방식이나 엔티티, 도큐먼트 같은 부분이다.
- 라이브러리를 이해할 때 만든 사람들이 왜 이렇게 만들었는지 공식 문서를 보는 게 도움이 된다고 했다.

### limit, offset

- limit: 몇 건 가져올 것인가. 페이지 사이즈.
- offset: 앞에서 몇 건을 건너뛸 것인가. `페이지 번호 x 페이지 사이즈`로 계산한다.
- 예를 들어 사이즈가 3이면 첫 페이지(0)는 offset 0, 두 번째 페이지(1)는 offset 3, 세 번째 페이지(2)는 offset 6이다.
- JPA의 페이지 번호는 0부터 시작한다. 프론트와 협의해서 프론트가 1을 빼서 보내거나 서버에서 계산하거나 정하면 된다.
- offset이 헷갈리기 쉽다. 직접 값을 지정하는 게 아니라 페이지 번호와 사이즈로 계산되는 값이다.

### DB별 문법 차이

- MySQL, MariaDB, PostgreSQL: `limit 가져올수 offset 건너뛸수` 형태.
- Oracle 12 이상, H2: `offset ? rows fetch next ? rows only`
- Oracle 11 이하: `rownum`을 쓰는 서브쿼리를 써야 한다.
- SQL Server도 또 다르다.
- 문법이 다 다른데, 하이버네이트의 Dialect가 알아서 처리해준다. 그래서 `Pageable`만 넘기면 DB가 바뀌어도 코드를 안 고쳐도 된다. JPA의 편한 점.
- 로그를 읽을 때 주의할 점: limit은 `가져올 수, 건너뛸 수` 순서로 보이는 DB가 있어서 offset과 순서가 반대다. 페이지 0이면 offset이 생략되고 가져올 수만 나온다. 테스트에서 H2는 `fetch first ? rows only`로 나오고 MariaDB는 `limit ?`로 나왔다.

### Pageable

- 페이징 정보를 담은 추상 인터페이스.
- 주요 메서드: `getPageNumber`, `getPageSize`, `getOffset`, `getSort`, `hasPrevious`, `next`, `previousOrFirst`, `first`, `withPage`, `isPaged`, `isUnpaged`, `unpaged`
- `hasPrevious`는 화면에서 이전 버튼 활성화 여부를 정할 때 필요하다.
- 구현 클래스는 `PageRequest`. 생성자가 protected라서 new를 못 쓰고 정적 메서드 `PageRequest.of(페이지번호, 사이즈, 정렬)`로 만든다.
- 컨트롤러에서 `Pageable`을 파라미터로 바로 받을 수도 있다.

### Page

- 전체 결과 중에서 요청한 일부(서브리스트)만 담은 객체.
- 주요 값
  - content: 현재 페이지의 실제 데이터
  - number: 현재 페이지 번호(0부터)
  - size: 요청한 페이지 크기
  - numberOfElements: 이 페이지에 실제 담긴 개수
  - totalElements: 전체 건수
  - totalPages: 전체 페이지 수
  - first, last, hasNext, hasPrevious, empty 등
- 예를 들어 전체 8건에 사이즈 3이면 totalPages는 3, 마지막 페이지는 size가 3이어도 numberOfElements는 2다. size와 numberOfElements는 다르다.
- totalElements, totalPages는 count 쿼리를 실행해야 알 수 있는 값이다. 프론트에서 페이지 버튼을 몇 개 만들어야 하는지(전체 100건, 20건씩이면 5개), 이전, 다음 버튼 활성화를 판단하려면 이 값들이 필요하다.

### Slice

- Page의 상위 인터페이스. 전체 건수와 전체 페이지 수가 없는 대신 count 쿼리도 안 나간다. 그래서 Page보다 조금 빠르다.
- 전체 페이지 수를 화면에 표시하지 않는 무한 스크롤 같은 화면에 적합하다.

### 컨트롤러에서 Pageable 받기

- 요청은 쿼리스트링으로 `?page=1&size=3&sort=name,asc` 처럼 보낸다. 키 이름이 정해져 있어서 `page`, `size`, `sort` 세 가지가 `Pageable`에 바인딩된다.
- `@PageableDefault`로 기본값을 줄 수 있다. 안 쓰면 기본 사이즈는 20, 최대 사이즈는 2000이다. 우리는 `@PageableDefault(size = 10)`을 줬다.
- 정렬은 꼭 지정하는 게 좋다. 이름 오름차순, 같으면 id 내림차순처럼 여러 조건을 줄 수도 있다.

### 서비스에서 응답 변환

- 리포지토리 결과는 `Page<엔티티>`인데 응답은 DTO로 줘야 한다. `Page`에도 `map` 메서드가 있어서 `Page<엔티티>`를 `Page<DTO>`로 바꿀 수 있다.
- 감싸고 있는 Page 정보(전체 건수, 페이지 수 등)는 그대로 유지되고 content 안의 내용만 엔티티에서 DTO로 바뀐다.
- 람다 대신 메서드 레퍼런스로 `Page<DepartmentResponse> result = page.map(DepartmentResponse::fromEntity);` 처럼 쓸 수 있다.

### 오프셋 방식의 한계

- 뒤쪽 페이지로 갈수록 느려진다. 예를 들어 offset이 10만이면 앞의 10만 건을 건너뛰고 10건을 가져오는 방식이라서 뒤로 갈수록 비용이 커진다.
- 커서 기반 방식은 따로 있다는 정도만 들었다. 지금은 offset 방식으로 하고, 이런 한계가 있다는 것만 알아두기.

<details>
<summary>Pageable 사용 코드</summary>

```java
Pageable pageable = PageRequest.of(0, 2, Sort.by("id"));   // 0번 페이지, 2개씩, id 오름차순
```

```java
    // 페이징 처리된 학생 목록 조회
    @GetMapping("/paged")
    public ResponseEntity<Page<StudentDTO.Response>> getAllStudentsPaged(
            @PageableDefault(size = 10, sort = "id", direction = Sort.Direction.ASC)
            Pageable pageable) {
        Page<StudentDTO.Response> students = studentService.getAllStudents(pageable);
        return ResponseEntity.ok(students);
    }
```
</details>

---

## 4. 조인과 fetch join, 그리고 페이징과 같이 쓸 때 문제

### 조인과 fetch join 차이

- 조인은 어떤 행을 남길지 정하는 것이고, fetch는 연관된 엔티티를 같이 로딩할지를 정하는 것이다.
- fetch 없이 left join만 쓰면 조인은 하지만 select에는 Department 컬럼만 가져온다. 연관 엔티티는 레이지 로딩이라서 접근할 때 추가 쿼리가 나간다.
- left join fetch를 쓰면 Department와 함께 학생 컬럼(학생 id, 이름, 학번 등)까지 한 번에 가져온다. N+1 문제를 줄이는 방법.
- 그냥 inner join이면 상세 정보 있는 학생만 조회되고, left outer join이면 상세 정보가 없는 학생도 조회된다.

### 일대다 컬렉션 fetch join + 페이징의 문제 (오늘의 핵심)

- 다대일, 일대일처럼 뒤가 하나인 관계에서는 fetch join과 Pageable을 같이 써도 된다.
- 문제는 일대다 컬렉션 fetch join이다. Department 하나에 Student가 N명이면 조인 결과 행이 N배로 늘어난다. 이 상태에서 DB에 limit, offset을 걸면 학과 N건이 아니라 조인된 행 N건 기준으로 잘리게 돼서 원하는 학과 수가 안 나오거나 자식이 잘릴 수 있다.
- 그래서 하이버네이트는 limit, offset을 SQL에 안 붙이고 조건에 맞는 전체 결과를 메모리에 다 올린 다음 메모리에서 페이징을 잘라낸다. 결과는 맞게 나오니까 눈치채기 어렵다.
- 이때 콘솔에 이런 경고가 뜬다. 컬렉션 fetch와 firstResult, maxResults를 같이 지정해서 메모리에서 적용한다는 내용(HHH000104).
- 데이터가 적을 때는 정상 동작하는 것처럼 보이지만, 데이터가 쌓이면 메모리를 과하게 쓰고 OutOfMemoryError, 성능 저하, 페이징 결과 이상 같은 장애로 이어질 수 있다. 그래서 이 경고는 절대 무시하면 안 된다.

### 케이스 비교 (A, B, C)

- A: left join fetch + Pageable 
  - 결과는 정상인데 SQL에 limit이 없고 전체를 읽어서 메모리에서 페이징한다. 위 경고가 나온다
- B: fetch 없이 left join + Pageable
  - limit은 붙는다. 하지만 학생 수만큼 행이 늘어난 상태에서 잘려서 학과 개수가 요청과 달라진다. 테스트에서 학과 2개를 요청했는데 CS 하나만 나왔다. 에러는 안 나지만 결과가 틀어진다 
- C: 학과만 Pageable로 페이징하고, 학생은 레이지 로딩 + batch size로 가져오기 (해결책)
  - 학과는 DB에서 limit으로 정확히 페이징하고, 학생은 처음 접근할 때 `where department_id in (...)` 쿼리로 한꺼번에 가져온다.
  - 쿼리 수도 줄고 메모리 페이징도 안 생긴다.

### default_batch_fetch_size

- 설정 방법은 두 가지
  - 전역: `application.properties`에 `spring.jpa.properties.hibernate.default_batch_fetch_size=100`
  - 개별: 컬렉션 필드에 `@BatchSize(size = 100)`. 컬렉션은 필드에만 붙일 수 있다.
- 권장 값은 100에서 1000 사이. DB에 따라 IN 절 개수를 1000개로 제한하는 곳도 있고, 너무 크게 잡으면 DB에 순간 부하가 늘어날 수 있다.
- 테스트할 때는 `src/test/resources`의 `application-test.properties`에도 따로 넣어줘야 한다. main과 test가 읽는 설정 파일이 다르다.
- 설정했을 때 vs 안 했을 때 쿼리 비교 (실제 컨트롤러 붙여서 로그 확인)
  - 설정했을 때: 학과 조회(limit) + count 쿼리 + 학생 조회가 IN 쿼리 한 번
  - 설정 안 했을 때: 결과는 똑같은데 학과마다 학생 조회 쿼리가 따로 나간다 (이번 데이터에서는 학과 2개라 2번)
  - 지금은 쿼리가 한 번 줄어드는 정도지만 데이터가 많아지면 차이가 커진다.
- 한계: 학생과 학생 상세 정보는 일대일이라 batch size가 적용이 안 되는 것처럼 보였다. 학생 수만큼(5번) 상세 정보 조회 쿼리가 나간다. 이건 다른 방식으로 해결해야 하는데 너무 복잡해서 내일 설명하기로 했다.
- 테스트에서 batch size를 주석 처리했더니 기대한 값과 안 맞아서 테스트가 실패했다. 테스트가 batch size 적용을 전제로 최적화돼 있어서 그런 것이었다. 쿼리만 늘어나는 거고 결과는 같다는 건 컨트롤러로 확인했다.

### countQuery를 직접 지정하는 이유

- `Pageable`을 쓰면 전체 건수가 필요해서 count 쿼리가 반드시 나간다. `@Query`에 countQuery를 안 주면 자동으로 만들어주긴 한다.
- 그런데 본 쿼리에 학생 left join 같은 게 걸려 있으면, 자동 생성되는 count 쿼리에도 불필요한 조인이 그대로 들어가서 더 복잡해진다. 실제로 로그를 비교해보니 직접 준 쪽은 `count(d.id)`만 하는 단순한 쿼리였고, 안 준 쪽은 join이 한 번 더 들어간 count 쿼리였다.
- 우리가 필요한 건 학과 건수뿐이니까 학과에 대한 countQuery를 명시적으로 주는 게 좋다.
- 집계 함수와 group by를 같이 쓴 쿼리(DepartmentSummary 프로젝션)에서도 같은 이유로 countQuery를 줬다.

### 페이지 번호 0일 때 offset 생략

- 페이지 번호가 0이면 건너뛸 게 없어서 SQL에서 offset 부분이 아예 생략된다. 1로 바꾸면 offset이 붙는다.

### 쿼리 로그 보는 법

- 로그에서 `limit`이나 `fetch first` 같은 게 붙었는지 확인하기
- count 쿼리가 불필요하게 복잡하지 않은지 확인하기
- 컬렉션 fetch 경고 문구는 Ctrl + F로 검색해서 확인하기
- 학생 수만큼 쿼리가 반복해서 나가고 있지 않은지 확인하기

<details>
<summary>리포지토리 코드</summary>

```java
public interface DepartmentRepository extends JpaRepository<Department, Long> {

    Optional<Department> findByCode(String code);

    //--------------------------------------------------------------------
    // 학과 목록 + 학생 수를 한 번의 쿼리로 조회 ( 학생 엔티티는 로딩하지 않는다 )
    // LEFT JOIN 이므로 학생이 없는 학과도 studentCount = 0 으로 조회된다.
    // AS 별칭이 DepartmentSummary 의 메서드 이름과 짝을 이룬다.
    //--------------------------------------------------------------------

    @Query("SELECT d.id AS id, d.name AS name, d.code AS code, COUNT(s) AS studentCount "
            + "FROM Department d LEFT JOIN d.students s "
            + "GROUP BY d.id, d.name, d.code ORDER BY d.id")
    List<DepartmentSummary> findAllSummaries();

    @Query(value = "SELECT d.id AS id, d.name AS name, d.code AS code, COUNT(s) AS studentCount "
            + "FROM Department d LEFT JOIN d.students s "
            + "GROUP BY d.id, d.name, d.code",
            countQuery = "SELECT COUNT(d) FROM Department d")
//    @Query(value = "SELECT d.id AS id, d.name AS name, d.code AS code, COUNT(s) AS studentCount "
//            + "FROM Department d LEFT JOIN d.students s "
//            + "GROUP BY d.id, d.name, d.code")
    Page<DepartmentSummary> findAllSummaries(Pageable pageable);

    /**
     * (A) 컬렉션 Fetch Join + 페이징.
     * 결과는 맞지만 SQL 에 limit 이 붙지 않아 전체를 읽은 뒤 메모리에서 잘라낸다.
     * 실행하면 WARN HHH90003004 경고가 출력된다.
     */
    @Query(value = "SELECT d FROM Department d LEFT JOIN FETCH d.students",
            countQuery = "SELECT COUNT(d) FROM Department d")
    Page<Department> findAllWithStudentsPaged(Pageable pageable);

    /**
     * (A)에 대한 해결책 - (C) 학과만 페이징 + students 는 batch 로딩.
     * 컬렉션을 조인하지 않으므로 행이 늘어나지 않고, SQL 에 limit/offset 이 붙는다.
     * students 는 지연로딩 되며, 처음 접근할 때 default_batch_fetch_size 만큼 묶어서 IN 쿼리 한 번으로 가져온다.
     */
    @Query(value = "SELECT d FROM Department d",
            countQuery = "SELECT COUNT(d) FROM Department d")
    Page<Department> findAllPaged(Pageable pageable);

    /**
     * (B) FETCH 를 뺀 일반 JOIN + 페이징.
     * SQL 에 limit 은 붙지만 학생 수만큼 늘어난 행을 자르므로 학과 개수가 요청과 달라진다.
     */
    @Query(value = "SELECT d FROM Department d LEFT JOIN d.students",
            countQuery = "SELECT COUNT(d) FROM Department d")
    Page<Department> findAllJoinPaged(Pageable pageable);
}
```
</details>

---

## 5. JWT 토큰 인증 개념

### 인증과 권한

- 지금까지는 로그인 폼 기반 인증을 해봤다. 이번에는 이메일과 비밀번호로 로그인하면 JWT 토큰을 받는 방식이다.
- 인증은 이 사람이 누군지 확인하는 것이고, 권한은 이 사람이 무엇을 할 수 있는지 체크하는 것이다.
- 목표: 로그인한 사람만 API를 호출하게 하고, 학과 등록이나 삭제는 관리자만 하고 일반 유저는 조회만 할 수 있게 만들기.

### 세션 방식과 토큰 방식

- 세션 쿠키 방식
  - 로그인하면 서버에 세션이 만들어지고 세션 아이디가 `JSESSIONID` 쿠키로 내려간다.
  - 서버가 여러 대면 세션 공유가 필요하고 브라우저 쿠키에 의존한다.
  - 타임리프 같은 서버 사이드 렌더링에 어울리는 방식. 로그아웃은 서버에서 세션을 무효화하거나 쿠키를 삭제하면 바로 된다.
- 토큰 방식
  - 인증이 성공하면 서버가 토큰을 만들어서 내려주고, 서버에는 상태를 저장하지 않는다(스테이트리스).
  - 클라이언트는 토큰을 저장해뒀다가 요청할 때마다 `Authorization: Bearer 토큰` 헤더에 담아서 보낸다. Bearer 다음에 한 칸 띄우고 토큰을 쓴다.
  - 서버는 그 토큰을 검증해서 맞으면 API를 허용한다.
  - REST API, SPA(React, Next.js), 모바일 앱처럼 클라이언트와 서버가 완전히 분리된 구조에 잘 맞는다.
- 토큰 방식의 단점
  - 서버가 토큰을 저장하지 않아서 한 번 발급한 토큰을 즉시 무효화하기가 어렵다. 만료 전에 탈취되면 위험하다.
  - 그래서 만료 시간(타임아웃)을 짧게 주는 게 좋다.
  - 필요하면 리프레시 토큰을 같이 써서 서버에서 관리하며 탈취된 토큰을 무효화할 수 있다. 이번에는 리프레시 토큰은 안 하고 기본 흐름만 구현한다.

### 클라이언트 저장 위치: 로컬 스토리지 vs 세션 스토리지

- 둘 다 HTML5에서 추가된 브라우저 저장소로 쿠키보다 많은 정보를 저장할 수 있다.
- 로컬 스토리지는 브라우저나 탭을 닫아도 계속 남아 있다. 타입스크립트 플레이그라운드에서 코드를 수정하고 브라우저를 닫았다 다시 열어도 코드가 남아있는 게 이 때문이라고 개발자 도구로 직접 보여줬다. 일반 사용자는 이런 게 있는지도 모르고 지워주지 않는다.
- 세션 스토리지는 탭이나 브라우저를 닫으면 사라진다.
- 그래서 토큰을 받으면 로컬 스토리지에는 저장하지 말고 가급적 세션 스토리지에 저장하라고 했다. 토큰 만료 전까지 브라우저에 계속 남아있으면 탈취나 우회 위험이 있어서 저장되는 기간이 짧은 쪽이 그나마 안전하다.

### JWT 구조

- JWT는 `헤더.페이로드.시그니처` 세 부분을 점으로 이어붙인 문자열이다. jwt.io 사이트에서 토큰을 붙여넣어 디코딩해볼 수 있다.
- 헤더: 어떤 알고리즘을 쓰는지 같은 정보 (HS256 같은 해시 알고리즘)
- 페이로드: 토큰에 담는 정보 (subject, iat 등)
  - iat는 토큰 발행 시간.
  - 헤더와 페이로드는 Base64로 인코딩만 한 거라 누구나 디코딩해서 볼 수 있다. 그래서 이름처럼 개인을 추론할 수 있는 정보는 넣지 않는 게 안전하다. 의미 없는 유니크한 값을 쓰는 게 좋고, 보안 점검에서 지적받는 부분이라고 한다.
  - 토큰이 네트워크로 계속 오가니까 길이도 최대한 짧게 하는 게 좋다.
- 시그니처: 헤더, 페이로드를 시크릿 값으로 서명한 값. 서버가 검증할 때 이 시크릿과 비교해서 위조 여부를 확인한다.
- 시크릿 값은 절대 노출하면 안 된다. 깃에 올리는 것도 안 된다. 시크릿이 유출되면 토큰을 마음대로 만들 수 있다.
- 서버의 검증 과정: 헤더, 페이로드를 디코딩하고 시크릿으로 서명을 다시 계산해서 맞는지 확인하고, 만료 시간도 확인한다.

### JWT와 OAuth 차이

- OAuth는 출입증을 어떻게 발급하고 절차가 어떻게 되는지를 정해놓은 전체 표준(프레임워크)이다. 구글, 카카오 소셜 로그인 같은 게 OAuth 기반이다.
- JWT는 그 출입증의 형태 중 하나, 즉 토큰 형식이다. 플라스틱 카드 종류 중 하나 정도로 이해하면 된다.
- JWT는 RFC 7519로 정의된 표준이고, OAuth 2.0은 RFC 6749다.
- RFC는 IETF라는 국제 인터넷 표준화 기구에서 관리하는 문서다. 전 세계 엔지니어, 연구자, 개발자가 워킹그룹을 만들어 초안을 쓰고 공개 리뷰와 합의를 거쳐 발행한다. 한 번 발행된 번호는 바뀌지 않고 수정되거나 대체되면 새 RFC 번호로 나온다.
- 우리는 OAuth 소셜 로그인이 아니라 직접 로그인해서 JWT를 발급하는 방식으로 한다.

### 라이브러리

- 자바, 스프링 쪽은 `jjwt`를 쓴다. JSON 변환을 위해 `jjwt-jackson`도 필요하다(구글 gson을 쓰면 `jjwt-gson`).
- 다른 선택지로 Nimbus, 스프링 시큐리티 OAuth2 Resource Server 등이 있다.
- 자바스크립트, 타입스크립트, 파이썬(PyJWT) 등도 각각 라이브러리가 있다.
- 라이브러리를 고를 때는 보안 패치가 활발한지, 최근 커밋과 릴리즈가 있는지를 봐야 한다. 토큰 검증할 때는 허용할 알고리즘을 명시적으로 지정해서 예상치 못한 알고리즘 혼동을 막아야 한다.
- 우리 프로젝트 버전은 0.12.x 대를 쓴다.


---
#LGCNS #LGCNS7기 #LGCNS7기TIL #내일배움카드 #K-DT

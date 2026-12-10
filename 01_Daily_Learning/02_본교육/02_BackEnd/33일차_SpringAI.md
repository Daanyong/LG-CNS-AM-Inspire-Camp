# [Day 33]  LG CNS AM Inspire Camp 7기 TIL
작성일: 2026.12.10 (목) | 과목: AI 서비스 개발을 위한 백엔드

## 오늘 학습한 주제

- Spring AI 개요
- JdbcTemplate, RestClient, ChatClient
- 프로젝트 생성과 설정
- ChatClient로 첫 호출하기
- 프롬프트 템플릿
- 동기 호출과 스트리밍
- ChatModel
- 요청과 응답을 DTO로, GET과 POST 비교
- 구조화된 응답 받기
- 대화 메모리
- Advisor
- React: 라우터, Zustand, Hook

---

## 1. Spring AI 개요

Spring AI는 AI 애플리케이션을 만들기 위한 프레임워크다. 기존 Spring의 설계 원칙인 이식성, 모듈 구조, POJO 기반 개발을 AI 영역에 그대로 가져왔다. 우리가 가진 데이터와 API를 AI 모델에 연결해 주는 역할을 한다.

LangChain 같은 파이썬 쪽 도구보다는 늦게 나왔다. AI 분야는 아직 파이썬이 강하고 생태계도 LangChain이 훨씬 넓다.

### 주요 기능

| 기능 | 설명 |
|---|---|
| `ChatClient` | AI와 대화하는 고수준 API. 메서드 체인으로 쓴다 |
| `ChatModel` | `ChatClient` 아래에 있는 저수준 인터페이스 |
| Prompt | 사용자 메시지, 시스템 메시지 등 AI에게 보내는 입력 |
| Structured Output | 응답을 자바 객체, List, Map 등으로 받기 |
| Tool Calling | AI가 우리가 만든 메서드나 외부 도구를 호출하게 하기 |
| Chat Memory | 이전 대화 맥락 기억하기 |
| Advisor | LLM 호출 앞뒤에 끼어드는 인터셉터 같은 것 |
| Embedding | 문자를 숫자 데이터로 바꾸기 |
| 멀티모달 | 이미지 생성, 음성 인식 등 |
| RAG | 문서를 검색해서 그 내용을 바탕으로 답하게 하기 |
| MCP | AI를 외부 시스템과 연결하는 프로토콜 |
| Evaluation | 답변이 제대로 나왔는지 평가하기 |

### 지원하는 모델

- OpenAI, Anthropic, Google GenAI, Vertex AI
- Amazon Bedrock: AWS에서 여러 LLM을 쓸 수 있는 관리형 서비스
- Mistral AI: 프랑스에서 만든 모델이고 오픈 소스로 제공되는 것이 있다.
- Ollama: 내 컴퓨터에 모델을 받아서 돌린다. 비용이 안 드는 대신 하드웨어가 필요하고 성능은 조금 떨어질 수 있다.
- DeepSeek 등

### 지원하는 벡터 DB

- 기존 DB에 벡터 기능을 더한 것: PGVector, Redis, MongoDB, Oracle, MariaDB, Neo4j 등
- 벡터 검색 전용: Chroma, Qdrant, Weaviate, Pinecone 등

파이썬에서는 로컬 실습에 Chroma, 클라우드 운영에 Pinecone을 많이 쓰는데, Spring 쪽은 PGVector를 많이 쓴다고 한다.

### RAG 흐름

RAG(Retrieval Augmented Generation): 검색 증강 생성

1. 문서를 읽어서 청크 단위로 자른다.
2. 임베딩해서 벡터 DB에 저장한다. AI는 숫자를 다루기 때문에 문자를 수치로 바꿔야 한다.
3. 질문이 들어오면 LLM에 바로 보내지 않고, 벡터 DB에서 유사도 검색을 먼저 한다.
4. 찾은 관련 정보를 질문과 함께 LLM에 넘긴다.
5. LLM은 그 정보를 바탕으로 답변한다.

문서를 읽는 쪽은 PDF 전용 리더, Markdown 리더, 워드나 PPT까지 읽는 Tika, HTML을 파싱하는 Jsoup 리더 등이 있다. Jsoup은 파이썬의 BeautifulSoup과 비슷한 역할이다.

### Tool Calling과 MCP

Tool Calling은 AI가 도구를 부를 수 있게 하는 기능이다. 서비스 클래스의 메서드에 `@Tool`을 붙이면 LLM이 그 메서드를 호출할 수 있다. 외부 도구도 연결할 수 있는데, 대표적으로 Tavily는 LLM이 웹 검색을 할 수 있게 해 준다.

MCP는 GitHub MCP, Playwright MCP처럼 AI가 외부 시스템과 연결돼서 더 많은 일을 할 수 있게 해 준다.

---

## 2. JdbcTemplate, RestClient, ChatClient

셋은 비슷한 맥락이다. 복잡하고 반복적인 저수준 코드를 감춰 주고, 우리는 필요한 것에만 집중하면 된다.

| 도구 | 감춰 주는 것 | 신경 쓸 것 |
|---|---|---|
| `JdbcTemplate` | 커넥션 연결 같은 JDBC 코드 | 쿼리, 가져올 컬럼 |
| `RestClient` | HTTP 연결, 직렬화, 에러 처리 | HTTP 메서드, URI, 요청과 응답 데이터 |
| `ChatClient` | LLM API 호출 과정 | 프롬프트, 응답 |

### RestClient

`RestClient`는 외부 REST API를 호출하는 동기 방식의 HTTP 클라이언트다. 메서드 체인으로 쓰는 플루언트 API이고, `RestTemplate`의 다음 세대라고 보면 된다. 비동기 논블로킹 호출은 `WebClient`가 담당하며 WebFlux 의존성이 필요하다.

직접 저수준으로 구현하면 커넥션 맺기, 헤더 보내기, 응답 코드 확인, 본문 읽기, `ObjectMapper`로 객체 변환, 연결 종료를 다 해야 한다.

### ChatClient 내부 흐름

`ChatClient` 호출 → Advisor가 공통 기능 삽입 → `ChatModel`이 프롬프트 전달 → OpenAI API 호출 → `ChatResponse` 수신

`ChatClient`를 써도 내부에서는 결국 `ChatModel`이 호출된다.

---

## 3. 프로젝트 생성과 설정

### Spring Initializr

- Maven, Java 17, Spring Boot 4.0.x, Jar
- 설정 파일은 `properties`
- 의존성: Spring Web, OpenAI, Lombok + DevTools

Spring AI 버전은 `2.0.3`이다. `pom.xml`의 `dependencyManagement`에 있는 `spring-ai-bom`이 Spring AI 모듈들의 버전을 한 곳에서 맞춰 준다. BOM은 Bill of Materials의 약자다. OpenAI 스타터에는 자동 설정, `ChatClient` 관련 모듈, `RestClient`와 `WebClient` 관련 의존성 등이 같이 들어 있었다.

### 모델 선택

OpenAI 플랫폼에서 쓸 수 있는 모델 목록을 확인할 수 있고, API 키마다 쓸 모델을 제한할 수도 있다.

- 채팅: `gpt-4o-mini`. 여러 명이 같이 쓰니까 비용 때문에 작은 모델을 쓴다.
- 임베딩: `text-embedding-3-small`. 임베딩은 토큰을 많이 쓴다.
- 이미지, 음성은 각각 특화된 모델이 따로 있다.

### temperature와 max-tokens

`temperature`는 답변의 무작위성을 조절한다. OpenAI 기준으로 0부터 2까지 줄 수 있다.

| 값 | 특징 | 어울리는 작업 |
|---|---|---|
| 0에 가깝게 | 거의 비슷한 답이 나온다 | 분류, 데이터 추출, 사실 기반 답변, 코딩 |
| 0.7 이상 | 답이 다양해진다 | 콘텐츠 생성, 브레인스토밍, 창작, 기획 |
| 1 초과 | 일관된 답을 기대하기 어렵다 | 조심해서 쓰기 |

`max-tokens`는 응답 길이의 상한이다. 비용이 폭주하지 않게 막는 안전벨트 같은 것이다.

---

## 4. ChatClient로 첫 호출하기

`ChatClient`는 바로 주입받지 않고 `ChatClient.Builder`를 주입받아 `build()`로 만든다. 빌더를 쓰면 기본 Advisor, 기본 시스템 프롬프트, 기본 Tool 같은 것을 끼워 넣을 수 있다.

| 메서드 | 역할 |
|---|---|
| `prompt()` | 요청 만들기 시작 |
| `system()` | 역할이나 행동 규칙 주기 |
| `user()` | 사용자 질문 |
| `call()` | 동기 호출 |
| `stream()` | 스트리밍 호출 |
| `content()` | 응답을 문자열로 받기 |
| `entity()` | 응답을 원하는 타입으로 받기 |

### ApplicationRunner

처음에는 러너로 호출해 봤다. 그런데 러너는 앱을 켤 때마다 실행돼서 LLM을 계속 부르게 된다. 그래서 `ApplicationRunner`를 쓰고, 실행 옵션이 있을 때만 호출하도록 바꿨다. `CommandLineRunner`와 달리 옵션 이름으로 확인할 수 있어서 편하다.

<details>
<summary>AiRunner 코드</summary>

```java
@Component
public class AiRunner implements ApplicationRunner {
    /** 실행 여부를 결정하는 인자 이름 (--airunner) */
    private static final String RUN_OPTION = "airunner";

    private final ChatClient chatClient;

    public AiRunner(ChatClient.Builder builder) {
        this.chatClient = builder.build();
    }

    @Override
    public void run(ApplicationArguments args) throws Exception {
        // --airunner 인자가 없으면 실행하지 않음
        if (!args.containsOption(RUN_OPTION)) {
            return;
        }

        String answer = chatClient.prompt()
                .user("Spring AI를 한 문장으로 요약해 줘.")
                .call()
                .content();
        System.out.println("answer = " + answer);
    }
}
```

</details>

### 컨트롤러로 질문 받기

질문을 고정하지 않고 쿼리 스트링으로 받았다. `@RequestParam`의 `defaultValue`를 쓰면 값이 안 들어올 때 기본 질문을 쓸 수 있다.

<details>
<summary>ChatController 코드</summary>

```java
@RestController
@RequestMapping("/api")
public class ChatController {

    private static final String KOREAN_SYSTEM_PROMPT = "한국어로 답변하세요";

    private final ChatClient chatClient;

    public ChatController(ChatClient.Builder builder) {
        this.chatClient = builder.build();
    }

    @GetMapping("/chat")
    public String generate(@RequestParam(value = "message",
            defaultValue = "Spring AI는 무엇입니까?") String message) {
        //return chatClient.call(message);
        return chatClient.prompt().user(message).call().content();
    }
```

</details>

Spring AI와 LangChain의 차이를 물어봤더니 대체로 맞는 답이 나왔다. 다만 애매하거나 틀린 설명이 섞일 수 있었다. `gpt-4o-mini`는 예전 데이터로 학습한 모델이라 최신 내용은 모를 수 있다.

---

## 5. 프롬프트 템플릿

질문 전체가 아니라 바뀌는 단어만 받고 싶을 때는 `{topic}` 같은 자리를 만들고 값을 넣는다. 방법은 두 가지였다.

- `user()` 안에서 `text()`와 `param()` 쓰기
- `PromptTemplate`을 만들고 `create()`로 `Prompt` 생성하기

프롬프트가 길어서 외부 파일로 빼고 싶을 때는 `PromptTemplate` 방식이 좋다.

응답은 `Map`으로 돌려줘서 `{"answer": "..."}` 형태의 JSON이 나오게 했다.

`var`는 Java 10부터 쓸 수 있는 키워드다. 지역 변수의 타입을 알아서 추론해 준다.

<details>
<summary>템플릿 두 가지 방식 코드</summary>

```java
    @GetMapping("/mapresponse")
    Map<String,String> chat(@RequestParam String topic) {
        var response = chatClient.prompt()
                .user(u -> u.text("{topic}이란 무엇인지 말해 주세요.").param("topic",topic))
                .call()
                .content();
        return Map.of("answer",response);
    }

    @GetMapping("/chat-with-prompt")
    Map<String,String> chatWithPrompt(@RequestParam String subject) {
        PromptTemplate promptTemplate = new PromptTemplate("{subject}은 무엇인가요? ");
        Prompt prompt = promptTemplate.create(Map.of("subject", subject));
        String answer = chatClient.prompt(prompt).call().content();
        return Map.of( "answer", answer);
    }
```

</details>

---

## 6. 동기 호출과 스트리밍

| 구분 | `call()` | `stream()` |
|---|---|---|
| 방식 | 동기 | 비동기 |
| 응답 | 다 만들어진 뒤 한 번에 | 생성되는 대로 조금씩 |
| 반환 타입 | `String` 등 | `Flux<String>` |
| 체감 | 답이 길수록 오래 기다린다 | 타자 치듯 바로 나온다 |

동기 방식은 응답이 올 때까지 기다린다. 비동기 방식은 응답을 기다리지 않고 다음 일을 하다가, 데이터가 도착하면 처리한다.

### Flux와 Mono

둘 다 Project Reactor에서 제공하는 클래스다. Project Reactor는 자바의 비동기 논블로킹 리액티브 라이브러리이고, Spring WebFlux의 바탕이다.

- `Mono`: 값이 0개 또는 1개 도착한다.
- `Flux`: 값이 0개부터 여러 개까지 시간차를 두고 흘러온다.

관련해서 ReactiveX라는 비동기 프로그래밍 API도 있다. 마이크로소프트에서 시작됐고, 자바 버전인 RxJava는 넷플릭스가 만들어 많이 써 왔다. Project Reactor는 Spring 진영에서 만든 비슷한 역할의 라이브러리다.

예전에는 `Flux`를 쓰려면 의존성을 따로 추가해야 했는데, 지금은 Spring AI가 알아서 가져온다. import할 때 `reactor.core.publisher.Flux`인지 확인해야 한다.

### SSE

SSE는 Server-Sent Events다. HTTP 연결을 유지한 채 서버가 클라이언트에게 텍스트를 계속 밀어 주는 단방향 통신이다. 채팅 답변이나 주식, 암호화폐 시세처럼 실시간으로 갱신되는 화면에 쓴다.

- 컨텐츠 타입은 `text/event-stream`이다. 따로 안 주면 보통의 JSON 응답처럼 처리될 수 있으니 지정해야 한다.
- 데이터는 `data:`로 시작하는 줄에 담겨 온다. 우리가 정한 게 아니라 SSE 형식이다.
- 실습은 HTTP로 했지만, 보안이 걱정되면 HTTPS를 써야 한다.

한국어로 답하라는 시스템 프롬프트는 자주 쓰니까 상수로 빼 뒀다. 안 주면 한국어로 답하지 않는 경우가 있었다.

<details>
<summary>스트리밍 API</summary>

```java
    @GetMapping(value = "/stream", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
    public Flux<String> stream(@RequestParam String question) {
        Flux<String> content = chatClient.prompt()
                .system(KOREAN_SYSTEM_PROMPT) //스트리밍 응답을 한국어로 고정
                .user(question)
                .stream()
                .content();
        return content;
    }
```

</details>

Postman으로는 확인하기 불편했고, 브라우저 주소창으로 부르면 글자가 깨지거나 보기 안 좋았다. 그래서 `static` 폴더에 HTML 파일을 넣어서 `call()`과 `stream()`을 비교했다.

- 스트리밍은 첫 조각이 약 0.7초에 도착하고, 전체 완료는 약 3.4초였다.
- 일반 호출은 전체가 완성될 때까지 아무것도 안 보였다.

Spring Boot 4의 달라진 점을 물었을 때는 아직 출시되지 않았다고 답했다. 학습 시점 이후의 정보라서 그렇고, 이럴 때 RAG나 웹 검색 도구가 필요하다.

### 왜 EventSource를 안 썼는지

자바스크립트의 `EventSource`로도 SSE를 받을 수 있다. 하지만 아래 이유로 `fetch`로 직접 구현했다.

- 연결이 끊기면 자동으로 재시도한다. 질문이 다시 날아가서 토큰 비용이 또 나갈 수 있다.
- `data:` 뒤의 공백 한 칸을 지우기 때문에 한국어 띄어쓰기가 붙어 버릴 수 있다.

### 에러 코드

- `401`: 키가 틀렸거나 없다.
- `429`: 요청이 너무 많거나 크레딧이 부족하다.

---

## 7. ChatModel

`ChatClient`는 `ChatModel`을 감싼 플루언트 API다. `ChatModel`은 모델 제공자를 추상화한 저수준 인터페이스다.

제공자마다 구현 클래스가 있다. `OpenAiChatModel`, `AnthropicChatModel`, `DeepSeekChatModel`, `GoogleGenAiChatModel`, `OllamaChatModel`, `MistralAiChatModel` 등이다. 스타터의 자동 설정이 빈으로 만들어 주기 때문에 우리는 `ChatModel`을 주입받기만 하면 된다.

| 구분 | `ChatClient` | `ChatModel` |
|---|---|---|
| 수준 | 고수준 | 저수준 |
| 메시지 | `system()`, `user()` | `SystemMessage`, `UserMessage` |
| 응답 | `content()`, `entity()` | `ChatResponse`에서 꺼내기 |
| 스트리밍 | `Flux<String>` 등 | `Flux<ChatResponse>` |

평소에는 `ChatClient`를 많이 쓰고, 더 세밀하게 설정하고 싶을 때 `ChatModel`을 쓰면 된다.

응답 텍스트는 `getResult().getOutput().getText()`로 꺼낸다. `getOutput()`은 `AssistantMessage`를 돌려준다. LangChain의 `AIMessage`와 비슷하다.

### 실제 구현체 확인하기

`instanceof`에서 타입 확인과 변수 선언을 한 번에 하는 문법도 써 봤다. 호출해 보니 클래스는 `OpenAiChatModel`, 모델은 `gpt-4o-mini`로 나왔다.

<details>
<summary>ModelInfoController 코드</summary>

```java
@RestController
@RequestMapping("/api")
public class ModelInfoController {

    private final ChatModel chatModel;

    @Value("${spring.ai.openai.chat.model:기본값 사용}")
    private String modelName;

    public ModelInfoController(ChatModel chatModel) {
        this.chatModel = chatModel;
    }

    @GetMapping("/chatmodelinfo")
    public Map<String, String> getModelInfo() {
        if (chatModel instanceof OpenAiChatModel openAiChatModel) {
            modelName = openAiChatModel.getOptions().getModel();
            System.out.println("현재 실제 사용 모델: " + modelName);
        }

        return Map.of(
                "chatModelClass", chatModel.getClass().getName(),
                "modelName", modelName
        );
    }
```

</details>

---

## 8. 요청과 응답을 DTO로, GET과 POST 비교

여기서부터는 LLM 호출을 서비스에서 하고, 컨트롤러는 서비스를 부르는 구조로 바꿨다.

`Question`, `Answer`를 record로 만들었다. record는 `getQuestion()`이 아니라 `question()`처럼 필드 이름 그대로인 접근 메서드가 자동으로 생긴다.

<details>
<summary>Question, Answer, 서비스, 컨트롤러 코드</summary>

```java
public record Question(String question) {}
public record Answer(String answer) {}
```

```java
@Service
public class QuestionService {
    private final ChatModel chatModel;

    @Value("${spring.ai.openai.chat.model:기본값 사용}")
    private String modelName;

    public QuestionService(ChatModel chatModel) {
        this.chatModel = chatModel;
    }

    public Answer getAnswer(Question question) {
        System.out.println("I was called");

        PromptTemplate promptTemplate = new PromptTemplate(question.question());
        Prompt prompt = promptTemplate.create();
        ChatResponse response = chatModel.call(prompt);

        return new Answer(response.getResult().getOutput().getText());
    }

    public String getAnswer(String question) {
        System.out.println("현재 사용하는 ChatModel 구현체: " + chatModel.getClass().getName());
        System.out.println("현재 설정된 OpenAI 모델: " + modelName);

        PromptTemplate promptTemplate = new PromptTemplate(question);
        Prompt prompt = promptTemplate.create();

        ChatResponse response = chatModel.call(prompt);

        return response.getResult().getOutput().getText();
    }
}
```

```java
@RestController
@RequestMapping("/api")
public class QuestionController {
    private final QuestionService questionService;

    public QuestionController(QuestionService questionService) {
        this.questionService = questionService;
    }

    @PostMapping("/ask")
    public Answer askQuestion(@RequestBody Question question) {
        return questionService.getAnswer(question);
    }

    @GetMapping("/ask")
    public String askQuestionText(@RequestParam String question) {
        return questionService.getAnswer(question);
    }
}
```

</details>

| 구분 | GET | POST + JSON |
|---|---|---|
| 질문 위치 | URL 쿼리 스트링 | 요청 본문 |
| 브라우저 주소창 테스트 | O | X, Postman이나 curl 필요 |
| 긴 프롬프트 | X, URL 길이 제한에 걸릴 수 있다 | O |
| 특수문자, 한글 | URL 인코딩 필요 | JSON에 그대로 담으면 된다 |
| 방문 기록이나 로그에 질문이 남음 | 남을 수 있다 | URL에는 안 남는다 |
| 값 추가 | `&key=value`가 계속 붙는다 | record에 필드를 추가한다 |

- POST라고 완전히 안전한 건 아니다. 개발자 도구에서는 본문이 다 보인다. 민감한 정보는 HTTPS를 쓰고, 애초에 넣지 않거나 마스킹, 암호화를 해야 한다.
- GET은 조회 요청으로 취급돼서 미리 가져오기, 캐시, 재시도로 다시 호출될 수 있다.
- 간단한 확인은 GET도 괜찮지만, 실제 서비스나 프론트 연동은 POST + JSON을 권장한다.
- 나중에 `conversationId`나 `temperature` 같은 값을 추가하기도 POST가 편하다.

### Spring Cloud

- Eureka: 서비스를 등록하고 찾기
- Ribbon: 요청이 한 곳에 몰리지 않게 나누기
- API Gateway: 맨 앞에서 요청을 받아 각 서비스로 보내기
- Hystrix: 한 서비스에 장애가 나면 차단해서 번지지 않게 하기

---

## 9. 구조화된 응답 받기

LLM 응답도 DTO처럼 받아서 쓰고 싶은데, 그냥 "JSON으로 줘"라고만 하면 문제가 생긴다.

- 형식이 보장되지 않는다.
- 필드가 빠질 수 있다.
- 파싱 코드를 직접 짜야 하고, 구조가 다르면 실행 중에야 알게 된다.

### 마크다운 함정

JSON만 올 줄 알았는데 앞뒤에 백틱 세 개와 `json` 표시가 붙어서 오는 경우가 있다. 그러면 바로 객체로 바꿀 수 없다.

| 방법 | 결과 |
|---|---|
| "JSON으로 알려줘" | 마크다운으로 감싸서 올 수 있다 |
| "마크다운 태그 없이 JSON으로" | 좀 낫지만 가끔 실패한다 |
| `entity()` 사용 | 가장 권장하는 방식 |

<details>
<summary>프롬프트로만 JSON을 요청한 코드</summary>

```java
public String askRawJsonTrap(String title) {
        String raw = chatClient.prompt()
                .user(u -> u.text("영화 '{title}'의 정보를 title, year, director 필드를 가진 JSON으로 알려줘")
                        .param("title", title))
                .call()
                .content();

        log.info("TRAP RAW >>>\n{}", raw);

        return raw;
    }

    public String askRawJsonFixed(String title) {
        String raw = chatClient.prompt()
                .user(u -> u.text("""
                            영화 '{title}'의 정보를 title, year, director 필드를 가진 JSON으로 알려줘.
                            Respond in JSON format without markdown tags.
                            """)
                        .param("title", title))
                .call()
                .content();

        log.info("FIXED RAW >>>\n{}", raw);

        return raw;
    }
```

</details>

### BeanOutputConverter

`entity()`를 쓰면 내부에서 `BeanOutputConverter`가 일을 해 준다.

1. record 구조를 보고 JSON 스키마를 만든다.
2. 이 스키마에 맞는 JSON만 출력하라는 지시문을 프롬프트에 붙인다.
3. 받은 JSON을 자바 객체로 역직렬화한다.

상위 인터페이스는 `StructuredOutputConverter`이고, `ListOutputConverter`, `MapOutputConverter` 같은 것도 있다.

영화 장르 enum과 `Movie`, 영화 리뷰 분석 결과 record도 만들었다.

<details>
<summary>Movie record와 entity() 코드</summary>

```java
public record Movie(String title, int year, String director) {}
```

```java
// 어떤 지시문이 붙는지 확인
public String describeFormat() {
    return new BeanOutputConverter<>(Movie.class).getFormat();
}

    public Movie findMovie(String title) {
        return chatClient.prompt()
                .user(u -> u.text("영화 '{title}'의 제목, 개봉연도, 감독을 알려줘")
                        .param("title", title))
                .call()
                .entity(Movie.class);
    

    public List<Movie> findMoviesByDirector(String director, int count) {
        List<Movie> movies = chatClient.prompt()
                .user(u -> u.text("{director} 감독의 대표작 {count}편을 알려줘")
                        .param("director", director)
                        .param("count", String.valueOf(count)))
                .call()
                .entity(new ParameterizedTypeReference<List<Movie>>() {});

        movies.forEach(m -> System.out.println(m.title() + " (" + m.year() + ")"));

        return movies;
    }
```

</details>

### ParameterizedTypeReference

자바 제네릭은 실행할 때 타입 정보가 지워진다. 이걸 타입 소거라고 한다. 그래서 `List<Movie>.class` 같은 건 쓸 수 없다. `ParameterizedTypeReference`는 이 제네릭 타입 정보를 보존해서 전달해 준다.

- 객체 하나: `entity(Movie.class)`
- 목록이나 중첩 제네릭: `entity(new ParameterizedTypeReference<List<Movie>>() {})`

Spring AI에서 새로 생긴 건 아니고, 원래 `RestTemplate`이나 `WebClient`로 외부 API 응답을 받을 때도 쓰던 클래스다. 타입 정보가 없으면 `LinkedHashMap`으로 파싱돼서 `ClassCastException`이 날 수 있다.

### 실무에 가깝게 보강하기

`entity()`만 쓰고 끝내지 않고 검증과 예외 처리를 넣었다.

- 입력 검증: 편수는 1부터 20까지만 허용하고, 벗어나면 `IllegalArgumentException`
- 재시도: 최초 1번 + 재시도 1번, 총 2번
- 두 번 다 실패하거나 파싱이 안 되면 `IllegalStateException`
- 결과 검증: 제목이 비었거나, 개봉 연도가 1895년 이전이거나, 올해 + 1년을 넘으면 제외
- 요청보다 적게 오면 경고 로그, 많이 오면 요청한 수만큼 자르기
- 예외를 400 같은 응답으로 바꾸려면 `@RestControllerAdvice`도 필요하다.

<details>
<summary>검증과 재시도를 넣은 서비스 코드</summary>

```java
public List<Movie> findMoviesByDirectorAdvanced(String director, int count) {
        // 1) 입력 검증 — 외부 입력값은 LLM에 보내기 전에 막는다
        if (count < 1 || count > MAX_COUNT) {
            throw new IllegalArgumentException("count는 1~" + MAX_COUNT + " 사이여야 합니다: " + count);
        }

        // 2) 호출 + 파싱 (실패 시 재시도)
        List<Movie> movies = requestMoviesWithRetry(director, count);

        // 3) 결과 검증 — 비정상 항목 제외
        int maxYear = java.time.Year.now().getValue() + 1; // 개봉 예정작 1년까지 허용
        List<Movie> valid = movies.stream()
                .filter(m -> m != null
                        && m.title() != null && !m.title().isBlank()
                        && m.year() >= MIN_YEAR && m.year() <= maxYear)
                .toList();
        if (valid.size() < movies.size()) {
            log.warn("비정상 항목 {}건 제외 (원본 {}건)", movies.size() - valid.size(), movies.size());
        }

        // 4) 개수 검증 — 부족하면 경고, 초과하면 자르기
        if (valid.size() < count) {
            log.warn("요청 {}편, 유효 응답 {}편 — 감독: {}", count, valid.size(), director);
        } else if (valid.size() > count) {
            log.info("요청 {}편보다 많은 {}편 응답 — {}편으로 자름", count, valid.size(), count);
        }
        List<Movie> result = valid.stream().limit(count).toList();

        // 5) 로깅
        result.forEach(m -> log.info("{} ({}) - {}", m.title(), m.year(), m.director()));
        return result;
    }
...
```

</details>

스티븐 스필버그로 물었을 때는 잘 나왔다. 그런데 없는 감독 이름을 넣으니 작품 1, 2, 3 같은 걸 지어냈다. 형식 검증을 통과해도 내용이 사실이라는 뜻은 아니라서, 환각은 따로 확인해야 한다.

---

## 10. 대화 메모리

LLM은 기본적으로 stateless라서 직전 질문을 기억하지 못한다. 대화를 이어 가려면 애플리케이션이 이력을 관리해서 매번 같이 보내야 한다.

- `ChatMemory`: 대화 이력 저장소. 필요하면 JDBC 등으로 DB에 저장할 수 있고 Redis, Cassandra, MongoDB 같은 NoSQL도 지원한다.
- `MessageWindowChatMemory`: 최근 메시지 N개만 유지한다. 오늘은 10개로 했고 메모리에 저장했다.
- `MessageChatMemoryAdvisor`: 요청 전에 이전 이력을 프롬프트에 넣고, 대화 내용을 저장해 준다.
- `conversationId`: 대화를 구분하는 값. 같아야 같은 대화로 기억한다.

10개는 질문 10번이 아니라 메시지 10개다. 질문과 답변이 각각 하나씩이다.

설정 클래스에서 `memoryChatClient` 빈을 만들었고, 메서드 이름이 빈 이름이 된다. 쓰는 쪽에서는 `@Qualifier`로 지정해야 한다. 처음에 이 설정 클래스가 없어서 앱 실행 중 에러가 났다.

<details>
<summary>메모리 설정, 서비스, 컨트롤러 코드</summary>

```java
@Configuration
public class ChatConfig {

    @Bean
    public ChatMemory chatMemory() {
        return MessageWindowChatMemory.builder()
                .maxMessages(MAX_MESSAGES)     // 최근 10개 메시지만 유지 (윈도우 = 토큰 비용)
                .build();
    }

    @Bean
    public ChatClient memoryChatClient(ChatClient.Builder builder, ChatMemory chatMemory) {
        return builder
                .defaultAdvisors(MessageChatMemoryAdvisor.builder(chatMemory).build())
                .build();
    }
}
```

```java
@Service
public class MemoryChatService {

    private final ChatClient chatClient;

    public MemoryChatService(@Qualifier("memoryChatClient") ChatClient chatClient) {
        this.chatClient = chatClient;
    }

    public String chat(String conversationId, String message) {
        return chatClient.prompt()
                .user(message)
                .advisors(a -> a.param(ChatMemory.CONVERSATION_ID, conversationId))
                .call()
                .content();
    }

    public Flux<String> chatStream(String conversationId, String message) {
        return chatClient.prompt()
                .user(message)
                .advisors(a -> a.param(ChatMemory.CONVERSATION_ID, conversationId))
                .stream()
                .content();
    }
}
```

```java
@RestController
@RequestMapping("/api/chat")
public class MemoryChatController {

    private final MemoryChatService memoryChatService;

    public MemoryChatController(MemoryChatService memoryChatService) {
        this.memoryChatService = memoryChatService;
    }
    @PostMapping("/{conversationId}")
    public String chat(@PathVariable String conversationId,
                       @RequestBody String message) {
        return memoryChatService.chat(conversationId, message);
    }
    @GetMapping(value = "/{conversationId}/stream",
            produces = MediaType.TEXT_EVENT_STREAM_VALUE)
    public Flux<String> stream(@PathVariable String conversationId,
                               @RequestParam String message) {
        return memoryChatService.chatStream(conversationId, message);
    }
}
```

</details>

### 테스트 결과

| 상황 | 이름 기억 |
|---|---|
| `kenneth` ID로 이름을 말하고 같은 ID로 다시 질문 | O |
| 다른 ID로 이름을 질문 | X |
| `stream()`으로 같은 ID에 질문 | O |

---

## 11. Advisor

Advisor는 LLM 호출 전후에 끼어드는 인터셉터다. 서블릿 필터나 Spring AOP의 Around Advice와 비슷하다. 비즈니스 코드를 고치지 않고 공통 기능을 붙일 수 있다. LangChain에서는 메모리 같은 기능을 다른 방식으로 다루는데, Spring AI는 Advisor로 표준화했다.

할 수 있는 일은 이런 것들이다.

- 대화 이력 넣기
- 검색한 문서 넣기
- 금칙어가 있으면 LLM 호출 막기
- 요청과 응답을 로그나 DB에 남기기
- 응답 검증 후 재요청
- Tool 호출 반복 처리

| Advisor | 역할 |
|---|---|
| `MessageChatMemoryAdvisor` | 대화 이력을 메시지 목록으로 넣고 저장 |
| `QuestionAnswerAdvisor` | 벡터 스토어에서 찾은 문서를 프롬프트에 넣기. RAG에서 사용 |
| `SafeGuardAdvisor` | 민감한 단어가 있으면 호출 차단 |
| `SimpleLoggerAdvisor` | 요청과 응답 로그 출력 |
| `StructuredOutputValidationAdvisor` | 출력 구조를 검증하고 실패하면 다시 요청 |
| `ToolCallingAdvisor` | Tool 호출 반복을 Advisor 체인에서 처리 |

- 모든 요청에 적용하려면 `defaultAdvisors()`, 특정 요청에만 적용하려면 `advisors()`를 쓴다.
- `call()`과 `stream()` 모두에 적용할 수 있다.
- 여러 개일 때는 order 값이 작을수록 우선순위가 높다.
- `SafeGuardAdvisor`는 LLM을 부르기 전에 막기 때문에 차단된 요청은 비용이 안 든다.

<details>
<summary>여러 Advisor를 함께 등록하는 예시</summary>

```java
// 금칙어 차단 — LLM 호출 전에 막으므로 비용도 들지 않음
SafeGuardAdvisor safeGuard = SafeGuardAdvisor.builder()
        .sensitiveWords(List.of("주민등록번호", "비밀번호"))
        .failureResponse("민감한 정보는 다룰 수 없습니다.")
        .order(0)
        .build();

// 요청·응답 로그 — application.properties에 아래 설정이 있어야 출력됨
// logging.level.org.springframework.ai.chat.client.advisor=DEBUG
SimpleLoggerAdvisor logger = SimpleLoggerAdvisor.builder().build();

// 구조화 출력 검증 + 최대 3회 재요청
StructuredOutputValidationAdvisor validator = StructuredOutputValidationAdvisor.builder()
        .outputType(Movie.class)
        .maxRepeatAttempts(3)
        .build();

ChatClient chatClient = builder.defaultAdvisors(safeGuard, logger).build();
```

</details>

### 직접 만들기: 호출 시간 재기

Advisor는 직접 구현할 수도 있다. 요청 전에 시작 시간을 context에 담고, 응답 후에 꺼내서 현재 시간에서 빼면 된다. 가장 바깥에서 재도록 우선순위를 높게 준다.

<details>
<summary>TimingAdvisor 예시 코드</summary>

```java
/** 요청·응답 사이의 처리 시간을 로그로 남기는 Advisor 예시 */
@Slf4j
public class TimingAdvisor implements BaseAdvisor {
    private static final String START_KEY = "timing.start";

    @Override
    public ChatClientRequest before(ChatClientRequest request, AdvisorChain chain) {
        // 컨텍스트에 시작 시각을 담아 after()로 전달
        return request.mutate().context(START_KEY, System.currentTimeMillis()).build();
    }

    @Override
    public ChatClientResponse after(ChatClientResponse response, AdvisorChain chain) {
        long start = (long) response.context().get(START_KEY);
        log.info("LLM 처리 시간: {} ms", System.currentTimeMillis() - start);
        return response;
    }

    @Override
    public int getOrder() {
        return 0;   // 값이 작을수록 먼저 실행
    }
}
```

</details>

---

## 12. React: 라우터, Zustand, Hook

Todo 예제 3단계로 비교했다.

1. 기본 React
2. React Router 적용
3. React Router + Zustand 적용

실행은 `npm install` 후 `npm run dev`로 한다. React Developer Tools를 설치하면 F12의 Components 탭에서 컴포넌트 구조, props, 상태 값 변화를 볼 수 있다.

### Props Drilling

입력창은 `Form`에 있는데, 입력값 상태와 이벤트 핸들러는 부모인 `App`에 있다. 목록을 보여 주는 형제 컴포넌트도 그 값을 써야 하기 때문이다.

그래서 `App` → `TodoItemList` → `TodoItem` 순서로 함수를 계속 내려 줘야 한다. 중간 컴포넌트는 자기가 쓰지 않아도 전달만 한다. 앱이 커질수록 최상위 컴포넌트가 복잡해진다. 이게 Props Drilling이다.

### React Router

React는 HTML 페이지가 하나라서 라우터가 없으면 새로고침, 뒤로 가기, 페이지 링크 공유가 제대로 안 된다. Next.js는 폴더 구조가 곧 경로지만, React는 `react-router-dom`을 따로 설치하고 설정해야 한다.

- `BrowserRouter`: 최상위 `App`을 감싼다.
- `Routes`, `Route`: 어떤 경로에 어떤 컴포넌트를 보여 줄지 정한다.
- `NavLink`: 일반 `a` 태그 대신 쓰고, 현재 페이지를 다른 스타일로 표시할 수 있다.
- `path="*"`: 없는 주소를 처리한다.

<details>
<summary>라우터 설정 예시</summary>

```jsx
// App.jsx
<nav>
<NavLink to="/" end className={navClass}>할 일 목록</NavLink>
<NavLink to="/basic" className={navClass}>기초 컴포넌트</NavLink>
</nav>

<Routes>
    <Route path="/" element={<TodoPage />} />
    <Route path="/basic" element={<BasicPage />} />
    <Route path="*" element={<p>없는 주소입니다.</p>} />
</Routes>
```

</details>

라우터만 적용했더니, 할 일을 추가하고 다른 페이지에 갔다 오면 목록이 사라졌다. 상태가 `TodoPage`의 `useState`에 있어서 페이지가 unmount되면 같이 없어지기 때문이다.

### Zustand

Zustand는 작고 빠른 상태 관리 라이브러리다. 컴포넌트 바깥에 store를 만들고, 필요한 컴포넌트가 바로 꺼내 쓴다.

- 페이지를 이동해도 목록이 유지된다.
- Props Drilling 없이 상태와 함수를 가져올 수 있다.
- 기본 설정으로는 새로고침하면 초기화된다.

React에도 Context가 있지만 불편한 점이 있다. 예전에는 Redux를 많이 썼는데 action, reducer 등을 만들어야 해서 구조가 복잡하다. Zustand는 훨씬 단순해서 요즘 많이 쓴다.

### Hook이 나온 배경

예전에는 `React.Component`를 상속받는 클래스 컴포넌트를 썼다. 생성자를 만들고 `componentDidMount`, `componentDidUpdate` 같은 생명주기 메서드를 오버라이딩해야 했다. 코드가 길고, `this` 때문에 헷갈리고, 생명주기를 이해하기도 어려웠다.

2019년 React 16.8부터 함수형 컴포넌트에서 Hook을 쓸 수 있게 됐다. 원래 함수형 컴포넌트에서는 상태 관리와 생명주기 처리를 할 수 없었는데, 그걸 가능하게 해 주는 함수가 Hook이다.

- `useState`: 상태 변수 만들기
- `useEffect`: 렌더링 이후 작업 처리. 의존하는 값에 따라 한 번만 실행하거나 값이 바뀔 때 실행한다. 서버 통신에 많이 쓴다.
- `useCallback`: 함수를 기억해 두고 재사용하기

---

## 여담

솔직히 AI 전공생이었다보니 백엔드 프론트엔드 하다가 AI 내용이 나오니까 확실히 더 쉽고 빠르게 이해도 되고 재밌게 들었던 것 같다.

---

#LGCNS #LGCNS7기 #LGCNS7기TIL #내일배움카드 #K-DT

# [Day 34]  LG CNS AM Inspire Camp 7기 TIL
작성일: 2026.12.11 (금) | 과목: AI 서비스 개발을 위한 백엔드

## 오늘 학습한 주제

- RAG 파이프라인 코드 살펴보기
- pgvector 컨테이너에서 데이터 확인하기
- RAG 튜닝
- RAG 평가
-  MCP
- Tool Calling
- 멀티모달


---

## 1. RAG 파이프라인 코드 살펴보기

### 적재

1. 문서를 읽어서 `Document` 객체 리스트로 만든다.
2. 메타데이터를 붙인다. 출처, 카테고리, 담당 부서, 문서 업데이트 날짜 같은 정보다.
3. `TokenTextSplitter`로 청크를 나눈다. 기본 청크 크기는 500으로 했다.
4. 같은 컬렉션의 기존 데이터를 지운다.
5. `vectorStore.add()`로 저장한다. 이때 청크마다 임베딩 API가 호출돼서 벡터로 바뀐다.

<details>
<summary>적재 코드</summary>

```java
TextReader reader = new TextReader(policyDoc);
        reader.getCustomMetadata().put("source", "company-policy.txt");
        List<Document> docs = reader.get();

        TokenTextSplitter splitter = TokenTextSplitter.builder()
                .withChunkSize(400)         // 기본 텍스트 분할 토큰 크기
                .withMinChunkSizeChars(100)             // 최소 문자(Char) 단위 크기
                .withMinChunkLengthToEmbed(5)           // 임베딩할 최소 길이
                .withMaxNumChunks(10000)                // 최대 생성 가능 Chunk 수
                .withKeepSeparator(true)               // 구분자(Separator) 유지 여부
                .build();

        List<Document> chunks = splitter.apply(docs);
        VectorStore vectorStore = SimpleVectorStore.builder(embeddingModel).build();
        vectorStore.add(chunks);
```

</details>

### 의존성 차이

- `spring-ai-vector-store-advisor`: `QuestionAnswerAdvisor`와 메모리에서만 잠깐 쓰는 `SimpleVectorStore`가 들어 있다. H2 같은 느낌이다.
- `spring-ai-starter-vector-store-pgvector`: 실제로 설치한 pgvector에 접속할 때 필요하다. 마리아 DB를 쓸 때 JDBC 드라이버를 넣었던 것과 비슷한 역할이다. 벡터 DB를 따로 구성하지 않았다면 넣으면 안 된다.

### 검색과 답변 생성

시스템 프롬프트는 사내 규정 안내 도우미 역할로 줬다.

- 제공된 문서 내용만 가지고 한국어로 답한다.
- 근거에 없는 내용은 추측하지 말고 "제공된 문서에서 확인할 수 없습니다"라고 답한다.
- 답변 끝에 근거 번호를 표시한다.

`ChatClient`는 두 개를 만들었다. 하나는 아무것도 안 붙인 일반 클라이언트고, 하나는 `QuestionAnswerAdvisor`를 붙인 RAG용 클라이언트다.

`QuestionAnswerAdvisor`는 질문과 유사도가 높은 문서를 벡터 스토어에서 찾아서 프롬프트에 넣어주는 일까지 해준다. 검색 결과를 직접 문자열로 이어 붙여도 되지만 이걸 쓰면 한 번에 된다.

`topK`는 질문과 가장 비슷한 문서를 몇 개 가져올지 정하는 값이고 기본값은 4로 뒀다.

<details>
<summary>RAG용 ChatClient</summary>

```java
    public RagService(VectorStore vectorStore,
                      ChatClient.Builder builder,
                      @Value("${rag.top-k:4}") int defaultTopK) {
        this.vectorStore = vectorStore;
        this.defaultTopK = defaultTopK;

        // S15 — Advisor 하나로 검색 -> 주입 -> 생성이 완성된다
        // 검색 범위를 이 장의 collection으로 한정 (같은 테이블의 chap06 데이터가 섞이지 않도록)
        this.ragChatClient = builder.clone()
                .defaultSystem(RAG_SYSTEM_PROMPT)
                .defaultAdvisors(
                        QuestionAnswerAdvisor.builder(vectorStore)
                                .searchRequest(SearchRequest.builder()
                                        .topK(defaultTopK)
                                        .filterExpression(collectionFilter().build())
                                        .build())
                                .build())
                .build();

        this.plainChatClient = builder.clone().build();
    }
```

</details>

## 2. pgvector 컨테이너에서 데이터 확인하기

Docker Desktop이 켜져 있어야 한다. 앱을 실행하면 컨테이너가 같이 올라가고, 적재한 데이터는 `vector_store` 테이블에 들어간다.

`docker exec -it`는 실행 중인 컨테이너 안에서 새 명령을 실행하는 것이다.

- `-i`: 키보드 입력을 컨테이너 안으로 전달한다.
- `-t`: 가상 터미널을 열어줘서 프롬프트, 방향키, `Ctrl+C` 같은 게 정상 동작한다.
- 컨테이너 이름 대신 컨테이너 ID를 써도 된다.
- 알파인 리눅스처럼 아주 작은 이미지에는 `/bin/bash`가 없을 수 있다. 그럴 때는 `/bin/sh`를 쓴다.

`psql` 화면이 길게 나오면 `q`로 빠져나온다. `exit`는 두 번 해야 한다. 한 번은 `psql`에서, 한 번은 컨테이너에서 나오는 것이다.

---

## 3. RAG 튜닝

### 왜 필요한가

질문 두세 개 던져보고 "괜찮네" 하는 건 감으로 하는 튜닝이다. 표본이 없어서 좋아졌는지 나빠졌는지 알 수 없고, 담당자가 바뀌면 판단 기준도 달라진다. 그래서 평가 질문 세트를 만들고 측정하면서 튜닝해야 한다.

1. 기대하는 근거를 먼저 정의한다.
2. 파라미터를 바꾼다.
3. 전체 세트를 자동으로 평가한다.
4. 점수를 비교한다. 예를 들어 청크를 500에서 300으로 바꿨더니 0.72가 0.82가 되는 식이다.

### 튜닝할 값 세 가지

| 파라미터 | 뜻 | 크면 | 작으면 |
|---|---|---|---|
| 청크 크기 | 문서를 자르는 단위 | 문맥은 온전한데 상관없는 내용이 섞임 | 정밀하게 찾지만 문맥이 잘림 |
| `topK` | 가져올 근거 개수 | 정답이 포함될 확률은 오르지만 노이즈와 토큰 비용 증가 | 필요한 근거를 놓칠 수 있음 |
| `threshold` | 이 점수보다 낮으면 버리는 기준 | 관련 있는 근거까지 버릴 수 있음 | 상관없는 근거도 통과함 |

청크끼리 일부를 겹치게 하는 것을 오버랩이라고 한다. 경계에 걸친 내용이 살아남는 대신 저장량이 늘어난다. 수업에서는 20% 정도가 자동 적용되는 것 같다고 하셨는데, 찾아보니 Spring AI 공식 문서의 기본값은 겹침 없음이었다. 수업에서 쓰는 버전에서 설정이 되는지는 따로 확인해봐야겠다.

### 청크 크기를 바꿔서 적재하기

인사 규정과 계약서를 200, 500, 1000 세 가지 크기로 각각 적재했다. 튜닝용 컬렉션만 지우고 다시 넣기 때문에 챕터 5 데이터는 그대로 남는다.

| 청크 크기 | 인사 규정 | 계약서 | 합계 |
|---|---|---|---|
| 200 | 11 | 30 | 41 |
| 500 | 4 | 12 | 16 |
| 1000 | 2 | 8 | 10 |

청크가 클수록 개수가 줄어든다.

properties에 `200,500,1000`처럼 문자열로 적어둔 값은 쉼표로 자르고, 공백을 지우고, 숫자로 바꿔서 리스트로 만들어 사용했다.

<details>
<summary>청크 크기별 적재 코드</summary>

```java
public TuningService(VectorStore vectorStore,
                         @Value("classpath:docs/company-policy.txt") Resource policyDoc,
                         @Value("classpath:docs/sample-contract.pdf") Resource contractDoc,
                         @Value("${rag.chunk-sizes:200,500,1000}") String chunkSizesCsv) {
        this.vectorStore = vectorStore;
        this.policyDoc = policyDoc;
        this.contractDoc = contractDoc;
        this.chunkSizes = Arrays.stream(chunkSizesCsv.split(","))
                .map(String::trim).map(Integer::parseInt).toList();
    }

    public Map<String, Object> ingestAll() {
        vectorStore.delete(collectionFilter().build());

        Map<String, Object> result = new LinkedHashMap<>();
        for (int size : chunkSizes) {
            List<Document> docs = new ArrayList<>();
            docs.addAll(readPolicy(size));
            docs.addAll(readContractPdf(size));

            List<Document> chunks = TokenTextSplitter.builder()
                    .withChunkSize(size)                                // 기본 텍스트 분할 토큰 크기
                    .withMinChunkSizeChars(MIN_CHUNK_SIZE_CHARS)        // 최소 문자(Char) 단위 크기
                    .withMinChunkLengthToEmbed(MIN_CHUNK_LENGTH_TO_EMBED) // 임베딩할 최소 길이
                    .withMaxNumChunks(MAX_NUM_CHUNKS)                   // 최대 생성 가능 Chunk 수
                    .withKeepSeparator(true)                            // 구분자(Separator) 유지 여부
                    .build()
                    .apply(docs);

            vectorStore.add(chunks);

            double avgLen = chunks.stream().mapToInt(d -> d.getText().length()).average().orElse(0);
            long policyCount = chunks.stream().filter(d -> SOURCE_POLICY.equals(d.getMetadata().get("source"))).count();
            result.put("chunkSize_" + size, Map.of(
                    "chunks", chunks.size(),
                    "policyChunks", policyCount,
                    "contractChunks", chunks.size() - policyCount,
                    "avgChars", Math.round(avgLen)));
            log.info("적재 완료 [chunkSize={}] -> {}건 (인사규정 {} / 계약서 {}, 평균 {}자)",
                    size, chunks.size(), policyCount, chunks.size() - policyCount, Math.round(avgLen));
        }
        return result;
    }
```

</details>

### 청크 크기별 근거 비교

`topK`를 1로 두고 같은 질문을 던졌다.

질문은 "근속 5년차 직원의 연차는 며칠이고, 급한 일로 미리 신청하지 못하면 어떻게 되나"였다. 답하려면 인사 규정 12조 안에서 떨어져 있는 항들이 다 필요하다.

- 80% 이상 출근하면 15일의 유급휴가
- 3년 이상 근속하면 최초 1년을 초과하는 2년마다 1일 가산
- 긴급한 사유가 있으면 사후 승인 가능

| 청크 크기 | 결과 |
|---|---|
| 200 | 조항이 중간에 잘려서 예외 조건이 다른 청크로 갈 수 있음. 반쪽짜리 답이 됨 |
| 500 | 12조가 한 청크에 들어와서 필요한 근거를 다 담음 |
| 1000 | 12조는 담지만 5조, 13조 같은 상관없는 내용까지 섞임 |

점수는 세 가지 모두 0.4 안팎으로 비슷했다. 점수가 높아도 조항이 깨져 있을 수 있으니 내용을 같이 봐야 한다. 계약서 질문으로도 크기별 비교를 해봤는데 거기서는 200이 점수가 조금 더 높았다.

결론은 작게 자르면 놓치고 크게 자르면 섞인다는 것이다. 다만 정답은 없다. 테스트해보니 인사 규정처럼 작은 문서는 200이 500보다 답을 잘하기도 했다고 한다.

### topK, threshold, 카테고리 바꿔보기

청크 크기는 500으로 고정하고 다른 값들을 바꿨다.

topK 비교: "병가를 쓰면 월급이 얼마나 나오나"

- `topK=1`: 1건, 점수 0.38 정도
- `topK=5`: 4건만 나왔다. 조건에 맞는 청크가 4개뿐이라서다. 점수는 0.38, 0.30, 0.16, 0.15로 뒤로 갈수록 거의 상관없는 내용이었다.

이 근거를 전부 LLM에 넘기기 때문에 `topK`를 늘리면 입력 토큰도 늘어난다.

threshold 비교: `topK=5`

- 0.25: 2건 남음
- 0.4: 0건. 가장 높은 점수가 0.38이라서 기준이 너무 높았다.

문서에 없는 질문: "구내식당 점심 메뉴가 뭔가"

- threshold 0: 상관없는 청크 3개가 억지로 나옴. 점수는 0.16, 0.15, 0.13
- threshold 0.25: 0건

근거가 없는 질문에 억지로 근거를 주면 LLM이 지어낼 재료가 된다. 0건이 나오고 "확인할 수 없습니다"라고 답하는 게 맞다.

카테고리 필터: 검수 결과처럼 계약서 내용을 묻는 질문

- 필터 없음: 거의 상관없는 인사 규정 청크가 2개 섞여 나옴
- 계약서로 필터: 계약서 청크만 4개 나옴

이 데이터에서는 관련 있는 질문이 0.38 정도, 문서에 없는 질문이 0.1대라서 `threshold`는 0.25 정도가 적당했다. 점수의 절대값은 임베딩 모델과 문서에 따라 달라지니까 내 데이터로 직접 맞춰야 한다. 지금 쓰는 모델은 `text-embedding-3-small`이다.

---

## 4. RAG 평가

눈으로 매번 확인할 수는 없으니 시험 보는 역할과 채점하는 역할을 나눠서 자동화한다.

### 평가 세트

`resources/eval` 폴더의 JSON 파일이고, 말하자면 답안지다. 질문, 유형, 기대하는 근거 조항이 들어 있다. 이번 평가는 인사 규정만 대상으로 한다.

| 유형 | 뜻 | 예시 |
|---|---|---|
| 일반 | 문서 표현과 거의 같은 질문 | 연차 유급휴가는 며칠인가 |
| 경계 | 뜻은 같은데 표현을 살짝 바꾼 질문 | 입사한 지 한 달 됐는데 집에서 일해도 되나 |
| 함정 | 문서에 아예 없는 질문 | 주차장, 구내식당 점심, 주재원 파견 수당 |

경계 질문 예시를 더 보면 이렇다.

- "일주일 넘게 아파서 쉬면 월급이 나오나": 14조에 따라 30일까지는 100%, 이후는 70%라서 100% 나온다고 해야 한다.
- "휴가를 내려면 언제까지, 누구 승인을 받나": 문서는 연차라고 쓰지만 질문은 휴가라고 했다. 3일 전까지 신청하고 팀장 승인을 받는다.

평가 세트를 만들 때 일반 질문은 LLM이 생성해도 꽤 잘 맞는다. 경계 질문은 사람이 보강해야 하고, 함정 질문은 정말 문서에 없는지 사람이 확인해야 한다. 이렇게 사람이 중간에 개입하는 걸 HITL이라고 한다.

### 시험 보는 서비스

`RagAnswerService`가 수험생 역할이다.

1. 튜닝에서 찾은 값으로 유사도 검색을 한다.
2. 근거가 0건이면 LLM을 호출하지 않고 바로 "확인할 수 없습니다"를 돌려준다.
3. 근거가 있으면 질문과 함께 컨텍스트로 넘겨서 답변을 받는다.
4. 답변, 근거 목록, 대략적인 토큰 수를 반환한다.

여기서는 `QuestionAnswerAdvisor`를 안 썼다. 0건일 때 호출 없이 끝내야 하고, 검색과 생성 중 어디서 실패했는지 코드에서 보여야 하기 때문이다.

<details>
<summary>답변 서비스 코드</summary>

```java
    public RagAnswer ask(String question) {
        FilterExpressionBuilder b = new FilterExpressionBuilder();
        List<Document> docs = vectorStore.similaritySearch(
                SearchRequest.builder()
                        .query(question)
                        .topK(topK)
                        .similarityThreshold(threshold)
                        .filterExpression(b.and(
                                b.and(TuningService.collectionFilter(),
                                        b.eq(TuningService.CHUNK_SIZE_KEY, String.valueOf(activeChunkSize))),
                                b.eq("source", TuningService.SOURCE_POLICY)).build())
                        .build());
        if (docs.isEmpty()) {
            return new RagAnswer(question, NOT_FOUND_ANSWER, List.of(), 0);
        }
        String context = docs.stream().map(Document::getText).collect(Collectors.joining("\n---\n"));

        String answer = chatClient.prompt()
                .system(SYSTEM_PROMPT)
                .user(u -> u.text("[근거]\n{ctx}\n\n[질문]\n{q}")
                        .param("ctx", context)
                        .param("q", question))
                .call()
                .content();
        int contextTokensApprox = context.length() / CHARS_PER_TOKEN_APPROX;
        return new RagAnswer(question, answer, docs, contextTokensApprox);
    }
```

</details>

### 채점하는 서비스

`EvaluationService`가 채점자다. Spring AI가 제공하는 채점 클래스는 이런 게 있다.

- `RelevancyEvaluator`: 질문, 답변, 근거를 보고 관련성을 따진다. 동문서답을 잡아낸다.
- `FactCheckingEvaluator`: 답변이 근거 문서로 뒷받침되는지 본다. 지어낸 내용을 잡아낸다.

이번 실습에서는 `RelevancyEvaluator`를 쓴다. 함정 질문에는 "확인할 수 없습니다"라고 답해야 성공이고, 검색이 기대한 근거를 맞혔는지도 같이 본다.

<details>
<summary>채점 코드</summary>

```java
public Report run() {
        List<ItemResult> items = new ArrayList<>();

        for (EvaluationSet.EvalQuestion evalQuestion : evaluationSet.questions()) {
            RagAnswerService.RagAnswer ragAnswer = ragService.ask(evalQuestion.question());
            boolean saidNotFound = ragAnswer.answer().contains(NOT_FOUND_MARKER);
            Boolean evidenceHit = evidenceHit(evalQuestion.expectedSource(), ragAnswer.evidences());

            boolean pass;
            String note;

            if (!evalQuestion.answerable()) {
                pass = saidNotFound;
                note = pass ? "환각 억제 성공" : "근거 없이 답변함 (환각)";
            } else if (saidNotFound) {
                pass = false;
                note = Boolean.TRUE.equals(evidenceHit)
                        ? "근거는 검색됐으나 답변 실패 (프롬프트·생성 확인)"
                        : "검색 실패 (topK/threshold/청크 크기 확인)";
            } else {
                EvaluationRequest req = new EvaluationRequest(evalQuestion.question(), ragAnswer.evidences(), ragAnswer.answer());
                EvaluationResponse res = relevancyEvaluator.evaluate(req);
                pass = res.isPass();
                note = pass ? "관련성 통과" : "관련성 미달 (동문서답 가능성)";
            }

            items.add(new ItemResult(evalQuestion.id(), evalQuestion.type(), evalQuestion.question(), pass, note, evidenceHit,
                    ragAnswer.contextTokensApprox(), preview(ragAnswer.answer())));
            log.info("[{}] {} - {} (근거 적중: {})", evalQuestion.id(), pass ? "PASS" : "FAIL", note,
                    evidenceHit == null ? "-" : evidenceHit);
        }

        return summarize(items);
    }
```

</details>

---

## 5. MCP

### 개념

MCP는 AI와 외부 도구를 연결하는 방식을 표준화한 것

- MCP 서버: 도구를 제공하는 쪽
- MCP 클라이언트: 서버에 연결해서 도구를 쓰는 쪽. 우리 스프링 앱이 이 역할이다.

순서는 서버 연결, 도구 목록 조회와 LLM에게 설명 전달, 호출, 결과를 답변에 반영하는 흐름이다.

### 파일 시스템 MCP

LLM은 스스로 파일을 못 읽는다. 파일 시스템 MCP 서버가 도구를 제공하면 AI가 그걸 통해 파일을 읽고 수정할 수 있다. 파일을 건드리는 만큼 조심해서 써야 한다.

준비한 것들은 이렇다.

- `docs`와 같은 위치에 `mcp-docs` 폴더를 만들고 회의록 같은 마크다운 문서를 넣었다. MCP는 이 폴더에만 접근할 수 있게 했다.
- `pom.xml`에 `spring-ai-starter-mcp-client` 의존성을 추가했다.
- IntelliJ의 환경 변수 편집에서 `MCP_ENABLED=true`를 넣었다.
- 윈도우는 `npx`를 직접 실행하지 못해서 `cmd /c`를 거친다. 맥은 바로 `npx`를 쓰면 된다.

설치는 따로 안 해도 `npx`가 알아서 해준다. 대신 처음 실행할 때 시간이 좀 걸린다. 도구 호출 과정을 보고 싶으면 Spring AI 로그 레벨을 `DEBUG`로 낮추면 되는데, 로그가 엄청 많이 찍히니까 볼 때만 켜는 게 좋다.

### 내부 동작

1. 의존성을 추가하고 `enabled`를 켜면 자동 설정이 동작한다.
2. `McpStdioClientProperties`가 설정 파일의 명령어를 객체에 바인딩한다.
3. `StdioTransportAutoConfiguration`이 `StdioClientTransport`를 만들고 MCP 서버 프로세스를 띄운다.
4. `McpSyncClient`가 생성돼서 초기화하고 도구 목록을 가져온다.
5. `McpToolCallbackAutoConfiguration`이 `ToolCallbackProvider`를 빈으로 등록한다.
6. 컨트롤러에서 이걸 주입받아 `ChatClient`에 도구로 등록한다.

컨트롤러는 `ObjectProvider<ToolCallbackProvider>`로 감싸서 받는다. 질문이 비어 있으면 400 에러로 끝낸다.

예전에는 `defaultToolCallbacks()`를 썼는데 Spring AI 2.0부터는 사용 중단 예정이라 `defaultTools()`를 쓰는 게 좋다.

<details>
<summary>MCP 컨트롤러</summary>

```java
    @GetMapping("/ask")
    public ResponseEntity<Map<String, Object>> ask(@RequestParam(defaultValue = "") String q) {
        if (q.isBlank()) {
            return ResponseEntity.badRequest().body(Map.of("error", MSG_EMPTY_QUESTION));
        }

        ToolCallbackProvider mcpTools = mcpToolProvider.getIfAvailable();
        if (mcpTools == null) {
            return ResponseEntity.ok(Map.of("question", q, "note", MSG_MCP_DISABLED));
        }

        for (ToolCallback callback : mcpTools.getToolCallbacks()) {
            log.debug("[MCP 도구] {} - {}", callback.getToolDefinition().name(),
                    callback.getToolDefinition().description());
        }

        ChatClient chatClient = builder.clone()
                .defaultSystem(SYSTEM_PROMPT)
                .defaultTools(mcpTools)
                .build();
        String answer = chatClient.prompt().user(q).call().content();
        return ResponseEntity.ok(Map.of("mode", MODE_MCP, "question", q, "answer", String.valueOf(answer)));
    }
```

</details>

### 시스템 프롬프트

- 사용자 문서 폴더를 다루는 도우미다.
- 파일 질문을 받으면 경로를 묻지 말고 도구로 직접 찾는다.
- `list_allowed_directories`로 접근 가능한 폴더 확인, `list_directory`로 목록 확인, 관련 파일 읽기 순서로 한다.
- 읽은 내용만 근거로 답하고 추측하지 않는다.
- 파일을 만들거나 수정하는 도구는 쓰지 않는다.

### 실습

| 요청 | 결과 |
|---|---|
| 폴더에 어떤 파일이 있나 | O, 목록을 알려줌 |
| 회의록에서 다음 배포일 | O, 12월 18일 |
| 회의 참석자 | O, 개발팀 4명과 기획팀 1명 |
| 참석자에 프론트엔드 개발자 1명 추가 | O, `edit_file`로 실제 수정됨 |

도구는 `read_text_file`, `write_file`, `edit_file`, `list_directory` 등 열다섯 개 정도였고 삭제 도구는 없었다.

### 다른 MCP들

| MCP | 용도 |
|---|---|
| GitHub | 저장소 검색, 이슈와 PR 조회, PR 영향 분석, 커밋 메시지 정리 |
| Playwright | 브라우저를 띄워서 E2E 테스트 자동화, 웹에서 정보 가져오기 |
| Context7 | 최신 라이브러리 문서를 제공해서 환각 줄이기 |
| Tavily, Brave Search | 웹 검색. Tavily는 키를 발급받아야 하고 어느 정도는 무료 |
| Firecrawl | 웹페이지를 크롤링해서 정제된 텍스트로 변환 |
| Postgres, Supabase, Firebase | DB 연동. 테이블을 지우는 사고가 날 수 있으니 읽기 전용 권장 |
| Notion | 문서 읽기와 쓰기 |
| Jira | 프로젝트 관리 |
| Slack | 채널 메시지 자동화 |

여러 서버를 붙일 때는 연결 방식, 타임아웃, 인증 정보를 따로 관리하는 게 좋다.

---

## 6. Tool Calling

MCP가 남이 만든 도구를 가져다 쓰는 거라면, 이번에는 우리 업무 로직이 담긴 메서드를 AI가 호출하게 하는 것이다.

LLM은 코드를 직접 실행하지 않는다.

1. 도구 목록과 설명을 LLM에게 전달한다.
2. LLM이 질문을 보고 도구가 필요한지 판단한다.
3. Spring AI가 해당 메서드를 실행한다.
4. 결과를 LLM에게 다시 주면 자연어로 답변을 만든다.

### RAG와 Tool 중 뭘 쓸까

| 상황 | 방법 |
|---|---|
| 규정, 매뉴얼처럼 잘 안 변하는 문서 | RAG |
| 현재 재고, 현재 상태처럼 실시간으로 변하는 데이터 | Tool |
| 신용대출 자격 판별이나 이자 계산 같은 사내 업무 로직 | Tool |

복잡한 계산은 LLM에게 맡기는 것보다 업무 시스템에 정해둔 로직을 호출하는 게 훨씬 정확하다.

### 날씨 도구

메서드에 `@Tool`을 붙이고 설명을 꼭 적어야 한다. LLM이 이 설명을 보고 쓸지 말지 정하기 때문이다. 파라미터에도 `@ToolParam`으로 설명을 단다. 메서드 이름이 도구 이름이 된다.

외부 API 대신 서울은 맑음, 부산은 흐림, 제주는 비라는 가짜 데이터를 썼다.

<details>
<summary>날씨 도구</summary>

```java
@Component
public class WeatherTools {

    private static final Logger log = LoggerFactory.getLogger(WeatherTools.class);

    private static final Map<String, String> FAKE_WEATHER = Map.of(
            "서울", "맑음, 기온 3도, 미세먼지 나쁨",
            "부산", "흐림, 기온 8도, 미세먼지 보통",
            "제주", "비, 기온 11도, 강풍 주의보"
    );

    private static final String MSG_NO_CITY = "도시명이 비어 있습니다. 서울, 부산, 제주 중 하나를 지정하세요.";
    private static final String MSG_NOT_FOUND = "'%s'의 날씨 정보를 찾을 수 없습니다. 서울, 부산, 제주만 조회 가능합니다.";

    @Tool(description = "지정한 한국 도시의 현재 날씨를 조회한다. 도시명은 '서울', '부산', '제주' 중 하나여야 한다.")
    public String getCurrentWeather(
            @ToolParam(description = "날씨를 조회할 도시명. 예: 서울") String city) {

        log.info("[Tool 호출] getCurrentWeather(city={})", city); 
        
        if (city == null || city.isBlank()) {
            return MSG_NO_CITY;
        }
        String weather = FAKE_WEATHER.get(city.trim());

        if (weather == null) {
            return MSG_NOT_FOUND.formatted(city);
        }
        return "%s의 현재 날씨: %s".formatted(city.trim(), weather);
    }
}
```

</details>

### 도구를 쓸 때와 안 쓸 때

`ChatClient`를 도구를 등록한 것과 안 한 것 두 개 만들어서 비교했다. 시스템 프롬프트에는 날씨 질문이면 반드시 도구를 쓰고, 도구가 돌려준 사실로만 답하라고 했다.

| 질문 | 결과 |
|---|---|
| 서울 날씨 어때 | 도구를 호출해서 답함 O |
| 대전 날씨 어때 | 조회할 수 없다고 답함 |
| 서울 날씨 어때, 도구 없이 | 알 수 없으니 기상청이나 날씨 앱을 확인하라고 함 |
| 부산이 들어간 날씨 아닌 질문 | 도구를 안 쓰고 원래 알던 지식으로 답함 |

도시 이름이 들어 있다고 무조건 도구를 쓰는 게 아니라 LLM이 질문을 보고 판단한다. 시스템 프롬프트에 날씨 외 질문은 막지 않았기 때문에 다른 질문에도 답한 것이다.

### 주문 조회 도구와 권한 체크

원래는 로그인한 사용자를 `SecurityContext`에서 읽어야 하지만, 실습에서는 properties에 `user-1024`를 현재 사용자로 박아뒀다.

가짜 주문 데이터는 이렇다.

- `user-1024`: 키보드, USB 허브
- `user-2048`: 노트북 거치대

도구는 두 개다. 내 주문 목록 조회, 그리고 주문 번호로 배송 상태 조회. 둘 다 현재 사용자의 주문 안에서만 찾는다.

<details>
<summary>주문 도구</summary>

```java
@Component
public class OrderTools {

    private static final Logger log = LoggerFactory.getLogger(OrderTools.class);

    private static final String MSG_NO_ORDERS = "주문 내역이 없습니다.";
    private static final String MSG_NO_ORDER_ID = "주문번호가 비어 있습니다. 예: ORD-5501";
    private static final String MSG_NOT_MINE = "주문번호 '%s'는 본인의 주문에서 찾을 수 없습니다.";

    private final String currentUser;

    private static final Map<String, List<Order>> ORDER_DB = Map.of(
            "user-1024", List.of(
                    new Order("ORD-5501", "블루투스 키보드", "배송완료", "정*은"),
                    new Order("ORD-5588", "USB-C 허브", "배송중", "정*은")),
            "user-2048", List.of(
                    new Order("ORD-7701", "노트북 거치대", "결제완료", "손*지"))
    );

    public OrderTools(@Value("${demo.current-user}") String currentUser) {
        this.currentUser = currentUser;
    }

    @Tool(description = "현재 로그인한 사용자 본인의 최근 주문 내역과 배송 상태를 조회한다.")
    public String getMyOrders() {
        log.info("[Tool 호출] getMyOrders() - 인증 주체={}", currentUser);

        List<Order> orders = ORDER_DB.getOrDefault(currentUser, List.of());
        if (orders.isEmpty()) {
            return MSG_NO_ORDERS;
        }
        return orders.stream()
                .map(o -> "- [%s] %s : %s".formatted(o.id(), o.product(), o.status()))
                .collect(Collectors.joining("\n"));
    }

    @Tool(description = "주문번호로 특정 주문 1건의 배송 상태를 조회한다. 본인 주문만 조회할 수 있다.")
    public String getOrderStatus(
            @ToolParam(description = "조회할 주문번호. 예: ORD-5501") String orderId) {
        log.info("[Tool 호출] getOrderStatus(orderId={}) - 인증 주체={}", orderId, currentUser);

        if (orderId == null || orderId.isBlank()) {
            return MSG_NO_ORDER_ID;
        }

        return ORDER_DB.getOrDefault(currentUser, List.of()).stream()
                .filter(o -> o.id().equalsIgnoreCase(orderId.trim()))
                .findFirst()
                .map(o -> "%s (%s): %s".formatted(o.id(), o.product(), o.status()))
                .orElse(MSG_NOT_MINE.formatted(orderId));
    }
    private record Order(String id, String product, String status, String maskedReceiver) {}
}
```

</details>

실습해보니 내 주문 번호는 배송 상태가 잘 나왔고, 다른 사람 주문 번호는 찾을 수 없다고 나왔다.

또 세탁기 주문이 있냐고 물으니 키보드랑 USB 허브 정보를 다 알려줬다. 질문한 것만 답하고 그 외 내용은 답하지 말라고 시스템 프롬프트를 고쳤더니 세탁기는 포함되지 않는다는 식으로 답이 바뀌었다. 이런 건 프롬프트를 좀 더 강하게 써서 막아야 한다.

### 도구를 만들 때 주의할 점

- 다른 사용자 데이터를 못 보게 도구 안에서 `SecurityContext`의 인증 정보를 검증한다.
- 주문 취소 같은 쓰기 작업은 LLM 마음대로 실행하지 않게 사람이 확인한 뒤 실행한다.
- 프롬프트 인젝션에 대비한다.
- 도구마다 입력값을 검증한다.
- 호출이 반복되면 토큰 비용이 늘어나니 최대 호출 횟수나 타임아웃을 건다.
- 불필요한 호출이 있는지 분석할 수 있게 로그를 남긴다.
- 읽기 도구는 관대하게, 쓰기 도구는 보수적으로 만든다.
- 삭제나 `DROP`처럼 되돌릴 수 없는 작업은 단독 실행 권한을 주면 안 된다.

---

## 7. 멀티모달

채팅 모델과 임베딩 모델이 다른 것처럼 이미지와 음성도 모델이 따로 있다.

| 기능 | 하는 일 | 모델 |
|---|---|---|
| 이미지 생성 | 글로 그림 만들기 | GPT 이미지 모델, 품질은 medium |
| 비전 | 이미지를 보고 설명하거나 글자 뽑기 | 채팅 모델 `gpt-4o-mini` 그대로 |
| TTS | 텍스트를 음성으로 | `gpt-4o-mini-tts` |
| STT | 음성을 텍스트로 | `whisper-1` |

음성은 헷갈리기 쉬운데 TTS가 텍스트에서 음성, STT가 음성에서 텍스트다. STT는 회의 녹음을 받아 적거나 요약할 때, TTS는 내비게이션 안내나 AI 튜터, 상담원 같은 데 쓴다.

프로젝트 루트에 `samples` 폴더를 만들어서 영수증 이미지와 mp3를 넣었고, 생성한 이미지는 `uploads` 폴더에 저장된다. 패키지는 config, controller, service로 나눴고 서비스는 이미지 생성, 비전, 오디오 세 개다.

<details>
<summary>서비스 핵심 코드</summary>

```java
// 이미지 생성
ImageResponse res = imageModel.call(new ImagePrompt(prompt,
                OpenAiImageOptions.builder()
                        .model(modelName)      // 설정 파일의 모델 (직접 넣지 않으면 기본값이 덮어씀)
                        .quality(quality)      // low | medium | high — 품질이 높을수록 비용 ↑
                        .size(IMAGE_SIZE)      // 1024x1024
                        .build()));
```

</details>

GET 요청인 이미지 생성과 TTS는 브라우저에서 해도 되고, 파일을 올리는 요청은 터미널에서 `curl`로 했다. mp3를 받을 때는 브라우저 설정에서 "다운로드 전에 저장 위치 확인"을 켜두면 `samples` 폴더에 바로 저장할 수 있어서 편하다.

### 실습 결과

- 이미지 생성: 노을 지는 바닷가 수채화 같은 요청으로 그림이 만들어졌다.
- 이미지 설명: 등대, 바위, 바다에 비친 오렌지색과 분홍색 하늘까지 잘 설명했다.
- TTS와 STT: mp3를 만들고 다시 텍스트로 바꾸는 것까지 됐다.
- 영수증 인식: X에 가까웠다. 날짜, 가게 이름, 총액은 대체로 맞았는데 품목은 없는 걸 지어냈다.

---

#LGCNS #LGCNS7기 #LGCNS7기TIL #내일배움카드 #K-DT

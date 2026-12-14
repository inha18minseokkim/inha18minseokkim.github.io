---
title: 데이터는 있는데 응답이 비어있음 — ContentCachingResponseWrapper와 비동기 디스패치
date: 2026-12-14
tags:
  - Spring
  - SpringBoot
  - Servlet
category:
  - 실무경험
---

API 하나가 `200 OK`인데 응답 바디가 비어서 내려왔다. 디버깅 걸어보면 서비스 로직 끝난 시점에 객체에 데이터 멀쩡히 다 들어있음. 다른 API는 다 잘 되는데 얘만 그랬다..

구글 AI 모드랑 같이 하나씩 좁혀가면서 찾은 과정 정리함.

---

## 증상

- HTTP 상태는 `200 OK`
- 응답 헤더 `Content-Length: 0`
- 다른 API는 전부 정상, 이 API 하나만 빈 응답
- 서버 안에서는 반환 객체에 데이터가 정상적으로 들어있음

처음엔 Jackson이 필드를 못 읽어서 `{}`로 나가는 흔한 케이스인 줄 알았음. getter 없거나 `@JsonIgnore` 붙어있거나 하는 거. 근데 `{}`면 `Content-Length: 2`가 찍혀야 한다. **0이면 직렬화 문제가 아니라 바디 자체를 안 쓴 거**라 범위가 확 줄었다.

## 추적 과정

### 1. 필터에서 이미 0

프로젝트에 커스텀 `OncePerRequestFilter`가 두 개 있음.

| 필터 | 하는 일 |
|---|---|
| `ContextFilter` | 요청 헤더에서 값 꺼내서 컨텍스트에 넣음 |
| `AccessLogFilter` | 요청/응답 바디를 콘솔에 찍음. `ContentCachingRequestWrapper`, `ContentCachingResponseWrapper`로 감쌈 |

`AccessLogFilter` 후처리 시점에 `responseWrapper`의 content size를 보니 이미 0이었다. 필터 밖이 아니라 필터 안쪽(컨트롤러 → 직렬화) 어딘가에서 문제라는 거.

### 2. writeInternal은 걸리는데..

`AbstractJackson2HttpMessageConverter.writeInternal()`에 브레이크포인트 걸어보니 잘 걸림. 컨버터까지는 오고 있다는 거고, 컨트롤러가 `null`을 리턴하거나 `ResponseBodyAdvice`가 바디를 날리는 경우는 아니다.

근데 진입 시점에 `outputMessage` 사이즈가 0이라 "여기서 이미 비어있네?" 싶었는데 ~~당연함~~ 아직 쓰기 전이라 0인 게 정상이다. 봐야 하는 건 `generator.flush()` 직후.

`mappingJacksonValue.getFilters()`가 `null`인 것도 의심했는데 이건 `@JsonFilter` 동적으로 쓸 때만 값이 들어가는 거라 평소엔 원래 null이라고 한다.

### 3. flush 직후엔 데이터가 있음

`generator.flush()` 하고 `outputMessage`를 몇 번 타고 들어가니까 원하던 응답 JSON이 들어있었다.

```
outputMessage
 └ servletResponse
    └ response (StandardServletAsyncWebRequest)
       └ response (ContentCachingResponseWrapper)
          └ content (FastByteArrayOutputStream)   ← 여기 JSON 있음
```

직렬화는 100% 성공했고 `ContentCachingResponseWrapper` 버퍼에도 잘 들어갔다. 근데 클라이언트엔 0바이트. 그리고 중간에 **`StandardServletAsyncWebRequest`** 가 끼어있음 ㄷ 이 API는 서블릿 비동기로 처리되고 있었던 것.

### 4. 원본 request/response를 넘기니 됨

`AccessLogFilter`에서 `filterChain.doFilter(requestWrapper, responseWrapper)` 대신 `filterChain.doFilter(request, response)`로 원본을 넘기니까 응답이 정상으로 나왔다. 래퍼가 범인 확정.

## 원인

`ContentCachingResponseWrapper`는 응답을 바로 내보내지 않고 메모리 버퍼에 쌓아둔다. 서블릿 응답 스트림은 한 번 쓰면 다시 못 읽어서, 필터에서 응답 바디 로그를 찍으려면 이렇게 가로채둬야 하는 거. 대신 마지막에 `copyBodyToResponse()`를 불러서 버퍼 내용을 진짜 응답 스트림으로 옮겨줘야 하고, `Content-Length`도 이때 계산된다고 한다. **이걸 안 부르면 클라이언트는 `Content-Length: 0`을 받음.**

동기 API는 아무 문제 없다. 스레드 하나가 필터 진입 → 컨트롤러 → `writeInternal`(버퍼에 씀) → 필터 복귀 → `copyBodyToResponse()`까지 순서대로 다 해서.

비동기 API는 필터를 두 번 지나간다.

```
1차 REQUEST 디스패치
  AccessLogFilter: 래퍼로 감싸고 doFilter
    컨트롤러: 비동기로 넘기고 바로 리턴 (아직 데이터 없음)
  AccessLogFilter finally: 버퍼 0바이트 → copyBodyToResponse() → 빈 걸 복사하고 끝

(백그라운드 작업 끝남)

2차 ASYNC 디스패치
  AccessLogFilter: 실행 안 됨 (shouldNotFilterAsyncDispatch() 기본값 true)
    writeInternal: 래퍼 버퍼(FastByteArrayOutputStream)에 JSON 씀
  → 버퍼에 쌓인 걸 옮겨줄 사람이 없음 → Content-Length: 0
```

`OncePerRequestFilter`는 기본적으로 `ASYNC` 디스패치에서는 안 돈다고 한다(`shouldNotFilterAsyncDispatch() == true`). 그래서 데이터는 2차에 버퍼에 들어가는데 `copyBodyToResponse()`는 1차에 이미 빈 채로 불리고 끝나버린 것..

## 삽질한 것

### shouldNotFilterAsyncDispatch를 false로

ASYNC 디스패치에서도 필터가 돌면 되지 않나? 싶어서 `false`로 바꿨는데 **오류가 났다.** 이걸 다시 없애면 원래대로 빈 응답.

`false`로 열면 ASYNC 디스패치에서 필터가 처음부터 다시 돈다. 그러면 래퍼를 또 새로 만들어 감싸고, 요청 바디도 다시 읽으려 하고, `ContextFilter`는 기본값이라 ASYNC 때 안 돌아서 컨텍스트가 비어있는 상태로 로그를 찍으려 하는 식으로 꼬인다. 열 거면 디스패치 타입 보고 분기를 따로 쳐줘야 한다.

```java
@Override
protected boolean shouldNotFilterAsyncDispatch() {
    return false;
}

@Override
protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain filterChain)
        throws ServletException, IOException {

    // ASYNC 재진입: 새로 감싸지 말고 기존 래퍼에서 로그 찍고 복사만
    if (DispatcherType.ASYNC.equals(request.getDispatcherType())) {
        filterChain.doFilter(request, response);
        ContentCachingResponseWrapper wrapper =
                WebUtils.getNativeResponse(response, ContentCachingResponseWrapper.class);
        if (wrapper != null) {
            // 응답 로그
            wrapper.copyBodyToResponse();
        }
        return;
    }

    ContentCachingResponseWrapper responseWrapper = new ContentCachingResponseWrapper(response);
    try {
        filterChain.doFilter(request, responseWrapper);
    } finally {
        // 비동기 진행 중이면 아직 비어있으니 복사하지 않고 ASYNC 디스패치에 맡김
        if (!isAsyncStarted(request)) {
            // 응답 로그
            responseWrapper.copyBodyToResponse();
        }
    }
}
```

핵심은 두 개다.

- **`isAsyncStarted(request)`가 true면 `copyBodyToResponse()`를 부르지 않는다.** 1차에서 불러봤자 빈 걸 복사함
- **ASYNC 재진입 때는 `WebUtils.getNativeResponse()`로 기존 래퍼를 꺼내 쓴다.** 새로 감싸면 데이터가 안쪽 래퍼에만 쌓이고 바깥으로 안 넘어온다

### 그냥 비동기면 안 감싸기

응답 바디 로그를 꼭 남겨야 하는 게 아니면 이게 제일 단순하다. 비동기 대상이면 원본 그대로 통과시키고, 동기 API만 기존대로 감싼다.

```java
@Override
protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain filterChain)
        throws ServletException, IOException {

    if (isAsyncApi(request)) {
        filterChain.doFilter(request, response); // URI, 상태코드 정도만 로그
        return;
    }

    ContentCachingRequestWrapper requestWrapper = new ContentCachingRequestWrapper(request);
    ContentCachingResponseWrapper responseWrapper = new ContentCachingResponseWrapper(response);
    try {
        filterChain.doFilter(requestWrapper, responseWrapper);
    } finally {
        logRequestAndResponse(requestWrapper, responseWrapper);
        responseWrapper.copyBodyToResponse();
    }
}
```

`ContextFilter`는 응답을 안 건드리니까 래퍼를 쓸 이유가 없다. 대신 비동기로 넘어가면 다른 스레드에서 컨텍스트가 비어있을 수 있어서, `finally`에서 컨텍스트 지우는 타이밍이나 스레드 넘길 때 전파(`TaskDecorator` 같은 거)는 따로 봐야 한다.

## 근데 왜 하나만..

컨트롤러 코드를 다른 API랑 아무리 비교해 봐도 패턴이 다르지 않았음.

결론부터 말하면 원인은 동료 개발자가 이걸 제대로 테스트를 안 한 거였다 ~~그렇다고 한다~~ 김치찌개 얻어먹었으니 그냥 잊는 걸로 마무리함..

그래도 찾아보다 정리한 거라 남겨둠. Spring MVC가 요청을 비동기로 돌리는 경우로 찾아본 후보는 이 정도다.

| 후보 | 내용 |
|---|---|
| 반환 타입 | `Mono`, `Flux`, `CompletableFuture`, `Callable`, `DeferredResult`. `WebClient` 결과를 `.block()` 없이 그대로 리턴해도 해당 |
| Kotlin `suspend` | MVC에서 `suspend fun` 컨트롤러는 내부적으로 비동기 요청으로 돌린다고 함 |
| 스트리밍 응답 | `StreamingResponseBody`, `ResponseBodyEmitter`, `SseEmitter` |
| 숨은 트리거 | 이 URL에만 걸리는 필터, 인터셉터, AOP에서 `request.startAsync()` 호출. `@Async` 프록시 |
| 반환 타입이 `ResponseEntity<?>`, `Object` | 컴파일 타입이 아니라 런타임 실제 객체 보고 핸들러를 고를 수 있음 |

제일 확실한 건 톰캣 `Request.startAsync()`에 브레이크포인트 걸고 그 API 한 번 호출해서 콜스택을 보는 거라고 한다. 누가 이 요청을 비동기로 바꿨는지 바로 찍힌다고..

## 정리

| 단계 | 확인한 것 | 의미 |
|---|---|---|
| 응답 헤더 | `200`, `Content-Length: 0` | `{}`(2바이트) 직렬화 문제 아님. 바디를 안 쓴 것 |
| AccessLogFilter 후처리 | 래퍼 content size 0 | 필터 안쪽에서 아직 안 쓰였음 |
| `writeInternal` | 브레이크포인트 걸림 | 컨버터까지는 옴 |
| `generator.flush()` 직후 | 래퍼 버퍼에 JSON 있음, 중간에 `StandardServletAsyncWebRequest` | 직렬화 성공, 이 API만 비동기 |
| 원본 request/response 전달 | 정상 응답 | 래퍼 + 비동기 디스패치 조합이 원인 |

로깅 필터에서 `ContentCachingResponseWrapper` 쓸 거면 비동기 요청을 꼭 같이 생각해야 한다. 동기 API만 있을 땐 아무 문제 없다가 비동기 하나 끼는 순간 조용히 빈 응답이 나감. 에러 로그도 없어서 더 찾기 힘들었다;

왜 얘만 비동기였는지는 김치찌개로 퉁쳤으니 더 안 파기로 함. 다음에 또 빈 응답 보면 `startAsync()` 콜스택부터 찍어보는 걸로..

---
title: 거래 로그 유실 — 어플리케이션 문제일까 Alloy·Loki 문제일까
date: 2026-12-21
tags:
  - Logback
  - Loki
  - Spring
  - SCG
  - WebFlux
  - 실무경험
category:
  - 실무경험
---

게이트웨이가 요청/응답을 지나갈 때마다 거래 내용을 DB(R2DBC)에 넣고, 똑같은 내용을 `log.info`로도 찍고 있다. 데이터 엔지니어랑 이야기하다가 DB에는 있는데 Loki에는 없는 건이 있다는 걸 발견함. 앱 쪽 appender를 두 번 갈아엎고 나서야 진짜 원인을 찾은 삽질 기록.

시작할 때부터 깔고 간 전제가 하나 있다. DB IO랑 콘솔(파일) IO를 비교하면 당연히 DB IO가 훨씬 무겁다. 그런데 더 무거운 DB에는 찍혀있고 가벼운 콘솔 쪽 로그가 Loki에 없다는 거면, **일단 어플리케이션 문제가 아닐 확률이 90% 이상**이라고 보고 트러블슈팅을 시작했다. 그래도 앱 쪽에서 할 수 있는 건 먼저 다 해보기로 함.

---

## 1. 처음엔 AsyncAppender 기본값을 의심함

로그는 로거 이름으로 갈라서 찍는다. `LogService` 로거는 거래 로그(`TRANSACTION_LOG`) appender로, `common.filter` 패키지 로거는 접근 로그(`ACCESS_LOG`) appender로 보내고, 둘 다 `AsyncAppender`로 감싸서 콘솔에 찍고 있었다. 옵션은 하나도 안 줬음.

```xml
<appender name="ASYNC_TRANSACTION" class="ch.qos.logback.classic.AsyncAppender">
    <appender-ref ref="TRANSACTION_LOG" />
</appender>

<logger name="com.example.app.stock.gateway.service.LogService" level="INFO" additivity="false">
    <appender-ref ref="ASYNC_TRANSACTION" />
</logger>
```

기본값은 큐 크기 256이고, 큐 여유가 20% 밑으로 줄면 INFO 이하를 **조용히 버린다고 한다**([logback 문서](https://logback.qos.ch/manual/appenders.html#AsyncAppender)). 에러도 경고도 안 남는다. 로그는 INFO라서 정확히 버려지는 대상인데, DB 저장은 로거랑 상관없이 되니까 "DB엔 있는데 로그만 없음"이 딱 이 모양이다.

근데 솔직히 좀 의심스러웠다. 이 파드가 CPU request 0.1코어인데 실제 사용률은 0.02코어 정도, 메모리도 20% 미만으로 쓰고 있었다. 이 정도로 한가한데 AsyncAppender 큐가 꽉 찰 수가 있나? 싶었음.

그래도 데브옵스 쪽은 바쁘니까 ~~물어봐도 한참 걸릴 것 같아서~~ 내가 할 수 있는 선에서 최대한 해보자는 생각으로 앱 쪽부터 손댔다. 큐를 키우고 버리는 기준을 껐다.

```xml
<!-- 기본값이면 큐 여유가 20% 아래로 줄 때 INFO를 조용히 버리므로 discardingThreshold를 0으로 둔다. -->
<appender name="ASYNC_ACCESS" class="ch.qos.logback.classic.AsyncAppender">
    <queueSize>2048</queueSize>
    <discardingThreshold>0</discardingThreshold>
    <appender-ref ref="ACCESS_LOG" />
</appender>
```

배포하고 보니 유실량이 확 줄긴 했다. ~~큐 키웠으니 끝났겠지~~ 싶었는데 완전히 없어지진 않았음.

## 2. 큐가 있으면 종료할 때 날아감

큐를 키워도 유실이 남는 경우를 찾아봤다. `AsyncAppender`는 종료할 때 큐를 비우는 시간이 `maxFlushTime`으로 제한되고, 기본값이 **1000ms**다(사용하는 logback 1.5.6 jar에서 직접 확인). 그 안에 못 쓴 건 버린다.

한 건 쓰는 시간을 억지로 늘려서 재현해봤다. 큐 2048, `discardingThreshold` 0, 2000건 쌓고 바로 종료한 결과다(로컬 윈도우 PC).

| 한 건 쓰는 시간 | maxFlushTime | 실제로 쓴 건수 | 유실 | 종료에 걸린 시간 |
|---|---|---|---|---|
| 0.1ms | 기본(1초) | 2000 | 0 | 0.2초 |
| 1ms | 기본(1초) | 약 1010 | **약 990** | 1초 |
| 2ms | 기본(1초) | 507 | **1493** | 1초 |
| 1ms | 0 (끝까지 대기) | 2000 | 0 | 2초 |
| 2ms | 0 (끝까지 대기) | 2000 | 0 | 4초 |

평소에 큐가 찰 일이 없어도 배포·스케일인으로 파드가 내려갈 때는 남아있던 게 날아갈 수 있다는 거라, 한가한 파드라도 이건 막아둘 만하다고 봤다.

이때 logback이 `Max queue flush timeout (1000 ms) exceeded. Approximately N queued events were possibly discarded.` 하고 경고를 내는데, 앱 로그가 아니라 logback 내부 상태 메시지라서 평소엔 안 보인다. 그리고 큐를 키운 만큼 종료 시점에 남아있는 양도 같이 커진다. 큐 키운게 오히려 종료 때는 손해일 수 있다는 것;

## 3. 그냥 ConsoleAppender 쓰면?

큐가 문제면 큐를 없애면 된다. 거래 로그만 `AsyncAppender`를 빼고 콘솔 appender에 바로 연결했다. 큐가 없으니 드롭도, 종료 때 유실도 애초에 없다. 접근 로그는 위의 `ASYNC_ACCESS` 그대로 둠.

```xml
<!-- DB 적재 건수와 맞아야 해서 AsyncAppender를 거치지 않는다. 큐에 남은 로그는 종료할 때 유실된다. -->
<logger name="com.example.app.stock.gateway.service.LogService" level="INFO" additivity="false">
    <appender-ref ref="TRANSACTION_LOG" />
</logger>
```

대신 호출한 스레드가 직접 stdout에 쓰니까 느려질 수밖에 없다. 얼마나인지 로컬에서 벤치를 돌렸다. 스레드 4개, 초당 800건, 8초, 8코어 윈도우 PC다.

| stdout | 줄 크기 | 방식 | p50 | p99 |
|---|---|---|---|---|
| 파일 | 1KB | 동기 | 0.22ms | 1.8ms |
| 파일 | 1KB | 비동기 | 0.017ms | 0.27ms |
| 파이프(빠름) | 16KB | 동기 | 0.38ms | 1.0ms |
| 파이프(빠름) | 16KB | 비동기 | 0.024ms | 0.32ms |
| 파이프(8MB/s로 제한) | 16KB | 동기 | 0.87ms | **18.7ms** |
| 파이프(8MB/s로 제한) | 16KB | 비동기 | 0.030ms | 0.33ms |

- 평소엔 동기가 호출당 0.15~0.4ms 정도. 요청 하나에 로그 두 줄이니까 요청당 0.3~0.8ms 더 붙는 셈이라 체감은 거의 없을 듯.
- stdout이 못 따라갈 때가 문제. 8MB/s로 제한한 파이프에 16KB 줄을 초당 800건(12.8MB/s) 쓰니까 동기는 같은 작업이 8초 → 12.2초로 늘었다. 요청 처리 스레드가 그대로 막힌 거. 비동기는 호출 지연은 그대로인데 큐 비우는 데 4.3초가 더 걸렸다.

평소 비용이 요청당 1ms도 안 되고, 위에 쓴 것처럼 애초에 CPU 사용률이 0.02코어 수준이라 운영에 반영해도 문제없을 거라고 판단했다. 그래서 일단 빠르게 반영함.

그리고 혹시 몰라서 동기로 바꾸면서 로그에 찍는 body를 **앞 500자만** 자르기로 했다. 줄이 짧아지면 동기 쓰기 비용도 같이 줄고, DB에는 전체가 그대로 들어간다.

```java
private static final String PAYLOAD_LOG_PROPERTY = "payload";
private static final int PAYLOAD_LOG_MAX_LENGTH = 500;

public Mono<TxLog> saveTransactionLog(JsonNode body, ServerWebExchange exchange) {
    TxLog transactionLogEntry = /* 헤더·데이터에서 거래 로그 엔티티를 만든다 */;
    String prefix = tracePrefix(traceInfo(exchange));
    log.info("{}{}", prefix, toLogJson(transactionLogEntry));
    return repository.save(transactionLogEntry);
}

// 로그에서만 자른다. DB에는 전체가 저장된다.
private ObjectNode toLogJson(TxLog transactionLogEntry) {
    ObjectNode logJson = objectMapper.convertValue(transactionLogEntry, ObjectNode.class);
    String payload = logJson.path(PAYLOAD_LOG_PROPERTY).asText();
    if (payload.length() > PAYLOAD_LOG_MAX_LENGTH) {
        logJson.put(PAYLOAD_LOG_PROPERTY, payload.substring(0, PAYLOAD_LOG_MAX_LENGTH));
    }
    return logJson;
}
```

로그를 먼저 찍고 DB에 넣는 순서다. 그래서 DB에 있는 건은 그 전에 `log.info`도 반드시 지나갔다.

주의할 점이 하나 있다. 잘린 값이 JSON 문자열이면 로그 한 줄 전체는 정상인데 그 안에 담긴 JSON은 중간에서 끊긴다. 이걸 다시 파싱하는 쪽이 있으면 깨짐.

## 4. 그래도 없다 — 접근 로그는 있는데 거래 로그가 없음

배포하고 나서도 유실이 보였는데, 이번엔 이상한 게 눈에 들어왔다. 로그가 두 종류다.

| 로그 | 찍는 곳 | logType |
|---|---|---|
| 접근 로그 | `common.filter` 패키지의 `LoggingWebFilter` (요청이 끝날 때 `doFinally`에서 한 줄) | `ACCESS_LOG` |
| 거래 로그 | 다른 패키지의 `LogService` (요청 때 한 줄, 응답 때 한 줄) | `TRANSACTION_LOG` |

logType은 메시지 내용이 아니라 로거 이름으로 정해진다. logback에서 로거마다 appender를 따로 물리고, appender 패턴에 `logType=ACCESS_LOG`/`logType=TRANSACTION_LOG`를 박아두는 식.

같은 요청인데 **접근 로그에는 찍혀있고 거래 로그에는 없는** 건이 있었다. 거래 로그는 라우트 설정에서 요청 body를 바꿀 때 한 번, 응답 body를 바꿀 때 한 번 찍는다.

```java
.route(STOCK_MEDIATION_ROUTE_ID, r -> r
        .path(STOCK_SERVICE_ROUTE_PATH)
        .filters(f -> f
                .cacheRequestBody(JsonNode.class)
                .filter(uriRewriteFilter)
                .modifyRequestBody(JsonNode.class, JsonNode.class, MediaType.APPLICATION_JSON_VALUE,
                        (exchange, body) -> getModifiedRequestBody(exchange, logService))           // 요청 거래 로그 + DB
                .modifyResponseBody(JsonNode.class, JsonNode.class, MediaType.APPLICATION_JSON_VALUE,
                        (exchange, body) -> getModifiedResponseBody(exchange, body, logService)))   // 응답 거래 로그 + DB
        .uri(STOCK_MEDIATION_ROUTE_URI))
```

요청 하나가 지나가는 순서는 이렇다.

```
요청 → LoggingWebFilter → 라우트 필터(cacheRequestBody → URI 변환)
     → modifyRequestBody: LogService(요청 거래 로그 + DB)
     → stock-mediation 호출
     → modifyResponseBody: LogService(응답 거래 로그 + DB)
     → LoggingWebFilter doFinally(접근 로그) → 응답
```

이게 중간에 분기 없이 선형으로 다 지나갔고 응답도 정상으로 나갔다. 그러면 `LogService`에서 찍은 것도 당연히 있어야 하는데, 왜 `WebFilter`에서 찍은 건 있고 `LogService`에서 찍은 건 없지? 이 의문이었음.

앱 입장에서 보면 둘 다 같은 요청 스레드 흐름에서 찍히고, 거래 로그는 이미 동기 콘솔로 바꿔놔서 앱에서 버릴 구멍도 없다. 그러니 앱이 안 찍은 게 아니라 **찍힌 다음 어딘가에서 빠진 것** 같다는 쪽으로 의심이 확 기울었다.

## 5. 특정 시간대에 몰려있음 — Loki

어디서 빠지는지 보려고 정보계 쪽이랑 같이 건 단위로 맞춰봤다.

- Loki 쪽: 정보계가 LogQL로 조회해서 S3에 저장해 둔 걸 AWS Athena로 쿼리
- DB 쪽: DB에 적재된 거래 내역을 정보계가 ETL 솔루션으로 가져간 것

이 둘을 **guid 기준으로** 비교해서 DB에는 있는데 Loki 쪽에 없는 건을 뽑았더니, 빠진 건들이 **간헐적이 아니라 특정 시간대에 몰려있었다**. 이러면 앱 문제가 아니라 그 시간대에 반복되는 뭔가다. 로그를 Loki로 보고 있어서 Loki 쪽을 의심했다.

- Grafana에서 줄을 눈으로 세면 한 번에 보여주는 건수 제한(기본 1000줄이라고 한다)에 잘려서 트래픽 많은 시간대일수록 덜 보일 수 있음. 그래서 건수는 집계 쿼리로 세기로 함.

```
sum(count_over_time({app="stock-gateway"} |= "TRANSACTION_LOG" [1m]))
```

- 그리고 SRE가 Loki 쪽 로그를 뒤져보니 **딱 그 유실이 몰린 시간대에** 이 에러가 떠 있었다.

```
Per stream rate limit exceeded (limit: 3MB/sec) while attempting to ingest for stream app="stock-gateway"
```

스트림 하나당 수집 한도가 3MB/s(기본값이라고 한다)인데, 그걸 넘기면 Loki가 거절하고 수집기는 재시도하다가 포기하는 구조다. 파드 하나의 로그는 보통 스트림 하나로 들어간다고 한다. 접근 로그가 요청/응답 body를 통째로 한 줄에 넣고 있어서, 피크 시간대에 이 큰 줄들이 한도를 먼저 써버리는 것 같다. 같은 스트림에 있던 거래 로그도 같이 거절당하는 거고. (이 부분은 내 추측이고 아직 확인 못 함)

앱에서 아무리 안 버려도 Loki 앞에서 버려지고 있던 것 같음. 시간대에 몰린다는 단서랑도 맞아떨어진다.

## 6. 회의에서 나온 얘기

어제 SRE·데브옵스 쪽이랑 회의하면서 나온 얘기는 세 개였다.

### 파드 로그를 grep하면 있을 것 같다

지금 우리가 보고 있는 건 Loki에 들어간 로그지 파드 로그가 아니다. 파드 stdout에는 찍혀있는데 Loki까지 못 간 거라면 파드 로그를 직접 grep하면 나올 거라는 얘기. 근데 계정계 개발자들은 클라우드에 직접 접근을 못 해서 이건 그쪽에서 확인해줘야 한다.. 나오면 "앱은 찍었고 수집에서 빠졌다"가 확정된다.

### Memcached 저장할 때 warn이 뜸

Loki 쪽에 Memcached 저장 경고가 계속 뜨고 있다고 함. 근데 계속 발생 중이라 유실이랑은 관련 없을 수도 있다는 의견이었다. 찾아보니 나도 관련 없는 쪽이라고 봄.

- Loki에서 Memcached는 **캐시**다. 청크를 오브젝트 스토리지에 쓰고 나서 캐시에도 넣는 구조라([Grafana 블로그](https://grafana.com/blog/2023/08/23/how-we-scaled-grafana-cloud-logs-memcached-cluster-to-50tb-and-improved-reliability)), 캐시에 못 넣으면 다음 조회 때 캐시를 못 타는 거지 수집한 로그가 사라지는 게 아니다
- 커뮤니티에도 `failed to put to memcached ... SERVER_ERROR out of memory storing object` 같은 경고가 계속 뜨는데 동작에는 문제없고 성능 정도만 영향이 있는 것 같다는 얘기가 있다([Grafana 커뮤니티](https://community.grafana.com/t/server-error-out-of-memory-storing-object/136939)). 공식 문서에서 "유실 없음"이라고 딱 써둔 건 못 찾았다
- 무엇보다 이 경고는 **계속** 뜨는데 유실은 **특정 시간대에만** 몰려있다. 시간대가 안 맞으니 원인으로 보기 어렵다
- 다만 청크를 오브젝트 스토리지로 flush하는 것 자체가 실패하는 에러는 별개 문제라 그건 따로 봐야 한다고 함

### Alloy의 리밋을 풀면 해결될 것 같다

이건 조금 정리가 필요했다. 위에서 찾은 `Per stream rate limit exceeded`는 Alloy가 아니라 **Loki 쪽 한도**다.

- Loki `limits_config`의 `per_stream_rate_limit`(기본 3MB/s)·`per_stream_rate_limit_burst`(기본 15MB)이고, 넘기면 Loki가 429로 거절한다고 한다([Loki 문서](https://grafana.com/docs/loki/latest/operations/request-validation-rate-limits/))
- Alloy(`loki.write`)는 429를 받으면 재시도한다. 기본값이 최소 500ms ~ 최대 5분 backoff로 **10번**(`max_backoff_retries`)이고, 그래도 못 보내면 버린다. 버린 건수는 `loki_write_dropped_entries_total`, `loki_write_dropped_bytes_total` 메트릭으로 보인다([Alloy loki.write 문서](https://grafana.com/docs/alloy/latest/reference/components/loki/loki.write/))

그래서 "Alloy 리밋을 푼다"는 건 실제로는 둘 중 하나다.

| 어디서 | 뭘 바꾸나 | 효과 |
|---|---|---|
| Loki | `per_stream_rate_limit`·`burst` 올리기 | 거절 자체가 줄어든다. 문서는 5MB/20MB 넘게는 권하지 않는다고 함 |
| Loki | 라벨을 더 붙여 스트림 쪼개기 (예: 로그 타입별) | 접근 로그가 한도를 다 써도 거래 로그 스트림은 따로라 같이 안 막힘 |
| Alloy | `max_backoff_retries` 늘리기 (0이면 무한 재시도) | 버리기 전에 더 오래 버팀. 대신 밀린 게 메모리에 쌓인다 |

피크 시간대에 한도를 계속 넘으면 재시도 10번도 금방 다 써버리니까, 근본적으로는 Loki 한도를 올리거나 스트림을 쪼개야 할 것 같다. 확인은 그 시간대의 `loki_write_dropped_entries_total`이 올라가 있는지 보면 바로 될 듯.

## 정리

| 단계 | 의심한 것 | 결과 |
|---|---|---|
| 1 | AsyncAppender 기본값 (큐 256, 20%에서 버림) | 큐 2048 + threshold 0으로 확 줄었지만 남음 |
| 2 | 종료할 때 maxFlushTime 1초 | 재현됨. 큐를 키울수록 종료 때 남는 양도 큼 |
| 3 | 큐 자체를 없애기 | 동기 ConsoleAppender + body 500자로 변경 |
| 4 | 접근 로그는 있는데 거래 로그만 없음 | 같은 요청이 선형으로 다 지나갔는데 거래 로그만 빠짐 → 앱이 아니라 수집 쪽 의심 |
| 5 | guid로 맞춰보니 특정 시간대에 몰림 | 그 시간대에 Loki 스트림당 수집 한도(3MB/s) 초과 에러, 버려지고 있었음 |
| 6 | 회의 — Memcached warn, Alloy 리밋 | Memcached는 캐시라 유실과 무관해 보임. 막는 건 Loki 한도고 Alloy는 재시도 10번 뒤 버림 |

SRE가 한도를 올려주기로 했다. 올린 뒤에 같은 시간대 건수를 다시 세봐야 하고(파드 로그 grep 결과랑 `loki_write_dropped_entries_total`도 같이), 한도를 먼저 써버리던 접근 로그도 요청/응답 body를 거래 로그처럼 앞 500자만 남기게 바꿨다. 근데 마지막이 앱 문제가 아니었으면 appender는 왜 갈아엎었나 싶기도 한데.. 그래도 종료할 때 날아가는 건 진짜였으니까.

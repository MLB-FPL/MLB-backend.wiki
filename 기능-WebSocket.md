# WebSocket 메인 위키 · Fantasy11

> **주제:** WebSocket 기반 실시간 매칭/드래프트 아키텍처, 메시지 규약, 보안·운영, 구현 예제, 테스트/트러블슈팅

---

## 목차

* [개요](#개요)
* [대안 기술](#대안-기술)
* [적용 방식(Fantasy11)](#적용-방식fantasy11)
* [간략한 구현 코드](#간략한-구현-코드)
* [아키텍처 개요](#아키텍처-개요)
* [핸드셰이크 & 접속 규칙](#핸드셰이크--접속-규칙)
* [메시지 규약(JSON Contract)](#메시지-규약json-contract)
* [상태 & 수명주기](#상태--수명주기)
* [클라이언트 구현(React/JS)](#클라이언트-구현reactjs)
* [서버 구현(Spring-Boot)](#서버-구현spring-boot)
* [신뢰성·확장성·성능](#신뢰성확장성성능)
* [보안 가이드](#보안-가이드)
* [관측(Observability) & 알림](#관측observability--알림)
* [테스트 시나리오](#테스트-시나리오)
* [트러블슈팅 플로우](#트러블슈팅-플로우)
* [버전 관리 & 하위 호환](#버전-관리--하위-호환)
* [환경 변수 & 로컬 실행](#환경-변수--로컬-실행)
* [부록: 시퀀스·상태 다이어그램](#부록-시퀀스상태-다이어그램)

---

## 개요

* **역할:** WebSocket을 통해 대기방 인원/남은시간/상태를 실시간 브로드캐스트하고, `LOCKED` 전환 시 방 편성 후 `DRAFT_START`를 즉시 푸시.
* **선택 이유:** 폴링 대비 지연·트래픽 감소, SSE 대비 **쌍방향** 필요 충족, 서버발 이벤트(드래프트 시작) 즉시 전파.
* **원칙:** 재연결 안정성, 멱등 처리, 최소 페이로드(스로틀/델타), 운영 가시성(메트릭·로그).

---

## 대안 기술

| 기술                  | 장점            | 한계/부적합 사유                          |
| ------------------- | ------------- | ---------------------------------- |
| HTTP Polling        | 구현 단순, 호환성 높음 | 지연↑, 요청 과다로 서버/네트워크 오버헤드↑          |
| HTTP Long Polling   | 지연 개선         | 연결 재수립 비용, 대량 세션 시 비효율             |
| SSE(EventSource)    | 서버→클라 푸시에 최적  | **단방향**. 클라→서버 상호작용 빈번한 본 서비스에 부적합 |
| WebRTC(DataChannel) | P2P, 초저지연     | 시그널링/TURN 필요, 서버 브로드캐스트 모델과 불일치    |
| gRPC-Web(스트리밍)      | 타입 안정/바이너리 효율 | 브라우저/프록시 설정 복잡, 완전한 쌍방향 제약         |

> **결론:** **쌍방향·낮은 지연·브로드캐스트** 요구를 모두 만족하는 **WebSocket**이 최적.

---

## 적용 방식(Fantasy11)

* **엔드포인트:** `wss://<api-host>/ws/match?token=<JWT>`
* **컨벤션:** 텍스트(JSON), 공통 필드 `type` 필수. 주요 타입: `USER_ID`(S→C), `JOIN`(C→S), `STATUS`(S→C), `DRAFT_START`(S→C), `ERROR`.
* **브로드캐스트:** 라운드 전체/룸 단위 타겟 필터. `STATUS`는 **스로틀/배치(예: 250ms)**.
* **동시성:** 큐 등록/편성 경계에 `RedisLock`. 멀티 인스턴스는 **Redis Pub/Sub**로 팬아웃 동기화.
* **재연결:** 지수 백오프 + 접속 즉시 `STATUS` 재동기화. 중복 `JOIN` 멱등 처리.
* **보안:** WSS, 짧은 TTL 토큰, 스키마/길이 검증, Rate Limit, `/ws/match` 경로 화이트리스트.

---

## 간략한 구현 코드

### 클라이언트 (React / TS)

```ts
const url = `${WS_BASE}/ws/match?token=${encodeURIComponent(token)}`;
let backoff = 500;

function connect() {
  const ws = new WebSocket(url);

  ws.onopen = () => { backoff = 500; /* 서버가 USER_ID 먼저 송신 */ };

  ws.onmessage = (e) => {
    const m = JSON.parse(e.data);
    switch (m.type) {
      case 'USER_ID': setUserId(m.userId); break;
      case 'STATUS': setStatus(m); break;
      case 'DRAFT_START': navigate(`/draft/${m.roomId}`); break;
      case 'ERROR': toast.error(m.code || 'WS_ERROR'); break;
    }
  };

  ws.onclose = () => {
    setTimeout(connect, backoff);
    backoff = Math.min(backoff * 2, 30000);
  };
}

connect();
```

### 서버 (Spring Boot)

```java
@Configuration
@EnableWebSocket
class WsConfig implements WebSocketConfigurer {
  private final MatchHandler handler;
  private final AuthInterceptor auth;

  @Override public void registerWebSocketHandlers(WebSocketHandlerRegistry r) {
    r.addHandler(handler, "/ws/match")
     .addInterceptors(auth)
     .setAllowedOrigins("https://<front-host>");
  }
}
```

```java
@Component
@RequiredArgsConstructor
class MatchHandler extends TextWebSocketHandler {
  private final SessionRegistry sessions;
  private final MatchService matchService;

  @Override public void afterConnectionEstablished(WebSocketSession s) throws Exception {
    String uid = UUID.randomUUID().toString();
    sessions.bind(s, uid);
    s.sendMessage(new TextMessage("{\"type\":\"USER_ID\",\"userId\":\""+uid+"\"}"));
  }

  @Override protected void handleTextMessage(WebSocketSession s, TextMessage m) throws Exception {
    var json = new org.json.JSONObject(m.getPayload());
    String type = json.optString("type");
    if ("JOIN".equals(type)) matchService.enqueue(sessions.userIdOf(s));
  }
}
```

```java
@Component
class AuthInterceptor implements HandshakeInterceptor {
  @Override
  public boolean beforeHandshake(ServerHttpRequest req, ServerHttpResponse res,
                                 WebSocketHandler h, Map<String,Object> attrs) {
    String token = UriComponentsBuilder.fromUri(req.getURI())
      .build().getQueryParams().getFirst("token");
    // TODO: JWT 서명/만료/권한 검증. 실패 시 false 반환.
    return token != null;
  }
  @Override public void afterHandshake(ServerHttpRequest r, ServerHttpResponse s,
                                       WebSocketHandler h, Exception ex) {}
}
```

---

## 아키텍처 개요

* **프런트:** React, 브라우저 WebSocket API, 상태/라우팅 반영
* **백엔드:** `/ws/match` 엔드포인트, `MatchHandler`(I/O), `MatchBroadcaster`(팬아웃), `SessionRegistry`(세션↔유저), `RedisLock`(락)
* **데이터:** Redis(락/캐시/PubSub), PostgreSQL(참가자/배정 영속화)
* **배포:** (멀티 인스턴스 시) 로드밸런서 + Sticky Session 또는 Redis Pub/Sub

---

## 핸드셰이크 & 접속 규칙

* **URL:** `wss://<api-host>/ws/match?token=<JWT>`
* **Upgrade:** HTTP → WebSocket (토큰·Origin 검증 후 수락)
* **초기 메시지:** 서버가 `USER_ID` 먼저 송신 → 클라는 `JOIN`으로 큐 등록
* **Heartbeat:** TCP keepalive + (옵션) 앱 레벨 `PING/PONG`
* **종료 코드 예:** 1000 정상, 1008 정책 위반, 1012/1013 재연결 권장

---

## 메시지 규약(JSON Contract)

### 공통

* 텍스트(JSON), 모든 메시지에 `type` 필수. 필요 시 `ts`(ISO-8601), `v`(스키마 버전).

### 타입 명세

| Type          | 방향  | 용도        | 필드                                                       | 비고              |
| ------------- | --- | --------- | -------------------------------------------------------- | --------------- |
| `USER_ID`     | S→C | 연결 식별 부여  | `userId`                                                 | 서버 발급 ID만 신뢰    |
| `JOIN`        | C→S | 대기열 등록    | `userId`                                                 | 서버 저장 ID와 매칭 검증 |
| `STATUS`      | S→C | 대기방 상태    | `roundNo`, `participantCount`, `remainingTime`, `status` | 주기/이벤트 기반       |
| `DRAFT_START` | S→C | 드래프트 시작   | `roomId`, `participants[]`, `draftStartAt`               | 대상자 그룹에만        |
| `ERROR`       | S→C | 에러 통지     | `code`, `message`                                        | 표준 코드 사용        |
| `CANCEL`      | S→C | 매칭 취소     | `reason`                                                 | 선택              |
| `PING/PONG`   | 양방향 | keepalive | `id`                                                     | 선택              |

#### 샘플

```json
{ "type": "USER_ID", "userId": "d1e2-...-f9" }
```

```json
{ "type": "JOIN", "userId": "d1e2-...-f9" }
```

```json
{
  "type": "STATUS",
  "roundNo": 12,
  "participantCount": 37,
  "remainingTime": "00:01:23",
  "status": "OPEN"
}
```

```json
{
  "type": "DRAFT_START",
  "roomId": "a9b8-...",
  "participants": ["u1","u2","u3","dummy-1"],
  "draftStartAt": "2025-08-20T20:50:00+09:00"
}
```

### 에러 코드(초안)

| code            | 의미        | 클라이언트 조치  |
| --------------- | --------- | --------- |
| `AUTH_REQUIRED` | 토큰 누락/만료  | 재로그인/재발급  |
| `STATE_CLOSED`  | `OPEN` 아님 | 버튼 비활성/대기 |
| `DUP_JOIN`      | 중복 JOIN   | 무시(멱등)    |
| `RATE_LIMIT`    | 메시지 과다    | 백오프/대기    |

---

## 상태 & 수명주기

* **상태:** `BEFORE_OPEN` → `OPEN` → `LOCKED` → `DRAFTING`
* **수명주기:** `onopen` → (여러 `onmessage`) → `onclose`/`onerror`
* **재연결:** 지수 백오프(0.5s→1s→2s… 최대 30s) + 재접속 즉시 `STATUS` 재동기화

---

## 클라이언트 구현(React/JS)

* `STATUS` 렌더 **스로틀(예: 250ms)** 로 리렌더 폭주 방지
* 재연결 시 **중복 JOIN 방지**(클라이언트 플래그 + 서버 멱등)

```js
function handleMessage(m) {
  switch (m.type) {
    case 'USER_ID': setUserId(m.userId); break;
    case 'STATUS': setStatus((p)=>throttleMerge(p, m)); break;
    case 'DRAFT_START': navigate(`/draft/${m.roomId}`); break;
  }
}
```

---

## 서버 구현(Spring-Boot)

* `MatchHandler`: I/O 및 타입 라우팅
* `SessionRegistry`: 세션↔유저 매핑, 중복 접속 정책
* `MatchBroadcaster`: 전체/룸 대상자 필터 후 팬아웃
* `RedisLock`: 큐 등록/편성 경계 보호

---

## 신뢰성·확장성·성능

* **신뢰성:** 재연결, `lastSeenId`(옵션)로 중복 수신 제거, 표준 `ERROR` 응답
* **확장성:** 멀티 인스턴스에서 Sticky Session 또는 **Redis Pub/Sub**로 세션/브로드캐스트 동기화
* **성능:** STATUS 배치/스로틀, 델타 업데이트, `permessage-deflate`(양단 지원 시)

---

## 보안 가이드

* **WSS 필수**, 최신 TLS
* **토큰:** 짧은 TTL/회수 가능. 핸드셰이크 인터셉터에서 검증
* **Origin/경로 화이트리스트**: `/ws/match` 한정
* **메시지 검증:** 스키마/길이 제한, 필드 화이트리스트
* **Rate Limit:** 연결 수, 메시지 rps, 미처리 큐 길이 제한

---

## 관측(Observability) & 알림

* **로그:** 연결/해제, JOIN, 상태 전이, 락 획득/해제, 드래프트 시작
* **메트릭(예시):**

  * `ws.connections_active`
  * `ws.msg_in_rps`, `ws.msg_out_rps`
  * `ws.broadcast_latency_ms`
  * `ws.reconnect_rate`, `ws.ping_timeouts`
  * `match.queue_length`, `match.lock_contention_rate`
* **알림:** 핸드셰이크 실패 급증, 락 타임아웃, 브로드캐스트 지연 임계 초과

---

## 테스트 시나리오

* 정상: `OPEN`에서 다수 `JOIN` → `LOCKED` → `DRAFT_START`
* 경계: 인원 1\~3 더미 채우기, 5명 이상 다중 룸, 동시 JOIN 1k
* 타이밍: 상태 경계초(±1s)에서 JOIN/LOCK 충돌 정확도
* 장애: Redis 지연/다운, DB 예외, 대량 onclose 후 재연결

---

## 트러블슈팅 플로우

| 증상          | 원인 후보            | 조치                    |
| ----------- | ---------------- | --------------------- |
| `onopen` 실패 | TLS/Origin/토큰 만료 | 인증 로그 확인, 토큰 재발급      |
| STATUS 지연   | 팬아웃 병목/과도한 빈도    | 스로틀·배치·룸 채널화          |
| 중복 JOIN     | 재연결 직후 재전송       | 서버 멱등 유지, 클라 플래그      |
| 일부 미수신      | 다중 인스턴스 동기화 누락   | Pub/Sub 설정, 대상자 목록 점검 |

---

## 버전 관리 & 하위 호환

* 모든 메시지에 `v`(정수) 부여 가능
* **원칙:** 하위 호환(필드 추가 위주). 필드 제거/의미 변경은 `v` 증가 + 다운네고시에이션

---

## 환경 변수 & 로컬 실행

```properties
# application.properties (발췌)
server.port=8080
spring.data.redis.host=localhost
spring.data.redis.port=6379
# 외부는 wss(프록시/로드밸런서 TLS 종료), 백엔드 내부는 ws
```

```bash
# 로컬 예시
docker compose up -d redis
./gradlew bootRun

# 프런트
npm run dev
```

---

## 부록: 시퀀스·상태 다이어그램

```mermaid
sequenceDiagram
  participant C as Client(Waiting)
  participant WS as MatchHandler
  participant S as MatchService
  participant R as RedisLock/Cache

  C->>WS: WebSocket connect (Upgrade)
  WS-->>C: USER_ID
  C->>WS: JOIN(userId)
  WS->>R: acquire lock & enqueue
  R-->>WS: ok
  WS-->>C: STATUS(...)
  Note over WS,S: state == LOCKED
  WS->>S: trigger grouping
  S->>R: lock & group(<=4), fill dummy
  S-->>WS: groups(roomIds)
  WS-->>C: DRAFT_START(roomId,...)
  C->>C: navigate /draft/:roomId
```

```mermaid
stateDiagram-v2
  [*] --> BEFORE_OPEN
  BEFORE_OPEN --> OPEN
  OPEN --> LOCKED
  LOCKED --> DRAFTING
  DRAFTING --> [*]
```

---

### 기대 효과 (요약)

* **지연 단축:** 폴링 대비 평균 지연 및 왕복 감소 → 대기방 체감 실시간성↑
* **트래픽 절감:** STATUS를 이벤트/스로틀 기반으로 송신 → 불필요 요청 제거
* **정합성 향상:** `DRAFT_START` 동시 푸시로 시작 타이밍 일치
* **운영 용이:** 표준 로그/메트릭으로 용량 계획·이상 징후 조기 감지

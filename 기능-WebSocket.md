<html>
<body>
<!--StartFragment--><html><head></head><body><h1>WebSocket 메인 위키 · Fantasy11</h1>
<blockquote>
<p>이 페이지는 Fantasy11의 **주요 테마(WebSocket 기반 실시간 매칭/드래프트)**를 전담 설명합니다. 아키텍처, 메시지 규약, 보안·운영 가이드, 클라이언트/서버 구현, 테스트·트러블슈팅까지 한 문서로 묶었습니다.</p>
</blockquote>
<hr>
<h2>목차</h2>
<ul>
<li>
<p><a href="https://chatgpt.com/g/g-p-688b197309e0819192e87c68085a2b82-mlb-fantasy11/c/68a29231-4ba4-8324-9d1e-054f09a42a3a?project_id=g-p-688b197309e0819192e87c68085a2b82&amp;owner_user_id=user-jnkXW63C3x7LTN1xIl6bxvkm#%EA%B0%9C%EC%9A%94">개요</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/g/g-p-688b197309e0819192e87c68085a2b82-mlb-fantasy11/c/68a29231-4ba4-8324-9d1e-054f09a42a3a?project_id=g-p-688b197309e0819192e87c68085a2b82&amp;owner_user_id=user-jnkXW63C3x7LTN1xIl6bxvkm#%EB%8C%80%EC%95%88-%EA%B8%B0%EC%88%A0">대안 기술</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/g/g-p-688b197309e0819192e87c68085a2b82-mlb-fantasy11/c/68a29231-4ba4-8324-9d1e-054f09a42a3a?project_id=g-p-688b197309e0819192e87c68085a2b82&amp;owner_user_id=user-jnkXW63C3x7LTN1xIl6bxvkm#%EC%A0%81%EC%9A%A9-%EB%B0%A9%EC%8B%9Dfantasy11">적용 방식(Fantasy11)</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/g/g-p-688b197309e0819192e87c68085a2b82-mlb-fantasy11/c/68a29231-4ba4-8324-9d1e-054f09a42a3a?project_id=g-p-688b197309e0819192e87c68085a2b82&amp;owner_user_id=user-jnkXW63C3x7LTN1xIl6bxvkm#%EA%B0%84%EB%9E%B5%ED%95%9C-%EA%B5%AC%ED%98%84-%EC%BD%94%EB%93%9C">간략한 구현 코드</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/g/g-p-688b197309e0819192e87c68085a2b82-mlb-fantasy11/c/68a29231-4ba4-8324-9d1e-054f09a42a3a?project_id=g-p-688b197309e0819192e87c68085a2b82&amp;owner_user_id=user-jnkXW63C3x7LTN1xIl6bxvkm#%EA%B8%B0%EB%8C%80-%ED%9A%A8%EA%B3%BC">기대 효과</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/g/g-p-688b197309e0819192e87c68085a2b82-mlb-fantasy11/c/68a29231-4ba4-8324-9d1e-054f09a42a3a?project_id=g-p-688b197309e0819192e87c68085a2b82&amp;owner_user_id=user-jnkXW63C3x7LTN1xIl6bxvkm#1-%EB%AA%A9%ED%91%9C%EC%99%80-%EC%9B%90%EC%B9%99">1. 목표와 원칙</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/g/g-p-688b197309e0819192e87c68085a2b82-mlb-fantasy11/c/68a29231-4ba4-8324-9d1e-054f09a42a3a?project_id=g-p-688b197309e0819192e87c68085a2b82&amp;owner_user_id=user-jnkXW63C3x7LTN1xIl6bxvkm#2-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%EA%B0%9C%EC%9A%94">2. 아키텍처 개요</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/g/g-p-688b197309e0819192e87c68085a2b82-mlb-fantasy11/c/68a29231-4ba4-8324-9d1e-054f09a42a3a?project_id=g-p-688b197309e0819192e87c68085a2b82&amp;owner_user_id=user-jnkXW63C3x7LTN1xIl6bxvkm#3-%ED%95%B8%EB%93%9C%EC%85%B0%EC%9D%B4%ED%81%AC--%EC%A0%91%EC%86%8D-%EA%B7%9C%EC%B9%99">3. 핸드셰이크 &amp; 접속 규칙</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/g/g-p-688b197309e0819192e87c68085a2b82-mlb-fantasy11/c/68a29231-4ba4-8324-9d1e-054f09a42a3a?project_id=g-p-688b197309e0819192e87c68085a2b82&amp;owner_user_id=user-jnkXW63C3x7LTN1xIl6bxvkm#4-%EB%A9%94%EC%8B%9C%EC%A7%80-%EA%B7%9C%EC%95%BDjson-contract">4. 메시지 규약(JSON Contract)</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/g/g-p-688b197309e0819192e87c68085a2b82-mlb-fantasy11/c/68a29231-4ba4-8324-9d1e-054f09a42a3a?project_id=g-p-688b197309e0819192e87c68085a2b82&amp;owner_user_id=user-jnkXW63C3x7LTN1xIl6bxvkm#5-%EC%83%81%ED%83%9C--%EC%88%98%EB%AA%85%EC%A3%BC%EA%B8%B0">5. 상태 &amp; 수명주기</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/g/g-p-688b197309e0819192e87c68085a2b82-mlb-fantasy11/c/68a29231-4ba4-8324-9d1e-054f09a42a3a?project_id=g-p-688b197309e0819192e87c68085a2b82&amp;owner_user_id=user-jnkXW63C3x7LTN1xIl6bxvkm#6-%ED%81%B4%EB%9D%BC%EC%9D%B4%EC%96%B8%ED%8A%B8-%EA%B5%AC%ED%98%84reactjs">6. 클라이언트 구현(React/JS)</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/g/g-p-688b197309e0819192e87c68085a2b82-mlb-fantasy11/c/68a29231-4ba4-8324-9d1e-054f09a42a3a?project_id=g-p-688b197309e0819192e87c68085a2b82&amp;owner_user_id=user-jnkXW63C3x7LTN1xIl6bxvkm#7-%EC%84%9C%EB%B2%84-%EA%B5%AC%ED%98%84spring-boot">7. 서버 구현(Spring Boot)</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/g/g-p-688b197309e0819192e87c68085a2b82-mlb-fantasy11/c/68a29231-4ba4-8324-9d1e-054f09a42a3a?project_id=g-p-688b197309e0819192e87c68085a2b82&amp;owner_user_id=user-jnkXW63C3x7LTN1xIl6bxvkm#8-%EC%8B%A0%EB%A2%B0%EC%84%B1%ED%99%95%EC%9E%A5%EC%84%B1%EC%84%B1%EB%8A%A5">8. 신뢰성·확장성·성능</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/g/g-p-688b197309e0819192e87c68085a2b82-mlb-fantasy11/c/68a29231-4ba4-8324-9d1e-054f09a42a3a?project_id=g-p-688b197309e0819192e87c68085a2b82&amp;owner_user_id=user-jnkXW63C3x7LTN1xIl6bxvkm#9-%EB%B3%B4%EC%95%88-%EA%B0%80%EC%9D%B4%EB%93%9C">9. 보안 가이드</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/g/g-p-688b197309e0819192e87c68085a2b82-mlb-fantasy11/c/68a29231-4ba4-8324-9d1e-054f09a42a3a?project_id=g-p-688b197309e0819192e87c68085a2b82&amp;owner_user_id=user-jnkXW63C3x7LTN1xIl6bxvkm#10-%EA%B4%80%EC%B8%A1observability--%EC%95%8C%EB%A6%BC">10. 관측(Observability) &amp; 알림</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/g/g-p-688b197309e0819192e87c68085a2b82-mlb-fantasy11/c/68a29231-4ba4-8324-9d1e-054f09a42a3a?project_id=g-p-688b197309e0819192e87c68085a2b82&amp;owner_user_id=user-jnkXW63C3x7LTN1xIl6bxvkm#11-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%8B%9C%EB%82%98%EB%A6%AC%EC%98%A4">11. 테스트 시나리오</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/g/g-p-688b197309e0819192e87c68085a2b82-mlb-fantasy11/c/68a29231-4ba4-8324-9d1e-054f09a42a3a?project_id=g-p-688b197309e0819192e87c68085a2b82&amp;owner_user_id=user-jnkXW63C3x7LTN1xIl6bxvkm#12-%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85-%ED%94%8C%EB%A1%9C%EC%9A%B0">12. 트러블슈팅 플로우</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/g/g-p-688b197309e0819192e87c68085a2b82-mlb-fantasy11/c/68a29231-4ba4-8324-9d1e-054f09a42a3a?project_id=g-p-688b197309e0819192e87c68085a2b82&amp;owner_user_id=user-jnkXW63C3x7LTN1xIl6bxvkm#13-%EB%B2%84%EC%A0%84-%EA%B4%80%EB%A6%AC--%ED%95%98%EC%9C%84-%ED%98%B8%ED%99%98">13. 버전 관리 &amp; 하위 호환</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/g/g-p-688b197309e0819192e87c68085a2b82-mlb-fantasy11/c/68a29231-4ba4-8324-9d1e-054f09a42a3a?project_id=g-p-688b197309e0819192e87c68085a2b82&amp;owner_user_id=user-jnkXW63C3x7LTN1xIl6bxvkm#14-%ED%99%98%EA%B2%BD-%EB%B3%80%EC%88%98--%EB%A1%9C%EC%BB%AC-%EC%8B%A4%ED%96%89">14. 환경 변수 &amp; 로컬 실행</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/g/g-p-688b197309e0819192e87c68085a2b82-mlb-fantasy11/c/68a29231-4ba4-8324-9d1e-054f09a42a3a?project_id=g-p-688b197309e0819192e87c68085a2b82&amp;owner_user_id=user-jnkXW63C3x7LTN1xIl6bxvkm#15-%EB%B6%80%EB%A1%9D-%EC%8B%9C%ED%80%80%EC%8A%A4%EC%83%81%ED%83%9C-%EB%8B%A4%EC%9D%B4%EC%96%B4%EA%B7%B8%EB%9E%A8">15. 부록: 시퀀스·상태 다이어그램</a></p>
</li>
</ul>
<h2>개요</h2>
<ul>
<li>
<p><strong>역할</strong>: WebSocket을 기반으로 대기방 상태 브로드캐스트, 매칭 락 전환, 드래프트 시작 알림을 <strong>실시간/양방향</strong>으로 전달.</p>
</li>
<li>
<p><strong>선택 이유</strong>: 폴링 대비 지연·트래픽 감소, SSE 대비 쌍방향 필요성 충족, 드래프트 시작 같은 <strong>서버 푸시 이벤트</strong>를 즉시 전파.</p>
</li>
<li>
<p><strong>설계 원칙</strong>: 안정적 재연결, 메시지 멱등성, 최소 페이로드(델타/스로틀), 운영 가시성(메트릭/로그) 확보.</p>
</li>
</ul>
<h2>대안 기술</h2>

기술 | 장점 | 한계/적합하지 않은 이유
-- | -- | --
HTTP Polling | 구현 단순, 프록시 호환성 높음 | 지연↑, 네트워크/서버 오버헤드↑, 대기방 실시간성 미흡
HTTP Long Polling | 지연 개선, 레거시 환경에서 무난 | 연결 재수립 비용, 서버 자원 점유, 다량 세션 시 비효율
SSE (EventSource) | 서버→클라 푸시에 최적, 헤더/캐시 친화 | 단방향(클라→서버 상호작용 많음), 일부 프록시/IE 제약
WebRTC(DataChannel) | P2P, 초저지연 | 브라우저 간 시그널링·TURN 필요, 서버 브로드캐스트 모델과 불일치
gRPC-Web(스트리밍) | 타입 안정, 바이너리 효율 | 쌍방향 제약 및 인프라 복잡도, 브라우저 지원/프록시 설정 부담


<hr>
<h2>13. 버전 관리 &amp; 하위 호환</h2>
<ul>
<li>
<p><code inline="">v</code> 필드(정수)로 메시지 스키마 버전 표기</p>
</li>
<li>
<p><strong>원칙</strong>: 하위 호환(필드 추가 위주). 필드 제거/의미 변경은 <code inline="">v</code> 올리고 서버가 다운네고시에이션</p>
</li>
</ul>
<hr>
<h2>14. 환경 변수 &amp; 로컬 실행</h2>
<pre><code class="language-properties"># application.properties (발췌)
server.port=8080
spring.data.redis.host=localhost
spring.data.redis.port=6379
# TLS는 프록시(nginx)에서 종종 처리 → 백엔드는 ws, 외부는 wss
</code></pre>
<pre><code class="language-bash"># 로컬
docker compose up -d redis
./gradlew bootRun
# 프런트
npm run dev
</code></pre>
<hr>
<h2>15. 부록: 시퀀스·상태 다이어그램</h2>
<pre><code class="language-mermaid">sequenceDiagram
  participant C as Client(Waiting)
  participant WS as MatchHandler
  participant S as MatchService
  participant R as RedisLock/Cache
  C-&gt;&gt;WS: WebSocket connect (Upgrade)
  WS--&gt;&gt;C: USER_ID
  C-&gt;&gt;WS: JOIN(userId)
  WS-&gt;&gt;R: acquire lock &amp; enqueue
  R--&gt;&gt;WS: ok
  WS--&gt;&gt;C: STATUS(...)
  Note over WS,S: state == LOCKED
  WS-&gt;&gt;S: trigger grouping
  S-&gt;&gt;R: lock &amp; group(&lt;=4), fill dummy
  S--&gt;&gt;WS: groups(roomIds)
  WS--&gt;&gt;C: DRAFT_START(roomId,...)
  C-&gt;&gt;C: navigate /draft/:roomId
</code></pre>
<pre><code class="language-mermaid">stateDiagram-v2
  [*] --&gt; BEFORE_OPEN
  BEFORE_OPEN --&gt; OPEN
  OPEN --&gt; LOCKED
  LOCKED --&gt; DRAFTING
  DRAFTING --&gt; [*]
</code></pre></body></html><!--EndFragment-->
</body>
</html># WebSocket 메인 위키 · Fantasy11

> 이 페이지는 Fantasy11의 \*\*주요 테마(WebSocket 기반 실시간 매칭/드래프트)\*\*를 전담 설명합니다. 아키텍처, 메시지 규약, 보안·운영 가이드, 클라이언트/서버 구현, 테스트·트러블슈팅까지 한 문서로 묶었습니다.

---

## 목차

* [[개요](https://chatgpt.com/g/g-p-688b197309e0819192e87c68085a2b82-mlb-fantasy11/c/68a29231-4ba4-8324-9d1e-054f09a42a3a?project_id=g-p-688b197309e0819192e87c68085a2b82&owner_user_id=user-jnkXW63C3x7LTN1xIl6bxvkm#%EA%B0%9C%EC%9A%94)](#개요)
* [[대안 기술](https://chatgpt.com/g/g-p-688b197309e0819192e87c68085a2b82-mlb-fantasy11/c/68a29231-4ba4-8324-9d1e-054f09a42a3a?project_id=g-p-688b197309e0819192e87c68085a2b82&owner_user_id=user-jnkXW63C3x7LTN1xIl6bxvkm#%EB%8C%80%EC%95%88-%EA%B8%B0%EC%88%A0)](#대안-기술)
* [[적용 방식(Fantasy11)](https://chatgpt.com/g/g-p-688b197309e0819192e87c68085a2b82-mlb-fantasy11/c/68a29231-4ba4-8324-9d1e-054f09a42a3a?project_id=g-p-688b197309e0819192e87c68085a2b82&owner_user_id=user-jnkXW63C3x7LTN1xIl6bxvkm#%EC%A0%81%EC%9A%A9-%EB%B0%A9%EC%8B%9Dfantasy11)](#적용-방식fantasy11)
* [[간략한 구현 코드](https://chatgpt.com/g/g-p-688b197309e0819192e87c68085a2b82-mlb-fantasy11/c/68a29231-4ba4-8324-9d1e-054f09a42a3a?project_id=g-p-688b197309e0819192e87c68085a2b82&owner_user_id=user-jnkXW63C3x7LTN1xIl6bxvkm#%EA%B0%84%EB%9E%B5%ED%95%9C-%EA%B5%AC%ED%98%84-%EC%BD%94%EB%93%9C)](#간략한-구현-코드)
* [[기대 효과](https://chatgpt.com/g/g-p-688b197309e0819192e87c68085a2b82-mlb-fantasy11/c/68a29231-4ba4-8324-9d1e-054f09a42a3a?project_id=g-p-688b197309e0819192e87c68085a2b82&owner_user_id=user-jnkXW63C3x7LTN1xIl6bxvkm#%EA%B8%B0%EB%8C%80-%ED%9A%A8%EA%B3%BC)](#기대-효과)
* [[1. 목표와 원칙](https://chatgpt.com/g/g-p-688b197309e0819192e87c68085a2b82-mlb-fantasy11/c/68a29231-4ba4-8324-9d1e-054f09a42a3a?project_id=g-p-688b197309e0819192e87c68085a2b82&owner_user_id=user-jnkXW63C3x7LTN1xIl6bxvkm#1-%EB%AA%A9%ED%91%9C%EC%99%80-%EC%9B%90%EC%B9%99)](#1-목표와-원칙)
* [[2. 아키텍처 개요](https://chatgpt.com/g/g-p-688b197309e0819192e87c68085a2b82-mlb-fantasy11/c/68a29231-4ba4-8324-9d1e-054f09a42a3a?project_id=g-p-688b197309e0819192e87c68085a2b82&owner_user_id=user-jnkXW63C3x7LTN1xIl6bxvkm#2-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%EA%B0%9C%EC%9A%94)](#2-아키텍처-개요)
* [[3. 핸드셰이크 & 접속 규칙](https://chatgpt.com/g/g-p-688b197309e0819192e87c68085a2b82-mlb-fantasy11/c/68a29231-4ba4-8324-9d1e-054f09a42a3a?project_id=g-p-688b197309e0819192e87c68085a2b82&owner_user_id=user-jnkXW63C3x7LTN1xIl6bxvkm#3-%ED%95%B8%EB%93%9C%EC%85%B0%EC%9D%B4%ED%81%AC--%EC%A0%91%EC%86%8D-%EA%B7%9C%EC%B9%99)](#3-핸드셰이크--접속-규칙)
* [[4. 메시지 규약(JSON Contract)](https://chatgpt.com/g/g-p-688b197309e0819192e87c68085a2b82-mlb-fantasy11/c/68a29231-4ba4-8324-9d1e-054f09a42a3a?project_id=g-p-688b197309e0819192e87c68085a2b82&owner_user_id=user-jnkXW63C3x7LTN1xIl6bxvkm#4-%EB%A9%94%EC%8B%9C%EC%A7%80-%EA%B7%9C%EC%95%BDjson-contract)](#4-메시지-규약json-contract)
* [[5. 상태 & 수명주기](https://chatgpt.com/g/g-p-688b197309e0819192e87c68085a2b82-mlb-fantasy11/c/68a29231-4ba4-8324-9d1e-054f09a42a3a?project_id=g-p-688b197309e0819192e87c68085a2b82&owner_user_id=user-jnkXW63C3x7LTN1xIl6bxvkm#5-%EC%83%81%ED%83%9C--%EC%88%98%EB%AA%85%EC%A3%BC%EA%B8%B0)](#5-상태--수명주기)
* [[6. 클라이언트 구현(React/JS)](https://chatgpt.com/g/g-p-688b197309e0819192e87c68085a2b82-mlb-fantasy11/c/68a29231-4ba4-8324-9d1e-054f09a42a3a?project_id=g-p-688b197309e0819192e87c68085a2b82&owner_user_id=user-jnkXW63C3x7LTN1xIl6bxvkm#6-%ED%81%B4%EB%9D%BC%EC%9D%B4%EC%96%B8%ED%8A%B8-%EA%B5%AC%ED%98%84reactjs)](#6-클라이언트-구현reactjs)
* [[7. 서버 구현(Spring Boot)](https://chatgpt.com/g/g-p-688b197309e0819192e87c68085a2b82-mlb-fantasy11/c/68a29231-4ba4-8324-9d1e-054f09a42a3a?project_id=g-p-688b197309e0819192e87c68085a2b82&owner_user_id=user-jnkXW63C3x7LTN1xIl6bxvkm#7-%EC%84%9C%EB%B2%84-%EA%B5%AC%ED%98%84spring-boot)](#7-서버-구현spring-boot)
* [[8. 신뢰성·확장성·성능](https://chatgpt.com/g/g-p-688b197309e0819192e87c68085a2b82-mlb-fantasy11/c/68a29231-4ba4-8324-9d1e-054f09a42a3a?project_id=g-p-688b197309e0819192e87c68085a2b82&owner_user_id=user-jnkXW63C3x7LTN1xIl6bxvkm#8-%EC%8B%A0%EB%A2%B0%EC%84%B1%ED%99%95%EC%9E%A5%EC%84%B1%EC%84%B1%EB%8A%A5)](#8-신뢰성확장성성능)
* [[9. 보안 가이드](https://chatgpt.com/g/g-p-688b197309e0819192e87c68085a2b82-mlb-fantasy11/c/68a29231-4ba4-8324-9d1e-054f09a42a3a?project_id=g-p-688b197309e0819192e87c68085a2b82&owner_user_id=user-jnkXW63C3x7LTN1xIl6bxvkm#9-%EB%B3%B4%EC%95%88-%EA%B0%80%EC%9D%B4%EB%93%9C)](#9-보안-가이드)
* [[10. 관측(Observability) & 알림](https://chatgpt.com/g/g-p-688b197309e0819192e87c68085a2b82-mlb-fantasy11/c/68a29231-4ba4-8324-9d1e-054f09a42a3a?project_id=g-p-688b197309e0819192e87c68085a2b82&owner_user_id=user-jnkXW63C3x7LTN1xIl6bxvkm#10-%EA%B4%80%EC%B8%A1observability--%EC%95%8C%EB%A6%BC)](#10-관측observability--알림)
* [[11. 테스트 시나리오](https://chatgpt.com/g/g-p-688b197309e0819192e87c68085a2b82-mlb-fantasy11/c/68a29231-4ba4-8324-9d1e-054f09a42a3a?project_id=g-p-688b197309e0819192e87c68085a2b82&owner_user_id=user-jnkXW63C3x7LTN1xIl6bxvkm#11-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%8B%9C%EB%82%98%EB%A6%AC%EC%98%A4)](#11-테스트-시나리오)
* [[12. 트러블슈팅 플로우](https://chatgpt.com/g/g-p-688b197309e0819192e87c68085a2b82-mlb-fantasy11/c/68a29231-4ba4-8324-9d1e-054f09a42a3a?project_id=g-p-688b197309e0819192e87c68085a2b82&owner_user_id=user-jnkXW63C3x7LTN1xIl6bxvkm#12-%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85-%ED%94%8C%EB%A1%9C%EC%9A%B0)](#12-트러블슈팅-플로우)
* [[13. 버전 관리 & 하위 호환](https://chatgpt.com/g/g-p-688b197309e0819192e87c68085a2b82-mlb-fantasy11/c/68a29231-4ba4-8324-9d1e-054f09a42a3a?project_id=g-p-688b197309e0819192e87c68085a2b82&owner_user_id=user-jnkXW63C3x7LTN1xIl6bxvkm#13-%EB%B2%84%EC%A0%84-%EA%B4%80%EB%A6%AC--%ED%95%98%EC%9C%84-%ED%98%B8%ED%99%98)](#13-버전-관리--하위-호환)
* [[14. 환경 변수 & 로컬 실행](https://chatgpt.com/g/g-p-688b197309e0819192e87c68085a2b82-mlb-fantasy11/c/68a29231-4ba4-8324-9d1e-054f09a42a3a?project_id=g-p-688b197309e0819192e87c68085a2b82&owner_user_id=user-jnkXW63C3x7LTN1xIl6bxvkm#14-%ED%99%98%EA%B2%BD-%EB%B3%80%EC%88%98--%EB%A1%9C%EC%BB%AC-%EC%8B%A4%ED%96%89)](#14-환경-변수--로컬-실행)
* [[15. 부록: 시퀀스·상태 다이어그램](https://chatgpt.com/g/g-p-688b197309e0819192e87c68085a2b82-mlb-fantasy11/c/68a29231-4ba4-8324-9d1e-054f09a42a3a?project_id=g-p-688b197309e0819192e87c68085a2b82&owner_user_id=user-jnkXW63C3x7LTN1xIl6bxvkm#15-%EB%B6%80%EB%A1%9D-%EC%8B%9C%ED%80%80%EC%8A%A4%EC%83%81%ED%83%9C-%EB%8B%A4%EC%9D%B4%EC%96%B4%EA%B7%B8%EB%9E%A8)](#15-부록-시퀀스상태-다이어그램)

## 개요

* **역할**: WebSocket을 기반으로 대기방 상태 브로드캐스트, 매칭 락 전환, 드래프트 시작 알림을 **실시간/양방향**으로 전달.
* **선택 이유**: 폴링 대비 지연·트래픽 감소, SSE 대비 쌍방향 필요성 충족, 드래프트 시작 같은 **서버 푸시 이벤트**를 즉시 전파.
* **설계 원칙**: 안정적 재연결, 메시지 멱등성, 최소 페이로드(델타/스로틀), 운영 가시성(메트릭/로그) 확보.

## 대안 기술

| 기술                      | 장점                     | 한계/적합하지 않은 이유                          |
| ----------------------- | ---------------------- | -------------------------------------- |
| **HTTP Polling**        | 구현 단순, 프록시 호환성 높음      | 지연↑, 네트워크/서버 오버헤드↑, 대기방 실시간성 미흡        |
| **HTTP Long Polling**   | 지연 개선, 레거시 환경에서 무난     | 연결 재수립 비용, 서버 자원 점유, 다량 세션 시 비효율       |
| **SSE (EventSource)**   | 서버→클라 푸시에 최적, 헤더/캐시 친화 | **단방향**(클라→서버 상호작용 많음), 일부 프록시/IE 제약   |
| **WebRTC(DataChannel)** | P2P, 초저지연              | 브라우저 간 시그널링·TURN 필요, 서버 브로드캐스트 모델과 불일치 |
| **gRPC-Web(스트리밍)**      | 타입 안정, 바이너리 효율         | 쌍방향 제약 및 인프라 복잡도, 브라우저 지원/프록시 설정 부담    |

> 결론: **쌍방향·낮은 지연·브로드캐스트** 요구를 모두 충족하는 **WebSocket**이 본 프로젝트에 최적.

## 적용 방식(Fantasy11)

* **엔드포인트**: `wss://<api>/ws/match?token=<JWT>` — 핸드셰이크에서 토큰·Origin 검증.
* **메시지 규약**: 텍스트(JSON), `type` 필수. 주요 타입 `USER_ID`(S→C), `JOIN`(C→S), `STATUS`(S→C), `DRAFT_START`(S→C), `ERROR`.
* **브로드캐스트 전략**: 라운드 전체/룸 단위로 대상 세션을 필터링, `STATUS`는 스로틀/배치(예: 250ms).
* **동시성**: `RedisLock`으로 큐 등록/편성 경계 보호. 다중 인스턴스는 **Redis Pub/Sub**로 팬아웃 동기화.
* **재연결**: 지수 백오프 + 접속 직후 `STATUS` 재동기화. 중복 `JOIN`은 멱등 처리.
* **보안**: WSS, 짧은 TTL 토큰, 스키마/길이 검증, Rate Limit, `/ws/match` 경로 화이트리스트.

## 간략한 구현 코드

**클라이언트 (React/TS 예시)**

```ts
const url = `${WS_BASE}/ws/match?token=${encodeURIComponent(token)}`;
const ws = new WebSocket(url);

ws.onopen = () => {/* 서버가 USER_ID를 보냄 */};
ws.onmessage = (e) => {
  const m = JSON.parse(e.data);
  switch (m.type) {
    case 'USER_ID': setUserId(m.userId); break;
    case 'STATUS': updateStatus(m); break;
    case 'DRAFT_START': navigate(`/draft/${m.roomId}`); break;
    case 'ERROR': toast.error(m.code || 'WS_ERROR'); break;
  }
};
ws.onclose = () => reconnectWithBackoff();
```

**서버 (Spring Boot)**

```java
@Configuration
@EnableWebSocket
class WsConfig implements WebSocketConfigurer {
  private final MatchHandler handler; private final AuthInterceptor auth;
  @Override public void registerWebSocketHandlers(WebSocketHandlerRegistry r){
    r.addHandler(handler, "/ws/match").addInterceptors(auth).setAllowedOrigins("https://<front>");
  }
}
```

```java
@Component
@RequiredArgsConstructor
class MatchHandler extends TextWebSocketHandler {
  private final SessionRegistry sessions; private final MatchService match;
  @Override public void afterConnectionEstablished(WebSocketSession s) throws Exception {
    var uid = UUID.randomUUID().toString(); sessions.bind(s, uid);
    s.sendMessage(new TextMessage("{\"type\":\"USER_ID\",\"userId\":\""+uid+"\"}"));
  }
  @Override protected void handleTextMessage(WebSocketSession s, TextMessage m) throws Exception {
    var msg = new JSONObject(m.getPayload());
    if ("JOIN".equals(msg.getString("type"))) match.enqueue(sessions.userIdOf(s));
  }
}
```

```java
@Component
class AuthInterceptor implements HandshakeInterceptor {
  public boolean beforeHandshake(ServerHttpRequest req, ServerHttpResponse res, WebSocketHandler h, Map<String,Object> a){
    var token = UriComponentsBuilder.fromUri(req.getURI()).build().getQueryParams().getFirst("token");
    // TODO: 검증(만료/서명/권한) 실패 시 false 반환
    return token != null; 
  }
  public void afterHandshake(ServerHttpRequest r, ServerHttpResponse s, WebSocketHandler h, Exception e) {}
}
```

## 기대 효과

* **지연 단축**: 폴링 대비 평균 지연 및 서버 왕복 감소 → 대기방 체감 실시간성 향상.
* **트래픽 절감**: STATUS를 이벤트/스로틀 기반으로 전송 → 불필요 요청 제거.
* **안정적 드래프트 시작**: 다수 사용자에게 동시 `DRAFT_START` 푸시 → 시작 시간 정합성↑.
* **운영 가시성**: 연결/브로드캐스트 메트릭 기반 장애 조기 탐지 및 용량 산정 가능.

## 1. 목표와 원칙

* **실시간성**: 대기방 인원/상태, LOCK 전환, 드래프트 시작을 **낮은 지연**으로 전달
* **일관성**: 동일 라운드/룸에 속한 사용자에게 동일 사건을 거의 동시에 브로드캐스트
* **신뢰성**: 재연결·세션 복구·멱등 처리로 유저 경험 안정화
* **보안**: WSS, 짧은 TTL 토큰, 메시지 검증, 레이트 리밋

---

## 2. 아키텍처 개요

* **프런트**: React 기반, `WebSocket` API 사용, 상태 반영/라우팅
* **백엔드**:

  * WS 엔드포인트: `/ws/match`
  * `MatchHandler`(세션/메시지 처리), `MatchBroadcaster`(브로드캐스트), `SessionRegistry`(세션↔유저 매핑)
  * Redis: `RedisLock`(동시성), Pub/Sub(다중 인스턴스 팬아웃)
  * RDB(PostgreSQL): 영속화(참가자/배정)
* **형상**: 다중 인스턴스 시 로드밸런서 + Sticky Session 혹은 Pub/Sub

---

## 3. 핸드셰이크 & 접속 규칙

* **URL**: `wss://<api-host>/ws/match?token=<JWT>`
* **Upgrade**: HTTP → WebSocket (서버가 토큰·Origin 검증 후 수락)
* **초기 메시지**: 서버가 `USER_ID`를 먼저 발급/송신 → 클라는 `JOIN`으로 큐 등록
* **Heartbeat**: TCP keepalive 외 필요 시 앱 레벨 `PING/PONG` 도입(옵션)
* **종료 코드**: 정상(1000), 정책 위반(1008), 재연결 권장(1012/1013 등)

---

## 4. 메시지 규약(JSON Contract)

### 4.1 공통

* **형식**: 텍스트(JSON). 모든 메시지에 `type` 필수. 필요 시 `ts`(ISO-8601)·`v`(스키마 버전) 포함.
* **예)** `{ "type": "STATUS", "v": 1, "ts": "2025-08-20T10:30:00Z", ... }`

### 4.2 타입별 명세

| Type          | 방향  | 용도         | 필드                                                       | 비고                     |
| ------------- | --- | ---------- | -------------------------------------------------------- | ---------------------- |
| `USER_ID`     | S→C | 연결 식별 할당   | `userId`                                                 | 서버 발급/신뢰 원천            |
| `JOIN`        | C→S | 대기열 등록     | `userId`                                                 | 서버 저장 ID만 신뢰, 클라 값은 검증 |
| `STATUS`      | S→C | 대기방 상태     | `roundNo`, `participantCount`, `remainingTime`, `status` | 주기/이벤트 기반 송신           |
| `DRAFT_START` | S→C | 드래프트 시작 알림 | `roomId`, `participants[]`, `draftStartAt`               | 대상자 그룹에게만              |
| `ERROR`       | S→C | 에러 통지      | `code`, `message`                                        | 코드표 참조                 |
| `CANCEL`      | S→C | 매칭 취소 안내   | `reason`                                                 | 필요 시                   |
| `PING/PONG`   | 양방향 | keepalive  | `id`                                                     | 선택                     |

#### 샘플 페이로드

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

### 4.3 에러 코드(초안)

| code            | 의미        | 조치          |
| --------------- | --------- | ----------- |
| `AUTH_REQUIRED` | 토큰 누락/만료  | 재로그인 or 재발급 |
| `STATE_CLOSED`  | `OPEN` 아님 | 버튼 비활성/대기   |
| `DUP_JOIN`      | 중복 JOIN   | 무시(멱등)      |
| `RATE_LIMIT`    | 메시지 과다    | 백오프/대기      |

---

## 5. 상태 & 수명주기

* **상태**: `BEFORE_OPEN` → `OPEN` → `LOCKED` → `DRAFTING`
* **수명주기**: `onopen` → (여러 `onmessage`) → `onclose`/`onerror`
* **재연결**: 지수 백오프(예: 0.5s, 1s, 2s, 최대 30s) + 연결 후 즉시 `STATUS` 동기화

**재연결 의사코드**

```js
let backoff = 500;
function reconnect() {
  setTimeout(() => connect(), backoff);
  backoff = Math.min(backoff * 2, 30000);
}
```

---

## 6. 클라이언트 구현(React/JS)

```js
// Waiting.jsx (요약)
const ws = new WebSocket(`${WS_BASE}/ws/match?token=${encodeURIComponent(token)}`);

ws.onmessage = (e) => {
  const m = JSON.parse(e.data);
  switch (m.type) {
    case 'USER_ID': setUserId(m.userId); break;
    case 'STATUS': setStatus(m); break;
    case 'DRAFT_START': navigate(`/draft/${m.roomId}`); break;
    case 'ERROR': toast.error(m.code); break;
  }
};

ws.onclose = () => reconnect();
```

* **멱등성**: 같은 `JOIN` 반복 전송 시 서버가 무해하게 무시
* **UI 전략**: `STATUS`는 스로틀링하여 렌더(예: 250ms 단위)

---

## 7. 서버 구현(Spring Boot)

```java
@Configuration
@EnableWebSocket
public class WsConfig implements WebSocketConfigurer {
  private final MatchHandler handler; private final AuthHandshakeInterceptor auth;
  public void registerWebSocketHandlers(WebSocketHandlerRegistry r) {
    r.addHandler(handler, "/ws/match").addInterceptors(auth).setAllowedOrigins("https://<front-host>");
  }
}
```

```java
@Component
@RequiredArgsConstructor
public class MatchHandler extends TextWebSocketHandler {
  private final SessionRegistry sessions; private final MatchService matchService;
  @Override public void afterConnectionEstablished(WebSocketSession s) throws Exception {
    var uid = UUID.randomUUID().toString(); sessions.bind(s, uid);
    s.sendMessage(json("USER_ID", Map.of("userId", uid)));
  }
  @Override protected void handleTextMessage(WebSocketSession s, TextMessage msg) throws Exception {
    var m = parse(msg.getPayload());
    if ("JOIN".equals(m.type())) matchService.enqueue(sessions.userIdOf(s));
  }
}
```

* **세션 관리**: `SessionRegistry`는 세션 해제/중복 접속 정리
* **브로드캐스트**: `MatchBroadcaster`가 대상 세션 집합에 `STATUS/DRAFT_START` 전송
* **동시성**: `RedisLock`으로 큐 등록/편성 경계 보호

---

## 8. 신뢰성·확장성·성능

* **신뢰성**: 재연결, `lastSeen` 기반 중복 수신 제거(옵션), 서버 `ERROR` 표준화
* **확장성**: 다중 인스턴스 → Sticky Session or Redis Pub/Sub로 팬아웃 동기화
* **성능**: STATUS 배치/스로틀, 델타 업데이트, permessage-deflate(양단 지원 시)

---

## 9. 보안 가이드

* **WSS 필수**, 최신 TLS. 토큰은 **짧은 TTL**·회수 가능
* **Origin/경로 화이트리스트**: `/ws/match` 한정
* **메시지 검증**: 스키마/길이 제한, 필드 화이트리스트
* **Rate Limit**: 연결 수, 메시지 rps, 미처리 큐 길이 제한

---

## 10. 관측(Observability) & 알림

* **로그**: 연결/해제, JOIN, 상태 전이, 락 획득/해제, 드래프트 시작
* **메트릭(예시)**: `ws.connections_active`, `ws.msg_in_rps`, `ws.msg_out_rps`, `ws.broadcast_latency_ms`, `ws.reconnect_rate`, `ws.ping_timeouts`
* **알림**: 핸드셰이크 실패 급증, 락 타임아웃, 브로드캐스트 지연 임계 초과

---

## 11. 테스트 시나리오

* 정상 플로우: `OPEN`에서 JOIN → `LOCKED` → `DRAFT_START`
* 경계: 인원 1\~3 더미 채우기, 5명 이상 다중 룸, 동시 JOIN 1k
* 타이밍: 경계 초(±1s)에서 JOIN/LOCK 충돌
* 장애: Redis 지연/다운, DB 예외, 대량 onclose 후 재연결

---

## 12. 트러블슈팅 플로우

| 증상          | 원인 후보            | 조치                   |
| ----------- | ---------------- | -------------------- |
| `onopen` 실패 | TLS/Origin/토큰 만료 | 인증 로그 확인, 토큰 재발급     |
| STATUS 지연   | 브로드캐스트 병목        | 스로틀·배치·룸 채널화         |
| 중복 JOIN     | 재연결 직후 재전송       | 서버 멱등 처리 유지          |
| 일부 미수신      | 다중 인스턴스 동기화 누락   | Pub/Sub 설정·수신자 목록 점검 |

---

## 13. 버전 관리 & 하위 호환

* `v` 필드(정수)로 메시지 스키마 버전 표기
* **원칙**: 하위 호환(필드 추가 위주). 필드 제거/의미 변경은 `v` 올리고 서버가 다운네고시에이션

---

## 14. 환경 변수 & 로컬 실행

```properties
# application.properties (발췌)
server.port=8080
spring.data.redis.host=localhost
spring.data.redis.port=6379
# TLS는 프록시(nginx)에서 종종 처리 → 백엔드는 ws, 외부는 wss
```

```bash
# 로컬
docker compose up -d redis
./gradlew bootRun
# 프런트
npm run dev
```

---

## 15. 부록: 시퀀스·상태 다이어그램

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
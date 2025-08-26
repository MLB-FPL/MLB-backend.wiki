# 실시간 채팅 & 경기 알림 시스템

WebSocket + Redis 메시지 버스를 활용한 다중 인스턴스 환경의 실시간 통신

## 목차
1. [[개요](https://github.com/MLB-FPL/MLB-backend/wiki/%EA%B8%B0%EB%8A%A5-%EC%B1%84%ED%8C%85-%EB%B0%8F-%EC%B1%84%ED%8C%85-%EA%B2%80%EC%83%89#1-%EA%B0%9C%EC%9A%94)]
2. [[채팅 시스템](https://github.com/MLB-FPL/MLB-backend/wiki/%EA%B8%B0%EB%8A%A5-%EC%B1%84%ED%8C%85-%EB%B0%8F-%EC%B1%84%ED%8C%85-%EA%B2%80%EC%83%89#2-%EC%B1%84%ED%8C%85-%EC%8B%9C%EC%8A%A4%ED%85%9C)]
   - 2.1 배경과 해결 과제
   - 2.2 설계 결정사항
   - 2.3 메시지 플로우
   - 2.4 구현 코드
3. [[검색 시스템](https://github.com/MLB-FPL/MLB-backend/wiki/%EA%B8%B0%EB%8A%A5-%EC%B1%84%ED%8C%85-%EB%B0%8F-%EC%B1%84%ED%8C%85-%EA%B2%80%EC%83%89#3-%EA%B2%80%EC%83%89-%EC%8B%9C%EC%8A%A4%ED%85%9C)]
   - 3.1 Elasticsearch 한글 검색 전략
   - 3.2 인덱스 설계
4. [[주요 구현 파일](https://github.com/MLB-FPL/MLB-backend/wiki/%EA%B8%B0%EB%8A%A5-%EC%B1%84%ED%8C%85-%EB%B0%8F-%EC%B1%84%ED%8C%85-%EA%B2%80%EC%83%89#4-%EC%A3%BC%EC%9A%94-%EA%B5%AC%ED%98%84-%ED%8C%8C%EC%9D%BC)]
5. [[개선 방향](https://github.com/MLB-FPL/MLB-backend/wiki/%EA%B8%B0%EB%8A%A5-%EC%B1%84%ED%8C%85-%EB%B0%8F-%EC%B1%84%ED%8C%85-%EA%B2%80%EC%83%89#5-%EA%B0%9C%EC%84%A0-%EB%B0%A9%ED%96%A5)](#5-개선-방향)

---

## 1. 개요

드래프트 게임에서 4명이 한 방에서 빠르게 의견을 주고받고, 경기 중 발생하는 골/어시스트 알림이 지연 없이 도착해야 하는 요구사항을 해결했습니다.

**핵심 목표**
- 실시간 채팅 및 알림 전송
- 무중단 배포와 다중 인스턴스 운영 지원
- 한글 검색 최적화
- 권한 기반 접근 제어

---

## 2. 채팅 시스템

### 2.1 배경과 해결 과제

**문제상황**
- 다중 인스턴스/무중단 배포 환경에서 인스턴스 간 WebSocket 브로드캐스트가 서로 보이지 않는 문제
- 같은 채팅방의 사용자가 다른 인스턴스에 연결되어 있을 때 메시지 누락

**해결방안**
- 서버 간 중립 레이어로 Redis Pub/Sub를 메시지 버스로 채택
- 단일 인스턴스라도 동일 경로(DB 저장 → Redis 발행 → Subscriber → STOMP 브로커)로 흘러가도록 일원화

### 2.2 설계 결정사항

**채택한 방식**
- Redis Pub/Sub: 다중 인스턴스 간 실시간 동기화
- STOMP over WebSocket: 구독/발신 권한 제어 가능
- 일원화된 파이프라인: 같은 노드 메시지도 Redis 경유 강제

**기대효과**
- 서버 재시작/스케일 아웃 시에도 실시간 동기화 보장
- 파이프라인 단순화로 디버깅과 운영 용이성 확보

**설계 고민 단계의 아키텍처**

<a href="https://github.com/user-attachments/assets/02c366ce-4d37-43cf-8e61-b5b6436d0559">
  <img src="https://github.com/user-attachments/assets/02c366ce-4d37-43cf-8e61-b5b6436d0559"
       width="720" alt="채팅 아키텍처 다이어그램" />
</a>

### 2.3 메시지 플로우

**채팅 전송 플로우**
1. 클라이언트 → `/app/chat/{roomId}/send`로 SEND (JWT 포함)
2. 서버 → 멤버십 검증 후 메시지 DB 저장
3. 서버 → Redis `chat:room:{roomId}`로 발행
4. 모든 인스턴스 → 구독자가 `/topic/chat/{roomId}`로 브로드캐스트

**경기 이벤트 알림 플로우**
1. 입력: 배치가 커밋 확정한 `MatchEvent`
2. 라우팅: 해당 선수를 보유한 채팅방 목록 조회 (`AlertRoutingRepository`)
3. 처리: ALERT 메시지 저장 → Redis 발행 → 모든 인스턴스 브로드캐스트

**실제 메시지 전달 흐름**

<img src="https://github.com/user-attachments/assets/70b5efdb-2946-4c45-9125-d55c52dbfde4"
     width="720" alt="메시지 전달 흐름 다이어그램" />

### 2.4 구현 코드

**채널 ↔ 토픽 매핑 (일관성 유지의 핵심)**
```java
// ChatChannels.java
public static String roomChannel(UUID roomId) {
    return "chat:room:" + roomId;
}

public static String toTopic(String channel) {
    return channel.replace("chat:room:", "/topic/chat/");
}
```

**발행 (항상 Redis 경유)**
```java
// ChatRedisPublisher.publishToRoom(roomId, payload)
payload.put("_src", nodeId); // 로그/분석용 힌트
stringRedisTemplate.convertAndSend(
    ChatChannels.roomChannel(roomId), 
    toJson(payload)
);
```

**구독 → STOMP 브로커**
```java
// ChatRedisSubscriber.onMessage(...)
var topic = ChatChannels.toTopic(channel);
messagingTemplate.convertAndSend(topic, payload);
```

**권한 체크**
- SUBSCRIBE: `/topic/chat/{roomId}` 구독 시 멤버십 검사
- SEND: `/app/chat/{roomId}/send` 발신 시 멤버십 검사

---

## 3. 검색 시스템

### 3.1 Elasticsearch 한글 검색 전략

**목표**: 부분 검색과 정확도를 동시에 확보

**전략**:
- 인덱스 단계: n-gram을 섞어 재현율(recall) 향상
- 검색 단계: n-gram을 제거하여 과매칭(over-matching) 방지

### 3.2 인덱스 설계

```json
{
  "properties": {
    "content": {
      "type": "text",
      "analyzer": "ko_index",
      "search_analyzer": "ko_search",
      "term_vector": "with_positions_offsets"
    },
    "createdAt": {
      "type": "date",
      "format": "strict_date_optional_time||epoch_millis"
    }
  },
  "analysis": {
    "filter": {
      "my_ngram": {
        "type": "ngram",
        "min_gram": 2,
        "max_gram": 15
      }
    },
    "analyzer": {
      "ko_index": {
        "type": "custom",
        "tokenizer": "nori_tokenizer",
        "filter": ["nori_readingform", "lowercase", "my_ngram"]
      },
      "ko_search": {
        "type": "custom",
        "tokenizer": "nori_tokenizer",
        "filter": ["nori_readingform", "lowercase"]
      }
    }
  }
}
```

**구성 요소 설명**
- nori + readingform: 활용/표기 변형 정규화
- n-gram(2~15): 짧은 조각 검색(부분 문자열) 대응
- term_vector: 하이라이트 품질 개선
- 정렬: `createdAt desc`, `id desc`로 커서 페이징 안정화

---

## 4. 주요 구현 파일

**채팅 메시지 버스**
- `domain/chat/bus/ChatRedisPublisher.java` - Redis 메시지 발행
- `domain/chat/bus/ChatRedisSubscriber.java` - Redis 메시지 구독
- `domain/chat/bus/ChatChannels.java` - 채널/토픽 매핑 유틸

**알림 시스템**
- `domain/chat/service/impl/ChatNotificationServiceImpl.java` - 알림 저장/전파
- `domain/chat/repository/AlertRoutingRepository.java` - 선수/경기 → 방 라우팅

**WebSocket 설정**
- `global/.../UnifiedWebSocketConfig.java` - STOMP·권한 체크

**검색 연계**
- `ChatMessageCreatedEvent` AFTER_COMMIT 리스너

---

## 5. 개선 방향

### 5.1 단기 개선 과제

**1. ES 매핑 최적화**
- 현재: 한국어 부분검색은 잘 되지만, 인덱스가 빠르게 증가하는 단점
- 개선방향: content에 keyword 서브필드만 유지하고 불필요한 서브필드 제거

**2. 메시지 아카이빙 전략**
- 현재: 운영 테이블이 계속 커져 히스토리/읽음 쿼리 성능 저하 우려
- 개선방향: 180일 이상 메시지를 별도 테이블로 이관, 기본 조회는 운영 테이블만 대상

**3. 모니터링 대시보드 구축**
- 현재: 장애 징후를 로그만으로 추적하기에는 피로도가 높음
- 개선방향: Kibana 도입으로 인덱스 크기/검색 지연 시각화

### 5.2 장기 발전 방향

- 메시지 압축: 오래된 메시지의 스토리지 효율성 개선
- 캐시 전략: 자주 조회되는 채팅방의 최근 메시지 캐싱
- 샤딩 고려: 대용량 트래픽 대비 데이터베이스 분산 전략 수립

---

"항상 같은 경로"라는 설계 원칙으로 다중 인스턴스 환경에서도 안정적인 실시간 통신을 구현했습니다.
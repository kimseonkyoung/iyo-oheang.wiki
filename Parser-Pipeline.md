# Parser-Pipeline Design

Kakao Skill 요청(raw JSON)을 내부 Command로 변환하는 파이프라인 설계 문서입니다.

## 1. Pipeline Stages

```text
rawJson → Decode → Normalize → [Hook] → Parse → Command
```

### 1) Decode
* **역할**: JSON 문자열에서 핵심 필드(사용자, 발화, 옵션 등)를 추출하여 내부 요청 객체 생성
* **실패 시**: 도움말 또는 에러 안내 등 사용자 친화적 기본 응답으로 회수

### 2) Normalize
* **역할**: 공백, 대소문자, 별칭 등 형태가 다른 입력을 동일한 규격으로 교정
* **목적**: 멱등성 보장 및 파싱/라우팅을 위한 기준 입력값 안정화

### 3) Parse
* **역할**: 정규화된 입력을 바탕으로 명령 타입과 인자가 포함된 Command 객체 생성
* **실패 시**: UNKNOWN 또는 도움말 Command로 할당

---

## 2. Hook Insertion Points (Concept)



### IdempotencyGuard
* **위치**: Normalize 이후, Parse 이전
* **목적**: 정규화된 입력을 기준으로 동일 의미 요청에 대한 중복 판정 수행
* **비고**: V0 미구현 (인터페이스 위치만 확보)

### RateLimit
* **위치**: Parse 이후, UseCase 이전
* **목적**: Command 타입별로 차등화된 제한 정책 적용
* **비고**: V0 미구현 (인터페이스 위치만 확보)

### Async Post-Commit
* **위치**: UseCase 커밋 이후
* **목적**: 데이터 정합성 반영 후 후속 전송 및 연출 수행 (락 점유 최소화)
* **비고**: V0 미구현 (단일 응답 반환). 전송 채널은 별도 정책에 따름

---

## 3. Test Strategy

### Decode
* 필드 누락, 잘못된 JSON 형식, 빈 문자열 입력 검증

### Normalize
* 공백 및 줄바꿈 제거, 별칭(Alias) 처리, 대소문자 일관성 검증

### Parse
* 알 수 없는 명령, 인자 부족, 멘션(Mention) 데이터 파싱 검증

---

## 4. Notes

* **정책 관리**: Hook 관련 상세 파라미터(Key 구성, TTL, 제한값 등)는 `docs_private/`에서 관리함
* **참조**: 카카오 스킬 가이드는 원문 복사 없이 요약 및 링크 형태로만 유지함


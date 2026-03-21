# Parser-Pipeline Design

Kakao Skill 요청(raw JSON)을 내부 Command로 변환하는 파이프라인 설계 문서입니다.

## Pipeline Stages

```text
rawJson → Decode → Normalize → Parse → [Idempotency] → [RateLimit] → [DbGate] → UseCase
```
## 1) Decode
- 역할: rawJson에서 게임 처리에 필요한 최소 필드를 추출해 내부 요청 객체로 만든다.
- 의도: 외부 JSON 구조 변화/필드 누락이 있어도 내부 파이프라인을 보호한다.
- 실패 시 원칙: 예외를 밖으로 던지지 않고 “기본 응답(도움말/에러 안내)”으로 회수한다.

## 2) Normalize
- 역할: 형태가 다른 입력을 동일한 의미로 수렴시킨다. (공백/대소문자/별칭 등)
- 의도:
  - 같은 의미의 입력을 같은 결과로 처리하기 위한 기준 문자열을 만든다.
  - 멱등성/파싱/라우팅의 입력을 안정화한다.

## 3) Parse
- 역할: 정규화된 입력을 Command로 변환한다. (CommandType + 인자)
- 의도: 이후 UseCase는 문자열 처리 대신 “명령 객체”만 보면 되게 만든다.
- 실패 시 원칙: UNKNOWN 또는 HELP 계열로 안전하게 떨어뜨린다.

---

# Hook Insertion Points (Concept Only)

- Hook은 “위치 + 역할”만 정의한다.  
- 키 구성/TTL/윈도우/제한값/저장소 같은 운영 파라미터는 `docs_private/`에서 관리한다.

## Hook: IdempotencyGuard
- 위치: Parse 이후, UseCase 이전
- 이유: CommandType을 포함한 키 기반으로 Strong Idem(requestId 60초) 및
          Debounce(commandType 1초) 적용을 위해서

## Hook: RateLimit
- 위치: Parse 이후, UseCase 이전
- 이유: CommandType 기준으로 명령별 차등 제한을 적용하기 위해서
- V0 상태: 미구현(인터페이스 위치만 확보)

## Hook: Async Post-Commit
- 위치: UseCase 커밋 이후
- 이유: 정합성 반영 후에만 후속 전송/연출을 수행하여 락 점유를 최소화하기 위해서
- V0 상태: 미구현(단일 응답만 반환). 구체 전송 채널(콜백/인박스 등)은 별도 정책에서 결정.

---

# Test Perspective

## Decode
- 깨진 JSON / 필드 누락 / 빈 문자열 입력에서도 500이 아닌 “기본 응답”으로 회수되는지

## Normalize
- 공백/줄바꿈/대소문자/별칭이 동일한 기준 문자열로 수렴하는지

## Parse
- 정상 명령: CommandType과 인자 추출이 정확한지
- 비정상 명령: UNKNOWN/HELP로 안전하게 떨어지는지

---

# Excluded (Private)
- 멱등성 키/윈도우/TTL/저장소
- RateLimit 제한값/정책표
- 예외 분기표
- 샘플 payload 전문  
→ `docs_private/`

---

# External Reference
- Kakao Skill Guide: 요약만 유지하며 원문 복붙은 금지한다. (링크만 참조용)
- https://kakaobusiness.gitbook.io/main/tool/chatbot/skill_guide

---

# V0 Implementation Scope (DoD)
- Controller는 rawJson과 requestId를 받아 Facade로 위임한다.
- Facade는 Decode → Normalize → Parse 흐름을 오케스트레이션한다.
- Parse 결과는 Command(CommandType + args)로 표현되며, UNKNOWN/HELP로 안전하게 폴백된다.
- Hook(IdempotencyGuard/RateLimit/Async Post-Commit)은 인터페이스/위치만 확보하고 기본 구현은 No-Op로 둔다.
- 모든 실패 케이스는 예외 전파 대신 “기본 응답”으로 회수되어 응답 포맷 계약을 깨지 않는다.

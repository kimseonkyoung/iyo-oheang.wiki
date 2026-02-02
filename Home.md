# OHAENG(五行戰記) Wiki

V0 설계 문서 모음. Repo docs와 중복 없이 **상세 개념/설계**를 다룹니다.

## 📖 목차

### Core
- [[Parser-Pipeline]] - Decode/Normalize/Parse + Hook 삽입 위치
- [[Domain-Rules]] - 오행 상성, 강화, 리롤, DOWN, PvP 규칙(개념)

### Infrastructure
- [[Locking-Strategy]] - NOWAIT, 데드락 방지, 락 순서(개념)
- [[Idempotency]] - 멱등성 가드 훅(개념, V1+)

### Features
- [[Raid-Spec]] - 레이드 정책(GLOBAL_1) & 상태 흐름(개념)
- [[Logging]] - 로깅 원칙(민감정보 금지/마스킹/요약)(개념)

## ⚠️ 정책
- **밸런스 수치/운영 파라미터**(확률표, 키 구성 상세, TTL/윈도우, 제한값, 재시도 간격, 토큰/URL/DB 정보)는 **작성 금지** → `docs_private/`
- 외부 문서(카카오 등)는 **요약 + 링크만**(원문 복붙 금지)
- Repo docs와 내용 **중복 금지**
- 확정되지 않은 내용은 **TBD**로 표시

# APEX GRID RACING V4.0 — UI 정리 및 랩 설정 동기화

## 화면 변경
- 홈 화면 통계 배너 제거
- 방 화면의 중복 GAME MODE 카드를 제거
- APEX GRID RACING 브랜드 적용

## 랩 수 동기화
- `set-laps` 메시지를 추가했습니다.
- 방장은 대기실에서 1~20랩을 설정할 수 있습니다.
- 서버는 저장 후 `room-state`를 모든 참가자에게 전송합니다.

# MISTWOOD ONLINE V3.9 — RACE HUB UI

## 현재 모드 패널
- 온라인 서킷 레이스 모드 표시
- 서버가 전달한 트랙 이름과 난이도/도로 폭 표시
- 월드 환경 테마 이름과 간단 설명 표시
- 설정된 랩 수 표시
- 현재 레이서 인원과 최대 정원 표시
- 대기실 / 경기 진행 / 결과 상태 표시
- 기존 방장 설정과 참가자 동기화 흐름 유지

## 홈 화면 리브랜딩
- Forest Drive 문구 제거 및 Online Circuit Championship으로 제목 변경
- MISTWOOD RACING / WORLD CIRCUIT TOUR 메인 비주얼
- 10개 서킷, 4개 월드 환경, 15대 차량, 8명 그리드 통계
- 라이브 패독 / 공개 방 / 서킷 및 월드 선택 / 레이스 엔지니어링 / 차량 차고 순서로 섹션 정리

## 호환성
- `server.js`, `tracks.json`, `vehicles.json`, `package.json`, `render.yaml`은 V3.8 원본 그대로 유지
- 기존 WebSocket 메시지 형식 변경 없음
- 기존 `room-state`의 `mapId`, `themeId`, `lapsToWin`, `players`, `spectatorCount`를 사용

# APEX GRID RACING V4.0

## 업데이트
- 홈 화면의 통계 배너(10 TECHNICAL CIRCUITS 등이 있는 줄)를 제거했습니다.
- 방 화면에서 GAME MODE 카드를 제거하고 서킷, 월드 환경, 랩 수, 참가 인원만 표시합니다.
- MISTWOOD 명칭을 APEX GRID RACING으로 변경했습니다.
- 방장이 랩 수(1~20랩)를 바꾸면 서버가 즉시 저장하고 모든 참가자에게 room-state로 동기화합니다.
- 새 방의 기본 랩 수를 명시적으로 3랩으로 초기화합니다.

## GitHub 적용
기존 저장소의 `index.html`과 `server.js`를 모두 교체하고 Commit changes를 누르세요. 다른 JSON 및 배포 파일은 그대로 둡니다.

## Render
Build Command: `npm install`
Start Command: `npm start`
Health Check Path: `/healthz`

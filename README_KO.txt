# APEX GRID RACING V4.1

온라인 서킷 레이싱 게임입니다. 10개 트랙, 4개 월드 테마, 다수 차량과 관전 기능을 유지하며, V4.1에서 스로틀 해제 후 감속을 완만하게 하고 고속 후방 카메라 움직임을 안정화했습니다.

## 친구 모드
- 그랑프리: 기존 개인 서킷 레이스
- 타임 어택: 차량 충돌·슬립스트림 없이 최고 랩타임으로 경쟁
- 팀 챔피언십: RED / BLUE 팀의 개인 순위 점수를 합산

방장이 대기실에서 모드를 선택합니다. 팀 챔피언십은 최소 2명의 레이서가 필요합니다.

## 배포
Render Web Service:
- Build Command: `npm install`
- Start Command: `npm start`
- Health Check Path: `/healthz`

기존 저장소를 업데이트한다면 `index.html`과 `server.js`를 교체합니다. `tracks.json`과 `vehicles.json`은 유지합니다.

# APEX GRID RACING V4.3.2 설치 안내

## 기존 GitHub 저장소 사용

이번 수정은 기존 서버 프로토콜과 서버 코드를 변경하지 않습니다. 기존 저장소에서는 `index.html`만 교체하면 됩니다.

1. `APEX_GRID_RACING_V4_3_2_index.html` 또는 ZIP 안의 `index.html`을 다운로드합니다.
2. GitHub 저장소 루트의 기존 `index.html`을 교체합니다.
3. 파일 이름은 반드시 `index.html`로 유지합니다.
4. Commit changes 후 Render 자동 배포가 끝나면 브라우저에서 Ctrl+F5로 새로고침합니다.

전체 프로젝트 ZIP에는 `server.js`, `tracks.json`, `vehicles.json`, `package.json`, `render.yaml`도 포함되어 있습니다. 기존 저장소의 다른 파일은 이번 UI 수정만 적용할 때 교체할 필요가 없습니다.

## 변경 사항

- 경기 모드는 이제 홈 화면의 `레이스 설정`에서 방을 만들기 전에 선택합니다.
- 방장에게는 대기실에서도 같은 선택 메뉴가 표시되며, 대기실에서 바꾸면 서버로 즉시 동기화됩니다.
- 참가자 화면의 `현재 경기 모드` 패널에는 서버가 알려준 실제 모드명이 표시됩니다.

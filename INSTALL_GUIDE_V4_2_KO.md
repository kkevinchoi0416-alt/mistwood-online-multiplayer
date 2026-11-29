# APEX GRID RACING V4.2 설치 안내

## 기존 GitHub 저장소 업데이트
1. 아래 세 파일을 기존 저장소 최상위(루트)에 교체 업로드합니다.
   - `index.html`
   - `server.js`
   - `vehicles.json`
2. 파일 이름을 괄호나 번호 없이 정확하게 유지합니다.
3. `Commit changes`를 누릅니다.
4. Render 자동 배포가 완료될 때까지 기다립니다.
5. 게임을 열고 `Ctrl + F5`로 캐시를 새로고침합니다.

## 변경하지 않아도 되는 파일
- `tracks.json`
- `package.json`
- `render.yaml`
- `.gitignore`

## Render 설정
- Runtime: Node
- Build Command: `npm install`
- Start Command: `npm start`
- Root Directory: 비워 둠
- Health Check Path: `/healthz`

## 테스트 권장 순서
1. 차량 전시장에서 여러 차종을 선택하고 외곽 충돌 가이드를 확인합니다.
2. 직선에서 가속한 뒤 스로틀을 놓아 감속 정도를 확인합니다.
3. 저속과 고속에서 같은 조향 입력을 비교합니다. 고속에서는 회전 반경이 커져야 합니다.
4. 브레이크로 속도를 줄인 뒤 같은 코너에 진입해 회전이 쉬워지는지 확인합니다.
5. 친구 한 명과 접속해 차량 충돌과 위치 동기화를 확인합니다.

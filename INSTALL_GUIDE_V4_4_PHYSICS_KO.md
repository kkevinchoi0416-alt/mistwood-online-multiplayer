# APEX GRID RACING V4.4 설치 안내

## GitHub 기존 저장소 업데이트
다음 3개 파일을 저장소 루트에서 교체합니다.
1. `index.html`
2. `server.js`
3. `vehicles.json`

파일 이름은 정확히 위와 같아야 합니다. `tracks.json`, `package.json`, `render.yaml`은 기존 파일을 유지해도 됩니다.

## Render
- Build Command: `npm install`
- Start Command: `npm start`
- Root Directory: 비워 둡니다.
- Health Check Path: `/healthz`

Commit changes 후 Render 배포가 끝나면 브라우저에서 `Ctrl + F5`로 새로고침합니다.

## 신규 물리 데이터 수정
`vehicles.json`에서 차량별 다음 값을 변경할 수 있습니다.
- `massKg`: 차량 질량(kg)
- `frontalArea`: 전면 면적(m²)
- `dragCoefficient`: 공기저항계수(Cd)
- `downforceCoefficient`: 다운포스계수(Cl)
- `cgHeight`: 무게중심 높이(m)
- `frontWeightRatio`: 정적 앞축 하중 비율(0~1)
- `trackWidth`: 좌우 바퀴 중심 간 거리(m)
- `tireLoadSensitivity`: 타이어 하중 민감도

차량 데이터를 바꾸면 `index.html` 안의 `VEHICLES` 데이터도 동일하게 맞춰야 합니다. V4.4 배포 파일에는 두 데이터가 이미 동기화되어 있습니다.

# APEX GRID RACING V4.4 — 타이어·하중 이동·공기역학 업데이트

## 이번 업데이트의 핵심
V4.3.2의 기존 서버 권한 주행 구조를 유지하면서 요청한 3가지 물리를 서버의 30Hz 주행 계산에 통합했습니다.

### 1. 타이어 마찰원 (Friction Circle)
- 타이어의 종방향 힘(가속·제동)과 횡방향 힘(코너링)이 같은 접지력 한계를 공유합니다.
- 사용 가능한 접지력을 넘으면 두 방향의 힘을 함께 비율 조정합니다.
- 따라서 코너에서 풀 브레이크/풀 스로틀을 사용하면 코너링 여유가 줄어들고, 감속하면 더 큰 횡력을 사용할 수 있습니다.
- 잔디와 흙 노면은 기존보다 낮은 마찰계수를 사용합니다.

개념식:

`sqrt(longitudinalAcceleration² + lateralAcceleration²) <= tireGrip × (gravity + downforce) × surfaceGrip`

### 2. 무게 이동 (Weight Transfer)
- 가속 시 앞축 하중이 줄고 뒷축 하중이 증가합니다.
- 제동 시 앞축 하중이 증가하고 뒷축 하중이 줄어듭니다.
- 코너링 횡가속도와 차폭을 이용해 좌우 하중 이동에 따른 타이어 하중 민감도를 반영합니다.
- 앞축 하중이 줄어드는 가속 상황에서는 조향 반응이 조금 둔해져 언더스티어 성향이 강해집니다.
- 서버에서 차체 피치/롤을 함께 계산해 브라우저 차량 모델에 보간 표시합니다.

개념식:

`longitudinal load transfer ratio = longitudinal acceleration × CG height / (wheelbase × gravity)`

`lateral load transfer ratio = lateral acceleration × CG height / (track width × gravity)`

### 3. 공기역학 (Aerodynamics)
- 차량별 질량, 전면 면적, 항력계수(Cd), 다운포스 계수(Cl)를 사용합니다.
- 공기저항은 속도의 제곱에 비례해 주행 속도를 낮춥니다.
- 다운포스는 속도가 높을수록 커지며 타이어의 사용 가능 수직하중을 증가시킵니다.
- 차량별 차체 형상에 맞춰 서로 다른 공기저항과 다운포스 특성을 부여했습니다.

개념식:

`aero drag = 0.5 × air density × Cd × frontal area × speed²`

`downforce = 0.5 × air density × Cl × frontal area × speed²`

## 차량별 물리 데이터
`vehicles.json`과 `index.html`의 차량 데이터 15종에 아래 값을 추가/동기화했습니다.
- `massKg`
- `frontalArea`
- `dragCoefficient`
- `downforceCoefficient`
- `cgHeight`
- `frontWeightRatio`
- `trackWidth`
- `tireLoadSensitivity`

기존 `wheelbase`, `tireGrip`, `maxSteerAngle`, `scale` 데이터는 유지하고 새 계산에 함께 사용합니다.

## 기존 기능 호환
- 그랑프리, 타임 어택, 팀 챔피언십 유지
- 10개 트랙과 4개 월드 테마 유지
- 랩 수 동기화, 부스트, 슬립스트림, 충돌 OBB 유지
- 주행 권한은 서버에 유지하고, 클라이언트는 서버가 보낸 피치/롤을 시각적으로 보간합니다.
- 기존 월드/트랙 파일과 Render 설정은 변경하지 않았습니다.

## 테스트 결과
- 서버 및 브라우저 JavaScript 문법 검사 통과
- JSON 데이터 15종 검사 통과
- 로컬 WebSocket 레이스를 실행해 가속 → 코너링 → 브레이크+코너링 → 코스팅 시나리오 검사
- 물리 스냅샷에서 속도, 피치, 롤, 타이어 사용률, 다운포스, 앞축 하중 비율이 모두 유한한 값인지 확인
- 가속 구간에서 앞축 하중 비율이 감소하고, 제동 구간에서 증가하는지 확인

로컬 실시간 테스트 예시(스포츠 쿠페 1대):
- 가속 구간 평균 앞축 하중 비율: 약 0.36
- 브레이크+코너링 구간 평균 앞축 하중 비율: 약 0.60
- 가속 피치와 코너링 롤이 서버 스냅샷에 반영됨

이 수치는 게임 밸런스용 시뮬레이션 값이며 실제 자동차 인증 물리 모델이나 제조사 실측값은 아닙니다.

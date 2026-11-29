# APEX GRID RACING V4.2 — 학생용 코드 안내서

## 1. 주행 물리 위치
- `server.js`의 `DEFAULT_TUNE`: 기본 튜닝값을 정합니다.
- `server.js`의 주행 물리 루프: 가속, 브레이크, 굴림 저항, 조향, 타이어 접지 한계를 30Hz로 계산합니다.
- `vehicles.json`: 차량별 `wheelbase`, `maxSteerAngle`, `tireGrip`을 설정합니다.
- `index.html`의 차량 계기판: 서버가 보낸 속도/조향 정보를 표시합니다.

## 2. 속도와 코너링
차량이 코너를 돌 때 필요한 횡가속도는 대략 다음 관계를 가집니다.

`a = v² / r`

- `v`: 차량 속도
- `r`: 회전 반경
- `a`: 횡가속도

속도가 2배가 되면 같은 회전 반경을 유지하기 위해 필요한 횡가속도는 4배가 됩니다. 타이어가 낼 수 있는 접지력에는 한계가 있으므로, 고속에서 그 한계를 넘으면 서버가 회전률을 제한해 언더스티어를 표현합니다.

`server.js`는 단순한 순간 회전이 아니라 다음 요소를 사용합니다.
- `wheelbase`: 앞바퀴와 뒷바퀴 축 사이 거리
- `maxSteerAngle`: 바퀴가 꺾일 수 있는 최대 각도
- `tireGrip`: 차종별 타이어 접지 특성
- `surfaceLateralGrip`: 도로/잔디/흙 노면의 횡접지력
- `tune.grip`: 방장이 설정하는 공통 접지력 튜닝

## 3. 스로틀 해제와 브레이크
- 스로틀과 브레이크를 모두 놓으면 `coastDrag`가 적용됩니다.
- 기본값은 `0.055`입니다. 값을 낮추면 페달을 놓았을 때 속도가 더 오래 유지됩니다.
- 브레이크를 누르면 별도의 강한 감속 계산이 적용됩니다.

## 4. 차량 디자인 위치
- `index.html`의 `buildSelectableVehicle(vehicle)`에서 3D 차체, 유리, 램프, 휠, 펜더, 디퓨저를 생성합니다.
- 차종별 기본 길이/폭/높이와 바퀴 위치는 `dimensions` 객체에서 설정합니다.
- 공통 외장 디테일은 `APEX GRID 프리미엄 외장 디테일` 블록에서 추가합니다.
- 휠 스포크는 `THREE.InstancedMesh`로 묶어 성능을 관리합니다.

## 5. 충돌 범위
- `vehicles.json`의 `collisionLength`, `collisionWidth`는 차종별 충돌 외곽을 지정합니다.
- 서버 `getVehicleHitbox()`는 차량 크기의 98%를 회전 사각형(OBB)으로 사용합니다.
- 클라이언트는 모델 생성 뒤 `THREE.Box3().setFromObject(group)`로 시각적 길이와 폭을 측정합니다.
- 측정한 모델이 충돌 범위보다 크면 브라우저 콘솔에 `[APEX] ... visual envelope exceeds server hitbox` 경고가 나옵니다.
- 쇼룸의 초록색 가이드는 서버 OBB 크기를 보여줍니다.

## 6. 주의
충돌은 차량 위에서 내려다본 길이/폭 중심의 2D OBB 방식입니다. 차량 높이, 차체 표면 모양, 부품별 메시 충돌까지 계산하는 3D 정밀 충돌 시스템은 아닙니다.

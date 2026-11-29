# V4.1 설치 안내

기존 GitHub 저장소의 최상위 디렉터리에서 다음 두 파일을 교체하세요.

1. `index.html`
2. `server.js`

두 파일 이름은 정확하게 유지하고 괄호나 버전 번호를 붙이지 마세요. `tracks.json`과 `vehicles.json`은 기존 파일을 그대로 유지합니다. `package.json`도 기존 저장소에 그대로 둘 수 있습니다. ZIP 전체를 새 저장소에 올리는 경우에는 압축을 풀고 파일들을 저장소 최상위에 올리세요.

Render 설정은 기존대로 유지합니다.
- Build Command: `npm install`
- Start Command: `npm start`
- Health Check Path: `/healthz`

커밋과 Render 배포가 끝나면 브라우저에서 `Ctrl + F5`로 새로고침하세요.

## 모드 사용법
- 방을 만든 다음 대기실의 **친구 모드**에서 그랑프리, 타임 어택, 팀 챔피언십 중 하나를 선택합니다.
- 모드 선택은 방장만 할 수 있고 레이스 중에는 잠깁니다.
- 팀 챔피언십은 최소 2명의 레이서가 필요합니다. 참가자는 RED / BLUE로 자동 배정됩니다.

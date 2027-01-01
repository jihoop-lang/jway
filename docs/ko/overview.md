# Overview에서 창 배치하기

지금 쓰는 데스크톱의 창 하나에 작은 Wayland 데스크톱을 띄워 보세요.
아래 시계, 팔레트, 메모장은 각각 별도 프로세스로 실행됩니다. **Overview**에서
창을 찾거나 옮기는 동안에도 초침이 움직입니다.

![작업 공간 1의 시계와 팔레트, 작업 공간 2의 메모장과 비어 있는 작업 공간 3](@/overview.png)

## 시작하기

Vulkan 드라이버와 `libxkbcommon.so.0`이 있는 Linux Wayland 세션이 필요합니다.
GPU가 없어도 Mesa lavapipe로 실행할 수 있습니다.
[jway-overview 압축 파일](https://github.com/jihoop-lang/jway/releases/tag/v1.1.0)을
받았다면 `assets`와 `bin`을 같은 디렉터리에 둔 채 `bin/jway-overview`를 실행하세요.

소스에서 빌드하려면 Git과
[Jihoop 0.26.0 이상](https://jihoop-lang.github.io/jihoop/#install)을 준비하고
jway 저장소에서 다음 명령을 실행하세요. 빌드하면 잠금 파일에 고정한 GUI의
Jihoop Gori 글꼴과 라이선스가 `out/overview/assets`에 함께 들어갑니다.

```sh
jihoop -C examples/overview fetch --locked
jihoop build --offline overview
out/overview/bin/jway-overview --version
out/overview/bin/jway-overview
```

버전 명령은 `jway-overview 1.1.0`을 출력합니다. 인자 없이 실행하면
Overview가 먼저 열립니다. **World clock**을 클릭해 작업 공간 1로 들어가세요.
시계판을 클릭하면 UTC와 서울 시간을 오갈 수 있습니다. **Palette**에서 색을
고르고 **Enter**를 누르면 색상 코드가 복사됩니다. **Quick note**에서
**Ctrl+V**로 붙여 넣어 보세요. 메모는 메모리에만 남습니다.

## 창 찾기

**Super+Space**를 누르거나 **Overview** 버튼을 클릭합니다. `note`를 입력해
보세요. 첫 글자를 입력하거나 검색 안내를 클릭하면 제목 자리에 입력란이
나타납니다. 한글 조합을 지원하며 창 제목과 앱 ID를 함께 검색합니다.
대소문자와 유니코드 정규화 방식이 달라도 같은 글자로 인식합니다.

**위아래 화살표**, **Tab**, **Shift+Tab**으로 후보를 고르는 동안 키보드
포커스는 검색창에 머뭅니다. **Enter**를 누르거나 창을 클릭하면 그 앱으로
포커스가 이동합니다. **Ctrl+U**는 검색어를 지우고 **Esc**는 선택을 확정하지
않고 돌아갑니다. 바깥 데스크톱에서 단축키를 먼저 처리한다면 위쪽 번호 탭과
버튼을 이용하세요.

## 창을 나눠 배치하기

1. **Quick note**를 시계 오른쪽 가장자리로 끕니다. 민트색 영역에 놓을 자리와
   새 너비, 높이가 논리 픽셀 단위로 표시됩니다. 옆 창에 얼마나 공간이
   남는지도 볼 수 있습니다.
2. 마우스 버튼을 누른 채 **Esc**를 누릅니다. 두 창이 처음 위치로 돌아갑니다.
   이때까지 앱에는 크기 변경 요청이 가지 않습니다.
3. 다시 끌어다 놓으면 배치가 확정됩니다. 포인터에서 가장 가까운 가장자리에
   따라 왼쪽, 오른쪽, 위, 아래로 나뉩니다. 작업 공간 3에 놓으면 그곳으로
   창을 옮길 수 있습니다.

![시계 옆에 너비 274, 높이 650으로 나눌 자리를 미리 보는 모습](@/overview-drag.png)

앱이 새 크기로 그리는 동안에는 마지막으로 받은 화면을 원래 비율대로
가운데에 표시합니다. 응답이 느린 앱이 있어도 다른 창을 계속 조작할 수
있습니다. 작업 공간 번호를 클릭하면 해당 공간이 열립니다.

| 동작 | 단축키와 조작법 |
| --- | --- |
| Overview 열기 또는 닫기 | Super+Space |
| 작업 공간 전환 | Super+1, Super+2 또는 Super+3 |
| 현재 창이나 선택한 창을 옮기고 함께 이동 | Super+Shift+1, 2 또는 3 |
| 현재 작업 공간의 타일 배치와 자유 배치 전환 | Super+F 또는 Tiled / Floating 버튼 |
| Overview 밖에서 자유 배치 창 이동 | Super를 누른 채 왼쪽 버튼으로 끌기 |
| 자유 배치 창의 오른쪽 아래 모서리로 크기 조절 | Super를 누른 채 오른쪽 버튼으로 끌기 |
| 현재 창이나 선택한 창에 닫기 요청 | Super+Q |
| 화면 갱신 영역 살펴보기 | Super+I |
| 최근 창 배치 일시 정지와 재생 | Super+R |

각 작업 공간은 타일을 나눈 모양과 자유 배치 위치를 따로 기억합니다.
타일 배치로 돌아오면 이전 분할이 복원됩니다. 데스크톱을 닫으면 먼저
각 앱에 닫기를 요청하므로 편집기에서 저장 여부를 물을 수 있습니다.
**Esc**로 데스크톱 닫기를 취소할 수 있습니다. 한 번 더 닫으면 아직
실행 중인 앱과의 연결이 끊어집니다.

## 원하는 앱 실행하기

`--` 뒤에 명령 하나를 넣으면 인자가 각각 그대로 전달됩니다. 예를 들어
PATH에 jterm이 있다면 jway 저장소에서 다음과 같이 실행하세요.

```sh
out/overview/bin/jway-overview --size 1280 800 -- jterm
```

데스크톱이 전용 런타임 디렉터리를 만들고 앱을 실행한 뒤 그 앱의 종료
코드를 반환합니다. 자식 프로세스의 디스플레이 연결을 이곳으로 돌리며
파일 접근 권한은 평소와 같습니다.

앱이 모두 종료되어도 데스크톱을 열어 두려면 `--socket`에 개인용 런타임
디렉터리 안의 새 절대 경로를 지정하세요. `--demo`를 추가하면 예제 앱
세 개도 함께 실행합니다. 첫 번째 터미널에서 다음 명령을 실행하세요.

```sh
out/overview/bin/jway-overview --socket "$XDG_RUNTIME_DIR/jway-lab"
```

다른 터미널에서 앱을 하나씩 실행합니다. 아래 명령은 해당 프로세스에만
디스플레이 설정을 적용합니다.

```sh
env -u WAYLAND_SOCKET WAYLAND_DISPLAY="$XDG_RUNTIME_DIR/jway-lab" jterm
env -u WAYLAND_SOCKET WAYLAND_DISPLAY="$XDG_RUNTIME_DIR/jway-lab" jem --safe-mode
```

예제도 `jway-overview --sample clock`, `--sample palette`, `--sample note`로
하나씩 실행할 수 있습니다. Jihoop으로 실행기를 작성한다면
`jway.launch.environment(arena, entries, runtime, display)`로 자식 프로세스의
환경을 만드세요. `runtime`에는 전용 런타임 디렉터리의 절대 경로를,
`display`에는 그 디렉터리 기준의 소켓 이름이나 절대 경로를 넣습니다.
결과가 null인지 확인한 뒤 명령의 `env`에 대입하세요. 변경하지 않은 환경
항목은 호출자가 제공한 메모리를 함께 사용합니다.

## 프레임 살펴보기

시계가 보이는 상태에서 **Super+I**를 누르세요. 앱이 바꾼 부분이 주황색으로
표시됩니다. 보통은 초침과 깜빡이는 구분 기호 주변만 바뀝니다.
분이 바뀔 때는 시계 전체가 갱신될 수 있습니다.

![표면 ID, 초침 주변의 변경 영역, 직전 버퍼에서 다시 그린 영역을 보여 주는 검사 화면](@/overview-inspect.png)

아래쪽 패널에는 크기와 상태 변경을 기다리는 앱 수, 논리 픽셀 기준 변경
면적, 공유 메모리에서 텍스처로 올린 바이트 수, 포인터 아래 표면 ID와
표면 안의 좌표가 나옵니다. **Prior draw**는 직전 프레임을 지우기
시작해 제출을 마칠 때까지 걸린 시간입니다. **Prior repair**는 해당 출력
버퍼에 다시 그린 물리 픽셀 수입니다. 공간이 넉넉하면 파란색 사각형으로
그 범위도 표시합니다. 화면에서 바뀐 부분이 작아도 이전 프레임의 변경을
반영하려면 재사용하는 버퍼에 더 넓은 영역을 그려야 할 수 있습니다.

**Super+R**을 누르면 최근 최대 180프레임의 배치를 멈춰 놓고 살펴볼 수
있습니다. **좌우 화살표**로 한 프레임씩 이동하고 **Home**과 **End**로
처음과 끝으로 이동합니다. 아래 막대를 끌거나 **Space**로 재생과 일시
정지를 전환하세요. 긴 대기 구간은 줄여서 재생합니다. **Esc**로 실시간
화면에 돌아갑니다. 재생 중에는 기록해 둔 창 위치와 드롭 예정 영역을
표시하며 앱에 입력을 보내지 않습니다.

### 기록 저장하기

```sh
out/overview/bin/jway-overview --trace "$XDG_RUNTIME_DIR/overview.jsonl"
```

종료할 때 보관 중인 프레임을 새 개인 파일에 한 줄당 JSON 객체 하나로
씁니다. 기존 파일을 덮어쓰지 않으므로 매번 새 경로를 지정하세요.
화면 픽셀, 창 제목, 앱 이름, 키 값, 검색어, 클립보드 내용은 기록하지
않습니다. 포인터 위치는 기록합니다.

| 필드 | 의미 |
| --- | --- |
| `frame`, `ms`, `action` | 제출 번호, 보관 중인 첫 프레임부터 지난 밀리초, 합성기의 동작 |
| `desk`, `overview`, `focus`, `target`, `hit` | 작업 공간 번호, Overview 상태, 키보드 포커스, 조작 대상, 포인터 아래 표면. 표면이 없으면 ID는 0 |
| `size`, `pointer`, `damage` | 논리 출력 크기, 포인터 좌표, 장면에서 변경된 영역 |
| `layers` | 그리는 순서대로 나열한 사각형. 각 행은 표면 ID, 최상위 창 ID, 버퍼 프레임, x, y, 너비, 높이 순서 |
| `destination`, `anchor`, `slot` | 유효한 드롭 위치를 미리 볼 때 대상 작업 공간, 이웃 창, 배치 예정 영역의 논리 좌표 |
| `pixels`, `visible`, `repair` | 물리 픽셀 기준 출력 크기, 화면에 보이는 변경 영역, 실제로 다시 그린 영역. 데스크톱 조작부 포함 |
| `upload_bytes`, `render_pixels`, `draw_us`, `pending` | 텍스처 전송 바이트 수, 다시 그린 물리 픽셀 수, 그리기에 걸린 마이크로초, 응답을 기다리는 앱 수 |

사각형은 `[x, y, 너비, 높이]` 형식입니다.
[예제 소스](https://github.com/jihoop-lang/jway/tree/main/examples/overview)는
분할 트리와 입력 규칙을 [서버](server.md)와 분리합니다.
예제의 의존성을 받은 뒤
`jihoop test --offline overview/launch overview/desktop overview/input overview/delayed`를
실행하면 임시 전용 디스플레이에서 조작을 검증할 수 있습니다.

# jway 0.2.0

[사용 설명서](https://jihoop-lang.github.io/jway/ko/) · [English](README.md) · [Jihoop API](mod.jhp) · [Script API](automation.jhps) · [Apache-2.0](LICENSE)

Jihoop으로 작은 Wayland 컴포지터를 만들거나 Linux에서 데스크톱을 띄우지
않고 전용 화면에 실제 Wayland 클라이언트를 실행할 수 있습니다. 기본 서버는
x86-64와 AArch64용 정적 실행 파일입니다. Jihoop의 유닉스 소켓, 공유 메모리,
파일 디스크립터 전달 기능을 사용합니다. C 컴파일러, libwayland, wlroots,
GPU, 데스크톱 세션은 필요하지 않습니다.

선택 기능인 [Vulkan 컴포지터](docs/ko/vulkan.md)는 헤드리스, 다른 Wayland
화면 안의 창, [DRM/KMS 모니터](docs/ko/kms.md)에서 실행할 수 있습니다. 그래픽은 독립적인
`canvas` 패키지가 담당합니다. 전체 gui로 데스크톱을 만들 때도 같은
합성 코드를 쓸 수 있습니다.

## 실행해 보기

`jpm install jway --tag v0.2.0`은 GitHub 릴리스에서 헤드리스 컴포지터를 받거나
jbuild로 빌드합니다. Wayland 서버가 필요할 때 따로 설치하세요.
jterm 같은 프로그램은 화면 테스트에서만 jway를 사용합니다.
`jway --version`으로 설치한 컴포지터의 버전을 확인하세요.

Vulkan이나 DRM/KMS를 쓰려면 [v0.2.0](https://github.com/jihoop-lang/jway/releases/tag/v0.2.0)에서
별도 `jway-vulkan` 압축 파일과 짝이 맞는 `.sha256` 파일을 받으세요.
파일 검증과 장치 선택 방법은 [Vulkan 안내서](docs/ko/vulkan.md)에 있습니다.

이웃한 `jihoop`, `jihoop-script`, `jbuild` 저장소의 현재 코드를 빌드한 뒤
작업 공간 루트에서 다음 명령을 실행하세요. [GUI 예제](examples/hello.jhps)에는
이웃한 `gui` 저장소와 Vulkan 드라이버도 필요합니다. jbuild는
[toolchain](toolchain/jihoop.jihoop)에 고정한 Jihoop 0.18.1을 씁니다.
이미 빌드한 0.18.1이 있으면 `JIHOOP`에 컴파일러의 절대 경로를 지정하고
toolchain을 받는 단계는 건너뛰어도 됩니다. 마지막 세 명령으로 선택 기능인
Vulkan 컴포지터를 실행합니다.

```sh
export PATH="$PWD/jbuild/out:$PWD/jihoop-script/out:$PWD/jihoop/out:$PATH"
(cd jway/toolchain && jihoop fetch --local jihoop ../../jihoop)
jbuild -C jway build
jbuild -C gui build
export JWAY="$PWD/jway/out/jway"
"$JWAY" --version
export JIHOOP_GUI_ASSETS="$PWD/gui/assets"
jihoop-script run --offline jway/examples/hello.jhps -- "$PWD/gui/out/hello" jway/out/hello.bmp
jbuild -C jway build vulkan
jway/out/jway-vulkan --device
jihoop-script run --offline jway/examples/hello.jhps -- "$PWD/gui/out/hello" jway/out/vulkan.bmp --vulkan
```

첫 프레임이 도착하면 테마와 창 크기를 바꾸고 제목 표시줄을 끈 다음
960×640 화면 전체를 BMP로 저장합니다. `jbuild -C jway test example/hello`는
같은 스크립트를 독립 실행 파일로도 빌드하고 `PATH`를 비운 채 실행한 뒤
두 캡처를 비교합니다.

## Vulkan으로 합성하기

`jway-vulkan --device`로 선택된 장치를 확인하세요. GPU 드라이버와
Mesa lavapipe 모두 사용할 수 있습니다. `way.session(body, vulkan=true)`는
`JWAY_VULKAN` 또는 `$JWAY-vulkan`을 실행합니다. 콜백 안에서는
`way.renderer(d)`로 장치 이름을 읽습니다. 기본 `jway`는 CPU에서 합성합니다.

Wayland 데스크톱에서는 위 빌드를 마친 뒤 [실행 스크립트](examples/nested.jhps)를
`jihoop-script run --offline jway/examples/nested.jhps -- "$PWD/gui/out/hello"`로
실행해 보세요. 여러 앱을 같은 소켓에 연결하려면
`jway/out/jway-vulkan --nested /absolute/private/socket 1280 800`을 실행하세요.
[Vulkan 안내서](docs/ko/vulkan.md)에서
앱을 실행하는 법, 배경과 오버레이를 추가하는 법, 경량 canvas와 전체 gui를
선택하는 법을 설명합니다. [예제](examples/vulkan/main.jhp)와
[중첩 화면 이벤트 루프](examples/vulkan/nested.jhp)도 참고하세요.

## 모니터에 직접 출력하기

`jway/out/jway-vulkan --outputs /dev/dri/card1`은 모드 변경을 요청하지 않고
커널이 보관한 커넥터 목록을 조회합니다. 실행기가 열어 둔 카드나 리스는
`--outputs-fd 7`로 조회하세요. `--device /dev/dri/card1`로 해당 카드에서 선택할 Vulkan 장치를
확인합니다. 전용 카드나 DRM 리스에서 `--kms` 또는 `--kms-fd`를 사용하고
`--input`으로 키보드와 마우스를 지정하세요. 권한과 실행, 종료 방법은
[KMS 안내서](docs/ko/kms.md)를 참고하세요.

`--zero-copy`를 붙이면 Vulkan이 선형 XR24 또는 알파를 미리 곱한 AR24
DMA-BUF를 직접 읽습니다. KMS에서는 표시할 버퍼 두 개에 번갈아 직접
그릴 수 있어야 이 옵션을 쓸 수 있습니다. 공유 메모리 창도 함께 표시됩니다.
전용 Vulkan 세션은 `way.session(body, zero_copy=true)`로 엽니다.
`way.info(w).direct`로 직접 읽는 이미지인지, `.snapshot`으로 서버에
CPU용 픽셀도 있는지 확인할 수 있습니다.

## Script 세션

사용할 패키지의 `jihoop.jihoop`에 `dep jway path "../jway"`를 추가하세요.
`JWAY`에 `out/jway`의 절대 경로를 지정하거나 `PATH`에 `jway`를 두세요.
이 예제는 Wayland 앱의 경로를 첫 번째 인자로 받습니다.

```text
import "@jway/automation.jhps" as way

way.session(fn(d) {
    let app = way.launch(d, [args[0]])
    let w = way.window(d, app=app)
    let frame = way.resize(w, 773, 491)
    assert(frame.width == 773 && frame.height == 491)
    way.screenshot(d, "output.bmp")
    way.request_close(w)
    assert(way.wait(app) == 0)
})
```

`session`은 전용 런타임 디렉터리를 만들고 컴포지터에 별도 제어 소켓을
전달합니다. 클라이언트에는 Wayland 소켓만 보입니다. `launch`에는 인자
목록을 넘기고 필요하면 `vars`와 `directory`를 지정할 수 있습니다. 전용 소켓에
맞게 `XDG_RUNTIME_DIR`과 `WAYLAND_DISPLAY`를 설정하고 상속된 데스크톱과
입력기 연결 설정을 지웁니다. 0.1.1부터는 `launch`가 `JIHOOP_GUI_BACKEND`를
그대로 두므로 클라이언트가 백엔드를 직접 선택할 수 있습니다.
설정 파일을 쓰는 앱에는 `vars`로 임시 `HOME`을 지정하세요. 콜백에서
반환하거나 예외가 나면 화면을 닫고 남은 직계 자식 프로세스를 회수하며
소켓을 지웁니다.

| 동작 | 설명 |
| --- | --- |
| `window(d, title="", app=null, timeout=5000)` | 정확한 제목이나 연결한 프로세스 ID로 화면에 나타난 최상위 창을 기다립니다. 두 조건을 함께 써도 됩니다. |
| `info(w, after=0, width=0, height=0, timeout=4000)` | 지정한 번호보다 새로운 프레임을 기다립니다. 논리 크기를 조건으로 줄 수 있고 위치, 크기, 프레임 번호, PID, 포커스, 배율, 전체 화면과 DMA-BUF 상태를 확인할 수 있습니다. |
| `sync(w)`, `wait_pixels(w, predicate)` | pong으로 이벤트 처리를 확인합니다. 비동기 그리기가 끝날 때까지 기다리려면 픽셀 조건을 지정하세요. 제한 시간 단위는 밀리초입니다. |
| `focus(w)`, `blur(w)`, `move(w,x,y)`, `resize(w,width,height)`, `fullscreen(w,true)` | 창을 앞으로 가져오거나 포커스를 해제하고 위치와 크기를 바꿉니다. 전체 화면 크기가 반영될 때까지 `info`로 기다릴 수 있습니다. |
| `key(w,"Ctrl+Shift+c")`, `key_down`, `key_up`, `raw_key` | 포커스가 있는 창에 단축키나 개별 Linux 키 이벤트를 보냅니다. 미국식 키맵은 클라이언트의 XKB 데이터를 씁니다. |
| `type_text(w,"hello 한글")`, `text(w,commit="한",preedit="글",first=3,last=3)` | ASCII는 키로 입력하며 다른 문자는 text-input-v3 지원이 필요합니다. 조합 커서 위치는 UTF-8 바이트 단위이며 둘 다 −1로 줄 수 있습니다. |
| `motion(w,x,y)`, `click(w)`, `button(w,"left",true)`, `drag(w,x1,y1,x2,y2,steps=8)`, `scroll(w,-10)` | 동작을 시작한 시점의 창을 기준으로 한 논리 좌표를 씁니다. 클라이언트는 현재 누른 버튼의 일련번호로 창 이동을 요청할 수 있습니다. |
| `clipboard_set(d,value)`, `clipboard_get(d)`, `clipboard_clear(d)` | 포커스가 있는 클라이언트와 최대 256 KiB의 UTF-8 선택 내용을 교환합니다. |
| `pixels(w)`, `output(d)`, `screenshot(d,path)` | 위에서 아래 순서로 행 사이 빈칸 없이 저장한 BGRA 버퍼, 합성한 화면 또는 32비트 BMP를 얻습니다. |

## Jihoop에 서버 내장하기

Jihoop에서 `import jway as way`로 불러옵니다. `way.Server`를 0으로 초기화하고
`way.open(&server, path, width, height)`를 호출하세요. 경로는 전용 디렉터리의
사용하지 않는 절대 경로로 지정합니다. 직접 소켓을 넘길 때는 `null`로 열고
`way.attach(&server, fd)`로 연결합니다. 성공하면 연결된 유닉스 소켓의 소유권이
서버에 넘어갑니다. [외부 패키지 예제](tests/consumer.jhp)를 참고하세요.

- 한 스레드에서 `way.poll(&server, timeout_ms, extra_fd)`를 호출합니다.
  −1은 무한 대기 또는 추가 디스크립터 없음입니다. 반환값 2는 호출자 입력,
  1은 서버 작업, 0은 시간 초과, −1은 서버 오류입니다.
- 기본적으로 새 최상위 창에 포커스가 갑니다. 직접 선택하려면
  `server.auto_focus`를 `false`로 설정하세요. `way.find`는 화면에 나타난
  창을 반환합니다. 이벤트를 처리하는 동안 클라이언트가 창을 닫거나 같은
  슬롯을 다시 쓸 수 있으므로 `id`를 보관하고 `way.window`로 다시 찾으세요.
- `way.render`는 창을 쌓인 순서대로 합성하고 화면 영역으로 잘라
  `width * height * 4`바이트를 씁니다. 이 CPU 경로에서는 필요할 때 직접
  가져온 평면을 읽습니다. `way.close`가 스냅샷, 보관한 평면, 디스크립터와
  수신 소켓을 정리합니다.
- `way.scene`은 보이는 창의 스냅샷과 평면을 쌓인 순서대로 빌려줍니다.
  `server.revision`으로 변경을 감지하고 `way.hit`으로 창을 찾을 수 있습니다.
  다른 이벤트 루프와 함께 쓰려면 [서버 안내서](docs/ko/server.md)의
  `way.watches`를 참고하세요.
- [헤드리스 드라이버](examples/driver.jhp)는 창 관리와 제어 루프의 예입니다.
  `out/jway /absolute/private/socket WIDTH HEIGHT`로 입력 제어기 없이
  서버를 실행할 수 있습니다. `--control`을 쓰려면 표준 입력으로 로컬 소켓을
  상속해야 합니다. `JWAY_TRACE=1`을 설정하면 들어오는 요청을 기록합니다.

## 지원 범위와 검사

화면 하나에 xdg-shell 최상위 창, ARGB8888·XRGB8888 공유 메모리, 키보드와
포인터, UTF-8 선택 내용, text-input-v3를 지원합니다. 최대 클라이언트 16개,
표면 32개, 해상도 8192×8192까지 받습니다. 팝업, 하위 표면, 드래그 앤 드롭,
다중 모니터 배치는 지원 범위 밖입니다.

선형 XR24 또는 AR24 DMA-BUF 단일 평면을 받으려면 `jbuild -C jway build egl`로 빌드하고
`way.session(body, dma=true)`를 쓰세요. `JWAY_EGL` 또는 `$JWAY-egl`을
`--dma`와 함께 실행합니다. 화면 없는 EGL, GLES 2와 호환 GPU가 필요합니다.
내장 서버에는 클라이언트가 연결하기 전에 [가져오기 구현](output/mod.jhp)을
등록할 수 있습니다. 서버를 닫을 때까지 해당 컨텍스트를 유지하세요.
`dma=true, vulkan=true`로 EGL 입력과 Vulkan 합성을 함께 쓸 수 있습니다.

```sh
jbuild -C jway test --groups
jbuild -C jway test cli/version control/launch package/linux
jbuild -C jway test --show protocol/drag
jbuild -C jway test protocol/pixels protocol/isolation protocol/scale
jbuild -C jway test control/stream control/isolation package/library
jbuild -C jway test vulkan/scene vulkan/hello vulkan/nested
jbuild -C jway test kms/layout evdev/keyboard direct/release vulkan/kms-cli
jbuild -C jway test vulkan_dma/direct vulkan_dma/scanout
jbuild -C gui test headless/shm
jbuild -C jterm test headless/mouse wayland/composition wayland/resize
```

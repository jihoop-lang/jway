# jway 1.1.0

[사용 설명서](https://jihoop-lang.github.io/jway/ko/) · [English](README.md) · [Jihoop API](mod.jhp) · [Automation API](automation.jhp) · [Apache-2.0](LICENSE)

Jihoop으로 Wayland 컴포지터를 만듭니다. 창 배치와 포커스, 입력 정책은
앱의 이벤트 루프에서 결정합니다. 같은 서버로 GPU 없이도 Linux 전용
화면에서 앱을 실행하고 검사할 수 있습니다.

[Jihoox 앱 합성](docs/ko/jihoox.md)에서는 자식 프로세스 둘의 화면을 받고 크기와 포커스를 바꿔 봅니다.

## 작업 공간 한눈에 보기

![작업 공간 세 곳에 열린 창을 실시간으로 보여 주는 화면](site/overview.png)

Vulkan을 사용할 수 있는 Wayland 데스크톱에서 Git과 Jihoop 0.30.0 이상을
준비하고 작업 공간 루트에서 다음 명령을 실행하세요.

```sh
jihoop -C jway/examples/overview fetch --locked
jihoop -C jway build overview --offline
jway/out/overview/bin/jway-overview --demo
```

미리보기를 다른 작업 공간이나 창 가장자리로 드래그하세요. **Esc**로
취소할 수 있습니다. 제목을 입력하고 방향키로 고른 뒤 **Enter**로
해당 창에 포커스를 줍니다. **Super+Space**로 전체 보기를 열고 닫습니다.
**Super+F**로 타일과 자유 배치를 전환합니다. **Super+I**로 변경 영역을
확인하고 **Super+R**로 프레임을 한 장씩 살펴보세요. 직접 만든 앱을
실행하는 방법은 [전체 보기 안내서](docs/ko/overview.md)에 있습니다.

## 1.0에서 달라진 점

- [창 관리 정책](docs/ko/policy.md)에서 클라이언트 요청, 키보드 포커스,
  포인터 대상, 창의 쌓임 순서를 따로 다룹니다. 창 하나의 크기 변경
  응답을 기다리는 동안 다른 앱을 조작할 수 있습니다.
- [장면](docs/ko/scene.md) 하나에 같은 표면 트리를 여러 번 배치하고
  잘라 낸 영역을 반영해 대상을 찾습니다. 출력별로 변경 영역과 프레임
  콜백을 추적합니다.
- [헤드리스 서버](examples/headless.jhp)는 x86-64와 AArch64용 정적 실행
  파일입니다. Jihoop 소켓과 공유 메모리, 파일 디스크립터 전달 기능을
  사용합니다. 그래픽 패키지, libwayland, wlroots가 필요 없습니다.
- [Vulkan 컴포지터](docs/ko/vulkan.md)는 헤드리스, 다른 Wayland 창 안,
  [DRM/KMS 모니터](docs/ko/kms.md)에서 실행됩니다. 0.4에서 올릴 때는
  [canvas](https://github.com/jihoop-lang/canvas/tree/4633dd92366d762c12155fddafc2771f33a87beb)을 추가하고
  `import jway.canvas as ui`를 `import canvas as ui`로 바꾸세요.
  KMS에는 `module output = scanout.Scanout(ui)`를 선언합니다.

## 헤드리스 서버 실행

Git과 [Jihoop 0.26.0 이상](https://jihoop-lang.github.io/jihoop/#install)을 준비하세요.
다음 명령으로 헤드리스 컴포지터를 설치하고 버전을 확인하세요.

```sh
jihoop install jway
jihoop tool run jway -- --version
```

첫 명령은 `jihoop install https://github.com/jihoop-lang/jway.git --branch main`과 같습니다.
로컬 소스를 설치하려면 작업 공간 루트에서 `jihoop install ./jway`를 실행하세요.
jterm 같은 프로그램은 화면 테스트에서만 jway를 사용합니다.

[GUI 예제](examples/hello.jhp)에는 이웃한 `gui` 저장소와 Vulkan 드라이버가
필요합니다. `./jihoop/bootstrap/stage1`로 Jihoop을 한 번 빌드해 두세요.
마지막 세 명령은 선택 기능인 [Vulkan 컴포지터](docs/ko/vulkan.md)를 실행합니다.

```sh
export PATH="$PWD/jihoop/out:$PATH"
jihoop -C gui fetch --locked
jihoop -C jway/examples/vulkan fetch --locked
jihoop -C jway build
jihoop -C gui build
export JWAY="$PWD/jway/out/jway"
"$JWAY" --version
export JIHOOP_GUI_ASSETS="$PWD/gui/assets"
jihoop run --offline jway/examples/hello.jhp -- "$PWD/gui/out/hello" jway/out/hello.bmp
jihoop -C jway build vulkan --offline
jway/out/jway-vulkan --device
jihoop run --offline jway/examples/hello.jhp -- "$PWD/gui/out/hello" jway/out/vulkan.bmp --vulkan
```

첫 프레임이 도착하면 테마와 창 크기를 바꾸고 제목 표시줄을 끈 다음
960×640 화면 전체를 BMP로 저장합니다. `jihoop -C jway test example/hello`는
같은 예제를 독립 실행 파일로도 빌드하고 `PATH`를 비운 채 실행한 뒤
두 캡처를 비교합니다.

## Vulkan으로 합성하기

`jway-vulkan --device`로 선택된 장치를 확인하세요. GPU 드라이버와
Mesa lavapipe 모두 사용할 수 있습니다. `options.vulkan = true`로 설정하고
`way.open(ctx, width, height, options)`를 호출하면
`JWAY_VULKAN` 또는 `$JWAY-vulkan`을 실행합니다. 세션에서
`way.renderer(d)`로 장치 이름을 읽습니다. 기본 `jway`는 CPU에서 합성합니다.

Wayland 데스크톱에서는 위 빌드를 마친 뒤 [실행 예제](examples/nested.jhp)를
`jihoop run --offline jway/examples/nested.jhp -- "$PWD/gui/out/hello"`로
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
전용 Vulkan 세션은 `options.zero_copy = true`로 엽니다.
`way.info(w).direct`로 직접 읽는 이미지인지, `.snapshot`으로 서버에
CPU용 픽셀도 있는지 확인할 수 있습니다.

## 전용 화면 제어

프로젝트에서 `jihoop add jway`를 실행하면 Jihoop 자동화 모듈이 있는
`main` 브랜치의 커밋을 고정합니다. 이웃 저장소를 쓰려면 대신
`jihoop add jway path ../jway`를 실행하세요.
`jway`를 `PATH`에 넣거나 `JWAY`에 실행 파일의 절대 경로를 지정합니다.
아래 코드를 `main.jhp`로 저장하고 `jihoop run main.jhp -- /path/to/client`로 실행하세요.

```jihoop
import "@jway/automation.jhp" as way
import std.arena { release }
import std.task { context }
import std.testing { expect, expect_equal }

fn main(argc: i64, argv: **u8) {
    let ctx = context(argc, argv)
    defer release(ctx.mem)
    let args = ctx.args
    expect(args.len == 1)
    let d = way.session(ctx, 1280, 960)
    let app = way.launch(d, [args[0]])
    let w = way.window(d, "", app)
    let frame = way.resize(w, 773, 491)
    expect(frame.width == 773 && frame.height == 491)
    way.screenshot(d, "output.bmp")
    way.request_close(w)
    expect_equal(way.wait(app), 0)
    way.close(d)
}
```

`session`은 전용 실행 디렉터리를 만들고 컴포지터에만 제어 소켓을 넘깁니다.
`launch`는 작업의 환경을 받아 `XDG_RUNTIME_DIR`과 `WAYLAND_DISPLAY`를 새
화면에 맞게 설정하고 기존 데스크톱과 입력기 연결 설정을 지웁니다.
클라이언트의 `JIHOOP_GUI_BACKEND`는 유지합니다. 임시 `HOME`은
`std.task.set_env`로 지정하세요. 작업 디렉터리나 환경, 파일 디스크립터를 직접
고르려면 `std.task.command`로 명령을 만들고 `way.start(d, &cmd)`에 넘기세요.

작업을 마치거나 중간에 반환할 때는 `way.close(d)`를 호출하세요. 남은 자식
프로세스를 회수하고 소켓을 삭제합니다. 실패 원인을 `Result`로 받으려면
`try_open`, `try_window` 또는 `try_clipboard_get`을 쓰세요. 테스트 함수는
전달받은 `*Context`를 그대로 `way.session`에 넘길 수 있습니다.

| 동작 | 설명 |
| --- | --- |
| `window(d, title, app)`, `try_window(d, title, app, timeout)` | 정확한 제목이나 연결한 프로세스 ID로 화면에 나타난 최상위 창을 기다립니다. 두 조건을 함께 써도 됩니다. |
| `info(w)`, `after(w, frame)`, `inspect(w, after, width, height, timeout)` | 지정한 번호보다 새로운 프레임을 기다립니다. 논리 크기를 조건으로 줄 수 있고 위치, 크기, 프레임 번호, PID, 포커스, 배율, 전체 화면과 DMA-BUF 상태를 확인할 수 있습니다. |
| `sync(w)`, `wait_pixels(w, predicate)` | pong으로 이벤트 처리를 확인합니다. 비동기 그리기가 끝날 때까지 기다리려면 픽셀 조건을 지정하세요. 제한 시간 단위는 밀리초입니다. |
| `focus(w)`, `blur(w)`, `move(w,x,y)`, `resize(w,width,height)`, `fullscreen(w,true)` | 창을 앞으로 가져오거나 포커스를 해제하고 위치와 크기를 바꿉니다. 전체 화면 크기가 반영될 때까지 `inspect`로 기다릴 수 있습니다. |
| `key(w,"Ctrl+Shift+c")`, `key_down`, `key_up`, `raw_key` | 포커스가 있는 창에 단축키나 개별 Linux 키 이벤트를 보냅니다. 미국식 키맵은 클라이언트의 XKB 데이터를 씁니다. |
| `type_text(w,"hello 한글")`, `text(w,"한","글",3,3)` | ASCII는 키로 입력하며 다른 문자는 text-input-v3 지원이 필요합니다. 조합 커서 위치는 UTF-8 바이트 단위이며 둘 다 −1로 줄 수 있습니다. |
| `try_text(w,"","한",1,1)` | `Result(str, str)`을 반환하므로 디스플레이를 닫지 않고 조합 거부나 포커스 변경을 확인할 수 있습니다. |
| `motion(w,x,y)`, `click(w)`, `button(w,"left",true)`, `drag(w,x1,y1,x2,y2,8)`, `scroll(w,-10,0)` | 동작을 시작한 시점의 창을 기준으로 한 논리 좌표를 씁니다. 클라이언트는 현재 누른 버튼의 일련번호로 창 이동을 요청할 수 있습니다. |
| `clipboard_set(d,value)`, `clipboard_get(d)`, `clipboard_clear(d)` | 포커스가 있는 클라이언트와 최대 256 KiB의 UTF-8 선택 내용을 교환합니다. |
| `advance(d,ms)`, `frame_stats(d)` | [전용 세션](docs/ko/session.md)에서 가상 시각을 정하고 합성한 픽셀 수, 전송량, 경과 시간을 읽습니다. |
| `pixels(w)`, `output(d)`, `screenshot(d,path)` | 위에서 아래 순서로 행 사이 빈칸 없이 저장한 BGRA 버퍼, 합성한 화면 또는 32비트 BMP를 얻습니다. |

## Jihoop에 서버 내장하기

`jihoop add jway`로 라이브러리를 추가한 뒤 Jihoop에서 `import jway as way`로
불러오세요. `way.Server`를 0으로 초기화하고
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
- 타일링 컴포지터에서는 [`vk.images`](docs/ko/vulkan.md)로 현재 작업 공간의
  창 이미지만 원하는 순서로 빌립니다. 각 이미지의 위치와 크기, 클리핑은
  캔버스에서 직접 정합니다.
- `import jway.input.keys as keys`로 자동화와 같은 물리 키 이름을 씁니다.
  `keys.code("Return")`은 28을, `keys.physical("?", true)`와 `keys.code("/")`는
  모두 53을 반환합니다. 모르는 키는 0입니다.
- [헤드리스 드라이버](examples/driver.jhp)는 창 관리와 제어 루프의 예입니다.
  `out/jway /absolute/private/socket WIDTH HEIGHT`로 입력 제어기 없이
  서버를 실행할 수 있습니다. `--control`을 쓰려면 표준 입력으로 로컬 소켓을
  상속해야 합니다. `JWAY_TRACE=1`을 설정하면 들어오는 요청을 기록합니다.

## 지원 범위와 검사

[서버](docs/ko/protocols.md)는 xdg-shell v1 최상위 창과 팝업, 동기·비동기
하위 표면, 입력 영역과 불투명 영역, XR24·AR24 공유 메모리, 키보드와
포인터 한 세트, UTF-8 선택 내용과 text-input-v3를 지원합니다.
클라이언트 16개, 표면 32개, 가상 출력 4개까지 받습니다. 각 출력은 최대
8192×8192이며 예제 드라이버는 한 화면을 사용합니다. 앱 사이의 드래그
앤 드롭은 지원하지 않습니다.

선형 XR24 또는 AR24 DMA-BUF 단일 평면을 받으려면 `jihoop -C jway build egl`로 빌드하고
`options.dma = true`를 쓰세요. `JWAY_EGL` 또는 `$JWAY-egl`을
`--dma`와 함께 실행합니다. 화면 없는 EGL, GLES 2와 호환 GPU가 필요합니다.
내장 서버에는 클라이언트가 연결하기 전에 [가져오기 구현](output/mod.jhp)을
등록할 수 있습니다. 서버를 닫을 때까지 해당 컨텍스트를 유지하세요.
`options.dma = true`와 `options.vulkan = true`로 EGL 입력과 Vulkan 합성을 함께 쓸 수 있습니다.

`jihoop -C jway ci --offline`은 두 최적화 수준에서 기본 그룹을 검사합니다.
장치가 필요한 선택 검사는 ID로 지정하세요. 모드 변경 검사는 격리된
가상 머신의 전용 가상 카드에서만 실행하세요.

`receiver` 검사는 소켓 한 쌍으로 컴포지터가 다른 프레임을 그리는 동안
첫 configure 이벤트가 나뉘어 도착하는 상황을 재현합니다. Overview 테스트
클라이언트는 다른 메시지를 읽는 시간까지 합해 원하는 이벤트를 최대 4초간
기다립니다.

```sh
jihoop -C jway test --groups
jihoop -C jway test cli/version control/launch package/linux
jihoop -C jway test --show protocol/drag
jihoop -C jway test protocol/pixels protocol/isolation protocol/scale
jihoop -C jway test control/stream control/isolation package/library
jihoop -C jway test receiver/configure receiver/deadline
jihoop -C jway test control/clock control/difference scene/repaint outputs/hotplug
jihoop -C jway test vulkan/damage vulkan/clock vulkan/replay overview/desktop overview/delayed
jihoop -C jway test vulkan/scene vulkan/hello vulkan/nested
jihoop -C jway test kms/layout evdev/keyboard direct/release vulkan/kms_cli
jihoop -C jway test vulkan_dma/direct vulkan_dma/scanout vulkan_dma/repair
jihoop -C gui test headless/shm
jihoop -C jterm test headless/mouse wayland/composition wayland/resize
```

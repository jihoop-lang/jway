# Script에서 전용 화면 제어하기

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

## 출력 선택

기본 세션에서 `way.renderer(d)`는 `"cpu"`를 반환합니다. `way.session(body, vulkan=true)`로
실행하면 콜백 안에서 `way.renderer(d)`가 `JWAY_VULKAN` 또는 `$JWAY-vulkan`이 선택한
장치 이름을 반환합니다. `executable`을 지정하면 그 경로를 우선합니다.
`dma=true`는 EGL로 버퍼를 읽고 CPU로 복사합니다. `zero_copy=true`는
Vulkan을 선택하고 DMA-BUF를 직접 읽습니다. `run_nested`에서도 이 두
옵션 중 하나만 지정할 수 있습니다.

`way.info(w).dma`로 실제 버퍼 전달 방식을, `.direct`로 Vulkan 이미지를
직접 쓰는지 확인하세요. 직접 읽는 프레임은 `way.output(d)`를 호출한
뒤에도 `.snapshot`이 거짓입니다. `way.pixels(w)`를 요청하면 해당 창의
픽셀을 읽어 다음 버퍼 커밋까지 보관합니다. 스크린샷을 저장할 때는
항상 합성한 화면을 읽습니다.

`way.run_nested([program, ...args], width=1280, height=800, dma=false)`는
부모 Wayland 창에 [Vulkan 컴포지터](vulkan.md)를 띄웁니다. 이 함수는 클라이언트의
종료 코드를 반환하며 부모 창을 먼저 닫으면 0을 반환합니다. `vars`와 `directory`는
클라이언트에만 적용됩니다.

## 세션 정리

`session`은 전용 런타임 디렉터리를 만들고 컴포지터에 별도 제어 소켓을
전달합니다. 클라이언트에는 Wayland 소켓만 보입니다. `launch`에는 인자
목록을 넘기고 필요하면 `vars`와 `directory`를 지정할 수 있습니다. 전용 소켓에
맞게 `XDG_RUNTIME_DIR`과 `WAYLAND_DISPLAY`를 설정하고 상속된 데스크톱과
입력기 연결 설정을 지웁니다. 0.1.1부터는 `launch`가 `JIHOOP_GUI_BACKEND`를
그대로 둡니다. `vars`에 값을 지정하면 그대로 전달하고, 변수가 없으면 추가하지 않습니다.
설정 파일을 쓰는 앱에는 `vars`로 임시 `HOME`을 지정하세요. 콜백에서
반환하거나 예외가 나면 화면을 닫고 남은 직계 자식 프로세스를 회수하며
소켓을 지웁니다.

## 창과 입력 API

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

## 다시 그릴 때까지 기다리기

클라이언트가 그리기 전에 키 이벤트가 도착할 수 있습니다. [gui 예제](../../examples/hello.jhps)처럼 현재 프레임 번호를 저장하고 더 큰 번호를 기다리세요. 내용까지 확인하려면 `wait_pixels`로 바뀐 픽셀을 검사합니다.

```jhps
let first = way.info(w)
way.key(w, "Space")
way.info(w, after=first.frame)
```

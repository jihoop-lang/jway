# Jihoop으로 전용 화면 제어하기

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

## 출력 선택하기

기본 출력에는 `way.renderer(d)`가 `"cpu"`를 반환합니다. 다른 백엔드를 선택하려면
`var options = zeroed(way.Options)`로 시작하세요. `options.vulkan = true`를
설정하고 `way.open(ctx, width, height, options)`를 호출하면 `JWAY_VULKAN`이나
`$JWAY-vulkan`을 실행합니다. `options.executable`로 경로를 직접 정해도 됩니다.
EGL로 가져올 때는 `options.dma`를, Vulkan으로 직접 가져올 때는
`options.zero_copy`를 켜세요. 두 옵션은 함께 쓸 수 없습니다.

`way.info(w).dma`로 DMA-BUF 프레임을 확인합니다. 직접 가져온 프레임에서는
`way.output(d)`를 호출해도 `.direct`는 참이고 `.snapshot`은 거짓입니다.
`way.pixels(w)`를 호출하면 다음 커밋까지 CPU 스냅샷을 보관합니다.

`way.run_nested(ctx, argv, 1280, 800, options)`는 부모 창 안에
[Vulkan 컴포지터](vulkan.md)를 엽니다. 클라이언트 종료 코드를 반환하고 부모가
먼저 닫히면 0을 반환합니다. 이 모드에서는 부모 화면에서만 입력을 받습니다.

## 창과 입력 API

드래그 도중 새 창이 키보드 포커스를 받더라도 이동, 스크롤, 버튼을 놓는
이벤트는 원래 창에 보내세요. 동작을 마친 뒤 `way.focus`로 두 입력 대상을
함께 바꿀 수 있습니다.

| 동작 | 설명 |
| --- | --- |
| `window(d, title, app)`, `try_window(d, title, app, timeout)` | 정확한 제목이나 연결한 프로세스 ID로 화면에 나타난 최상위 창을 기다립니다. 두 조건을 함께 써도 됩니다. |
| `window_by_app_id(d, id, app)`, `try_window_by_app_id(d, id, app, timeout)` | 문서에 따라 제목이 바뀌더라도 앱 ID가 정확히 일치하는 창을 기다립니다. 빈 ID는 쓸 수 없습니다. 실행한 앱을 넘기면 그 프로세스에서만, `null`을 넘기면 이 디스플레이 전체에서 찾습니다. |
| `app_id(w)`, `title(w)` | 새 프레임을 기다리지 않고 클라이언트가 설정한 현재 앱 ID와 창 제목을 읽습니다. 값이 비어 있을 수 있습니다. |
| `info(w)`, `after(w, frame)`, `inspect(w, after, width, height, timeout)` | 지정한 번호보다 새로운 프레임을 기다립니다. 논리 크기를 조건으로 줄 수 있고 위치, 크기, 프레임 번호, PID, 포커스, 배율, 전체 화면과 DMA-BUF 상태를 확인할 수 있습니다. |
| `sync(w)`, `wait_pixels(w, predicate)` | pong으로 이벤트 처리를 확인합니다. 비동기 그리기가 끝날 때까지 기다리려면 픽셀 조건을 지정하세요. 제한 시간 단위는 밀리초입니다. |
| `focus(w)`, `blur(w)`, `move(w,x,y)`, `resize(w,width,height)`, `fullscreen(w,true)` | 창을 앞으로 가져오거나 포커스를 해제하고 위치와 크기를 바꿉니다. 전체 화면 크기가 반영될 때까지 `inspect`로 기다릴 수 있습니다. |
| `key(w,"Ctrl+Shift+c")`, `key_down`, `key_up`, `raw_key` | 포커스가 있는 창에 단축키나 개별 Linux 키 이벤트를 보냅니다. `F1`부터 `F12`까지 쓸 수 있습니다. 미국식 키맵은 클라이언트의 XKB 데이터를 씁니다. |
| `type_text(w,"hello 한글")`, `text(w,"한","글",3,3)` | ASCII는 키로 입력하며 다른 문자는 text-input-v3 지원이 필요합니다. 조합 커서 위치는 UTF-8 바이트 단위이며 둘 다 −1로 줄 수 있습니다. |
| `try_text(w,"","한",1,1)` | `Result(str, str)`을 반환하므로 디스플레이를 닫지 않고 조합 거부나 포커스 변경을 확인할 수 있습니다. |
| `motion(w,x,y)`, `click(w)`, `button(w,"left",true)`, `drag(w,x1,y1,x2,y2,8)`, `scroll(w,-10,0)` | 동작을 시작한 시점의 창을 기준으로 한 논리 좌표를 씁니다. 클라이언트는 현재 누른 버튼의 일련번호로 창 이동을 요청할 수 있습니다. |
| `clipboard_set(d,value)`, `clipboard_get(d)`, `clipboard_clear(d)` | 포커스가 있는 클라이언트와 최대 256 KiB의 UTF-8 선택 내용을 교환합니다. |
| `pixels(w)`, `output(d)`, `screenshot(d,path)` | 위에서 아래 순서로 행 사이 빈칸 없이 저장한 BGRA 버퍼, 합성한 화면 또는 32비트 BMP를 얻습니다. |

Shift를 누른 채 창을 바꾸려면 `way.key_down(a, "Shift")`, `way.focus(b)`,
`way.key(b, "a")`, `way.key_up(b, "Shift")`를 순서대로 호출하세요.
미국식 키맵에서는 두 번째 창에 대문자 A가 입력됩니다. 포커스를 바꾸기 전에
`way.blur(a)`를 호출하면 눌린 키 상태를 초기화합니다.

## 다시 그리기 기다리기

키 입력이 전달된 뒤에도 화면 갱신을 기다려야 할 수 있습니다.
[gui 예제](../../examples/hello.jhp)처럼 스페이스 키를 누르기 전에 현재 프레임
번호를 저장하고 새 프레임을 기다리세요. 실제 그림까지 확인하려면
`wait_pixels`를 쓰세요.

```text
let first = way.info(w)
way.key(w, "Space")
way.after(w, first.frame)
```

## 프레임 측정하기

`way.info(w).damage_pixels`는 최신 프레임에서 바뀐 버퍼 픽셀 수,
`.copied`는 서버가 스냅샷에 복사한 바이트 수입니다. `.commits`는 새
버퍼가 없는 커밋도 셉니다. 이전 서버에서 제공하지 않는 값은 −1입니다.
`way.frame_stats(d)`로 현재 출력을 한 번 합성합니다. 화면이 바뀌지
않으면 같은 통계와 `way.output(d)` 결과를 재사용합니다.
`damage_pixels`와 `render_pixels`를 비교한 뒤 `upload_bytes`,
`copy_bytes`, `frame_ns`를 확인하세요. 출력 통계에서 소켓 응답과
창별 스냅샷 복사는 제외합니다. 경과 시간(ns)은 드라이버에 따라 다릅니다.

프레임 콜백 시각을 정하려면 클라이언트를 실행하기 전에 `way.advance(d, 0)`을
호출하세요. 커밋을 기다린 뒤 `way.advance(d, 16)`을 호출하면 보이는
레이어를 16ms 시점에 표시합니다. 시각은 0부터 2147483647까지 밀리초
단위의 절댓값으로 전달합니다. 이전 시각보다 작으면 `try_advance`가 오류를
반환합니다. 이 모드에서는 픽셀이나 통계를 읽는 것만으로 콜백이 발생하지
않습니다. 프로세스 제한 시간과 클라이언트 시계는 실제 시간을 따릅니다.
`control/clock`, `vulkan/clock`, `vulkan/damage`에서 확인할 수 있습니다.

## 재생 결과와 전체 갱신 비교하기

각 단계 뒤에 `way.compare(d)`를 호출하세요. 드라이버가 이벤트 처리를
잠시 멈추고 현재 출력과 CPU로 전체를 다시 그린 결과를 비교합니다.
필요하면 직접 가져온 평면도 읽습니다. 프레임 통계와 표시 시각은 유지됩니다.
`way.try_compare(d)`는 처음 다른 픽셀의 좌표, BGRA 채널과 두 값,
화면 버전과 가상 시각을 오류로 돌려줍니다. 모든 바이트를 비교하므로
변경 영역만 검사할 때는 배율 1의 불투명한 클라이언트를 사용하세요.
텍스처 필터링과 알파 반올림 차이를 피할 수 있습니다.

[재생 검사](../../tests/compositor.jhp)는 정해진 16개 시점에 실제 창을
다른 창 위로, 출력 바깥으로 옮깁니다. 클라이언트의 응답을 기다린 뒤 다음
단계로 넘어갑니다. [Vulkan 예제](vulkan.md)의 의존성을 준비하고
`jihoop test vulkan/replay`를 실행하세요. 시점마다 두 렌더러의 출력을
서로 대조하고 각각 전체 갱신 결과와도 비교합니다.

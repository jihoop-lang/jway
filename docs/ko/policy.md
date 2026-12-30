# 창 관리 정책 정하기

[서버 내장하기](server.md)에서 시작하세요. 포커스를 직접 관리하려면
`server.auto_focus = false`로, 셸 요청에 직접 응답하려면 이벤트를 받기
전에 `server.manage_requests = true`로 설정합니다. 기본 설정에서는 서버가
이동과 전체 화면 요청을 즉시 처리하고 최대화 요청에는 현재 크기로 응답합니다.
요청은 두 설정 모두 같은 큐로 전달합니다.

## 이벤트를 처리한 뒤 변경 확인하기

픽셀이 바뀌지 않은 경우에도 폴링할 때마다 `way.next_event(&server)`로 큐를
끝까지 읽으세요. 이벤트에는 고유한 ID가 들어 있습니다. 한 번의 폴링 중에
표면이 생겼다가 사라질 수 있으므로 `way.window(&server, id)`로 다시 찾고
역할을 확인한 뒤 처리하세요.

| 이벤트 | 전달 값과 의미 |
| --- | --- |
| `Created`, `Destroyed` | 표면 ID. 새 표면에는 아직 역할이 없을 수 있습니다. |
| `Mapped`, `Unmapped` | 표면 ID. 같은 표면도 여러 번 표시되고 숨겨질 수 있습니다. |
| `Metadata` | 표면 ID. 다음 폴링 전에 `title`, `app_id`, `transient_for`와 크기 제한을 읽으세요. |
| `Configured` | ID, 크기 요청 일련번호, 요청한 너비와 높이 |
| `Acknowledged` | ID와 클라이언트가 확인한 요청의 일련번호 |
| `Committed` | ID, 원본 프레임 번호, 커밋에 반영한 요청의 일련번호 |
| `MoveRequested`, `ResizeRequested` | ID와 버튼 누름 일련번호. 크기 조절은 xdg의 가장자리 값도 전달합니다. |
| `FullscreenRequested`, `MaximizeRequested` | ID와 원하는 상태. `requested_output`은 최근에 지정한 전체 화면 출력이며 지정하지 않았다면 0입니다. |
| `MinimizeRequested` | ID. 숨기고 복원하는 시점은 컴포지터가 정합니다. |
| `OutputAdded`, `OutputChanged`, `OutputRemoved` | 출력의 고유 ID |
| `Rescan`, `NoEvent` | 큐가 넘쳐서 복구가 필요하거나 큐를 다 읽었다는 뜻입니다. |

큐는 최근 이벤트 256개를 보관합니다. `Rescan`을 받으면 보관한 창과 출력
목록을 다시 만들고 동작이 유효한지 확인하세요. `way.toplevels`는 화면 밖의
창까지 포함해 표시 상태인 최상위 창 ID를 뒤에서 앞으로 채웁니다.
`way.MAX_WINDOWS`개를 담을 공간을 준비하세요. 슬라이스가 짧으면 내용을
바꾸지 않고 −1을 반환합니다. `way.tree`로 한 최상위 창과 표시 중인 자손을
그리기 순서대로 조회할 수 있습니다. 좌표는 최상위 창을 기준으로 합니다.

대화상자는 다른 최상위 창을 부모로 지정할 수 있습니다. `transient_for`는
그 창의 ID이며 부모가 없으면 0입니다. 대화상자는 독립적인 뷰와 쌓임 순서를
가집니다. `parent_id`는 한 뷰 안의 팝업이나 하위 표면의 부모를 나타냅니다.

## 셸 요청에 응답하기

아래 예제는 이동과 기본 출력의 전체 화면 요청을 수락합니다. 최대화 요청은
현재 크기를 다시 알려 거절합니다. 크기 조절은 [플로팅 예제](../../examples/vulkan/seat.jhp),
타일 배치와 창 선택은 [한눈에 보기 예제](../../examples/overview/session.jhp)를
참고하세요.

```jihoop
import jway as way

fn requests(s: *way.Server) {
    while true {
        match way.next_event(s) {
            way.NoEvent => { break }
            way.MoveRequested(id, serial) => {
                way.start_move(way.window(s, id), serial);
            }
            way.FullscreenRequested(id, on) => {
                let w = way.window(s, id)
                if w != null {
                    if w.fullscreen == on { way.respond(w) }
                    else { way.fullscreen(w, on) }
                }
            }
            way.MaximizeRequested(id, _) => { way.respond(way.window(s, id)); }
            _ => {}
        }
    }
}
```

`way.start_move`는 버튼이 아직 눌려 있는지 확인합니다. 직접 이동이나 크기
조절을 구현할 때는 `way.can_grab(w, serial)`을 사용하세요. 유효했던 요청도
같은 폴링에서 버튼을 놓으면 무효가 됩니다.

`way.resize`는 클라이언트가 허용한 범위의 논리 크기를 받습니다. 클라이언트는
`min_w`, `min_h`, `max_w`, `max_h`를 표면과 함께 커밋합니다.
`way.fullscreen_on`과 `way.maximize_on`으로 출력을 지정할 수 있습니다.
`way.fullscreen`과 `way.maximize`는 출력 1을 사용합니다. 요청을 거절하거나
현재 상태를 유지할 때는 `way.respond`를 쓰세요. 첫 빈 커밋은 항상 초기
크기 요청을 보냅니다.

응답을 기다리는 동안 마지막으로 커밋한 버퍼를 계속 표시합니다.
`requested_serial`, `acked_serial`, `committed_serial`은 같은지 비교하세요.
클라이언트가 [요청을 확인하면](https://wayland.app/protocols/xdg-shell#xdg_surface:request:ack_configure)
그전의 대기 중인 요청도 함께 처리됩니다. 기존 버퍼를 유지하더라도 다음 커밋에서
확인한 일련번호를 반영합니다. `frame`은 원본 갱신 횟수를, `commits`는 상태나
콜백만 바뀐 경우를 포함해 실제 적용한 커밋 횟수를 나타냅니다.

창마다 동시에 응답을 기다릴 수 있는 요청은 32개입니다. 크기 조절에 실패하면
확인 응답을 받은 뒤 다시 시도할 수 있습니다. 드래그 중에는 가장 최근에 원하는
크기만 기억했다가 이전 요청이 커밋될 때 보냅니다. 왼쪽이나 위쪽을 끌 때는
실제로 커밋된 크기로 위치를 보정하세요. 출력이 바뀌면 서버가 전체 화면 창과
최대화한 창의 대기 중인 크기 변경을 합칩니다.

## 입력 전달하기

[마지막으로 표시한 프레임](scene.md)에서 표면을 찾으세요. 로컬 좌표와 함께
`way.pointer_focus_at(w, x, y)`를 호출하고 `way.motion`으로 좌표를 전달합니다.
컴포지터가 창을 이동하는 동안에는 데스크톱 좌표로 `way.motion_at`을 호출하세요.
마지막 버튼을 놓을 때까지 처음 누른 배치를 유지합니다. `way.clear_pointer`는
포인터가 잡은 대상을 해제합니다.

자동 포커스를 사용하면 새로 나타난 최상위 창이 키보드 입력을 받습니다.
포인터 버튼이 하나라도 눌려 있으면 처음 누른 표면이 계속 포인터 이동과
스크롤, 버튼을 놓는 이벤트를 받습니다. 창을 옮길 때는 왼쪽 버튼을 누른
일련번호를 사용합니다. 모든 버튼을 놓으면 현재 장면에서 새 대상을 고르세요.

`way.keyboard_focus(way.toplevel(w))`로 키보드 대상을 바꿉니다.
`way.raise(way.toplevel(w))`로 쌓임 순서를 바꿉니다. 마우스를 올릴 때는 둘 다
유지할 수 있습니다. `way.clear_keyboard`는 키보드와 텍스트 입력만 해제합니다.
`way.blur`는 두 대상을 모두 해제합니다. 최상위 창을 단순히 클릭해 선택할 때는
`way.focus`로 두 포커스를 바꾸면서 새로 선택한 최상위 창을 앞으로 올릴 수 있습니다.

창 사이에서 포커스를 바로 옮기면 `wl_keyboard.enter`가 누르고 있는 키 목록을
전달하고 이어서 조합 키 상태를 알립니다. 새 클라이언트가 아직 키보드를
등록하기 전이라도 새 대상에 키를 놓는 이벤트를 보내세요. 이전 창에서
조합 중이던 글자와 입력 일련번호는 포커스를 잃으면 만료됩니다.
컴포지터가 호스트의 입력 포커스를 잃으면 `way.clear_keyboard`나 `way.blur`로
눌린 키 상태를 초기화하세요.

팝업이 명시적으로 입력을 잡으면 `server.popup_grab`에 해당 ID가 기록됩니다.
이 팝업이 키보드 포커스를 가지며 포인터는 같은 클라이언트의 표면 사이에서
이동할 수 있습니다. 메뉴 하나와 자손을 닫으려면 `way.dismiss_popup`을,
Esc 키나 바깥쪽 클릭으로 전체 메뉴를 닫으려면 `way.dismiss_grab`을 쓰세요.
가장 안쪽 팝업부터 닫히며 화면에 남아 있는 부모 창이 차례로 포커스를
되찾습니다. 이때도 누르고 있는 키의 상태를 유지합니다. 하위 표면은 포인터
입력을 받고 키보드 정책은 최상위 창과 공유합니다.

`jihoop -C jway test policy roles seat`로 전용 클라이언트에서 이 동작들을
검증할 수 있습니다.

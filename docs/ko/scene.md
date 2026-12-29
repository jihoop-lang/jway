# 화면에 표시한 프레임과 입력 대상

한 클라이언트를 실제 크기로 표시하면서 미리보기에도 넣을 수 있습니다.
같은 **표면 ID**를 두 번 사용하고 각 배치에는 서로 다른 양의 **뷰 ID**를
지정하세요. 뷰 ID로 사용자가 누른 위치가 어느 배치인지 구분합니다. 표면
ID로 원본 텍스처와 입력을 받을 표면을 찾습니다.

```jihoop
import jway as way
import jway.scene as scene

fn previews(s: *way.Server, f: *scene.Frame, id: i64) -> bool {
    let screen = scene.rect(0, 0, 900, 600)
    scene.begin(f, s, 900, 600) &&
    scene.place(f, 1, id, scene.rect(0, 0, 640, 480), screen) &&
    scene.place(f, 2, id, scene.rect(680, 32, 240, 180), screen)
}
```

일부가 화면 밖이어도 `scene.place`에는 전체 목적지 사각형을 전달하세요.
이 예제에서는 뷰 2의 오른쪽 20픽셀이 잘립니다. 부모의 변환과 바깥쪽
클립은 팝업과 하위 표면에도 적용됩니다. 팝업은 부모의 경계를 넘어설 수
있습니다. 반복해서 배치한 자손까지 합쳐 프레임당 레이어 64개를 쓸 수
있습니다. 한 프레임에서 뷰 ID는 고유해야 합니다. 같은 배치에는 다음
프레임에서도 같은 ID를 써야 갱신 영역을 정확히 계산할 수 있습니다.

`scene.layers(&frame)`으로 배치한 레이어를 그리는 순서대로 순회하세요.
뷰를 추가한 뒤에는 슬라이스를 다시 얻으세요. 갱신 영역에 속한 사각형은
`way.rectangles(&damage)`로 순회할 수 있습니다.

`scene.rounded(&frame, view, radius)`로 최상위 창 모서리를 둥글게 만드세요.
반지름은 논리 픽셀 단위입니다. 입력 대상과 CPU 렌더링은 픽셀 중심으로
판정합니다. 자손은 둥근 부모 창 바깥까지 표시할 수 있습니다. 직접 그릴 때는
원본 버퍼의 픽셀 좌표 `layer.src`, 출력 좌표 `layer.dst`와 바깥쪽 클립
`layer.clip`을 쓰세요. 하위 표면을 크게 확대해 전체 크기인 `layer.bounds`가
캔버스 좌표 범위를 넘어서도 필요한 부분을 그릴 수 있습니다.

마지막으로 표시에 성공한 `scene.Frame`을 보관하세요. 여기에는 ID, 위치,
크기와 입력 영역이 들어갑니다. 픽셀이나 평면 핸들을 보관할 필요는 없습니다.

- `scene.pick(&frame, x, y)`는 클립과 입력 영역을 고려해 앞에서 뒤로
  검색합니다. 대상이 없으면 `id == 0`입니다. 결과에는 `view`, `root`,
  실제 표면 `id`와 해당 표면의 로컬 좌표 `x`, `y`가 들어갑니다.
- 드래그 중에는 누를 때의 `view`와 `id`를
  `scene.locate(&frame, view, id, x, y)`에 전달하세요. 클립을 벗어나도 좌표를
  역변환하며, 해당 배치가 사라졌다면 대상이 없다고 알려 줍니다.
- 이벤트를 처리한 뒤에는 `way.window`로 대상을 다시 찾으세요. `way.mapped`와
  `way.toplevel(w).id`가 아직 `root`와 일치하는지 확인하세요.
  [플로팅 예제](../../examples/vulkan/seat.jhp)에서 이 과정을 볼 수 있습니다.
  입력 전달은 [창 관리 정책](policy.md)을 참고하세요.
- 그리기 전에는 `scene.current(&server, &frame)`으로 세션, 출력 모드와
  원본 커밋을 확인합니다. 새 배치를 준비하는 동안에는 화면에 남아 있는
  이전 배치로 입력을 처리할 수 있습니다.

## 가상 출력

`way.open`은 (0, 0)에 배율 1, 주사율 60,000mHz로 출력 1을 만듭니다.
`way.add_output(&server, way.rect(900, 0, 640, 480), 2, 75000)`로 두 번째
출력을 추가하세요. 성공하면 양의 ID를 반환합니다. 클라이언트에는
1280×960, 75Hz 모드로 알립니다. 출력의 경계와 장면 좌표는 논리 픽셀입니다.

`way.outputs`로 사용 중인 ID를 나열하고 `way.output`으로 다음 변경 전까지
한 출력을 조회할 수 있습니다. `way.change_output`으로 경계, 배율과 주사율을
바꿉니다. `way.remove_output`으로 보조 출력을 제거하면 전체 화면 창과 최대화한
창은 출력 1로 옮겨지고 이전 ID는 사라집니다. 기본 출력의 원점은 고정입니다.
클라이언트는 바인딩마다 모드 변경과 데스크톱 위치에 따른 표면의 진입·이탈
이벤트를 받습니다.

`scene.desktop(&frame, &server, id)`로 한 출력에 보이는 데스크톱을 만듭니다.
두 출력에 걸친 창은 출력별로 로컬 좌표, 보이는 영역과 갱신 영역이 다릅니다.
프레임 이력과 시계도 출력마다 따로 보관하세요. 해당 출력에 직접 배치할 때는
`scene.begin_output(&frame, &server, id)`를 호출하고 그릴 순서대로
`scene.place`를 호출합니다. 독립적인 크기의 대상에는 `scene.begin`을 사용합니다.

## 보관한 CPU 버퍼의 일부만 다시 그리기

```jihoop
import jway as way
import jway.scene as scene

fn update(s: *way.Server, prior: *scene.Frame, data: *u8, bytes: i64) -> bool {
    var next = zeroed(scene.Frame)
    var damage = zeroed(scene.Region)
    if !scene.desktop(&next, s, 1) ||
       !scene.changes(s, prior, &next, &damage) ||
       !scene.paint(s, &next, &damage, data, bytes) {
        *prior = zeroed(scene.Frame)
        return false
    }
    *prior = next
    true
}
```

두 버퍼를 번갈아 쓸 때도 목적지 버퍼마다 0으로 초기화한 `prior`를 하나씩
둡니다. 첫 프레임이나 모드 변경, 이력 유실 시에는 전체를 갱신합니다.
버퍼를 교체했거나 제출에 실패했다면 해당 버퍼의 이전 프레임을 초기화하세요.
`scene.render`로 전체 갱신 결과와 비교할 수 있습니다. 두 CPU 경로 모두
검은 바탕에 프레임의 논리 크기로 빈틈없이 채운 불투명 BGRA를 씁니다.

`scene.changes`는 이동, 배율, 클립, 쌓임 순서 변화와 표면별 갱신 영역을
반영합니다. 불투명한 레이어에 가린 부분은 건너뜁니다. 직접 만든 마스크로
뷰에 구멍이 생긴다면 갱신 영역을 계산하기 전에 `scene.translucent(&frame, view)`를
호출하세요. 배경과 창 장식의 변화는 `scene.add_damage`로 더합니다.
`scene.damage_pixels`는 겹치는 부분을 한 번만 셉니다.

jway는 커밋할 때 확정된 배율로 [표면과 버퍼의 갱신 영역](https://wayland.app/protocols/wayland#wl_surface:request:damage_buffer)을
합칩니다. `w.damage`는 원본 픽셀 단위입니다. `w.copied`는 마지막으로 원본을
갱신하면서 복사한 바이트 수입니다. 갱신 영역을 알리지 않았거나 크기, 배율,
형식이 바뀌면 원본 전체를 다시 읽습니다. `way.damage_since(w, old_frame, &region)`은
최대 8번의 갱신을 합치고 그보다 오래된 텍스처에는 전체 영역을 돌려줍니다.

[Vulkan](vulkan.md)에서는 사각형 단위 업로드를 지원하는 캐시에
`gpu.Partial(ui)`을 한 번 활성화하세요. 둥근 모서리나 원본 일부만 그리는
기능을 쓸 때는 `gpu.Shaped(ui)`도 활성화합니다. 어댑터의 `frame`은 입력 대상을 찾을
때와 같은 클립으로 보이는 레이어를 그립니다. 같은 원본을 반복해서 그려도
한 번만 업로드합니다. 이번에 전송한 바이트 수는 `cache.upload_bytes`에
기록됩니다. 빌린 평면을 쓰는 그리기는 다음 이벤트 처리 전에 끝내세요.

## 원하는 시점에 프레임 표시하기

`server.schedule_frames = true`로 설정하면 표시할 때까지 클라이언트 콜백을
미룹니다. 기본값에서는 헤드리스 드라이버처럼 커밋할 때 콜백을 처리합니다.

1. 출력마다 0으로 초기화한 `scene.Clock`을 둡니다. 다시 그릴 내용이 있을 때
   `scene.wait(&clock, &server, id, now)`는 남은 밀리초를 반환합니다. 지금
   그릴 수 있으면 0, 출력이나 시간이 잘못됐으면 −1입니다.
2. 단조 증가하는 밀리초 시각을 쓰거나 반환된 지연만큼 가상 시계를
   진행하세요. 늦어진 프레임은 지나간 주기를 건너뜁니다. 60Hz에서 0부터
   시작하면 다음 표시 시각은 17, 34, 50, 67ms입니다.
3. 표시에 성공하면 `scene.finish(&server, &frame, now)`와
   `scene.tick(&clock, &server, id, now)`를 호출합니다. 화면에 보이는 표면이
   해당 프레임을 만들 때까지 커밋한 콜백만 처리합니다. 여러 뷰와 출력에
   보여도 한 번만 호출합니다. 제거한 출력과 이전 세션의 프레임은 거부합니다.

프레임을 표시하는 도중 클라이언트 하나가 종료되어도 `scene.finish`는
다른 클라이언트에 계속 콜백을 보냅니다. 연결이 끊겨도 올바른 인자로
호출한 `way.frame_done`은 성공합니다. 다음 `way.poll`에서 연결이 끊긴
클라이언트의 자원을 해제하므로 그 전에 빌린 이미지를 쓰는 작업을
마치세요. `jihoop -C jway test scene/disconnect`로 확인할 수 있습니다.

`jihoop -C jway test scene outputs damage seat`로 버퍼 교대, 입력 재현,
출력 교체와 가상 시계의 콜백 시점을 검증할 수 있습니다.

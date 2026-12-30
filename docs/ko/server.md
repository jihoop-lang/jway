# Wayland 서버 내장하기

`jihoop add jway`로 라이브러리를 추가한 뒤 Jihoop에서 `import jway as way`로
불러오세요. `way.Server`를 0으로 초기화하고
`way.open(&server, path, width, height)`를 호출하세요. 경로는 전용 디렉터리의
사용하지 않는 절대 경로로 지정합니다. 직접 소켓을 넘길 때는 `null`로 열고
`way.attach(&server, fd)`로 연결합니다. 성공하면 연결된 유닉스 소켓의 소유권이
서버에 넘어갑니다. [외부 패키지 예제](../../tests/consumer.jhp)를 참고하세요.

[창 관리 정책](policy.md)에서는 포커스와 쌓임 순서를 제어하고 클라이언트의
요청을 처리하는 방법을 설명합니다. [화면에 표시한 프레임](scene.md)에서는
직접 정한 배치, 여러 출력, 부분 갱신과 가상 시계로 프레임 콜백을 처리하는
방법을 다룹니다. 두 기능 모두 CPU만으로 사용할 수 있습니다.

## 이벤트 처리와 화면 합성, 종료

- 한 스레드에서 `way.poll(&server, timeout_ms, extra_fd)`를 호출합니다.
  −1은 무한 대기 또는 추가 디스크립터 없음입니다. 반환값 2는 호출자 입력,
  1은 서버 작업, 0은 시간 초과, −1은 서버 오류입니다.
- 기본적으로 새 최상위 창에 포커스가 갑니다. 직접 선택하려면
  `server.auto_focus`를 `false`로 설정하세요. `way.find`는 화면에 나타난
  창을 반환합니다. 앱 ID도 비교하려면
  `way.find_toplevel(&server, title, app_id, pid)`를 쓰세요. 한 창에서 모든
  조건이 일치해야 합니다. 생략할 문자열에는 `null`을, 프로세스 ID에는 `0`을
  넘깁니다. 빈 문자열은 해당 값이 비어 있을 때만 일치합니다.
  이벤트를 처리하는 동안 클라이언트가 창을 닫거나 같은
  슬롯을 다시 쓸 수 있으므로 `id`를 보관하고 `way.window`로 다시 찾으세요.
- `way.render`는 창을 쌓인 순서대로 합성하고 화면 영역으로 잘라
  `width * height * 4`바이트를 씁니다. `way.close`가 스냅샷, 보관한 평면, 디스크립터와
  수신 소켓을 정리합니다.
- [헤드리스 드라이버](../../examples/driver.jhp)는 창 관리와 제어 루프의 예입니다.
  `out/jway /absolute/private/socket WIDTH HEIGHT`로 입력 제어기 없이
  서버를 실행할 수 있습니다. `--control`을 쓰려면 표준 입력으로 로컬 소켓을
  상속해야 합니다. `JWAY_TRACE=1`을 설정하면 들어오는 요청을 기록합니다.

## 장면과 다른 이벤트 루프

`way.scene(&server, &view)`는 `way.Scene`의 처음 `view.count`개 레이어를
기본 출력에서 뒤부터 앞으로 채웁니다. 최상위 창마다 팝업과 하위 표면도
포함됩니다. 완전히 화면 밖인 레이어는 건너뜁니다. 좌표와 크기는
논리 픽셀이고 일부가 잘린 창도 전체 사각형을 유지합니다.
공유 메모리와 복사한 버퍼의 `layer.pixels`는
미리 알파를 곱한 BGRA8이며 원본 크기는 `width * scale` × `height * scale`입니다.
`id`와 `frame`을 함께
확인하면 위치만 달라진 창의 텍스처를 재사용할 수 있습니다.

커밋한 내용이 있는지는 `way.mapped(w)`로 확인하세요.
[직접 가져오기](protocols.md)를 쓸 때 `layer.plane`이 있으면 우선 사용하세요.
`way.snapshot(w)`나 CPU 렌더링이 픽셀을 요청하기 전까지 `layer.pixels`는
비어 있을 수 있습니다. 성공한 스냅샷은 해당 커밋 동안 재사용합니다.
빌린 픽셀이나 평면을 읽고 그리는 작업은 다음 요청 처리나 서버 종료 전에 끝내세요.

- `server.revision`이 바뀌거나 부모가 다시 그리기를 요청하면 합성합니다.
- `way.hit(&server, x, y)`는 입력을 받는 표면 중 가장 앞쪽 표면을 찾습니다.
  해당 표면에 `way.pointer_focus`를, 그 표면의 `way.toplevel`에
  `way.keyboard_focus`를 호출하세요. 창을 옮길 때는 `way.motion_at`으로
  데스크톱 좌표를 전달하세요.
- `way.resize_output`은 기본 출력의 모드를 바꾸고 전체 화면 창과 최대화한
  창의 크기를 갱신합니다. `way.output(&server, 1)`로 이 출력을 조회하세요.
- `way.watches(&server, &set)`으로 `way.Watches`에 대기할 디스크립터를 받으세요.
  `set.pending`이면 즉시 처리합니다. 깨어나면 `way.poll(&server, 0, -1)`을 호출하고
  다음 대기 전에 목록을 다시 만드세요. 디스크립터는 서버가 관리합니다.

[Vulkan 컴포지터 만들기](vulkan.md)에서 전체 그리기 예제를 볼 수 있습니다.

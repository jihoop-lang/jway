# 프로토콜과 버퍼, 지원 범위

jway는 최대 클라이언트 16개, 표면 32개, [가상 출력](scene.md) 4개와
키보드와 포인터로 구성된 시트 하나를 지원합니다. 버퍼와 출력 모드의 실제
해상도는 8192×8192까지입니다. [DRM/KMS 예제](kms.md)는 모니터 한 대를
제어하고 지정한 evdev 장치에서 입력을 받습니다. 내장 서버는 GPU나 데스크톱
세션 없이 실행할 수 있습니다.

## 표면 역할과 입력

- [Wayland 기본 프로토콜](https://wayland.app/protocols/wayland) 중
  `wl_compositor` v4, ARGB8888·XRGB8888용 `wl_shm` v1, `wl_output` v3,
  `wl_subcompositor` v1, `wl_seat` v5를 지원합니다. 버퍼 방향은 기본값으로
  고정되고 정수 배율은 1~8입니다. 입력 영역과 불투명 영역은 요청 시 사본을
  만들어 커밋할 때 적용합니다. 각 영역은 서로 겹치지 않는 사각형 16개로
  표현할 수 있어야 합니다. 갱신 영역이 더 복잡해지면 넓게 합쳐 다시 그립니다.
- 하위 표면은 동기화된 상태로 시작합니다. 버퍼, 배율, 영역과 프레임 콜백은
  부모가 커밋할 때까지 기다립니다. 동기화를 풀어도 위치와 형제 사이의
  쌓임 순서는 부모가 커밋합니다. 조상 중 하나라도 동기화 상태면 자손도
  동기화됩니다. 부모를 없애면 자손도 화면에서 사라집니다.
- [xdg-shell v1](https://wayland.app/protocols/xdg-shell)은 최상위 창과
  중첩 팝업을 지원합니다. 팝업에는 화면에 표시한 xdg 부모와 필수 항목을
  설정한 포지셔너를 지정하세요. jway는 기준점, 펼칠 방향, 오프셋을 반영하고
  축마다 뒤집기, 이동, 크기 조절을 적용합니다. 팝업이 입력을 잡으려면 같은
  클라이언트가 받은 최근 누름 이벤트의 일련번호가 필요합니다.
  [포커스와 팝업 닫기](policy.md)를 참고하세요.
- 시트는 UTF-8 클립보드 선택과 text-input-v3를 지원합니다. 터치, 드래그 앤
  드롭, 회전한 버퍼, 부모 없는 팝업과 이후 xdg-shell 버전에 추가된 팝업
  재배치 기능은 지원하지 않습니다.

`jihoop -C jway test roles policy outputs`는 전용 소켓에서 이 동작과
이미 사라진 ID, 잘못된 요청을 검증합니다.

## DMA-BUF 지원

`options.zero_copy = true`로 선형 XR24와 알파를 미리 곱한 AR24
평면을 [Vulkan](vulkan.md)에서 직접 읽습니다. 컴포지터는 linux-dmabuf v3와
수정자 0을 알립니다. 클라이언트가 전달 방식을 선택하며 공유 메모리도 쓸 수
있습니다. 버퍼를 비동기로 생성해야 가져오기 실패를 통지받고 재시도할 수
있습니다. 즉시 생성 요청이 잘못되면 해당 클라이언트의 연결이 종료됩니다.

선형 XR24 또는 AR24 DMA-BUF 단일 평면을 받으려면 `jihoop -C jway build egl`로 빌드하고
`options.dma = true`를 쓰세요. `JWAY_EGL` 또는 `$JWAY-egl`을
`--dma`와 함께 실행합니다. 화면 없는 EGL, GLES 2와 호환 GPU가 필요합니다.
내장 서버에는 클라이언트가 연결하기 전에 [가져오기 구현](../../output/mod.jhp)을
등록할 수 있습니다. 서버를 닫을 때까지 해당 컨텍스트를 유지하세요.

`server.importer`는 불투명한 XR24 전용입니다. 미리 알파를 곱한
AR24도 지원하려면 `server.argb_importer`에 별도 구현을 등록하세요.
EGL에서는 같은 컨텍스트로 `egl.importer`와 `egl.argb_importer`를 만듭니다.
등록된 형식만 알리고 각 버퍼는 처음 선택한 구현으로 해제합니다.
[일부 Vulkan 클라이언트](vulkan.md)는 두 형식이 모두 필요합니다.

직접 렌더링할 평면을 유지하려면 XR24에는 `server.direct_importer`를,
AR24에는 `server.direct_argb_importer`를 등록하세요. 같은 형식의 복사
구현보다 우선합니다. 커밋마다 서버는 생산자의 쓰기 완료를 최대 1초 동안
기다립니다. 이 버퍼를 쓰는 마지막 표면이 버퍼를 바꾸거나 표시를 중단하면
`wl_buffer.release`를 보냅니다. 버퍼 객체가 사라져도 연결 대기 중이거나
표시 중인 평면은 유지합니다. 마지막 참조가 사라지면 디스크립터를 닫기 전에
`release`를 한 번 호출합니다. [장면 수명](server.md)도 참고하세요.

## 클라이언트 확인

```sh
jihoop -C jway test --groups
jihoop -C jway test --show protocol/drag
jihoop -C jway test protocol/pixels protocol/isolation protocol/scale
jihoop -C jway test control/stream control/isolation package/library
jihoop -C gui test headless/shm
jihoop -C jterm test headless/mouse wayland/composition wayland/resize
```

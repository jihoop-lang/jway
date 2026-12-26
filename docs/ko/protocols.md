# 프로토콜과 버퍼, 지원 범위

화면 하나에 xdg-shell 최상위 창, ARGB8888·XRGB8888 공유 메모리, 키보드와
포인터, UTF-8 선택 내용, text-input-v3를 지원합니다. 최대 클라이언트 16개,
표면 32개, 해상도 8192×8192까지 받습니다. 팝업, 하위 표면, 드래그 앤 드롭,
물리 입력 장치와 실제 모니터 출력은 지원 범위 밖입니다.

## DMA-BUF 지원

선형 XR24 또는 AR24 DMA-BUF 단일 평면을 받으려면 `jbuild -C jway build egl`로 빌드하고
`way.session(body, dma=true)`를 쓰세요. `JWAY_EGL` 또는 `$JWAY-egl`을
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
jbuild -C jway test --groups
jbuild -C jway test --show protocol/drag
jbuild -C jway test protocol/pixels protocol/isolation protocol/scale
jbuild -C jway test control/stream control/isolation package/library
jbuild -C gui test headless/shm
jbuild -C jterm test headless/mouse wayland/composition wayland/resize
```

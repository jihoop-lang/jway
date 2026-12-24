# 프로토콜과 버퍼, 지원 범위

화면 하나에 xdg-shell 최상위 창, ARGB8888·XRGB8888 공유 메모리, 키보드와
포인터, UTF-8 선택 내용, text-input-v3를 지원합니다. 최대 클라이언트 16개,
표면 32개, 해상도 8192×8192까지 받습니다. 팝업, 하위 표면, 드래그 앤 드롭,
물리 입력 장치와 실제 모니터 출력은 지원 범위 밖입니다.

## DMA-BUF 지원

선형 XR24 DMA-BUF 단일 평면을 받으려면 `jbuild -C jway build egl`로 빌드하고
`way.session(body, dma=true)`를 쓰세요. `JWAY_EGL` 또는 `$JWAY-egl`을
`--dma`와 함께 실행합니다. 화면 없는 EGL, GLES 2와 호환 GPU가 필요합니다.
내장 서버에는 클라이언트가 연결하기 전에 [가져오기 구현](../../output/mod.jhp)을
등록할 수 있습니다. 서버를 닫을 때까지 해당 컨텍스트를 유지하세요.

## 클라이언트 확인

```sh
jbuild -C jway test --groups
jbuild -C jway test --show protocol/drag
jbuild -C jway test protocol/pixels protocol/isolation protocol/scale
jbuild -C jway test control/stream control/isolation package/library
jbuild -C gui test headless/shm
jbuild -C jterm test headless/mouse wayland/composition wayland/resize
```

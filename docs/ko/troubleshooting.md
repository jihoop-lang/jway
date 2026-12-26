# 문제 해결

## 스크립트가 jway를 실행하지 못할 때

작업공간 루트에서 `JWAY`를 `jway/out/jway`의 절대 경로로 설정하고 실행 권한을 확인한 후 스크립트를 시작하세요.

## 첫 프레임이 보이지 않을 때

클라이언트의 `JIHOOP_GUI_ASSETS`와 Vulkan 드라이버를 확인하세요. 공유 메모리 경로에서는 Mesa lavapipe를 쓸 수 있습니다. `JWAY_TRACE=1`로 서버에 들어오는 요청을 확인하세요.

## Vulkan 출력 문제

`jway/out/jway-vulkan --device`로 실제 장치를 확인하세요. `llvmpipe`만 보이면
현재 프로세스에 GPU 렌더 노드 사용 권한이 있는지, 하드웨어용 드라이버가
설치됐는지, `VK_DRIVER_FILES`가 선택을 제한하는지 확인합니다. 하드웨어
`vkcube`에는 `--dma`를 사용하세요. [Vulkan 안내서](vulkan.md)를 참고하세요.

[전용 Wayland 화면 캡처하기](start.md) · [참고 문서](https://github.com/jihoop-lang/jway/blob/main/README.ko.md)

# DRM/KMS로 모니터 제어하기

[직접 출력 예제](../../examples/vulkan/display.jhp)는 Linux의 원자적 KMS로
모니터 한 대에 Vulkan 합성 결과를 표시합니다. 자체 소켓으로 Wayland
클라이언트를 받으며 부모 Wayland 화면은 필요하지 않습니다. 화면 설정
권한이 있는 DRM 카드나 유효한 DRM 리스가 필요합니다.

![VKMS가 표시 중인 프레임버퍼에 합성한 Wayland 창 두 개](@/kms-windows.png)

Linux 가상 모니터에서 캡처한 화면입니다. 두 클라이언트 모두 DMA-BUF
이미지를 보냈고, Vulkan이 커널에서 표시할 버퍼에 창과 포인터를 그렸습니다.
스크린샷을 만들 때만 별도 프로그램이 출력 결과를 읽었습니다.

## 커넥터 찾기

작업공간 루트에서 [Vulkan 빌드 안내](vulkan.md)를 따라 빌드하세요.
`/dev/dri/card1` 같은 기본 노드를 사용합니다. 아래 명령은 커널이 보관한
커넥터와 모드 정보를 읽고 Vulkan 장치를 선택합니다. 두 명령 모두 모드
변경을 요청하지 않습니다.

```sh
jway/out/jway-vulkan --outputs /dev/dri/card1
jway/out/jway-vulkan --device /dev/dri/card1
```

`474 HDMI-A-1 connected 2560x1440@60 active`가 표시됐다면 커넥터 ID는
`474`입니다. ID는 바뀔 수 있습니다. 아직 모드를 탐색하지 않았다면 상태가
`unknown`일 수 있습니다. `renderD128` 같은 렌더 노드로는 모드를 바꿀 수 없습니다.

실행기가 열린 카드나 리스를 디스크립터 7로 넘겨주면
`jway/out/jway-vulkan --outputs-fd 7`로 접근 가능한 커넥터를 조회하세요.
이 명령은 디스크립터를 복제해 사용합니다. `--outputs CARD`는 카드를
읽기 전용으로 엽니다. 다른 프로그램이 사용하지 않는 카드라면 읽기 전용으로
열었더라도 마지막 DRM 파일이 닫힐 때 Linux가 프레임버퍼 콘솔을 켤 수
있습니다. 실행기가 디스크립터를 열어 두면 이 전환을 피할 수 있습니다.

`--device`에 DRM 노드를 넘기면 `O_PATH`로 DRM 파일을 열지 않고 장치
번호를 읽습니다. KMS는 다른 GPU의 기본 우선순위가 높아도 출력에
연결된 GPU를 먼저 선택합니다. VKMS처럼 일치하는 장치가 없으면 기본
Vulkan 선택 방식을 따릅니다. 어느 경우든 프레임버퍼가 원자적 설정 검사를
통과해야 합니다.

## 세션 시작하기

다른 프로그램이 사용하지 않는 카드와 전용 입출력 장치를 준비하거나 해당
출력의 리스를 받으세요. 실행 중인 데스크톱의 기본 카드는 그대로 두세요.
컴포지터는 DRM 마스터 권한을 가져오거나 logind와 장치 접근을 협상하거나
가상 터미널을 전환하지 않습니다. 지정한 장치에 접근할 수 있는 사용자로
실행하고 소켓은 전용 디렉터리에 만드세요.

다음 명령은 **모니터의 화면을 바꿉니다**. 카드, 커넥터 ID, 키보드와 마우스
경로를 환경에 맞게 바꾸세요. 화면만 표시할 때는 `--input` 인수를 생략합니다.
출력된 소켓 경로를 클라이언트용 터미널에 복사하세요.

```sh
dir=$(mktemp -d)
echo "$dir/display"
jway/out/jway-vulkan --kms /dev/dri/card1 474 "$dir/display" \
  --input /dev/input/event3 --input /dev/input/event7 --zero-copy
rmdir "$dir"
```

커넥터 ID에 `0`을 지정하면 사용 가능한 모드를 가진 첫 번째 연결 출력을
선택합니다. 사용 중인 출력은 현재 모드를 유지하고, 비활성 출력은 모니터가
권장하는 모드를 우선합니다. 실행기가 열린 DRM 파일이나 리스를 디스크립터
7로 넘겨준 경우 `--kms /dev/dri/card1` 자리에 `--kms-fd 7`을 쓰세요.
해당 파일은 jway 전용으로 사용합니다. 리스에는 커넥터, CRTC와 기본 평면이
포함되어야 합니다.

클라이언트용 터미널의 작업공간 루트에서 [빌드한 gui 예제](start.md)를
실행하세요. 서버가 출력한 절대 경로를 사용합니다.

```sh
env -u WAYLAND_SOCKET WAYLAND_DISPLAY=/absolute/path/to/display gui/out/hello
```

창을 클릭하면 포커스가 이동합니다. 제목 표시줄을 끌어 창을 옮기거나
Space로 테마를 바꿔 보세요. Escape는 예제 앱을 닫습니다. 컴포지터를
끝내려면 연결한 키보드에서 Ctrl+Alt+Backspace를 누르거나 컴포지터에
SIGINT 또는 SIGTERM을 보내세요. 정상 종료 시 프레임버퍼를 해제하기 전에
이전 KMS 상태로 복원합니다. 리스가 취소되거나 모니터가 분리되거나
프로세스가 강제 종료되면 복원하지 못할 수 있습니다.

## 버퍼 전달 방식 고르기

| 옵션 | Wayland 입력 | KMS 출력 |
| --- | --- | --- |
| 생략 | 공유 메모리 | Vulkan DMA-BUF 직접 출력을 시도하고 실패하면 매핑한 KMS 버퍼 사용 |
| `--dma` | 공유 메모리 또는 EGL로 복사한 선형 DMA-BUF | 위와 동일 |
| `--zero-copy` | 공유 메모리 또는 Vulkan이 직접 읽는 DMA-BUF | 원자적 설정 검사를 통과한 Vulkan DMA-BUF 출력 버퍼 두 개 필요 |

입력부터 출력까지 픽셀을 복사하지 않으려면 클라이언트가 선형 XR24 또는
알파를 미리 곱한 AR24 평면 하나를 DMA-BUF로 보내야 합니다. 공유 메모리
클라이언트도 함께 실행할 수 있으며 이 창은 텍스처 업로드가 필요합니다.
컴포지터는 선형 XR24 기본 평면에 합성합니다. 전체 화면 창도 합성합니다.
시작 로그에 Vulkan 장치 이름과 `Vulkan DMA-BUF scanout` 또는
`mapped KMS buffers`가 표시됩니다. `--zero-copy`에서 직접 가져오기나
직접 출력이 불가능하면 첫 화면을 표시하기 전에 종료합니다. 옵션을 빼면
필요한 경우 합성된 화면을 CPU로 복사해 매핑한 버퍼에 쓸 수 있습니다.

`jway.output.scanout as scanout`과 `canvas as ui`를 불러오고
`module output = scanout.Scanout(ui)`를 선언합니다. KMS 출력과 픽셀 크기가
같은 오프스크린 캔버스를 열고 `output.prepare(&display, &window, false)`를
한 번 호출합니다. 두 버퍼 슬롯을 검사한 뒤 `Direct`, `Mapped`, `Unavailable`
중 하나를 반환합니다. 직접 출력만 허용하려면 true를 넘기세요. 그리기를
마치면 `output.present(&display, &window, mode)`를 호출합니다. 종료할 때는
캔버스보다 먼저 KMS 출력을 닫으세요. 여러 입력 장치의 키와 버튼 상태는
0으로 초기화한 `ev.Held` 하나에 `ev.change(&held, code, down)`으로 모읍니다.
처음 누를 때와 마지막으로 뗄 때만 true를 돌려줍니다.

[KMS API](../../output/kms.jhp)는 0으로 초기화한 `kms.Display`를 받습니다.
목록은 `kms.probe`로 조회하고 출력은 `kms.open`으로 준비합니다. 이름이
`_fd`로 끝나는 함수는 빌린 디스크립터를 복제합니다. 각 슬롯에서
`ui.export_dmabuf`로 출력 버퍼를 얻고 `kms.import_bgra`로 등록한 뒤,
내보낸 디스크립터를 닫고 `kms.test`를 호출하세요. `display.front`와 다른
슬롯에 그리고 `ui.present_dmabuf`, `kms.present` 순서로 표시합니다.
커밋이 완료된 후 반환하므로 직전 슬롯을 다시 쓸 수 있습니다. 대기 중에는
`kms.connected`로 연결을 확인하고 종료 시 `kms.close`의 반환값을 확인합니다.
[예제 루프](../../examples/vulkan/display.jhp)에 오류 처리도 있습니다.

예제에는 독립적인 CRTC와 기본 평면이 필요합니다. 같은 CRTC를 여러 출력이
공유하거나 해당 CRTC에 활성 오버레이나 커서 평면이 있으면 시작하지 않습니다.
출력 연결을 잃으면 종료합니다. 명시한 [evdev 장치](../../input/evdev.jhp)를
최대 8개까지 독점하지 않고 읽습니다. 키보드, 상대 포인터 이동, 버튼 세 개와
휠 스크롤을 지원합니다. 장치 자동 탐색, 터치, 연결 변경에 따른 재설정,
다중 모니터 배치는 예제 범위 밖입니다.

## 가상 머신에서 검증하기

화면 없이 `jihoop -C jway test kms/lifecycle kms/layout kms/linux vulkan/kms_cli`를
실행할 수 있습니다. DMA-BUF를 가져오고 내보낼 수 있는 Vulkan 드라이버에서는
`jihoop -C jway test vulkan_dma/scanout`으로 Wayland 소켓을 통해 두 번째
Vulkan 장치에 열 프레임을 전달하고 세 번째 장치에서 결과를 확인합니다.

다음 선택 검사는 **디스플레이 모드를 바꿉니다**. 격리한 가상 머신의 전용
가상 카드에서만 실행하세요. 검사를 시작하기 전에 드라이버를 확인합니다.
두 창 검사는 표준 입력으로 DRM 디스크립터를 넘깁니다. 마지막 검사에는
Vulkan DMA-BUF 가져오기와 직접 출력이 필요합니다.

```sh
export JWAY_KMS_VIRTUAL=/dev/dri/card0
jihoop -C jway test kms_virtual/flips kms_virtual/lease kms_display/window
jihoop -C jway test kms_dmabuf/window
```

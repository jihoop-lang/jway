# Vulkan Wayland 컴포지터 만들기

jway는 클라이언트 소켓, 창 상태, 커밋한 픽셀을 관리합니다. 창을 어디에 놓고
그 주변에 무엇을 그릴지는 컴포지터가 정합니다. [Vulkan 어댑터](../../output/vulkan.jhp)는
보이는 창마다 텍스처가 있는 사각형을 만들고 Vulkan으로 화면 경계를 잘라
창을 순서대로 합성합니다.

## 릴리스에서 받아 실행하기

실행 환경에는 Linux, glibc 2.34 이상, `libvulkan.so.1`, Vulkan 1.1 드라이버가
필요합니다. [v1.1.0](https://github.com/jihoop-lang/jway/releases/tag/v1.1.0)에서
CPU에 맞는 `jway-vulkan` 압축 파일(`x86_64` 또는 `aarch64`)과
짝이 맞는 `.sha256` 파일을 받으세요. 빈 디렉터리에 두 파일만 놓고 다음 명령을 실행하세요.

```sh
sha256sum -c jway-vulkan-*.tar.gz.sha256 && tar -xzf jway-vulkan-*.tar.gz
export JWAY_VULKAN="$PWD/bin/jway-vulkan"
"$JWAY_VULKAN" --version
"$JWAY_VULKAN" --device
```

## 소스에서 빌드하기

Jihoop 0.26.0 이상으로 작업 공간 루트에서 빌드하세요. 컴포지터는 별도 패키지인
[canvas](https://github.com/jihoop-lang/canvas/tree/2aeddbeee79c62e71a3ebf1e102bfc8d5fe56114)을 사용하므로 gui 저장소가 필요 없습니다.

```sh
export PATH="$PWD/jihoop/out:$PATH"
jihoop -C jway/examples/vulkan fetch --locked
jihoop -C jway build vulkan --offline
export JWAY_VULKAN="$PWD/jway/out/jway-vulkan"
"$JWAY_VULKAN" --device
```

## 장치 선택

장치 이름에 Radeon 같은 GPU 이름이 나오면 GPU로 렌더링합니다.
Mesa lavapipe는 보통 `llvmpipe`로 표시되며 CPU에서 Vulkan을 실행합니다.
소프트웨어 렌더링을 시도하려면 설치된 드라이버의 매니페스트 경로를
해당 명령에 지정하세요. 다음은 Linux x86-64 환경의 예입니다.

```sh
VK_DRIVER_FILES=/usr/share/vulkan/icd.d/lvp_icd.x86_64.json "$JWAY_VULKAN" --device
```

이 환경 변수를 물려받는 앱도 같은 드라이버를 사용합니다. 기본 정적
실행 파일 `jway`는 Vulkan 없이 자체 CPU 합성기를 씁니다. Vulkan 초기화에
실패하면 `jway-vulkan`은 오류를 알립니다.

## Wayland 데스크톱 안에서 실행하기

[실행 예제](../../examples/nested.jhp)는 전용 소켓을 만들고 부모
화면에 1280 × 800 창을 띄운 다음 첫 프레임이 그려지면 클라이언트를
시작합니다. 아래 명령은 하나씩 실행하세요. 첫 번째 명령에는
[빌드한 gui 예제](start.md)가 필요합니다. 두 번째 명령에는 Wayland를
지원하는 Vulkan Tools와 DMA-BUF를 읽을 수 있는 GPU가 필요합니다.

```sh
jihoop run --offline jway/examples/nested.jhp -- "$PWD/gui/out/hello"
jihoop run --offline jway/examples/nested.jhp -- --zero-copy vkcube --wsi wayland
```

창을 클릭하면 앞으로 올라옵니다. gui 예제의 제목 표시줄을 끌면 창이
이동합니다. [이벤트 루프](../../examples/vulkan/nested.jhp)는 부모 창이
받은 포인터, 스크롤, 물리 키 이벤트를 전달합니다. 서버는 클라이언트에
미국식 키맵을 제공합니다. 바깥 창을 닫거나 실행한 앱을 종료하면 세션이
끝납니다. 이 실행 방식으로 부모 데스크톱에 자동 입력을 보낼 수는 없습니다.

여러 앱을 띄우려면 첫 터미널에서 서버를 계속 실행하세요. 출력된 절대
경로를 두 번째 터미널에 복사해 각 앱의 `WAYLAND_DISPLAY`로 지정합니다.
높이 뒤에 `--zero-copy`를 붙이면 DMA-BUF를 직접 읽고 `--dma`를 붙이면
EGL로 가져옵니다.

```sh
dir=$(mktemp -d)
echo "$dir/display"
"$JWAY_VULKAN" --nested "$dir/display" 1280 800
rmdir "$dir"
```

```sh
env -u WAYLAND_SOCKET WAYLAND_DISPLAY=/absolute/path/to/display gui/out/hello
```

두 모드 모두 기존 컴포지터의 창 안에서 실행합니다. 전용 모니터와 키보드,
마우스를 쓰려면 [DRM/KMS 출력](kms.md)을 참고하세요.

## 헤드리스 화면 캡처하기

[전용 세션](session.md)에 `options.vulkan = true`를 지정합니다.
`way.output`이나 `way.screenshot`이 새 프레임을 요청하면 컴포지터가
합성합니다. 부모 화면 없이 실행할 수 있습니다.

```sh
jihoop run --offline jway/examples/hello.jhp -- "$PWD/gui/out/hello" jway/out/vulkan.bmp --vulkan
```

클라이언트의 버퍼 전달 방식과 컴포지터의 합성 방식은 따로 선택합니다.
GPU와 소프트웨어 Vulkan에서 모두 공유 메모리를 쓸 수 있습니다.
`options.dma = true`도 함께 지정하면 선형 XR24 및 AR24 [DMA-BUF](protocols.md)
평면을 받습니다. EGL로 평면을 읽어 서버의 스냅샷에 복사한 다음
Vulkan에 올리므로 이 경로에는 CPU 복사가 있습니다.

## DMA-BUF 직접 읽기

`options.zero_copy = true` 또는 `way.run_nested(ctx, argv, 1280, 800, options)`로
`--zero-copy`를 켭니다. 컴포지터는 `wl_buffer`마다 선형 이미지를 한 번
가져오고 다음 커밋에서 재사용합니다. 쓰기 작업에 걸린 암시적 펜스를
기다린 다음 그리며, 그리기가 끝나야 버퍼를 클라이언트에 반환합니다.
화면 전체에서 가져온 버퍼를 최대 128개까지 유지할 수 있습니다.
DMA-BUF 창과 공유 메모리 창을 함께 표시할 수 있습니다.

이 경로에서는 호환 클라이언트와 Vulkan 사이에 CPU 픽셀 복사가 없습니다.
헤드리스 캡처는 최종 합성 결과를 읽고, 중첩 창은 부모 화면에 표시할 때
공유 메모리가 필요할 수 있습니다. 출력 버퍼에도 직접 그리려면
[KMS](kms.md)에서 `--zero-copy`를 사용하세요. 필요한 기능이 없으면
컴포지터가 오류를 알립니다.

드라이버가 [명시적 DRM 수정자](https://docs.vulkan.org/refpages/latest/refpages/source/VK_EXT_image_drm_format_modifier.html)를
쓰는 선형 BGRA 이미지, DMA-BUF 외부 메모리, 외부 큐 소유권 이전을
지원해야 합니다. canvas는 가져오기 전에 커널의
[`DMA_BUF_IOCTL_EXPORT_SYNC_FILE`](https://docs.kernel.org/driver-api/dma-buf.html)로
디스크립터를 검사합니다.

## 직접 컴포지터 작성하기

canvas를 직접 의존성으로 추가하세요. 기존 `import jway.canvas as ui`는
`import canvas as ui`로 바꿉니다. 헤드리스 서버는 canvas와 gui 없이도 동작합니다.

jway와 나란히 만든 프로젝트의 `project.jhp`에 다음 의존성을
추가하세요. 경로는 매니페스트가 있는 디렉터리를 기준으로 합니다.

```text
pub fn dependencies() = [path("jway", "../jway"), path("canvas", "../canvas")]
```

다음 예제는 화면 없이 한 프레임을 그립니다. 클라이언트를 받으려면
`null` 대신 전용 소켓의 절대 경로를 넘기고 [서버 루프](server.md)를
돌리세요. [실행 가능한 컴포지터](../../examples/vulkan/main.jhp)도 참고하세요.
`vk.draw` 앞에서 배경을, 뒤에서 패널이나 커서를 그릴 수 있습니다.

```jihoop
import jway as way
import jway.output.vulkan as gpu
import canvas as ui
import std.io { println }

module vk = gpu.Vulkan(ui)

fn main() -> i64 {
    var s = zeroed(way.Server)
    var w = zeroed(ui.Window)
    var cache = zeroed(gpu.Cache(ui.Window, ui.Image))
    if !way.open(&s, null, 640, 480) { return 1 }
    if !ui.offscreen(&w, s.width, s.height) { way.close(&s); return 2 }
    let ok = ui.clear(&w, 0x18212e) && vk.draw(&s, &w, &cache) &&
             ui.fill(&w, ui.rect(0, 0, s.width, 4), 0x42b3a8) && ui.present(&w)
    if ok { println(ui.device(&w)) }
    way.close(&s)
    vk.release(&w, &cache)
    ui.close(&w)
    if ok { 0 } else { 3 }
}
```

서버와 출력 창의 조합마다 0으로 초기화한 캐시 하나를 유지합니다.
새 프레임에서는 바뀐 텍스처를 올리고 창을 옮기거나 순서를 바꿀 때는
재사용합니다. 화면에서 사라진 창의 텍스처는 다음 그리기에서 정리합니다.
서버나 출력 창을 재사용하기 전에 캐시를 해제하세요. 창을 닫으면 남은
이미지도 모두 해제됩니다.

타일링 레이아웃에서는 `ui.clear` 다음에
`vk.images(&s, &w, &cache, ids, images)`를 한 번 호출합니다. 매핑된 창의
ID 슬라이스와 길이가 같은 쓰기 가능한 `[var]ui.Image` 슬라이스를 넘기세요.
최대 `way.MAX_WINDOWS`개까지 받을 수 있습니다. 그릴 작업 공간의 창만
고르세요. 빈 목록은 업로드한 텍스처를 모두 해제합니다. 매핑되지 않은
ID가 있거나 업로드에 실패하면 false를 반환합니다. 성공했을 때만 결과를 쓰세요.

화면 밖에 있는 창도 같은 인덱스의 ID와 이미지가 짝을 이룹니다. 순서를
바꾸거나 같은 ID를 여러 번 사용해도 바뀌지 않은 픽셀은 다시 올리지 않습니다.
`ui.round_clip`, `ui.blit`, `ui.unclip`으로 각 타일을 그리세요. 직접 가져온
DMA-BUF를 포함한 모든 이미지는 캐시와 서버가 관리합니다. 폴링하거나 다음
프레임을 준비하거나 서버나 창을 닫기 전에 현재 프레임을 표시하세요.
[창 두 개를 그리는 예제](../../tests/vulkan.jhp)를 참고하세요.

직접 가져오려면 `vk` 선언 옆에 `module direct = gpu.Direct(ui)`를 추가하세요.
서버와 출력 창을 모두 연 뒤 첫 폴링 전에 `direct.install(&s, &w, &cache)`를
호출하고 결과를 확인합니다. 캐시의 주소를 유지하고 다음 폴링 전에 그리기를
마치세요. 서버를 먼저 닫은 다음 캐시와 창을 해제합니다.
[전체 예제](../../examples/vulkan/main.jhp)를 참고하세요.

글자, 위젯과 이미지 로딩이 필요한 데스크톱에서는 의존성만
`path("canvas", "../gui")`로 바꾸고 gui의 의존성을 받으세요. import와
그리기 루프는 그대로 쓸 수 있습니다. 다른 렌더러를 쓰려면 빌려온
[장면](server.md)을 순회하거나 `gpu.Canvas`에 맞는 모듈을 넘기세요.

## 바뀐 픽셀만 업로드하기

`module partial = gpu.Partial(ui)`를 선언하고 주소가 고정된 0으로 초기화한
캐시에 `partial.enable(&cache)`를 한 번 호출합니다. `vk.frame(&s, &w, &cache, &frame)`으로
[장면](scene.md) 전체를 그립니다. 마지막으로 표시한 장면과 비교해
`scene.changes`로 변경 영역을 계산하세요. 프레임을 초기화한 뒤 이전 위치와
새 위치, 덧그린 요소의 변경 범위를 `ui.damage`에 전달합니다. 부모 창에
배율이 적용되면 필터링할 가장자리까지 범위를 넓힙니다. 크기가 0인 사각형은
변경 없음, 호출 생략은 전체 갱신을 뜻합니다.

다음 제출이 성공할 때까지 마지막으로 표시한 장면을 입력 처리에 씁니다.
제출 뒤에 `ui.stats(&w)`를 읽으세요. `vulkan/damage`는 4×3 영역 두 개를
SHM에서 Vulkan으로 전달해 업로드가 96바이트인지 확인합니다.
`vulkan_dma/repair`는 DMA-BUF 두 개를 번갈아 쓰면서 타일을 옮기고
세 번째 장치에서 모든 출력 픽셀을 검사합니다.

## 컴포지터 검증하기

`jihoop -C jway test vulkan/canvas vulkan/scene vulkan/nested`로 독립 canvas 빌드와
전용 화면에서 두 창이 겹칠 때의 동작을 확인합니다. `vulkan/desktop`은
같은 코드를 전체 gui로 빌드하므로 gui의 의존성도 필요합니다. 이 세 검사는
GPU와 lavapipe에서 모두 실행할 수 있습니다.

선택 검사인 `vulkan_wsi/dma`와 `vulkan_wsi/shm`은 `vkcube --wsi wayland`를
실행합니다. 첫 번째에는 DMA-BUF를 지원하는 하드웨어가 필요합니다.
두 번째는 클라이언트에 lavapipe를 사용합니다. 드라이버 매니페스트가
`/usr/share/vulkan/icd.d` 밖에 있으면 `JWAY_LAVAPIPE`에 경로를 지정하세요.
`kwin_wayland`와 `dbus-run-session`이 있으면 `vulkan_wsi/kwin`으로 가상
부모 화면에서도 검증할 수 있습니다.
`vulkan_wsi/direct`, `vulkan_wsi/direct_nested`, `vulkan_dma/direct`로 직접
가져오기를 확인하고 `vulkan_dma/scanout`으로 화면을 바꾸지 않고 내보낸
프레임을 확인할 수 있습니다.

서로 다른 장치 이름을 표시하는 GPU가 두 개인 Mesa 시스템에서는
`jihoop -C jway test vulkan_peer/client vulkan_peer/compositor`로
클라이언트와 컴포지터에 번갈아 `DRI_PRIME=1!`을 지정해 두 번째 GPU를
선택합니다. 네 가지 창 크기에서 같은 버퍼의 합성 전후 픽셀을 비교합니다.
GPU 사이의 내부 전송은 드라이버가 관리합니다.

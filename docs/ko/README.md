# jway

Wayland 창을 배치하고 전용 화면에서 앱에 입력을 보내거나 장면을 합성하세요.

- [화면 캡처](start.md)
- [예제 보기](#예제)

## 가이드

- [작업 공간 전체 보기](overview.md) ![](@/jihoop/computer.svg) 실행 중인 창을 검색하고 이동한 뒤 프레임을 다시 살펴봅니다.
- [창 관리 정책](policy.md) ![](@/jihoop/chip.svg) 입력 대상과 쌓임 순서를 정하고 크기 변경 요청을 처리합니다.
- [장면과 출력](scene.md) ![](@/jihoop/board.svg) 배치와 입력 좌표를 일치시키고 변경 영역만 갱신합니다.

- [전용 세션](session.md) ![](@/jihoop/computer.svg) 전용 소켓으로 클라이언트를 실행하고 첫 프레임이 도착할 때까지 기다립니다.
- [서버 내장](server.md) ![](@/jihoop/chip.svg) Jihoop에서 이벤트 루프를 돌리고 열린 창을 추적해 화면 하나로 합성합니다.
- [화면 프로토콜](protocols.md) ![](@/jihoop/board.svg) 공유 메모리와 DMA-BUF의 차이, 지원하는 창 종류와 크기 제한을 살펴봅니다.

## 예제

전용 화면에 gui 예제를 띄우고 창 크기와 위치를 바꿔 봅니다. 입력은 이 화면 안에서만 보냅니다.

### 작업 공간 바꾸기

![창 세 개가 열린 중첩 데스크톱](@/overview.png)

Super+Space로 전체 보기를 열고 창을 검색하세요. [실행하기 →](overview.md)

### 화면 캡처

![960 × 640 전용 화면에서 창을 이동한 결과](@/hello.png)

창 주변 여백까지 화면 전체를 저장합니다. [시작하기 →](start.md)

### 창 크기 조절

```jihoop
let args = ctx.args
expect(args.len > 0)
let app = way.launch(d, [args[0]])
let w = way.window(d, "", app)
let frame = way.resize(w, 773, 491)
expect(frame.width == 773 && frame.height == 491)
```

세션 예제의 첫 인자로 앱 경로를 지정하세요. [전용 세션 →](session.md)

### 제목 표시줄 이동

```jihoop
way.drag(w, 30, 24, 126, 96, 8)
let moved = way.info(w)
expect(moved.x == 96 && moved.y == 72)
expect(args.len > 1)
way.screenshot(d, args[1])
```

원점에 있던 예제 창이 이동한 좌표를 확인합니다. [전용 세션 →](session.md)

## 참고 자료

- [Jihoox 앱 합성](jihoox.md) 자식 프로세스의 픽셀을 받아 창 크기와 포커스를 바꿉니다.
- [Vulkan 컴포지터](vulkan.md) 경량 canvas로 창을 합성하고 다른 Wayland 화면 안에서 실행합니다.
- [DRM/KMS 출력](kms.md) 모니터 한 대를 제어하고 Vulkan으로 DMA-BUF 이미지를 직접 합성합니다.
- [문제 해결](troubleshooting.md) 서버 실행 경로와 첫 프레임이 표시되지 않는 원인을 확인합니다.
- [gui](https://jihoop-lang.github.io/gui/ko/) 캡처에 사용한 Wayland 클라이언트를 만듭니다.
- [GitHub ↗](https://github.com/jihoop-lang/jway) jway 소스 코드와 예제, 테스트 계획을 살펴보세요.

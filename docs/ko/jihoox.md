# Jihoox 앱의 화면 합성

[Jihoox](https://github.com/jihoop-lang/jihoox) 백엔드는 창마다 자식 프로세스
하나를 직접 실행합니다. 자식은 자기 메모리에 그림을 그린 뒤 바뀐 픽셀을
부모에게 보냅니다. 컴포지터가 배치와 입력 전달, 출력을 담당합니다.
화면이 없는 환경에서도 검사할 수 있습니다.

## 두 앱 실행하기

Jihoop 0.30.0 이상을 사용합니다. jway와 Jihoox를 나란히 두고 상위 디렉터리에서
다음 명령으로 SDK를 준비하고 호스트 테스트를 실행하세요.

```sh
jihoop -C jihoox build sdk --offline
export JIHOOP_LIB="$PWD/jihoox/out/sdk/lib"
jihoop -C jway test --offline -O3 jihoox
jihoop -C jway build --offline --target jihoox -O3 --static-safety \
  examples/jihoox.jhp -o out/check-jway
unset JIHOOP_LIB
```

새 Jihoox 작업 디렉터리의 `root/bin/check-jway`에 `jway/out/check-jway`를
복사하고 부팅 볼륨을 빌드합니다. 게스트는 `/bin` 아래 프로그램에 실행 권한을
부여합니다. 부팅 후 프롬프트에서 예제를 실행하세요.

```text
jihoox> jihoox.run("/bin/check-jway")
Two Jihoox surfaces verified
Checked resize, focus, one-pixel damage and both exits
```

[예제](https://github.com/jihoop-lang/jway/blob/main/examples/jihoox.jhp)는
자기 자신을 두 번 실행합니다. 두 창의 제목과 모든 픽셀을 검사하고 한 창을
1024 × 768로 키웁니다. 다른 창에 키를 보내 픽셀 하나만 바뀌는지 확인합니다.
마지막으로 두 앱에 닫기를 요청하고 종료를 확인합니다.

## 컴포지터 구동하기

`import jway.jihoox as way`로 불러옵니다. 자식마다 0으로 초기화한
`way.Surface`의 주소를 고정하고 `std.process.Child` 핸들을 보관하세요.
`way.start(ctx, surface, child, words, width, height)`로 앱을 실행합니다.
이미 실행한 자식은 `way.attach(surface, pid, width, height)`로 연결합니다.
부모가 처음 창 크기를 보내면 `jihoox.window` 또는 `gui.jihoox`를 사용하는
자식이 자동으로 받습니다.

실행 중인 각 앱에 대해 `way.dispatch(surface)`를 호출합니다. 한 번에 대기 중인
이벤트 하나를 보내고 수신 패킷을 최대 하나 처리합니다. 큰 화면을 받는 중에도
다른 앱을 처리할 수 있습니다.

| 결과 | 다음 동작 |
| --- | --- |
| 0 | 다른 앱과 입력을 확인합니다. |
| `way.TITLE` | 저장된 이름이 유효한 동안 `way.title(surface)`로 읽습니다. |
| `way.PROGRESS` | 계속 수신합니다. 할 일이 없으면 `way.wait(surface, ms)`로 다음 줄 묶음을 잠시 기다립니다. |
| `way.FRAME` | `surface.width`를 한 줄의 길이로 삼고 `way.damage(surface)`에 해당하는 `surface.pixels` 영역을 합성합니다. |
| 음수 | 해당 클라이언트의 처리를 중단합니다. 종료 상태를 회수하고 `way.detach(surface)`로 메모리를 해제합니다. |

완성된 프레임만 공개됩니다. 다음 dispatch나 detach 전까지 픽셀을 빌릴 수 있습니다.
크기 변경을 기다리는 동안 마지막 프레임을 유지합니다. 이전 크기의 픽셀은
새 프레임에 섞이지 않습니다.

## 입력 보내기와 크기 변경

`way.focus(surface, active)`와 `way.input(surface, event)`를 사용합니다.
포인터 좌표는 먼저 창 내용의 원점을 기준으로 바꾸세요.
`way.configure(surface, width, height)`로 크기를 바꿉니다. 각 변은 최대 4096픽셀,
전체 면적은 최대 4096 × 2160픽셀입니다. `way.close(surface)`는 닫기를 요청합니다.
편집기가 저장 여부를 묻는 동안에도 앱이 종료될 때까지 dispatch를 계속 호출하세요.

이벤트 대기열에는 최대 128개를 보관합니다. 연속 이동을 합쳐도 키, 버튼과 휠
이벤트의 순서는 유지합니다. `link.AGAIN`이면 대기열을 처리한 뒤 수락되지 않은
이벤트를 다시 보내세요. 응답이 없는 앱에는 제한 시간을 두세요.
`detach`는 화면 메모리만 해제합니다. 자식 프로세스 종료와 회수는 별도로 처리합니다.
SDK는 64KiB 패킷에 64바이트 헤더와 32비트 픽셀을 한 줄씩 담습니다.
창 관리는 모두 사용자 공간에서 처리합니다.

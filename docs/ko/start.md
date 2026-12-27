# 전용 Wayland 화면 캡처하기

[Jihoop main 브랜치](https://github.com/jihoop-lang/jihoop/tree/main)에서 빌드한 컴파일러와
Git을 준비하세요. `jihoop install jway`로 헤드리스 컴포지터를 설치할 수 있습니다.
카탈로그와 프로젝트 작업은 `v0.19.0` 태그 이후에 추가됐습니다.

아래 예제를 실행하려면 Jihoop, gui와 jway 저장소를 나란히 두고 작업 공간 루트에서
`./jihoop/bootstrap/stage1`로 Jihoop을 빌드하세요. 예제 클라이언트에는 Vulkan이 필요합니다.

## 출력 확인

```sh
export PATH="$PWD/jihoop/out:$PATH"
jihoop -C gui fetch
jihoop -C jway build
jihoop -C gui build
export JWAY="$PWD/jway/out/jway"
"$JWAY" --version
export JIHOOP_GUI_ASSETS="$PWD/gui/assets"
jihoop run --offline jway/examples/hello.jhp -- "$PWD/gui/out/hello" jway/out/hello.bmp
```

버전 확인 명령은 `jway 0.2.1`을 출력합니다. `jway/out/hello.bmp`를 여세요. 테마를 바꾸고 창 크기와 위치를 조정한 결과가 960 × 640 이미지에 나타납니다. 자동 입력은 이 전용 세션에서만 사용하세요.

![예제 창을 이동한 뒤의 전체 화면](@/hello.png)

컴포지터까지 Vulkan으로 렌더링하거나 다른 Wayland 창에 띄우려면 [Vulkan 컴포지터 만들기](vulkan.md)를 따라 하세요.

[문제 해결](troubleshooting.md)

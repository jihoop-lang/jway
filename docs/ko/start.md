# 전용 Wayland 화면 캡처하기

Jihoop, Jihoop Script, jbuild, gui와 jway를 나란히 두고 도구를 빌드한 뒤 gui의 의존성을 받으세요. 예제 클라이언트에는 Vulkan이 필요합니다. 공통 상위 디렉터리에서 실행하세요.

## 출력 확인

```sh
export PATH="$PWD/jbuild/out:$PWD/jihoop-script/out:$PWD/jihoop/out:$PATH"
(cd jway/toolchain && jihoop fetch --local jihoop ../../jihoop)
jbuild -C jway build
jbuild -C gui build
export JWAY="$PWD/jway/out/jway"
"$JWAY" --version
export JIHOOP_GUI_ASSETS="$PWD/gui/assets"
jihoop-script run --offline jway/examples/hello.jhps -- "$PWD/gui/out/hello" jway/out/hello.bmp
```

버전 확인 명령은 `jway 0.1.1`을 출력합니다. `jway/out/hello.bmp`를 여세요. 테마를 바꾸고 창 크기와 위치를 조정한 결과가 960 × 640 이미지에 나타납니다. 자동 입력은 이 전용 세션에서만 사용하세요.

![예제 창을 이동한 뒤의 전체 화면](@/hello.png)

컴포지터까지 Vulkan으로 렌더링하거나 다른 Wayland 창에 띄우려면 [Vulkan 컴포지터 만들기](vulkan.md)를 따라 하세요.

[문제 해결](troubleshooting.md)

# jway

[English](README.md)

Jihoop으로 만든 작은 Linux Wayland 서버 라이브러리입니다.
[헤드리스 컴포지터](examples/headless.jhp)는 전용 유닉스 소켓을 쓰며
클라이언트에 입력 제어 프로토콜을 공개하지 않습니다. 작업 공간에서
`jbuild -C jway build`로 빌드하세요. 유닉스 리스너와 버퍼를 지원하는
최신 형제 Jihoop 저장소를 사용합니다.

기본 실행 파일은 Linux만 있으면 됩니다. 선형 XR24 DMA-BUF 단일 평면도
받으려면 `jbuild -C jway build egl`로 빌드하고 `out/jway-egl`에
`--dma`를 넘기세요. 이 선택 빌드는 화면 없는 EGL과 GLES 2를 씁니다.
서버를 내장할 때는 클라이언트가 연결하기 전에 직접 작성한
[가져오기 구현](output/mod.jhp)을 연결할 수 있습니다.

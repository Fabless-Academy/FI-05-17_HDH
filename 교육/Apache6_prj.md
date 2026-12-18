# APACHE6 멀티 카메라 안전 보조 대시보드

> APACHE6를 이용하여 전방 주행, 측면 하차, 후방 주차 보조를 대시보드를 이용하여 한 화면으로 볼 수 있도록 하는 앱 개발

- 팹리스 점프업 일경험 프로그램 5기 · Nextchip APACHE6 팀 프로젝트 (2026.12)
- [통합 실행 가이드](src/integration/README.md)

## 1. 개요

운전자가 주행 중 가려진 보행자, 문을 열 때 접근하는 물체, 후진 경로의 장애물을 한 화면에서 확인하도록 만든 APACHE6 앱이다.
전방과 좌우는 녹화 영상으로 같은 상황을 반복하고, 후방은 보드 카메라로 실시간 입력을 받는다.
모드별로 필요한 채널만 YOLOv8s 모델 하나로 추론해 경고와 근거 영상을 함께 표시한다.
VM 조작창에서 모드와 문 상태를 바꿀 수 있으며 차량 제동이나 문 잠금은 제어하지 않는다.

## 2. 시스템 구성

```mermaid
flowchart TD
  F[전방·좌우 녹화 영상] -->|FFmpeg| P
  R[후방 카메라] -->|카메라 캡처| P
  subgraph APACHE6
    P[채널별 RGB 파이프] --> M[모드별 입력 선택]
    M --> N[NPU · YOLOv8s]
    N --> A[추적 및 위험 판정]
    P --> G[GPU · EGL 렌더링]
    A --> G
    G --> D[Wayland 대시보드]
  end
  V[VM 조작창] -->|UDP 5601 모드| M
  V -->|UDP 5601 문 상태| A
  A -->|UDP 5600 경고 이벤트| V
```

전방·좌·우·후방 채널 번호는 각각 0·1·2·3이다. 640×384 RGB 영상을 채널별 파이프로 전달하고 입력 시각에 맞는 추론 결과를 화면에 표시한다. [시스템 구성과 인터페이스](docs/architecture.md)에서 데이터 흐름을 확인할 수 있다.

## 3. 역할 분담

| 이름 | GitHub | 담당 | 주요 결과 |
|---|---|---|---|
| 정광근 | [fourevere](https://github.com/fourevere) | 전방 주행 보조 | 보행자 경고, 경로, 탑뷰·리플레이 |
| 이영민 | [REDNeOnSpade](https://github.com/REDNeOnSpade) | 대시보드 | Wayland 계기판, 광류 기반 가상 속도·RPM |
| 홍다훈 | [HongDahun](https://github.com/HongDahun) | 측면 하차 보조 | 좌우 문 상태·접근 위험, 모드 전환·파이프 입력 |
| 이영현 | [younghyun0702](https://github.com/younghyun0702) | 후방 위험 예측 | 후방 실시간 추적·경고, 보정·지도 |

## 4. 주요 기능

| BASIC · 대기 | DRIVING · 보행자 경고 및 리플레이 |
|---|---|
| ![홈 화면](docs/images/basic.jpg) | ![전방 주행 화면](docs/images/driving.jpg) |
| **EXIT · 좌우 접근 경고** | **PARKING · 실시간 후방 입력** |
| ![하차 경고 화면](docs/images/exit.jpg) | ![후방 보정 전 화면](docs/images/parking.jpg) |

| 모드 | 입력과 동작 | 화면에서 확인할 내용 |
|---|---|---|
| DRIVING · 주행 | 전방 영상에서 보행자를 추적하고 가림과 경로 진입을 판단한다. | 경고 전후 약 1초씩을 0.5배속으로 재생한다. 탑뷰는 차량 기준 상대 위치를 보여 준다. |
| EXIT · 하차 | 좌우 접근 물체와 양쪽 문 상태를 함께 판단한다. | 좌우별 예상 도착 시간과 경고 테두리를 표시한다. 접근 상황에서 잠금을 풀거나 문을 열어 단계 변화를 확인한다. |
| PARKING · 주차 | 실시간 후방 영상에 보정된 경로와 위험 지도를 표시한다. | 예상 진입은 CAUTION, 현재 경로 점유는 STOP이다. 보정이 없으면 UNAVAILABLE로 표시한다. |
| BASIC · 대기 | 영상 표시와 추론을 중지하고 후방 입력 프로세스를 유지한다. | CAMERA OFF와 대기 안내가 표시된다. |

<details>
<summary>전방 경고 판정 기준</summary>

YOLOv8s가 전방 영상에서 보행자와 차량을 검출하고, ByteTrack이 같은 대상을 프레임 간에 추적한다. 전방 모듈은 보행자 박스의 아래쪽 중앙을 발 위치로 보고, 이동 방향과 속도로 주행 경로에 들어올 시점을 예측한다. 직진 시연에서는 영상에 설정한 사다리꼴을 주행 경로로 사용한다.

| 화면 표시 | 판정 기준 |
|---|---|
| SAFE | 입력이 정상이고 활성 경고가 없다. |
| CAUTION | 1초 안에 경로 진입이 예상되거나 접근 중인 보행자의 이동 가능 범위가 경로와 겹친다. 경로 안에서 근접·반복 관측 조건을 아직 충족하지 않은 경우에도 주의를 표시한다. |
| CAUTION · ESTIMATED | 차량에 가려진 보행자의 추정 영역이 주행 경로와 겹친다. |
| WARNING | 경로 안에 가까운 보행자가 보이고, 첫 관측부터 0.1초 이상에 걸쳐 같은 사람을 2회 이상 확인했다. |
| UNAVAILABLE | 검출 결과가 없거나 유효 시간이 지나는 등 입력을 확인할 수 없다. |

- **가림과 재등장** — 0.2초 이상에 걸쳐 3회 이상 관측한 보행자가 차량과 겹치다 사라지면 마지막 관측부터 최대 2초간 위치를 추정한다. 다시 보이면 관측한 위치로 위험을 재평가한다.
- **경고 유지** — 발 위치가 화면 위에서 높이의 76% 지점에 도달하면 근접으로 판단한다. 이미 근접한 사람을 연속 추적할 때는 기준을 74%로 낮춰 경계에서 경고가 깜빡이는 현상을 줄인다.
- **대시보드** — 여러 명이 보이면 가장 높은 경고 단계와 사유를 표시한다. 경고 전후 약 1초씩을 0.5배속으로 다시 보여 주고, 탑뷰에는 차량 기준 상대 위치를 표시한다.

</details>

## 5. 검증 결과

| 시험 | 방법 | 결과 |
|---|---|---|
| APACHE6 모드 전환 | VM에서 DRIVING → EXIT → PARKING → BASIC → DRIVING 전송 | 보드 로그에서 전환 4/4 확인. 주행 복귀 후 리플레이 재개 |
| 하차 경고 | 좌우 접근 영상에서 양쪽 문을 잠금 해제한 뒤 열기 | 양쪽 모두 CAUTION과 DANGER 기록 |
| 후방 실시간 입력 | S5K3B6 한 채널, 약 14초간 보드 로그 집계 | INPUT 418건, MATCH 417건. 보정 파일이 없어 위험 판정은 UNAVAILABLE |
| 모듈 시험 | VM에서 통합판에 포함된 기본 테스트 실행 | 전방 3/3, 측면 64/64 통과 |

시험 중 **Mali GPU 오류가 반복**됐다. [시험 조건과 한계](docs/verification.md)를 참고한다.

## 6. 빌드와 실행

### 6.1 Linux VM에서 소스 준비

시험 환경은 APACHE6 SR(EVT1) SDK V3.00.00, GNU Arm 10.2-2020.11 (GCC 10.2.1), Python 3, GNU Make, GNU patch다. GUI에는 Tkinter가 필요하다. 비공개 저장소에 접근 가능한 계정으로 VM에서 실행한다.

```sh
git clone --branch main --single-branch https://github.com/Fabless-Academy/FI-05-T03-Project.git
cd FI-05-T03-Project
```

### 6.2 ARM64 교차 빌드와 NFS 배포

`SDK_ROOT`는 `applications/common`이 있는 외부 SDK 루트다. 원본과 팀 패치를 조합해 임시 디렉터리에서 빌드한다. SDK를 수정했다면 원본을 별도로 풀고 `SDK_SOURCE_ROOT`를 지정하거나 `SDK_ARCHIVE`에 원본 tgz 경로를 지정한다. 기본 원본 압축 경로는 `$SDK_ROOT.tgz`다.

VM이 `/nfsroot`를 공유하고 전방과 좌우 영상 세 개를 `$HOME/videos`에 준비한 예시다.

```sh
export SDK_ROOT="$HOME/apache6-sr-linux_som_micro"
export DEST=/nfsroot/integ
sh scripts/build_integ.sh
mkdir -p "$DEST/videos"
cp "$HOME/videos/video_0129.mp4" "$HOME/videos/side_left_mix_640.mp4" \
   "$HOME/videos/side_right_sidewalk_640.mp4" "$DEST/videos/"
```

기본 후방 장치 `/dev/video10`을 쓰면 해당 설치 위치에서 얻은 바닥 보정점 네 개를 담은 파일을 `/nfsroot/integ/rear-camera.points`에 둔다. 보정 전에는 후방 위험 판정이 **UNAVAILABLE**로 표시된다.

### 6.3 APACHE6 보드에서 실행

카메라·NPU 드라이버, YOLOv8s 모델, FFmpeg와 런타임이 설치된 보드에서 Weston이 시작된 뒤 실행한다.
예시 IP는 VM `192.168.13.29`, 보드 `192.168.13.33`이다. NFS가 이미 연결되어 있다면 마지막 명령만 실행한다.

```sh
ifconfig eth0 192.168.13.33 netmask 255.255.255.0 up
mkdir -p /mnt/nfs
mount -t nfs -o vers=3,nolock,proto=tcp 192.168.13.29:/nfsroot /mnt/nfs
sh /mnt/nfs/integ/run_integ.sh DRIVING
```

### 6.4 VM에서 모드 전환 확인

저장소 루트에서 Tkinter 조작창을 열고 EXIT를 선택한 뒤 왼쪽 문 상태를 바꿔 보드의 좌우 표시를 확인한다.

```sh
sh scripts/dashboard.sh
```

GUI 없이 시험할 때는 `sh scripts/set_mode.sh EXIT --left unlocked`를 실행한다. UDP 송신 후 보드 화면에서 실제 전환을 확인한다. [통합 운영 가이드](src/integration/README.md)에 카메라 선택과 실행 옵션이 있다.

보드에서 바로 시작할 때는 런처 마지막 인수로 `DRIVING`, `EXIT`, `PARKING`, `BASIC` 중 하나를 지정한다. 실행 중에는 VM 조작창에서 전환한다. 종료는 보드 터미널에서 Ctrl+C를 누른다.

## 7. 폴더 구조

```text
.
├── README.md
├── docs/
│   ├── architecture.md
│   ├── verification.md
│   ├── troubleshooting.md
│   ├── presentation/
│   └── images/
├── src/
│   ├── integration/     통합 앱, SDK 패치 및 모드 연결
│   ├── front/           전방 주행 보조
│   ├── side/            측면 하차 보조
│   ├── back/            초기 후방 독립 시연
│   ├── apache6_rear/    후방 실시간 모듈·벤치마크
│   └── wayland_test/    단독 대시보드
├── scripts/            보드 배포용 빌드와 VM 제어
├── tests/              호스트 테스트 실행
└── .gitignore
```

통합 앱은 [src/integration/](src/integration/)을 기준으로 빌드한다. 팀원별 소스 및 테스트는
각 모듈에서 관리한다. 저장소 루트에서 `sh tests/run_host.sh`로 호스트 시험을 실행한다.

## 8. 한계와 개선 방향

- 후방 경고 구역은 카메라 설치 위치에 따라 달라진다. 설치가 바뀌면 바닥점을 다시 보정하고 실제 경로와 화면 경계를 대조해야 한다.
- 전방 경로는 직진 시연용으로 고정했다. 곡선 도로와 다양한 가림 상황에서 오경고와 미검출을 추가 측정해야 한다.
- 기존 통합판에서 광류와 대시보드를 켜고 약 5분 주행 중 커널 오류가 한 차례 발생했다. 최신 빌드의 장시간 안정성은 미검증이다. 광류와 화면 렌더링을 각각 끈 조건에서 재시험해 원인을 좁힐 예정이다. [문제 해결 기록](docs/troubleshooting.md)

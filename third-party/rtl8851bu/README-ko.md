# 동글 드라이버 소스 묶음: RTL8851BU (Korea Projection 1.8.2)

> **이 폴더에서:** 아래 "들어 있는 것"은 같은 폴더의 `rtl8851bu-source-1.8.2.tar.gz` 안에 있습니다(SHA-256 `c49d652b5c83ba84e160e8928ada12abc6b81a9ea1043f5163555883753b6c13`, 6.9MB). 저장소를 가볍게 하려고 묶어 두었습니다.

Korea Projection 1.8.2 패키지에 들어 있는 USB Wi-Fi 동글 드라이버(`8851bu.ko`)의 소스입니다.
드라이버는 GPL-2.0 오픈소스 [fofajardo/rtl8851bu](https://github.com/fofajardo/rtl8851bu)에 우리 패치를 얹어 만들었습니다.
이 묶음도 GPL-2.0을 따릅니다.

| 패키지 안 파일 | md5 | sha256 | 원본 커밋 |
|---|---|---|---|
| `drv/tcc897x/8851bu.ko` | `4436d364db796636a23eb4f2e88a8e90` | `ebace6056aa0ae3dbbbc12395473e7050bde8743c1f29df665518a4c081ae9b3` | `9e37e7a1101316a05d5daede91549ea779b64539` |
| `drv/tcc803x-a/8851bu.ko` | `b8ac5971a9aafa7718734bef642b433b` | `78f9ad7027053c9304824983afcbfa961ff29ceddf195fa5f68b73e55322ff25` | 같음 |

- 두 칩의 드라이버 소스와 패치는 같습니다. 커널 설정만 다릅니다.
- 원 드라이버 저장소: <https://github.com/fofajardo/rtl8851bu> (GPL-2.0, 라이선스 전문은 `rtl8851bu/LICENSE`)

## 들어 있는 것

- `rtl8851bu/`: 원본 커밋에 우리 패치를 적용한 드라이버 소스 전체입니다.
- `kp-8851bu.diff`: 원본 커밋과 달라진 부분 전체입니다.
  - USB 장치 표에 Realtek 기본 번호 한 줄을 더했습니다(리눅스 본가 rtw89 장치 표에 있는 번호).
  - 3.18 커널·gcc 4.7로 컴파일되게 하는 호환 두 곳이 있습니다. `strscpy` 대신 함수를 두었고, 경고 횟수 변수를 32비트 원자 연산으로 덮어쓰던 곳을 고쳤습니다.
  - 보호 패치: 뽑을 때 보호, 내리는 중 열기 막기, 장치가 떨어진 뒤 수신 멈춤, 기록.
- `scripts/kp-8851bu.sh`: 위 패치를 원본 소스에 얹는 스크립트입니다(두 번 돌려도 같음).
- `scripts/hdr-patch.sh`, `scripts/hdr-patch-803x.sh`: kernel.org 커널 헤더의 구조체에 필드를 더해 내비 커널과 배치를 맞춥니다. 동작 코드는 바꾸지 않습니다.
- `scripts/config.frag`: tcc897x 커널 설정 조각입니다.
- `scripts/kernel-tcc897x.diff`, `scripts/kernel-tcc803x.diff`: 위 스크립트가 커널 소스에 만드는 변경 전체입니다.
- `tcc897x/kernel.config`: tcc897x 빌드에 쓴 커널 설정입니다(`vexpress_defconfig` + `scripts/config.frag`, sha256 `ad004022010764b0472956dfbda432125a8251c855359d94576726db20068f88`).
- `tcc803x/kernel.config`: tcc803x 차의 커널 설정(`/proc/config.gz`를 푼 것, sha256 `d35af8a0e9d098a47720ea66de594f21691d3d9608ce388ed199e0a5f82f9913`)입니다. 설정 파일에는 개인정보가 없습니다.
- `build-tcc897x.sh`, `build-tcc803x.sh`: 빌드 스크립트입니다.
- 커널 준비 방법, 헤더 패치, 커널 설정은 `third-party/rtl88x2bu/` 묶음과 같습니다. 두 드라이버가 같은 커널 트리로 빌드됩니다.

## 빌드에 필요한 것(묶음에 넣지 않음, 모두 공개 자료)

- 리눅스 x86_64. 우리는 Ubuntu 20.04 컨테이너에서 빌드했습니다.
  - 꾸러미: `build-essential bc kmod cpio xz-utils git perl libncurses-dev libssl-dev bison flex libelf-dev`
- 커널 소스: kernel.org `linux-3.18.24.tar.xz`
  - sha256 `ed54cf8c3ac6b95fc17b07b3a236bc42719c96fee08fe696cabfb5b8e07f8c1b`
- 툴체인: AOSP `platform/prebuilts/gcc/linux-x86/arm/arm-eabi-4.7`(kitkat-release), `arm-eabi-gcc (GCC) 4.7`
  - 우리가 쓴 `bin/arm-eabi-gcc`의 sha256: `89a07707b49062910fdec9b55a7fb920809638fde0517a70cf669cb6e4d3661b`

## 빌드

```bash
KTAR=/path/linux-3.18.24.tar.xz TC=/work/tc bash build-tcc897x.sh
```

```bash
KTAR=/path/linux-3.18.24.tar.xz TC=/work/tc bash build-tcc803x.sh
```

- 패키지의 `.ko`와 md5까지 같게 하려면 기본 경로를 그대로 쓰세요. `.ko` 안에 빌드 경로가 문자열로 들어가기 때문입니다.
  - tcc897x: 커널 `/work/d2/k-tcc897x`, 드라이버 `/work/d2/d-tcc897x-pkp`
  - tcc803x: 커널 `/work/d2/k-tcc803x`, 드라이버 `/work/d2/d-tcc803x-pkp`
- 경로는 `K`, `D`로 바꿀 수 있습니다. 바꾸면 경로 문자열만 달라집니다.
- 스크립트는 끝에 디버그 정보를 떼고(`strip --strip-debug`, 원 소스 Makefile과 같음) 결과 md5와 패키지 md5를 함께 보여 줍니다.

## 다시 빌드하면 md5가 다른 이유

- 드라이버가 컴파일 날짜·시각(`__DATE__`, `__TIME__`)을 문자열로 넣습니다. 그래서 빌드할 때마다 그 문자열이 바뀌고, 이에 따라 `.note.gnu.build-id`도 바뀝니다. gcc 4.7은 `SOURCE_DATE_EPOCH`를 지원하지 않습니다.
- 패키지 빌드 때 값은 tcc897x `Nov 28 2026 17:22:14`, tcc803x `Nov 28 2026 17:29:00`입니다.
- 이 값을 고정하면 md5까지 패키지와 같아집니다. 아래처럼 고정 파일을 만들어 `USER_EXTRA_CFLAGS`로 넘깁니다(tcc897x 예).

```bash
printf '#undef __DATE__\n#define __DATE__ "Nov 28 2026"\n#undef __TIME__\n#define __TIME__ "17:22:14"\n' > /tmp/pin.h
```

```bash
KTAR=/path/linux-3.18.24.tar.xz TC=/work/tc USER_EXTRA_CFLAGS="-g -Wno-builtin-macro-redefined -include /tmp/pin.h" bash build-tcc897x.sh
```

- 확인(2026-11-29 KST): 빈 Docker 볼륨에서 이 묶음과 위 공개 자료만으로 두 칩을 다시 빌드했습니다. 날짜·시각을 고정하니 두 `.ko` 모두 패키지와 md5가 같았습니다.

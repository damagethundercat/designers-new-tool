# 디자이너를 위한 \*움직이는\* 도구

- 영상 보기: https://damagethundercat.github.io/designers-moving-tool/
- 실시간 WebGL: [캐러셀](https://damagethundercat.github.io/designers-moving-tool/carousel/) · [포스터](https://damagethundercat.github.io/designers-moving-tool/poster/)

| 경로 | 내용 |
|---|---|
| `media/` | 캐러셀 6장 이미지(PNG)와 12초 루프 영상(MP4), 1080×1350 |
| `carousel/index.html` | 캐러셀 원본과 메타볼 셰이더 |
| `poster/` | 포스터 v4 원본과 이미지 |

## 메타볼 파라미터

WebGL2 프래그먼트 셰이더에서 구(SDF)를 smooth-min으로 합치고 레이마칭합니다. 02–06의 값은 `carousel/index.html`의 `FS` 안에 있습니다. 01 커버는 아래 렌즈 표를 보세요.

**재질** (`main()`)

| 이름 | 값 | 역할 |
|---|---|---|
| `uDisp` | 0.66 | 아래 글자·이미지의 굴절 정도 |
| `uBlur` | 0.59 | 굴절 상의 흐림, 바깥 안개의 폭, 그레인 |
| `uGlow` | 0.24 | 안쪽 흰 글로우와 가장자리 밝기 |
| sheen | 0.44 | 왼쪽 위 하이라이트 |
| rim | 0.70 | 가장자리 프레넬 |

**형태** (`mapOverviewOrbs` / `mapTutorsOrbs` / `mapWeekScene`)

| 이름 | 값 | 역할 |
|---|---|---|
| `k` (02) | 0.178 | 덩어리끼리 달라붙는 정도. 클수록 부드럽게 이어짐 |
| `kGiant` / `kFloat` (04–06) | 0.145 / 0.135 | 바닥 구름 / 떠 있는 방울 |
| `r0`–`r6` | 0.095–0.210 | 각 구의 반지름 |
| `spread` | 최대 1.34 | 한 주기 동안 벌어지는 정도 |

**01 커버 렌즈** (마지막 `<script>`의 `Tunables`): 물방울 안에서만 `*가변적* 소프트웨어`와 앱 아이콘이 보입니다.

| 이름 | 값 | 역할 |
|---|---|---|
| `LOOK.blend` | 0.15 | 덩어리끼리 달라붙는 정도. 작을수록 굴곡이 뚜렷함 |
| `LOOK.glow` | 0.24 | 글로우 |
| `LOOK.crease` / `LOOK.form` | 0.55 / 0.30 | 접히는 골의 그늘 / 빛 반대편 그늘 |
| `FIELD_SCALE` / `SIZE` | 1.36 / 1.14 | 덩어리 굵기 / 덩어리 간격 |
| `TRAVEL_Y` | 0.56 | 위아래로 움직이는 폭 |
| `LENS_WEIGHT` | 560–900 | 렌즈 안 글자의 가변폰트 굵기 |

**색** (`evalPalette`, 팔레트 0): `#0547F0` → `#248FFF` → `#5CE6FF`, 림 `#C2E8FF`

**움직임**: 12초 주기(`uTime / 12.0`). 영상도 이 한 주기라 끊김 없이 반복됩니다.

**URL 옵션**: 캐러셀 `?paused=1&t=6.61&palette=0..2`, 포스터 `?clean=1&palette=&scale=&blend=&disp=&blur=&glow=`

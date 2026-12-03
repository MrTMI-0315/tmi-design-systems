# PIXEL LAB 디자인 시스템: 브레드보드 게임기 교육과정

- **기준 문서**: `브레드보드게임기_교육패키지(v0.1)/01_교육과정_기획제안서.html`
  - 원본은 `_build/src/01_교육과정_기획제안서.html`이다. `_build/build.py`가 여기에 `assets/svg/*.svg` 4개(wiring·pinmap·spi_i2c·journey)를 넣어 위 파일을 만든다.
  - PDF판은 `01_교육과정_기획제안서.pdf`(Chrome 인쇄)다.
- **스타일 파일**: `res/pixellab.css`(공통), `res/doc.css`(문서 레이아웃), 기획서 안 `<style>`, `res/console.js`(게임기 그림 주입 CSS와 canvas)
- **만든 방법**:
  - `_추출/extract.py`가 위 파일에서 실제로 쓰인 값을 센다(`values.json`).
  - `_추출/build_ds.py`는 토큰 한 벌에서 `tokens.json`, `tokens.css`, 이 문서의 표, `preview.html`을 만든다.
  - 원본 파일은 읽기만 했다.
- **토큰 수**: color 114 · color_unique_hex 108 · role 15 · font 41 · family 3 · type_steps 20 · print_steps 6 · font_files 5 · space 19 · radius 11 · shadow 6 · border 8 · svg_stroke 8 · layout 10 · motion 5 · total 237
- **표기**:
  - `(새)`는 원본에 변수가 없어서 리터럴 값에 새로 붙인 이름이다. 표시가 없으면 `pixellab.css :root`에 있는 이름 그대로다.
  - `[추정]`은 원본에서 직접 확인하지 못한 판단이다.

## 1. 원칙

원본 글에서 옮긴 것만 적었다.

1. **모눈 노트, 굵은 잉크 선, 형광펜, OLED 화면.** `pixellab.css` 머리말에 있는 말이다.
   - 바탕: 연회색 종이에 24px 모눈을 깐다.
   - 선: 모든 테두리는 같은 잉크색(`--ink`) 2.5px 선이다.
   - 그림자: 흐림 없는 오프셋 그림자(5px·3px)를 쓴다.
   - 형광펜: 강조는 형광펜처럼 글자 아래 40%만 칠한다(`.hl`).
2. **굵은 잉크선, 오프셋 그림자, 선 색 규칙.** `BRIEF_v1맞춤.md`와 `BRIEF_강의자료.md`에서 정한 것이다.
   - 그림은 `#15171C` 3~4px 선과 평면 팔레트 색으로 그린다.
   - 그림자는 `feDropShadow dx=6 dy=6 stdDeviation=0`이다.
   - 라벨 글꼴은 `Galmuri11, Pretendard, sans-serif`다.
3. **픽셀 글꼴은 머리, 고딕은 몸.**
   - 제목, 번호, 라벨, 표 머리, 버튼은 `--pixel`(Galmuri11)로 쓴다.
   - 본문은 `--sans`(Pretendard)로 쓴다.
   - 이렇게 나누는 규칙은 CSS에서 `font-family: var(--pixel)` 35곳, `var(--sans)` 1곳(body)에 그대로 드러난다.
4. **색은 평면색과 옅은 면 한 쌍으로 쓴다.**
   - 강조 7색(cyan·pink·yellow·mint·violet·orange·red)마다 `-soft` 옅은 면이 하나씩 있다.
   - 상자 바탕(`.bg-*`, `.tag.*`, `.pill.*`)에는 옅은 면을 쓴다.
   - 버튼과 그림에는 원색을 쓴다.
5. **한국어 줄바꿈은 `word-break: keep-all`로 한다.** 단어 중간에서 끊지 않는다(`pixellab.css` body).

## 2. 색

### 2-1. 팔레트 전체

#### base

| 토큰 | HEX | 쓰임 | 출처 |
|---|---|---|---|
| `--paper` | `#FAFBFC` | 문서 바탕(모눈 노트 종이) | pixellab.css --paper |
| `--grid` | `#E3E7EC` | 바탕 모눈선(24px 간격) | pixellab.css --grid |
| `--ink` | `#15171C` | 글자·선·그림자 공통 잉크 | pixellab.css --ink |
| `--ink-2` | `#3B4250` | 보조 글자(lede, hero sub). 배선도 구멍 830개도 이 색 | pixellab.css --ink-2 |
| `--muted` | `#6B7280` | 흐린 글자(캡션, 설명) | pixellab.css --muted |
| `--white` | `#FFFFFF` | 카드·표·버튼 표면 | pixellab.css --white |
| `--cyan` | `#12B5EA` | 강조 하늘 | pixellab.css --cyan |
| `--glow` | `#7FF4FF` | OLED·화면 빛(코드 숫자, 콘솔 화면 글자) | pixellab.css --glow (변수 참조 0회, 같은 hex를 리터럴로 씀) |
| `--pink` | `#FF4F8B` | 1차 강조(kicker, 콜아웃 띠, 슬라이더) | pixellab.css --pink |
| `--yellow` | `#FFD43B` | 형광펜·대표 노랑(번호 배지, 주차 숫자, 게임기 몸체) | pixellab.css --yellow |
| `--mint` | `#16C79A` | 통과·성공 | pixellab.css --mint |
| `--violet` | `#7C5CFF` | 보라 강조 | pixellab.css --violet |
| `--orange` | `#FF8A3D` | 주황 강조 | pixellab.css --orange (변수 참조 0회, 같은 hex를 SVG·console.js 리터럴로 씀) |
| `--red` | `#E5383B` | 경고·충돌 | pixellab.css --red |

#### soft

| 토큰 | HEX | 쓰임 | 출처 |
|---|---|---|---|
| `--cyan-soft` | `#DDF5FD` | 하늘 옅은 면 | pixellab.css --cyan-soft |
| `--pink-soft` | `#FFE3EE` | 분홍 옅은 면 | pixellab.css --pink-soft |
| `--yellow-soft` | `#FFF6CC` | 노랑 옅은 면(목차 hover) | pixellab.css --yellow-soft |
| `--mint-soft` | `#D9F7EE` | 민트 옅은 면 | pixellab.css --mint-soft |
| `--violet-soft` | `#ECE7FF` | 보라 옅은 면 | pixellab.css --violet-soft |
| `--orange-soft` | `#FFE9DB` | 주황 옅은 면 | pixellab.css --orange-soft |
| `--red-soft` | `#FDE2E2` | 빨강 옅은 면(조건 불충족 칸) | pixellab.css --red-soft |

#### support

| 토큰 | HEX | 쓰임 | 출처 |
|---|---|---|---|
| `--highlight-pink` (새) | `#FFC2D7` | 형광펜 분홍(.hl.pink) | pixellab.css .hl.pink |
| `--highlight-cyan` (새) | `#A9E9FB` | 형광펜 하늘(.hl.cyan) | pixellab.css .hl.cyan |
| `--table-rule` (새) | `#D5DAE1` | 표 칸 사이 가는 선 | doc.css table.t td |
| `--table-stripe` (새) | `#F7F8FA` | 표 짝수 줄 바탕 | doc.css table.t tr:nth-child(even) |
| `--dashed-rule` (새) | `#CBD2DA` | 체크리스트 점선 | pixellab.css .checklist |
| `--hit` (새) | `#FFF3C4` | 충돌 위젯 맞음 바탕 | pixellab.css .collide .hit |
| `--cell-off` (새) | `#F1F3F6` | 비트 격자 꺼진 칸 | pixellab.css .bg-cells .cell |
| `--mint-deep` (새) | `#12A985` | 배터리 막대 줄무늬 | pixellab.css .battery |

#### code

| 토큰 | HEX | 쓰임 | 출처 |
|---|---|---|---|
| `--code-bg` (새) | `#12141A` | 코드 상자 바탕 | pixellab.css .code |
| `--code-text` (새) | `#E8ECF3` | 코드 글자 | pixellab.css .code |
| `--code-bar-rule` (새) | `#2A2F3A` | 코드 상단 막대 아래 선·복사 버튼 바탕 | pixellab.css .code .bar |
| `--code-bar-text` (새) | `#9AA4B2` | 코드 상단 막대 글자 | pixellab.css .code .bar |
| `--code-copy-border` (새) | `#3A4150` | 복사 버튼 테두리 | pixellab.css .code .copy |
| `--syntax-comment` (새) | `#7C8798` | 주석 | pixellab.css .code .c |
| `--syntax-keyword` (새) | `#FF7AA8` | 예약어 | pixellab.css .code .k |
| `--syntax-string` (새) | 별칭 `--yellow` = `#FFD43B` | 문자열(= yellow) | pixellab.css .code .s |
| `--syntax-number` (새) | 별칭 `--glow` = `#7FF4FF` | 숫자(= glow) | pixellab.css .code .n |
| `--syntax-function` (새) | `#8CF0C6` | 함수 | pixellab.css .code .f |

#### wire

| 토큰 | HEX | 쓰임 | 출처 |
|---|---|---|---|
| `--wire-3v3` (새) | 별칭 `--red` = `#E5383B` | 빨강 = 3V3 전원 | BRIEF 선 색 규칙, gen_svgs.py C.red |
| `--wire-gnd` (새) | 별칭 `--ink` = `#15171C` | 검정 = GND | BRIEF, gen_svgs.py C.black |
| `--wire-spi` (새) | `#2F72DB` | 파랑 = SPI 클럭·데이터 | BRIEF, gen_svgs.py C.blue |
| `--wire-control` (새) | 별칭 `--violet` = `#7C5CFF` | 보라 = TFT 제어·LED | BRIEF, gen_svgs.py C.violet |
| `--wire-analog` (새) | `#F2B705` | 노랑 = 아날로그(가변저항·조이스틱) | BRIEF, gen_svgs.py C.yellow |
| `--wire-digital` (새) | 별칭 `--mint` = `#16C79A` | 초록 = 디지털 입력(버튼) | BRIEF, gen_svgs.py C.green |
| `--wire-pwm` (새) | 별칭 `--orange` = `#FF8A3D` | 주황 = PWM(부저) | BRIEF, gen_svgs.py C.orange |
| `--wire-neutral` (새) | 별칭 `--code-bar-text` = `#9AA4B2` | 회색 = 저항 다리 등 중립선 | gen_svgs.py C.gray |

#### diagram

| 토큰 | HEX | 쓰임 | 출처 |
|---|---|---|---|
| `--bb-body` (새) | `#F6F6F2` | 브레드보드 몸체 | svg wiring |
| `--bb-gutter` (새) | `#E3E5E1` | 브레드보드 가운데 홈 | svg wiring |
| `--bb-hole` (새) | 별칭 `--ink-2` = `#3B4250` | 브레드보드 구멍(= ink-2) | svg wiring rect rx=1 ×830 |
| `--pcb-green` (새) | `#1E7A45` | Pico 기판 | svg wiring, console.js .c-pico |
| `--pcb-label` (새) | `#E8F6EE` | Pico 기판 위 글자 | svg wiring ×44 |
| `--usb-metal` (새) | `#C9CED6` | USB 단자 | svg wiring |
| `--pin-used` (새) | 별칭 `--yellow` = `#FFD43B` | 쓰는 핀(= yellow) | gen_svgs.py |
| `--pin-unused` (새) | `#C8A93E` | 안 쓰는 핀·헤더 금속 | gen_svgs.py ×24 |
| `--pin-off` (새) | `#D9DDE3` | 핀맵 안 쓰는 핀 원 | svg pinmap |
| `--pin-chip` (새) | 별칭 `--grid` = `#E3E7EC` | 핀맵 '쓰지 않음' 칩(= grid) | svg pinmap |
| `--tft-board` (새) | `#1F4FA8` | TFT 모듈 기판(그림) | gen_svgs.py, console.js .c-screen |
| `--joy-base` (새) | `#262B35` | 조이스틱 바닥 | gen_svgs.py |
| `--joy-board` (새) | `#1A1C22` | 조이스틱 기판(배선도 v1) | svg wiring |
| `--joy-cap` (새) | `#0E1014` | 조이스틱 캡(배선도 v1) | svg wiring |
| `--joy-ring` (새) | `#4A5263` | 조이스틱 테두리 | svg wiring |
| `--pot-body` (새) | `#2A63C9` | 가변저항 몸체(배선도 v1, 렌더와 같은 값) | svg wiring, model.py pot_blue |
| `--pot-knob` (새) | `#25272E` | 가변저항 손잡이 | svg wiring, model.py knob |
| `--button-base` (새) | `#2A2F3A` | 택트 스위치 몸체 | gen_svgs.py |
| `--resistor` (새) | `#E9D3A8` | 저항 몸체 | gen_svgs.py |
| `--band-brown` (새) | `#7A3E12` | 저항 띠 갈색 | svg wiring |
| `--band-red` (새) | `#D3262A` | 저항 띠 빨강 | svg wiring |
| `--band-gold` (새) | `#C9A23C` | 저항 띠 금색 | svg wiring |
| `--led-red` (새) | `#FF4F5E` | 빨간 LED(배선도) | svg wiring |
| `--led-green` (새) | `#38F07A` | 초록 LED(배선도, 렌더와 같은 값) | svg wiring, model.py |
| `--buzzer-hole` (새) | `#3A3F4C` | 부저 구멍·조이스틱 하이라이트 | gen_svgs.py, console.js |

#### console

| 토큰 | HEX | 쓰임 | 출처 |
|---|---|---|---|
| `--console-label` (새) | `#6B5A10` | 몸체 위 글자 | console.js .c-lbl |
| `--console-board` (새) | `#F4F5F2` | 브레드보드 줄 | console.js .c-board |
| `--console-pico-edge` (새) | `#0E3B21` | Pico 테두리 | console.js .c-pico |
| `--console-pico-text` (새) | `#CFEBDB` | Pico 글자 | console.js .c-pico |
| `--console-led-r-off` (새) | `#5A2A33` | 빨간 LED 꺼짐 | console.js .c-led |
| `--console-led-g-off` (새) | `#1F4A3D` | 초록 LED 꺼짐 | console.js .c-led.g |
| `--console-knob-hi` (새) | `#5A6274` | 스틱 손잡이 하이라이트 | console.js .c-knob |
| `--console-knob` (새) | `#1B1F27` | 스틱 손잡이 | console.js .c-knob |
| `--screen-bg` (새) | `#0B0D14` | 화면 속 바탕 | console.js canvas |
| `--screen-grid` (새) | `#22283A` | 화면 속 모눈 | console.js canvas |
| `--screen-line` (새) | `#2A3150` | 화면 속 보조선 | console.js canvas |
| `--screen-row` (새) | `#232A44` | 화면 속 꺼진 줄 | console.js canvas |
| `--screen-fail` (새) | `#3A2030` | 점검 화면 미통과 칸 | console.js canvas |
| `--screen-sky` (새) | `#141833` | 게임 화면 하늘(PAL.bg) | console.js PAL.bg |
| `--screen-white` (새) | `#F3F5F8` | 화면 속 흰 글자(PAL.white) | console.js PAL |
| `--screen-black` (새) | `#000000` | canvas 바탕 | console.js .console canvas |

#### device

| 토큰 | HEX | 쓰임 | 출처 |
|---|---|---|---|
| `--device-body` (새) | `#1B1F27` | 장치 몸체 | pixellab.css .device |
| `--device-key-edge` (새) | `#0B0D11` | 키 테두리·눌림 그림자 | pixellab.css .device .key |
| `--device-key-hi` (새) | 별칭 `--joy-ring` = `#4A5263` | 키 하이라이트(= joy-ring) | pixellab.css .device .key |
| `--device-key` (새) | 별칭 `--joy-base` = `#262B35` | 키 바탕(= joy-base) | pixellab.css .device .key |
| `--device-key-down-hi` (새) | `#5E6880` | 눌린 키 하이라이트 | pixellab.css .device .key.down |
| `--device-key-down` (새) | `#303746` | 눌린 키 바탕 | pixellab.css .device .key.down |
| `--device-key-text` (새) | `#CFD6E2` | 키 글자(배선도 SVG에도 1곳) | pixellab.css .device .key, svg |
| `--device-label` (새) | `#8792A4` | 장치 라벨 | pixellab.css .device .label |
| `--device-ring` (새) | `#C9A227` | 키링 고리 | pixellab.css .device::before |
| `--device-screen` (새) | `#05070A` | OLED 바탕 | pixellab.css .device .screen |
| `--device-screen-edge` (새) | `#263040` | OLED 안쪽 테두리 | pixellab.css .device .screen |
| `--device-led-off` (새) | `#3A2020` | LED 꺼짐 | pixellab.css .device .led |
| `--device-led-on` (새) | `#FF5A5A` | LED 켜짐(빛 8px) | pixellab.css .device .led.on |

#### button

| 토큰 | HEX | 쓰임 | 출처 |
|---|---|---|---|
| `--button-yellow` (새) | 별칭 `--yellow` = `#FFD43B` | 버튼 위(노랑) | 기획서 console.js .c-btns .y |
| `--button-pink` (새) | 별칭 `--pink` = `#FF4F8B` | 버튼 오른쪽(분홍) | 기획서 console.js .c-btns .p |
| `--button-cyan` (새) | 별칭 `--cyan` = `#12B5EA` | 버튼 왼쪽(하늘) | 기획서 console.js .c-btns .c |
| `--button-mint` (새) | 별칭 `--mint` = `#16C79A` | 버튼 아래(민트) | 기획서 console.js .c-btns .m |
| `--body-yellow` (새) | 별칭 `--yellow` = `#FFD43B` | 게임기 몸체·손잡이 디자인 노랑 | 기획서 console.js .c-grip/.c-mid |

#### material

| 토큰 | HEX | 쓰임 | 출처 |
|---|---|---|---|
| `--material-pla-wood` (새) | `#D9C9A3` | 실물 소재색 · v2.3 하우징 PLA Wood(디자인 노랑 아님) | phase4 bambu_plates_v2_3.py, 사용자 확인 2026-12-02 |

#### render

| 토큰 | HEX | 쓰임 | 출처 |
|---|---|---|---|
| `--render-bb-side` (새) | `#EEEEE8` | 브레드보드 옆면 | model.py breadboard_side |
| `--render-plastic-black` (새) | `#121317` | 검은 플라스틱 | model.py plastic_black |
| `--render-gold` (새) | `#D9B04C` | 금속 핀(금) | model.py gold |
| `--render-steel` (새) | `#C8CDD5` | 금속(스틸) | model.py steel |
| `--render-world` (새) | `#EEF3F6` | 렌더 배경 | model.py world |

#### a11y

| 토큰 | HEX | 쓰임 | 출처 |
|---|---|---|---|
| `--pink-ink` (새) | `#D81B60` | 흰·종이 바탕 위 분홍 글자(kicker 등). 흰 4.95, 종이 4.77 | 새로 정함(대비 4.5 이상) |
| `--red-ink` (새) | `#C92A2D` | 흰·종이 바탕 위 빨강 글자(경고). 흰 5.45, 종이 5.26 | 새로 정함(대비 4.5 이상) |

투명도 변형(rgba, 8개)은 모두 위 색에서 투명도만 바꾼 것이다. 따로 토큰을 만들지 않았다.

- yellow 18%: 코드 강조 줄 `.code .mark`
- glow 8%: OLED 화면 안쪽 빛
- glow 45%·50%: 게임기 그림 화면(`console.js`)
- cyan 55%, pink 50%: 충돌 위젯 상자 A·B
- 검정 18%: 비트 칸 눌림
- 검정 55%: `console.js`

### 2-1a. 통일(2026-12-02)

사용자 결정으로 다음을 정했다.

- **버튼 4색과 몸체 노랑**: 기획서 CSS(`console.js`) 값 하나로 통일했다.
  - `--button-yellow/pink/cyan/mint`와 `--body-yellow`는 기본색의 별칭이다.
  - 렌더, 배선도 v1, phase4 하우징 미리보기에 있던 다른 값은 아래 폐기 표로 옮겼다.
  - 렌더와 출력 파일은 바꾸지 않았다(하우징 세션 담당).
- **실물 소재색**: v2.3 하우징 실물은 PLA Wood `#D9C9A3`이다.
  - `--material-pla-wood`로 따로 두었다.
  - 디자인 노랑 자리에 쓰지 않는다. 실물 사진이나 출력물을 가리킬 때만 쓴다.
- **같은 값 중복**: 같은 hex를 가진 토큰은 기본색의 별칭으로 바꿨다(표에 '별칭'으로 표시).
  - 예: `--wire-3v3` → `--red`, `--pin-used` → `--yellow`.
- **새 문서에 쓰는 짝**: 새로 만드는 문서에는 2-3 아래 '고친 짝'만 쓴다.

#### 폐기한 값

| 예전 이름 | 예전 값 | 대신 쓸 토큰 | 이유 |
|---|---|---|---|
| `console-btn-y/p/c/m` | `#FFD43B #FF4F8B #12B5EA #16C79A` | `button-yellow/pink/cyan/mint` | 같은 값, 이름만 button-*으로 |
| `console-body` | `#FFD43B` | `body-yellow` | 같은 값, 이름만 |
| `render-cap-pink` | `#FF5C93` | `button-pink` | 렌더·배선도 v1 값, 기획서 CSS와 달라 통일 |
| `render-cap-yellow` | `#FFD43B` | `button-yellow` | 같은 값 |
| `render-cap-cyan` | `#2BB5EE` | `button-cyan` | 통일 |
| `render-cap-mint` | `#2DCB8E` | `button-mint` | 통일 |
| `render-frame-pla` | `#FFCC12` | `body-yellow` | 렌더 PLA 노랑, 통일 |
| `render-pcb-green` | `#1D7F44` | `pcb-green` | 통일 |
| `tft-board-wiring` | `#1E4FB0` | `tft-board` | 배선도 v1·렌더 값, 통일 |
| `housing-cap-red` | `#E5383B` | `button-pink` | phase4 v2.1 미리보기 빨강 → 분홍 |
| `housing-cap-yellow` | `#FFD43B` | `button-yellow` | 같은 값 |
| `housing-cap-blue` | `#2F72DB` | `button-cyan` | phase4 v2.1 파랑 → 하늘 |
| `housing-cap-green` | `#16A37F` | `button-mint` | phase4 v2.1 초록 → 민트 |
| `housing-pla-yellow` | `#F4EE2A` | `body-yellow (디자인) / 실물은 material-*` | 이전 출력 필라멘트색. 디자인 색으로 쓰지 않음 |
| `housing-pla-orange` | `#FF6A13` | `(없음)` | 이전 출력 필라멘트색(화면·누름판) |
| `housing-pla-gray` | `#8E9089` | `(없음)` | 이전 시험 조각 필라멘트색 |
| `housing-v1-frame` | `#FFCC12` | `body-yellow` | 출력용 v1 미리보기 |
| `housing-v1-part` | `#FF9F1C` | `(없음)` | 출력용 v1 미리보기 부품 |
| `housing-white-oak` | `#D9C9A3` | `material-pla-wood` | 이름 변경: 실물 소재색으로 분리 |

### 2-2. 쓰임별 역할

| 역할 | 토큰 | 값 | 설명 |
|---|---|---|---|
| `--role-bg` | `--paper` | `#FAFBFC` | 페이지 바탕 |
| `--role-surface` | `--white` | `#FFFFFF` | 카드·표·버튼 표면 |
| `--role-text` | `--ink` | `#15171C` | 본문 글자 |
| `--role-text-secondary` | `--ink-2` | `#3B4250` | 보조 글자 |
| `--role-text-muted` | `--muted` | `#6B7280` | 흐린 글자 |
| `--role-border` | `--ink` | `#15171C` | 모든 테두리 |
| `--role-shadow` | `--ink` | `#15171C` | 오프셋 그림자 |
| `--role-accent` | `--yellow` | `#FFD43B` | 대표 강조(형광펜·번호) |
| `--role-accent-strong` | `--pink` | `#FF4F8B` | 1차 강조 글자·띠 |
| `--role-success` | `--mint` | `#16C79A` | 통과 |
| `--role-info` | `--cyan` | `#12B5EA` | 정보 |
| `--role-warning` | `--orange` | `#FF8A3D` | 주의 [추정: 기획서에 경고 역할로 쓴 곳 없음] |
| `--role-danger` | `--red` | `#E5383B` | 경고·충돌 |
| `--role-table-head-bg` | `--ink` | `#15171C` | 표 머리 바탕(글자는 흰색) |
| `--role-hover` | `--yellow-soft` | `#FFF6CC` | 목차 hover·현재 |

### 2-3. 대비

WCAG 2.x 상대 휘도로 계산했다. 4.5 이상이면 AA, 3 이상이면 큰 글자(24px 이상, 또는 19px 굵게)에서만 AA다.

| 글자 | 바탕 | 대비 | 판정 | 쓰는 곳 |
|---|---|---|---|---|
| `ink` #15171C | `paper` #FAFBFC | 17.31 | AAA | 본문 |
| `ink-2` #3B4250 | `white` #FFFFFF | 10.09 | AAA | lede·부제 |
| `muted` #6B7280 | `white` #FFFFFF | 4.83 | AA | 캡션 |
| `muted` #6B7280 | `paper` #FAFBFC | 4.67 | AA | 카드 밖 캡션 |
| `muted` #6B7280 | `yellow-soft` #FFF6CC | 4.44 | AA 큰 글자만 | 목차 hover 번호 |
| `pink` #FF4F8B | `white` #FFFFFF | 3.11 | AA 큰 글자만 | .hero .kicker |
| `white` #FFFFFF | `pink` #FF4F8B | 3.11 | AA 큰 글자만 | .btn.pink |
| `white` #FFFFFF | `cyan` #12B5EA | 2.38 | 미달 | .btn.cyan |
| `white` #FFFFFF | `mint` #16C79A | 2.17 | 미달 | .btn.mint |
| `ink` #15171C | `yellow` #FFD43B | 12.58 | AAA | .btn.yellow, 번호 배지 |
| `white` #FFFFFF | `ink` #15171C | 17.93 | AAA | 표 머리 |
| `code-text` #E8ECF3 | `code-bg` #12141A | 15.54 | AAA | 코드 |
| `syntax-comment` #7C8798 | `code-bg` #12141A | 5.06 | AA | 코드 주석 |
| `code-bar-text` #9AA4B2 | `code-bg` #12141A | 7.30 | AAA | 코드 막대 |
| `console-label` #6B5A10 | `body-yellow` #FFD43B | 4.76 | AA | 게임기 그림 라벨 11px |
| `white` #FFFFFF | `button-pink` #FF4F8B | 3.11 | AA 큰 글자만 | 게임기 버튼 11px |
| `white` #FFFFFF | `button-cyan` #12B5EA | 2.38 | 미달 | 게임기 버튼 11px |
| `white` #FFFFFF | `button-mint` #16C79A | 2.17 | 미달 | 게임기 버튼 11px |
| `console-pico-text` #CFEBDB | `pcb-green` #1E7A45 | 4.22 | AA 큰 글자만 | Pico 글자 9px |
| `pcb-label` #E8F6EE | `pcb-green` #1E7A45 | 4.80 | AA | 배선도 Pico 글자 |
| `red` #E5383B | `white` #FFFFFF | 4.23 | AA 큰 글자만 | 충돌 결과 글자 |

#### 고친 짝 (새 문서에는 이것만 쓴다)

- 원색 버튼(분홍·하늘·민트)의 글자는 흰색 대신 잉크색으로 쓴다.
- 흰 바탕 위 분홍·빨강 글자는 진한 `--pink-ink`, `--red-ink`로 쓴다.

| 쓰는 곳 | 예전 짝 | 예전 대비 | 고친 짝 | 고친 대비 |
|---|---|---|---|---|
| 민트 버튼·게임기 버튼 m | `white` / `mint` | 2.17 | `ink` #15171C / `mint` #16C79A | 8.26 AAA |
| 하늘 버튼·게임기 버튼 c | `white` / `cyan` | 2.38 | `ink` #15171C / `cyan` #12B5EA | 7.53 AAA |
| 분홍 버튼·게임기 버튼 p | `white` / `pink` | 3.11 | `ink` #15171C / `pink` #FF4F8B | 5.76 AA |
| 표지 머리말 .kicker | `pink` / `white` | 3.11 | `pink-ink` #D81B60 / `white` #FFFFFF | 4.95 AA |
| 경고 글자 | `red` / `white` | 4.23 | `red-ink` #C92A2D / `white` #FFFFFF | 5.45 AA |
| Pico 글자 | `console-pico-text` / `pcb-green` | 4.22 | `white` #FFFFFF / `pcb-green` #1E7A45 | 5.35 AA |
| 목차 hover 번호 | `muted` / `yellow-soft` | 4.44 | `ink-2` #3B4250 / `yellow-soft` #FFF6CC | 9.28 AAA |

## 3. 글꼴

### 3-1. 가족과 한글·영문 짝

| 토큰 | 글꼴 순서 | 쓰임 |
|---|---|---|
| `--pixel` | Galmuri11, Pretendard, sans-serif | 제목·라벨·숫자(픽셀). 한글·영문 모두 Galmuri11, 없으면 Pretendard |
| `--sans` | Pretendard, Apple SD Gothic Neo, Malgun Gothic, sans-serif | 본문. 한글·영문 모두 Pretendard |
| `--mono` | GalmuriMono11, Consolas, Menlo, monospace | 코드·핀 이름 |

- **한글·영문 짝**: 두 가족 모두 한 글꼴이 한글과 영문을 함께 맡는다. 영문만 다른 글꼴로 바꾸는 짝은 없다.
  - Pretendard는 Inter 계열 라틴에 본고딕 계열 한글이 붙은 글꼴이다.
  - Galmuri11은 한글과 영문이 모두 11px 격자 픽셀 글꼴이다.
- **대체 글꼴**: PDF(`pdffonts 01_교육과정_기획제안서.pdf`)에 실제로 들어간 글꼴은 다음과 같다.
  - PretendardVariable-Regular: 597개 객체
  - Galmuri11-Bold: 2개
  - Galmuri11-Regular: 1개
  - GalmuriMono11-Regular: 1개
  - AppleSDGothicNeo-Regular: 3개. Pretendard에 없는 글리프를 대신했다 [추정].
  - Menlo-Regular: 1개. GalmuriMono11에 없는 글리프를 대신했다 [추정].
  - AppleColorEmoji: 2개. 큰 아이콘 🕹 🔌 🛠에 쓰였다.
  - Windows에서는 `Malgun Gothic`과 `Consolas`가 같은 자리를 맡는다(CSS 순서 기준).
- **SVG 라벨**: SVG 바깥 틀은 `Galmuri11, Pretendard, sans-serif`이고, 안쪽 `<text>` 57개는 `Pretendard, sans-serif`로 다시 지정돼 있다.
  - SVG 글자 크기(9~30)는 viewBox 단위다. 화면 크기 단계와 섞지 않는다.

### 3-2. 글꼴 파일과 출처

| 가족 | 굵기 | 파일 | 출처·라이선스 | 기획서에서 씀 |
|---|---|---|---|---|
| Pretendard | 100 900 | `fonts/PretendardVariable.woff2` | Pretendard (가변) · Kil Hyung-jin · SIL OFL 1.1 · github.com/orioncactus/pretendard | 예 |
| Galmuri11 | 400 | `fonts/Galmuri11.woff2` | Galmuri · Lee Minseo(quiple) 2019–2025 · SIL OFL 1.1 | 예 |
| Galmuri11 | 700 | `fonts/Galmuri11-Bold.woff2` | 같음 | 예 |
| GalmuriMono11 | 400 | `fonts/GalmuriMono11.woff2` | 같음 | 예 |
| Galmuri7 | 400 | `fonts/Galmuri7.woff2` | 같음 · @font-face만 있고 기획서·CSS 어디서도 안 씀 | 아니요 |

### 3-3. 굵기

| 굵기 | 쓰는 곳 |
|---|---|
| 400 | 본문 |
| 500 | SVG 라벨 9곳, 슬라이드 `.lead` |
| 600 | 표 첫 칸, 경고 글자 |
| 700 | 픽셀 제목, 라벨, SVG 라벨 236곳 |

- Pretendard는 가변 글꼴이라 100~900을 모두 쓸 수 있다.
- Galmuri11은 400과 700 두 파일뿐이다.

### 3-4. 크기 단계(화면)

| 단계 | 가족 | 크기 | 굵기 | 줄간격 | 쓰는 곳 | 출처 |
|---|---|---|---|---|---|---|
| `display` | pixel | clamp(34px, 4.4vw, 54px) | 700 | 1.15 | 표지 제목 .hero h1 | doc.css |
| `week-number` | pixel | 44px | 700 | 1 | 주차 숫자(노랑 + 2px 잉크 외곽선 + 3px 그림자) | doc.css details.week .wn |
| `h2` | pixel | 32px | 700 | 1.25 | 절 제목 section.sec>h2 | doc.css |
| `fact-number` | pixel | 22px | 700 | 1.6 | 숫자 카드 .fact b | doc.css |
| `h3` | pixel | 21px | 700 | 1.6 | 소제목 h3.h, 주차 제목 .wt | doc.css |
| `h4` | pixel | 19px | 700 | 1.6 | 상자 제목 .box h4 | doc.css |
| `sub` | sans | 19px | 400 | 1.6 | 표지 부제 .hero .sub(ink-2) | doc.css |
| `lede` | sans | 18px | 400 | 1.6 | 절 첫 문단 .lede(ink-2) | doc.css |
| `section-no` | pixel | 18px | 700 | 1.25 | 절 번호 배지 h2 .no | doc.css |
| `body` | sans | 17px | 400 | 1.6 | 본문 body.doc | doc.css |
| `kicker` | pixel | 16px | 700 | 1.6 | 표지 머리말(pink) | doc.css .hero .kicker |
| `table` | sans | 15.5px | 400 | 1.6 | 표 본문, .kv | doc.css table.t |
| `body-sm` | sans | 15px | 400 | 1.6 | .ws, .bar | doc.css |
| `toc` | sans | 14.5px | 400 | 1.4 | 목차, 표 머리(pixel 700) | doc.css .toc li a, th |
| `caption` | sans | 14px | 400 | 1.6 | 그림 캡션·바닥글(muted) | doc.css .figcap, footer |
| `small` | sans | 13.5px | 400 | 1.5 | .fact span, .timebar, .label-kc p | doc.css |
| `pill` | pixel | 13px | 400 | 1.6 | .pill, .timebar b | 기획서 <style>, doc.css |
| `micro` | sans | 12px | 400 | 1.6 | .label-kc small, .tag(.8em) | 기획서 <style>, pixellab.css |
| `console-label` | pixel | 11px | 700 | 1.6 | 게임기 그림 버튼 글자 | console.js |
| `console-tiny` | pixel | 9px | 700 | 1.6 | 게임기 그림 Pico 글자 | console.js |

인쇄(`@media print`, A4)에서 바뀌는 값:

| 단계 | 인쇄 크기 |
|---|---|
| `body` | 12.5px |
| `display` | 34px |
| `h2` | 22px |
| `sub` | 14px |
| `table` | 11.5px |
| `kv` | 12px |

### 3-5. 자간

| 이름 | 값 | 쓰는 곳 |
|---|---|---|
| `pixel` | 0 | .pixel 클래스 |
| `normal` | normal | 나머지 전부(따로 정하지 않음) |
| `slide-title` | -0.5px | slides.css .s-title(강의 슬라이드만) |

## 4. 간격, 모서리, 그림자, 선

### 4-1. 간격

`gap`, `padding`, `margin`에 실제로 쓰인 px 값은 다음과 같다. 원본에는 간격 단계 변수가 없다. 아래 값은 쓰인 값을 모은 것이지, 설계된 단계가 아니다.

`2px` `4px` `6px` `8px` `10px` `12px` `14px` `16px` `18px` `20px` `22px` `24px` `28px` `36px` `40px` `44px` `48px` `64px` `96px`

- 2·4·6·8·10·12·14·18·20·22px은 부품 안쪽 간격으로 자주 쓴다.
- 24·28·36·44·48px은 큰 상자와 레이아웃 간격이다.
- 64px은 절 사이 간격이다.

### 4-2. 모서리 반경

| 토큰 | 값 | 쓰는 곳 |
|---|---|---|
| `--radius-2` | 2px | 콘솔 화면 canvas, 타임라인 선 |
| `--radius-4` | 4px | 목차 로고, 콘솔 보드 |
| `--radius-5` | 5px | 비트 격자 칸 |
| `--radius-6` | 6px | kbd, 복사 버튼 |
| `--radius-8` | 8px | 막대·충돌 상자·kc 라벨·콘솔 화면, 절 번호 배지 |
| `--radius-10` | 10px | 입력칸, 타임바, 번호 배지, OLED 화면 |
| `--radius-12` | 12px | 버튼, 표, 사실 카드, 위젯 틀 |
| `--r` | 16px | 카드·코드 상자(--r) |
| `--radius-26` | 26px | OLED 키링 장치 |
| `--radius-pill` | 999px | 태그·알약·단계 |
| `--radius-round` | 50% | 점·LED·키 |

### 4-3. 그림자

그림자는 모두 흐림 0, 퍼짐 0이고 색은 `--ink`다.

| 토큰 | 값 | 쓰는 곳 |
|---|---|---|
| `--shadow` | 5px 5px 0 ink(흐림 0) | 카드·코드·장치(--shadow) |
| `--shadow-sm` | 3px 3px 0 ink(흐림 0) | 버튼·번호 배지(--shadow-sm) |
| `--shadow-hover` (새) | 4px 4px 0 ink(흐림 0) | 버튼 hover |
| `--shadow-press` (새) | 0px 0px 0 ink(흐림 0) | 버튼 누름 |
| `--shadow-figure` (새) | 6px 6px 0 ink(흐림 0) | SVG feDropShadow·게임기 그림 drop-shadow |
| `--shadow-slide` (새) | 10px 10px 0 ink(흐림 0) | 강의 슬라이드 틀(slides.css) |

### 4-4. 선

| 토큰 | 값 | 쓰는 곳 |
|---|---|---|
| `--line` | 2.5px solid | 기본 테두리(--line) 카드·표·버튼·입력칸 |
| `--border-line-2` | 2px solid | 태그·알약·단계·타임바 칸 |
| `--border-line-3` | 3px solid | 충돌 상자, 타임라인 점, 게임기 그림 |
| `--border-rule` | 1.5px solid | 표 칸 사이(table-rule 색) |
| `--border-rule-dashed` | 1.5px dashed | 체크리스트(dashed-rule 색) |
| `--border-foot` | 2.5px dashed | 바닥글 위 선 |
| `--border-timeline` | 4px solid | 타임라인 세로선 |
| `--border-callout` | 8px solid | 콜아웃 왼쪽 띠(pink) |

SVG 선 굵기(viewBox 단위): `svg-hairline` 1.4 · `svg-pin` 1.5 · `svg-thin` 2 · `svg-line` 2.5 · `svg-part` 3 · `svg-frame` 4 · `svg-wire` 4.6 · `svg-wire-edge` 7.6

- 전선은 잉크 7.6 위에 색선 4.6을 겹친 두 겹 선이다.

### 4-5. 레이아웃과 그리드

| 토큰 | 값 | 설명 |
|---|---|---|
| `doc-max` | 1240px | 문서 최대 폭 |
| `toc-width` | 270px | 왼쪽 목차 폭 |
| `doc-gap` | 48px | 목차–본문 간격 |
| `doc-pad` | 36px 28px 96px | 문서 바깥 여백 |
| `section-gap` | 64px | 절 사이(인쇄 26px) |
| `grid-cell` | 24px | 모눈 간격(슬라이드 32px) |
| `breakpoint` | 960px | 한 단으로 바뀌는 폭 |
| `print-page` | A4, 여백 14mm 13mm | @page |
| `cols` | 2·3·4단 repeat(n, minmax(0,1fr)), 간격 20px | .c2 .c3 .c4 |
| `slide` | 1600×900px, 안쪽 64px 88px 76px | slides.css(강의 슬라이드) |

### 4-6. 움직임

| 토큰 | 값 | 쓰는 곳 |
|---|---|---|
| `--dur-press` | 80ms | 버튼 hover·누름 transform·shadow |
| `--dur-key` | 50ms | 장치 키·게임기 버튼 |
| `--dur-chevron` | 150ms | 주차 펼침 화살표 회전 |
| `--dur-bar` | 200ms | 배터리 막대 폭 |
| `--dur-knob` | 40ms | 스틱 손잡이 |

## 5. 컴포넌트

기획서 본문에 실제로 나오는 것만 적었다. 괄호 안은 class 사용 횟수다.

| 컴포넌트 | 클래스 | 모양 |
|---|---|---|
| 카드 | `.card` (41) | 흰 바탕, `--line`, `--r` 16px, `--shadow` 5px. 인쇄할 때는 그림자를 뺀다 |
| 상자 | `.box` (19) | 카드 안쪽 여백 22px 24px, 제목 `.box h4` pixel 19px. 배경은 `.bg-yellow·cyan·pink·mint·violet`(옅은 면) |
| 절 머리 | `section.sec > h2` (12) + `.no` | pixel 32px 제목 앞에 검은 배지 `.no`(흰 글자 18px, 반경 8px). 이어서 `.lede` 18px ink-2 |
| 표 | `table.t` (8) | 잉크 머리(흰 pixel 14.5px), 칸 10px 14px, 칸 사이 1.5px `table-rule`, 짝수 줄 `table-stripe`, 첫 칸 600, 반경 12px |
| 주차 카드 | `details.week` (8) | 노랑 숫자 `.wn` 44px(2px 잉크 외곽선 + 3px 그림자), 제목 `.wt` 21px, 부제 `.ws` muted, 펼침 화살표 `.chev`, 안에 `.timebar`와 `.kv` |
| 타임바 | `.timebar` (8) | 가로로 나눈 칸, `--line` 틀, 칸 사이 2px 잉크선, 칸 제목 pixel 13px |
| 키–값 | `.kv` (8) | 120px 이름 칸(pixel 14px 700)과 본문 칸 |
| 그림 상자 | `.shot` (6), `.figure` (4) + `.figcap` | 렌더·사진은 `.shot`(흰 바탕, 2px 잉크 윗선 캡션 14px muted). SVG는 `.figure`(안쪽 18px, 최대 높이 520px) |
| 알약 | `.pill` (6) `.y .c .p .m .v` | pixel 13px, 2px 잉크선, 999px, 옅은 면 바탕 |
| 태그 | `.tag` (2) | pixel 700 .8em, 2px 잉크선, 999px |
| 타임라인 | `.tl > .ti` (6) | 4px 잉크 세로선, 18px 노랑 점(3px 잉크 테두리) |
| 사실 카드 | `.facts > .fact` (5) | 반경 12px, 숫자 pixel 22px, 설명 13.5px muted |
| 막대그래프 | `.bars > .bar > .track` (4) | 190px 이름, 26px 높이 막대(`--line`, 반경 8px), 값은 pixel |
| 버튼 | `.btn` (3) `.yellow` | pixel 700, `--line`, 반경 12px, `--shadow-sm`. hover는 −1px 이동과 4px 그림자, 누르면 3px 이동과 그림자 0 |
| 비교 | `.vs` (1) | 두 상자 사이 54px 가운데 칸, pixel 26px 기호 |
| KC 라벨 | `.label-kc` (1) | 2.5px 잉크선, 반경 8px, 54px 노랑 아이콘칸 |
| 렌더 배치 | `.renders` (2) | 1.35fr : 1fr 두 단, 오른쪽은 세로로 쌓기 |
| 콜아웃 | `.callout`, `.note` (2) | 왼쪽 8px pink 띠 |
| 큰 아이콘 | `.big-ico` (3) | 이모지 34px(인쇄 24px) |
| 목차 | `nav.toc` | 270px sticky 카드, 번호는 pixel 두 자리(`decimal-leading-zero`), hover·현재 항목은 `yellow-soft`, 현재 번호는 pink |
| 표지 | `.hero` + `.kicker` `.sub` `.facts` | 안쪽 40px 44px, kicker pink 16px, h1 clamp 34–54px |
| 게임기 그림 | `.console` (`res/console.js`) | 노랑 몸체(3px 잉크선, 손잡이 반경 48px/10px), 파란 화면 틀 `#1F4FA8`, 버튼 4색 34px 원, 6px 잉크 drop-shadow |
| 바닥글 | `footer.doc-foot` | 위 2.5px 잉크 점선, 14px muted |

`pixellab.css`·`doc.css`에 정의는 있지만 기획서 본문에는 나오지 않는 클래스다. 픽셀 버디 키링 패키지·강의 슬라이드 공용이다.

`.arrow`, `.bat-bar`, `.bat-out`, `.battery`, `.bg-cells`, `.bg-rows`, `.bitgrid`, `.cell`, `.cfg-warn`, `.checklist`, `.code`, `.coll-area`, `.coll-res`, `.collide`, `.cond`, `.conds`, `.config`, `.copy`, `.curve`, `.device`, `.dot`, `.f`, `.filter`, `.flat`, `.from`, `.hl`, `.ink`, `.journey`, `.jstep`, `.k`, `.key`, `.keys`, `.label`, `.led`, `.mark`, `.mint`, `.n`, `.num`, `.packet`, `.phase`, `.phases`, `.pink`, `.pk`, `.pk-cells`, `.presets`, `.red`, `.s`, `.screen`, `.sign`, `.split`, `.tr`, `.trouble`, `.violet`, `.why`

기획서에 쓰였는데 CSS 정의가 없는 클래스: `.muted`, `.tiny`

## 6. 쓰는 예

```html
<link rel="stylesheet" href="_design-system/tokens.css">
<section class="sec">
  <h2><span class="no">03</span>8주 학습 여정</h2>
  <p class="lede">배선에서 게임까지 한 주에 한 걸음씩.</p>
  <div class="card box bg-yellow"><h4>1주차 · 첫 불빛</h4><p>LED를 <span class="hl">GP15</span>에 꽂는다.</p></div>
</section>
```

```css
.my-chip { font-family: var(--pixel); font-weight: 700; border: var(--border-line-2); border-radius: var(--radius-pill);
           background: var(--mint-soft); padding: .25em .8em; }
.my-card { background: var(--white); border: var(--line); border-radius: var(--r); box-shadow: var(--shadow); }
```

- SVG를 새로 그릴 때:
  - 바깥선은 `stroke="#15171C" stroke-width="4"`로 한다.
  - 면은 2-1의 팔레트에서 고른다.
  - 그림자는 `<feDropShadow dx="6" dy="6" stdDeviation="0" flood-color="#15171C"/>`로 한다.
  - 전선은 잉크 7.6 위에 색선 4.6을 겹치고, 색은 선 색 규칙(`--wire-*`)을 따른다.
- 강의 슬라이드는 `res/slides.css`로 만든다. 같은 변수를 쓰고 아래 값만 따로 정한다.
  - 무대는 1600×900px, 모눈은 32px, 그림자는 10px이다.
  - 제목은 pixel 60px에 자간 −0.5px, 본문은 30px이다.
  - 어두운 장은 `#15171C` 바탕에 `#22262E` 모눈이다.

## 7. 빠졌거나 일관되지 않은 부분

### 2026-12-02 통일로 해결한 것

- 버튼 4색이 세 벌이던 것을 기획서 CSS 값 하나로 통일했다(`--button-*`).
  - 렌더·배선도 v1 값(`#FF5C93`, `#2BB5EE`, `#2DCB8E`)은 폐기했다.
  - phase4 v2.1 미리보기의 빨강·파랑·초록(`#16A37F` 포함)도 폐기했다.
- 몸체 노랑 네 값을 `--body-yellow`(= `#FFD43B`) 하나로 통일했다.
  - 실물 PLA Wood `#D9C9A3`은 `--material-pla-wood`(실물 소재색)로 분리했다.
  - Bambu 노랑 `#F4EE2A`와 렌더 `#FFCC12`는 폐기했다.
- 기판색을 하나로 맞췄다. TFT는 `#1F4FA8`, Pico는 `#1E7A45`다(`#1E4FB0`, `#1D7F44` 폐기).
- 같은 hex 중복 13개를 별칭으로 정리했다.
- 대비 미달 7조합에 고친 짝을 정했다(2-3).
- phase4 조립설명서 CSS를 DS 토큰과 DS 글꼴 3종으로 바꿨다. 백업은 `02_조립설명서/_DS적용전/`에 있다.

### 남은 것

1. **렌더·출력 파일 색은 그대로다.**
   - `model.py` 렌더, 배선도 v1 SVG, 하우징 미리보기에는 아직 예전 값이 남아 있다. 하우징 세션 담당이라 이번에 바꾸지 않았다.
   - 다시 렌더할 때 폐기 표의 '대신 쓸 토큰'으로 바꾼다.
   - 기획서 v0.1(`assets/svg`)도 원본이라 그대로 두었다.
2. **노랑이 둘이다.** `--yellow #FFD43B`(강조)와 전선 아날로그 `--wire-analog #F2B705`다. 전선 색 규칙이므로 유지한다 [추정: 흰 바탕에서 구분하려고 따로 둠].
3. **SVG 라벨 글꼴이 BRIEF와 다르다.** BRIEF는 `Galmuri11`을 말하지만 SVG `<text>` 57개는 `Pretendard`로 다시 지정돼 있다.
4. **간격과 글자 크기에 단계 변수가 없다.**
   - 간격은 19가지이고 글자 크기는 0.5px 단위가 섞여 20단계다.
   - `--space-*`와 `--fs-*`는 쓰인 값을 모은 것이다. 줄인 단계가 아니다.
5. **스타일 없는 클래스가 있다.** `.tiny`와 `.muted`는 CSS 정의 없이 인라인 스타일로만 쓰였다.
6. **경고 역할 색이 없다.** 경고(warning) 역할로 쓴 색이 없어서 `--role-warning`을 orange로 둔 것은 [추정]이다.
7. **글꼴 파일**
   - `Galmuri7`은 선언만 있고 쓰는 곳이 없다.
   - Galmuri11은 400과 700 두 파일뿐이다.
   - PDF에 AppleSDGothicNeo와 Menlo가 일부 대체로 들어갔다 [추정].
8. **PPTX 테마 XML이 없다.**
9. **사진·생성 이미지 색은 토큰에 넣지 않았다.**

## 8. 출처 파일

- 패키지: `res/pixellab.css`, `res/doc.css`, `res/console.js`, `res/slides.css`(같은 DS인지 확인만 했다), `fonts/*`
- 기획서: `01_교육과정_기획제안서.html`(빌드본), `_build/src/01_교육과정_기획제안서.html`, `01_교육과정_기획제안서.pdf`
- 그림: `assets/svg/*.svg`, `_build/gen_svgs.py`, `_build/gen_wiring_v1.py`
- 렌더: `assets/render_v1_*.jpg`, `_build/blender_v1/model.py`
  - `_build/blender_console.py`는 v0 렌더용이라 넣지 않았다.
- 규칙 글: `_build/BRIEF_강의자료.md`, `_build/BRIEF_v1맞춤.md`
- 하우징(대조만 함): `가안_스크립트/build_freecad_v2_1.py`, `bambu_plates_v2*.py`, `bl_print_v1.py`
- PPTX: 패키지에 `.pptx`가 없어 테마 XML은 없다. 슬라이드는 HTML(`slides.css`)이다.

질감 있는 그라데이션 배경 위에 차분한 표면과 글자를 올리는 디자인 규칙. 색은 @heydamir의 팔레트 20종에서 골랐다

# 질감 그라데이션 디자인 시스템

배경은 그라데이션과 질감으로 분위기를 만들고, 글자와 입력창과 결과는 모두 밝은 표면 위에 둔다. 한 화면에 쓰는 팔레트는 하나다. 아래 표에서 '적용 기준'은 이 시스템이 제안한 값이고, 나머지 색은 팔레트 원본이다.

이 시스템은 검색·계산·결과 보기처럼 입력하고 답을 읽는 화면을 위한 것이다. 기능과 자료는 바꾸지 않고 색, 글꼴, 여백만 바꾼다.

기본 테마는 **indigo-hour**(남색에서 살구색으로)다.

## 색

| 역할 | 색 코드 | CSS 변수 | 적용 기준 |
| --- | --- | --- | --- |
| 배경 | `#23284F` → `#F4C99E` | `--color-bg` | 화면 전체. `--gradient-indigo-hour`를 뷰포트에 고정해서 깐다. |
| 표면 | `#FBF8F4` | `--color-surface` | 카드, 입력창, 상태 안내. 불투명으로 쓴다. 적용 기준(중립색) |
| 본문 글자 | `#23284F` | `--color-text` | 제목, 본문. 표면 위 대비 13.3:1 |
| 보조 글자 | `#403D6E` | `--color-muted` | 설명, 자리표시자. 표면 위 대비 9.4:1 |
| 강조색 | `#826897` | `--color-accent` | 주요 버튼 배경, 큰 숫자, 링크. 표면 위 4.5:1, 흰 글자 4.8:1 |
| 선 | `#826897` | `--color-border` | 입력창과 보조 버튼 외곽선 |
| 옅은 선 | `rgb(35 40 79 / 16%)` | `--color-border-soft` | 카드 외곽선. 적용 기준 |
| 장식색 | `#DBA29E` | `--color-highlight` | 상태 안내의 왼쪽 막대. 글자에는 쓰지 않는다. 표면 위 2.1:1 |
| 배경 위 글자 | `#FFFFFF` | `--color-on-bg` | 맨 위 제목. 적용 기준(중립색) |
| 배경 위 보조 글자 | `#F4C99E` | `--color-on-bg-sub` | 제목 아래 한 줄 설명 |
| 강조색 위 글자 | `#FFFFFF` | `--color-on-accent` | 주요 버튼 글자. 적용 기준(중립색) |
| 초점선 | `#403D6E` 3px | `--focus-ring` | 표면 위 키보드 초점. 그라데이션 위에서는 `--focus-ring-on-bg` |

### 대비 계산 (WCAG 상대 휘도, 기본 테마)

| 글자 | 바탕 | 대비비 | 판정 |
| --- | --- | --- | --- |
| 본문 `#23284F` | 표면 `#FBF8F4` | 13.3:1 | 통과(4.5 이상) |
| 보조 `#403D6E` | 표면 | 9.4:1 | 통과 |
| 강조 `#826897` | 표면 | 4.5:1 | 통과(경계값. 작은 글자에는 보조 글자색을 우선 쓴다) |
| 흰 글자 | 강조 `#826897` | 4.8:1 | 통과(버튼) |
| 흰 글자 | 배경 0% `#23284F` | 14.1:1 | 통과 |
| 흰 글자 | 배경 25% `#403D6E` | 10.0:1 | 통과 |
| 설명 `#F4C99E` | 배경 25% `#403D6E` | 6.5:1 | 통과 |
| 장식 `#DBA29E` | 표면 | 2.1:1 | 글자 금지(장식 전용) |

대체 테마도 같은 방식으로 계산했다. 아래 표의 글자 열은 모두 표면 위 대비다.

| 테마 | 본문 | 보조 | 강조(흰 글자 버튼) |
| --- | --- | --- | --- |
| cedar-smoke | 16.3:1 | 12.0:1 | `#685B50` 위 흰 글자 6.6:1 |
| kyoto-dusk | 16.9:1 | 10.2:1 | `#1E3D6E` 위 흰 글자 10.8:1 |

### 테마 바꾸기

- 검증된 3종(indigo-hour, cedar-smoke, kyoto-dusk): `<html data-theme="cedar-smoke">`처럼 속성 하나만 바꾼다. indigo-hour는 속성을 지우면 된다.
- 그 밖의 팔레트: `tokens.css` 맨 위 테마 블록의 8줄(`--color-bg`부터 `--color-on-bg-sub`까지)을 새 팔레트의 `--tg-<slug>-<0~100>`로 바꾼다. 본문과 보조 글자는 표면 위 4.5:1 이상, 흰 글자 버튼은 강조색 위 4.5:1 이상인 단계만 고른다. 이 조건이 안 맞는 팔레트(예: yuzu-grove)는 쓰지 않는다.

## 글꼴과 크기

이 폴더에는 글꼴 파일이 없다. 시스템 글꼴만 쓰고, 글꼴 파일이나 웹폰트 주소를 추가하지 않는다.

`--font-sans`: `"Apple SD Gothic Neo", "Malgun Gothic", "Noto Sans KR", system-ui, sans-serif`

| 크기 | CSS 변수 | 굵기 | 적용 기준 |
| --- | --- | --- | --- |
| 14px | `--text-caption` | 600 | 상태 꼬리표, 출처, 작은 안내 |
| 16px | `--text-body` | 400 | 본문, 입력, 버튼(600) |
| 18px | `--text-lead` | 400·600 | 한 줄 설명, 카드 제목(600) |
| 24px | `--text-h2` | 700 | 영역 제목 |
| 32px | `--text-h1` | 700 | 화면 제목(맨 위 하나) |
| 48px | `--text-number` | 700 | 결과 숫자 |

줄높이는 본문 1.6(`--leading-body`), 제목 1.3(`--leading-heading`)이다. 크기는 14px 아래로 내리지 않는다.

## 여백, 모서리, 선

| 항목 | 규칙 |
| --- | --- |
| 여백 | 8px 단위. `--space-1`=8, `--space-2`=16, `--space-3`=24, `--space-4`=32, `--space-6`=48, `--space-8`=64. 반 칸 4px(`--space-half`)은 꼬리표에만 쓴다. |
| 모서리 | 입력창·버튼 8px(`--radius-sm`), 결과 카드 16px(`--radius-md`), 큰 표면 24px(`--radius-lg`), 알약 999px(`--radius-pill`)은 테마 선택 같은 작은 토글에만 쓴다. |
| 선 | 1px(`--border-width`). 카드는 옅은 선, 입력창과 보조 버튼은 `--color-border`. |
| 그림자 | 쓰지 않는다. 표면과 배경의 밝기 차이로 구분한다. |
| 누르기 영역 | 버튼과 입력창은 높이 44px 이상(`--tap-min`). 누를 수 있는 것들 사이는 8px 이상 띄운다. |

## 질감

질감은 배경에만 얹는다. `--texture` 변수가 해칭 줄무늬(period 11px)와 노이즈를 겹쳐 놓은 것이고, 화면 전체에 고정한 `body::before`에 깐다. 표면 위에는 얹지 않는다.

```css
body::before { position: fixed; inset: 0; background: var(--texture); pointer-events: none; content: ""; }
```

- 해칭·스캔라인·할프톤은 `repeating-linear-gradient`나 `radial-gradient` 마스크로 만든다. 노이즈는 SVG `feTurbulence`를 data URI로 넣는다. 파라미터는 아래 팔레트 표의 값을 쓴다.
- digits, ascii, braille, Bayer dither 같은 복잡한 효과는 이 시스템 범위 밖이다. 필요하면 캔버스나 이미지 생성 도구에 "팔레트 + 효과 + 값"을 알려 새로 만든다.
- `source/`의 원본 이미지는 화면 배경으로 쓰지 않는다.

## 구성 요소

| 구성 요소 | 형태와 상태 |
| --- | --- |
| 주요 버튼 | 강조색 배경, 흰 글자 16px·600, 높이 44px 이상, 모서리 8px. 한 영역에 하나만 둔다. |
| 보조 버튼 | 표면 배경, 본문 글자, 1px `--color-border`. |
| 입력창 | 표면 배경, 1px `--color-border`, 모서리 8px, 높이 44px 이상. 위에 보이는 라벨을 반드시 둔다. 자리표시자는 라벨을 대신하지 않는다. |
| 결과 카드 | 표면 배경, 옅은 선, 모서리 16px, 안쪽 여백 24px. 제목 18px·600, 설명은 보조 글자색. |
| 큰 숫자 | 48px·700, 강조색. 옆에 단위와 뜻을 18px 보조 글자색으로 붙인다. 숫자만 따로 두지 않는다. |
| 상태 안내 | 표면 위에 왼쪽 4px 장식색 막대, 본문 글자. 색만으로 구분하지 않고 "안내:", "주의:" 같은 글자를 붙인다. |

키보드 초점은 모든 조작 요소에 보이게 한다. 표면 위는 `--focus-ring`, 그라데이션 위는 `--focus-ring-on-bg`를 쓴다.

## 화면 배치

1. 맨 위에 화면 제목과 한 줄 설명을 그라데이션 위에 직접 둔다. 글자는 흰색과 `--color-on-bg-sub`만 쓴다.
2. 그 아래 큰 표면 하나(최대 너비 1120px, 좌우 여백 24px)에 입력창과 버튼, 결과 카드, 큰 숫자, 상태 안내를 위에서 아래로 둔다.
3. 결과 카드는 3열로 놓고, 760px보다 좁아지면 1열로 쌓는다.
4. 도구 설명이나 출처 같은 부가 정보는 별도 표면으로 아래에 둔다.

## 대비와 접근성 규칙

- 그라데이션 위에 직접 올리는 글자는 화면 맨 위 제목과 한 줄 설명뿐이다. 이 글자는 배경의 어두운 구간(화면 위쪽 25% 안)에만 둔다. 가운데 구간(25~75%)과 밝은 끝에는 글자를 올리지 않는다.
- 나머지 글자는 모두 불투명 표면 위에 둔다. 표면을 반투명으로 만들면 뒤 색이 비쳐 대비가 4.5:1 밑으로 떨어질 수 있어 쓰지 않는다.
- 본문과 보조 글자는 바탕 대비 4.5:1 이상이다. 테마를 바꾸면 위 표로 다시 확인한다.
- 투명도 줄이기: `@media (prefers-reduced-transparency: reduce)`에서 `--texture: none`으로 질감을 끈다. 표면은 처음부터 불투명이라 더 바꿀 것이 없다.
- 동작 줄이기: `@media (prefers-reduced-motion: reduce)`에서 전환과 애니메이션을 끈다. 이 시스템은 기본적으로 움직임이 없다.
- 상태와 오류는 색만 쓰지 말고 글자("안내:", "주의:")를 함께 쓴다.

## 하지 말 것

1. 가운데 구간 그라데이션 위에 본문이나 숫자를 직접 올리지 않는다.
2. 표면을 반투명으로 만들어 글자를 올리지 않는다.
3. 카드와 버튼에 그라데이션을 반복해서 쓰지 않는다. 그라데이션은 화면 배경 하나다.
4. 한 화면에 팔레트를 둘 이상 섞지 않는다.
5. 새 색을 지어내지 않는다. 강조·글자·선은 선택한 팔레트의 5단계에서 고른다.
6. `source/` 원본 이미지를 화면 배경이나 결과물에 넣지 않는다.
7. 글꼴 파일이나 외부 글꼴 주소를 추가하지 않는다.

## 파일 사용

| 파일 | 내용 |
| --- | --- |
| `tokens.css` | 맨 위에 의미 토큰(`--color-*`, `--space-*`, `--radius-*`, `--text-*`, `--font-sans`, `--focus-ring`, `--texture`)과 대체 테마 블록이 있다. 그 아래는 팔레트 원본인 `--tg-<slug>-<0·25·50·75·100>` 100개와 `--gradient-<slug>` 20개다. |
| `tokens.json` | 20종 그라데이션. W3C Design Tokens 형식이고 5단 stop과 효과·파라미터 메타데이터를 담았다. |
| `preview.html` | 토큰과 구성 요소를 보여 주는 독립 미리보기. 더블클릭으로 열린다. `tokens.css`와 같은 폴더에 둔다. |
| `source/g01–g20.jpg` | 원본 카드 이미지(625×4096). 질감을 참고할 때만 본다. |

화면에 입힐 때는 `<link rel="stylesheet" href="tokens.css">`를 넣고, 색·글꼴·여백은 의미 토큰만 쓴다.

```html
<html data-theme="indigo-hour"> <!-- 기본이면 속성 생략 -->
```

색값은 카드에 인쇄된 hex를 읽은 것이다. 같은 자리의 픽셀을 샘플링한 값과 100개 모두 비교했고, 채널별 오차가 ±3 이내였다.

## 팔레트 20종

| # | slug | 톤 | 질감 효과 · 파라미터 |
|---|---|---|---|
| 01 | indigo-hour | 남색→라벤더→살구 | hatching, period 11px |
| 02 | cedar-smoke | 흑갈→베이지 | flow lines, spacing 12px |
| 03 | moon-haze | 회청→크림→회청(가운데 밝음) | film grain, 5% lightness |
| 04 | kyoto-dusk | 남색→회청→주황 | digits, cell 16px |
| 05 | harbor-dawn | 남색→로즈 | ring halftone, cell 13px |
| 06 | moss-light | 연녹→흑 | engraving, 3 layers at 9px |
| 07 | yuzu-grove | 크림→올리브 | triangle dots, cell 18px |
| 08 | aurora-field | 하늘→녹→흑 | LED matrix, pitch 13px |
| 09 | sage-horizon | 남색→하늘→연두 | hex dots, pitch 13px |
| 10 | kelp-forest | 흑녹→모래 | fluted glass, rib 14px |
| 11 | low-tide | 연녹회→청록→흑청 | wave lines, pitch 14px |
| 12 | fuji-morning | 아이보리→살구→남청 | contour bands, 5.5% lightness |
| 13 | snow-country | 연회→차콜 | ascii, ramp ` .:-=+*#%@` |
| 14 | lantern-dusk | 남색→베이지→회 | braille, dot pitch 7px |
| 15 | tottori-dunes | 남색→회→황토 | mezzotint, grain 4px |
| 16 | autumn-ridge | 흑갈→주황→모래 | diamond dots, cell 13px |
| 17 | persimmon-haze | 회청→감색 주황 | Bayer dither, 8×8 at 5px |
| 18 | plum-ember | 자흑→적→하늘→연보라 | pixel dither, cell 10px |
| 19 | shrine-gate | 흑남→적갈→연분홍 | CRT scanlines, triad 18px |
| 20 | red-horizon | 흑→적→분홍→회 | halftone, 14px at 45° |

## 사용 범위 (주의)

- 출처: @heydamir, "20 textured gradients for your next project" (X, 2026-12-01) https://x.com/heydamir/status/2127852614994075657 · 작성자 사이트 https://heydamir.design
- 게시물은 "for your next project"라고 했지만 **명시적인 라이선스는 없다.**
- hex 팔레트와 효과 이름은 사실 정보라서 토큰으로 써도 된다. 내부 자료, 강의 자료, 시안에는 그대로 쓴다.
- `source/` 원본 이미지는 **참고용으로만 둔다.** 외부 배포물이나 유료 산출물에 이미지를 그대로 넣지 말고, 질감은 위 방법으로 새로 만든다.
- 외부 상업 작업에 원본 이미지가 꼭 필요하면 작성자에게 문의한다(heydamir.design).

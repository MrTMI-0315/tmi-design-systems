# mr.tmi Design System 1.0

mr.tmi 개인 브랜드·디자인 시스템 가이드 (2026.11)

- **기준**: 인쇄물과 프로필 자산입니다.
  - 자산: `~/Desktop/Mr_TMI/vibe-projects/design-guide/mrtmi/assets/` (옛 경로 `~/Desktop/Mr_TMI/brand/mrtmi/`는 이곳을 가리키는 symlink. 워드마크 SVG·PNG, 프로필 아바타, `Rubik-600.ttf`)
  - 인쇄: `vibe-projects/djing-cue/reports/build/build_report.py` (A4 PDF 보고서)
- **웹은 기준이 아닙니다.** `~/repos/morning-wire/build.py`와 `~/repos/mrtmi-x-digest/_layouts/default.html`은 지금 값이 기준과 다릅니다. 다른 곳은 09장에 적었고, 화면에만 필요한 값(반응형 크기, 모션)은 08장에 따로 두었습니다.
- 규칙: 새 결과물은 이 문서의 기준 값으로 만듭니다. 기준을 바꿀 때는 `build_report.py`와 이 문서를 함께 고칩니다.
- 새로 지어낸 값은 없습니다. 전부 위 파일에서 옮겨 적었습니다.

---

## 01. 핵심

흑백입니다. 흰 종이에 검정 글자, 그 사이는 회색 세 단계뿐이고 색은 쓰지 않습니다.

### 관찰된 원칙

1. **색 없이 회색 단계로**: 강조는 검정 면(`.slab`)과 굵기로 합니다.
2. **제목은 명조, 본문은 고딕**: 제목과 큰 숫자는 Newsreader / Noto Serif KR, 본문은 Noto Sans KR입니다.
3. **브랜드 글꼴은 Rubik 600 하나**: 워드마크와 작은 라벨에만 씁니다.
4. **4px 단위 간격**: 4 / 8 / 16 / 32px.
5. **모서리는 작게**: 태그 4px, 상자 8px, 검정 면은 0.
6. **확인과 추정을 모양으로 구분**: 확인된 것은 검정 채움, 추정은 점선 테두리.
7. **한글은 단어 단위로 줄바꿈**: `word-break: keep-all`.

이 원칙은 CSS를 보고 정리한 문장이고, 어디에 적혀 있던 것은 아닙니다.

---

## 02. 워드마크

| 파일 | 내용 |
|---|---|
| `assets/mrtmi-wordmark.svg` | 검정 `#000000`, viewBox 882×270 |
| `assets/mrtmi-wordmark-white.svg` | 흰색 `#ffffff`, 같은 크기 |
| `assets/mrtmi-wordmark.png` | 검정, 882×270px |
| `assets/mrtmi-avatar.jpg` | 프로필용. 흰 바탕 정사각형 1024×1024px, 가운데 검정 워드마크 |
| `assets/Rubik-600.ttf` | 워드마크·라벨용 글꼴 |

- 표기는 소문자 `mr.tmi`입니다.
- `t`와 `m`이 겹쳐 붙은 형태로 윤곽선(path)이 따져 있습니다. **SVG를 그대로 쓰고, 글꼴로 다시 타이핑하지 않습니다.** 타이핑하면 겹침이 사라집니다.
- 글꼴은 Rubik 600으로 보입니다. 같은 폴더의 `Rubik-600.ttf`와 보고서의 `--brand`에서 추정한 것이고, 제작 기록으로 확인한 것은 아닙니다.
- 밝은 바탕에는 검정, 어두운 바탕에는 흰색을 씁니다. 다른 색 변형은 없습니다.
- 프로필에서는 정사각형 폭의 약 82%를 차지하고, 세로 가운데에 놓입니다.
- 인쇄에서 쓰인 크기: 표지 높이 22px, 본문 쪽 머리 높이 16px.

---

## 03. 색상

| 토큰 | 값 | 용도 |
|---|---|---|
| `--ink` | `#000000` | 본문, 워드마크, 검정 면 |
| `--ink-2` | `#4a4a4a` | 리드 문단, 보조 글자, 태그 글자 |
| `--ink-3` | `#6b6b6b` | 라벨, 캡션, 꼬리말, 태그 테두리, 표 머리 밑줄 |
| `--line` | `#d9d9d9` | 구분선 |
| `--paper-2` | `#f4f4f4` | 상자, 표 머리 바탕 |
| `--paper` | `#ffffff` | 종이, 프로필 바탕 |

- 검정 면 안의 캡션은 `#c4c4c4`입니다.
- 유채색은 없습니다.

---

## 04. 타이포그래피

```css
--display: "Newsreader", "Noto Serif KR", serif;
--body: "Noto Sans KR", sans-serif;
--brand: "Rubik", "Noto Sans KR", sans-serif;
```

| 요소 | 글꼴 | 크기 / 줄 높이 | 굵기 | 자간 |
|---|---|---|---|---|
| h1 | display | 40px / 48px | 500 | -0.02em |
| h2 | display | 28px / 36px | 600 | -0.005em |
| 큰 숫자·결론 번호 | display | 28px / 32px | 600 | -0.01em |
| h3 | body | 16px / 24px | 700 | |
| 리드 | body | 15px / 24px | 400, `--ink-2` | |
| 본문, h4 | body | 13px / 20px | 400, h4는 700 | |
| 캡션·표·꼬리말 | body | 12px / 18px | 400 | |
| 라벨 | brand | 12px / 16px | 600, `--ink-3` | 0.04em |
| 출처 목록 | body | 10px / 14px | 400, `--ink-2` | |
| 태그 | body | 10px / 14px | 400 | |

- 불러오는 굵기: Newsreader 500·600 (opsz 6–72), Noto Serif KR 500·600, Noto Sans KR 400·700, Rubik 600.

```html
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Newsreader:opsz,wght@6..72,500;6..72,600&family=Noto+Serif+KR:wght@500;600&family=Noto+Sans+KR:wght@400;700&family=Rubik:wght@600&display=block">
```

---

## 05. 간격·형태

| 토큰 | 값 |
|---|---|
| `--s1` | 4px |
| `--s2` | 8px |
| `--s4` | 16px |
| `--s8` | 32px |
| `--r-sm` | 4px (태그) |
| `--r-md` | 8px (상자, 흐름도 칸) |

- 검정 면은 모서리 0입니다.
- 그림자는 없습니다.
- 선은 1px만 씁니다.

### 쪽 (A4)

- 210×297mm, 여백 위 32px · 좌우 48px · 아래 64px.
- 쪽 머리: 높이 16px. 왼쪽 워드마크, 오른쪽 라벨. 아래 16px 띄움.
- 꼬리말: 아래에서 32px. 위 1px `--line`, 12px 글자, `--ink-3`.
- 2단 격자 간격 16px.

---

## 06. 컴포넌트

| 이름 | 모양 |
|---|---|
| 상자 `.box` | `--paper-2` 바탕, 모서리 8px, 여백 16px |
| 검정 면 `.slab` | `--ink` 바탕 흰 글자, 모서리 0, 여백 16px |
| 태그 `.t` | 10px 글자, 1px `--ink-3` 테두리, 모서리 4px, 좌우 4px |
| 태그 확인됨 `.t.ok` | 검정 채움, 흰 글자 |
| 태그 추정 `.t.est` | 점선 테두리 |
| 표 | 머리: `--paper-2` 바탕, 굵기 700, 밑줄 `--ink-3`. 본문: 밑줄 `--line`. 칸 여백 8px |
| 결론 행 `.concl` | 번호 칸 32px + 내용, 위아래 16px, 밑줄 `--line` |
| 흐름도 `.flow` | 칸마다 1px `--ink-3` 테두리, 모서리 8px, 사이에 화살표 |
| 목록 | 왼쪽 들여쓰기 18px, 항목 사이 4px |

---

## 07. 디자인 토큰 (그대로 복사)

```css
:root{--ink:#000;--ink-2:#4a4a4a;--ink-3:#6b6b6b;--line:#d9d9d9;--paper-2:#f4f4f4;--paper:#fff;
--display:"Newsreader","Noto Serif KR",serif;--body:"Noto Sans KR",sans-serif;--brand:"Rubik","Noto Sans KR",sans-serif;
--s1:4px;--s2:8px;--s4:16px;--s8:32px;--r-sm:4px;--r-md:8px}
html,body{margin:0;background:var(--paper);color:var(--ink);font-family:var(--body);font-size:13px;line-height:20px;
-webkit-print-color-adjust:exact;print-color-adjust:exact;word-break:keep-all}
```

---

## 08. 화면에만 필요한 값 (웹 현재 구현)

인쇄 기준에는 없는 항목입니다. 웹을 만들 때는 지금 쓰는 값을 참고합니다. 출처는 `morning-wire/build.py`입니다.

**누르는 영역**: 최소 44px, 버튼 높이 48px.

**포커스**: `outline: 2px solid`, `outline-offset: 3px`. 검정 면 안에서는 흰색.

**반응형 글자 크기**

| 토큰 | 값 |
|---|---|
| `--s-small` | `clamp(0.8125rem, 0.79rem + 0.1vw, 0.875rem)` |
| `--s-body` | `clamp(1.0625rem, 1rem + 0.25vw, 1.1875rem)` |
| `--s-lead` | `clamp(1.25rem, 1.1rem + 0.7vw, 1.625rem)` |
| `--s-head` | `clamp(2rem, 1.3rem + 3.2vw, 4rem)` |

**반응형 여백**: `--m: clamp(16px, 2vw, 28px)`, `--pad: clamp(40px, 4.5vw, 72px)`, `--gap: clamp(104px, 11vw, 176px)`. 전환점은 699px, 599px.

**모션**

```css
--ease-out: cubic-bezier(0.22, 1, 0.36, 1);
--ease-expo: cubic-bezier(0.16, 1, 0.3, 1);
```

| 움직임 | 값 |
|---|---|
| 버튼 누름 | `scale(0.97)`, 140ms |
| 밑줄·바탕 hover | 160–240ms ease |
| 내용 교체 | 420ms, 8px 아래에서 |
| 스크롤 등장 | 투명도 700ms + 이동 900ms, 22px 아래에서, 80ms씩 지연 |

- 모션은 `prefers-reduced-motion: no-preference`일 때만 켭니다.
- hover는 `(hover: hover) and (pointer: fine)`일 때만 켭니다.

**뜻이 있는 색** (웹에만 있음. 기준은 무채색이라 예외로 둡니다)

| 용도 | 값 |
|---|---|
| 상승 / 하락 | `#d0271d` / `#1f4fd6` |
| 분야 점: AI, Robotics, World News | `#2f5bd8`, `#1c8a55`, `#e9b21b` |
| 분야 점: Korea, Economy, Beauty | `#7d4cdb`, `#d8382b`, `#d6409a` |

---

## 09. 웹이 기준과 다른 곳

웹 저장소는 아직 고치지 않았습니다. 맞추려면 아래를 바꿉니다.

| 항목 | 기준 | 웹 현재 값 |
|---|---|---|
| 글자색 | `#000000` | `#0a0a0a` |
| 보조 글자 | `#4a4a4a`, `#6b6b6b` 두 단계 | `#666666` 한 단계 |
| 옅은 면 | `#f4f4f4` | `#f2f2f2` |
| 구분선 | `#d9d9d9` | `#e6e6e6` |
| 제목 글꼴 | 명조 (Newsreader, Noto Serif KR) | 고딕 (Pretendard) 500 |
| 본문 글꼴 | Noto Sans KR | Pretendard Variable (Noto Sans KR은 대체 글꼴) |
| 브랜드 글꼴 | Rubik 600 | Archivo 400 |
| 워드마크 | `mr.tmi` SVG | 자산을 쓰지 않고 사이트 이름을 Archivo로 크게 씀 |
| 이름 표기 | `mr.tmi` | `Mr TMI's x digest` |
| 모서리 | 4px, 8px | 0 |
| 간격 | 4 / 8 / 16 / 32px | `clamp()` 기반 |

웹 두 곳끼리도 어긋납니다: `#7d4cdb`가 morning-wire에서는 Korea, x-digest에서는 Insights이고, `--gap`은 104–176px과 72–128px입니다.

## 정해지지 않은 값

파일 어디에도 없어서 적지 않았습니다. 정하면 이 문서에 추가합니다.

- 워드마크 보호 여백, 최소 크기, 금지 사례
- 워드마크 제작 기록 (글꼴·자간·겹침 값)
- 아이콘 규칙
- 문구 톤 (Voice & Tone)
- 발표 자료(PPT), 명함, SNS 이미지 규격
- 웹을 기준에 실제로 맞출지와 그 범위 (특히 제목을 명조로 바꿀지, 워드마크를 `mr.tmi` SVG로 바꿀지)

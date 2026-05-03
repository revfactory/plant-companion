# 비주얼 아트 디렉션

> 작성: visual-art-director / 2026-05-01
> 대상 컨셉: MVP 1 "비동기 식물 동거인" — 카톡처럼 말 거는 식물, 사진 한 장 일기, 죽음 정상화
> 베이스: `반려식물_캐릭터_서비스_기획리포트.md` + `_workspace/03_idea_generator.md`
> 원칙: "세상에 없는 스타일". 안전한 화이트(애플) 시스템 디폴트 금지. 위험한 발산 → 신뢰성 있는 수렴.

---

## 0. 디자인 결정의 출발점 (왜 이 3개인가)

기획 리포트의 4가지 정서 축을 비주얼 언어로 번역해야 한다.
1. **살아있음의 모순** — 응답 없는 살아있음 → 식물의 "숨"이 보이는 비주얼
2. **백지 공포의 해소** — 빈 화면이 위협이 아닌 초대 → 여백의 따뜻함
3. **죽음 정상화** — 시들음·환생을 미적으로 끌어안기 → "쇠퇴의 우아함"이 필요
4. **AI는 친구가 아니라 통역사** — 인격이 인간을 가장하지 않음 → 비-인간적인 식물성·물성

이 4축에서 정확히 다른 미학 패밀리 3개를 의도적으로 분기:
- **A — Organic Plant Glass**: 식물성·생체성·살아있는 광택 (몰입형 정서)
- **B — Post-Y2K Tamagotchi Diary**: 디지털 노스탤지어·픽셀·CRT (게임화·재미)
- **C — Letter from a Plant**: 편지·종이·손글씨·다큐멘터리 (서정·진지)

---

## 1. 발산 시안 3개

### Concept A — Organic Plant Glass (유기적·식물성·다크 글래스)

#### 키워드 5개
유기적(organic) · 살아있는 광택(living gloss) · 잎맥(venation) · 식물성 글래스모피즘(botanical glass) · 깊은 풀빛 어둠(deep chlorophyll dark)

#### 컬러 팔레트 (다크 베이스)
| Role | HEX | 설명 |
|------|-----|------|
| `bg` (primary dark) | `#0B1410` | 깊은 숲 바닥 — 거의 검정이지만 미세한 풀빛 |
| `bg-elev` (surface) | `#142420` | 카드/패널 한 단계 위 |
| `fg` (text primary) | `#EFE9D9` | 따뜻한 본문 (콘트라스트 비 vs `#0B1410` ≈ 13.4:1, AAA) |
| `fg-muted` (subtle) | `#A8B4A0` | 보조 텍스트 (vs bg 6.0:1, AA Large+) |
| `accent` (leaf-glow) | `#7FE3A1` | 광합성 글로우 — CTA·강조 (vs bg 9.7:1) |
| `accent-warm` (skin glow) | `#FFB58A` | 살빛 글로우 — 메시지 말풍선·체온 (vs bg 7.6:1) |
| `dark-deep` | `#03070A` | 진공 — 비네팅·하단 페이드 |
| `leaf` (motif) | `#3D7A55` | 잎맥 SVG 컬러 |
| `glow` (radial) | `rgba(127,227,161,0.18)` | 마우스 추적 헤일로 |

#### 타이포
- **Display**: `Fraunces` (variable, soft·optical) — 식물의 곡선과 어울리는 컨템포러리 세리프. weight 200~900, optical size, soft 100. 한국어는 `Pretendard` 800.
- **Body**: `Inter` (영문) + `Pretendard` (한국어) — 가독성 + 디지털 정합성.
- **Mono**: `JetBrains Mono` — 데이터 라벨·시각 강조용.

#### 레이아웃 그리드
- 12 컬럼, gutter 24px, 최대 콘텐츠 폭 1280px.
- **숨쉬는 그리드**: 섹션마다 베이스라인 ±8px 미세 변형 — 완벽한 격자 거부 (식물의 비대칭성).
- 히어로는 풀스크린 100vh, 좌측 60% 카피 + 우측 40% 라이브 식물 일러.

#### 비주얼 모티프
- **잎맥 SVG**: SVG path로 그린 모눈 잎맥이 섹션 구분선으로 흐름. 마우스 추적에 미세 굴절.
- **액체 메니스커스**: CTA 버튼 호버 시 표면이 물방울 흔들림 (border-radius 변형 + filter blur).
- **글로벌 라디얼 글로우**: 마우스 위치 따라 잎-그린 글로우가 따라옴 (살아있는 광원).
- **노이즈 텍스처**: SVG `<feTurbulence>` baseFrequency 0.9, 5% 알파 — 다크 영역의 죽은 평탄함을 막음.

#### 배경 컨셉 (motion-architect 시드)
- **메인**: 잎맥 SVG가 페이지 전체에 한 장 깔린 채, 잎맥의 path가 천천히 (60s loop) 광합성처럼 빛이 흘러감 (`stroke-dashoffset` 애니메이션).
- **마우스 트리거**: 라디얼 글로우가 마우스를 따라옴, lerp 0.08로 부드럽게.
- **스크롤 트리거**: 섹션 진입 시 잎맥 path가 그려지는 듯한 reveal.

#### 구현 위험
- 글래스모피즘(`backdrop-filter: blur`)은 모바일 사파리에서 GPU 부담. fallback: 반투명 솔리드.
- 살빛 그라디언트 메쉬가 색번짐 위험 → CSS `conic-gradient` + 작은 노이즈로 디더링.

---

### Concept B — Post-Y2K Tamagotchi Diary (포스트디지털 노스탤지어)

#### 키워드 5개
픽셀(pixel) · CRT 인광(CRT phosphor) · Y2K 콜라주(Y2K collage) · 다마고치(tamagotchi) · 형광 마젠타(neon magenta)

#### 컬러 팔레트 (어반 다크 + 픽셀 인광)
| Role | HEX | 설명 |
|------|-----|------|
| `bg` | `#0E0814` | CRT 꺼졌을 때 검은 보라 |
| `bg-elev` | `#1B0F2A` | 픽셀 화분 카드 베이스 |
| `fg` | `#F0F8E6` | 인광 흰빛 (vs bg 15.8:1) |
| `fg-muted` | `#9B8FB8` | 보조 (vs bg 5.5:1) |
| `accent-magenta` | `#FF49B4` | Y2K 핫핑크 (vs bg 6.4:1) |
| `accent-cyan` | `#5AF0E0` | CRT 청록 (vs bg 11.4:1) |
| `accent-lime` | `#C8FF55` | 새싹 인광 (vs bg 14.1:1) |
| `pixel-shadow` | `#000000` | 픽셀 1px 그림자 (8bit 룩) |

#### 타이포
- **Display**: `VT323` (CRT 도트) — 제목·숫자에 강하게.
- **Body**: `IBM Plex Sans KR` — 한국어 본문은 또렷한 산세리프 (픽셀 본문은 가독성 부족).
- **Mono**: `JetBrains Mono` — 코드/메시지 카운터.
- **Accent**: `Press Start 2P` — 8bit 강조 (한정 사용).

#### 레이아웃 그리드
- **8px 픽셀 그리드 강제**. 모든 위치가 8의 배수.
- 섹션 카드는 8bit 다이얼로그 박스 스타일 (1px sharp border + 1px offset shadow).
- 히어로는 다마고치 LCD 비율(4:3) 가상 화면 + 주변 콜라주.

#### 비주얼 모티프
- **픽셀 화분**: 24x24 도트 화분 SVG 5종 (선인장/몬스테라/다육/허브/시들이).
- **CRT 스캔라인**: 전체 화면에 1px 가로 라인 (`repeating-linear-gradient`) 알파 8%.
- **노이즈/지터**: 텍스트가 0.5px 미세 떨림 (`@keyframes jitter`).
- **콜라주 스티커**: 별·하트·꽃 90년대 스티커 클립아트 풍 (SVG 인라인).
- **글리치**: 호버 시 RGB 채널 스플릿 (text-shadow 매젠타+시안 분리).

#### 배경 컨셉
- **메인**: CRT 스캔라인 + 드물게 가로 글리치 줄이 1초 단위로 1프레임 깜빡.
- **마우스 트리거**: 마우스 주변 16x16 픽셀이 라이트닝 — 그리드의 도트가 점등.
- **스크롤 트리거**: 픽셀 화분이 스크롤에 따라 다른 상태로 점프(8프레임 스프라이트).

#### 구현 위험
- VT323/Press Start 2P는 한국어 폰트 셋이 없음 → 한글은 IBM Plex Sans KR로 폴백 강제.
- 픽셀 룩은 hi-DPI에서 흐려짐 → `image-rendering: pixelated` + SVG nearest neighbor.
- 깜빡임/글리치가 광과민성 사용자에게 위험 → `prefers-reduced-motion` 강제 분기.

---

### Concept C — Letter from a Plant (편지·다큐멘터리·종이)

#### 키워드 5개
편지(letter) · 종이 결(paper grain) · 손글씨(handwritten) · 단풍 적색(autumn red) · 박물관 라벨(museum label)

#### 컬러 팔레트 (베이지 라이트)
| Role | HEX | 설명 |
|------|-----|------|
| `bg` | `#F4EEDF` | 빛바랜 편지지 |
| `bg-elev` | `#FBF7EC` | 한 톤 위 종이 (메모지) |
| `fg` | `#2A1F14` | 만년필 잉크 검정 (vs bg 13.8:1, AAA) |
| `fg-muted` | `#6E5D45` | 흐려진 잉크 (vs bg 5.1:1) |
| `accent-maple` | `#B83D1F` | 단풍·도장·중요 표시 (vs bg 5.6:1) |
| `accent-leaf` | `#5A6E3D` | 옅은 잎 (vs bg 4.8:1) |
| `paper-shadow` | `rgba(58,40,20,0.06)` | 종이 그림자 |
| `stamp-red` | `#9C2A1A` | 도장 빨강 |

#### 타이포
- **Display**: `Cormorant Garamond` — 책·편지의 고전 세리프. weight 300~700.
- **Body**: `Source Serif KR` (구글 폰트, 한국어 본문 세리프) — 한국어가 영문과 같은 세리프 톤.
- **Script**: `Caveat` (영문 손글씨) + `Gaegu` (한국어 손글씨, 구글 폰트) — 식물 메시지 인용에만.
- **Mono**: `JetBrains Mono` — 날짜·메타데이터 라벨.

#### 레이아웃 그리드
- 책 펼침 비율 — 12컬럼 좌우 페이지 컨셉. 좌측은 사진·라벨, 우측은 본문.
- 섹션 사이에 종이 접힘선 (1px dashed) — 박물관 도록 풍.
- 히어로는 풀스크린 편지지 + 봉투에서 꺼내지는 reveal.

#### 비주얼 모티프
- **종이 텍스처**: SVG `<feTurbulence>` baseFrequency 0.5 + alpha 4% (종이 결).
- **손글씨 밑줄**: 강조 단어 아래에 수기 곡선 SVG path.
- **도장 마크**: 단풍 적색 원형 도장 (날짜 인장 풍) — CTA 강조에 1회.
- **압화(壓花) 일러**: 잎 사진 풍 SVG — 박물관 식물 표본 라벨 옆에.
- **얼룩**: 미세 워터마크 (커피 자국 풍) 옅은 베이지 원형.

#### 배경 컨셉
- **메인**: 종이 결 텍스처가 정적으로 깔림. 거의 움직이지 않음.
- **마우스 트리거**: 마우스가 지나간 자리에 잠시 잉크 번짐 (얇은 잉크 스플래시 SVG, 2초 페이드).
- **스크롤 트리거**: 페이지 모서리가 살짝 접혀 다음 페이지 미리보기.
- **시간 트리거**: 5초마다 손글씨 메모지가 한 장씩 살며시 떨어짐 (왼쪽→오른쪽 사선).

#### 구현 위험
- 라이트 톤은 OLED·다크 모드 사용자에게 눈부심 — 다크 모드 스위치 필수.
- 손글씨 폰트 한국어 라이선스 (Gaegu는 SIL OFL OK, Caveat는 영문만).
- 정서가 너무 진지해서 페르소나 A(SNS 자랑형)에게 약함.

---

## 2. 평가 매트릭스

가중치: 차별성(0.35) · 컨셉적합(0.30) · 구현(0.20) · 모션잠재력(0.15)

| 시안 | 차별성 | 컨셉적합 | 구현 | 모션 | 가중합 |
|------|--------|----------|------|------|--------|
| **A** Organic Plant Glass | 4 | 5 | 4 | 5 | **4.45** |
| **B** Post-Y2K Tamagotchi | 5 | 3 | 3 | 4 | 3.85 |
| **C** Letter from a Plant | 4 | 4 | 5 | 3 | 4.05 |

### 채점 근거
- **A 차별성 4**: 다크 글래스 + 잎맥 + 살빛 글로우 결합은 식물 앱에서 0건. 단 "다크 글래스" 자체는 흔함 → 5는 못 줌.
- **A 컨셉적합 5**: "살아있음의 모순"·"AI는 통역사"·"식물성"을 모두 직격. MVP 1 "비동기 동거인"의 따뜻함과 일치.
- **A 모션 5**: 잎맥 그려짐, 마우스 추적 글로우, 액체 메니스커스 — motion-architect에 가장 풍부한 시드.
- **B 차별성 5**: 식물 + Y2K는 한국·글로벌 0건. 압도적.
- **B 컨셉적합 3**: 다마고치 톤이 "정서 동반자"보다는 "가상 펫 게임"에 치우침 — 기획 리포트 §3 차별 "Tamagotchi 시간 압박과 의도적 차별"과 충돌 가능.
- **B 구현 3**: 광과민성 분기, 픽셀 hi-DPI, 글리치 접근성 등 추가 비용.
- **C 차별성 4**: 편지·종이 톤은 베이비빌리·맘스다이어리 라이트 인접 — 완전 새롭진 않음.
- **C 컨셉적합 4**: "죽음 정상화"·"메모리 뱅크"·"환생 시드뱅크" 정서 깊이에 강함. 단 페르소나 A의 SNS 자랑 욕구에 약함.
- **C 구현 5**: 정적 + 작은 트리거. 가장 안전.
- **C 모션 3**: 종이 결·잉크 번짐만으로 "인터랙티브" 핵심 가치 충족 어려움.

**1순위 A (4.45)**, 2순위 C (4.05), 3순위 B (3.85).

---

## 3. 선정 (하이브리드)

### 픽: **Concept A — Organic Plant Glass** (베이스) + **B의 픽셀 화분 보너스 모티프** (이스터에그) + **C의 손글씨 인용 1회** (메시지 회상 영역)

### 이유
1. 가중합 1위 (4.45). 차별성·컨셉적합·모션 잠재력 모두 안정적.
2. MVP 1 "비동기 식물 동거인"의 핵심 정서(살아있음의 응답·메모리·환생)와 가장 일치.
3. 페르소나 A·B 동시 흡수 — 다크 톤은 1인 가구 감성 + 따뜻한 살빛 글로우는 외로움 정서.
4. motion-architect에게 가장 풍부한 시드(잎맥 path, 마우스 글로우, 액체 메니스커스)를 전달 가능.
5. WCAG AAA 본문 콘트라스트(13.4:1) 확보로 가독성 안전판.

### 다른 시안에서 가져온 요소 (의도적 하이브리드)
- **B의 픽셀 화분 (I-002 종+환경 시드 카드 시각화)**: 페이지 어딘가 "환생 시드뱅크" 섹션에 24x24 픽셀 화분 5종을 인라인 SVG로 배치 → "다마고치 추억"이라는 페르소나 A·B의 어린 시절 기억 트리거. 고립된 컴포넌트라서 톤 충돌 안 함.
- **C의 손글씨 인용**: "1주일 전 너랑 분무했지" 같은 메모리 회상 메시지를 `Caveat` + `Gaegu`로 한 번 인용. 식물의 1인칭 발화가 따뜻하게 들림. 본문 99%는 A 톤 유지.

---

## 4. 디자인 토큰 (선정안 기준 — 즉시 CSS 변수로 복붙 가능)

### Color
```css
:root {
  /* Core */
  --color-bg: #0B1410;            /* 깊은 숲 바닥 */
  --color-bg-elev: #142420;       /* 카드/패널 */
  --color-bg-deep: #03070A;       /* 비네팅 */
  --color-fg: #EFE9D9;            /* 본문 (vs bg 13.4:1 AAA) */
  --color-fg-muted: #A8B4A0;      /* 보조 (vs bg 6.0:1) */

  /* Accents */
  --color-accent: #7FE3A1;        /* 광합성 글로우 (CTA) */
  --color-accent-warm: #FFB58A;   /* 살빛 글로우 (메시지) */
  --color-leaf: #3D7A55;          /* 잎맥 SVG */
  --color-glow: rgba(127, 227, 161, 0.18);
  --color-glow-warm: rgba(255, 181, 138, 0.14);

  /* Bonus motif (B 픽셀 화분 영역에서만) */
  --color-pixel-magenta: #FF49B4;
  --color-pixel-cyan: #5AF0E0;

  /* Bonus motif (C 손글씨 인용에서만) */
  --color-paper: #F4EEDF;
  --color-paper-ink: #2A1F14;
}
```

### Typography
```css
:root {
  --font-display: 'Fraunces', 'Pretendard', system-ui, sans-serif;
  --font-body: 'Inter', 'Pretendard', system-ui, sans-serif;
  --font-mono: 'JetBrains Mono', 'D2 Coding', monospace;
  --font-script: 'Caveat', 'Gaegu', cursive; /* 식물 회상 인용 한정 */

  /* Size scale */
  --fs-xs: 12px;
  --fs-sm: 14px;
  --fs-base: 16px;
  --fs-md: 20px;
  --fs-lg: 28px;
  --fs-xl: 40px;
  --fs-2xl: 64px;
  --fs-3xl: 96px;
  --fs-4xl: 128px;

  /* Line heights */
  --lh-tight: 1.05;
  --lh-snug: 1.25;
  --lh-base: 1.6;
  --lh-relaxed: 1.8;

  /* Weights */
  --fw-light: 300;
  --fw-regular: 400;
  --fw-medium: 500;
  --fw-bold: 700;
  --fw-black: 900;
}
```

#### Font Imports
```html
<!-- Google Fonts (Fraunces variable + Inter + Caveat + Gaegu + JetBrains Mono) -->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght,SOFT@9..144,200..900,0..100&family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500&family=Caveat:wght@400;600&family=Gaegu:wght@300;400;700&display=swap" rel="stylesheet">

<!-- Pretendard CDN -->
<link rel="stylesheet" as="style" crossorigin href="https://cdn.jsdelivr.net/gh/orioncactus/pretendard@v1.3.9/dist/web/variable/pretendardvariable-dynamic-subset.min.css" />
```

### Space / Radius / Shadow / Motion
```css
:root {
  /* Space (4px base) */
  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-5: 24px;
  --space-6: 40px;
  --space-7: 64px;
  --space-8: 96px;
  --space-9: 144px;

  /* Radius */
  --radius-sm: 4px;
  --radius-md: 12px;
  --radius-lg: 24px;
  --radius-xl: 40px;
  --radius-full: 9999px;

  /* Shadows */
  --shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.4);
  --shadow-md: 0 8px 24px rgba(0, 0, 0, 0.5), 0 2px 6px rgba(0, 0, 0, 0.3);
  --shadow-lg: 0 24px 64px rgba(0, 0, 0, 0.6), 0 8px 16px rgba(0, 0, 0, 0.4);
  --shadow-glow: 0 0 64px rgba(127, 227, 161, 0.25), 0 0 32px rgba(127, 227, 161, 0.15);
  --shadow-glow-warm: 0 0 48px rgba(255, 181, 138, 0.20);
  --shadow-inset: inset 0 1px 0 rgba(255, 255, 255, 0.05);

  /* Glass */
  --glass-bg: rgba(20, 36, 32, 0.55);
  --glass-border: rgba(127, 227, 161, 0.15);
  --glass-blur: blur(16px);

  /* Easing */
  --ease-out: cubic-bezier(0.16, 1, 0.3, 1);
  --ease-spring: cubic-bezier(0.34, 1.56, 0.64, 1);
  --ease-leaf: cubic-bezier(0.4, 0.0, 0.2, 1);   /* 잎이 흔들리는 자연스러움 */

  /* Duration */
  --dur-fast: 180ms;
  --dur-base: 320ms;
  --dur-slow: 640ms;
  --dur-ambient: 60s;  /* 잎맥 광합성 흐름 */
}
```

### Z-Index 레이어 (motion-architect 참고)
```css
:root {
  --z-bg-vein: 0;       /* 잎맥 SVG 배경 */
  --z-bg-glow: 1;       /* 마우스 글로우 */
  --z-content: 10;
  --z-nav: 50;
  --z-modal: 100;
}
```

---

## 5. 비주얼 모티프 라이브러리

### 5-1. 잎맥(venation) SVG 컨셉
모눈 패턴 위에 main vein → secondary veins 분기 구조. 수학적으로는 **L-system 2회 재귀** 또는 단순 **fractal branching**. 핵심은 stroke-dasharray + animate로 path가 그려지는 효과.

```html
<!-- 인라인 SVG: 잎맥 1유닛 (반복 사용) -->
<svg viewBox="0 0 800 600" xmlns="http://www.w3.org/2000/svg" class="vein-bg" preserveAspectRatio="xMidYMid slice">
  <defs>
    <filter id="leaf-glow">
      <feGaussianBlur stdDeviation="2" result="blur"/>
      <feMerge>
        <feMergeNode in="blur"/>
        <feMergeNode in="SourceGraphic"/>
      </feMerge>
    </filter>
  </defs>
  <g stroke="#3D7A55" stroke-width="1" fill="none" stroke-linecap="round" filter="url(#leaf-glow)">
    <!-- main vein -->
    <path d="M0,300 Q200,280 400,300 T800,310" stroke-width="1.4" opacity="0.55"/>
    <!-- secondary veins (양쪽으로 분기) -->
    <path d="M120,295 Q160,200 220,140" opacity="0.35"/>
    <path d="M120,305 Q160,400 220,460" opacity="0.35"/>
    <path d="M280,290 Q320,180 360,100" opacity="0.30"/>
    <path d="M280,310 Q320,420 360,500" opacity="0.30"/>
    <path d="M460,300 Q520,210 600,150" opacity="0.32"/>
    <path d="M460,310 Q520,400 600,460" opacity="0.32"/>
    <path d="M620,300 Q680,230 740,180" opacity="0.28"/>
    <!-- micro veins -->
    <path d="M180,260 L200,210" opacity="0.20"/>
    <path d="M340,260 L360,200" opacity="0.20"/>
    <path d="M520,260 L540,210" opacity="0.20"/>
  </g>
</svg>
```

### 5-2. 픽셀 화분 도트 (B 하이브리드 — 환생 시드뱅크 영역 한정)
24x24 픽셀, `<rect>` 5x5 단위로 표현. 5종 (선인장/몬스테라/다육/허브/시들이) 중 1종 예시:

```html
<svg viewBox="0 0 24 24" width="48" height="48" style="image-rendering: pixelated" shape-rendering="crispEdges">
  <!-- 화분 -->
  <rect x="6" y="16" width="12" height="6" fill="#7A4A2E"/>
  <rect x="7" y="15" width="10" height="1" fill="#5A3520"/>
  <!-- 잎 -->
  <rect x="11" y="6" width="2" height="10" fill="#5A8A3A"/>
  <rect x="9" y="9" width="2" height="2" fill="#7FE3A1"/>
  <rect x="13" y="11" width="2" height="2" fill="#7FE3A1"/>
  <rect x="10" y="4" width="4" height="2" fill="#7FE3A1"/>
</svg>
```

### 5-3. 그라디언트 메쉬
```css
.hero-gradient {
  background:
    radial-gradient(ellipse 80% 60% at 30% 20%, rgba(127, 227, 161, 0.18), transparent 60%),
    radial-gradient(ellipse 60% 50% at 80% 80%, rgba(255, 181, 138, 0.12), transparent 55%),
    radial-gradient(ellipse 100% 100% at 50% 100%, #03070A, transparent 60%),
    #0B1410;
}
```

### 5-4. 노이즈 텍스처 (인라인 SVG, base64 또는 dataURI)
```css
.noise::after {
  content: "";
  position: absolute;
  inset: 0;
  pointer-events: none;
  opacity: 0.04;
  mix-blend-mode: overlay;
  background-image: url("data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 200 200'><filter id='n'><feTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='2' stitchTiles='stitch'/></filter><rect width='100%' height='100%' filter='url(%23n)'/></svg>");
}
```

### 5-5. 액체 메니스커스 (CTA 호버)
```css
.btn-primary {
  background: var(--color-accent);
  color: var(--color-bg);
  padding: var(--space-4) var(--space-6);
  border-radius: var(--radius-full);
  transition: border-radius var(--dur-slow) var(--ease-spring),
              transform var(--dur-base) var(--ease-out),
              box-shadow var(--dur-base) var(--ease-out);
  box-shadow: var(--shadow-glow);
}
.btn-primary:hover {
  border-radius: 30% 70% 65% 35% / 50% 40% 60% 50%;  /* 액체 변형 */
  transform: translateY(-2px) scale(1.02);
  box-shadow: 0 0 96px rgba(127, 227, 161, 0.4);
}
```

---

## 6. 배경 컨셉 (motion-architect 전달용)

### 무엇이 움직이는가
1. **잎맥 SVG path** — 60초 loop로 `stroke-dashoffset` 애니메이션 (광합성 빛이 흐름).
2. **마우스 추적 라디얼 글로우** — `requestAnimationFrame` + lerp 0.08, jade-green 80% / skin-warm 20% 블렌드. 카피 영역 진입 시 살짝 따뜻해짐.
3. **CTA 액체 메니스커스** — 호버에만 작동, border-radius 변형.
4. **섹션 reveal** — 스크롤 시 IntersectionObserver로 잎맥 path가 그려지는 효과 (1.2초).
5. **메시지 말풍선 호흡** — 식물 메시지 카드는 0.05 scale로 4초 호흡 (살아있음의 시그널).

### 무엇이 멈춰있는가
- 본문 텍스트 (가독성 우선)
- 그리드 / 레이아웃 / 타이포그래피
- 노이즈 텍스처 (정적이지만 mix-blend로 깊이 추가)

### 마우스 / 스크롤 / 시간 트리거
| 트리거 | 반응 |
|--------|------|
| 마우스 이동 | 라디얼 글로우 따라옴 |
| 마우스 호버 (CTA) | 액체 메니스커스 + 글로우 강화 |
| 마우스 호버 (메시지 카드) | 살빛 글로우 미세 강화 |
| 스크롤 진입 | 잎맥 path 그려짐 + 카드 fade-up |
| 스크롤 진행 | 히어로 시차(parallax) 살짝 (0.2 ratio) |
| 시간 (60s ambient) | 잎맥 광합성 흐름 |
| 시간 (4s breathing) | 메시지 카드 호흡 |
| `prefers-reduced-motion` | 시간 기반 모션 모두 정지, 마우스/스크롤만 유지 |

### 톤 (강한가 / 부드러운가)
**부드러움 압도적**. 다마고치(B)의 글리치 같은 자극은 의도적으로 배제. "살아있음의 호흡" = 느린·꾸준·자연스러운. 단 CTA 1회는 의도적으로 강한 액체 메니스커스 (행동 유도).

---

## 7. frontend-builder 전달 패키지

### 7-1. CSS 변수 dump (4번 그대로 복붙)
위 4번 섹션 전체를 `<style>` 또는 `:root {}`에 넣기.

### 7-2. 폰트 import URL 또는 @import 라인
```html
<!-- HTML head 안 -->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght,SOFT@9..144,200..900,0..100&family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500&family=Caveat:wght@400;600&family=Gaegu:wght@300;400;700&display=swap" rel="stylesheet">
<link rel="stylesheet" as="style" crossorigin href="https://cdn.jsdelivr.net/gh/orioncactus/pretendard@v1.3.9/dist/web/variable/pretendardvariable-dynamic-subset.min.css">
```

### 7-3. 인라인 SVG 스니펫 1~2개
- **잎맥 배경** (5-1 참조) — `<body>` 직속 `position: fixed; inset: 0; z-index: var(--z-bg-vein); opacity: 0.4` 로 깔기.
- **픽셀 화분 5종** (5-2 참조) — "환생 시드뱅크" 섹션에 인라인.

### 7-4. 그라디언트 정의
```css
/* Hero 배경 */
.bg-hero {
  background:
    radial-gradient(ellipse 80% 60% at 30% 20%, rgba(127, 227, 161, 0.18), transparent 60%),
    radial-gradient(ellipse 60% 50% at 80% 80%, rgba(255, 181, 138, 0.12), transparent 55%),
    radial-gradient(ellipse 100% 100% at 50% 100%, var(--color-bg-deep), transparent 60%),
    var(--color-bg);
}

/* Glass 카드 */
.card-glass {
  background: var(--glass-bg);
  backdrop-filter: var(--glass-blur);
  -webkit-backdrop-filter: var(--glass-blur);
  border: 1px solid var(--glass-border);
  border-radius: var(--radius-lg);
  box-shadow: var(--shadow-md), var(--shadow-inset);
}

/* CTA 메니스커스 (5-5 참조) */

/* 식물 메시지 말풍선 (살빛 글로우) */
.msg-bubble {
  background: linear-gradient(135deg, rgba(255, 181, 138, 0.08), rgba(255, 181, 138, 0.02));
  border: 1px solid rgba(255, 181, 138, 0.25);
  border-radius: var(--radius-lg);
  padding: var(--space-5);
  box-shadow: var(--shadow-glow-warm);
}
.msg-bubble .msg-quote {
  font-family: var(--font-script);
  font-size: var(--fs-md);
  color: var(--color-accent-warm);
  line-height: var(--lh-relaxed);
}
```

### 7-5. 한국어 본문 fallback 강제 가이드
- 모든 텍스트 컨테이너의 `font-family` 첫 항목 다음에 항상 `'Pretendard'` 명시.
- Fraunces는 영문 헤드라인 + 큰 숫자에만, 한국어 헤드라인은 `Pretendard 800`.
- 손글씨 인용은 한국어일 때 `Gaegu`, 영문일 때 `Caveat`.

### 7-6. 접근성 안전판
- 본문 콘트라스트 13.4:1 (AAA) — 충족.
- `prefers-reduced-motion`: 잎맥 60s loop, 호흡 4s, 액체 메니스커스 모두 OFF. 마우스/스크롤은 유지.
- 포커스 링: `outline: 2px solid var(--color-accent); outline-offset: 4px;` (글로우와 별도, 시각 명확).

---

## 8. 빠른 핸드오프 요약 (motion-architect / frontend-builder가 곧장 작업 시작 가능)

- **무드 한 줄**: "어두운 숲에서 잎맥을 따라 흐르는 빛, 그리고 살빛으로 따뜻한 식물의 한마디."
- **메인 컬러 3개**: `#0B1410` (deep forest bg) / `#7FE3A1` (leaf glow accent) / `#FFB58A` (skin glow warm).
- **메인 폰트 패밀리**: `Fraunces` (display) + `Inter` (body 영문) + `Pretendard` (body 한국어) + `Caveat`/`Gaegu` (식물 손글씨 인용 한정).
- **랜딩 핵심 영역 5개**:
  1. Hero — 풀스크린 + 잎맥 ambient + 마우스 글로우 + Fraunces 거대 헤드라인
  2. "오늘 잘 잤어?" 메시지 카드 — 살빛 글로우 + 손글씨 인용 1줄
  3. 백지 공포 해소 (사진→일기) — 글래스 카드 트랜지션
  4. 죽음 정상화 + 환생 시드뱅크 — 픽셀 화분 5종 (B 하이브리드 영역)
  5. CTA — 액체 메니스커스 + 글로우 + Pretendard 한국어 강조

---

## 변경 이력
| 날짜 | 버전 | 변경 |
|------|------|------|
| 2026-05-01 | v1.0 | 초기 발산 3개 + 수렴 1개(A + B의 픽셀 화분 + C의 손글씨 인용 하이브리드) |

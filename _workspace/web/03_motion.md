# 모션 아키텍처

> 작성: motion-architect / 2026-05-01
> 베이스: `01_content.md` 인터랙션 의도 7카드 + `02_visual.md` Concept A Organic Plant Glass
> 목표: 모든 모션이 "식물의 살아있음 + 비동기 동거"를 강화. 60fps + 단일 HTML.
> 톤 한 줄: "어두운 숲에서 잎맥을 따라 빛이 흐르고, 마우스가 닿는 곳에 살빛이 번진다. 카톡 메시지처럼 도착하고, 호흡처럼 머문다."

---

## 1. 배경 애니메이션 후보 3개

### 후보 1: 잎맥 광합성 그리드 (Canvas 2D + SVG path 격자)

- **메커니즘**: 페이지 전체 fixed canvas. 절차적으로 생성한 잎맥 path 격자(메인 vein 1줄 + 분기 secondary 6~8줄 × N 셀)를 격자 형태로 배치. 각 path는 `setLineDash([dashLen, gapLen])` + `lineDashOffset` 점진 감소로 광합성 빛이 흐름. 마우스 위치 기준 가까운 셀의 vein은 dashOffset 속도와 stroke alpha가 강해짐(라디얼 영향 반경 220px). 살빛 라디얼 글로우는 별도 레이어 `globalCompositeOperation = 'lighter'`로 합성.
- **입력 축**: time(60s ambient loop) + mouse(lerp 0.08 글로우 추적) + scroll(parallax 0.2)
- **기술**: 순수 Canvas 2D + requestAnimationFrame. SVG path는 `Path2D` 객체로 캐싱하고 `ctx.stroke(path)`. 의존성 0.
- **라인 수 추정**: ~180줄 (init 30, generateVeins 60, render 50, mouse/resize 20, reduced-motion 분기 20)
- **의존성**: 0 (CDN 불필요)
- **성능**: 데스크톱 1280×720 기준 6×4 = 24셀 × 9 path = 216 path stroke / frame, Path2D 캐시 시 60fps 안정. 모바일은 셀 4×3 = 12셀로 다운스케일, DPR cap 1.0, ~50fps.
- **폴백**: prefers-reduced-motion → ambient 시간 모션 정지, 정적 vein 1프레임만 렌더, 마우스 글로우는 유지하되 lerp 0.2로 즉각화. low-end(GPU tier 추정 fallback)는 vein 셀 6→3개.
- **위험**: stroke 그라디언트 비용 — `createRadialGradient`는 frame마다 만들지 않고 init 시 1회만 + 이동은 `setTransform`으로. blur 안 씀(`filter: blur`는 캔버스에서 비싸다). 글로우는 그라디언트 알파만으로 표현.

### 후보 2: 호흡하는 잎 입자장 (Canvas 2D 파티클)

- **메커니즘**: 잎 모양 입자 N개(데스크톱 220, 모바일 80)를 화면에 흩뿌리고, 각 입자는 자체 phase로 sin 호흡(scale ±5%) + 미세 drift(0.05 px/frame). 마우스 반경 180px 내 입자는 살빛으로 바뀌며 0.4초간 글로우. 스크롤 시 vy에 -0.1 가속 → "잎이 위로 떠오름" 효과. 잎은 SVG 인라인 단일 path를 `Path2D`로 캐시, 입자마다 `ctx.translate + rotate + scale + ctx.fill`.
- **입력 축**: time(개별 phase) + mouse(반경 인터랙션) + scroll(상승 vy)
- **기술**: 순수 Canvas 2D + RAF. 의존성 0.
- **라인 수 추정**: ~210줄 (입자 클래스 50, 풀 갱신 70, 마우스 충돌 30, reduced 20, 기타 40)
- **의존성**: 0
- **성능**: 220 입자 × translate/rotate/scale/fill = 880 commands/frame. 60fps 가능하지만 모바일에서 fillStyle 변경 비용 누적, 45~50fps.
- **폴백**: prefers-reduced-motion → 입자 정지, 마우스 hover 시만 가까운 입자 1개 페이드. 모바일 입자 80개 cap.
- **위험**: 입자가 Concept A의 잎맥 모티프를 직접 표현하지 못함(잎 단편만). "살아있음의 호흡"은 표현되지만 "잎맥 광합성"의 시드를 버림 → visual-art-director 정합도 낮음.

### 후보 3: WebGL 셰이더 식물 풍경 (Three.js 또는 ogl + custom fragment shader)

- **메커니즘**: 풀스크린 quad에 fragment shader. shader 안에서 도메인 워핑(domain warping) + worley noise로 잎맥 패턴을 절차적으로 그리고, time uniform으로 광합성 빛이 노이즈 isoline을 따라 흐름. 마우스 uniform vec2로 라디얼 글로우 가산. DPR cap 1.5(데스크톱) / 1.0(모바일).
- **입력 축**: time + mouse + scroll(uniform offset)
- **기술**: WebGL2 + GLSL. ogl(2KB CDN, MIT) 또는 Three.js(600KB CDN, MIT). 셰이더 ~80줄.
- **라인 수 추정**: HTML/JS ~120 + GLSL ~80 = ~200줄
- **의존성**: 1 (ogl ESM 권장 — 작고 가볍다)
- **성능**: 데스크톱 60fps 여유. 모바일 GPU(특히 사파리 iPhone 12 미만)에서 fragment 비용 폭발 가능 — DPR 1.0 + isoline 단순화로 ~45fps. WebGL 컨텍스트 로스 발생 시 정적 폴백 필요.
- **폴백**: prefers-reduced-motion → time uniform 동결, 마우스만 동작. WebGL 미지원 → Canvas 2D 후보 1로 자동 다운그레이드(코드 분기 필요, +60줄).
- **위험**: 단일 HTML 빌드는 가능하지만 ESM CDN import 1개 추가 + 셰이더 디버깅 비용 + iOS 사파리 컨텍스트 로스 + 라이선스 추적. "표현력"은 가장 강하지만 "단일 파일·0 의존성·재현성"의 가치를 깎음.

---

## 2. 선정

- **픽**: **후보 1 — 잎맥 광합성 그리드 (Canvas 2D)**
- **이유** (가중 평가: Concept A 정합도 0.4 + 단일 HTML 0.3 + 60fps 0.2 + 표현력 0.1):
  | 후보 | 정합 0.4 | 단일 0.3 | 60fps 0.2 | 표현력 0.1 | 합 |
  |------|---------|---------|-----------|------------|----|
  | 1 잎맥 그리드 | 5 (잎맥 직접) | 5 (의존성 0) | 5 (안정) | 4 | **4.8** |
  | 2 입자장 | 3 (잎 파편만) | 5 | 4 | 3 | 3.7 |
  | 3 WebGL 셰이더 | 4 (절차적 잎맥) | 3 (CDN 필요) | 3 (모바일 위험) | 5 | 3.6 |
  - **Concept A의 잎맥 path 광합성 시드와 1:1 매칭** — visual-art-director가 명시한 `stroke-dashoffset` 흐름을 그대로 캔버스 기반으로 구현.
  - 의존성 0으로 단일 HTML 빌드 + 오프라인 동작 + 라이선스 이슈 0.
  - Path2D 캐시 + dashOffset만 frame당 갱신 → CPU·GPU 모두 가벼움. 모바일에서도 검증 가능한 60fps.
  - 마우스 추적 라디얼 글로우(살빛 + 잎그린 블렌드) 시드를 자연스럽게 흡수.
  - 후보 2의 "호흡" 시드는 인터랙션 카탈로그 M-09(말풍선 호흡)에서 별도 흡수, 후보 3의 "절차적 풍경"은 V2 옵션으로 보류.

---

## 3. 인터랙션 모션 카탈로그 (12종)

content-director 인터랙션 의도 7카드(M-01~M-07)를 모두 포함하고, 추가 5종(M-08~M-12)을 발산.

| ID | 트리거 | 결과 | 기술 | 비용 | 우선순위 |
|----|-------|------|------|------|---------|
| M-01 | Hero 페이지 진입 | 식물 1인칭 카톡 말풍선이 화면 중앙 위쪽에 타자 치듯 한 글자씩 등장(1.2s), 0.8s 간격으로 두 번째 말풍선 도착. "방금 전" 타임스탬프 fade-in. 잎 모양 스크롤 화살표 ±3deg 흔들림(2s loop) | requestAnimationFrame 타이핑 + CSS keyframe sway | 낮음 | **P0** |
| M-02 | Problem 첫 스크롤 진입 | 배경 vignette α 0.3→0.55로 어둑해짐(640ms), 본문 한 문장씩 fade-up(120ms stagger). "70" 숫자 카운트업 0→70(900ms ease-out). 식물 말풍선은 본문 완료 후 +500ms 도착 | IntersectionObserver + requestAnimationFrame 카운트 + CSS transition | 낮음 | **P0** |
| M-03 | How it works 카드 호버/스크롤 도달 | Step 1: 흐릿한 사진(blur 8px)이 → blur 0 + 종 라벨 chip 슬라이드인. Step 2: 종/별명/빛 3개 토큰이 카드 한 장으로 모임(translate + opacity). Step 3: 카드에서 말풍선이 −12px translateY로 빠져나옴 | CSS transform/filter + IntersectionObserver | 중간 | **P0** |
| M-04 | Differentiator 영역 진입 | 4분면이 각 200ms 간격으로 그려짐(border stroke-dashoffset). 우리 외 3분면은 grayscale + blur 4px로 흐림. 우상 분면만 외곽선이 잎맥처럼 그려진 후(900ms) 선명. 빈 공간 카피 +400ms fade-in | SVG stroke-dashoffset + CSS filter | 중간 | **P1** |
| M-05 | Day in life 세로 스크롤 | 스크롤 진행률(0~1)에 매핑된 배경 그라디언트 보간(아침 #243029 → 정오 #2E3B30 → 노을 #3B2A22 → 밤 #0A0F12). 각 시점 식물 말풍선이 sticky로 시선 옆 등장. 마지막 "잘 자" 직후 화면 brightness 0.6→1로 250ms 깜빡 | scroll progress + CSS custom property + RAF lerp | 중간 | **P1** |
| M-06 | Risk·Trust 도달 | 한 줄씩 600ms 간격 fade-in(opacity + translateY 8px). "AI는 너의 친구가 아니에요"는 muted 색에서 시작 → "식물의 통역사예요"가 accent로 강조. 이 섹션은 모션 강도 50%(duration ×1.5, distance ×0.5) | IntersectionObserver + CSS variable으로 강도 조절 | 낮음 | **P0** |
| M-07 | CTA 영역 진입/호버/클릭 | 진입 시 "기다리고 있을게" 말풍선 도착(M-01과 동일 타이핑, 200ms). 버튼은 진입 직후부터 호흡(scale 0.98↔1.02, 3s loop). 호버 시 액체 메니스커스(border-radius 변형) + 글로우 강화. 클릭 시 버튼이 카톡 말풍선 형태로 −24px 떠오르며 전체 화면 fade-out(420ms) | CSS transition + keyframe + click handler | 중간 | **P0** |
| M-08 | 마우스 이동 (전역) | 잎그린 + 살빛 라디얼 글로우가 lerp 0.08로 마우스 추적. 메시지 카드 영역 진입 시 살빛 비율 30%→70%로 블렌드 변동 | Canvas 2D radial gradient + RAF lerp | 낮음 | **P0** |
| M-09 | 식물 메시지 카드 (전역) | 모든 식물 말풍선은 4s 주기로 미세 호흡(scale 0.995↔1.005, opacity 0.96↔1.0) | CSS keyframe (transform/opacity만) | 낮음 | **P1** |
| M-10 | 잎맥 ambient (배경) | 페이지 전체 잎맥 path가 60s 주기로 dashOffset 흐름(광합성). 마우스 220px 반경 셀은 흐름 속도 ×1.8 + alpha ×1.4 강화 | Canvas 2D Path2D + RAF | 낮음 | **P0** |
| M-11 | 섹션 진입 시 잎맥 reveal | IntersectionObserver로 섹션 등장 시 해당 영역 잎맥 셀의 dashOffset이 0→full로 그려지듯 1.2s ease-out 트랜지션 | Canvas 2D + IntersectionObserver | 중간 | **P1** |
| M-12 | 5초 idle 이스터에그 | 마우스/스크롤/키 입력 5s 없으면 식물이 사용자에게 자발 메시지 풍선 띄움(랜덤 5문장 중 1택). 1회 등장 후 12s 자동 페이드. 사용자 액션 즉시 사라짐 | setTimeout + 입력 감지 디바운스 | 낮음 | **P2 (이스터에그)** |

추가 5개(M-08~M-12) 발산 근거: M-08 글로벌 마우스 글로우는 visual-art-director 시드 직접 흡수. M-09는 "식물의 호흡" 전역 시그널. M-10/M-11은 잎맥 ambient의 두 모드(상시/리빌). M-12는 본 문서 §8 이스터에그(컨셉이 사람을 만나는 순간).

---

## 4. 모션 토큰 (CSS 변수)

```css
:root {
  /* Duration */
  --dur-fast: 180ms;        /* 즉각 피드백 (호버 색 변경, 미세 transform) */
  --dur-base: 320ms;        /* 표준 트랜지션 (카드 fade-up, 말풍선 도착) */
  --dur-slow: 640ms;        /* 무거운 reveal (섹션 진입, vignette) */
  --dur-idle: 8s;           /* idle ambient (잎 흔들림 sway) */
  --dur-breath: 4s;         /* 메시지 카드 호흡 */
  --dur-photosynthesis: 60s; /* 잎맥 광합성 흐름 */

  /* Easing */
  --ease-snap: cubic-bezier(0.2, 1, 0.4, 1);          /* 카톡 도착감 — 빠른 등장 + 부드러운 정착 */
  --ease-out-cubic: cubic-bezier(0.33, 1, 0.68, 1);   /* 표준 ease-out */
  --ease-spring: cubic-bezier(0.34, 1.56, 0.64, 1);   /* 액체 메니스커스, 호흡 오버슛 */
  --ease-leaf: cubic-bezier(0.4, 0.0, 0.2, 1);        /* 잎이 흔들리는 자연스러움 */
  --ease-in-out-quart: cubic-bezier(0.76, 0, 0.24, 1);

  /* Distance scale (translateY, etc.) */
  --motion-dist-xs: 4px;
  --motion-dist-sm: 8px;
  --motion-dist-md: 16px;
  --motion-dist-lg: 24px;

  /* Strength multipliers (Risk·Trust 섹션은 0.5 적용) */
  --motion-intensity: 1;
}

@media (prefers-reduced-motion: reduce) {
  :root {
    --dur-fast: 0ms;
    --dur-base: 0ms;
    --dur-slow: 0ms;
    --dur-idle: 0s;
    --dur-breath: 0s;
    --dur-photosynthesis: 0s;
    --motion-intensity: 0.2;
  }
  *, *::before, *::after {
    animation-duration: 0.001ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.001ms !important;
  }
}

[data-section="trust"] {
  --motion-intensity: 0.5; /* Risk·Trust 섹션은 모션 강도 50% */
}
```

---

## 5. 기술 스택 결정

- **핵심 라이브러리**: **0 dependencies (순수 Canvas 2D + IntersectionObserver + requestAnimationFrame + CSS)**
- **import URL**: 없음 (Concept A 폰트 import만 유지 — Google Fonts + Pretendard CDN, motion과 별개)
- **단일 파일 빌드 가능**: **yes**
- **라이선스 체크**: N/A (의존 라이브러리 없음). 폰트는 visual-art-director가 SIL OFL/OFL 검증 완료.
- **폴백 전략**:
  1. `prefers-reduced-motion: reduce` → 시간 기반 모션 모두 정지, 마우스/스크롤만 유지하되 거리·강도 0.2배.
  2. `IntersectionObserver` 미지원(레거시) → 즉시 `.is-visible` 클래스 부여(점진 향상).
  3. Canvas 컨텍스트 생성 실패 → background 정적 SVG vein으로 폴백(`<svg>` 인라인 1장).
  4. Low-end 감지(`navigator.hardwareConcurrency <= 4` || 모바일) → vein 셀 격자 절반, DPR 1.0, 파티클·blur 비활성.
  5. 모바일 (`max-width: 768px`) → DPR cap 1.0, vein 셀 4×3 = 12, frame skip 가능 시 30fps targeting.

---

## 6. 구현 우선순위 (frontend-builder 전달)

- **P0 (필수, MVP에서 반드시 작동)**:
  - 배경: M-10 잎맥 ambient + M-08 마우스 글로우
  - 인터랙션 4종: M-01 Hero 타이핑 / M-02 Problem 카운트업 / M-03 How it works 카드 / M-06 Trust 한 줄씩 / M-07 CTA 호흡+클릭 (5종이지만 6은 Trust로 가벼움)
- **P1 (권장, 시간 여유 시)**:
  - M-04 Differentiator 4분면 reveal
  - M-05 Day in life 그라디언트 보간
  - M-09 메시지 카드 호흡
  - M-11 섹션 진입 시 잎맥 reveal
- **P2 (보너스)**:
  - 추가 디테일 polish (parallax 0.2, 살빛 블렌드 비율 영역별 미세 조정, 노이즈 텍스처 알파 변동, 잎 화살표 sway 입력 영향)
  - **이스터에그 1종**: M-12 5초 idle 시 식물 자발 메시지

---

## 7. 성능 가드레일

- **FCP 목표**: < 1.5s (캔버스 init 비동기, 폰트 swap)
- **LCP 목표**: < 2.5s (Hero H1 = LCP, 폰트 preload + 캔버스는 LCP 이후 시작)
- **CLS 목표**: < 0.1 (모든 placeholder 고정 height, 폰트 metric override)
- **모션 fps 목표**: 60fps (모바일 ≥ 45fps)
- **모바일 캡**: vein 셀 12개, DPR 1.0, 파티클 N/A(이번 픽엔 파티클 없음), 시간 ambient 단일 RAF만
- **합성 규칙**: transform/opacity/filter만 사용. width/height/top/left 애니메이션 금지. canvas는 페이지 위에 `position: fixed; inset: 0; z-index: 0; pointer-events: none;`
- **가드 코드 스니펫**:
```js
const reduce = matchMedia('(prefers-reduced-motion: reduce)').matches;
const isMobile = matchMedia('(max-width: 768px)').matches;
const lowCPU = (navigator.hardwareConcurrency || 4) <= 4;
const dpr = Math.min(window.devicePixelRatio || 1, isMobile ? 1.0 : 1.5);
const veinCells = isMobile || lowCPU ? { cols: 4, rows: 3 } : { cols: 6, rows: 4 };
const ambient = !reduce; // 시간 기반 ambient 활성 여부
```

---

## 8. 이스터에그 (1개)

- **컨셉**: **"5초 침묵하면 식물이 먼저 말을 걸어요"** — 사용자가 5초간 아무 입력도 안 하면, 화면 한쪽에 식물 1인칭 자발 메시지가 도착한다. 컨셉 핵심("비동기 동거 / 응답하지 않아도 괜찮은 식물 친구")을 인터랙션으로 직접 체험. 이 페이지가 곧 서비스의 첫 메시지 경험이 됨.
- **트리거**: `mousemove`, `scroll`, `keydown`, `touchstart` 어떤 입력도 없이 5,000ms 경과
- **결과**: 우측 하단에서 살빛 글로우 말풍선이 24px translateY + opacity 0→1로 도착(Hero M-01과 동일 타이핑 모션). 풀 5문장 중 랜덤 1택:
  1.   "있잖아"
  2.   "잘 보고 있어\n천천히 둘러봐도 돼"
  3.   "괜찮아\n지금 그 자리 좋네"
  4.   "햇빛 들어왔어\n알려주고 싶어서"
  5.   "답장 안 해도 돼\n그냥 같이 있는 거니까"

  12초 후 자동 페이드아웃(opacity 1→0, 800ms). 사용자 입력이 들어오면 즉시 사라짐. 같은 세션에서 최대 2회까지만 발화(과도 의존 유도 차단 — content-director Risk·Trust 정책 준수).

---

## 9. frontend-builder 전달 코드 스니펫

> 아래 50줄 가량의 의사 코드 + 실제 코드 혼합. 그대로 단일 HTML의 `<script>` 안에 들어갈 수 있다.

```html
<canvas id="vein" aria-hidden="true"
        style="position:fixed;inset:0;z-index:0;pointer-events:none"></canvas>
```

```js
/* === 0. 가드 === */
const reduce = matchMedia('(prefers-reduced-motion: reduce)').matches;
const isMobile = matchMedia('(max-width: 768px)').matches;
const lowCPU = (navigator.hardwareConcurrency || 4) <= 4;
const dpr = Math.min(devicePixelRatio || 1, isMobile ? 1.0 : 1.5);
const grid = isMobile || lowCPU ? { cols: 4, rows: 3 } : { cols: 6, rows: 4 };

/* === 1. Canvas init === */
const cv = document.getElementById('vein');
const ctx = cv.getContext('2d', { alpha: true });
let W, H;
function resize() {
  W = cv.width = innerWidth * dpr;
  H = cv.height = innerHeight * dpr;
  cv.style.width = innerWidth + 'px';
  cv.style.height = innerHeight + 'px';
  buildVeins();
}
addEventListener('resize', resize, { passive: true });

/* === 2. 잎맥 path 생성 (Path2D 캐시) === */
let veinCells = []; // [{ path, cx, cy, w, h, phase }]
function buildVeins() {
  veinCells = [];
  const cw = W / grid.cols, ch = H / grid.rows;
  for (let r = 0; r < grid.rows; r++) {
    for (let c = 0; c < grid.cols; c++) {
      const p = new Path2D();
      const cx = c * cw + cw / 2, cy = r * ch + ch / 2;
      // main vein (수평으로 살짝 굽이)
      p.moveTo(c * cw, cy);
      p.bezierCurveTo(cx - cw * 0.2, cy - 8 * dpr,
                      cx + cw * 0.2, cy + 8 * dpr,
                      (c + 1) * cw, cy);
      // 6개 secondary vein 분기
      for (let i = 1; i <= 3; i++) {
        const t = i / 4;
        const x0 = c * cw + cw * t;
        p.moveTo(x0, cy);
        p.quadraticCurveTo(x0 + cw * 0.05, cy - ch * 0.3,
                           x0 + cw * 0.15, cy - ch * 0.45);
        p.moveTo(x0, cy);
        p.quadraticCurveTo(x0 + cw * 0.05, cy + ch * 0.3,
                           x0 + cw * 0.15, cy + ch * 0.45);
      }
      veinCells.push({ path: p, cx, cy, phase: Math.random() * 1000 });
    }
  }
}

/* === 3. Pointer (lerp 0.08 추적) === */
const mouse = { x: W / 2, y: H / 2, tx: W / 2, ty: H / 2, warm: 0 };
addEventListener('pointermove', e => {
  mouse.tx = e.clientX * dpr;
  mouse.ty = e.clientY * dpr;
  resetIdle();
}, { passive: true });

/* === 4. RAF 루프 === */
let t0 = performance.now();
function frame(now) {
  const t = (now - t0) / 1000;
  ctx.clearRect(0, 0, W, H);
  // 4-1. 마우스 lerp
  mouse.x += (mouse.tx - mouse.x) * 0.08;
  mouse.y += (mouse.ty - mouse.y) * 0.08;
  // 4-2. 잎맥 그리기
  ctx.lineCap = 'round';
  for (const cell of veinCells) {
    const dx = cell.cx - mouse.x, dy = cell.cy - mouse.y;
    const dist = Math.hypot(dx, dy);
    const influence = Math.max(0, 1 - dist / (220 * dpr));
    const speed = reduce ? 0 : (1 + influence * 1.8);
    const alpha = 0.18 + influence * 0.32;
    ctx.strokeStyle = `rgba(127, 227, 161, ${alpha})`;
    ctx.lineWidth = (0.8 + influence * 0.6) * dpr;
    ctx.setLineDash([6 * dpr, 14 * dpr]);
    ctx.lineDashOffset = -((t * 18 * speed) + cell.phase) % 1000;
    ctx.stroke(cell.path);
  }
  // 4-3. 라디얼 글로우 (lighter 합성)
  ctx.globalCompositeOperation = 'lighter';
  const grd = ctx.createRadialGradient(mouse.x, mouse.y, 0,
                                       mouse.x, mouse.y, 280 * dpr);
  // 살빛(warm) 영역(=메시지 카드 위)에서는 mouse.warm 가중
  grd.addColorStop(0, `rgba(${127 + mouse.warm * 128},
                              ${227 - mouse.warm * 46},
                              ${161 - mouse.warm * 23}, 0.18)`);
  grd.addColorStop(1, 'rgba(127, 227, 161, 0)');
  ctx.fillStyle = grd;
  ctx.fillRect(0, 0, W, H);
  ctx.globalCompositeOperation = 'source-over';
  ctx.setLineDash([]);
  requestAnimationFrame(frame);
}
resize();
requestAnimationFrame(frame);

/* === 5. IntersectionObserver — 섹션 reveal + 살빛 블렌드 === */
const io = new IntersectionObserver(entries => {
  for (const e of entries) {
    if (e.isIntersecting) {
      e.target.classList.add('is-visible');
      // 메시지 카드 영역 진입 시 글로우를 살빛으로
      mouse.warm = e.target.dataset.warm === 'true' ? 1 : 0;
    }
  }
}, { threshold: 0.18 });
document.querySelectorAll('[data-reveal]').forEach(el => io.observe(el));

/* === 6. 이스터에그 — 5초 idle 식물 자발 메시지 (M-12) === */
let idleTimer, idleCount = 0;
const idleLines = [
  '있잖아',
  '잘 보고 있어\n천천히 둘러봐도 돼',
  '괜찮아\n지금 그 자리 좋네',
  '햇빛 들어왔어\n알려주고 싶어서',
  '답장 안 해도 돼\n그냥 같이 있는 거니까'
];
function resetIdle() {
  clearTimeout(idleTimer);
  if (reduce || idleCount >= 2) return;
  idleTimer = setTimeout(() => {
    idleCount++;
    const line = idleLines[Math.floor(Math.random() * idleLines.length)];
    showIdleBubble(line); // 별도 DOM 노드 typing + 12s 후 fade
  }, 5000);
}
['scroll', 'keydown', 'touchstart'].forEach(ev =>
  addEventListener(ev, resetIdle, { passive: true }));
resetIdle();
```

> 위 코드의 `showIdleBubble`은 frontend-builder가 카톡 말풍선 DOM 컴포넌트를 만들어 연결한다(M-01의 타이핑 함수를 재사용 가능).

---

## 변경 이력

| 날짜 | 버전 | 변경 |
|------|------|------|
| 2026-05-01 | v1.0 | 초기 발산 3개(잎맥 그리드 / 입자장 / WebGL) + 수렴 1개(잎맥 그리드) + 인터랙션 12종 + 이스터에그 1개(5초 침묵) |

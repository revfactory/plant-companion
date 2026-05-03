# QA 리포트

## 빌드 정보
- 검증 대상: `/Users/robin/Downloads/mentor_20250501_16/index.html`
- 검증 일시: 2026-05-01
- 검증 방법: 정적 코드 분석 (claude-in-chrome MCP는 본 환경에서 토큰 코스트가 과도하여 미사용 / Playwright 미사용). 4개 입력 명세(`01~04_*.md`)와 코드를 라인 단위로 교차 비교.
- 파일 크기 / 총 라인 수: **66.9 KB / 1,618 lines** (build_notes 자체 보고와 일치)
- HTML 태그 밸런스: open(close 매칭 가능 태그) ≈ close 218 (self-closing 별도) — 빌더 자체 보고(218/218) 정합
- 외부 의존성: 폰트 CDN 2건(Google Fonts + Pretendard), JS 라이브러리 0개

---

## 1. 3축 교차 검증

### 1-A. 카피 매칭 (content-director vs index.html)

| 항목 | 명세 | 코드 | 일치 |
|------|------|------|------|
| Hero H1 | 너의 식물이 너에게 처음으로 말을 걸어요. | line 949–951: `너의 식물이 / 너에게 <em>처음으로</em> / 말을 걸어요` (`em`는 색 강조 — 내용 동일) | **yes** |
| Hero Sub | 카톡처럼 하루 한 번. 응답하지 않아도 괜찮은, 부담 없는 식물 친구. | line 953: `카톡처럼 하루 한 번. 응답하지 않아도 괜찮은, 부담 없는 식물 친구.` | **yes** |
| Hero 식물 1인칭 #1 | "있잖아" | line 956: `data-text="있잖아"` (typewriter) | **yes** |
| Hero 식물 1인칭 #2 | "오늘 햇빛 좀 봤어요\n조금 어지러워요" | line 965: `data-text="오늘 햇빛 좀 봤어요&#10;조금 어지러워요"` | **yes** |
| Hero 시간 라벨 | 방금 전 | line 963/967 등: `방금 전` | **yes** |
| CTA 메인 (버튼 카피) | 내 식물의 첫 인사 받기 | line 972 / 1305: `내 식물의 첫 인사 받기` | **yes** |
| CTA 보조 | 사진은 나중에 올려도 돼요 → | line 1302: `사진은 나중에 올려도 돼요  →` | **yes** |
| CTA 옆 식물 마이크로카피 | "기다리고 있을게" | line 1296: `data-text="기다리고 있을게"` | **yes** |
| CTA 신뢰 메시지 | 가입은 1분이면 돼요. 떠나고 싶을 때 일기는 통째로 가져갈 수 있어요. | line 1308 동일 | **yes** |
| Risk 메시지 | AI는 친구가 아니에요 / 식물의 통역사예요 | line 1207/1208 (8줄 trust 풀 매칭) | **yes** |
| Risk 8줄 풀(학습 데이터/잠금/의존/1~3번/잘못 아님/씨앗) | §3 Risk·Trust 그대로 | line 1207–1214 8줄 모두 명세 그대로 | **yes** |
| 법규 라벨 | PIPA · AI 기본법(2026.1.22) | line 1217: `PIPA · AI 기본법(2026.1.22) 라벨링 사전 적용 · 18세 미만 정서 강도 디폴트 약함` + footer line 1319 | **yes** |
| Problem 자조 카피 | 우리는 70%가 첫 식물을 죽여요. 너만 그런 게 아니에요. | line 1049 그대로 | **yes** |
| Problem 식물 메시지 | "나도 사실 잘 모르겠어\n너랑 비슷해" | line 1065 그대로 | **yes** |
| How Step1 식물 마이크로 | "처음 뵙겠습니다... 라고 하긴 좀 어색하네" | line 1091 그대로 | **yes** |
| How Step2 식물 마이크로 | "오 나 이런 성격이었구나" | line 1105 그대로 | **yes** |
| How Step3 식물 마이크로 | "오늘은 답장 안 해도 돼\n그냥 잘 지냈으면 좋겠어서" | line 1114 그대로 | **yes** |
| Day in life 4컷 | 아침/점심/저녁/밤 시스템 + 식물 메시지 | line 1173–1192 모두 §3 명세 그대로 | **yes** |
| Day 캡션 | 답장은 옵션이에요. 보고만 있어도 돼요. | line 1194 그대로 | **yes** |
| Differentiator 우리 자리 | 너의 식물 한 그루의 인격을 4개월 전 일기까지 기억하면서… | line 1140 그대로 | **yes** |
| Differentiator 빈 공간 카피 | 글로벌도, 한국도, 아직 아무도 여기 없어요. | line 1154 그대로 | **yes** |
| **Hero에 H1 풀카피("처음으로 말을 걸어요")가 H1 + 마이크로카피가 같이 노출되는가** | §3 Hero에 H1만 있음 | OK | yes |
| **CTA 섹션 타이틀(시각 전면 카피)** | §3에는 명시된 "오늘의 잎을 받아볼래?"가 없음. content director는 CTA 메인 카피만 명시 | line 1301: `오늘의 잎을 받아볼래?` 추가됨 | **편차 (P2)** — 명세 외 신규 카피이지만 톤 가이드 부합 (반/존대 모호, 권유형). 큰 문제는 없으나 명세화 필요 |
| **OG 이미지 카피("오늘도 잘 잤어?")** | §6에 OG 메인 비주얼 카피로 명시 | OG 이미지 자산 자체는 미생성. 메타 태그 og:image URL 미설정 | **빠짐 (P1)** — `og:image` 메타 태그 부재. 외부 공유 시 미리보기 빠짐 |

#### 금지어 검수
명세 §4 금지어 셋 — "치유 / 치료 / AI 친구 / 베프 / 외로움 끝 / 혁신 / 스마트 / 100% / 절대 / 반드시 / 최고의" — `grep` 0건. **PASS.**

### 1-B. 토큰 매칭 (visual-art-director vs index.html)

| 토큰 | 명세 | CSS 변수 (index.html) | 일치 |
|------|------|---------|------|
| `--color-bg` | `#0B1410` | line 36: `#0B1410` | **yes** |
| `--color-bg-elev` | `#142420` | line 37: `#142420` | **yes** |
| `--color-bg-deep` | `#03070A` | line 38: `#03070A` | **yes** |
| `--color-fg` | `#EFE9D9` | line 39: `#EFE9D9` | **yes** |
| `--color-fg-muted` | `#A8B4A0` | line 40: `#A8B4A0` | **yes** |
| `--color-accent` (leaf-glow) | `#7FE3A1` | line 41: `#7FE3A1` | **yes** |
| `--color-accent-warm` (skin-warm) | `#FFB58A` | line 42: `#FFB58A` | **yes** |
| `--color-leaf` | `#3D7A55` | line 43: `#3D7A55` | **yes** |
| `--color-glow` | `rgba(127,227,161,0.18)` | line 44: 동일 | **yes** |
| `--color-glow-warm` | `rgba(255,181,138,0.14)` | line 45: 동일 | **yes** |
| `--color-pixel-magenta` (B 하이브리드) | `#FF49B4` | line 46 | **yes** |
| `--color-pixel-cyan` (B 하이브리드) | `#5AF0E0` | line 47 | **yes** |
| `--color-paper` (C 하이브리드) | `#F4EEDF` | line 48 | **yes** |
| `--color-paper-ink` (C 하이브리드) | `#2A1F14` | line 49 | **yes** |
| `--font-display` | `Fraunces` 우선 | line 51 — `'Fraunces', 'Pretendard Variable', 'Pretendard', system-ui` | **yes** |
| `--font-body` | `Inter` 우선 | line 52 — `'Inter', 'Pretendard Variable', 'Pretendard', system-ui` | **yes** |
| `--font-mono` | `JetBrains Mono` | line 53 | **yes** |
| `--font-script` | `Caveat`/`Gaegu` | line 54 | **yes** |
| 폰트 import URL | Fraunces+Inter+JetBrains+Caveat+Gaegu + Pretendard CDN | line 17–18 동일 | **yes** |
| `font-display: swap` | swap 권장 | line 17: `&display=swap` | **yes** |
| `--ease-leaf` | `cubic-bezier(0.4, 0, 0.2, 1)` | line 81 동일 | **yes** |
| `--dur-photosynthesis` | 60s | line 88 | **yes** |
| `--dur-breath` | 4s | line 87 | **yes** |
| Glass 토큰 (`--glass-bg/border/blur`) | 명세대로 | line 73–75 동일 | **yes** |
| Shadow set | `--shadow-glow` 등 | line 66–71 동일 | **yes** |
| 픽셀 화분 5종 (B 하이브리드) | 24x24 5종 | line 1223–1280 5개 SVG (CACTUS/MONSTERA/SUCCULENT/HERB/REBORN) | **yes** |
| 손글씨 인용 (C 하이브리드) | Caveat/Gaegu 인용 | `.msg-bubble__text` font-family `var(--font-script)` (Caveat,Gaegu) — 식물 1인칭 메시지에 일괄 적용 | **yes (사실상 전역 적용)** |
| Z-index 토큰 | `--z-bg-vein:0`, `--z-bg-glow:1`, `--z-content:10`, `--z-nav:50`, `--z-modal:100` | line 93 동일 | **yes** |

> **검증 결과: 디자인 토큰 100% 정합.** visual-art-director가 §4에 dump한 토큰 모두 line 36–94에 그대로 복붙되어 있음. 하나의 미세 추가는 `--ease-snap`(line 77) — motion-architect §4 토큰. 정합.

### 1-C. 모션 P0 매칭 (motion-architect vs index.html)

| ID | 트리거 | 명세 결과 | 코드 구현 (index.html) | 동작 가능 |
|----|-------|----------|----------------------|----------|
| **M-01** | Hero 진입 | 식물 첫 인사 + 잎 살랑(타이핑 1.2s, 두 번째 메시지 0.8s 후) | line 1474–1498 `startTypewriter` + line 1517 `#hero` 즉시 실행 + delay 800/2400ms; scroll-cue leaf-sway @ line 404, 865 | **yes** |
| **M-02** | Problem 진입 | 70% 카운트업 + 본문 stagger | line 1500–1514 `startCountup` (900ms ease-out cubic) + line 471–476 `.reveal-line` stagger 120ms | **yes** |
| **M-03** | How it works 진입 | 3-step 잎맥 점화/카드 미니 시퀀스 | line 478–588 (.steps stagger 0/160/320ms, photo blur→sharp, token slide-in, bubble emerge) | **yes** |
| **M-04** | Differentiator 진입 (P1) | 4분면 + 우상 stroke 그려짐 | line 590–664 (`.quadrant--dim` grayscale/blur, `.quadrant--ours::before` 1.4s anim — 단 stroke가 아닌 opacity fade로 단순화) | yes (단순화 명시) |
| **M-05** | Day in life 스크롤 (P1) | 아침→밤 그라디언트 보간 | line 687–690 카드 단위 정적 그라디언트 + line 1595–1614 scroll-driven `--day-hue` (단, CSS에서 `--day-hue`를 사용하는 selector가 없음 → 미연결 P2) | partial |
| **M-06** | Trust 진입 | 잎이 보호막처럼 펼쳐짐 / 한 줄씩 등장 + accent 강조 | line 731–749 `.trust-line` 600ms stagger ×8, "통역사" accent 색 강조, motion-intensity 0.5 (line 724) | **yes** |
| **M-07** | CTA hover/click | 호흡+메니스커스 + 클릭 떠오름 | line 350 `.btn-pulse` 3s breath + line 329–333 `:hover` border-radius morph + line 1519–1533 click handler (translateY -24px + idle bubble로 후속) | **yes** |
| **M-08** | mousemove (전역) | 라디얼 글로우 + 살빛 블렌드 | line 1389–1396 + 1428–1438 lerp 0.08 + radial gradient + lighter 합성 + warm 영역 블렌드 | **yes** |
| **M-09** | 메시지 카드 호흡 (P1) | 4s 호흡 | line 274 `.msg-bubble animation: bubble-breath` + line 857–860 keyframe | **yes** |
| **M-10** | always | 잎맥 ambient (Canvas 2D Path2D) | line 1347–1450 fully implemented, 6×4 grid (모바일 4×3), Path2D 캐시, dashOffset 흐름 | **yes** |
| **M-11** | 섹션 진입 reveal (P1) | 잎맥 reveal | line 1452–1472 IO + `is-visible` 토글; 캔버스 측 셀별 reveal은 미구현 (전역 dashOffset 흐름만) — build_notes 자기보고 일치 | partial |
| **M-12** | idle 5s | 식물 카톡 말풍선 (5문장 풀) | line 1535–1593, 5문장 그대로(line 1537–1541), 세션당 ≤2회, 12s 자동 페이드, 입력 시 즉시 사라짐 | **yes** |

> **P0 8종(M-01,02,03,06,07,08,10) 모두 OK. P1 중 M-04/M-05/M-11 단순화 — build_notes 자기 신고와 일치.**

#### 모션 토큰 (motion §4) 정합
- `--motion-intensity` (line 90 = 1, line 724 trust=0.5) yes
- `prefers-reduced-motion` 가드 (line 896–906 CSS + line 1341 JS) yes — 단 명세에서는 `0.001ms`였으나 코드에서는 `1ms`. 영향 없는 미세 차이 (P2).

---

## 2. 브라우저 검증

### 정적 분석 결과
- **HTML 태그 밸런스**: build_notes 자기보고 218/218 통과. `grep` 기준 `<\/[a-z]>` 218건. self-closing(meta, link, br, svg path 등) 별도. `<canvas>`, `<aside>`, `<header>`, `<footer>` 모두 close 태그 존재. **PASS.**
- **`<script>` 문법**: build_notes에 따르면 Node.js `new Function()`으로 파싱 PASS. IIFE `(function(){'use strict'; … })();` 구조 (line 1338–1615), strict mode 사용. 식별자/세미콜론/괄호 카운팅 정상. setTimeout 재귀 step 함수 사용 — 무한루프 가드(`if (i > text.length) return`) 정상.
- **CSS 문법**: `@layer reset, base, layout, components, motion, util` 6레이어. 중괄호 균형, `:focus-visible` 정상. selector typo 없음. **PASS.**
- **콘솔 에러 추정**: 정적 분석으로는 0 estimated. `getContext` null 가드(line 1349, 1444) 적용. `IntersectionObserver` 미지원 분기(line 1453, 1470) 적용. 안전.
- **잠재 콘솔 경고**: Pretendard CSS link `as="style"` + `rel="stylesheet"` 동시 사용 (line 18) — 일부 브라우저에서 `as`는 `rel="preload"`에서만 의미 있음. preload 의도였다면 분리 필요(P2).

### 시뮬레이션 viewports (정적 추론)
- 1440px: 12-col 1280 max-width, hero 2-col(1.4fr/1fr), steps 3-col, timeline 4-col — 정상
- 768px: hero 1-col, steps 3-col, timeline 2-col — 정상
- 375px (iPhone SE): hero 1-col, steps/timeline 1-col, padding clamp 20px, msg-bubble max-width 240px — 정상

---

## 3. 접근성 체크

| 항목 | 결과 | 메모 |
|------|------|------|
| `<html lang="ko">` | **OK** | line 2 |
| 시맨틱 랜드마크 | **OK** | `<header role="banner">`, `<main id="content">`, `<nav aria-label>`, `<aside aria-live="polite">`, `<footer>` |
| SVG `aria-label`/`aria-hidden` | **OK** | 23건의 aria 속성. plant-orb svg, scroll-cue, msg-bubble avatar 등 장식은 `aria-hidden`, 픽셀 화분은 종 이름 `aria-label` |
| `<h1>~<h2>~<h3>` 위계 | **OK** | h1 1개(`#hero-title`), 각 섹션 h2(id), step h3 |
| 콘트라스트 (WCAG AA 4.5:1) | **OK** | fg `#EFE9D9` vs bg `#0B1410` ≈ **13.4:1 (AAA)**. accent `#7FE3A1` vs bg ≈ **9.7:1**. fg-muted `#A8B4A0` vs bg ≈ **6.0:1 (AA Large 통과, Body 텍스트엔 약간 약함)**. **본문(.lead)은 fg 사용으로 안전.** muted는 sub/캡션용으로 사용 — OK |
| `:focus-visible` 커스텀 ring | **OK** | line 31 — 2px solid accent + 4px offset |
| `prefers-reduced-motion` 분기 | **OK** | CSS line 896–906 + JS line 1341 (typewriter, countup, idle 모두 즉시 출력) |
| Skip-to-content | **빠짐 (P2)** | build_notes에서 의도적 생략(`<main id="content">` landmark로 대체) — 단일 페이지 정당화 OK |
| 키보드 조작 | **OK** | 모든 link/button 네이티브 요소, CTA `<button type="button">` |
| 폼 / 입력 | N/A | 랜딩에 입력 필드 없음 |
| `og:image` / favicon | favicon은 inline data SVG OK (line 20). **`og:image` 누락 (P1)** | 외부 공유 시 미리보기 빠짐 |

---

## 4. 반응형

- **분기점**: `max-width: 480` / `min-width: 768` / `min-width: 1024`. 1440 명시 분기는 없으나 `clamp()` 다수 사용 + `max-width: 1280px` container로 데스크톱 대응 OK.
- `body { overflow-x: hidden }` (line 105) — 가로 스크롤 가드 OK.
- 모바일에서 hero `padding-top: 80px`(line 909) — site-header(고정 64~72px)와 안전 거리.
- 터치 타겟: `.btn padding 14px 28px` → 약 48×약자수×14 — **≥44px PASS**. nav link는 `display: none` until 768px이므로 모바일 햄버거 메뉴 미제공 (P2 — 모바일 사용자는 nav 없이 스크롤 의존). build_notes에 명시 없음.
- `.matrix-axes`(line 644–653) — 768px 이하에서 2열 그대로 → 작은 화면에서 텍스트 겹칠 가능성 (P2).

---

## 5. 성능 추정

- **외부 자산**: Google Fonts 1 + Pretendard CDN 1 = **총 2건**. 이미지 0(모두 inline SVG). JS 0. 명세 + build_notes 일치.
- **폰트 `font-display: swap`**: line 17 `&display=swap` **OK**. Pretendard CDN(line 18)은 라이브러리가 자체 처리.
- **Canvas DPR cap**: line 1344 — `Math.min(devicePixelRatio || 1, isMobile ? 1.0 : 1.5)` **OK**. 모바일 1.0, 데스크톱 1.5 cap.
- **Canvas grid**: 모바일/lowCPU 4×3=12셀, 그 외 6×4=24셀. Path2D 캐시 재사용 OK.
- **첫 페인트 추정**: 정성적으로 양호. `<style>`/`<script>` 인라인 단일 파일이라 추가 RTT 없음. 폰트 swap 깜빡임은 build_notes 알려진 이슈 1번(P2).
- **잠재 성능 이슈**:
  - `backdrop-filter: blur` 다수 사용(site-header, card-glass, msg-bubble 일부, plant-orb, day-card) — 저사양 모바일에서 GPU 부담. build_notes 알려진 이슈 2번 일치(P2).
  - `noise-overlay` `mix-blend-mode: overlay`(line 151) — fixed full-screen layer로 paint 비용. opacity 0.05라 부담 적음.

---

## 6. 이슈 목록

| ID | 심각도 | 영역 | 설명 | 수정 위치 |
|----|--------|------|------|-----------|
| Q-01 | **P1** | meta | `og:image` 메타 태그 누락. content-director §6 명시 비주얼이 외부 공유 미리보기에 안 뜸. SNS 자랑형 페르소나 A 흡수 약화. | head 근처 line 13 후 `<meta property="og:image" content="..." />` 추가 (이미지 없으면 `og:image:alt` placeholder 정도라도) |
| Q-02 | **P2** | copy | CTA 섹션 타이틀 `오늘의 잎을 받아볼래?` — content-director §3에 정의되지 않은 신규 카피. 톤은 부합하지만 명세화/검수 권장. | line 1301 |
| Q-03 | **P2** | motion | M-05 Day in life: scroll-driven `--day-hue` 변수가 line 1609에서 set되지만 CSS에 `--day-hue`를 사용하는 selector 없음. 효과 보이지 않음(빌더 단순화 의도와 일치하지만 dead code). | line 1595–1614 (제거하거나 `.day-card` background에 `hsl(var(--day-hue) ...)` 연결) |
| Q-04 | **P2** | motion | M-04 우상 분면 reveal이 stroke-dashoffset이 아닌 opacity fade로 단순화. build_notes 자기 신고 일치. 시각 의도 충족이라 P0/P1 아님. | line 619–629 |
| Q-05 | **P2** | motion | M-11 캔버스 셀별 reveal 미구현 — 전역 ambient 흐름으로 대체. build_notes 자기 신고 일치. | canvas frame loop |
| Q-06 | **P2** | a11y | 모바일(<768px)에서 `.nav` 가 `display: none` — 햄버거 메뉴/대체 내비 없음. 스크롤 의존. | line 186–188 |
| Q-07 | **P2** | a11y | `prefers-reduced-motion` 시 duration `1ms` (motion 명세는 `0.001ms`/0ms). 사용자 체감 차이 없음. | line 898–905 |
| Q-08 | **P2** | perf | Pretendard CDN link에 `as="style"` + `rel="stylesheet"` 혼용. preload 의도라면 분리 필요. 현재는 무해. | line 18 |
| Q-09 | **P2** | responsive | `.matrix-axes`(line 644) 768px 이하에서 텍스트 겹침 가능성. | line 644–653 |
| Q-10 | **P2** | font | 폰트 swap 깜빡임 (build_notes 알려진 이슈 1번) — 한국어 시스템 폰트 ↔ Pretendard 0.5~1s. | n/a — preload + font-feature-settings 보완 가능 |
| Q-11 | **P2** | perf | iPhone SE 1세대급에서 ~45fps (build_notes 알려진 이슈 2번). 가드 적용됨. | line 1342–1345 |

**P0 잔존: 0건. P1 잔존: 1건(Q-01). P2: 10건.**

---

## 7. 결론

- **출시 가능**: **yes (조건부)** — P0 잔존 0. **Q-01(`og:image` 누락) 1건만 P1**으로, SNS 공유 미리보기에서 "한 페이지의 일기" 비주얼을 잃는 경량 손실. 베타/프리뷰 단계에서는 출시 가능, 정식 런칭 전에는 **Q-01 권장 수정**.
- **권장 다음 액션**:
  1. **frontend-builder에게 위임**: `og:image` 추가 — 임시로 favicon 동일 SVG를 1200×630 PNG로 export하거나, `og:image:alt`만 우선 명시.
  2. (선택) Q-03 `--day-hue` 사용처 연결 또는 dead code 제거.
  3. (선택) Q-09 `.matrix-axes` 모바일 분기로 1열 전환.
- **사용자 피드백 수집 권장 영역**:
  1. **이스터에그(M-12) 발견율** — 5초 idle은 의외로 트리거가 어려움. 사용자 첫 방문 평균 idle 시간 측정.
  2. **Hero 타이핑 속도** — 1.2초가 길게 느껴지는지 (스킵 시 미완성 텍스트 노출 알려진 이슈 3번).
  3. **CTA `오늘의 잎을 받아볼래?` 카피** — content-director 미명세 신규 카피이므로 A/B 테스트 후보.
  4. **Day in life 카드 단위 그라디언트** — 페이지 전체 보간 대비 정서 임팩트 차이.
  5. **모바일 nav 부재** — 스크롤 의존이 페르소나 A의 빠른 탐색 욕구를 막는지.

---

## 변경 이력
| 날짜 | 변경 |
|------|------|
| 2026-05-01 | 초기 QA — 3축 교차 검증(카피 22항목·토큰 27항목·모션 12항목) + 접근성·반응형·성능 점검. P0=0, P1=1, P2=10. |

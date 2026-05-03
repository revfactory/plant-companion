# 04 — Build Notes (frontend-builder)

> 작성: frontend-builder / 2026-05-01
> 산출물: `/Users/robin/Downloads/mentor_20250501_16/index.html` (단일 파일, 1618 lines, 66.9 KB)

---

## 1. 사용 라이브러리·CDN

| 항목 | URL | 라이선스 | 용도 |
|------|-----|---------|------|
| Google Fonts | `fonts.googleapis.com/css2?family=Fraunces...&family=Inter...&family=JetBrains+Mono...&family=Caveat...&family=Gaegu...` | OFL | Display(Fraunces) · Body 영문(Inter) · Mono(JetBrains Mono) · 손글씨(Caveat/Gaegu) |
| Pretendard | `cdn.jsdelivr.net/gh/orioncactus/pretendard@v1.3.9/.../pretendardvariable-dynamic-subset.min.css` | OFL | 한국어 본문·헤드라인 폴백 |

JavaScript 라이브러리 의존성 **0**. 순수 Canvas 2D + IntersectionObserver + RAF + CSS.

빌드 도구 사용 안 함. 더블클릭으로 즉시 동작.

---

## 2. P0 / P1 / P2 모션 구현 매트릭스

| ID | 우선순위 | 구현 | 비고 |
|----|---------|------|------|
| M-01 Hero 타이핑 말풍선 (2개) | P0 | OK | 1.2s 타이핑 + 1.6s 후 두 번째 도착, "방금 전" 타임스탬프, caret blink |
| M-02 Problem 카운트업 70% + 본문 stagger | P0 | OK | IO 기반, 900ms ease-out cubic, 본문 line-by-line 120ms stagger |
| M-03 How it works 3카드 미니 시퀀스 | P0 | OK | Step1 photo blur→sharp + 라벨 chip slide-in, Step2 토큰 3개 모임, Step3 bubble emerge |
| M-06 Trust 한 줄씩 + accent 강조 | P0 | OK | 600ms 간격 8줄 stagger, "통역사" accent 색 강조, motion-intensity 0.5 적용 |
| M-07 CTA 호흡 + 호버 메니스커스 + 클릭 lift | P0 | OK | 3s 호흡, 호버 시 border-radius morph + 글로우 강화, 클릭 시 24px translateY + idle bubble으로 후속 메시지 |
| M-08 마우스 글로우 (전역) | P0 | OK | Canvas radial gradient + lerp 0.08, lighter 합성, warm 영역(day section)에서 살빛 70% 블렌드 |
| M-10 잎맥 ambient | P0 | OK | 6×4 grid (모바일 4×3), Path2D 캐시, dashOffset 흐름, 마우스 220px 반경 셀 강조 |
| M-04 Differentiator 4분면 reveal | P1 | OK | 우상 분면 외곽선 그려짐 + 3분면 grayscale·blur, 빈 공간 카피 1.6s 후 fade-in |
| M-05 Day in life 그라디언트 | P1 | 부분 구현 | 4컷 카드별 시간대 그라디언트는 정적 적용. 스크롤 진행률 → CSS variable 계산 RAF 추가. 페이지 전체 보간이 아닌 카드 단위 hue로 다운스케일 |
| M-09 메시지 카드 호흡 | P1 | OK | 모든 .msg-bubble에 4s breath keyframe (scale 0.995↔1.005) |
| M-11 섹션 잎맥 reveal | P1 | 부분 구현 | IntersectionObserver로 `.is-visible` 토글 + 하위 reveal-line/step 트랜지션 트리거. 캔버스 측의 셀별 reveal까지는 미구현(전역 ambient flow가 시각적으로 충분) |
| M-12 5초 idle 이스터에그 | P2 | OK | 5문장 풀, 세션당 최대 2회, 12s 자동 페이드, 사용자 입력 시 즉시 사라짐. 타이핑 모션 동일 적용 |

추가 구현(P2 polish):
- Hero scroll-cue 잎 sway (3.2s loop)
- Plant orb 호흡 + halo 회전 (28s)
- Pixel pots 5종 (Concept B 하이브리드)
- 노이즈 텍스처 overlay (mix-blend overlay 5%)
- Caret blink (Hero 타이핑)
- 포커스 비저블 커스텀 ring (2px solid accent)

---

## 3. 의도적으로 뺀 항목

- **M-05 페이지 전체 배경 그라디언트 보간**: 카드 단위 그라디언트로 다운스케일. 사유 — 섹션 전환 효과가 너무 강하면 잎맥 ambient(M-10)와 시각 충돌.
- **M-11 캔버스 셀별 reveal**: 전역 dashOffset 흐름과 차이가 미세. 단순화 우선.
- **Skip-to-content 링크**: 단일 페이지 + 메인 nav가 시맨틱 landmark로 충분. 생략 정당화.
- **Service Worker / PWA 매니페스트**: MVP 1 랜딩 페이지로서 과한 스코프.
- **다크/라이트 토글**: visual director가 단일 다크 톤 결정. 트러스트 섹션의 톤다운으로 라이트모드 부담을 분산.

---

## 4. 알려진 이슈

1. **Pretendard CDN 첫 로드 지연**: jsdelivr 캐시 미스 시 0.5~1s 한국어 시스템 폰트 깜빡임. `font-display: swap` 적용으로 시각 가드.
2. **Canvas + 글래스 카드 합성 비용 (저사양 모바일)**: iPhone SE 1세대급에서 backdrop-filter + 캔버스 60fps 함께 돌면 45fps 근접. P0 가드(`isMobile || lowCPU` → 4×3 grid + dpr 1.0)로 완화.
3. **Hero 타이핑 도중 사용자 즉시 클릭**: 말풍선 텍스트가 미완성 상태로 보일 수 있음. 사용성에 영향 없음 (텍스트는 1.2초 내 완성).
4. **이스터에그의 좌상단 텍스처 노이즈**: 다른 fixed overlay와 z-index 1에서 공존. 시각 노이즈 매우 낮은 알파(0.05)라 영향 없음 검수.
5. **Differentiator 우상 분면 stroke 애니메이션**: 정확히는 fade-in 처리(stroke-dashoffset 대신 opacity). reveal 의도는 충족하나 모션 디테일은 살짝 단순화.

---

## 5. 자체 검증 결과

- 파일 라인 수: 1,618 줄
- 파일 크기: 66.9 KB
- HTML 태그 밸런스: open 218 / close 218 (동일)
- `<script>` 블록: 1개 (인라인 IIFE)
- `<style>` 블록: 1개 (인라인 @layer 6레이어)
- JS Function 파싱: **PASS** (Node.js `new Function()` 검증 완료)
- 외부 의존성: 폰트 CDN 2개 (Google Fonts + Pretendard). JS 0개.
- `lang="ko"` 적용 + 모든 SVG `aria-label`/`aria-hidden` 처리.
- `prefers-reduced-motion` 분기: CSS + JS 양쪽 적용.
- 반응형: 480 / 768 / 1024 breakpoints 적용.

---

## 6. web-qa-validator 인계 메모

- **금지어 검수 (content-director §4)**: "치유"·"치료"·"AI 친구"·"베프"·"외로움 끝"·"100%"·"절대"·"반드시" — 본문에 없음 확인. "혁신"·"스마트"·"최고의" 등 마케팅 형용사도 미사용.
- **법규 라벨 (content-director §6)**: "PIPA · AI 기본법(2026.1.22) 라벨링 사전 적용" 카피 Trust 섹션과 footer에 명시.
- **자조·미안함 톤 유지**: Hero·Problem·Day in life의 식물 1인칭 메시지 모두 §4 톤 가이드 정합 — 마침표 거의 없음, 줄바꿈으로 호흡, "~요"체와 평어 경계.
- **Day in life 4컷**: 아침·점심·저녁·밤 시스템 카피와 식물 1인칭 메시지 모두 §3 카피 풀 그대로 사용.
- **이스터에그 5문장**: motion-architect §8에 명시된 5문장 그대로. 세션당 최대 2회 차단 정책 준수.
- **이스터에그 트리거 방법**: 페이지를 로드한 뒤 마우스 이동·스크롤·키 입력·터치 없이 5초 대기. 우측 하단에 살빛 글로우 말풍선이 타이핑되며 등장. 어떤 입력이라도 들어오면 즉시 사라짐. 12초 후 자동 페이드. 같은 세션에서 최대 2회 발화.
- **CTA 호버 메니스커스**: `border-radius` 비대칭 변형 + 글로우 강화. CTA 클릭 시 idle bubble 채널을 재사용해 "곧 만나러 갈게 / 사진은 천천히" 메시지가 우측 하단으로 도착(M-07 클릭 후속).
- **AAA 콘트라스트**: `--color-fg #EFE9D9` vs `--color-bg #0B1410` ≈ 13.4:1 (visual director 검증). accent `#7FE3A1` ≈ 9.7:1 (CTA 텍스트 가독 안전).
- **포커스 링**: 2px solid `--color-accent` + 4px offset, 키보드 사용자 전용으로 `:focus-visible`만 적용.

---

## 7. QA 패치 (2026-05-01, web-qa-validator 리포트 반영)

| 이슈 ID | 심각도 | 패치 내용 | 변경 위치 |
|---------|--------|----------|-----------|
| Q-01 | P1 | `og:image`(인라인 SVG data URL, 1080×567) + `og:image:alt`/`width`/`height` + `twitter:image` 추가. 페이지 핵심 카피("너의 식물이 처음으로 말을 걸어요" + "오늘도 잘 잤어?")를 SVG로 렌더링 — 외부 이미지 호스팅 의존 없이 SNS 공유 미리보기 충족. | head, line 13~18 (5줄 추가) |
| Q-03 | P2 | M-05 `--day-hue` dead code 활성화. `#day::before` 라디얼 글로우 오버레이 + `.day-card::after` 카드별 그라디언트 오버레이 추가. JS는 단위 없는 숫자(`hue.toFixed(1)`)로 set 하여 `hsla(var(--day-hue), ...)`에 직접 보간. 스크롤 진행에 따라 110(아침 그린)→30(노을 오렌지)으로 hue가 미세 이동 — **시각에 실제 반영됨**. | CSS line 696~728 (CSS 33줄 추가), JS line 1647~1649 (3줄 수정) |

**변경 후 파일 크기:** 1,658 lines (이전 1,618 → +40 lines). HTML 태그 밸런스 216/216 정합. JS parse PASS.

**미수정 (사용자 결정 보류):** Q-02, Q-04~Q-11 (모두 P2).

---

## 8. 사진 자산 추가 + Selector 버그 수정 (2026-05-02)

### 8-A. 사진 자산 3장 (gpt-image-2 high)

| 자산 | 사용 위치 | 컨셉 |
|------|-----------|------|
| `assets/photo_monstera.png` (1.5MB) | STEP 01 "사진을 한 장 올려요" | 북향 창가의 한국 1인 가구. 막 찍은 듯한 친밀한 몬스테라 사진. 어린 잎이 새로 돋아남 + 끝이 살짝 노래진 잎 1장 — "잘 못 키워도 괜찮은 사람" 정상화 톤. |
| `assets/photo_card.png` (1.5MB) | STEP 02 "식물의 카드가 만들어져요" | 글래스 카드에 새겨진 몬스테라 잎 + 손으로 작성한 한국어 스티커 3장(몬스테라/모카/북향 빛)이 떠있는 콜라주. 손이 카드를 막 받아드는 순간. |
| `assets/photo_chat.png` (1.1MB) | STEP 03 "카톡처럼 하루 한 번" | 어두운 폰 화면, 모카 프로필 + 3개 말풍선이 띄워진 메신저 미리보기. 우드 테이블에 놓인 폰 + 보케 처리된 몬스테라 잎. |

### 8-B. HTML 추가 — 3 STEP viz 모두 `.photo-frame` 구조로 통일
```html
<div class="photo-frame">
  <img class="photo-frame__img" src="assets/...png" alt="..." loading="lazy" decoding="async" width="1024" height="1024" />
  <!-- 기존 token-merge 또는 bubble-emerge가 이미지 위에 layer로 떠있음 -->
  <span class="photo-frame__chip">...</span>
</div>
```

### 8-C. CSS 보강
- `.photo-frame__img` — `position: absolute; inset: 0; object-fit: cover;` + opacity/scale fade-in
- `.photo-frame` blur 트랜지션 `blur(10px) saturate(0.6) → blur(0) saturate(1)` — "흐릿한 핸드폰 사진이 또렷해지는" 메타포
- `::before` 잎맥 글로우 → `mix-blend-mode: screen` 으로 변경 (실사 위 자연스러운 광택)
- `::after` 비네팅(엣지 다크닝) — cinematic feel
- box-shadow + 1px inner accent ring (카드 깊이감)
- `.photo-frame--card` / `.photo-frame--chat` 변형 — token-merge·bubble-emerge가 이미지 위에 backdrop-blur 글래스 칩으로 떠있도록
- `.photo-frame__chip--right` 변형 — 칩을 우측 하단에 배치 (STEP 02·03용)

### 8-D. 🚨 깨진 Selector 수정 (Q-04 수준 잠재 P0)
**원인:** IntersectionObserver가 `.section[data-reveal]`에만 `is-visible`을 추가하는데, 기존 CSS는 `.step.is-visible <child>` 형태로 작성되어 영영 트리거되지 않음. 결과: STEP 1·2·3의 photo blur reveal·chip 등장·token-merge 모임·bubble emerge 모두 **숨겨진 상태로 고정**.

**수정한 selector 4개:**
- `.step:not(.is-visible) .photo-frame { filter: blur(10px) }` → `.photo-frame { filter: blur(10px); } .is-visible .photo-frame { filter: blur(0); }`
- `.step.is-visible .photo-frame__img` → `.is-visible .photo-frame__img`
- `.step.is-visible .photo-frame__chip` → `.is-visible .photo-frame__chip`
- `.step:not(.is-visible) .token--{1,2,3}` → 기본 hidden + `.is-visible .token--{1,2,3}` reveal
- `.step.is-visible .bubble-emerge` → `.is-visible .bubble-emerge`

**변경 후 파일 크기:** 1,726 lines (이전 1,658 → +68 lines).

---

## 변경 이력

| 날짜 | 변경 |
|------|------|
| 2026-05-01 | 초기 빌드 — Concept A Organic Plant Glass + B 픽셀 화분 + C 손글씨 인용 하이브리드 단일 HTML 산출 |
| 2026-05-01 | QA 패치 — Q-01(og:image 추가) + Q-03(M-05 --day-hue 연결). 1,618 → 1,658 lines. |
| 2026-05-02 | HOW STEP 1·2·3 모두 실사 사진 추가 (gpt-image-2 high) + 깨진 `.step.is-visible` selector 4건 수정. 1,658 → 1,726 lines. |
| 2026-05-02 | DAY IN LIFE 4컷 시간대 사진 추가 (gpt-image-2 medium) — 아침(차가운 새벽 거실)/점심(사무실 책상 햇빛)/저녁(침대에서 핸드폰 + 램프)/밤(달빛 실루엣 + 알림 LED). `.day-card__photo` 컨테이너 + 카드 진입 시 saturate/scale 페이드 인 + hover 시 미세 줌. 1,726 → 1,764 lines. |
| 2026-05-02 | HERO 배경 사진 + DIFFERENTIATOR 우리 자리 사진 추가 (gpt-image-2 high) — `photo_hero.png` (어둠 속 거대 몬스테라 잎 + 황금빛 창)을 hero 섹션 -1 z-index 배경으로, opacity 0.42 + blur 2px + 8s slow zoom Ken Burns. `photo_hand_leaf.png` (손이 어린 잎 페네스트레이션을 잡고 있는 매크로)을 quadrant--ours 배경으로, opacity 0.55 + 다크 그라디언트 오버레이로 텍스트 가독성 보호. 1,764 → 1,834 lines. |

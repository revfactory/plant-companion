---
name: web-launchpad-build
description: 반려식물 캐릭터 서비스의 소개·런칭 웹사이트(랜딩페이지)를 5인 에이전트 팀(content-director + visual-art-director + motion-architect + frontend-builder + web-qa-validator)으로 제작한다. "세상에 없는 스타일"·인터랙티브·배경 애니메이션을 핵심 가치로 한 단일 HTML 파일을 산출. 트리거 — "서비스 소개 사이트 만들어줘", "랜딩페이지 제작", "반려식물 사이트", "서비스 웹사이트", "기획 결과로 웹사이트", "MVP 1을 사이트로", "Hero 카피만 다시", "배경 애니메이션 바꿔줘", "비주얼 시안 다시", "모션 더 차분하게", "사이트 업데이트", "index.html 수정", "리포트로 사이트 만들어줘". 단순 정적 페이지 요청이나 디자인 가이드 질문에는 트리거하지 않음 — 그건 my-design 또는 frontend-design이 담당.
---

# Web Launchpad Build Orchestrator

반려식물 + 성장일기 + AI 캐릭터화 서비스의 소개·런칭 웹사이트 제작을 위한 5인 에이전트 팀 워크플로우.

## 실행 모드
**하이브리드 — 에이전트 팀 + Phase별 병렬/순차 혼용.** 사용자가 "세상에 없는 스타일"을 요구했으므로 발산 단계에 의도적 시간을 투자한다. 모든 에이전트는 `model: "opus"`.

## 산출물

| 단계 | 산출물 |
|------|-------|
| 콘텐츠 | `_workspace/web/01_content.md` |
| 비주얼 | `_workspace/web/02_visual.md` |
| 모션 | `_workspace/web/03_motion.md` |
| 빌드 노트 | `_workspace/web/04_build_notes.md` |
| QA 리포트 | `_workspace/web/05_qa_report.md` |
| **최종 사이트** | **`index.html`** (작업 디렉토리 루트) |

## Phase 0: 컨텍스트 확인 (반드시 먼저)

작업 시작 전 다음을 확인.

1. **선행 조건**: `반려식물_캐릭터_서비스_기획리포트.md`가 존재하는가? 없으면 사용자에게 보고하고 `plant-companion-research`를 먼저 돌리도록 안내.
2. **워크스페이스 상태**: `_workspace/web/` 폴더 상태로 모드 결정.

| 상태 | 사용자 요청 | 모드 |
|------|------------|------|
| 없음 | 신규 빌드 | **초기 실행** — Phase 1부터 전체 |
| 있음 | "사이트 다시 만들어줘", 새 컨셉 입력 | **새 실행** — `_workspace/web/`을 `_workspace/web_prev/`로 이동 후 전체 재실행 |
| 있음 | "Hero 카피만 다시", "배경 더 차분하게" | **부분 재실행** — 해당 에이전트만 재호출 후 frontend-builder 재빌드 + web-qa-validator 재검증 |

부분 재실행 매트릭스:
| 피드백 | 호출 에이전트 |
|--------|---------------|
| 카피·IA·CTA | content-director → frontend-builder → web-qa-validator |
| 컬러·타이포·시안 | visual-art-director → frontend-builder → web-qa-validator |
| 배경·모션 강도 | motion-architect → frontend-builder → web-qa-validator |
| 코드 버그·QA 이슈 | frontend-builder → web-qa-validator |
| 컨셉(MVP) 자체 변경 | content-director → 비주얼·모션 → 빌더 → QA (사실상 새 실행) |

## Phase 1: 발산 (병렬)

**실행 모드: 에이전트 팀 — 병렬 발산**

`TeamCreate(team_name="web-launchpad-team", members=[content-director, visual-art-director, motion-architect, frontend-builder, web-qa-validator])` 후, 다음 두 작업을 동시에 시작:

1. **content-director** — 기획 리포트와 user-researcher 결과 읽고, MVP 1개 픽 + IA + 카피 풀 + 인터랙션 의도 작성
2. **visual-art-director** — content-director의 톤 가이드를 SendMessage로 받아, 시안 3개 발산 → 평가 → 1개(또는 하이브리드) 선정 + 토큰 확정

motion-architect는 **우선순위 2**, visual-art-director가 60% 이상 진행되면 시작 (visual의 비주얼 모티프와 배경 컨셉이 입력으로 필요).

## Phase 2: 모션 설계 (순차)

**실행 모드: 단일 에이전트 깊이 작업**

motion-architect가 단독으로 배경 애니메이션 후보 3개 발산 → 1개 선정 + 인터랙션 12종 카탈로그 + 기술 스택 결정. visual-art-director에게 "이 모션이 비주얼 모티프와 충돌하지 않는지" 1회 검증 요청 SendMessage.

## Phase 3: 빌드 (frontend-builder 단독)

**실행 모드: 단일 에이전트 집중 빌드**

frontend-builder가 1·2·3단계 산출물을 모두 읽고 단일 `index.html`을 빌드. 외부 CDN 1~2개까지만. 빌드 후 자체 검증 (콘솔 에러 0, 시각 검수 1회).

## Phase 4: QA + 수정 루프

**실행 모드: 에이전트 팀 — 검증·수정 핑퐁**

web-qa-validator가 3축 교차 검증(카피/토큰/모션) + 브라우저 검증 + 접근성·반응형·성능 측정. 이슈를 P0/P1/P2로 분류.

- **P0 잔존 시**: frontend-builder에게 SendMessage로 수정 요청 → 재빌드 → 재검증. 최대 2회 루프.
- **P0 해결 + P1 잔존**: 사용자에게 P1 이슈 보고하고 출시 결정 위임.
- **P0/P1 모두 클린**: 출시 가능. P2는 후속 개선 큐.

## 데이터 전달 프로토콜

| 전략 | 사용 |
|------|------|
| SendMessage | 팀원 간 실시간 시드 전달, 검증 요청, 수정 요청 |
| TaskCreate/Update | 작업 진행 상황·의존성 추적 |
| 파일 (`_workspace/web/`) | 산출물 본체, 다음 단계 입력 |
| 반환값 | 메인에 최종 결과 보고 (web-qa-validator만) |

## 에러 핸들링

| 상황 | 대응 |
|------|------|
| 기획 리포트 미존재 | 즉시 중단 + 사용자에게 plant-companion-research 선행 요청 |
| 에이전트 1명 실패 | 1회 재요청, 재실패 시 해당 영역 디폴트값으로 진행 + 리포트에 명시 |
| 빌드 후 P0 이슈 다수 (5개+) | 빌드 실패로 간주, frontend-builder가 단순화한 v1로 재빌드 후 다시 QA |
| webapp-testing/claude-in-chrome 도구 사용 불가 | 정적 분석으로 대체하고 그 사실을 QA 리포트에 명시 |
| 사용자 피드백이 모호 ("좀 더 멋있게") | content-director가 사용자에게 구체 질문 1~2개로 명확화 후 진행 |

## 출력 체크리스트

- [ ] `반려식물_캐릭터_서비스_기획리포트.md` 존재 확인
- [ ] `_workspace/web/01_content.md` (MVP 픽 + IA + 카피 풀)
- [ ] `_workspace/web/02_visual.md` (시안 3개 + 선정 + 토큰)
- [ ] `_workspace/web/03_motion.md` (배경 + 인터랙션 12종 + 스택)
- [ ] `_workspace/web/04_build_notes.md`
- [ ] `_workspace/web/05_qa_report.md` (P0 클린)
- [ ] `index.html` (단일 파일, 더블 클릭으로 즉시 동작)

## 테스트 시나리오

### 정상 흐름
입력: "기획 결과로 서비스 소개 사이트 만들어줘"
1. Phase 0 — 리포트 존재 + `_workspace/web/` 없음 → 초기 실행
2. Phase 1 — content + visual 병렬 발산
3. Phase 2 — motion 설계
4. Phase 3 — frontend-builder가 index.html 단일 파일 빌드
5. Phase 4 — QA → P0 클린이면 사용자에게 인계

### 부분 재실행 흐름
입력: "Hero 카피 좀 더 시적으로 다시"
1. Phase 0 — `_workspace/web/` 존재 → 부분 재실행 매트릭스에서 content 라인 선택
2. content-director만 재호출 (이전 산출물 읽고 Hero 영역만 수정)
3. frontend-builder가 Hero 패치 (전체 재작성 X)
4. web-qa-validator 재검증 (Hero 영역만)

### 에러 흐름
- 기획 리포트 없음: 중단 + plant-companion-research 안내
- webapp-testing 불가: QA 정적 분석 모드로 대체, 리포트에 명시
- P0 이슈 5개+: frontend-builder가 단순화 v1 재빌드 후 재검증

## 사용자 피드백 + 진화

빌드 완료 후 다음 질문으로 후속 진화 시작:
- "Hero 카피·비주얼·배경 모션 중 가장 마음에 드는 것 / 바꾸고 싶은 것은?"
- "MVP 픽을 다른 컨셉으로 바꿔보고 싶나요?"
- "이스터에그 발견하셨나요?" (있으면 인터뷰 1줄 추가)

피드백 반영 경로는 위 부분 재실행 매트릭스를 따른다.

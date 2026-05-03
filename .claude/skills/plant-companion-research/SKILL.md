---
name: plant-companion-research
description: 반려식물 + 성장일기 + AI 캐릭터화 서비스 기획을 위한 통합 리서치·아이디에이션 워크플로우. 경쟁 서비스 조사, 인접 트렌드 분석, 발산 아이디어 확보, 사용자 페르소나·JTBD 정리, 차별화 전략 수립을 5명의 에이전트 팀으로 수행한다. 트리거 표현 — "반려식물 서비스 기획", "식물 성장일기 앱 아이디어", "식물 캐릭터화 서비스 조사", "유사 서비스 찾아줘"(반려식물 맥락), "MVP 컨셉 뽑아줘"(반려식물), "기획 리포트 다시 작성", "경쟁 분석만 다시", "사용자 페르소나만 보강", "아이디어 추가로 더 발산", "리포트 업데이트", "이전 결과 기반으로 보완". 단순 식물 케어 정보 질문(물 주기 등)이나 코드 작성에는 트리거하지 않음.
---

# Plant Companion Research Orchestrator

반려식물 × 성장일기 × AI 캐릭터화 서비스 기획을 위한 5인 에이전트 팀 워크플로우.

## 실행 모드
**에이전트 팀 (TeamCreate + TaskCreate + SendMessage)** — Phase별 모드 변경 없음. 5명 모두 한 팀에서 협업하며, strategy-synthesizer가 리더 역할.

## 팀 구성

| 에이전트 | 역할 | 주요 산출물 |
|---------|------|------------|
| competitor-scout | 직간접 경쟁 서비스 정찰 | `_workspace/01_competitor_scout.md` |
| trend-analyst | 인접 6축 트렌드 분석 | `_workspace/02_trend_analyst.md` |
| idea-generator | 70~100개 발산 아이디어 + 군집화 | `_workspace/03_idea_generator.md` |
| user-researcher | 페르소나·JTBD·페인포인트 | `_workspace/04_user_researcher.md` |
| strategy-synthesizer (리더) | 통합·차별화·MVP 후보 | `반려식물_캐릭터_서비스_기획리포트.md` |

## Phase 0: 컨텍스트 확인 (반드시 먼저 실행)

작업 시작 전 `_workspace/` 폴더 상태를 확인해서 실행 모드를 결정한다.

| 상태 | 사용자 요청 | 모드 |
|------|------------|------|
| `_workspace/` 없음 | 신규 기획 | **초기 실행** — Phase 1부터 전체 |
| `_workspace/` 있음 | "이전 결과 기반 보완", "리포트 업데이트" | **부분 재실행** — 사용자가 지정한 영역만 |
| `_workspace/` 있음 | 새 입력/방향 제시 | **새 실행** — 기존을 `_workspace_prev/`로 이동 후 전체 재실행 |

부분 재실행이면 어떤 에이전트만 다시 돌릴지 사용자에게 확인.

## Phase 1: 팀 구성 + 병렬 리서치

### 1-1. 팀 생성
```
TeamCreate(team_name="plant-companion-team", members=[
  competitor-scout, trend-analyst, user-researcher, idea-generator, strategy-synthesizer
])
```

### 1-2. 작업 할당 (TaskCreate)
3개 리서치 작업을 **병렬 우선순위 1**로 할당:
- competitor-scout: 경쟁/유사 서비스 정찰
- trend-analyst: 6축 트렌드 분석
- user-researcher: 페르소나·JTBD

idea-generator는 **우선순위 2**, 위 3개의 60% 진행 시점에 리서치 결과를 SendMessage로 받아 발산 시작.

strategy-synthesizer는 리더로서 모든 작업을 모니터링하며 추가 조사 요청을 SendMessage로 분배.

## Phase 2: 발산 (idea-generator 중심)
- competitor-scout가 발견한 메커니즘, trend-analyst의 기술 흐름을 SendMessage로 idea-generator에게 전달
- idea-generator는 6개 발상 축으로 70~100개 발산
- user-researcher가 JTBD 카드를 보내면 idea-generator가 우선순위 별점 조정

## Phase 3: 통합·전략화 (strategy-synthesizer)
- 4개 입력 파일(`_workspace/01~04_*.md`)을 모두 읽음
- 충돌·중복·갭 분석 → `_workspace/05_synthesis_notes.md`
- 차별화 포지셔닝 맵 + 컨셉 우선순위 매트릭스
- MVP 후보 3개 One-pager
- 최종: `반려식물_캐릭터_서비스_기획리포트.md`

## Phase 4: 사용자 피드백 + 진화

리포트 전달 후 다음을 묻는다:
- "결과에서 더 깊게 파고 싶은 영역이 있나요?"
- "MVP 후보 중 어떤 방향에 끌리시나요?"
- "팀 구성이나 워크플로우에 바꾸고 싶은 점이 있나요?"

피드백 반영 경로:
| 피드백 | 수정 대상 |
|--------|-----------|
| 경쟁사 추가 발굴 필요 | competitor-scout 재호출 (부분 재실행) |
| 사용자 인사이트 부족 | user-researcher 재호출 |
| MVP 컨셉 톤 조정 | strategy-synthesizer 재호출 |
| 트리거 누락 | 이 SKILL.md description 보강 |

## 데이터 전달 프로토콜

| 전략 | 사용 |
|------|------|
| 메시지 (SendMessage) | 팀원 간 실시간 발견 공유, 추가 조사 요청 |
| 작업 (TaskCreate/Update) | 작업 의존성 추적, 진행 상황 모니터링 |
| 파일 (`_workspace/*.md`) | 산출물 본체, 다음 단계 입력 |
| 반환값 | strategy-synthesizer만 메인에게 최종 리포트 경로 반환 |

## 에러 핸들링
- 팀원 1명 실패 시 1회 재요청, 재실패 시 해당 영역 빈 채로 진행하되 최종 리포트에 명시
- 팀원 간 충돌 데이터 발생 시 출처 양쪽 보존, strategy-synthesizer가 사용자에게 판단 요청

## 출력
1. `_workspace/01_competitor_scout.md`
2. `_workspace/02_trend_analyst.md`
3. `_workspace/03_idea_generator.md`
4. `_workspace/04_user_researcher.md`
5. `_workspace/05_synthesis_notes.md`
6. **`반려식물_캐릭터_서비스_기획리포트.md`** (최종 산출물, 작업 디렉토리 루트)

## 테스트 시나리오

### 정상 흐름
입력: "반려식물 캐릭터 서비스 기획 리포트 만들어줘"
1. Phase 0 — `_workspace/` 없음 확인 → 초기 실행
2. Phase 1 — 팀 생성, 3개 리서치 병렬
3. Phase 2 — idea-generator 발산
4. Phase 3 — synthesizer 통합 → 최종 리포트
5. Phase 4 — 사용자 피드백 수집

### 에러 흐름
- 한국 시장 데이터 접근 실패: user-researcher가 1회 재시도 → `[데이터 미확보]` 명시 후 진행
- 트렌드와 사용자 리서치 충돌(시장은 크지만 니즈 약함): synthesizer가 출처 양쪽 보존, 사용자 판단 요청
- 사용자가 "경쟁사만 다시"라고 요청: Phase 0에서 부분 재실행 모드로 분기, competitor-scout만 호출

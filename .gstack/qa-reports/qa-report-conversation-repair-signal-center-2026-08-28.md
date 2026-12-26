# QA Report: Conversation Repair Signal Center

| Field | Value |
|-------|-------|
| **Date** | 2026-08-28 (Asia/Seoul) |
| **URL** | [공개 GitHub Pages](https://wbmaker2.github.io/conversation-repair-signal-center/) |
| **Branch** | main |
| **Commit** | c0ac7ec (2026-08-27, docs: record public Pages release) |
| **PR** | — (코드 변경 없는 사용성 감사) |
| **Tier** | Exhaustive |
| **Scope** | 초등 3~4학년·5~6학년 학습 여정, 문구·학습 판정, UI·시각 디자인, 375px/768px/1280px 반응형, 키보드·ARIA·reduced motion, 오디오·개인정보, 소스 구조 |
| **Duration** | 약 35분 |
| **Pages visited** | 7개 상태 (센터, 관찰, 수리, 응답, 확인, 기록, 업데이트 대화상자) |
| **Screenshots** | 14개 |
| **Framework** | React 19 + Vite 8 + TypeScript + Vitest + Playwright |
| **Index** | [이번 QA 실행 목록](./index.md) |

## 먼저 읽어 주세요

이 보고서는 실제 아동 참가자에게 기기를 건네 관찰한 연구 결과가 아닙니다. 초등 3~4학년과 5~6학년이 보호자 도움 없이 처음 방문하여 학습한다고 가정한 대표 여정을 브라우저로 수행하고, 소스·콘텐츠·문구를 함께 검토한 사용성 QA입니다. 실제 학생 인터뷰, macOS VoiceOver 낭독, 20개 MP3의 사람 귀 청취, 실제 손가락 터치 감각, 교사의 수업 문구 검토는 아직 수행하지 않았습니다. 따라서 아래의 "초등학생 관점" 문장은 관찰 가능한 화면과 인지 부담에 대한 휴리스틱으로 읽어 주세요.

## Health Score: 79/100

자동 품질 게이트와 공개 페이지의 기본 동작은 안정적이지만, 처음 온 학생의 다음 행동을 찾는 경험과 학습 판정의 공정성에 개선이 필요합니다. 점수는 Console 10%, Links 5%, Visual 15%, Functional 20%, UX 20%, Content/assessment 15%, Performance 5%, Accessibility 10%의 가중치로 계산했습니다.

| Category | Score | 근거 |
|----------|-------|------|
| Console | 100 | 대표 공개 경로에서 브라우저 오류 0건 |
| Links / network | 100 | 잘못된 HTTP 응답 0건, 음원은 동일 공개 원점 |
| Visual | 74 | 미적용 미션 그리드, 긴 세로 흐름, 200% 대화상자 수동 확인 필요 |
| Functional | 84 | 정상·오답·재시도·기록 경로는 작동하나 중간 복구/뒤로 가기 없음 |
| UX | 67 | 첫 CTA가 첫 화면 아래에 있고 진행 위치·현재 학년 표시가 약함 |
| Content / assessment | 68 | 2개 미션에서 정답 단서가 시나리오와 보조 문장에 직접 노출됨 |
| Performance | 93 | 빌드·소스 크기·오디오·프로덕션 의존성 감사 통과 |
| Accessibility | 82 | 의미 있는 폼·포커스·44px·reduced motion은 좋으나 중간 행동 일관성·실제 VoiceOver는 미확인 |

## Top 3 Things to Fix

1. **ISSUE-001: 첫 미션 시작 버튼이 첫 화면 밖에 있음** — 처음 방문한 학생이 무엇을 눌러야 하는지 바로 알 수 없습니다.
2. **ISSUE-002: 시나리오가 정답 슬롯을 말해 줌** — g34-recess-time과 g34-recess-rephrase에서 분석 전에 정답을 맞힐 수 있습니다.
3. **ISSUE-003: 미션 흐름이 한 방향이고 진행 표시가 없음** — 실수로 넘긴 단계로 돌아가거나 현재 위치를 확인할 수 없습니다.

## Console Health

| Error | Count | First seen |
|-------|-------|------------|
| 기록된 콘솔 오류 없음 | 0 | 공개 Pages 대표 smoke 경로 |

페이지 오류, 네트워크 실패 응답, 개인정보 경계 밖 요청은 이번 공개 smoke에서 관찰되지 않았습니다.

## Summary

| Severity | Count |
|----------|-------|
| Critical | 0 |
| High | 3 |
| Medium | 6 |
| Low | 1 |
| **Total** | **10** |

## Tested learner journey

다음 순서로 실제 클릭·선택을 수행했습니다.

1. 모바일 375×812에서 센터를 열고 3~4학년 미션을 훑었습니다.
2. 5~6학년 필터에서 준비물 수량 미션을 시작했습니다.
3. 모호한 부분 오답 → 재시도 → 정답, 수리 표현 오답 → 정답, 의미 오답 → 정답, 확인 질문 정답의 전체 경로를 완료했습니다.
4. 음성 선택을 켠 대표 미션에서 대화·응답 재생 버튼과 문자 대본을 확인했습니다.
5. 기록 화면에서 교사용 보기를 열고 센터로 돌아왔습니다.
6. 업데이트 내역을 열고 Enter/Escape 및 포커스 복원을 확인했습니다.
7. 768×900, 1280×900, reduced motion, 200% CSS 확대 smoke를 별도로 확인했습니다.

## Issues

### ISSUE-001: 첫 미션 시작 버튼이 첫 화면 밖에 있음

| Field | Value |
|-------|-------|
| **Severity** | high |
| **Category** | ux / visual |
| **URL** | https://wbmaker2.github.io/conversation-repair-signal-center/ |
| **Evidence** | [모바일 전체 센터](screenshots/initial-mobile.png), [데스크톱 센터](screenshots/center-desktop.png) |

**Description:** 375×812에서 첫 미션 시작 버튼의 bounding box 상단이 약 y=927px이고 첫 viewport 안에 들어오지 않았습니다. 모바일 전체 문서 높이는 약 2,295px입니다. 학생은 첫 화면에서 학년 버튼, 음성 설정, 업데이트 버튼만 보고 미션을 시작하려면 긴 소개와 전략 목록을 지나 스크롤해야 합니다. 1280×900에서도 첫 시작 버튼이 viewport 아래에 있습니다.

**Repro Steps:**

1. 공개 Pages를 375×812로 엽니다.
2. 아무 설정도 바꾸지 않고 첫 화면을 봅니다.
3. **Observe:** "미션 선택" 제목은 보이지만 "어느 상자 미션 시작"은 아래로 스크롤해야 나타납니다.
4. 스크롤을 내린 뒤에야 첫 학습 행동을 찾을 수 있습니다.

**Code evidence:** src/features/center/SignalCenter.tsx:24-71이 소개, 학년, 음성 설정, 미션 5개, 전략 설명을 한 세로 흐름으로 렌더링합니다. src/features/center/MissionCard.tsx:18-29에는 카드별 시작 버튼만 있고 첫 행동용 별도 CTA가 없습니다.

**Recommendation:** 첫 viewport에 "첫 미션 시작" 또는 "추천 미션"을 배치하고, 전략 설명은 접힌 설명으로 이동하십시오. 미션 목록을 한 줄 요약 카드로 먼저 보여 주고 상세 문장은 선택 후 제공하면 학생이 첫 행동을 찾는 시간이 줄어듭니다.

### ISSUE-002: 시나리오와 보조 문장이 정답 슬롯을 직접 노출함

| Field | Value |
|-------|-------|
| **Severity** | high |
| **Category** | content / functional |
| **URL** | https://wbmaker2.github.io/conversation-repair-signal-center/ |
| **Evidence** | [문장 전체 정답 단서](screenshots/issue-004-answer-leak-time.png), [장소 표현 정답 단서](screenshots/issue-004-answer-leak-rephrase.png) |

**Description:** 학습자가 대화에서 모호한 부분을 분석하기 전에 정답을 읽어 버릴 수 있습니다.

- g34-recess-time 시나리오가 "친구의 문장 전체를 놓쳤습니다"라고 말하고, 대화 보조 문장도 "이 문장 전체를 놓쳤습니다"라고 표시합니다. 선택지에는 정확히 the whole sentence가 있습니다.
- g34-recess-rephrase 시나리오가 "친구가 ‘저기’가 어디인지 이해하지 못했습니다"라고 말하고, 대화 선택지에는 같은 뜻의 over there가 있습니다.

이 상태에서는 음성을 듣거나 영어 문장을 분석하지 않고도 목표 선택지를 고를 수 있어 학습 목표인 "무엇이 빠졌는지 찾기"와 판정의 타당성이 약해집니다.

**Repro Steps:**

1. 3~4학년에서 "놀이 시작 시간" 미션을 엽니다.
2. 대화 관측 화면의 시나리오와 보조 문장을 읽습니다.
3. **Observe:** the whole sentence가 유일하게 시나리오와 같은 정보를 담은 선택지입니다.
4. "장소를 다시 설명하기" 미션에서도 같은 방식으로 over there를 확인합니다.

**Code evidence:** src/content/missions/grade34-recess.ts:42-61 및 :77-97.

**Recommendation:** 시나리오는 "종이 울려 친구의 말을 잘 듣지 못했습니다", "친구가 내가 말한 장소를 이해하지 못했습니다"처럼 맥락만 제공하십시오. 정답 슬롯의 한국어 번역이나 지시어는 선택 후 피드백에서만 보여 주십시오. 콘텐츠 계약 테스트에서 scenarioKo·obscuredLabelKo가 accepted option의 영어 표현 또는 번역을 포함하지 않는지 미션별로 검사하십시오.

### ISSUE-003: 중간 단계가 한 방향이고 진행 위치가 보이지 않음

| Field | Value |
|-------|-------|
| **Severity** | high |
| **Category** | ux / accessibility / functional |
| **URL** | https://wbmaker2.github.io/conversation-repair-signal-center/ |
| **Evidence** | [수리 단계 화면](screenshots/issue-002-no-back-repair.png) |

**Description:** 관찰에서 정답을 제출하면 수리 화면만 렌더링되고, 중간 단계에는 "이전", "다시 고르기", "신호센터로 돌아가기"가 없습니다. role="progressbar"와 1/4처럼 현재 위치를 알려 주는 텍스트도 없습니다. 학생이 실수로 다음 버튼을 누르거나 이전 선택을 다시 보고 싶을 때 새로고침하거나 끝까지 완료하는 방법밖에 없습니다. 브라우저 뒤로 가기는 React 상태를 되돌리지 않습니다.

**Repro Steps:**

1. 미션을 시작하고 모호한 부분을 맞힌 뒤 "수리 표현 보내기" 단계로 이동합니다.
2. 화면을 위아래로 훑습니다.
3. **Observe:** 현재가 2/4 단계라는 안내와 이전 단계로 돌아가는 조작이 없습니다.
4. 브라우저 뒤로 가기를 눌러도 선택 상태가 이전 단계로 복원되지 않습니다.

**Code evidence:** src/app/MissionFlow.tsx:18-25는 단계 변경 시 heading만 포커스하고, :68-128은 현재 phase 하나만 렌더링합니다. src/domain/session.ts:39-54,99-155의 action union에도 중간 단계 이동/검토 action이 없습니다. 복구 버튼은 src/features/record/CommunicationRecord.tsx:46-53의 완료·오류 화면에만 있습니다.

**Recommendation:** 상단에 "현재 2/4 · 다시 물어볼 표현 고르기" 형태의 단계 표시를 두고 aria-current="step"을 사용하십시오. 제출 전에는 이전 단계 검토, 제출 후에는 "선택을 다시 보기"와 "이 미션 다시 하기"를 제공하며, 진행 중 이탈 시 선택 상태를 유지할지 확인하십시오.

### ISSUE-004: 미션 그리드 CSS가 실제 목록에 적용되지 않음

| Field | Value |
|-------|-------|
| **Severity** | medium |
| **Category** | visual / functional |
| **URL** | https://wbmaker2.github.io/conversation-repair-signal-center/ |
| **Evidence** | [데스크톱 미션 목록](screenshots/center-desktop.png), [모바일 미션 목록](screenshots/center-mobile.png) |

**Description:** src/styles/layout.css:26-31과 src/styles/components.css:67-71에 .mission-grid의 2열 레이아웃·간격·상단 경계 스타일이 정의되어 있지만, SignalCenter의 실제 wrapper는 class 없는 div입니다. 공개 화면에서는 카드가 서로 붙은 긴 텍스트 목록으로 보이고, 데스크톱에서도 2열 비교와 카드 경계가 나타나지 않습니다. 모바일에서는 제목·설명·다음 제목이 연속되어 학생이 미션 하나의 범위를 빠르게 파악하기 어렵습니다.

**Repro Steps:**

1. 데스크톱에서 공개 센터를 엽니다.
2. "미션 선택" 아래를 확인합니다.
3. **Observe:** .mission-grid 요소가 없고 미션 article에 의도한 grid/상단 경계가 적용되지 않습니다.
4. 모바일에서도 동일한 목록이 한 덩어리의 긴 문장처럼 이어집니다.

**Code evidence:** src/features/center/SignalCenter.tsx:62-69의 wrapper와 src/styles/layout.css:26-31, src/styles/components.css:67-71.

**Recommendation:** 목록 wrapper에 mission-grid를 연결하고, 카드 내부에 한 줄 요약·학년 badge·상황 아이콘 또는 명확한 구분선을 두십시오. 2열은 데스크톱에서 유지하고 640px 이하에서는 1열로 바꾸는 현재 CSS 계약을 실제 DOM과 연결하십시오.

### ISSUE-005: 학년 필터의 현재 선택이 화면에 보이지 않음

| Field | Value |
|-------|-------|
| **Severity** | medium |
| **Category** | ux / accessibility |
| **URL** | https://wbmaker2.github.io/conversation-repair-signal-center/ |
| **Evidence** | [학년 선택과 미션 목록](screenshots/initial-mobile.png) |

**Description:** 3~4학년·5~6학년 버튼에는 aria-pressed가 있지만 시각적인 선택 스타일이 없습니다. 두 버튼이 같은 배경·테두리로 보여, 학생이 다른 버튼을 눌렀을 때 현재 어떤 미션 다섯 개가 필터링되는지 즉시 알 수 없습니다. 포커스가 다른 요소로 이동하면 브라우저 포커스 링도 사라집니다.

**Repro Steps:**

1. 센터에서 5~6학년을 클릭합니다.
2. 미션 목록으로 이동하거나 스크롤합니다.
3. **Observe:** 두 학년 버튼이 같은 모양으로 남아 현재 선택을 눈으로 확인하기 어렵습니다.

**Code evidence:** src/features/center/SignalCenter.tsx:39-57은 aria-pressed만 설정합니다. src/styles/base.css:35-43의 공통 button 스타일과 src/styles 전체에는 [aria-pressed="true"]의 시각 상태가 없습니다.

**Recommendation:** 선택된 학년에 채움색·굵은 테두리·체크 표시를 함께 적용하고, 필드셋 근처에 "현재 선택: 5~6학년"을 표시하십시오. 색만으로 구분하지 말고 텍스트와 aria-pressed를 함께 유지하십시오.

### ISSUE-006: 단계별 핵심 버튼의 강조 방식이 일관되지 않음

| Field | Value |
|-------|-------|
| **Severity** | medium |
| **Category** | ux / accessibility |
| **URL** | https://wbmaker2.github.io/conversation-repair-signal-center/ |
| **Evidence** | [수리 단계의 일반 버튼](screenshots/issue-002-no-back-repair.png) |

**Description:** "모호한 부분 찾기"와 "확인 질문 보내기"만 gi-pulse를 사용하고, "수리 표현 보내기", "이해한 뜻 확인하기", 모든 미션 시작 버튼은 일반 버튼입니다. 학생에게는 모두 꼭 눌러야 하는 다음 행동인데 단계마다 시각적 우선순위가 달라 보입니다. 현재 reduced-motion fallback은 gi-pulse가 붙은 버튼에만 적용됩니다.

**Code evidence:** src/shared/CriticalActionButton.tsx:3-19의 action union이 두 단계만 포함하며, src/features/repair/RepairTransmission.tsx:48-56과 src/features/response/ResponseReception.tsx:50-58은 일반 button을 렌더링합니다. src/features/repair/RepairTransmission.test.tsx:35-43은 수리 버튼에 pulse가 없음을 현재 계약으로 고정합니다.

**Recommendation:** 모든 단계에서 동시에 여러 버튼을 깜빡이지 말고, "현재 단계의 다음 행동 하나"만 같은 재사용 컴포넌트로 강조하십시오. 모션 감소에서는 깜빡임 대신 고정 3px 외곽선과 "다음" 보조 문구를 사용하십시오. 미션 시작 버튼은 첫 CTA 문제와 함께 추천 미션에만 제한적으로 강조하십시오.

### ISSUE-007: 학생 화면의 용어가 기술 은유 중심임

| Field | Value |
|-------|-------|
| **Severity** | medium |
| **Category** | content / ux |
| **URL** | https://wbmaker2.github.io/conversation-repair-signal-center/ |
| **Evidence** | [센터의 긴 설명과 전략 목록](screenshots/initial-mobile.png), [수리 화면](screenshots/issue-002-no-back-repair.png) |

**Description:** 대화 관측, 수리 송신, 응답 수신, 확인 통화, 통신 기록, 슬롯, 로컬 합성 참고 음원은 교사용 설계 은유로는 일관되지만 3~4학년 학생에게 다음 행동을 바로 설명하지 않습니다. "수리 표현 보내기"도 컴퓨터에 자료를 보내는 버튼처럼 읽힐 수 있습니다. 센터는 전략 설명, 개인정보 안내, 5개 미션 카드가 이어져 읽기 부담도 큽니다.

**Code evidence:** src/app/MissionFlow.tsx:74-76, src/features/observation/DialogueObservation.tsx:26-29, src/features/repair/RepairTransmission.tsx:25-35, src/features/response/ResponseReception.tsx:24-36, src/features/confirmation/ConfirmationCall.tsx:24-29, src/features/audio/AudioPreferenceToggle.tsx:8-18.

**Recommendation:** 학생용 제목을 행동 중심으로 바꾸고 기술 용어는 작은 설명이나 교사용 보기로 내리십시오. 예를 들어 대화 관측은 "다시 물어볼 부분 찾기", 수리 송신은 "어떻게 다시 물어볼까요?", 응답 수신은 "상대의 대답 살펴보기", 확인 통화는 "내가 이해한 뜻 확인하기"처럼 표시할 수 있습니다. 음성 안내는 "컴퓨터가 만든 참고 소리이며 발음 점수는 없어요"처럼 짧게 나누십시오.

### ISSUE-008: 완료 화면에 학생용 배운 점과 다음 행동이 없음

| Field | Value |
|-------|-------|
| **Severity** | medium |
| **Category** | ux / content |
| **URL** | https://wbmaker2.github.io/conversation-repair-signal-center/ |
| **Evidence** | 코드 검토: src/features/record/CommunicationRecord.tsx, src/features/record/TeacherSummary.tsx |

**Description:** 완료 화면은 찾은 슬롯 종류, 사용 전략, 처음 이해, 확인된 이해, 단계별 시도 등을 기록하고 교사용 교육과정 보기를 제공합니다. 그러나 학생이 "오늘 무엇을 배웠는지"와 "다음 대화에서 무엇을 해 볼지"를 한 문장으로 읽을 수 있는 마무리가 없습니다. 긴 네 단계 활동 뒤에 기술적인 기록만 남으면 성취감과 전이 행동이 약합니다.

**Code evidence:** src/features/record/CommunicationRecord.tsx:142-188은 기록 필드와 버튼을 렌더링하고, src/features/record/TeacherSummary.tsx:47-58의 학습 목표·성취 증거는 교사용 details 안에 있습니다.

**Recommendation:** 기록 상단에 학생용 블록을 추가하십시오. 예: "오늘 배운 것: 모호한 장소라면 구체적으로 다시 물어볼 수 있어요.", "다음에 해 보기: 친구 말이 잘 안 들리면 Could you say that again?을 사용해 보세요." 교사용 교육과정 연결은 현재처럼 접힌 보기로 유지하십시오.

### ISSUE-009: 오디오 재생 실패가 조용히 사라짐

| Field | Value |
|-------|-------|
| **Severity** | low |
| **Category** | functional / accessibility |
| **URL** | https://wbmaker2.github.io/conversation-repair-signal-center/ |
| **Evidence** | 코드 검토: src/features/audio/useAudioPlayer.ts, src/features/audio/MissionAudioPlayer.tsx |

**Description:** audio.play()가 브라우저 정책, 일시적인 로딩, 디코드 문제로 거부되면 useAudioPlayer.ts:79-83이 상태만 재생으로 되돌리고 화면에 이유를 알리지 않습니다. 학생은 버튼을 눌렀는데 소리가 안 난 것으로만 느끼며, 대본을 읽거나 다시 시도해야 한다는 안내를 받지 못합니다. 현재 단위 테스트는 버튼 상태 복원만 확인합니다.

**Recommendation:** 재생 실패를 로컬 상태로 보관하고 role="status"에 "음성을 재생할 수 없어요. 아래 대본을 읽어 주세요."를 표시하십시오. 개인정보를 수집하지 않는 현재 경계를 유지하면서 다시 시도 버튼과 텍스트 대본을 명확히 연결하십시오.

### ISSUE-010: 데스크톱 200% 확대에서 업데이트 대화상자 상단이 잘릴 가능성

| Field | Value |
|-------|-------|
| **Severity** | medium (실제 브라우저 수동 확인 필요) |
| **Category** | accessibility / visual |
| **URL** | https://wbmaker2.github.io/conversation-repair-signal-center/ |
| **Evidence** | [200% 확대 센터](screenshots/zoom-200-center.png), [200% 확대 업데이트 대화상자](screenshots/zoom-200-update.png) |

**Description:** 1280×900에서 html.style.zoom = 2로 데스크톱 확대를 재현했을 때 업데이트 대화상자의 계산 bounding box가 y=-360, 높이 1,620px이었습니다. 캡처 상단에서 목록이 중간 항목부터 보이고 제목·닫기 버튼은 viewport 위로 밀려 있습니다. 375×812의 200% geometry 자동 검사는 통과했으므로 현재 증거는 데스크톱 확대의 미확인 경계 사례입니다.

**Repro Steps:**

1. 1280×900 공개 센터에서 "업데이트 내역"을 엽니다.
2. 페이지 확대를 200%로 설정하거나 CSS 확대 smoke를 재현합니다.
3. **Observe:** 대화상자가 세로 중앙 정렬로 viewport보다 커지고 상단 제목·닫기 조작이 화면 밖으로 나갈 수 있습니다.

**Code evidence:** src/styles/components.css:113-133은 place-items: center와 max-block-size: 90vh를 사용하고, 모바일에만 :165-167의 별도 높이 제한을 적용합니다.

**Recommendation:** 실제 Chrome/Safari 200%에서 먼저 재확인하십시오. 재현되면 세로 정렬을 start로 바꾸고 max-height: calc(100vh - 2rem)와 내부 스크롤, sticky header/닫기 버튼을 사용해 제목과 닫기 조작을 항상 viewport 안에 두십시오.

## What worked well

- 공개 Pages의 대표 learner path에서 제목, 업데이트 내역, 미션 시작, 오답 피드백, 재시도, 완료 기록, 교사용 보기가 오류 없이 이어졌습니다.
- 375px에서 가로 overflow가 없었고 선택지·버튼·체크박스의 최소 조작 크기 44px 계약을 지켰습니다.
- lang="ko"·lang="en", fieldset/legend, radio label, 단계 변경 heading focus, skip link, 업데이트 dialog의 Escape·Tab trap·trigger focus 복원이 구현되어 있습니다.
- reduced motion에서 pulse animation이 none이 되고 3px outline으로 대체되며, 대화 표식의 이동도 제거됩니다.
- 음성은 기본 꺼짐, native controls/autoplay 없음, 동일 origin 로컬 asset만 사용하며 이름·점수·순위·마이크·녹음 기능을 요구하지 않습니다.
- 20개 오디오 asset의 transcript/metadata/loudness/duration/edge-silence 자동 검증, privacy boundary, release artifact 검증이 통과했습니다.
- 모든 source 파일이 500줄 미만이고 production dependency audit에서 취약점이 보고되지 않았습니다.

## Automated evidence

이번 감사 시점의 로컬 게이트 결과입니다.

| Command | Result |
|---------|--------|
| npm run lint | 통과 |
| npm run typecheck | 통과 |
| npm run test:run | 20 files / 197 tests 통과 |
| npm run check:size | 통과, 500줄 초과 source 없음 |
| npm run check:privacy | 금지 capability 0건 |
| npm run check:audio | 20개 로컬 음원 검증 통과 |
| npm run test:audio-verifier | 6 tests 통과 |
| npm run test:privacy | 5 tests 통과 |
| npm run test:release-artifacts | 1 test 통과 |
| npm run build | 통과, Vite production bundle 생성 |
| npm audit --omit=dev --audit-level=moderate | 취약점 0건 |

기존 동일 공개 릴리스의 acceptance 기록에는 Chromium E2E 35/35와 6개 phase axe serious·critical 0건이 남아 있습니다. 이번 환경에서 npm run test:e2e를 다시 실행한 시도는 테스트 assertion 전에 host Chromium의 bootstrap_check_in Permission denied (1100) 및 SIGTRAP으로 종료되었습니다. 이는 앱 동작 실패로 분류하지 않았으며, 실제 학생·보조기술·사람 청취 결과로 대체하지 않습니다.

## Regression tests and follow-up verification

코드 변경은 하지 않았으므로 이번 감사에서 새 테스트를 추가하거나 통과시킨 항목은 없습니다. 다음 수정 작업에서 아래 테스트를 먼저 RED로 만들고 최소 구현 후 GREEN으로 확인하는 것을 권장합니다.

| Issue | Suggested test path | Pass condition |
|-------|---------------------|----------------|
| ISSUE-001 | tests/e2e/learner-flow.spec.ts | 375×812 첫 viewport에 추천 미션의 시작 CTA가 보이고 한 번의 click으로 observe에 도달 |
| ISSUE-002 | src/content/missions/content-integrity.test.ts | 10개 미션의 시나리오·보조 문장이 accepted option의 직접 표현/번역을 포함하지 않음 |
| ISSUE-003 | tests/e2e/navigation-recovery.spec.ts | 각 phase에서 aria-current="step", 이전/검토/복구 조작, 선택 상태 보존을 확인 |
| ISSUE-004 | tests/e2e/center-layout.spec.ts | desktop .mission-grid 1개·2열, 640px 이하 1열, 각 article 경계 확인 |
| ISSUE-005 | tests/e2e/grade-selection.spec.ts | 클릭한 학년이 aria-pressed=true이면서 텍스트·색·테두리로 구분됨 |
| ISSUE-006 | src/shared/CriticalActionButton.test.tsx | 현재 phase의 핵심 행동 하나만 pulse 또는 reduced-motion 정적 강조를 가짐 |
| ISSUE-007 | tests/e2e/copy-smoke.spec.ts | 학생 제목이 행동 문장으로 읽히고 기술 용어가 학생 본문에 단독으로 남지 않음 |
| ISSUE-008 | tests/e2e/final-record.spec.ts | 완료 화면에 "오늘 배운 것"과 "다음에 해 보기"가 교사용 보기 밖에서 노출됨 |
| ISSUE-009 | src/features/audio/useAudioPlayer.test.ts | play reject 시 안내 status와 대본 대체 경로가 노출됨 |
| ISSUE-010 | tests/e2e/zoom-geometry.spec.ts | 실제 브라우저 200%에서 dialog 제목·닫기 버튼·내부 스크롤이 viewport 안에 있음 |

## Manual acceptance still required

다음 항목은 자동 통과로 표시하지 않습니다.

- 실제 초등학생 또는 교사와 3~4학년·5~6학년 첫 방문 과업을 관찰하고, 첫 CTA를 찾는 시간과 용어 이해를 기록합니다.
- Chrome 375px에서 실제 손가락으로 모든 선택지·버튼을 눌러 간격과 fixed 업데이트 버튼의 방해 여부를 확인합니다.
- Chrome/Safari 실제 200% 확대에서 본문, 선택지, 업데이트 dialog 제목·닫기 버튼이 잘리지 않는지 확인합니다.
- macOS VoiceOver에서 한국어/영어 언어 전환, heading·radio·status 순서를 듣습니다.
- 20개 MP3를 1×로 사람이 듣고 대본 일치·명료성·부자연스러운 끊김을 기록합니다.
- 시스템 동작 줄이기 설정에서 pulse 대체 테두리와 대화 표식이 눈에 띄되 깜빡이지 않는지 확인합니다.
- 교사가 학생용 문구, 미션 난이도, 정답 단서 제거안을 수업 맥락에서 검토합니다.

## Fixes Applied

이번 요청은 개선점 감사만 수행했으며 소스 코드·설정·테스트를 수정하지 않았습니다.

| Issue | Fix Status | Commit | Files Changed |
|-------|------------|--------|---------------|
| ISSUE-001–010 | deferred for user-approved implementation | — | 없음 |

## Ship Readiness

| Metric | Value |
|--------|-------|
| Health score | 79/100 |
| Issues found | 10 |
| Fixes applied | 0 |
| Deferred | 10 issues + 7 human acceptance gates |

**PR Summary:** "QA found 10 learner-facing issues, fixed 0 because this run was report-only, health score 79/100."

**결론:** 기술적 공개 상태는 양호하지만, 초등학생에게 넓게 배포하기 전에는 ISSUE-001~003을 우선 해결하고 ISSUE-004~008의 UI·문구·마무리 경험을 보완한 뒤 실제 학생·교사·보조기술 수동 검증을 진행하는 것이 안전합니다.

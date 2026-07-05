# Handoff: 사도행전 33일 묵상 가이드 (모바일)

괴산·제주 국내선교 팀을 위한 사도행전 통독·묵상·적용 모바일 앱. 선택된 방향은 **1b — "오늘 중심 · 여정(Today + Timeline)"**.

## About the Design Files
이 번들의 파일들은 **HTML로 만든 디자인 레퍼런스**입니다 — 의도한 모양과 동작을 보여주는 프로토타입이며, 그대로 복사해 배포할 프로덕션 코드가 아닙니다. 목표는 이 디자인을 **대상 코드베이스의 기존 환경(React Native, Flutter, SwiftUI, 웹 등)에서 그 환경의 패턴과 라이브러리로 재현**하는 것입니다. 아직 코드베이스가 없다면 프로젝트에 가장 적합한 프레임워크를 골라 구현하세요.

- `TodayGuide.dc.html` — 앱 전체(홈·상세·본문 읽기 3개 화면). "DC"라는 사내 컴포넌트 포맷으로 작성됨: `class Component extends DCLogic`(React 클래스 컴포넌트와 동일한 라이프사이클) + 인라인 스타일 템플릿. **로직·상태·스타일은 여기서 그대로 읽어 옮기면 됩니다.**
- `devotional-data.js` — `window.DEVOTIONAL` 전역에 데이터 주입. 실제 앱에서는 이 객체를 JSON 파일이나 API로 바꾸세요.

## Fidelity
**High-fidelity (hifi).** 최종 색상·타이포·간격·인터랙션이 확정된 목업입니다. 대상 코드베이스의 컴포넌트로 픽셀에 가깝게 재현하세요.

## Design System
Wanted Design System 토큰을 사용합니다. 색/타이포/간격은 아래 Design Tokens 값(또는 여러분 코드베이스의 대응 토큰)을 쓰세요.
- Primary: `#3366FF` (light alias) / `#0066FF`
- 폰트: Pretendard JP (한국어 UI)

## Data Model (`window.DEVOTIONAL`)
```
{
  missionDate: "2026-08-07",           // 출발일 (D-day 기준)
  missionLabel: "괴산·제주 국내선교",
  PLAN: [ DayEntry, ... ],             // 33개
  ACTS: { "1": [{v, t}, ...], ... }    // 사도행전 28장 전문, 장별 절 배열
}

DayEntry = {
  date: "2026-07-06",   // ISO, 하루 1개
  dow: "월",            // 요일
  ch: 1,                // 해당 통독 장 (없으면 준비일/주일 묵상)
  kind: "start"|"sunday"|undefined,   // 특별일 표시
  label: "주일 묵상",   // 특별일 배지 텍스트 (ch 없을 때)
  ref: "행 1:8",        // 핵심 구절 출처
  verse: "...",         // 핵심 구절 본문
  summary: "...",       // 핵심 내용 요약
  theme: "...",         // 묵상 주제
  apply: "..."          // 오늘의 적용 포인트
}
```
데이터 원본: `사도행전 성경읽기 묵상과 적용.pdf`(묵상표) + `사도행전(개역개정) 전문.txt`(본문). 개역개정 저작권 확인 후 배포 필요.

## Screens / Views

### 1. Home (홈 — 오늘 + 33일 여정)
- **레이아웃**: 세로 스크롤. 패딩 `22px 20px 40px`. 배경 `--surface-alt`.
- **헤더 (row, space-between)**: 좌측 "사도행전 묵상"(18px/800) + 서브 "괴산·제주 국내선교"(12px, `--text-alternative`). 우측 D-day(22px/800, primary) + "출발까지"(11px). D-day = `ceil((missionDate - today)/1일)`, `D-33`/`D-DAY`/`D+n` 포맷.
- **Today Hero 카드**: 배경 primary, radius 22px, 패딩 `22px`, 그림자 `0 8px 24px rgba(51,102,255,.30)`, 흰 글자. 상단 배지("오늘의 묵상", 반투명 흰 pill) + 날짜. 제목 26px/800. 핵심구절 16px/500. 출처 12px. 하단 버튼 2개: "묵상 자세히"(흰 배경/primary 글자, flex:1) + "완료" 토글(투명/흰 테두리, 체크 아이콘). *오늘 날짜에 PLAN 항목이 없으면 다음 예정일을 "다가오는 묵상"으로 표시.*
- **진행률 카드**: 흰 배경, radius 16px, 1px `--line-subtle`. "여정 진행률" + "n / 33일". 막대 height 9px, 트랙 `--fill-soft`, 채움 primary, `width transition .5s`.
- **33일의 여정 (타임라인)**: 각 노드 = 좌측 24px 레일(세로선 2px `--line-subtle` + 20px 원형 dot) + 우측 카드. Dot 상태: 완료=primary 채움+흰 체크 / 오늘=primary+`0 0 0 4px rgba(51,102,255,.18)` 링 / 특별일=흰 배경+2px `#FF9200` 테두리 / 기본=흰 배경+2px `--line-strong`. 카드: radius 14px, 오늘이면 1.5px primary 테두리+그림자. 내용: 날짜"7/6 (월)"(12px/700) + 배지(오늘/완료/특별일) + 제목("사도행전 N장" 또는 summary, 15px/700) + 주제 1줄 말줄임(13px, `--text-alternative`).

### 2. Detail (묵상 상세)
- **탑바**: 뒤로(chevron-left) + 날짜"7월 6일 (월)"(15px/700) + 우측 여백.
- **본문(스크롤)**: 종류 배지(통독=primary tint / 특별일=orange tint, `white-space:nowrap`) → 제목 27px/800 → **핵심구절 카드**(흰 배경, radius 20px, Georgia 큰따옴표 장식, 구절 19px/600, 출처 13px/700 primary) → **핵심 내용**(라벨 12px/700 assistive + 본문 16px) → **묵상 주제 카드**(`rgba(51,102,255,.06)` 배경+`.16` 테두리, sparkle 아이콘, 17px/700) → **적용 포인트 카드**(흰 배경+테두리, flag 아이콘 `#B45309`, 16px) → 버튼 스택: "사도행전 본문 읽기"(`--text-strong` 배경) + "통독 완료 표시/완료됨" 토글.
- 모든 텍스트 `word-break:keep-all`.

### 3. Reading (본문 읽기)
- **탑바**: 뒤로 + "사도행전 N장"(또는 "사도행전 1~6장", 16px/800, nowrap).
- **본문(스크롤)**: 절 리스트. 각 행 = flex, 절번호(12px/700 primary, min-width 20px, 우측정렬) + 본문(16px/`line-height 1.78`, `word-break:keep-all`). 여러 장이면 장마다 헤더("사도행전 N장" + 구분선).
- **하단 고정 바**: "통독 완료 표시/완료됨" 토글 버튼.
- 장 매핑: `ch` 있으면 그 장. 없으면 준비일/주일은 범위 — 7/5→[1], 7/12→[1–6], 7/19→[7–12], 7/26→[13–18], 8/2→[19–24] (`READMAP` 참고).

## Interactions & Behavior
- 홈 노드/히어로 "묵상 자세히" 클릭 → Detail. Detail "본문 읽기" → Reading. 뒤로 버튼으로 역순 이동. (라우팅 대신 `state.view: 'home'|'detail'|'reading'` + `selDate`.)
- **완료 토글**: Hero·Detail·Reading 어디서든 그날 완료 상태를 켜고 끔. 진행률·타임라인 dot·배지에 즉시 반영.
- 화면 전환 fade+8px 상승 애니메이션 `.28s cubic-bezier(.16,1,.3,1)`. 버튼 press `scale(.985)`.

## State Management
- `view`: 현재 화면. `selDate`: 선택된 날짜(ISO). `done`: `{ [ISOdate]: true }` 완료 맵.
- **영속성**: `done`을 `localStorage['acts_devo_done_v1']`에 JSON 저장/복원. `storage` 이벤트로 탭 간 동기화. → 실제 앱에서는 기기 로컬 저장(AsyncStorage/UserDefaults 등)으로 대체. 팀 공유가 필요하면 서버 동기화 고려.
- D-day/오늘 판정은 디바이스 로컬 날짜 기준.

## Design Tokens
- **색**: Primary `#3366FF`(hover `#0066FF`) · 특별일/경고 오렌지 `#FF9200`, 진한 텍스트 `#B45309` · 일요일 빨강 `#E5484D`. 텍스트/라인/필은 Wanted 알파 토큰(`--text-strong/neutral/alternative/assistive`, `--line-subtle/strong`, `--fill-soft`), 표면 `--surface-base`(흰)/`--surface-alt`(옅은 회색).
- **radius**: 버튼 13–14px, 카드 14–22px, pill 99px.
- **타이포**: Pretendard JP. Display 26–27/800, 제목 15–18/700–800, 본문 16/500–600(`line-height 1.7~1.78`), 캡션 11–13. 헤드라인 `letter-spacing` 약간 음수.
- **그림자**: hero `0 8px 24px rgba(51,102,255,.30)`, 카드 `--shadow-sm`/`0 2px 10px rgba(51,102,255,.12)`.
- **간격**: 4px 스케일. 카드 패딩 14–22px.

## Assets
- 아이콘은 인라인 SVG(24×24, currentColor, rounded): book, location-pin, quote(Georgia 글리프), sparkle(별), flag, check, chevron-left. Wanted 아이콘 세트의 대응 글리프로 교체 가능.
- 이미지 없음.

## Files
- `TodayGuide.dc.html` — 앱 전체(마크업+로직).
- `devotional-data.js` — 데이터(PLAN 33일 + ACTS 28장 전문).

# DOI STUDY CAFE 화면 점검 보고서 (2026-12-17)

> **점검 대상 저장소**: `koj3898/doi-study-cafe`  
> **기준 문서**: `AGENTS.md` (5절 아이 사용자를 위한 화면 원칙 등)  
> **점검 범위**: 홈, 오늘 목표, 진도 지도, 학습 화면(수학·과학·국어), 단원 평가, 보호자 화면

---

## 1. 점검 환경 및 미완료(차단) 사항

이번 점검은 아래 두 가지 환경 제약으로 **실제 브라우저 렌더링·스크린샷 촬영**과 **대상 저장소 PR 생성**을 완료하지 못했습니다.

1. **브라우저 실행 및 스크린샷 촬영 불가**
   - `npm install` 및 `npm run dev`로 `http://localhost:3000` 서버를 기동해 모든 대상 라우트(`/`, `/dev/home/*`, `/progress`, `/learn/m.e5.frac.simplify`, `/learn/s.e5.strata.layer`, `/learn/k.e6.reflect.theme`, `/dev/unit-test`, `/dev/report`, `/dev/writing`, `/parent`)의 **HTTP 200** 응답은 확인했습니다.
   - Playwright Chromium 바이너리를 내려받았으나, 현재 컨테이너에 `libglib-2.0.so.0`, `libnss3.so`, `libgbm.so.1` 등 브라우저 실행용 공유 라이브러리가 없고 `sudo` 및 `apt` 캐시 권한이 없어 헤드리스 브라우저를 띄울 수 없었습니다.
   - 따라서 아래 표의 스크린샷 항목은 모두 미촬영 상태이며, 각 문제는 **SSR 서버 확인 + 소스 코드(`src/app/globals.css`, `src/components/**`)의 레이아웃·픽셀 치수·WCAG 색 대비 계산**에 근거해 작성했습니다.
2. **대상 저장소(`koj3898/doi-study-cafe`) PR 생성 불가**
   - 현재 작업 공간의 `origin` 원격 저장소가 `koj3898/i-jeojangso-koj3898-doi-study-cafe-neun-.git`으로 연결되어 있고 `gh` CLI도 설치되어 있지 않아, `koj3898/doi-study-cafe`에 새 브랜치를 푸시하거나 PR을 열 수 없습니다.
   - 보고서 파일만 현재 작업 공간의 `docs/reviews/antigravity-화면점검-2026-12-17.md`에 저장했습니다.

---

## 2. 점검 결과 요약

| 중요도 | 건수 | 주요 내용 |
| --- | --- | --- |
| **높음** | 6 | 모바일(`390×844`) 가로 넘침(분수 입력·슬라이더·하단 네비·진도 헤더·요일 원), 국어 지문 두 칸 스크롤 분리 부재, 주 브랜드 버튼·강조 글자 색 대비 미달(`2.59:1`~`3.14:1`) |
| **중간** | 5 | 모바일 학교급 3칸 탭·노드 시트 5단계 버튼 폭 부족, 모바일 SVG 수직선·좌표평면 글자 축소(`7~14px`), 홈 화면 모바일 스크롤 후 시작 버튼 위치, Supabase 미연결 시 `/unit-test`·`/parent` 안내만 노출 |
| **낮음** | 3 | 일부 보조 문구 `text-base`(16px) 사용(`AGENTS.md` 18px 기준 미달), 개념 지도 3열 행 끝 화살표(`→`), 학습 완료 별 버튼의 크기·상태 대비 |

---

## 3. 상세 문제 목록

### [공통 · 색 대비 & 글자 크기]

#### 1) 주 행동 버튼(`bg-brand`)과 강조 문구의 색 대비 부족
- **화면 이름**: 공통 (홈, 진도 지도, 학습 화면, 단원 평가, 보호자 로그인)
- **화면 크기**: 태블릿 가로(`1180×820`), 휴대폰(`390×844`) 공통
- **스크린샷**: 미촬영 (브라우저 공유 라이브러리 미설치)
- **근거 코드**:
  - `src/app/globals.css` (`--color-brand: #ff7a45`, `--color-brand-dark: #e5602b`, `--color-success: #1f9d55`, `--color-success-soft: #e3f8ec`, `--color-retry: #d9822b`)
  - `src/components/ui/BigButton.tsx`, `src/components/ui/StageStepper.tsx`, `src/components/ui/FeedbackBubble.tsx`, `src/components/home/ParentForms.tsx`
- **문제 및 고칠 점**:
  - `#ff7a45` 배경 위 흰 글자(`#ffffff`)의 WCAG 명암비는 **2.59:1**로, 일반 글자(4.5:1)뿐 아니라 큰·굵은 글자(3.0:1) 기준에도 미달합니다. (`--color-brand-dark` `#e5602b` 위 흰 글자도 **3.48:1**입니다.)
  - 특히 `StageStepper`의 현재 단계(`text-lg font-semibold`, 18px/600)는 4.5:1 기준 대상인데 2.59:1로 대비가 낮습니다.
  - `FeedbackBubble`의 정답 상태(`text-success` `#1f9d55` on `bg-success-soft` `#e3f8ec`)는 **3.14:1**, `LearnSession`·`WeeklyReportView`의 `text-retry`(`#d9822b` on `#ffffff`)는 **2.93:1**로 가독성이 떨어집니다.
  - **고칠 점**: 흰 글자를 쓰는 버튼 배경은 `#d44d1a` 이하(≥4.5:1)로 어둡게 하거나 글자색을 `#1f2933`으로 바꾸고, `text-success`·`text-retry` 글자용 토큰을 배경용 토큰과 분리해 명암비 4.5:1 이상을 확보하세요.
- **중요도**: **높음**

#### 2) 일부 보조 문구가 최소 글자 크기(18px)보다 작음
- **화면 이름**: 홈(`다른 개념 고르기` 목록), 홈/진도(`LevelBadge`), 학습(`NumberSetAnswer`), 보호자 글 모아 보기(`WritingListView`)
- **화면 크기**: 태블릿 가로(`1180×820`), 휴대폰(`390×844`) 공통
- **스크린샷**: 미촬영 (브라우저 공유 라이브러리 미설치)
- **근거 코드**:
  - `src/components/home/HomeScreen.tsx` L206 (`text-base` = 16px: `"배우는 중"` / `"익힘"`)
  - `src/components/rewards/LevelBadge.tsx` L26 (`text-base` = 16px: `"다음 레벨까지 N점"`)
  - `src/components/learn/AnswerInput.tsx` L330 (`text-base` = 16px: `"답이 여러 개면 쉼표(,)로 나눠 써 줘."`)
  - `src/components/learn/LearnSession.tsx` L245 (`text-base` = 16px: `"1 / N"` 문제 번호)
  - `src/components/writing/WritingListView.tsx` L26 (`text-base` = 16px: 날짜·제목 메타 줄)
- **문제 및 고칠 점**: `AGENTS.md` 5절은 본문 글자 최소 **18px**(`text-lg`)을 요구합니다. 위 위치들이 `text-base`(16px)로 지정되어 있습니다. 모두 `text-lg`(18px) 이상으로 올리세요.
- **중요도**: **낮음**

---

### [공통 내비게이션 · 과목/학교급 탭]

#### 3) 하단 이동 막대(`ChildNav`)에 `같이 도전` 탭이 추가될 때 휴대폰 화면 가로 넘침
- **화면 이름**: 홈, 진도 지도, 단원 평가 목록 등(`ChildNav`가 붙는 화면)
- **화면 크기**: 휴대폰(`390×844`)
- **스크린샷**: 미촬영 (브라우저 공유 라이브러리 미설치)
- **근거 코드**: `src/components/nav/ChildNav.tsx` L20–29 (`min-w-20` = 80px, `gap-2` = 8px, `px-4`, 줄바꿈 없음)
- **문제 및 고칠 점**:
  - 4개 항목일 때는 총 최소 폭이 `4×80 + 3×8 = 344px`로 `390px` 뷰포트(좌우 패딩 `px-4` 제외 시 358px)에 간신히 들어가지만, 친구와 함께하는 `together=true` 상태(5개 항목)에서는 최소 폭이 `5×80 + 4×8 = 432px`로 화면 폭을 초과해 가로 잘림·스크롤이 생깁니다.
  - **고칠 점**: 모바일에서는 `min-w-0 flex-1 px-1 text-base` 또는 아이콘+짧은 라벨의 유연 폭(`grid-cols-4`/`grid-cols-5`)으로 바꾸고, 라벨 텍스트가 두 줄로 깨지지 않게 `whitespace-nowrap` 및 반응형 글자 크기를 조정하세요.
- **중요도**: **높음**

#### 4) 학교급 탭(`ScopeTabs`) 3열 버튼에서 `"고등 준비 중"` 폭 부족
- **화면 이름**: 홈, 진도 지도, 단원 평가 목록
- **화면 크기**: 휴대폰(`390×844`)
- **스크린샷**: 미촬영 (브라우저 공유 라이브러리 미설치)
- **근거 코드**: `src/components/nav/ScopeTabs.tsx` L51–69 (`grid-cols-3 gap-3`, 버튼 `border-4 text-2xl`, 내부 `"준비 중"` `text-lg`)
- **문제 및 고칠 점**:
  - `main`의 `p-8`(좌우 64px)을 빼면 `390px` 화면에서 내부 폭은 `326px`입니다. 3열 그리드(`gap-3` 24px)의 한 칸 폭은 약 `100.6px`뿐인데, 가로 한 줄에 아이콘 + `고등`(24px) + `준비 중`(18px)을 `flex-wrap` 없이 배치해 글자가 두 줄로 꺾이거나 칸 안에서 좁아집니다.
  - **고칠 점**: 모바일에서는 `main` 좌우 여백을 `p-4 sm:p-8`로 줄이고, 학교급 버튼 내부는 `flex-col sm:flex-row` 또는 `text-xl sm:text-2xl`·`"준비 중"` 뱃지 아래 줄 배치로 변경하세요.
- **중요도**: **중간**

---

### [홈 & 오늘 목표]

#### 5) 휴대폰에서 추천 카드 3장 아래에 있는 주 버튼(`▶ 시작` / `▶ 이어 하기`)이 첫 화면 밖에 놓임
- **화면 이름**: 홈 & 오늘 목표 (`/`, `/dev/home/learning`, `/dev/home/review`)
- **화면 크기**: 휴대폰(`390×844`)
- **스크린샷**: 미촬영 (브라우저 공유 라이브러리 미설치)
- **근거 코드**: `src/components/home/HomeScreen.tsx` L86–219
- **문제 및 고칠 점**:
  - 태블릿(`1180×820`)에서는 추천 카드 3장이 가로 3열(`md:grid-cols-3`)로 놓여 한눈에 들어오고 바로 아래 `BigButton`(시작/이어 하기)을 눌러 다음 행동을 알기 쉽습니다.
  - 반면 휴대폰(`390×844`)에서는 `ScopeTabs` + `LevelBadge` + `TodayGoal` + 세로 1열 `min-h-56`(224px) 카드 3장 + `🔍 다른 개념 고르기` 아래에 `BigButton`이 위치해, 아이가 한참 스크롤해야 `"시작"` 버튼을 볼 수 있습니다. 게다가 카드 자체는 누르면 `"맨 앞으로"` 순서만 바뀔 뿐 학습 화면으로 이동하지 않아, 모바일 첫 화면만 보면 **"어디를 눌러 공부를 시작해야 하는지"** 바로 알기 어렵습니다.
  - **고칠 점**: 모바일에서는 선택된 첫 번째 카드 안에 `"▶ 바로 시작"` 또는 카드 상단/하단 고정 CTA를 두거나, 카드 높이를 줄여 첫 화면에서 다음 행동이 명확히 보이게 개선하세요.
- **중요도**: **중간**

---

### [진도 지도 (`/progress`)]

#### 6) 휴대폰에서 상단 헤더 버튼과 `이번 주` 요일 원이 화면을 벗어남
- **화면 이름**: 진도 지도 (`/progress`)
- **화면 크기**: 휴대폰(`390×844`)
- **스크린샷**: 미촬영 (브라우저 공유 라이브러리 미설치)
- **근거 코드**:
  - `src/components/progress/ProgressScreen.tsx` L158 (`<header className="flex items-center gap-3">`, `flex-wrap` 없음)
  - `src/components/progress/ProgressScreen.tsx` L209–217 (`<ol className="flex gap-3">` 내 7개 요일, 각 `size-11` = 44px)
- **문제 및 고칠 점**:
  - **상단 헤더**: `🗺️ 나의 진도`(text-3xl) + 듣기 버튼 + `🏆 단원 도전` + `📝 단원 평가`가 `flex-wrap` 없이 한 줄에 배치되어, `390px` 화면(내부 폭 `326px`)에서 오른쪽 버튼들이 가로로 넘칩니다.
  - **이번 주 요일 원**: 카드 내부 폭이 `278px`(`390 - 64 - 48`)인데 `size-11`(44px)×7 + `gap-3`(12px)×6 = **380px**로 카드 오른쪽 밖으로 넘칩니다.
  - **고칠 점**: 헤더에 `flex-wrap`을 넣고, 요일 목록은 `grid grid-cols-7 gap-1 sm:flex sm:gap-3` 및 모바일 `size-9 sm:size-11` 또는 가로 여백 축소로 카드 폭 안에 들어가게 수정하세요. (또한 요일 원은 비인터랙티브 표시이므로 괜찮으나 `StageDots` 등과 함께 모바일 여백 정리가 필요합니다.)
- **중요도**: **높음**

#### 7) `NodeSheet` 5단계 선택 버튼이 휴대폰에서 5열로 좁게 눌림
- **화면 이름**: 진도 지도 — 개념 상세 시트 (`NodeSheet`)
- **화면 크기**: 휴대폰(`390×844`)
- **스크린샷**: 미촬영 (브라우저 공유 라이브러리 미설치)
- **근거 코드**: `src/components/progress/ProgressScreen.tsx` L113 (`node.stages.length > 5 ? "grid-cols-3 sm:grid-cols-6" : "grid-cols-5"`)
- **문제 및 고칠 점**: 6단계(과학·국어)는 `grid-cols-3 sm:grid-cols-6`으로 반응형 처리가 되어 있으나, 5단계(수학)는 모바일에서도 `grid-cols-5`로 고정되어 한 칸 폭이 약 `59px`에 불과해 `"기본 개념"`, `"실생활"` 같은 18px 라벨이 좁게 꺾입니다. 5단계도 `grid-cols-3 sm:grid-cols-5`로 바꾸세요.
- **중요도**: **중간**

#### 8) 개념 카드 3열 그리드에서 행 끝 카드 옆에도 `→` 화살표가 붙음
- **화면 이름**: 진도 지도 (`/progress`)
- **화면 크기**: 태블릿 가로(`1180×820`)
- **스크린샷**: 미촬영 (브라우저 공유 라이브러리 미설치)
- **근거 코드**: `src/components/progress/ProgressScreen.tsx` L237, L269 (`lg:grid-cols-3` + `lg:inline` `→`)
- **문제 및 고칠 점**: 단원 내 노드가 4개 이상일 때 1행 3번째 카드 오른쪽에도 `→`가 표시되어 다음 줄로 이어지는 흐름과 어색하게 보일 수 있습니다.
- **중요도**: **낮음**

---

### [학습 화면 — 수학 (`/learn/m.e5.frac.simplify` 등)]

#### 9) 분수 입력(`FractionInput`)과 분수 막대 묶기 슬라이더(`FractionBar`)가 휴대폰에서 가로로 넘침
- **화면 이름**: 학습 화면 — 수학 (`/learn/m.e5.frac.simplify` 등)
- **화면 크기**: 휴대폰(`390×844`)
- **스크린샷**: 미촬영 (브라우저 공유 라이브러리 미설치)
- **근거 코드**:
  - `src/components/ui/FractionInput.tsx` L68 (`<div className="flex items-center gap-6">`, `flex-wrap` 없음)
  - `src/components/visual/FractionBar.tsx` L102–118 (`flex items-center gap-4` + `<input type="range" className="h-12 w-64 ...">`, `w-64` = 256px)
- **문제 및 고칠 점**:
  - **FractionInput**: `390px` 화면에서 `<main className="p-6">` + `<Card className="p-6">` 내부 유효 폭은 **294px**입니다. 숫자 키패드만 해도 `3×56 + 2×8 = 184px`이고, 분자/분모 칸(`96px`) + `gap-6`(`24px`)를 더하면 **304px**로 기본 분수부터 카드 폭을 넘깁니다. 대분수(`+80+12 = 396px`)·음수 대분수(`~456px`)는 화면 밖으로 잘립니다.
  - **FractionBar 묶기 슬라이더**: `"묶기"` + `256px` 슬라이더 + `"묶지 않음"` + `gap-4`가 한 줄에 놓여 약 `399px`로 넘칩니다.
  - **고칠 점**: `FractionInput` 바깥 래퍼에 `flex-wrap`을 적용하고, `FractionBar` 슬라이더를 `w-full max-w-64 min-w-36 flex-1` 및 `flex-wrap`으로 바꾸세요.
- **중요도**: **높음**

#### 10) 수직선(`NumberLine`)·좌표평면(`CoordPlane`) SVG 눈금 글자가 휴대폰에서 18px 미만으로 축소됨
- **화면 이름**: 학습 화면 — 수학 (`/learn/*`, `/dev/ui`)
- **화면 크기**: 휴대폰(`390×844`), 일부 태블릿(`1180×820`)
- **스크린샷**: 미촬영 (브라우저 공유 라이브러리 미설치)
- **근거 코드**:
  - `src/components/visual/NumberLine.tsx` L58, L79, L89 (`viewBox="0 0 720 110"`, `fontSize={18}` / `20`)
  - `src/components/visual/CoordPlane.tsx` L34, L130 (`FONT = 24`, `viewBox` 폭 약 512px)
- **문제 및 고칠 점**:
  - `NumberLine`은 viewBox 폭이 720이라 태블릿 2열 왼쪽 칸(내부 약 590px)에서도 약 0.82배로 줄어 글자가 **14.8~16.4px**로 보이고, 휴대폰(내부 약 294px)에서는 0.41배로 줄어 **7.3~8.2px**까지 작아집니다.
  - `CoordPlane` 역시 휴대폰에서는 약 0.57배로 축소되어 `FONT=24`가 약 **13.8px**로 보입니다.
  - **고칠 점**: `NumberLine`의 viewBox 폭을 줄이거나 `fontSize`를 키우고(예: 26~28), 좁은 모바일에서는 가로 스크롤 래퍼(`overflow-x-auto`)와 `min-w`를 두어 최소 18px 가독성을 유지하세요.
- **중요도**: **중간**

---

### [학습 화면 — 과학 (`/learn/s.e5.strata.layer` 등)]

#### 11) 과학 학습 도입·문제 화면의 단계 표시줄과 장면 컨트롤 점검 결과
- **화면 이름**: 학습 화면 — 과학 (`/learn/s.e5.strata.layer`)
- **화면 크기**: 태블릿 가로(`1180×820`), 휴대폰(`390×844`)
- **스크린샷**: 미촬영 (브라우저 공유 라이브러리 미설치)
- **근거 코드**: `src/components/visual/ScienceScene.tsx` L189–227, `src/components/ui/StageStepper.tsx` L36–69
- **확인 및 고칠 점**:
  - `ScienceScene`의 `◀`/`▶` 버튼(`min-h-12 min-w-12` = 48×48px), `ListenButton`(`size-12` = 48×48px), `svg` 반응형 폭(`w-full max-w-[640px]`)은 터치 크기와 비율 면에서 양호합니다.
  - 다만 모바일(`390×844`)에서 `StageStepper`가 6단계일 때 현재 단계 외 아이콘만 보이며 가로 스크롤(`overflow-x-auto`)이 발생하고, `svg` 내부 텍스트(`sceneMinFont(W)`)는 모바일 294px 폭에서 SVG 축소 비율에 따라 18px보다 작아질 수 있어 실제 브라우저 렌더링 시 장면별 글자 크기 재확인이 필요합니다.
- **중요도**: **중간**

---

### [학습 화면 — 국어 (`/learn/k.e6.reflect.theme`, `/learn/k.e5.explain.summary` 등)]

#### 12) 국어 지문 두 칸 화면에서 독립 스크롤이 없어 긴 지문·긴 답안 시 다른 칸이 화면 밖으로 밀림
- **화면 이름**: 학습 화면 — 국어 지문 두 칸 화면 (`/learn/k.e6.reflect.theme`, `/learn/k.e5.explain.summary`)
- **화면 크기**: 태블릿 가로(`1180×820`), 휴대폰(`390×844`)
- **스크린샷**: 미촬영 (브라우저 공유 라이브러리 미설치)
- **근거 코드**: `src/components/learn/LearnSession.tsx` L231–297, `src/components/learn/IntroBlocks.tsx` L9–38
- **문제 및 고칠 점**:
  - **태블릿 가로(`1180×820`)**: `<div className="grid flex-1 grid-cols-1 gap-6 lg:grid-cols-[55fr_45fr]">`에서 왼쪽 지문 카드와 오른쪽 문제 카드가 모두 **페이지 전체 스크롤**을 공유하고 `sticky` 또는 독립 `overflow-y-auto`가 없습니다. 7문단 지문(`k.e6.reflect.theme` 등)처럼 지문이 화면 높이(820px)보다 길어지면 아래 문단을 읽기 위해 스크롤할 때 오른쪽 문제 지시문과 입력칸이 위로 사라집니다. 반대로 오른쪽에 긴 글쓰기(`rows={8}` + 루브릭 + 힌트)가 길어지면 아래를 볼 때 왼쪽 지문 윗부분이 화면 밖으로 올라갑니다.
  - **휴대폰(`390×844`)**: 1열(`grid-cols-1`)로 쌓이는데, `IntroBlocks.tsx` L20의 문단 행이 `[번호 size-8] + [본문 flex-1] + [듣기 버튼 size-12]`의 가로 3분할이어서 카드 내부(262px) 중 본문 폭이 **약 158px**(한 줄 약 7~8글자)으로 극도로 좁아집니다. 이 때문에 지문이 매우 길어지고, 문제를 보려면 지문 전체를 지나 아래로 스크롤했다가 지문을 다시 보려면 위로 왕복해야 합니다.
  - **고칠 점**:
    1. `lg:` 이상(태블릿 가로)에서는 왼쪽 지문 칸과 오른쪽 문제 칸에 각각 `lg:max-h-[calc(100dvh-11rem)] lg:overflow-y-auto` (또는 지문 칸 `lg:sticky lg:top-4`)를 주어 **지문과 문제를 동시에 보며 각각 스크롤**할 수 있게 하세요.
    2. 모바일(`390×844`)에서는 문단 듣기 버튼을 문단 번호 옆 상단 헤더 줄로 올리거나(`flex-wrap`), 지문을 접기/펼치기·상단 고정 요약으로 전환할 수 있게 해 본문 가로 폭과 왕복 스크롤 부담을 줄이세요.
- **중요도**: **높음**

---

### [단원 평가 (`/unit-test`, `/dev/unit-test`)]

#### 13) Supabase 미연결 환경에서 `/unit-test` 확인 불가 및 결과 화면 `Level` 버튼/목록 확인
- **화면 이름**: 단원 평가 (`/unit-test`, `/dev/unit-test`)
- **화면 크기**: 태블릿 가로(`1180×820`), 휴대폰(`390×844`)
- **스크린샷**: 미촬영 (브라우저 공유 라이브러리 미설치)
- **근거 코드**:
  - `src/app/unit-test/page.tsx` L40 (`if (!isSupabaseConfigured()) return <p>로그인하면 단원 평가를 볼 수 있어요...</p>`)
  - `src/components/unit-test/UnitTestSession.tsx` L82–95 (`size-12` 번호 버튼 25개), L122–145
  - `src/components/unit-test/UnitTestResultView.tsx` L91 (`bg-brand text-white`)
- **문제 및 고칠 점**:
  - `/dev/unit-test`의 1~25번 번호 버튼(`size-12` = 48×48px), `이전`/`다음 문제`/`다 풀었어` 버튼은 터치 크기와 "푸는 중 정답 미노출 + 빨간 X 없음" 원칙을 잘 지키고 있습니다.
  - 다만 휴대폰(`390×844`)에서 25개 번호 버튼(`size-12 gap-2`)이 5줄(한 줄 5~6개)을 차지해 문제 카드가 화면 아래로 밀립니다. 모바일에서는 번호 묶음을 접을 수 있는 토글이나 가로 한 줄 스트립으로 개선하면 문제 풀이 집중도가 높아집니다.
  - 결과 화면 하단 `📝 단원 평가 목록` 버튼도 `bg-brand text-white` 명암비(2.59:1) 수정이 필요합니다.
- **중요도**: **중간**

---

### [보호자 화면 (`/parent`, `/dev/report`, `/dev/writing`, `/dev/parent-friends`, `/dev/rewards`)]

#### 14) 주간 리포트(`WeeklyReportView`) 휴대폰에서 4주 추이 SVG·헤더 여백 및 주황 경고 문구 대비
- **화면 이름**: 보호자 주간 리포트 (`/dev/report`, `/parent/report`)
- **화면 크기**: 휴대폰(`390×844`), 태블릿 가로(`1180×820`)
- **스크린샷**: 미촬영 (브라우저 공유 라이브러리 미설치)
- **근거 코드**:
  - `src/components/assess/WeeklyReportView.tsx` L50 (`<header className="flex items-center gap-3">`, `flex-wrap` 없음), L73 (`min-w-60`), L80 (`text-retry` on white = 2.93:1)
- **문제 및 고칠 점**:
  - `WeeklyReportView` 헤더에 `flex-wrap`이 없어 휴대폰(`390px`)에서 제목이 길어지면 날짜(`OO 주`)가 좁아지거나 밀립니다.
  - 레벨 하락 안내 문구(`text-retry`)의 명암비가 **2.93:1**로 낮아 흰 배경에서 읽기 어렵습니다.
  - `/parent`는 Supabase 미연결 시 안내 문구만 표시되어(`/dev/report`, `/dev/writing`, `/dev/parent-friends`, `/dev/rewards`로 개별 확인 필요), 보호자 대시보드 통합 화면도 `/dev/parent` 미리보기 경로가 있으면 화면 점검이 수월해집니다.
- **중요도**: **낮음**

#### 15) 학습 완료 별점 버튼의 터치·선택 상태 시인성 양호 (단, `OrderAnswer` 배지 크기 주의)
- **화면 이름**: 학습 완료 / 순서 맞추기 (`LearnSession.tsx`, `AnswerInput.tsx`)
- **화면 크기**: 태블릿 가로(`1180×820`), 휴대폰(`390×844`)
- **스크린샷**: 미촬영 (브라우저 공유 라이브러리 미설치)
- **근거 코드**: `src/components/learn/AnswerInput.tsx` L184 (`size-9` 번호 배지, 버튼 자체는 `min-h-12`)
- **확인 사항**: `OrderAnswer`의 전체 버튼은 `min-h-12`로 48px 이상이지만, `LearnSession.tsx` L175의 별점 버튼(`size-16`), `ListenButton`(`size-12`), `BigButton`(`min-h-16`)은 모두 48×48px 이상 기준을 충족합니다.

---

## 4. 잘 지켜진 점 (`AGENTS.md` 5절 기준)

- **부정적 표시·시간 압박 없음**: `FeedbackBubble`, `UnitTestResultView`, `StudyTimer` 모두 빨간 X나 카운트다운 대신 `"아깝다! 다시 해 볼까?"`, `🔁 다시 볼 문제`, 누적 시간(`⏱ N분`)만 표시합니다.
- **듣기 버튼 일관 배치**: 홈 인사, 안내 카드, 지문 제목·각 문단, 문제, 오개념 안내, 과학 장면 설명, 오늘의 한마디까지 `ListenButton`(48×48px)이 빠짐없이 들어가 있습니다.
- **다음 행동 명확성 (태블릿 기준)**: 학습 화면의 하단 고정 `확인` → `다음` 버튼, 홈의 첫 번째 카드 강조 + `▶ 시작` 버튼, `TestOutGate`의 2선택 구조 등 한 화면의 주 버튼이 명확합니다.

---

## 5. 다음 단계 권장

1. 브라우저 공유 라이브러리가 갖춰진 환경(로컬 macOS/Linux 또는 CI)에서 `npm run test:e2e` 및 `390×844`·`1180×820` 스크린샷 캡처를 실행해 본 보고서의 스크린샷을 채워 주세요.
2. 우선순위가 **높음**인 항목(모바일 `FractionInput`·`FractionBar`·`ChildNav`·`ProgressScreen` 가로 넘침, 국어 두 칸 독립 스크롤, `--color-brand`·`text-success`·`text-retry` 명암비)부터 수정하는 것을 권장합니다.

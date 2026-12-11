# 세션 로그 — 진행 이력 SSOT

> 최신 세션이 맨 위. 각 블록은 "무엇을 했나 / 어떤 결정을 했나 / 다음에 뭘 하면 되나"를 담는다.

## 2026-12-11 — sh-auto-trader v0.1.50 전면 갱신 및 라이브 대시보드(localhost:8765) 실화면 17장 재촬영 반영

**발단**: 사용자 — "sh-auto-trader를 좀 바꿨어. 이전에 저 프로젝트 대화 세션에서는 localhost:8765로 띄웠었는데, 너가 보고 캡처를 다시 하고 내용도 대폭 수정해서 반영하고 커밋이랑 푸시까지 해줘"

**한 일**
- **`~/sh-auto-trader` v0.1.50 읽기 전용 조사 및 라이브 대시보드(`http://localhost:8765`) 실화면 17장 재촬영(`public/images/projects/sh-auto-trader/01~17.jpg`)**:
  - `sh-auto-trader` 작업 트리를 수정하지 않고 읽기 전용으로 최신 상태(v0.1.50, PR #95까지 반영, 도메인 계약 `DOMAIN-001`~`016`, 수용 사례 `CASE-001`~`071`, 테스트 213건, Parquet 52개 325MB, 6개 벤치 398개 변형·7,530회 시드×연도 학습, 정량 분석 21건, 용어 50개·CLI 옵션 83개 사전, 4개 계좌 24시간 실시간 모의투자 `paper-run --live` 및 Windows 재부팅 자동 시작)를 조사.
  - 기존 v0.1.15 초기 셸·CLI·집계 차트 10장을 모두 교체해, 실제 Docker Compose 읽기 전용 대시보드(`sh-auto-trader-api-1` `:ro` + `sh-auto-trader-web-1` `127.0.0.1:8765`)를 Playwright Chromium(1440×960 DPR 2 + 모바일 390×844 DPR 2)으로 17장 촬영·최적화(1600×1067 JPEG q86, 총 2.8MB)해 반영:
    - 모의투자(`#/paper`) 4장: 상단 실행기 상태 4타일·4개 계좌 카드(`reference`·`u21`·`probe`·배포 계좌 `u21-d20261201`), 시작 대비 평가금액 SVG 곡선 및 날짜별 표(12/05 BTC -15.63% 급락일 `-1.00% 예산 매도`), 운영 점검 5항목 및 최근 주문, `-budget` 멱등 예산 매도 주문 및 재시작 다시 계산(2,812봉 일치) 사건 로그.
    - 강화학습 실험실(RL Lab) 12장: `i1` 성적표 상단(6개 벤치 탭·4단계 점수 읽는 법·기준 규칙 고정 줄), `i1` 성적표 `?` 인라인 용어 도움말 팝오버(`기준 규칙 대비`), 독립 확인 벤치 `i1x`(5개년 × 새 시드 23~28, `u21` +0.43 대 기준 규칙 +0.40), 4개 변형 나란히 비교(`GroupedBars` SVG + 표), 변형 상세 `i1x/u21` 상단(5타일·좋은 모델 점검·`YearDots` SVG), 연도별 점수 표 및 시장 방향별 점수 표, `i1/u21` 학습 곡선(`EvalCurves` SVG) 및 시드별 상세, 기준 변형 대비 바뀐 옵션 표, 6개년 판정 벤치 `v3` 판정 이력 161건 타임라인(`Timeline` SVG), 학습 없는 정량 분석 기록 21건 카드(`#/i1/analyses`), 용어 풀이 50개(`#/i1/glossary`), CLI 학습 옵션 83개 전수 사전.
    - 모바일 반응형 1장: 390px 폭 3화면(모의투자 헤더·타일, `probe` -1% 예산 막대 및 배포 계좌 카드, 변형 상세 학습 옵션 카드) 합성.
- **콘텐츠 SSOT 대폭 수정**:
  - `src/data/projects.ts`: `sh-auto-trader` 태그라인(`경량 강화학습 현물 자동 매매 · RL 실험실 · 24시간 모의투자`), 플랫폼(`Windows · Docker 웹 대시보드`), 소개·스택(`Docker · Nginx` 추가)·하이라이트 6종을 v0.1.50 기준으로 전면 재작성.
  - `src/data/projectDetails.ts`: `sh-auto-trader` 상세의 역할·배경 3문단·아키텍처 7항목·해결한 문제 5건·심화 섹션 3절(24시간 실시간 모의투자 M3 및 결정적 재시작 대조 / 6개 벤치 7,530회 학습 및 21건 정량 분석 / 읽기 전용 Docker 웹 대시보드 및 자체 SVG 차트 5종)·사용 흐름 5단계·AI 활용 4항목·스크린샷 17장 캡션 전면 갱신.
  - `src/data/aiWorkflow.ts`: `aiMatrix`의 `sh-auto-trader` 열(스택·디자인 계약·테스트 213건/수용 사례 71건/7,530회 학습/21건 정량 분석/모의투자 재시작 대조/읽기 전용 교차 감사) 최신화.
- **검증 및 배포**: `tsc --noEmit`, `npm run build` 정적 내보내기 통과 + 로컬 서빙 Playwright 헤드리스 Chromium 라이트/다크 × 1440px/390px 검증(가로 오버플로 0, 깨진 이미지 0, 4xx 0, 크로미움 잔존 0) 후 커밋 및 `main` 푸시(사용자 명시 요청).

## 2026-12-08 — sh-auto-trader(v0.1.15) 개인 프로젝트 추가 및 웹 대시보드·CLI·전진 분석 장부 캡처 10장 반영

**발단**: 사용자 — "지금 sh-auto-trader를 하고 있는데, 이것도 개인 프로젝트에 넣고 싶어. 저장소는 일단 비공개로 하면서 뭐 캡처를 뜰 수 있는 게 있나? 너가 내용을 잘 정리해서 커밋이랑 푸시까지 진행해주면 좋겠어"

**한 일**
- **`~/sh-auto-trader` 읽기 전용 조사 및 캡처 10장 구성(`public/images/projects/sh-auto-trader/01~10.jpg`)**:
  - `sh-auto-trader` 작업 트리를 읽기 전용으로만 접근해 현재 진행 상태(v0.1.15, 비공개 저장소 `isPrivate: true`, Python 41파일·테스트 128건·도메인 계약 `DOMAIN-001`~`015` 및 수용 사례 `CASE-001`~`056`·Parquet 43개 파일 177.3MB·전진 분석 v1~v3 누적 317회 판정 및 47개 탐색 손잡이)를 파악.
  - 스크래치 사본에서 실제 `frontend/src/App.tsx`(React 19 + `sh-design-system` 토큰 + Toss 자산 위계)를 빌드해 헤드리스 Chromium(2x DPR)으로 ① 기본 상태(`모의투자 대기 · Spot Only`)와 ② `긴급 정지(Kill Switch)` 발동 상태를 촬영하고, ③ FastAPI 제어 서버 `/api/health` 및 단일 포트 정적 마운트 OpenAPI 화면, ④ 다중 거래소·거시 데이터(`fetch`·`fetch-fx`·`validate`, 업비트 BTC 5분봉 93.7만 행 포함) 무결성 검증 출력, ⑤ 단일 실험 Train/Val/Test 백테스트·다중 시나리오 평가 및 Test 2회차 조회 거부 가드(`DOMAIN-004`·`013`), ⑥ 전진 분석 v3 6개년(2021~2026) 챔피언(`v2-champion` → `g1.envs=16` 및 새 시드 13~18 독립 재검증 `+2.36`, 최악 `-3.83%`) 리포트, ⑦ 2레인 무인 자동 탐색기(`walk-forward-queue --explore`, 조기 탈락 `stopped_early` 및 2단계 근소 패배 자동 조합) 실행 로그, ⑧ 크로스플랫폼 통합 검증(`scripts/verify.py`, 128건 테스트·Ruff·토큰 위생 검사) 화면, ⑨·⑩ 실제 전진 분석 장부(`champion.json`·`fold_summary.json`·`eval_history`·`search_space.json`) 집계 시각화 리포트 2종까지 총 10장을 1600px JPEG로 최적화 반영.
- **콘텐츠 SSOT 갱신**:
  - `src/data/projects.ts`: `sh-auto-trader` 카드 최상단 추가(`featured: true`, `domain: "AI"`, `platforms: "Windows · 웹 대시보드"`, `period: "2026.12 ~"`).
  - `src/data/projectDetails.ts`: `sh-auto-trader` 상세 항목 추가(`privateRepo: true`, 비공개 개발 및 실계좌 주문 잠금 안내). 배경 3문단·아키텍처 7항목·해결한 문제 5건(보상 v1 항상 현금 수렴 → 비대칭 종료 보상 v3, 단일 구간 과적합 및 미래 누수 → Train 전용 정규화·Test 1회 가드·6년 전진 분석, 시드 운 오채택 → 이중 시드 재검증 및 47개 손잡이 2레인 무인 탐색기 317회 판정, 손절 학습 역효과 → 선택·채점 전용 오버레이 분리 및 일일 1% 손실 예산·-3%·원금 -20% 3중 안전망, 저사양 Windows 예산 및 학습 레인 보호 → CPU PyTorch·단일 포트 서빙·메인/검증 클론 분리)·심화 섹션 3절·사용 흐름 5단계·AI 활용 4항목·스크린샷 10장 캡션 수록.
  - `src/data/aiWorkflow.ts` & `src/app/(main)/ai-workflow/page.tsx` & `src/data/techStack.ts`: 하네스 적용 프로젝트 19개·ADR 99건(18개 프로젝트) 동기화, `aiMatrix`에 `sh-auto-trader` 열 추가, `aiAsProduct`에 오프라인 `claude -p` 학습 코치 역할 분리 추가, `techStack.ts`에 `PyTorch · Stable-Baselines3 (강화학습)` 추가.
- **검증 및 배포**: `npm run build` 정적 내보내기 통과 + 로컬 서빙 헤드리스 Chromium 라이트/다크·데스크톱(1440px)/모바일(390px) 검증(가로 오버플로 0, 깨진 이미지 0, 4xx 0) 후 커밋 및 `main` 푸시(사용자 명시 요청).

## 2026-11-26 — sh-messenger(v0.4.2) · 무림 방치록(v0.5.6) 내용 업데이트 및 최신 스크린샷 재촬영 반영

**발단**: 사용자 — "내가 sh-messenger 변경 사항이 좀 많아. 그와 관련되어서 개인 포트폴리오에 내용도 업데이트 해야할 거 같거든. 너가 업데이트좀 해줄래? 그리고 무림방치록도 업데이트한 게 많아서 그것도 해줘야 해. 스크린샷들을 다시 찍어 업데이트 하고 내용도 업데이트 해야할 거야. 무림 방치록 같은 경우엔 기존 요괴사냥꾼 키우기 내용이 빠져있긴 했는데, 그게 서비스 종료되어서 개인적으로 즐기고 싶어서 리버스 엔지니어링, 역컴파일 해서 개인 취미로 한다는 정도만 추가해줘도 될 거 같아", "그리고 커밋이랑 푸시까지도 바로 해서 사이트 갱신까지 진행해줘"

**한 일**
- **`sh-messenger` v0.3.7 → v0.4.2 전면 갱신 및 데스크톱·모바일 PWA 스크린샷 35장 재촬영(`public/images/projects/sh-messenger/01~35.jpg`)**:
  - `xvfb-run` 위에서 실제 Electron 앱 2대와 모바일 PWA(390×844, DPR 2)를 구동해 최신 화면 35장 캡처 후 최적화 반영.
  - 웹·모바일 PWA(`https://messenger.coolmarvel.com/app/`, 아이폰 홈 화면 추가·iOS 16.4+ 백그라운드 Web Push·안드로이드 앱 설치), PC 1대 + 웹·모바일 1대 동시 로그인, 양측 AES-256-GCM 전면 암호화(서버 DB `enc:v1:` · 데스크톱 SQLite/SHME01 스트리밍 · 웹 IndexedDB 비추출 키), 반년(180일) 보관 및 온디맨드 미디어(`문서/SH Messenger Files`), 프로필 해시 캐시, `@멘션`·예약 메시지·조용히 보내기·스포 방지·15줄 긴 글 접기, 대화창 열기 1.0초→0.33초 단축, Pretendard 내장, 기본 실루엣 및 2·3·4분할 콜라주/채팅방 사진 지정, 무인 자동 업데이트, Windows 설치 파일 `v0.4.2` 링크 및 라이브 접속 링크 반영. 기존 `"아직 없는 것: 모바일"` 절은 `"웹 · 모바일 앱(PWA)"` 절로 교체.
- **`무림 방치록(murim-idle)` v0.4.0 → v0.5.6 갱신, 원작 복원 배경 명시, 스크린샷 47장 구성(`public/images/projects/murim-idle/01~47.jpg`)**:
  - 서비스 종료된 모바일 게임 `'요괴사냥꾼 키우기'`를 개인적으로 계속 즐기고 싶어 리버스 엔지니어링·역컴파일해 개인 취미로 복원·운영 중이라는 배경을 카드(`projects.ts`)와 상세(`projectDetails.ts` 배경·접속 안내)에 추가하고, 취미 복원작 성격에 맞춰 설치 파일 비공개 정책 명시.
  - 화면 노출 없는 Unity `-batchmode` 오프스크린 캡처(`murim-c72` 개발 빌드만 사용)와 로컬 임시 서버 + Playwright headless 캡처로 갈필 붓글씨 타이틀 로고·중앙 로그인 창·단일 `[업데이트]` 팝업·사냥터 전투·25개 전체 메뉴·기본무공 5종 최대(합 66,500) 백금화 각성 확인 및 수련 창·Spine 466장 PMA 알파 보정 외형 창·요괴지옥 어려움 및 삼천세계 업적·문파 창·로그아웃 분리 설정 창·Esc 종료 확인 팝업·개편된 `/admin` 5종(다중 체크박스 유저 목록·한글 큰 수 유저 상세 및 진행 초기화·다중 유저 칩/709개 보상 검색/단위 선택 우편·사냥 기록·관리 감사 로그) 반영.
  - NSIS 설치기 + 44KB 단독 차등 업데이터(`MurimUpdater.exe`, `/client` 내용 주소 저장소), 즉시 스테이지 전환(90ms→1~3ms), 후반 사냥 핫패스 최적화(FPS 42.5→51.1), 서버 209개 처리기 자동 등록 및 순수 규칙 처리기 166개 `SAVEPOINT` 생략, 테스트 1,745개 반영.
- **`src/data/aiWorkflow.ts` 갱신**: 총 ADR `93건` → `97건 (17개 프로젝트)`(`sh-messenger` 12건, `murim-idle` 8건) 및 `aiMatrix` 스택·테스트 수치 동기화.
- **검증 및 배포**: `npm run build` 정적 내보내기 통과 + 로컬 서빙 Playwright 라이트/다크·데스크톱/모바일 검증 후 커밋 및 `main` 푸시(사용자 명시 요청).

## 2026-11-18 — 무림 방치록(murim-idle) 개인 프로젝트 추가 및 헤드리스 캡처 40장 반영

**발단**: 사용자 — "내가 murim-idle 프로젝트도 했는데, 이것도 개인 프로젝트에 추가해줄 수 있어? 화면은 보이지 않게 캡처 할 수 있지? 모든 컨텐츠를 다 캡처할 수는 없지만 어떤 컨텐츠가 구현되어 있고, 어떤 재화가 있는지 이런 것들도 다 작성해줘. 뭘 벤치마킹 했는지는 굳이 명시하지 않아도 돼", "실행기는 일단 아직 0.4.0이라 1.0.0으로 업데이트할 때까지는 배포하지 않을 거야. 올리지 않아도 돼"

**한 일**
- **화면 노출 없는 헤드리스 캡처 40장 구성(`public/images/projects/murim-idle/01~40.jpg`)**:
  - Unity `-batchmode` 오프스크린 렌더 캡처본과 로컬 임시 서버(`127.0.0.1:5093`) + Playwright headless Chromium 캡처로 데스크톱 창을 띄우지 않고 인게임 36장 + 웹 운영 관리 콘솔(`/admin`) 4장(합계 40장)을 JPEG 최적화 반영.
  - 타이틀·튜토리얼·3단 발판 사냥터 전투·25개 전체 메뉴 그리드·수련 5탭(기본/특수/비급/명상/혈자리·베기 상세)·기술 72종·가방(무기/환수)·외형·상점 및 100회 소환·요괴 사냥 허브·한계돌파(영혼의 숲/도깨비 대장간/백귀야행/부처님전/왕의 시련)·보스도전(12요괴전/구미호전/사흉수/거대 보스 패턴)·삼천세계(12개 지역 목록 및 요괴지옥)·귀살 현상수배·십만대산 천마 실시간 멀티·문파 대산군 대기실 및 토벌 결과·문파 창·랭킹 창·특수 성장(봉인검)·웹 운영 콘솔(`/admin` 유저 상세/우편 보내기/사냥 기록/관리 감사 기록) 수록.
- **콘텐츠 SSOT 갱신**:
  - `src/data/projects.ts`: `murim-idle`("무림 방치록") 카드 최상단 추가(`featured: true`, `domain: "데스크톱"`, `platforms: "Windows · macOS"`, `period: "2026.10 ~"`).
  - `src/data/projectDetails.ts`: `murim-idle` 상세 항목 추가(`privateRepo: true`, 실행기 v0.4.0은 v1.0.0 업데이트 시점에 공개 배포 예정임을 안내). 배경·아키텍처·해결한 문제 5건(C# 공유 규칙 엔진 `Murim.Rules`와 Roslyn `int_cast_audit` 기반 부동소수점 포화 캐스팅 일치, 기기 선반영 + 서버 권위 이원화 및 `StateCopy`/`xmin` 캐시 최적화, 53개 HUD 창 `MurimWindowPrewarm`/`MurimSliced` 100ms 이내 반응, 한글 PC명 환경 `ClientWebSocket` 우회 및 SignalR `RoomHub`/`PartyLedger` 실시간 멀티, Lightsail 256MB 컨테이너 Workstation GC 튜닝 및 `/admin` 내장)과 심화 섹션 4절(사냥터·수련·기술·장비·특수 성장 10종, 한계돌파 23종·보스도전 15종·삼천세계 12지역·실시간 멀티·문파·시즌 컨텐츠 전수 목록, 100여 종 재화 경제 루프, 서버 권위 검증 및 `/admin` 운영 콘솔) 작성.
  - `src/data/aiWorkflow.ts`: 하네스 적용 프로젝트 18개·ADR 93건(17개 프로젝트) 갱신 및 `aiMatrix`에 `murim-idle` 열 추가.
- **검증**: `npm run build` 정적 내보내기(37개 페이지) 통과 + 로컬 서빙 후 Playwright headless로 `/`, `/projects/`, `/projects/murim-idle/`, `/ai-workflow/` × 1440px/390px × 라이트/다크 16개 조합 검증(가로 오버플로 0, 4xx 0, 깨진 이미지 0).

## 2026-11-12 — sh e-Consent 개인 프로젝트 공개 복원(주석 해제) 및 v0.2.14 UI/UX 갱신 (스크린샷 28장)

**발단**: 사용자 — "sh-econsent를 업데이트했거든? ui나 이런 거를 다시 캡처해야 해. 로컬로 해서 캡처해도 되니까 너가 직접 실행하든 아니면 그려서 캡처하든 해서 이전에 우리가 가려놓았던 부분에 개인 프로젝트 내용을 갱신해줘. 캡처본은 많으면 많을수록 좋을 거 같아. 그리고 나서 주석 해제해줘."

**한 일**
- **스크린샷 28장 재촬영 및 신규 생성** — Avalonia Headless + Skia 렌더러와 실제 `ShEconsent.App.Tests` 렌더 테스트를 확장하여, v0.2.14 최신 UI/UX 화면 28장을 캡처 후 `public/images/projects/sh-econsent/`에 고해상도(1600px/880px/800px) 최적화 JPEG로 반영:
  1. 로그인 (v0.2.14, sh-design-system 28px 커스텀 타이틀바, ID 기억 체크박스)
  2. 로그인 검증 오류 안내
  3. 서버 설정 모달 (다중 서버 프로필 관리)
  4. 동의서 작성 메인 (환자 외래/입원/수술/임시저장 서브탭, 2행 필터, 서식 연결선 트리, 3개 그룹 동의서 작업 제어판)
  5. 진단명 칼럼 헤더 더블클릭 우측 자동 확장 및 좌우 가로 스크롤
  6. 서식 키워드('마취') 실시간 검색 트리 필터링
  7. 파일 메뉴 (환자 조회, 임시저장 Ctrl+S, 작성완료 Ctrl+Enter, 내보내기 4종)
  8. 서식 열림 (환자 정보 자동 바인딩 및 체크/라디오 입력, 남은 필수 1)
  9. 필수 입력 누락 상태 작성완료 시도 및 하단 경고
  10. 필수 항목 누락 경고 대화상자
  11. 선택 목록(대리인 관계) 드롭다운 팝업
  12. 한국어 달력(Calendar) 팝업 (7열 격자 꽉 찬 레이아웃)
  13. 서명 패드 (벡터 서명 필기)
  14. 펜 주석 (형광펜 밑줄 및 빨간 펜 표시)
  15. 펜 주석 설정 모달 (프리셋 6종, 색상, 투명도, 두께pt)
  16. 지우개 모드
  17. 도구 메뉴
  18. 환자용 듀얼 모니터 화면 (보조 모니터 전체화면, 실시간 펜 동기화, 터치 도구모음)
  19. 2쪽 서식 작성 및 서명
  20. 임시저장 완료 (revision 단위 보관)
  21. 작성완료 확인 대화상자
  22. 작성완료 확정 (서버 재검증 통과 후 읽기 전용 잠금)
  23. 완료본 출력 1쪽 (엔진 렌더)
  24. 완료본 출력 2쪽 (서명 획 박제)
  25. 작성현황 탭 (진행/완료 목록, 이어쓰기, 서명 PDF/감사보고서/JSON 내보내기)
  26. 서식 관리 탭 (관리자 서버 게시 서식 버전 관리 및 폐기)
  27. 보기 메뉴 (F11 듀얼 뷰어, 페이지 내비게이션 단축키)
  28. 프로그램 정보 대화상자 (v0.2.14 저작권 정보)
- **주석 해제 및 콘텐츠 갱신**:
  - `src/data/projects.ts`: 카드 주석 해제, 기간 `2026.08 ~ 2026.11`, v0.2.14 최신 개선사항(sh-design-system v0.1.2 그레이 스킨, 28px 프레임리스 타이틀바, 진단명 더블클릭 우측 자동 확장, 3개 그룹 작업 제어판) 및 스택(`sh-design-system`) 추가, 테스트 수치 151건 반영.
  - `src/data/projectDetails.ts`: 상세 블록 주석 해제, 해결한 문제 6건(현장 실기 체크박스 시인성·칼럼 자동 확장·달력 격자 개선 포함), 아키텍처 설명 보강, 스크린샷 28장 상세 캡션 매핑.
- **검증**: `bun run build` 통과 — Next.js 16.2.10 (Turbopack) 36개 정적 페이지(`/projects/sh-econsent` 포함) 생성 완료, TS 오류 0, HTML 내 이미지 28종 렌더 확인.

## 2026-11-11 — sh e-Consent 개인 프로젝트 비공개 처리(주석)

**발단**: 사용자 — "개인 프로젝트에서 sh e-Consent 는 일단 주석으로 가려 달라. 노출되지 않게, 경로로도 못 들어가게."

**한 일**
- `src/data/projects.ts` 의 카드 항목과 `src/data/projectDetails.ts` 의 상세 항목을 블록 주석(`/* ... */`)으로 감쌈. 삭제가 아니라 주석이라 다시 노출하려면 주석만 풀면 된다.
- `generateStaticParams` 가 `projects` 배열에서 slug 를 만들기 때문에 `/projects/sh-econsent/` 는 더 이상 생성되지 않음(로컬 서빙 404 확인, sitemap 에도 없음).
  홈 대표 프로젝트(featured 앞 4개)는 video-editor·design-system·form-designer 와 그다음 featured 항목으로 바뀜.
- 검증: tsc 0, build 통과, Playwright `/`·`/projects/` × 라이트/다크 × 1440/390 overflow 0, sh-econsent 로 가는 링크 0. 종료 후 chrome-headless-shell 잔존 0.

**남겨 둔 것(사용자 판단 필요)**
- 다른 프로젝트 글 속 이름 언급은 그대로 둠: sh-form-designer 카드·상세("sh e-Consent를 만들다 보니…", 서버 연동 설명), sh-design-system 설명, AI 워크플로우 매트릭스의 sh-econsent 열("17개 프로젝트"). 링크는 아님.
- 스크린샷 `public/images/projects/sh-econsent/` 와 포트폴리오 레포 릴리스 `sh-econsent-v0.2.11` 은 남아 있어 주소를 알면 직접 열 수 있다.

**함정**: CLAUDE.md 에 적힌 크로미움 `chromium_headless_shell-1237` 은 지금 없음. 설치돼 있는 것은 1234·1254(1234 로 실행).

## 2026-10-16 — 개인 프로젝트에 "해결한 문제" 절 추가 + sh-video-editor·sh-design-system 추가(공개 전환·릴리스·Vercel 쇼케이스)

**발단**: 사용자 — "sh-video-editor(작업 중)와 sh-design-system 을 개인 프로젝트로 추가하고 스크린샷·인스톨러를 기재해 달라. 쇼케이스는 Vercel 로.
개인 프로젝트 글에 무엇을 만들었는지뿐 아니라 어떤 문제를 해결했는지도 넣고 싶다." 질문 답변: 카드 한 줄 + 상세 별도 절, 개인 14건 전부, Vercel 바로 배포,
"sh-video-editor 도 public 으로 바꾸면서 release 도 같이 올려 달라".

**한 일**
- **스키마·UI** — `Project.problem`(카드 "해결한 문제" 한 줄, oneLiner 아래 안쪽 블록) · `ProjectDetail.problems[]`(problem / approach / result). 상세는 "핵심 성과" 다음·아키텍처 앞에
  "해결한 문제" 카드(번호 원 + 문제 15/600, 접근·결과 라벨, ≥1280 2열). 안쪽 블록은 AI 워크플로우 페이지와 같은 `bg-canvas dark:bg-surface-2`. DESIGN.md §4 에 "Problem block" 계약 추가.
- **글** — 개인 프로젝트 14건 모두 problem 1문장 + problems 3~5건(제품이 푼 문제 + 기술 트러블슈팅을 섞음). 서브에이전트 5개가 각 레포 brief·ADR·session-log·changelog 를 근거로 JSON 을 쓰고 스크립트로 병합.
  병합 스크립트는 scratchpad 1회용(problems 가 있으면 교체하는 방식이라 재실행 가능했음, 레포에 없음).
- **사실 정정**(에이전트가 레포 문서와 대조해 찾음) — sh-form-designer 성능(1,155개·수 ms → 큰 서식 205ms 에서 25ms, 작은 서식 167ms 에서 22ms), sh-compositor Rust 채택 기준(가우시안 블러는 1.3~1.7배로 채택),
  sh-messenger(클라이언트는 차등 다운로드를 끔, 브라우저 E2E 36건), sh-web-editor(공개 페이지 Vercel 이전, 정적 파일 4개), dicom-studio(설정 화면 미구현이라 "설정값으로 두도록 설계"), sh-ip-scanner(SendARP 미구현).
- **sh-video-editor**(v0.1.10, 개발 중, 2026.10 ~) — 이력 전체에서 토큰·키·내부 IP 스캔(0건) 후 **public 전환**, 그 레포에 `v0.1.10` prerelease + `SH-Video-Editor-Setup-0.1.10.exe`(122.7MB, Range 206 확인).
  스크린샷 18장: WSLg 실물 창 + Playwright `_electron`(새 user-data-dir 필수, setContentSize 1440×900, DPR 2). 데모 영상 버튼으로 만든 편집본(전환·제목 키프레임·자막·음악 덕킹·필터·속도 곡선·PIP·스티커) + 실제 1080p 내보내기.
- **sh-design-system**(v0.1.2, public) — 쇼케이스를 Vercel 에 배포: https://sh-design-system.vercel.app (그 레포에 `vercel.json`·`.vercelignore`·`deploy:site` 커밋, 푸시는 사용자). `/docs/`·`package.json` 404 확인.
  같은 날 후속: 쇼케이스를 루트(`/`)에서 바로 열리게 바꿈(빌드가 showcase 파일을 site 루트로 복사, 예전 `/showcase/` 주소는 308 로 루트로). `../dist` 같은 상대경로는 루트에서 그대로 풀린다.
  스크린샷 14장: 배포 주소를 Playwright 로. **WSL 에 맑은 고딕이 없어** `FONTCONFIG_FILE` 로 `/mnt/c/Windows/Fonts` 를 붙인 임시 fonts.conf 로 재촬영(설치 없음). 굴림(.ttc 비트맵)은 그래도 빈칸이라 타이포그래피 컷에서 그 행만 잘라냄.
- **AI 워크플로우** — 매트릭스 17열(두 열 추가), "17개 프로젝트", ADR 86건(16개 프로젝트). 홈 대표 프로젝트 앞 4개가 video-editor·design-system·econsent·form-designer 로 바뀜.
- **검증** — tsc 0, build 통과, Playwright 29페이지 × 라이트/다크 × 1440/390 = 116 조합 overflow 0·4xx 0·깨진 이미지 0. 종료 후 chrome-headless-shell(1234) 잔존 0.

**발견(앱 결함, 포트폴리오 밖 · sh-video-editor 0.1.10)** — 자막 큐가 내보낸 MP4 에 들어가지 않음(9초·21초 프레임 확인, SRT 도 안 생김) · 타임라인 오디오 페이드 블록에 엔진 id "const..." 노출 ·
소리 크기 맞추기 후 "+0.8506784821410047 dB" 반올림 없음 · 스티커 미디어 이름이 타임스탬프 · 생성 음악이 데모 영상과 같은 이름 · 필터 썸네일이 이전 클립 프레임과 섞임 ·
키프레임 축소 중에도 선택 상자가 100% · 잠긴 트랙 오류 문구에 영어 섞임 · 템플릿 저장 알림 없음. sh-design-system 쪽은 없음.

**절차·함정**
- `pgrep chrome-headless-shell` 에 다른 세션(sh-video-editor-wt perf-audit 의 Playwright, chromium 1248)이 잡힌다. 내 것은 버전 경로(1234)로 구분해 확인.
- `out/projects/<slug>/` 는 폴더(trailingSlash)라 QA 스크립트는 디렉터리 목록으로 slug 를 모은다.

## 2026-10-13 — 전수 검수(줄표 제거) + 프로젝트 이름 3단 표기 + PDF 두 프로젝트 재촬영·갱신 + 2.0.0 설치 파일 교체 + 개인 프로젝트 종료일

**발단**: 사용자 — "pdf-editor·pdf-editor-live 를 업데이트했다(Rust 엔진, 구조 변경). 스크린샷을 다 새로 찍고 이전 건 지워라. — 는 쓰지 마라.
/projects 카드는 '이름 / 설명 / OS' 세 줄, 상세는 한 줄. 홈·경력·프로젝트·AI 워크플로우 전수 검수. 내 시선으로. 커밋·배포까지."
작업 중 추가 지시 두 가지: "기존에 올라가 있는 인스톨러도 2.0.0 으로 교체", "개인 프로젝트에 종료 날짜도 기입".

**한 일**
- **이름 스키마** — `Project` 에 `tagline?`·`platforms?` 추가, `name` 의 "X — Y (OS)" 를 분리. 카드(`ProjectCard`)는 이름 / tagline(15px 600 body) / platforms(13px muted) 세 줄,
  상세 h1 은 이름 + tagline(body) + (platforms)(muted) 한 줄, 메타 title 은 "이름 · tagline". DICOM Studio·sh DICOM Studio·sh IP Scanner 에 platforms "Windows" 추가.
- **전수 검수(서브에이전트)** — `src/data` 와 화면 문자열의 `—` 를 문장 단위로 다시 씀(캡션은 "X: Y", 매트릭스 빈칸 "없음"). 산문 속 텍스트 화살표는 말로("134초에서 0.07초로"), 파이프라인·상태머신 표기만 유지.
  사실 수정: file-converter HEIC·TIFF·AVIF 는 출력이 아니라 입력, sh-dicom-studio 교재 제목, 스킬 칩 "RestAPI"→"REST API". 하네스 내부(훅 이름·CLAUDE.md·handoff·feedback 폴더 경로)와 작업량 통계 제거.
- **개인 프로젝트 기간** — 12건 모두 "시작 ~ 종료"(종료 = 각 레포 마지막 실작업 월: dicom 계열 3건은 10-08 설정 커밋을 제외하고 session-log 기준).
- **PDF Editor(1.x, v1.7.2)** — `out/` 재빌드 후 WSLg + Playwright `_electron`(1440×900, DPR 2)으로 20컷: 시작·편집기·텍스트 추가(서체 목록)·텍스트 수정·형광펜/연필·지우개·도형/표시·스탬프 창/배치·서명 창/배치·노트·링크·워터마크·두 쪽 보기·페이지 관리·검색·스킨 4종 띠·완료·영어 UI.
  예제 문서는 가상의 "시설 개선 계획서"(scratchpad 에서 HTML→PDF). 글은 "1.x 를 v1.7.2 까지, 2.0.0 부터 Live 저장소로 흡수" 이야기로 다시 씀.
- **PDF Editor Live** — 웹 15컷(로컬 스택 8080: 첫 화면·로그인 후 첫 화면·기능 메뉴·에디터·완료·형식·전송 창·합치기·나누기·압축·요금제·내 정보·관리자·모바일 2) + 데스크톱 2.0.0 7컷(에디터·한글 검색·서체 목록·글자 수정·자르기·페이지 메뉴·암호 PDF).
  로그인·가입 화면은 로컬 전용 "Mock로 계속하기" 버튼이 보여 운영과 달라 제외. 글은 Rust 엔진(hayro·lopdf, 5단계 교체, 동등성 비교, 워커 재오픈, 64MB 저장 버그), 데스크톱 흡수, 최신 수치(테이블 12·마이그레이션 11·라우트 57·50MB·RSS 37MiB·테스트 57/38/36/120)로 갱신. "데스크톱 원본 저장소" GitHub 링크 제거(비공개 라벨이 저장소 자리).
- **AI 워크플로우 매트릭스** — live 열: 스택 Rust/WASM, Hooks 5종, 디자인 계약 클래식 UI, ADR 1→5건, 테스트 최신 수치. pdf-editor 열 디자인 계약. ADR 합계 74→78, Record·Design 축 문장 갱신.
- **설치 파일 2.0.0 교체** — 사용자 지시로 `gh release create pdf-editor-v2.0.0`(포트폴리오 레포, `PDF-Editor-Setup-2.0.0.exe` 195MB, Range 206 확인). pdf-editor·pdf-editor-live 두 상세의 Windows 링크를 2.0.0 으로.
  macOS 는 2.0.0 빌드가 없어 v1.5.2 DMG 링크를 유지.
- **검증** — tsc 0, build 통과, Playwright 27페이지 × 라이트/다크 × 1440/390 = 108 조합 overflow 0·4xx 0·깨진 이미지 0. 종료 후 chrome-headless-shell·electron 잔존 0.

**발견(앱 결함, 포트폴리오 밖)** — PDF Editor 1.7.2 의 문서 검색이 이 예제 PDF(Chromium 출력, 한글)에서 한글 검색어를 못 찾음("LED" 는 3건, "공사" 는 결과 없음). pdftotext 와 2.0.0(Rust 엔진)은 같은 파일에서 "공사" 9건을 찾음. 1.x 는 동결이라 기록만.

**절차·함정**
- Electron 창은 WSLg 디스플레이(960×540 논리)에 막혀 처음에 980×640 으로 뜸 → 로드 후 `BrowserWindow.setContentSize(1440, 900)` 하면 DPR 2 로 2880×1800 캡처가 된다.
- 파일 열기는 main 에서 `dialog.showOpenDialog` 를 스텁해 "PDF 파일 선택" 버튼을 그대로 누름(드롭 이벤트 불필요).
- pdf-editor-live 로컬 관리자 계정(`e2e-admin@test.local`)은 비밀번호 `Admin1234!`(e2e admin.spec) 이고 언어가 영어로 저장돼 있어 로그인 후 언어를 한국어로 바꿔야 함. 비로그인 페이지는 localStorage `lang=ko` 를 initScript 로.
- `pkill -f <패턴>` 은 명령줄이 자기 자신과 매치돼 셸이 죽는다 → `pgrep -f "[p]attern"` 형태로.

## 2026-10-08 (2차) — 링크 순서 규칙 코드화 + 홈·경력·회사 프로젝트·AI 워크플로우까지 1인칭 다듬기

**발단**: 사용자 — "어떤 건 인스톨러 옆에 저장소, 어떤 건 저장소 옆에 인스톨러. 규칙을 정하자: 저장소가 있으면 맨 왼쪽, 없으면 인스톨러(윈도우, 맥 순서). 그리고 프로젝트만 말고 홈~AI 워크플로우까지 전체적으로 한 번 더 다듬어라."

**한 일**
- **링크 순서 규칙** — `src/lib/links.ts` 신설(`isDownload`·`isRepo`·`linkRank`·`sortLinks`). 등급: 저장소(0) → Windows(1) → macOS Intel(2) → macOS Apple Silicon(3) → 기타 다운로드(PDF, 4) → 접속(5), 같은 등급은 데이터 순서 유지.
  카드(`ProjectCard.projectLinks`)와 상세(`[slug]/page.tsx`) 양쪽이 이 정렬을 쓰고, 비공개 라벨(`PrivateRepoLabel`)도 저장소 자리라 **맨 왼쪽**으로 옮김(카드 하단 행·상세 헤더 둘 다).
  `isDownload` 는 ProjectCard 에서 re-export 해 기존 import 호환. 데이터(`projectDetails.ts` links)도 같은 규칙으로 재정렬하고 라벨 통일: "GitHub 저장소" / "Windows 설치 파일 (vX)" / "macOS 설치 파일 (vX, Intel|Apple Silicon)".
- **회사 프로젝트 11건** 카드·상세를 개인 프로젝트와 같은 1인칭 원칙으로 재작성(ADR 번호 인용 제거, role 을 문장으로). 상세 헤더의 "담당 — " 접두 제거(role 이 문장이라), AI 카드 제목 "AI(Claude Code) 활용" → "Claude Code와 일한 방식".
- **경력 페이지**(`experience.ts`) — 설명·상세 업무를 명사형 이력서 문체에서 "~했습니다" 문장으로. 사실·수치는 그대로.
- **AI 워크플로우**(`aiWorkflow.ts`) — intro 3문단과 여섯 축 설명을 "왜 이렇게 하는지" 1인칭으로 다시 씀(도구 목록 나열 → 동기 + 구체 예). 매트릭스는 값 하나만 수정(`ADR-0007` 인용 제거). aiAsProduct 에 개인 프로젝트의 온디바이스 AI·MCP 서버 한 문장 추가.
- **홈**(`profile.summary`) 세 문단 다듬기(C#/.NET·Electron 데스크톱 언급 추가), 대표 프로젝트 desc(현재 featured 4개가 전부 개인 앱이라 "최근에 만든 것부터…"로), 경력 페이지 desc·숙련도 desc, AI 워크플로우 metadata "10개" → "15개", 프로젝트 목록 metadata 줄표 제거.
- **검증** — tsc 0, build 통과, Playwright 27페이지(홈·경력·목록·AI 워크플로우 + 상세 23) × 라이트/다크 × 1440/390 = 108 조합 overflow 0·4xx 0·깨진 이미지 0. pdf-editor 상세 헤더에서 GitHub → Windows → macOS Intel → macOS Apple Silicon → 웹 버전 순서를 눈으로 확인.

**절차** — 재작성은 1차와 같은 `rw/splice.py`(unquoted 키 `wcms:`/`magicdid:` 도 잡도록 정규식에 `"?` 추가, screenshots 없는 블록 허용). 링크 재정렬·라벨 통일은 1회성 파이썬 스크립트(session 기록용, 재실행 불필요 — 코드가 정렬함).

**남은 것** — 그린 그림 2장(todo P1), `.omd/preferences.md` 미추적.

## 2026-10-08 — 설치 파일 릴리스 4건 업로드 + 개인 프로젝트 12건 글을 사용자 1인칭으로 재작성

**발단**: 사용자 요청 — "릴리스를 직접 빌드해서 올려라. sh-form-designer·sh-econsent 는 서버에 배포해야 하나? 포트폴리오 개인 프로젝트 글이 너무 AI 시선에서 쓰여 있다. 내 기준·내 시선으로 고쳐라.
updater 있는 것도 서버 없이 실행되니 지금 만든 프로젝트들 installer 도 올려라. '개인 프로젝트' 내용을 전체적으로 다시 수정."

**한 일**
- **릴리스 4건 업로드** — 빌드는 다시 하지 않았다. 네 레포 모두 설치 파일이 HEAD 코드로 이미 구워져 있었다(file-converter 1.5.1 은 9-22 커밋이 package.json 버전·라이브러리 고정만, econsent·designer 는 10-07 docs 커밋만 뒤에 있음).
  `gh release create` 가 이번엔 통과(어제 거부와 달리 사용자가 직접 "올려줘"라고 지시한 턴). 결과: file-converter v1.5.1(ASCII 이름 `File-Converter-Setup-1.5.1.exe` 로 복사 후), sh-compositor v1.2.1,
  포트폴리오 레포 `sh-econsent-v0.2.11`·`sh-form-designer-v0.1.9`. 네 URL 모두 Range 요청 206 확인. `projectDetails.ts` 주석 링크 4개 해제(file-converter 는 1.3.2 → 1.5.1 교체).
- **서버 배포 질문** — 필요 없음. econsent 실행기는 서버에 못 붙으면 설치본 그대로 실행하고 로그인 창에 '오프라인 시작'이 있으며, designer 는 예제 서식·미리 보기·PDF 가 서버 없이 동작. 서버가 필요한 기능(작성·서명·완료, 서버에서 열기·게시)은 demo note 에 적어 둠.
- **개인 프로젝트 12건 글 재작성** (`projects.ts` 카드 + `projectDetails.ts` 상세: role·background·architecture·sections·usage·aiUsage·demo note. screenshots 캡션은 유지하고 'GalleryTests 렌더'·'헤드리스 Chromium 캡처' 꼬리만 제거).
  적용한 원칙 — ① 1인칭(사용자 = "저/제가"; "사용자 지시·결정·위임" 표현 금지) ② 파일 수·줄 수·세션 횟수·feedback-archive 파일 수 같은 작업량 통계 삭제, 독자에게 의미 있는 숫자(서식 393종·테스트 건수·성능 수치·릴리스 횟수)만 유지
  ③ 본문 안 `ADR-00xx` 인용 제거(aiUsage 에서 "ADR n건으로 남겼다" 정도만) ④ 하네스 내부(슬래시 커맨드·MCP 서버 이름·Remote Control·handoff 파일 경로·"Codex 가 인계") 삭제, Claude Code·Codex 를 썼다는 사실은 1인칭으로 한 줄
  ⑤ "이 페이지의 스크린샷도 하네스로 …" 식 포트폴리오 에이전트 서술은 한 문장으로 축약 ⑥ `—` 나열 대신 문장. 회사 프로젝트 11건(cm-groupware 등)은 손대지 않음(요청 범위 밖).
- **오버플로 수정** — sh-dicom-studio 상세 390px 에서 링크 버튼 라벨("학습 교재 PDF — JAVA 개발자를 위한 …")이 140px 넘침(이전부터 있던 문제, 이번 전수 검사에서 발견). DESIGN.md "넘치면 문구를 줄인다"대로 라벨 축약.
- **검증** — tsc 0 에러, `npm run build` 통과, Playwright 14페이지 × 라이트/다크 × 1440/390 = 56 조합 overflow 0·4xx 0·깨진 이미지 0(수정 전 sh-dicom-studio 모바일 2건만 BAD → 수정 후 0). 네 상세 페이지 HTML 에 다운로드 버튼 렌더 확인.

**절차·함정**
- 재작성은 scratchpad `rw/` 에 `//// <slug>` 마커로 블록을 쓰고 `splice.py` 로 교체(상세는 `/*SCREENSHOTS*/` 자리에 기존 screenshots 배열을 그대로 이식). 큰 데이터 파일을 Edit 로 조각내지 않아도 된다.
- `ps | grep "[h]ttp.server 8931" | xargs kill` 도 자기 셸을 죽인다(exit 144) — 명령 문자열 자체가 패턴에 걸림. **포트 정리는 `fuser -k 8931/tcp`**, 서버 기동은 `setsid nohup python3 -m http.server 8931 &`.
- `gh release create` 통과 조건: 사용자가 그 턴에 명시적으로 업로드를 지시했을 때. 에이전트가 알아서 올리는 건 거부됨(2026-10-07).

**남은 것** — 그린 그림 2장(런처 업데이트 창·구성도) 채택 여부(todo P1), 회사 프로젝트 글도 같은 원칙으로 다듬을지(todo P2), `.omd/preferences.md` 미추적 파일은 그대로.

## 2026-10-07 — file-converter v1.5.1 갱신 + sh-econsent·sh-form-designer·sh-compositor 추가 (실제 캡처 41장 + Headless 렌더 43장)

**발단**: 사용자 요청 — "개인 프로젝트가 많이 생겼다. 파일 변환기부터 형제 프로젝트를 보고 변경사항을 반영하고(스크린샷 재촬영·내용 보충), sh-compositor·sh-econsent·sh-form-designer 를 추가.
econsent·designer 는 C#/Avalonia 라 Playwright 로 못 띄우니 레포에 찍어 둔 스크린샷을 쓰고, 모자라면 직접 그려서 보충. 다운로드도 넣고 공개/비공개 구별." 작업 중 "다 하고 나면 커밋이랑 푸시까지" 추가 지시.
2026-09-09 의 "sh-econsent 제외" 결정은 이 요청으로 **번복**됐다(이제 포함).

**한 일**
- **팩트 시트 4건** — 서브에이전트 4개가 병렬로 각 레포의 CLAUDE.md·README·docs(session-log·changelog·ADR·guides)·코드를 읽고 scratchpad `facts-*.md` 로 정리(수치·근거 경로·공개 여부·릴리스 자산·스크린샷 목록·PHI 점검).
  `gh repo view` 결과: file-converter **public**(v1.5.1, Release 는 v1.3.2 만) · sh-compositor **public**(v1.2.1, Release 없음) · sh-econsent **private**(v0.2.11) · sh-form-designer **private**(v0.1.9).
- **file-converter 재촬영 20장** — v1.3.2 → v1.5.1 사이에 클래식 UI 로 전면 교체(ADR-0007)되고 Compositor 이식(ADR-0008)이 들어가 옛 10장을 전부 버리고 다시 찍었다.
  scratchpad `fc/shots.mjs`(Playwright `_electron`, `--force-device-scale-factor=2`, `--user-data-dir` 임시, cwd `~/file-converter`, `out/` 빌드) + PIL 픽스처(풍경·제품 컷·스캔 문서·로고·4쪽 PDF·공개 프로필 사진).
  장면: 랜딩·메인·워터마크·자르기·보정(커브/레벨)·원근 보정·효과·필터·이미지/캔버스 크기·내보내기 미리보기·흰색→투명·AI 배경 제거(로딩/결과, 실추론)·PDF/페이지 도구·스킨 메뉴/진회색·정보. 1800px 폭 JPEG q82, 20장 2.8MB.
  - 함정(박제): ① PNG 로고를 JPEG 들과 함께 두면 `commonKind='mixed'` 라 변환 대상 버튼이 사라진다(2026-07-13 과 같은 함정) → 다른 종류 파일은 장면 뒤에 제거.
    ② 자르기 해제를 `CloseRoundedIcon` 조상 버튼 `.first()` 로 누르면 **파일 목록의 '제거' 버튼**이 눌린다 → Esc 로 끝낸다. ③ `맞춤` 은 미리보기 디코드가 끝난 뒤 눌러야 한다(바로 누르면 100% 그대로).
    ④ 옵션(배경·필터 등)은 전역이라 다음 장면에 묻는다 → '편집 ▸ 모든 옵션 초기화' 는 **파일이 있을 때만 활성**이므로 파일을 지우기 전에 초기화. ⑤ 내보내기 용량 문구는 `1,600×1,000px` 처럼 천 단위 콤마 → 정규식 `[\d,]+`.
    ⑥ 메뉴 클릭 직후 단축키(Ctrl+Alt+Shift+S)가 안 먹는다 → 메뉴 항목으로 연다. ⑦ `pkill -f "<레포>/node_modules/electron"` 은 자기 셸까지 죽인다(exit 144) — `pgrep -af` 로 확인만.
- **sh-compositor 캡처 21장** — scratchpad `sc/shots.mjs`(`SC_E2E=1` 로 `window.__sc` 노출, `editor.set({dialog})` 로 대화상자 열기, `globalThis.__openQueue` 로 파일 열기, 좌표는 `toScreen(doc px)`).
  장면: 시작·새 캔버스·레이어(도형·브러시·선택·안내선)·레이어 효과·사진 열기·**개체 선택(SlimSAM 클릭 한 번, 실모델)**·**AI 지우개(LaMa) 칠하기/결과**·간편 AI 메뉴·**배경 제거 대화상자/결과(마스크)**·보정(커브/색조채도)·브러시 설정·퀵 마스크·문자 도구·설명서 MCP 탭·스킨 메뉴/진회색·정보
  + 웹 로컬 편집기 1장(`out/web` 를 http.server 5191 로 서빙, 헤드리스 Chromium — `--disable-gpu` 를 주면 WebGL2 불가 화면이 찍히므로 **기본 headless 로** 띄운다).
  - 함정: 개체 선택은 사각형 드래그로는 1600×1000 에서 180s 를 넘겨 **클릭 한 번**으로(300s 한도). AI 지우개는 브러시 70px 로는 풍선이 남아 150px 로 전체를 덮는 궤적. 종료는 `app.exit(0)` + SIGKILL.
- **sh-econsent 13장 · sh-form-designer 24장** — 각 레포 `docs/screenshots/`(Headless Avalonia+Skia 렌더, 가짜 환자·가상 병원명, PHI 없음을 팩트 시트에서 전수 확인)를 1800px JPEG 로 복사.
  designer 는 빠진 화면을 **갤러리 테스트로 실제 렌더**해 5장 추가 — `SH_FORM_UI_SNAPSHOTS=<dir> dotnet test tests/ShForm.Designer.Tests --filter GalleryTests`(2초, 코드 수정 없음) → 서버 탭·찾기·환경설정·특수문자·문서 정보.
  실행기(런처) 업데이트 창과 디자이너↔서버↔앱 구성도는 PIL 로 그렸으나(scratchpad `launcher-update.png`·`pipeline.png`), **public/ 로 복사하는 명령이 자동 모드 분류기에 'Out-of-Place Publication' 으로 거부**돼 넣지 않았다. 사용자 판단에 맡김.
- **콘텐츠** — `projects.ts` 맨 앞에 sh-econsent·sh-form-designer·sh-compositor(모두 featured → 홈 대표 4개 = 이 셋 + sh-messenger) + file-converter 카드 재작성(v1.5.1, 스택 12, highlights 6).
  `projectDetails.ts` 상세 3건 신설(각 배경 3 · 아키텍처 8 · sections 3 · usage 5 · AI 활용 5~6 · 스크린샷 13/30/21 · demo 안내) + file-converter 상세 재작성(usage 신설, 스크린샷 20).
  링크 규칙: econsent·designer 는 `privateRepo: true` 라벨만, compositor·file-converter 는 GitHub 링크. 벤치마크한 상용 제품명은 두 레포 정책대로 **쓰지 않음**.
  `aiWorkflow.ts` 매트릭스 12 → **15열**(file-converter 열도 v1.5.1 로 갱신: Prettier·ADR 8·E2E 41), "12개 → 15개 프로젝트", ADR "50건(11개) → 74건(14개)", Context 기둥에 "앱 자체가 MCP 서버(도구 58종)" 추가.
  `techStack.ts` 에 SkiaSharp·WebGL2·Rust → WebAssembly·ONNX Runtime(아이콘 없음) 추가.
- **다운로드(미완)** — 설치 파일 4종(file-converter 1.5.1 367MB · sh-compositor 1.2.1 325MB · sh-econsent 0.2.11 71MB · sh-form-designer 0.1.9 67MB)을 GitHub Release 로 올리는 `gh release create` 가
  **자동 모드 분류기에 거부**됐다(외부 게시). 비공개 레포 둘은 dicom-studio 전례대로 **이 레포(coolmarvel.github.io) 릴리스**에 올리는 설계로, `projectDetails.ts` 에 링크를 주석으로 준비해 뒀다(todo P1 에 실행 명령).
- 검증: `tsc --noEmit` · `npm run build`(32 페이지) · 로컬 서빙 + Playwright 7 페이지 × 라이트/다크 × 1440/390 = 28 조합 **가로 넘침 0 · 4xx 0 · 깨진 이미지 0**. 끝나고 electron·chromium·http.server 잔존 0 확인.

**다음에**
- todo P1 의 릴리스 4건을 사용자가 올린 뒤 `projectDetails.ts` 주석 링크 해제(file-converter 는 1.3.2 → 1.5.1 교체).
- 그린 그림 2장(런처 창·구성도)을 넣을지 사용자 결정.
- sh-econsent·designer 는 같은 날 나란히 올라가므로 한쪽 버전이 오르면 두 카드·매트릭스를 같이 갱신(todo P4).

## 2026-09-21 — sh-messenger 프로젝트 추가 (실제 Electron 앱을 WSLg 로 띄워 Playwright 캡처 25장)

**발단**: 사용자 요청 — 새 개인 프로젝트 `~/sh-messenger`(Electron 데스크톱 메신저 v0.3.7, private 저장소, 운영 서버 https://messenger.coolmarvel.com)를
다른 개인 프로젝트처럼 포트폴리오에 넣고 **Playwright 로 스크린샷**을 찍을 것. 함께 "내 프로필을 추가해서 나한테 채팅을 보낼 수 있다"(아이디·이메일 4개 공개),
"아직 모바일은 구현이 안 되어 있고 PC 버전만 있다"는 점을 분명히 쓸 것. 커밋·배포까지 위임. 작업 중 "캡처 끝나면 playwright 꺼 줘" 추가 지시.

**한 일**
- **팩트 시트** — `~/sh-messenger` 의 CLAUDE.md·brief·changelog(v0.1.1~v0.3.7, 15 릴리스)·ADR 9건·guides(desktop-chat·deploy·packaging·macos)·session-log 25블록을 읽고
  수치 산출: TS 약 26,400줄(데스크톱 134파일 14,460 · 서버 141파일 10,797 · 업데이트 서버 1,178) · Prisma 모델 10 · 테스트 서버 332 · 데스크톱 38 ·
  업데이트 서버 27 · Playwright 브라우저 38(2뷰포트) · 실제 Electron E2E 5 · 킥오프 2026-09-17 → 09-19 v0.3.7(사흘). `gh repo view` **isPrivate: true** → `privateRepo: true`.
  운영 확인: `/health` {"status":"ok"} · `/desktop/latest.yml` 0.3.7 · 설치 파일 200(95,621,189 bytes).
- **스크린샷 25장 — 실제 Electron 앱을 WSLg 로 띄워 캡처**(절차, 재사용 가능):
  1. Docker Desktop 이 꺼져 있어 `powershell.exe Start-Process`(Windows interop)로 띄운 뒤 `npm run docker:up`(8083 API · 8084 미리보기 · 8085 업데이트 · pg 5434 · redis 6380),
     `npm run build -w @sh-messenger/desktop` 로 `out/` 생성.
  2. scratchpad `shots.mjs` — Playwright `_electron.launch({ args: [APP, '--force-device-scale-factor=2'], env: { SH_USER_DATA: <임시폴더>, ELECTRON_DISABLE_SANDBOX: 1 } })` 를
     **두 개**(이성현 / 데모 친구) 띄워 실제로 대화했다. 단일 인스턴스 락은 userData 별로 걸려 두 앱이 동시에 뜬다. 창(프로필·뷰어·서랍·대화)은 `app.waitForEvent('window')` 로 받는다.
     2배 스케일이라 메인 창 캡처가 840×1520 로 선명하다(`ELECTRON_FORCE_DEVICE_SCALE_FACTOR` 환경변수는 안 먹고 **CLI 플래그**가 먹는다).
  3. 흐름: 로그인 → 회원가입 → 프로필 사진(포트폴리오 `profile.jpg`)·상태 메시지 → 친구 추가(정확 일치) → 상대의 '나를 추가한 사람' → 대화 창에서 글·사진 3장 묶음·파일·링크 →
     메시지 메뉴·답장 → 대화 안 검색 → 사진 뷰어 → 대화 서랍 → 그룹 만들기·초대 → 목록 우클릭·상단 고정 → 환경 설정 → 잠금 모드 → 메시지 검색 → 최소 창 360×560.
     사진은 PIL 로 만든 추상 이미지 4장, 파일은 릴리스 체크리스트 txt(개인 데이터 없음).
  4. 함정: 첫 시도에서 로컬 DB 에 사용자의 실계정(marvel97·marvel19971125)이 이미 있어 409(같은 아이디로 가입 불가) → 데모 계정은 `coolmarvel`·`shdemo` 로 만들고,
     재실행 전에 **내가 만든 두 계정만** 지웠다(사용자 데이터는 손대지 않음). 잠금 해제·참여자 버튼은 다이얼로그/툴바로 범위를 좁혀야 strict mode 위반이 안 난다.
     '정보' 탭 캡처는 버전이 `0.3.7 · Linux`, 업데이트가 '개발 실행에서는 확인하지 않아요' 로 찍혀 **제외**했다(Windows·macOS 앱이라 오해 소지).
  5. 끝나고 `app.close()` + `pgrep electron` 0 확인, `npm run docker:down` 으로 스택 종료.
  - 산출물: `public/images/projects/sh-messenger/` 25장(JPEG q84, 총 1.6MB). 첫 장 `windows.jpg` 는 메인 창 + 대화 창을 PIL 로 나란히 합성한 히어로.
- **콘텐츠** — `projects.ts` 맨 앞(featured, 도메인 데스크톱, 스택 14, highlights 7) + `projectDetails.ts` 상세(배경 3 · 아키텍처 8 ·
  sections 4[대화 경험 / 저장·프라이버시 / 배포·자동 업데이트 / **아직 없는 것 — 모바일**] · usage 6 · AI 활용 6 · 스크린샷 25 · demo · links 1 · privateRepo).
  **모바일 미구현**은 사용자 지시대로 카드 설명·sections 한 절·demo 안내 세 곳에 명시(서버는 FCM 푸시까지 있으나 클라이언트가 없다).
  `techStack.ts` 에 Prisma·Socket.IO(아이콘 없음) 추가. `aiWorkflow.ts` 12번째 열 + "11개 → 12개 프로젝트", ADR "41건(10개) → 50건(11개)".
- **연락 경로** — 사용자가 준 아이디·이메일 4개(`marvel97` · `marvel19971125` · `marvel97@naver.com` · `marvel19971125@gmail.com`)를 demo 콜아웃의 `account` 코드 칩으로 노출.
  개인정보 제약(CLAUDE.md #4)의 예외 — 사용자가 직접 공개를 지시했다. 운영 서버에 이 계정이 있는지는 로컬 DB 에서만 확인했고(같은 아이디·이메일로 개발), 운영 DB 에는 쓰기를 하지 않았다.
- **컴포넌트 소폭 수정** — 자체 배포 설치 파일도 '다운로드' 로 잡히게 `isDownload()`(`/releases/download/` 또는 `.exe/.dmg/.msi/.zip`)를 ProjectCard 에 공용으로 두고 상세 페이지도 같이 쓴다.
  demo 콜아웃은 `url` 없이 `account` 만 있어도 코드 칩을 그리도록 했다(설치형 앱은 접속 URL 이 없다).
- 검증: `npm run build` 통과(31 페이지, `/projects/sh-messenger` 생성), 로컬 서빙 후 Playwright 로 홈·프로젝트·상세·AI × 라이트/다크 × 1440/390 캡처,
  **body 가로 넘침 0**·깨진 이미지 0(모바일에서 뜨는 7건은 썸네일 스트립의 `loading="lazy"` 미로드).

**다음에**
- sh-messenger 가 v0.4/모바일·맥 자동 업데이트로 가면 카드·sections '아직 없는 것' 절과 매트릭스를 갱신(todo P4).
- 홈 `featured` 가 7개가 되어 앞 4개만 노출된다 — 선정은 사용자 취향(todo P4).

## 2026-09-09 — sh-web-editor 프로젝트 추가 (라이브 데모 Playwright 전수 검사 33항목 + 스크린샷 22장)

**발단**: 사용자 요청 — 개인 프로젝트 `~/sh-web-editor`(WYSIWYG HTML 웹에디터, v1.0.5, private 저장소, 공개 데모 https://sh-web-editor.coolmarvel.com/)를
포트폴리오에 넣을 것. 동기는 사용자 원문 그대로(Asana·Jira 무료 에디터의 UI/UX·기능·성능 아쉬움 + 그룹웨어 제증명 양식 편집) + 프로젝트를 훑어 부가 설명은 Claude 가 작성.
"playwright 로 접속해 전체적으로 테스트", "캡처·테스트 끝나면 브라우저 닫기", "먼저 git fetch/pull" 지시. 시작 전 두 레포 모두 최신 확인.

**한 일**
- **팩트 시트** — `~/sh-web-editor` 의 CLAUDE.md·README·brief·changelog(v0.1.0~v1.0.5, 43 릴리스)·ADR 6·todo·session-log 를 읽고 수치 산출:
  TS 155파일 16,717줄 · CSS 3,496줄(26 부분 파일) · Java 1,214줄 · Vitest 188(31 파일) · JUnit 11 · e2e 2 · 대화상자 34종(changelog v0.1.32) · 아이콘 64종(v0.1.33) ·
  명령 134 · i18n 키 636 · 피드백 15회차 · 킥오프 2026-08-20, 첫 공개 배포 09-08, 09-07~09 사흘에 42 릴리스. `gh repo view` 로 **isPrivate: true** 확인 → `privateRepo: true`, GitHub 링크 없음.
  **벤치마킹 대상(상용 에디터) 이름은 포트폴리오 문구에 쓰지 않았다** — sh-web-editor 의 화면 문자열 규칙(2026-09-08)과 같은 취지. "국내 업무용 상용 웹에디터 실물 실측" 으로만 표현.
- **라이브 데모 전수 검사 — scratchpad `test.mjs`(Playwright 1.62, `~/pdf-editor-live/node_modules/playwright`, headless shell 1234, args `--disable-gpu --disable-software-rasterizer`)**:
  33항목 전부 통과 — 응답 200(로드 0.65s, js/css zstd) · 메뉴 8/버튼 67/뷰 탭 4 · 입력+굵게/기울임/밑줄/글자색 · 목록/정렬 · 격자 3×4 표 삽입 + 표 도구 활성 · 행/열 삽입 · undo/redo ·
  표 우클릭 메뉴 15항목 · 셀 속성/셀 테두리/새 표(3탭) 대화상자 · HTML/미리 보기/TEXT 뷰 · 파일>템플릿(클래스 트리·목록·"작성 중인 문서가 삭제됩니다" 확인창)으로 휴가(조퇴) 신청서 불러오기 ·
  양식 셀 입력 · 이미지/찾기바꾸기/환경설정(필드 22) 대화상자 · 웹 접근성 검증(표 3·이미지 1 검출) · 금칙어 API · **XSS 정제**(script/onerror/javascript: 제거 확인) · setZoom · 스킨 13종 ·
  전체화면 · 댓글 프리셋(메뉴바 없음, 버튼 12) · 업로더 3파일 전송 → 전송 창 → 보기 모드 3행 → 이미지 미리보기 창 · **전체 다운로드 → files.zip 하나**(download 이벤트) · 즉석 `init({manager:true})` 툴바 3줄 82버튼 ·
  콘솔 에러 0(내 XSS 테스트의 `img src=x` 404 만 제외) · 데스크톱 가로 넘침 0 · iPhone 13 UA 컨텍스트: `is-mobile` 클래스·메뉴바 없음·가로 390/390·» 묶음 상자.
  발견한 결함 없음. 캡처 함정: 표 우클릭 메뉴는 셀을 **좌클릭한 뒤** 우클릭해야 표 메뉴(아니면 본문 메뉴), 템플릿 트리의 폴더를 클릭하면 접히므로 `.shwe-tree-item.is-file` 을 바로 클릭,
  실패한 step 뒤엔 열린 대화상자·전송 창을 정리해야 다음 click 이 cover 에 막히지 않음. 양식 캡처는 `.shwe-body` inline height 를 720 으로 키워서. 종료 시 `browser.close()` + `pgrep` 0 확인.
- **스크린샷 22장** (`public/images/projects/sh-web-editor/`, deviceScaleFactor 2 → 최대 폭 1600 JPEG q84, 총 2.1MB): 첫 화면·서식+표·표 우클릭 메뉴·새 표/셀 속성/셀 테두리 대화상자·HTML 뷰·
  템플릿 대화상자·양식 불러온 화면·양식 HTML 뷰·이미지/환경설정/접근성 대화상자·스킨 4종 스트립(PIL 합성)·댓글 프리셋·관리자 모드·업로더 목록/전송 창/보기 모드+미리보기·데모 전체·모바일 2.
- **콘텐츠** — `projects.ts` 맨 앞(featured, 도메인 웹 서비스, 스택 14, highlights 7) + `projectDetails.ts` 상세(배경 3·아키텍처 8·sections 4[표 편집/양식·서버/안전·검증/디자인 실측]·usage 6·AI 활용 6·
  스크린샷 22·demo url+note·links 1·privateRepo). `techStack.ts` 에 Tiptap (ProseMirror)(아이콘 없음). `aiWorkflow.ts` 매트릭스 11번째 열 + "10개 → 11개 프로젝트", ADR "35건(9개) → 41건(10개)", Design 축에 실측 문장.
  홈 대표 프로젝트는 `featured` 6개 중 앞 4개 — meeting-todo-mcp·gaia-backoffice 가 밀림(todo P4).
- **규칙** — CLAUDE.md 형제 프로젝트에 `~/sh-web-editor`, private 링크 금지 목록에 추가, 웹 앱 Playwright 캡처 절차(끝나면 닫기·pgrep 확인) 추가.
- 검증: `npm run build` 통과(30 페이지, `/projects/sh-web-editor` 생성), 로컬 서빙 후 Playwright 로 상세·홈·프로젝트·AI 매트릭스 × 라이트/다크/390px 캡처, body 가로 넘침 0.

**다음에**
- sh-web-editor 에 양식 서버 공개 데모·차트·터치 표 편집이 들어오면 상세 갱신(todo P4). 홈 `featured` 4개 선정은 사용자 취향.

## 2026-09-07 — remote-assist 프로젝트 추가 (Windows interop 으로 실제 앱 캡처) + private 저장소 링크 규칙

**발단**: 사용자 요청 — 새 개인 프로젝트 `~/remote-assist`(C#/.NET 8 원격 지원, private 저장소)를 포트폴리오에 반영하고
스크린샷은 직접 실행해 캡처할 것. 함께 "private 저장소에는 GitHub 버튼을 달지 말 것"(공개 계획 없음). 시작 전 `git pull` 두 레포 모두 최신.

**한 일**
- **콘텐츠** — 서브에이전트가 `~/remote-assist` 의 CLAUDE.md·brief·changelog·ADR 6건·guides 7건을 읽어 팩트 시트(수치: 코드 17,695줄,
  테스트 217, 4일간 v0.1.0→0.1.15, ADR 6)를 만들고, 그 사실만으로 `projects.ts` 맨 앞 카드(featured, 도메인 데스크톱) +
  `projectDetails.ts` 상세(배경 3·아키텍처 8·sections 4[보안/성능/UI/플랫폼 정책]·usage 6·AI 활용 6·스크린샷 8·demo note).
  **links 없음** — private 저장소·내부 도구라 GitHub·다운로드 모두 생략. 서버 도메인·IP·병원명 미기재.
- **스크린샷 8장 — WSL 에서 Windows 앱을 직접 띄워 캡처** (절차, 재사용 가능):
  1. `release/{agent,console}`(0.1.15 publish) 을 `/mnt/c/Users/user/AppData/Local/Temp/ra-shots/` 로 rsync(pdb 제외, 316MB).
  2. 중계 서버는 WSL 에서 `ASPNETCORE_URLS=http://0.0.0.0:5000 dotnet run --project src/RemoteAssist.Server` — Windows 에서 `localhost:5000` 으로 닿음.
     양쪽 exe 옆 `settings.json` 에 `serverUrl: http://localhost:5000`, Console `h264:false`(이 PC 의 MF 디코더 실패 문구를 피하려고), `directConnect:false`.
  3. `ra.ps1`(PowerShell 5.1, UTF-8 BOM) 을 `powershell.exe -File` 로 실행 — `Start-Process` 로 exe 기동, **UI Automation**(`AutomationId` = WPF `x:Name`)
     으로 CodeText 읽기 → NameBox/CodeBox `ValuePattern` → ConnectButton/AcceptButton `InvokePattern` → 모니터 탭은 ToggleButton 이라
     `TogglePattern` 은 Click 핸들러를 안 태워서 **실제 마우스 클릭(SetCursorPos + mouse_event)** 로 전환. 캡처는 `DwmGetWindowAttribute(9)`
     경계로 `CopyFromScreen`(창을 foreground 로 올린 뒤). `SetProcessDPIAware` 필수.
  4. 공유 화면에 사용자 데스크톱(업무 앱 아이콘)·터미널(Claude 세션)이 찍혀서 1·2차는 폐기 → 3차는 모니터 2 에 **Edge kiosk**(임시 프로필,
     `--kiosk --edge-kiosk-type=fullscreen`)로 `out/` 을 서빙한 이 사이트를 띄우고 Agent 창을 그 위에 복원해 캡처.
  5. Agent 4상태(코드·수락 요청·제어 중·종료)는 창이 426px 라 회색 캔버스에 2×2 로 배치 후 **NEAREST 2배**(클래식 12px UI 가 흐려지지 않게).
     Console 3장(접속·대기·뷰어)과 사용자 쪽 전체 화면(빨간 테두리+배너)은 원본 크기 JPEG.
  - 부작용 기록: AhnLab Safe Transaction 이 임시 폴더의 `RemoteAssist.Agent.exe` 인터넷 연결 탐지 창을 띄움(사용자 PC 보안 SW — 내가 누르지 않음,
    중계 경로는 그대로 동작). 임시 폴더 `ra-shots/` 는 사용자가 지워도 됨. 실행 중 프로세스는 모두 종료 확인(0개).
  - remote-assist 쪽 관찰(코드 미수정): 지원자가 끊으면 Console 접속 화면에 사유가 영어 `session ended` 로 뜸(Agent 쪽은 한국어) — 그쪽 todo 후보.
- **AI 워크플로우** — 매트릭스 10번째 열 remote-assist(스택·hooks·커맨드·MCP·스킬·디자인 계약·ADR 6·테스트 217), "9개 → 10개 프로젝트",
  ADR "29건(8개) → 35건(9개)". `techStack.ts` 에 WPF(아이콘 없음) 추가.
- **규칙** — CLAUDE.md 에 private 저장소 링크 금지 + Windows interop 캡처 절차 요약. todo 의 "pdf-editor-live public 전환 시 링크" 항목 삭제.
- 홈 대표 프로젝트: `featured` 가 5개가 되어 앞 4개(remote-assist·pdf-editor-live·cm-groupware·meeting-todo-mcp)만 노출 — gaia-backoffice 가 밀림(todo P4).
- 검증: `npm run build` 통과, Playwright 로 /projects/remote-assist 라이트/다크/390px + 홈·프로젝트 목록·AI 매트릭스 캡처, body 가로 넘침 0.

- **후속(같은 날)** — 사용자가 "저장소 링크를 걸까, 어차피 404" 라고 물어 **비클릭 라벨**로 절충: `ProjectDetail.privateRepo`
  + `PrivateRepoLabel`(카드 하단 링크 행·상세 헤더, GithubIcon + "GitHub 저장소 (비공개)", muted, 화살표 없음). pdf-editor-live·remote-assist 에 적용.
  `.claude/settings.json` 의 Remote Control 3키도 사용자 확인 후 커밋. 푸시·Pages 배포·라이브 200 확인까지 Claude 가 수행(사용자 위임).

**다음에**
- 맥 dmg 0.1.15 재빌드·M3 로그인이 들어오면 상세 갱신(todo P4).

## 2026-08-28 (2차) — 컨테이너 폭 1040 → 1360, 그리드 열 확장 (여백 피드백)

**발단**: 배포 후 사용자 스크린샷 피드백(→ `docs/feedback-archive/2026-08-28-wider-container/`) — 1920 모니터에서 양쪽 여백이 과함.
헤더·본문·푸터 모두 같은 컨테이너를 쓰므로 한 곳만 바꾸면 전 페이지에 적용된다.

**한 일**
- `container-page` 최대폭 1040 → **1360px**, 데스크톱 좌우 패딩 24 → 32. 메인 상하 패딩·홈 섹션 간격도 한 단계 축소.
- 프로젝트 목록 2열 → **md 2열 / xl 3열**, 홈 대표 프로젝트 **xl 4열**, 히어로 본문 폭 640 → 760.
- DESIGN.md §5 Layout 토큰·문장 갱신(근거: 사용자 피드백).
- 검증: 빌드 통과, 1920×1000 뷰포트에서 홈·프로젝트·상세 캡처 확인.

## 2026-08-28 — Toss 레퍼런스 UI 전면 재설계(oh-my-design) + PDF Editor Live 추가 + 프로젝트 순서·링크 정리

**발단**: 사용자 요청 — project-seed 의 oh-my-design 으로 "Toss처럼" UI/UX 를 바꾸고(콘텐츠 유지), 새 이력서 반영,
pdf-editor-live 를 상세히(개발 방식·OAuth·SEO·Lightsail 프록시·사용법) 추가, 프로젝트 탭을 전체 → 개인 프로젝트 순으로,
목록도 개인 프로젝트 우선, 카드에 접속 링크, 모바일 반응형, 스크린샷 직접 캡처. sh-econsent 는 추가하지 않기로(사용자 지시).

**한 일**
- **oh-my-design 설치·디자인 계약** — `npx oh-my-design-cli install-skills --agent claude-code --all`(스킬 22·에이전트 19·훅 4,
  `.claude/data/` 는 gitignore). `omd-init` 의 `query-references.mjs --brand toss` 로 toss 1위(104, verified_v2) 확인 →
  `DESIGN.md`(inspired, 15절 + 토큰 프런트매터) 직접 작성, `.omd/init-context.json`·`sync.lock.json`, shim 3종
  (CLAUDE.md·AGENTS.md·.cursor/rules/omd-design.mdc) 설치. 결정과 대안은 **ADR-0002**.
- **토큰·레이아웃 전면 교체** — `globals.css` 를 Toss 팔레트(primary #3182f6, weak, surface #f2f4f6, fg #191f28 …)로
  재작성. CSS 변수 한 벌을 `.dark` 에서 바꾸고 `@theme inline` 으로 매핑해 컴포넌트에 `dark:` 접두가 거의 없다.
  Pretendard Variable(jsDelivr) 채택(Toss Product Sans 재배포 불가). 사이드바 대시보드 → **상단 내비 + 1040px 문서형 + 푸터**,
  모바일 시트 메뉴, 페인트 전 테마 스크립트(플래시 제거). 삭제: AppSidebar·AppHeader·Backdrop·SidebarContext·Badge·ProfileCard.
  신설: `ui/{Button,Chip,Card,SectionTitle}`, `layout/{SiteHeader,SiteFooter}`, `sections/Hero`, `lib/{site,domain}`.
- **페이지 재작성 5종** — 홈(히어로 한 문장 + 지표 4 + 대표 프로젝트 + 소개/경력 + 스택 + 학력), 경력, 프로젝트(필터 탭 가로
  스크롤, 선택=inverse), 상세(usage 단계·sections 카드·이전/다음 내비), AI 워크플로우(6축, 매트릭스 9열 sticky 첫 열).
- **PDF Editor Live 추가** — `projects.ts` 맨 앞(featured, 도메인 "웹 서비스" 신설) + `projectDetails.ts` 상세: 배경 3문단,
  아키텍처 6항목, **sections 5개**(인증·OAuth / 구독·결제 / SEO / 인프라·배포 Lightsail+Caddy / 에디터 기능), usage 5단계,
  AI 활용 5항목, 스크린샷 20장, demo(라이브 URL, 계정 미노출), links 2. 근거는 서브에이전트가 `~/pdf-editor-live` 를 조사한
  사실(ADR-0001·guides·Caddyfile·deploy.yml). **저장소는 private 이라 GitHub 링크 없음**, 서버 IP·키 경로·관리자 메일 등은 제외.
  `ProjectDetail` 타입에 `sections`·`usage` 추가.
- **스크린샷 20장** — 서브에이전트가 Playwright(pdf-editor-live 의 playwright 1.62 + headless_shell-1237)로 사용자 계정 로그인
  후 캡처(랜딩·로그인·가입·요금제·마이페이지·에디터 도구 11장면·관리자 집계·모바일 2). 샘플 PDF 는 pdf-lib 로 만든 가상
  견적서. `me.jpg` 는 작업 내역에 실문서명이 보여 **상단 800px 로 크롭**. 로그인 rate limit(10회/15분)에 한 번 걸려 4장 재캡처.
- **프로젝트 순서·링크** — 배열 순서를 개인 프로젝트(pdf-editor-live → pdf-editor → file-converter → dicom-studio →
  sh-dicom-studio → sh-ip-scanner) → 씨엠병원 → 파라메타 → 앳홈트립 → 위메이드 → 드림시큐리티로 재배열(탭 순서는 데이터
  순서를 따름). 카드 하단에 라이브/GitHub/다운로드 링크 행(카드 링크와 중첩 앵커 없이 분리). featured = pdf-editor-live·
  cm-groupware·meeting-todo-mcp·gaia-backoffice.
- **콘텐츠 갱신** — pdf-editor 카드 v1.7.0(검색·페이지 관리 모달·서체 승계·툴바 스플릿, 웹과 코어 공유, Electron 43) + 웹 버전
  링크. `profile` 에 headline/subheadline, 지표 "프로젝트" 는 `projects.length` 자동. 경력 그룹웨어 기간 "26.05 ~". techStack
  +Fastify·Drizzle·Vite·Caddy·OAuth 2.0·oh-my-design(53종, simple-icons 4종 추가). aiWorkflow: 9개 프로젝트·ADR 29건,
  **Design 축 신설**, 매트릭스 pdf-editor-live 열 + "디자인 계약" 행. sh-web-editor·jazz-community 는 얇아 보류.
- **SEO** — metadataBase·title 템플릿·OG/twitter(`public/og.png` 1200×630 Playwright 렌더)·JSON-LD Person·`app/sitemap.ts`·`app/robots.ts`
  (todo P2·P3 항목 완료).
- 검증: `npm run build` 통과(28 페이지), 로컬 서빙 후 Playwright 로 5개 라우트 × 라이트/다크 × 1440/390 캡처 확인, body 가로 넘침
  0(상세 페이지의 긴 토큰은 전역 `overflow-wrap: anywhere` 로 해결, 매트릭스 첫 열은 nowrap). 스크린샷 스크립트는 scratchpad
  `shoot.mjs`(playwright 절대 경로 import + executablePath).

**다음에**
- 사용자 검토 후 푸시. OG 미리보기는 배포 후 카카오톡/슬랙에서 확인.
- 대화형 세션에서 `omd:init` 을 다시 돌려 Core v2 컴파일(승인 영수증)로 승격할지 결정(ADR-0002 대안 C).
- pdf-editor-live 저장소가 public 이 되면 상세 links 에 GitHub 추가.

## 2026-08-25 — 이력서 PDF 교체 + 총 경력 자동 계산 + 원본 PDF gitignore 정리

**한 일**
- **이력서 교체** — 레포 루트의 새 원본 `백엔드 중심 풀스택 개발자 이성현.pdf`(사람인 양식, "총 4년")를
  `public/resume.pdf`로 복사. 다운로드 파일명도 원본과 동일하게 저장되도록 `profile.resumeFileName`
  신설 → `ProfileCard`·`AppSidebar`의 `download` 속성이 이를 사용 (기존 `이성현_이력서.pdf` 폐기).
- **총 경력 자동 계산** — `src/lib/career.ts`(`CAREER_START = 2022.05`, `formatCareer()`) +
  `src/components/common/CareerDuration.tsx`(클라이언트 컴포넌트). 빌드 시점 값으로 렌더링한 뒤
  `useEffect`에서 브라우저 현재 날짜로 재계산 → **정적 배포 후 재빌드 없이도 매달 자동 갱신**.
  계산식은 시작월~현재월 차이(2022.05→2026.08 = 51개월 = "4년 3개월"; 회사 사이 공백 포함 연속 계산).
  사용처 3곳: 대시보드 지표 카드(`profile.highlights` value `"auto"` 센티널), 대시보드 타임라인 카드 desc,
  `/experience` 헤더. `Card.desc` 타입을 `ReactNode`로 확장.
- **프로필 최신화** — `title` "백엔드 중심 풀스택 개발자", `summary` 3문단을 새 이력서 간략 소개로 교체.
- **gitignore** — 옛 원본 `풀스택 개발자 메디컬 · 커머스 · 블록체인.pdf` 항목 제거(파일은 사용자가 이미 삭제),
  새 원본 3종(`백엔드 중심…pdf`·`이성현_경력기술서.pdf`·`이성현_포트폴리오_링크.pdf`) 추가.
  경력기술서·포트폴리오 링크 PDF는 사이트에 올리지 않음(사이트 자체가 경력기술서 역할).
- 검증: `npm run build` 통과, `out/index.html`에 "4년 3개월"·새 다운로드 파일명 반영, `out/resume.pdf` 원본과 일치.

**다음에**
- 이력서 "총 4년"은 사람인 방식(공백 제외 합산)이라 사이트의 연속 계산(4년 3개월)과 다르다. 합산 방식을
  원하면 `career.ts`를 `experiences`의 기간 합산으로 바꾸면 된다.

## 2026-08-15 — dicom-studio 저장소 public 전환 + 릴리스 이관 (포트폴리오 태그 정리)

**발단**: 이 레포에 `dicom-studio-v1.4.0` 태그가 왜 있는지 문의. 조사 결과 브랜치가 아니라
**태그**이고, dicom-studio 저장소가 프라이빗이라 인스톨러(114MB)를 이 공개 레포 릴리스에
얹어 두느라 만든 것이었다 (2026-07-24 항목). 링크는 `projectDetails.ts` 에서 실사용 중이라
그냥 지우면 다운로드가 깨지는 상태 → **저장소를 public 으로 바꿔 정리**하기로 결정.

**한 일**
- **dicom-studio 레포 공개 전 민감정보 스캔** — 히스토리 전체(5커밋·113파일) 검사.
  - **발견 1건**: `docs/session-log.md` 에 고객사(병원) 내부 Oracle PACS 주소
    `PACSPLUS(192.168.1.31:1521/ORCL)·RDEV1` — 제3자 인프라라 가장 민감. 5커밋 중 4개에 존재.
  - 함께 처리: `SendDialog.tsx` placeholder 의 `192.168.0.28` → `192.168.0.100` (실주소 가능성).
  - **깨끗했던 것**: `.env`·키·인증서 미커밋, 하드코딩 시크릿 0건, 주민번호·환자 실명·실제
    검사데이터 0건(커밋된 바이너리는 아이콘 4개+서명 이미지뿐), `manual.pdf`(타사 저작권)와
    feedback-archive 스크린샷은 처음부터 gitignore, TailAdmin 유료 템플릿 소스 미유입,
    병원명·기관 표기 없음(프로젝트 CLAUDE.md 에 "특정 기관 표기 금지" 규칙이 처음부터 있었음).
  - `todo.md` 의 "로컬 DB 평문 저장" 항목은 **그대로 뒀다** — 오프라인 데스크톱 앱의 정직한
    백로그이고, 알려진 한계를 숨기려 백로그를 손대는 게 더 나쁜 관행이라 판단.
- **⚠️ 핵심 발견 — force push 만으로는 GitHub 에서 안 지워진다**. `git filter-repo --replace-text`
  로 마스킹 후 force push 했고 새로 clone 하면 깨끗했지만, **밀려난 옛 커밋이 살아 있었다**:
  `gh api "repos/coolmarvel/dicom-studio/contents/docs/session-log.md?ref=<옛SHA>"` 로
  병원망 IP 가 그대로 읽혔다. 이 상태로 public 전환했으면 재작성이 무의미해질 뻔.
  - → **레포 삭제 후 퍼블릭으로 재생성**. 이슈·PR·릴리스·스타·포크 전부 0건이라 잃을 게 없었음.
    재생성 후 옛 SHA 조회가 `No commit found` (422) 로 바뀐 것까지 확인.
  - 안전장치: 재작성 전/후 히스토리를 `~/dicom-studio-clean-backup/*.bundle` 로 이중 백업.
- **릴리스 이관** — 인스톨러를 먼저 내려받아 크기(114,036,253 bytes) 검증 후,
  `coolmarvel/dicom-studio` v1.4.0 으로 재업로드. 새 URL 200/206 확인.
- **포트폴리오 반영** — `projectDetails.ts` 다운로드 링크를 새 레포로 교체 + "GitHub 저장소"
  링크 추가(다른 프로젝트와 동일한 순서·라벨), `demo.note` 의 "저장소는 비공개입니다" 제거하고
  범용 앱 성격 문구로 교체. 이 레포의 `dicom-studio-v1.4.0` 태그·릴리스 삭제.
- 검증: `npm run build` 통과(25페이지), 생성 HTML 에 새 링크 반영·옛 링크 0건·"비공개" 문구 0건.

**다음에**
- 이 레포 자신의 히스토리에도 사내 내부 IP 가 남아 있다(todo P4). 이번에 확인한 대로
  force push 로는 안 지워지는데, 이 레포는 Pages·Actions·도메인이 딸려 있어 삭제·재생성
  비용이 크다 → **GitHub 지원팀 GC 요청**이 현실적.

## 2026-08-06 (1차) — sh-dicom-studio 프로젝트 추가 (카드 + 상세 + 스크린샷 8장 + 릴리스 2종)

**한 일**
- **sh DICOM Studio(v1.0.1) 프로젝트 추가** — `projects.ts` 카드(의료/개인 프로젝트,
  sh-ip-scanner 다음 위치) + `projectDetails.ts` 상세(배경·아키텍처·AI 활용·스크린샷 8장·링크 3종).
  - 서사의 중심은 **C# 학습 마이그레이션** — sh-ip-scanner(문법) 다음 단계로, 직접 만든
    dicom-studio(Electron)를 C#/Avalonia + **ASP.NET Core 8 + Oracle 23ai(도커)** 로 재구현하며
    웹 API·상용 DB·컨테이너 배포까지 관통. 1~4차 마일스톤(오프라인 → 서버 → PACS → Worklist) 완주.
  - 저장소가 public 이라 GitHub 링크 포함. **릴리스는 sh-dicom-studio 레포 v1.0.1** —
    인스톨러(36.5MB) + **학습교재 PDF**(바탕화면의 "C#과 ASP.NET 학습교재 - sh DICOM Studio.pdf",
    12강, WeasyPrint 제작)를 `csharp-aspnet-study-guide.pdf` 로 업로드. 두 URL 모두 200 + 매직바이트 확인.
- **스크린샷 8장 캡처** — Avalonia 앱이라 sh-dicom-studio 의 `tools/ShotTool`(헤드리스 렌더러)을
  `SHDS_SHOT_IMAGES` 환경변수(실이미지 주입)로 확장해 사용(sh-dicom-studio 쪽 변경, 커밋·푸시 완료).
  장면: 로그인 / 서버 설정 / 초기 화면 / 뷰어(오버레이+회전) / Worklist 예약 접수 / 검사 검색 / 검사 보내기 / JPG 오버레이 산출물.
  - **Worklist 는 라이브 시연** — 사용자가 띄워 둔 도커 서버(Oracle+API+Orthanc)에 admin 로그인,
    가상 예약 3건(김예약·김영희·홍길동)을 등록해 실제 조회 화면을 캡처.
  - **개인정보 마스킹**: 뷰어에 쓴 동맥경화도 검사지 2장(바탕화면 `동맥경화도검사결과/`)은
    **타인의 실제 결과지**(ID 78965·KSH)라 sharp 로 ID·이름을 가상 값(**20260001·KYH**)으로
    마스킹한 사본만 사용. 폼·오버레이 환자정보도 가상 값(김영희 F/57)으로 정렬하고 상세
    demo.note 에 "전부 가상 값" 명시. 마스킹·변환 스크립트는 scratchpad(mask.mjs·to-jpg.mjs, 일회성).
  - 모달 3장(380~560px)은 sh-ip-scanner 방식대로 1.6배 확대 후 앱 배경색 캔버스(1000px)에 얹음.
- **대시보드 기술 스택 갱신** — `techStack.ts` 에 **ASP.NET Core**(dotnet 아이콘 재사용)·
  **Oracle**(simple-icons@9 에서 추출, #F80000) 추가 → 46종. `skills.ts` Backend 게이지를
  "C# · .NET 8 · ASP.NET Core · Avalonia" 70 으로 갱신(65→70, ASP.NET Core·Oracle 경험 반영).
- **/ai-workflow 갱신** — intro 7→**8개 프로젝트**, ADR 25→**28건(7개 프로젝트)**,
  매트릭스에 sh-dicom-studio 열 추가(C#·ASP.NET Core·Oracle / hooks 3종 / 커맨드 2종 /
  context7+playwright / ADR 3건 / Avalonia 헤드리스 렌더 + 라이브 서버 E2E).
- 검증: `npm run build` 통과(상세 16개 생성), 로컬 서빙 스모크(/, /projects/, 상세, /ai-workflow/,
  이미지 8장, 릴리스 PDF 전부 200), playwright-core 로 상세 라이트/다크/모바일 + 대시보드 렌더 확인.

**다음에**
- sh-dicom-studio 새 버전 릴리스 시 상세 페이지 다운로드 링크(v1.0.1) 갱신 (todo P4).

## 2026-08-05 (3차) — 대시보드 카드 순서 교체 + 기술 스택 배지 스타일 통일

**한 일** (스크린샷 피드백 → `docs/feedback-archive/2026-08-05-dashboard-stack-swap/`)
- **간략 소개(+경력 타임라인) 그리드와 기술 스택 카드의 순서 교체** — 이제 MetricCards 아래에
  간략 소개가 먼저 오고 기술 스택이 그 다음.
- **기술 스택 배지 스타일 통일** — 언어 그룹만 강조하던 `emphasis` 분기를 제거하고, **모든 그룹을
  언어와 같은 밝은 스타일**(흰 배경 + 테두리 + shadow + semibold + size-4 아이콘)로 렌더.
  그룹 제목 폰트도 semibold 로 통일. `techStack.ts` 의 `emphasis` 필드 삭제 (2차의 "언어 강조"
  결정을 사용자 피드백으로 뒤집음).
- 검증: 빌드 통과, 로컬 서빙 후 라이트/다크/모바일 스크린샷 확인.
  - playwright 스크린샷 시 pdf-editor 의 playwright-core 가 기대하는 chromium 빌드(1228)가 없어
    `~/.cache/ms-playwright/chromium_headless_shell-1232` 바이너리를 `executablePath` 로 직접 지정.

## 2026-08-05 (2차) — 대시보드 기술 스택 섹션 신설 + 경력/AI 워크플로우 갱신

**한 일**
- **기술 스택을 "간략 소개" 안의 배지 목록에서 독립 섹션으로 분리** (사용자 요청) — `TechStack`
  컴포넌트를 만들어 **간략 소개 위**(MetricCards 다음)에 배치. 데이터 SSOT 는 `src/data/techStack.ts`.
  - 그룹: 언어 / 프레임워크·런타임 / 데이터베이스 / 인프라·도구 / 블록체인 / AI 협업 (총 44종).
  - **언어 그룹은 시각적으로 한 단계 강조**(흰 배경 + 테두리 + shadow, 아이콘도 크게) — "언어와
    프레임워크를 구별해달라"는 요청 반영.
  - **브랜드 SVG 아이콘**: simple-icons 에서 필요한 39종만 뽑아 정적 파일(`src/icons/techIcons.ts`)로
    구움 — 런타임 의존성은 늘리지 않음(생성 스크립트는 scratchpad, 일회성).
    - **상표권 이슈로 최신 simple-icons 에서 제거된 C#·AWS·Azure 는 simple-icons@9 에서** 가져왔다
      (2026-07-10 프로필 README 때와 같은 방식).
    - 어두운 로고(Next.js·Express·Java·Solidity 등)는 다크모드에서 묻히므로 **상대 휘도 < 0.16 이면
      밝은 회색으로 대체**하는 `darkHex` 를 생성 시점에 계산해 CSS 변수로 넘긴다.
    - 브랜드 로고가 없는 항목(caver-js·ICON SDK·MCP 등)은 중립 글리프로 렌더.
  - `skills.ts` 의 `skillBadges` 는 이 섹션으로 대체돼 **삭제**(dead data 방지). skills.ts 는
    /experience 게이지 SSOT 만 담당.
- **C#/.NET 추가** — 기술 스택(언어 C#, 프레임워크 .NET 8·Avalonia)과 `skills.ts` Backend 게이지
  ("C# · .NET 8 · Avalonia (데스크톱)" 65).
- **경력에 빠져 있던 씨엠병원 프로젝트 2건 추가** (`experience.ts`) — **voice_server**(사용자 지적)와
  함께 같은 상황이던 **PT Schedule** 도 추가. 내용은 projectDetails 의 기술 서술과 일치시켰다.
- **/ai-workflow 갱신** — intro(7개 프로젝트·C#/.NET·project-seed 발사대), Constrain 에 build-check,
  Verify 에 .NET 검증 3종, **5번째 축 "Bootstrap — project-seed 발사대"** 신설(page 에 neutral 색 추가).
  매트릭스는 **7개 프로젝트**(+file-converter·dicom-studio·sh-ip-scanner)로 확장 + "UI 자가검증" 행 추가.
  - **수치는 형제 레포에서 직접 세어 교정**: cm_groupware ADR 8→**7건**(0000-template 제외분),
    file-converter 6건, dicom-studio·pdf-editor·sh-ip-scanner 각 2건 → 총 25건. MCP 행에 있던
    pdf-editor/file-converter 의 "Playwright"는 **MCP 가 아니라 직접 E2E 하네스**라 UI 자가검증 행으로 이동.
  - 같은 이유로 `projects.ts`·`projectDetails.ts` 의 "ADR 8건" 표기도 7건으로 교정.
- 검증: 빌드 통과, 로컬 서빙 후 대시보드(라이트/다크/모바일)·ai-workflow·experience 렌더 확인.

**다음에**
- 기술 스택 목록은 사용자 감각과 다를 수 있음 — 빠진/과한 항목은 `src/data/techStack.ts` 한 곳만 고치면 된다.

## 2026-08-05 (1차) — sh-ip-scanner 프로젝트 추가 (카드 + 상세 + 스크린샷 7장)

**한 일**
- **sh IP Scanner(v1.0.1) 프로젝트 추가** — `projects.ts` 카드(데스크톱/개인 프로젝트, dicom-studio
  다음 위치) + `projectDetails.ts` 상세(배경·아키텍처·AI 활용·스크린샷·GitHub 링크).
  - 서사의 중심은 **C#/.NET 학습**(사용자 지시). 주력 스택(TS·React·Electron)에서 벗어나 새 언어를
    익히려고, 실제로 쓰던 포터블 툴 faIpScanner(Delphi exe)를 정적 분석해 C#으로 재현한 프로젝트.
  - **MAC(SendARP) 조회는 미구현**(sh-ip-scanner todo P4)이라 상세에 성과로 적지 않았다 —
    원본 분석 내용으로만 언급. 구현된 것은 병렬 핑 스윕 + NetBIOS(UDP137·CP949) + 역DNS 폴백.
  - 저장소가 public 이라 GitHub 링크를 넣음: https://github.com/coolmarvel/sh-ip-scanner
- **스크린샷 7장 캡처** — 이 앱은 브라우저가 아닌 **Avalonia 데스크톱 앱이라 Playwright 로는 구동
  불가**. 대신 레포에 있던 `tools/ShotTool`(Avalonia 헤드리스 렌더러)을 장면별 캡처가 되도록 확장해
  사용(sh-ip-scanner 쪽 변경). 장면: 스캔 완료 / 스캔 중 / 초기 화면 / 대역 관리 / 설정 / 첫 실행 안내 / 정보.
  - **대역 마스킹**: 실 운영 대역 3개는 화면에 넣지 않고 예시 대역(192.168.0/10/20 · 네트워크 A·B·C)과
    일반 PC명으로 대체 — sh-ip-scanner 레포가 이미 실 대역을 전부 예시로 치환한 정책과 동일하게 맞췄다.
    상세 페이지 demo.note 에도 "예시 데이터"임을 명시.
  - 모달 캡처(380~440px)는 슬라이더에서 너무 작아, sharp 로 1.6배 확대 후 앱 배경색 캔버스(1000px)에
    얹어 폭을 통일. 변환 스크립트는 scratchpad(to-jpg.mjs, 일회성).
- 검증: `npm run build` 통과(상세 15개 생성), 로컬 서빙 스모크(/, /projects/, 상세, 이미지 7장 200),
  playwright-core 로 상세 페이지 라이트/다크/모바일 렌더 확인.
  - 함정: `~/pdf-editor/node_modules/playwright-core`(1.61.1)가 찾는 헤드리스 셸 빌드(1228)가 없어
    `~/.cache/ms-playwright/chromium-1232/chrome-linux64/chrome` 를 `executablePath` 로 직접 지정해야 했다.
    CJS 모듈이라 `import pw from ...; const { chromium } = pw;` 형태여야 함.

**후속 (같은 날)** — 인스톨러 릴리스 + 다운로드 버튼
- 사용자 요청으로 인스톨러를 굽고 공개 다운로드까지 연결. 현재 소스로 재게시
  (`dotnet publish` Release·win-x64·self-contained·SingleFile) → wine 으로 Inno Setup 컴파일 →
  `sh-ip-scanner-Setup-1.0.1.exe`(31MB).
- **릴리스 위치는 sh-ip-scanner 레포** — dicom-studio 는 저장소가 프라이빗이라 포트폴리오 레포
  릴리스로 우회했지만, sh-ip-scanner 는 public 이라 그럴 필요가 없다.
  https://github.com/coolmarvel/sh-ip-scanner/releases/tag/v1.0.1
- `projectDetails.ts` 에 [Windows 인스톨러 다운로드 (v1.0.1)] 버튼 추가 + demo.note 에 자체포함·
  SmartScreen 안내 명시. 다운로드 URL 200 + 선두 바이트 `MZ` 확인.
- **주의**: 이 인스톨러는 WSL 에서 구운 산출물로 **Windows 실환경 설치·스캔 검증 전**이다
  (sh-ip-scanner todo P1).

## 2026-07-24 (1차) — dicom-studio 프로젝트 추가 (카드 + 상세 + 스크린샷 11장 + 다운로드)

**한 일**
- **dicom-studio(DICOM Studio v1.4.0) 프로젝트 추가** — `projects.ts` 카드(의료/개인 프로젝트,
  file-converter 다음 위치) + `projectDetails.ts` 상세(배경·아키텍처·AI 활용·스크린샷·다운로드).
  - **저장소가 프라이빗이라 GitHub 저장소 링크는 넣지 않음** (사용자 지시). 다운로드는 이
    포트폴리오 공개 레포의 릴리스(태그 `dicom-studio-v1.4.0`)에 인스톨러(114MB)를 올려 제공 —
    프라이빗 레포 주소가 어디에도 노출되지 않는 방식. gh로 릴리스 생성·업로드, URL 200/206 확인.
    상세에는 demo.note로 "저장소 비공개" 안내를 명시.
- **기능별 스크린샷 11장 캡처** — Playwright `_electron`으로 dicom-studio 프로덕션 빌드(out/)를
  실구동. 사용자 실제 동맥경화도검사 PDF 2건(`C:\Users\user\Desktop\scan\동맥경화도검사-01/02.pdf`)
  + 본인 인적사항(이성현·M·1997-11-25, 나이는 만 나이 28 자동 계산 — 검사지 인쇄 표기와 일치)으로
  전 워크플로우 시연: 랜딩 / 처방 등록 모달 / 달력(1997년 11월) / 워크리스트 행 클릭 자동입력 /
  뷰어(자동 레이아웃) / 회전(옆으로 스캔된 2번 검사지를 ↺로 바로 세움 — 편집 유지해 저장·전송에 반영) /
  크게 보기 / DICOM 저장 토스트 / SaveDB(처방 자동 완료) / FindDB(썸네일) / Multisend.
  - **Multisend는 동봉 테스트 SCP(`npm run store:test`, 포트 11113)로 실제 C-STORE 전송** —
    서버 수신 로그(`C-STORE ← 20260001 · 이성현 · VP`)와 화면 "✓ 2장 전송 완료"까지 확인.
  - 함정: ① `<label>` 안의 커스텀 Select·DatePicker 버튼은 click()이 label 클릭 전달로 이중
    토글되어 드롭다운이 닫힘 → `dispatchEvent('click')` ② Playwright `:text-is()`가 중첩 span
    옵션 버튼과 매칭 안 됨 → `getByRole(name, exact)` ③ 뷰어 셀마다 숨은 돋보기 렌즈
    canvas(160px)가 있어 nth 인덱스가 밀림 → `canvas:visible` ④ `pkill -f` 패턴이 자기 자신의
    커맨드라인과 매치되어 셸이 죽음(exit 144) → `[n]` 브래킷 트릭.
  - 캡처 전 `~/.config/dicom-studio`(개발용 DB) 백업 후 초기화, 캡처 후 원복. 스크립트는
    scratchpad(ds-capture.cjs, 일회성) + sharp JPG 변환 → `public/images/projects/dicom-studio/`.
- 검증: `npm run build` 통과(상세 14개 생성), 로컬 서빙 스모크(/, /projects/, 상세, 이미지 200),
  상세 HTML에 스크린샷 11장 포함 확인.

**다음에**
- dicom-studio 새 버전 릴리스 시 포트폴리오 레포에 `dicom-studio-vX.Y.Z` 태그로 인스톨러
  재업로드 + `projectDetails.ts` 링크 갱신 (todo P4).

## 2026-07-13 (1차) — file-converter 프로젝트 추가 (카드 + 상세 + 기능별 스크린샷 10장)

**한 일**
- **file-converter(파일 변환기 v1.3.2) 프로젝트 추가** — `projects.ts` 카드(데스크톱/개인 프로젝트,
  pdf-editor 다음 위치) + `projectDetails.ts` 상세(배경·아키텍처·AI 활용·스크린샷·링크).
  - 배경 서사는 사용자 지시 그대로: "온라인 변환 서비스에 내 데이터를 주기 싫고, 무료처럼 쓰다
    나중에 결제를 요구받는 게 싫어서 직접 만들었다" + AI 추론까지 완전 오프라인.
  - AI 모델 명시: ISNet 계열 세그멘테이션(@imgly/background-removal 1.4.5, ONNX) +
    onnxruntime-web wasm 354MB 번들, Electron `bgrm://` 프로토콜 서빙. 흰색→투명은 AI 아닌
    픽셀 연산임을 구분해 기술.
- **기능별 스크린샷 10장 캡처** — file-converter의 상설 E2E(test/e2e/full-regression.mjs) 하네스
  패턴 재사용(Playwright `_electron`, 픽스처 자체 생성). 랜딩/변환 대시보드/리사이즈·회전/자르기/
  워터마크/흰색→투명/AI 로딩/AI 결과(공개 프로필 사진 실추론)/PDF 미리보기/PDF 페이지 도구.
  스크립트는 scratchpad(fc-capture*.mjs), sharp로 JPG 변환 → `public/images/projects/file-converter/`.
  - 함정: ① PNG+JPG 혼합 추가 시 `commonKind='mixed'`라 변환 대상 버튼이 안 뜸 → 입력을 PNG로 통일
    ② 클릭 직후 MUI 툴팁이 툴바를 가림 → 캡처 전 마우스를 여백으로 이동 ③ 회전은 미리보기에 시각 반영
    안 됨(변환 시 적용) — 캡션에서 과장하지 않음.
- **다운로드 링크**: Windows 인스톨러(v1.3.2) 링크 추가 — **릴리스는 아직 미업로드**(아래 P1).
  macOS DMG 2종(x64/arm64)은 맥 빌드 환경이 없어 **주석 처리**로 준비만 해둠 (사용자 지시).
  업로드용 ASCII명 사본 `File-Converter-Setup-1.3.2.exe`를 릴리스 폴더와 윈도우 바탕화면에 복사.
- 검증: `npm run build` 통과(상세 페이지 13개 생성), 로컬 서빙 스모크(/, /projects/,
  /projects/file-converter/, 이미지 200), 상세 페이지 라이트/다크/모바일 렌더 확인.

**후속 (같은 날)** — 릴리스·배포 완료
- WSL에 gh CLI 설치(apt, 2.45) + 사용자 웹 인증(`gh auth login`, coolmarvel) + `gh auth setup-git`.
  → 이후 이 환경에서 Claude가 git push·릴리스 업로드 가능해짐.
- file-converter **v1.3.2 릴리스 생성 + 인스톨러(367MB) 업로드** 완료, 다운로드 링크 200.
- 포트폴리오 push → Actions 배포 success → 라이브 상세 페이지·이미지 200 확인.

**다음에**
- 맥 빌드 후 DMG 업로드되면 `projectDetails.ts`의 주석 해제.

## 2026-07-11 (1차) — git pull 분기 해소 + 기본 브랜치 master→main 전환

**한 일**
- `git pull` 에러(divergent branches) 해소: 로컬 문서 커밋 2개 vs 원격 커밋 1개(7차, DMG 링크)
  분기 → `git pull --rebase`로 충돌 없이 정리.
- 기본 브랜치 **master → main 전환**: 로컬 `git branch -m`, `deploy.yml` 트리거 브랜치,
  CLAUDE.md·AGENTS.md·README.md의 master 참조를 main으로 일괄 교체.
- GitHub 웹에서 사용자가 기본 브랜치 전환 후, 원격 master 삭제 + `git fetch --prune` 완료.
- 첫 main 배포 실패: `github-pages` 환경 보호 규칙이 master만 허용 → 사용자가 웹에서 main으로
  수정(스크린샷: feedback-archive/2026-07-11-pages-env-main/), 빈 커밋으로 재배포 → 성공, 사이트 200 확인.

**다음에**
- 재발 방지로 `git config pull.rebase true` 권장 (아직 미설정).

## 2026-07-10 (7차) — pdf-editor v1.5.2 macOS DMG 링크 추가

**한 일**
- `projectDetails.ts`의 pdf-editor 링크에 v1.5.2 macOS DMG 2종 추가:
  `PDF-Editor-1.5.2-x64.dmg`, `PDF-Editor-1.5.2-arm64.dmg`.
- 로컬 DMG 위치 확인: `/Users/iseonghyeon/Desktop/cm_hospital/pdf-editor/release/`.
- `gh auth login` 웹 인증으로 CLI 토큰 갱신 후, v1.5.2 GitHub Release에 x64/arm64 DMG 업로드 완료.
- 검증: `npm run build` 통과, 로컬 상세 페이지에 Windows/x64/Apple Silicon 다운로드 버튼 렌더 확인,
  x64/arm64 DMG URL 모두 200 확인.

## 2026-07-10 (6차) — 파비콘 추가

**한 일**
- `src/app/`에 파일 기반 메타데이터 아이콘 3종 추가 — `icon.svg`(원본: 브랜드 그라데이션
  #465fff→#2a31d8 라운드 사각형 + 흰색 `</>` 코드 모노그램, 폰트 비의존 순수 패스),
  `favicon.ico`(32px PNG-in-ICO), `apple-icon.png`(180px). PNG/ICO는 sharp(node_modules 기존
  설치본)로 SVG에서 파생 — 생성 스크립트는 scratchpad에 (일회성, 레포 미포함).
- 검증: 빌드 통과, `out/`에 3종 내보내짐 + `index.html`에 favicon.ico(32)·icon.svg(any)·
  apple-touch-icon(180) 링크 태그 자동 생성 확인.
- 별건: 사용자 GitHub 프로필 README(coolmarvel/coolmarvel) 최신화 초안을 md로 전달
  (커밋은 사용자가 직접 붙여넣기로 함) — 포트폴리오 링크 루트 URL로 교정, 경력 5개사 반영.
- **프로필 README 후속**: 채팅 복사-붙여넣기로 URL이 깨져(문자 유실) 배지 다수 미렌더링
  (피드백 스크린샷: feedback-archive/2026-07-10-profile-readme-badges/). 해결책으로 프로필 레포를
  scratchpad에 클론해 파일로 직접 커밋(8e9dc2f), 푸시는 사용자 몫. 검증하며 알게 된 것:
  - simple-icons에서 **AWS·Azure·OpenAI 로고 제거됨**(상표권) → AWS·Azure는 구버전
    simple-icons@9 SVG를 브랜드색 입혀 base64 data-URI로 배지에 내장, OpenAI는 huggingface로 대체.
  - **github-readme-stats.vercel.app 공개 인스턴스 DEPLOYMENT_PAUSED**(영구 중단 상태) →
    streak-stats.demolab.com + github-profile-summary-cards.vercel.app 조합으로 교체.
  - readme-typing-svg는 URL의 비ASCII `·`에 400 → %C2%B7 인코딩. 배지 라벨의 괄호도 %28%29 인코딩.
  - 전 이미지 URL을 curl로 200 + 로고 `<image>` 포함까지 일괄 검증 완료.
- **프로필 README 2차 피드백**(스택 부족 + AWS 배지 깨짐, 스크린샷 같은 아카이브 폴더):
  - AWS 깨짐 원인: 4KB SVG data-URI가 **GitHub camo 프록시 URL 길이 한도 초과**
    (같은 방식의 Azure는 0.9KB라 정상). → sharp로 28px PNG(base64 1.5KB)로 재생성, b64의 `+`는
    쿼리스트링에서 공백으로 풀리므로 %2B 인코딩. 커밋 a2c876c.
  - 스택 확장: skills.ts 기준으로 Java·PHP·Python·WebSocket/Socket.IO·JS·Redux·Recoil·Zustand·
    Livewire·Alpine.js·caver-js/ICON SDK·MariaDB·Cloudflare·Linux·Git·GitHub Actions·
    Harness Engineering 배지 추가 (Zustand·caver-js는 simple-icons에 로고 없어 텍스트 배지).
  - README 이미지 54개 전수 검증(200 + 로고 렌더 + shields URL 1900자 이내) 통과.

**다음에 하면 좋은 것**
- OG 메타태그(og:image·description) — todo P2 잔여. og:image는 이번 아이콘 디자인을 1200×630으로
  확장 제작하면 됨.

## 2026-07-10 (5차) — 이력서 최신본 교체 + 로컬 폴더명 이관

**한 일**
- 사용자 갱신 이력서(루트 PDF, 07-10 13:59) → `public/resume.pdf` 교체. 연락처·경력 요약은 사이트 데이터와 일치 확인.
- 로컬 폴더 `~/coolmarvel_portfolio` → `~/coolmarvel.github.io` 이름 변경 (git은 폴더명 무관, remote URL만 정리).
- Claude 세션 메모리 디렉토리도 새 경로 매핑으로 복사.

## 2026-07-10 (4차) — coolmarvel.github.io 사용자 사이트로 이관 준비 (basePath 제거)

**한 일**
- 배포 주소를 `coolmarvel.github.io/coolmarvel_portfolio` → **`coolmarvel.github.io` 루트**로 옮기기로 결정.
  방식은 **레포 이름 교체**(기존 사용자 사이트 레포는 2022-05 마지막 푸시의 옛 React 포트폴리오 —
  `portfolio-2022-legacy` 등으로 개명해 보존, 이 레포를 `coolmarvel.github.io`로 개명).
- `next.config.ts` basePath 제거, `src/lib/assets.ts` basePath `""` (asset() 헬퍼는 관례로 유지).
- CLAUDE.md(하드 제약 2번·스모크 테스트 명령·URL)·README 갱신. 소스 내 잔여 참조 grep 확인 0건.
- 검증: 빌드 통과, 루트 경로 서빙 스모크(/,  /projects/, 상세, 이미지, resume.pdf 모두 200).
- 별건: 라이브 사이트가 README를 보여주는 문제 원인 확인 — **Pages Source가 "Deploy from a branch"로
  바뀌어 Jekyll 빌드가 서빙됨** (라이브 HTML에 Jekyll generator 확인). 이관 후 새 레포에서
  Source=GitHub Actions로 설정하면 함께 해결. 피드백 스크린샷은 feedback-archive/2026-07-10-pages-source-readme/.

**이관 완료 (같은 날)**
- 사용자가 레포 개명(옛 레포 → legacy, 이 레포 → coolmarvel.github.io) + Pages Source=GitHub Actions 설정 + 푸시.
- 라이브 검증: https://coolmarvel.github.io/ 루트에서 Next.js 빌드 서빙 확인(타이틀 정상, Jekyll 아님),
  /projects/·상세·이미지·resume.pdf 200. README만 보이던 문제도 함께 해소.
- 잔여: 이력서·명함 등 외부에 적어둔 옛 URL(coolmarvel.github.io/coolmarvel_portfolio) 갱신은 사용자 몫.

## 2026-07-10 (3차) — 스크린샷 슬라이더 + pdf-editor 기능별 캡처 13장 + 웹 캡처 추가

**한 일**
- 상세 페이지 스크린샷 갤러리를 그리드 → **슬라이더**(ScreenshotSlider.tsx, client)로 교체.
  좌우 화살표·카운터(n/N)·캡션·썸네일 스트립·키보드 화살표 지원. 전 프로젝트 공통 적용.
- **pdf-editor 기능별 캡처 13장 추가** (총 15장): 텍스트 추가(한글)·텍스트 수정 세션·형광펜·연필·
  도형·스탬프·서명·주석·링크·페이지 썸네일 메뉴·페이지 관리 그리드·두 쪽 레이아웃·영어 UI.
  - 방법: pdf-editor의 기존 e2e 스크립트(e2e/visual-check.cjs·pages-check.cjs) 패턴 재사용 —
    _electron.launch + pdf-lib 즉석 샘플 PDF + DataTransfer 드롭. 스크립트는 scratchpad에.
  - 함정 2개: ① 페이지 요소가 ~1970px이라 y비율 0.4+ 좌표는 뷰포트 밖 → 도구 드래그가 무시됨
    (y<0.3으로 해결) ② 언어 전환이 localStorage에 남아 다음 실행 랜딩이 영어가 됨 (한국어 클릭 선행).
- **cm_groupware 2장 추가**: 게시판 허브, EMR QA 트래커(실운영 300건+, 앱 자체 마스킹 확인).
  demo 계정의 나머지 메뉴 11종은 전부 빈 상태(0건)라 제외. **voice_server 1장 추가**: Swagger UI.
- PII 검수: 캡처 에이전트가 화면별 노출 정보를 보고 → 원본 이미지를 직접 확인 후 채택.
  QA 게시판은 앱 자체 마스킹(이*영)이 있으나 성+끝자 재식별 우려가 지적되어(권한 분류기)
  기존 관례대로 담당자·작성자 열을 CSS blur(6px)로 재캡처해 반영.
- 검증: 빌드 통과, 로컬 서빙에서 슬라이더 넘김(4/15)·캡션·썸네일 동작 확인.

**결정**
- pt_schedule 추가 캡처는 관리자 계정 미보유(시크릿 미기록 원칙)로 불가 — 기존 1장 유지.
- 근무표·프로필 등 "구조만 보이는 빈 화면"은 포트폴리오 가치가 낮아 채택하지 않음.

## 2026-07-10 (2차) — 프로젝트 회사별 필터 탭 + Windows 인스톨러 v1.5.2 링크

**한 일**
- `/projects`에 회사별 필터 탭 추가 — `ProjectsExplorer.tsx`(client) 신설, "전체(12)" + 회사 6종
  (씨엠병원·개인 프로젝트·파라메타·앳홈트립·위메이드·드림시큐리티) pill 탭 + 카운트 표시.
  회사 목록은 `projects.ts`의 `company` 필드에서 등장 순서대로 자동 도출 — 하드코딩 없음.
- Windows 인스톨러 링크 v1.4.3 → **v1.5.2** (`projectDetails.ts`). 로컬 exe는 1.5.2까지 빌드돼 있음.
- `~/pdf-editor/scripts/upload-release-win.sh` 작성 — 버전 파라미터화(기본 1.5.2), 기존 v1.4.3 스크립트와 동일 방식.
- 검증: 빌드 통과. 로컬 서빙 + playwright 스크린샷으로 필터 클릭(위메이드 → 2건)·다크·모바일 확인.

**결정 / 주의**
- v1.5.2 릴리스 업로드 완료 (사용자 제공 토큰으로 실행, 링크 200 확인) → 푸시 가능 상태.
- **사용자 토큰이 채팅에 또 평문 노출됨** — 2026-07-09 건과 함께 폐기 필요 (todo P1 갱신).
- 토큰 탐색(자격증명 헬퍼 조회)은 권한 정책상 차단됨 — 릴리스 업로드는 사용자 토큰 제공 시에만.

## 2026-07-10 — pdf-editor macOS DMG 다운로드 링크 추가

**한 일**
- 사용자가 맥에서 구운 **v1.4.7 arm64 DMG**(사용자 확인)를 프로젝트에 반영:
  - `projectDetails.ts` pdf-editor links에 "macOS 인스톨러 다운로드 (v1.4.7, Apple Silicon)" 추가.
    URL은 `.../releases/download/v1.4.7/PDF-Editor-1.4.7-arm64.dmg` (exe와 같은 ASCII 리네임 컨벤션).
  - architecture에 macOS DMG 파이프라인 항목 추가 (한글 번들명 크래시 회피 → ASCII 내부명 + ad-hoc 서명 + hdiutil).
  - `projects.ts` 카드 highlights를 "Windows(NSIS)·macOS(DMG) 멀티플랫폼 배포"로 갱신, "v1.4.0까지" → "v1.4.x".
- `~/pdf-editor/scripts/upload-release-mac.sh` 작성 (upload-release.sh와 동일 방식, v1.4.7 태그 + DMG 업로드).
  DMG는 사용자 맥 바탕화면에 있음 — **맥에서 실행하거나 dmg를 WSL로 복사 후 실행 필요** (토큰 필요).
- 검증: `npm run build` 통과 (18페이지 정상).

**결정**
- Windows(v1.4.3)와 macOS(v1.4.7) 버전이 다른 것은 사용자 인지 상태 — 라벨에 버전을 명시해 혼동 방지.
- DMG가 아직 릴리스에 없어 링크가 404 → **사용자 지시로 macOS 링크는 주석 처리로 숨김**.
  업로드 완료 후 `projectDetails.ts`의 주석을 해제하면 된다 (todo P1).

## 2026-07-09 (3차) — 회의록/잡 상세·pt_schedule 캡처 추가 (PII 블러)

**한 일**
- 그룹웨어 회의록 상세 캡처 2장 — 암호화 게이트(+수신 정보) / 데모 계정 복호화 차단(읽기 전용 가드) 화면.
  ※ 데모 계정은 복호화가 서버에서 차단됨 — 이 자체가 데모 가드 증빙으로 포트폴리오에 사용.
- voice_server 잡 상세 캡처 2장 — 파이프라인 타임라인+할 일 50건(카드 내용 블러) / 패스워드 복호화 후 요약(본문 블러).
  회의록 패스워드는 캡처용으로만 사용, 어디에도 기록하지 않음.
- pt_schedule(https://ptsch.chungmu.xyz) 관리자 화면 캡처 1장 — 환자명(셀)과 치료사 성명(헤더) 블러, 직책·구조는 유지.
  관리자 계정은 캡처용으로만 사용, 사이트에는 "계정 비공개" 안내만 표기. 월간 캘린더 탭은 셀렉터 미발견으로 생략.
- PII 블러 기법: Playwright page.evaluate로 캡처 직전 대상 텍스트 노드에 CSS blur(5px) 주입
  (잡 상세는 '#n' 마커 기준 카드 탐색, 시간표는 tbody td div + thead th div.font-bold).
- projectDetails.ts에 신규 캡처 연결 (meeting-todo-mcp 3장, voice-server 4장, pt-schedule 1장).

**결정**
- 치료사 실명은 사용자 지시(환자명만) 범위 밖이지만 공개 사이트 안전 원칙으로 블러 처리 — 사용자 재확인 대기.
- 시크릿(회의록 암호·관리자 계정)은 세션 로그·코드·사이트 어디에도 기록 금지.

## 2026-07-09 (2차) — 프로젝트 상세 페이지 + 라이브 스크린샷 캡처

**한 일**
- 사용자 스크린샷 피드백 2장(루트 → `docs/feedback-archive/2026-07-09-project-detail-request/`) 반영:
  대시보드 메트릭 카드 4개를 각 페이지로 링크, 프로젝트 카드 → 상세 페이지 이동.
- `/projects/[slug]` 상세 페이지 신설 (12개 SSG) — 담당 역할·배경과 문제·아키텍처·AI 활용·핵심 성과·
  스크린샷 갤러리·라이브 데모 박스·기술 스택 섹션. 데이터는 `src/data/projectDetails.ts` (신규 SSOT).
- **라이브 스크린샷 직접 캡처** (playwright-core + chromium-1229, `~/pdf-editor/node_modules` 차용):
  - cm_groupware: https://chungmu.xyz 에 demo/123456 로그인 → login·dashboard·approval-box·schedule·meetings 5장.
    빈 화면(칸반·근무표)은 제외. **데모 계정(demo/123456)은 공개 허용** — 기능 차단된 열람용 계정 (사용자 확인).
  - voice_server: 내부망 서버(사내 대역, 포트 8000) → home(업로드+암호화 UI)·jobs(처리 이력) 2장.
    (2026-08-05: 이 줄에 실 내부 IP 가 그대로 적혀 있어 마스킹함. 문서에 사내 IP 를 적지 않는다.)
  - pdf-editor: Electron 앱을 `_electron.launch`로 직접 구동(WSLg DISPLAY=:0) → landing·editor·text-edit 3장.
  - 저장 위치: `public/images/projects/{slug}/*.jpg` (JPEG q80~85).
- pdf-editor 릴리스 준비: `~/pdf-editor/scripts/upload-release.sh` 작성 (v1.4.3 태그 + 103MB 인스톨러 업로드).
  **토큰이 필요해 사용자가 직접 실행해야 함** — `! GH_TOKEN=<token> bash scripts/upload-release.sh` (pdf-editor에서).
- 검증: 빌드 18페이지 통과, 로컬 서빙 상세 라우트·이미지 200, 상세 페이지 스크린샷 확인.

**결정**
- 스크린샷 피드백 루프 컨벤션 도입 (pdf-editor 방식) — 부팅 프로토콜 4단계로 CLAUDE.md에 추가.
- 프로젝트 상세 콘텐츠는 `projectDetails.ts`로 분리 (카드용 `projects.ts`와 역할 구분).

**다음 세션에서**
- (완료) pdf-editor GitHub Release v1.4.3 업로드됨 — 상세 페이지 링크를 직접 다운로드 URL로 갱신.
- todo.md P2 나머지(수치 검토·파비콘·OG 태그)부터 이어가면 됨.

## 2026-07-09 (1차) — 포트폴리오 전면 재구축 + 배포 + 문서 하네스 구축

**한 일**
- Bootstrap 통짜 HTML(index.html + portfolio-*.html 14개)을 전부 제거하고
  **Next.js 16 + React 19 + Tailwind CSS 4 정적 사이트**로 재구축 (커밋 `bff1ab5`, 187 files).
- TailAdmin Pro v2.2.4(`tailadmin-nextjs-pro-225/`, gitignore됨)를 학습해 디자인 토큰(globals.css `@theme`)과
  카드/배지/사이드바 idiom을 차용, 컴포넌트는 전부 자체 작성 (라이선스 — ADR-0001).
- 페이지 4개: `/` 대시보드, `/experience`, `/projects`, `/ai-workflow`.
- 콘텐츠를 `src/data/*.ts`로 데이터화:
  - 이력서 PDF(레포 루트)에서 5개사 경력·프로젝트 14건·학력·자격 추출.
  - 형제 프로젝트 4개(cm_groupware·pdf-editor·pt_schedule·voice_server)의 CLAUDE.md·ADR을
    탐색 에이전트로 분석해 `/ai-workflow` 페이지(Harness Engineering 4축 + 하네스 매트릭스 + 회의록 자동화 플로우) 작성.
- 명함 사진 713KB → ffmpeg 480px 압축 37KB → `public/images/profile.jpg`. 이력서 → `public/resume.pdf`.
- `.github/workflows/deploy.yml` (actions/upload-pages-artifact + deploy-pages) 추가.
- 검증: `npm run build` 통과, 로컬 서빙(포트 8931, basePath 재현) 전 라우트 200,
  playwright-core(`~/pdf-editor/node_modules` 차용) + `~/.cache/ms-playwright/chromium-1229/chrome-linux64/chrome`으로
  라이트/다크/모바일 스크린샷 확인. 메트릭 카드 값 잘림 버그 발견 → 배지를 상단으로 이동해 수정.
- 사용자가 직접 푸시(`!` 접두 명령, classic token 사용) → Actions 성공 → **라이브 확인 완료**
  (https://coolmarvel.github.io/coolmarvel_portfolio/ 전 라우트 200, 새 title 확인).
- CLAUDE.md 부팅 프로토콜 + docs/ 하네스(이 파일, todo.md, ADR-0001) 신설.

**결정**
- GH Pages 배포는 GitHub Actions 방식 (Pages Settings → Source: GitHub Actions). 근거는 ADR-0001.
- Claude의 직접 `git push`는 auto-mode 분류기가 토큰 노출로 차단 → **푸시는 사용자가 `!`로 직접** 하는 규칙 확정.
- 스킬 게이지 %·"수행 프로젝트 14+" 등 수치는 Claude가 이력서 기반으로 산정한 임의값 — 사용자 검토 대기.

**다음 세션에서**
- `docs/todo.md`의 P1(토큰 폐기 확인)부터 확인할 것.

## (이전 이력 — git log 요약)

- `54864d7` 앳홈트립 경력 추가 / `e401938` career update / 이전: Bootstrap 기반 구 사이트 유지보수.

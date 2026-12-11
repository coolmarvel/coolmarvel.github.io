# TODO

> P1 = 즉시 / P2 = 다음 세션 / P3 = 여유 있을 때 / P4 = 아이디어

## P1
- [x] sh e-Consent 공개 복원 및 v0.2.14 갱신 — 2026-11-12 완료 (스크린샷 28장 재촬영·생성, 프레임리스 타이틀바 및 실기 피드백 개선 반영, 카드 및 상세 주석 해제).
- [x] PDF 두 프로젝트 재촬영·글 갱신·2.0.0 설치 파일 교체 — 2026-10-13 완료(포트폴리오 레포 릴리스 `pdf-editor-v2.0.0`).
- [ ] PDF Editor macOS 2.0.0 DMG — 맥에서 `apps/desktop` 의 `dist:mac` 빌드 후 릴리스에 올리면 pdf-editor 상세의 v1.5.2 DMG 링크 2개를 교체.
- [ ] PDF Editor Live 운영 화면으로 로그인·가입 캡처 — 로컬은 Mock 버튼이 보여 제외함. 운영 계정으로 찍으면 Google·Kakao·Naver 버튼이 보이는 화면을 추가할 수 있다.
- [x] 릴리스 업로드 4건 — 2026-10-08 완료(사용자 지시로 Claude 가 `gh release create` 실행, 네 URL 206 확인, 링크 주석 해제).
      file-converter v1.5.1 · sh-compositor v1.2.1 · 포트폴리오 레포 `sh-econsent-v0.2.11` · `sh-form-designer-v0.1.9`.
- [ ] 그린 그림 2장(런처 업데이트 창·디자이너↔서버↔앱 구성도, scratchpad 에만 있음)을 econsent·designer 스크린샷에 넣을지 결정 — 넣으면 캡션에 "그림" 명시.
- [x] file-converter v1.3.2 GitHub Release 업로드 — 2026-07-13 완료 (WSL에 gh 설치 + 웹 인증 후
      Claude가 릴리스 생성·업로드·배포·링크 200 검증까지 수행).
      https://github.com/coolmarvel/file-converter/releases/tag/v1.3.2
- [ ] file-converter macOS DMG — 맥 빌드 환경 확보 후 x64/arm64 DMG를 릴리스에 올리고
      `projectDetails.ts`의 주석 처리된 DMG 링크 2줄 해제.
      (빌드 가이드: `~/file-converter/docs/guides/packaging.md`)
- [ ] **노출된 GitHub classic token 폐기 확인** — 2026-07-09 건에 이어 **2026-07-10에도 새 토큰이
      채팅에 평문 노출됨** (v1.5.2 릴리스 업로드에 사용). 두 토큰 모두
      https://github.com/settings/tokens 에서 삭제 확인 후 이 항목을 지울 것.
- [x] pdf-editor v1.5.2 Windows 릴리스 업로드 — 2026-07-10 완료, 링크 200 확인.
      https://github.com/coolmarvel/pdf-editor/releases/download/v1.5.2/PDF-Editor-Setup-1.5.2.exe
- [x] pdf-editor v1.5.2 DMG 릴리스 업로드 — 2026-07-10 완료, x64/arm64 링크 200 확인.
      `projectDetails.ts`에는 x64/arm64 DMG 링크를 추가함. 로컬 파일:
      `/Users/iseonghyeon/Desktop/cm_hospital/pdf-editor/release/PDF편집기-1.5.2-x64.dmg`,
      `/Users/iseonghyeon/Desktop/cm_hospital/pdf-editor/release/PDF편집기-1.5.2-arm64.dmg`.
      업로드 자산명은 각각 `PDF-Editor-1.5.2-x64.dmg`, `PDF-Editor-1.5.2-arm64.dmg`.

## P2
- [x] 회사 프로젝트 11건·경력·홈·AI 워크플로우 글 1인칭 다듬기 — 2026-10-08 2차 완료. 링크 순서 규칙은 `src/lib/links.ts` 가 정렬(저장소 → Windows → macOS → 기타 → 접속).
- [ ] DESIGN.md Core v2 승격 — 대화형 세션에서 `omd:init` 재실행 → prepare-review/approve/compile --adopt (ADR-0002 대안 C).
- [ ] 홈 히어로 문구(`profile.headline/subheadline`)·OG 이미지 문구 사용자 검토.
- [x] pdf-editor GitHub Release 업로드 — 2026-07-09 완료.
      https://github.com/coolmarvel/pdf-editor/releases/download/v1.4.3/PDF-Editor-Setup-1.4.3.exe
- [ ] 대시보드 수치 사용자 검토 — 스킬 게이지 %(`skills.ts`, C#/.NET 65 포함), "수행 프로젝트 14+"·
      핵심 지표(`profile.ts`)는 Claude 산정 임의값. 사용자 감각에 맞게 조정.
- [ ] 기술 스택 목록 사용자 검토 — `src/data/techStack.ts` 54종(6그룹, 2026-08-28 Fastify·Drizzle·Vite·Caddy·OAuth 2.0·oh-my-design, 2026-09-07 WPF 추가). 빠진 스택·안 쓰는 스택 정리 필요. 새 아이콘이 필요하면 simple-icons 에서
      추출(방법은 session-log 2026-08-05 2차).
- [x] 파비콘 — 2026-07-10 완료. `src/app/`에 icon.svg(브랜드 그라데이션 + `</>` 모노그램)·
      favicon.ico·apple-icon.png 추가, 빌드 검증 완료.
- [ ] 총 경력 계산 방식 확정 — 현재 2022.05부터 연속(4년 3개월). 이력서(사람인, 공백 제외 4년)와
      맞추려면 `src/lib/career.ts`를 재직 기간 합산으로 변경.
- [x] OG 메타태그 — 2026-08-28 완료(`public/og.png`, metadataBase, twitter, JSON-LD Person).

## P3
- [ ] 프로젝트 스크린샷 — 구 사이트가 갖고 있던 프로젝트 이미지들(GAIA 등)은 git 히스토리(`54864d7` 이전)에 남아 있음.
      필요하면 `git show 54864d7:assets/img/...`로 복구해 프로젝트 카드에 이미지 섹션 추가.
- [x] 프로젝트 상세 페이지 — 운영 중(2026-08-28 sections·usage·이전/다음 내비 추가).
- [x] sitemap.xml / robots.txt — 2026-08-28 `app/sitemap.ts`·`app/robots.ts` 로 생성.

## P4
- [x] sh-auto-trader(v0.1.15 → v0.1.50) 갱신 — 2026-12-08 최초 추가(10장) → 2026-12-11 전면 갱신 완료(분봉 하루 1% 손실 예산 `i1`·`i1x`, 21건 정량 분석, 4개 계좌 24시간 실시간 모의투자 M3·배포 계좌·자동 시작, 읽기 전용 Docker 웹 대시보드 `localhost:8765` 실화면 17장 재촬영, 테스트 213건·수용 사례 71건·매트릭스 반영).
- [ ] sh-auto-trader 추후 갱신 시점 — 모의투자 14일 무사고 운영 확인(2026-12-24 예정)이 끝나거나, 대시보드 쓰기 긴급 정지 API, 새 배포 폴드/벤치 세대, 또는 실계좌 전환(M6)이 열리면 모의투자 운영 결과 및 상세·매트릭스 수치 갱신.
- [x] murim-idle(무림 방치록) v0.5.6 갱신 및 취미 복원 배경 반영 — 2026-11-26 완료(스크린샷 47장, 차등 업데이터·Spine 알파 보정·핫패스 최적화·개편 `/admin` 반영, 서비스 종료된 '요괴사냥꾼 키우기' 개인 취미 복원작 안내 및 설치본 비공개 유지).
- [ ] sh-video-editor 갱신 시점 — 개발 중(v0.1.10). 새 설치 파일이 나오면 그 레포 릴리스(`gh release create v<ver> … --repo coolmarvel/sh-video-editor`, 사용자 지시가 있을 때)와 `projectDetails.ts` 링크·글의 버전·테스트 수치 갱신.
      웹 버전을 공개 배포하면 `demo`·"접속" 링크 추가. 스크린샷은 session-log 2026-10-16 절차(WSLg + `_electron`, 새 user-data-dir). 0.1.10 결함 목록도 같은 항목에 있음.
- [ ] sh-design-system 갱신 시점 — 버전이 오르거나 WPF·Avalonia 부품 스타일이 생기면 상세 갱신. 쇼케이스는 `npm run deploy:site`(그 레포)로 재배포하고, 캡처는 `FONTCONFIG_FILE` 임시 설정으로 Windows 글꼴을 붙여 찍는다.
- [ ] 두 레포 LICENSE 가 "All rights reserved / UNLICENSED" 인 채로 public 이다 — 의도한 것인지 사용자 확인(포트폴리오 글에는 영향 없음).
- [ ] sh-ip-scanner "실제 전산 자산 파악에 쓰고 있다" 문구 — 그 레포 todo 에 Windows 실환경 검증(한글 PC명 포함)이 아직 열려 있음. 실사용 여부 사용자 확인.
- [ ] file-converter 배경 제거 라이브러리(@imgly/background-removal)가 AGPL-3.0 — 공개 설치 파일 배포 중이라 라이선스 검토(그 레포 todo P3).
- [x] sh-econsent·sh-form-designer·sh-compositor 카드 — 2026-10-07 추가(featured, 스크린샷 13/30/21, 매트릭스 15열). file-converter 는 v1.5.1 로 재촬영 20장.
- [ ] sh-econsent·sh-form-designer 갱신 시점 — 두 레포는 같은 날 짝으로 올라간다(엔진 ShForm 0.1.9 ↔ econsent 0.2.11). 한쪽 버전이 오르면 두 카드·매트릭스·설치 파일 링크를 같이 갱신.
      스크린샷은 각 레포 `SH_PORTFOLIO_DIR=docs/screenshots dotnet test … --filter PortfolioScreenshots` 재실행 + designer 는 `SH_FORM_UI_SNAPSHOTS` 갤러리(session-log 2026-10-07).
- [ ] sh-compositor 갱신 시점 — macOS 빌드(가이드만 있음)나 v1.3 이 나오면 상세·매트릭스 갱신. 캡처는 scratchpad `sc/shots.mjs` 절차(session-log 2026-10-07) 재실행.
- [ ] 홈 대표 프로젝트 — `featured` 가 10개(econsent·designer·compositor·messenger·web-editor·remote-assist·pdf-editor-live·cm-groupware·meeting-todo-mcp·gaia-backoffice)라 앞 4개만 노출. 사용자 취향에 따라 조정.
- [ ] remote-assist 카드 갱신 — 맥 dmg 가 0.1.15 로 재빌드되거나 M3(지원자 로그인·이력 표)가 들어오면 `projectDetails.ts` 상세·매트릭스 갱신. 맥 앱 스크린샷은 맥 세션에서 캡처(현재 없음).
- [x] sh-messenger 카드 — 2026-09-21 추가(v0.3.7, featured, 스크린샷 25장, 매트릭스 12열, 친구 추가 아이디 4개 공개) → 2026-11-26 v0.4.2 갱신 완료(데스크톱·웹/모바일 PWA 스크린샷 35장, 양측 AES-256-GCM 암호화·180일 보관·예약/멘션/스포·동시 로그인·Windows v0.4.2 설치 파일 및 `/app/` 라이브 링크 반영).
- [ ] sh-messenger 추후 갱신 시점 — 맥 Developer ID 서명·자동 업데이트가 붙거나 새 마이너 버전이 나오면 `projectDetails.ts` 상세·매트릭스·설치 파일 링크(현재 0.4.2 exe)를 갱신.
- [x] sh-web-editor 카드 — 2026-09-09 추가(v1.0.5, featured, 스크린샷 22장, 매트릭스 11열). jazz-community(보일러플레이트) 는 완성도가 오르면 카드 후보. sh-econsent 는 2026-10-07 사용자 요청으로 추가됨(아래).
- [ ] sh-web-editor 갱신 시점 — 양식 서버를 공개 데모에 붙이거나(ADR-0005 후속), 차트·터치 표 편집이 들어오면 상세·매트릭스 갱신. 스크린샷은 scratchpad `test.mjs` 절차(session-log 2026-09-09) 재실행.
- [ ] 형제 프로젝트에 새 ADR/기능 생기면 `/ai-workflow`·`projects.ts` 반영.
- [x] sh-ip-scanner 인스톨러 다운로드 링크 — 2026-08-05 완료. 저장소가 public 이라 릴리스도
      그쪽(`coolmarvel/sh-ip-scanner` v1.0.1)에 올렸고, 상세 페이지에 다운로드 버튼 추가.
      https://github.com/coolmarvel/sh-ip-scanner/releases/tag/v1.0.1
      (단, **Windows 실환경 설치·스캔 검증은 아직** — sh-ip-scanner todo P1.)
- [x] dicom-studio 저장소 public 전환 — 2026-08-15 완료. 히스토리에 있던 병원망 Oracle PACS
      주소를 `git filter-repo` 로 마스킹한 뒤, **레포 삭제 후 재생성**해서 공개
      (force push 만으로는 옛 커밋이 SHA 직접 접근으로 남는 걸 확인 — 아래 항목 참고).
      릴리스가 `coolmarvel/dicom-studio` v1.4.0 으로 이관되어 이 레포의
      `dicom-studio-v1.4.0` 태그·릴리스는 삭제함.
- [ ] dicom-studio 새 버전 릴리스 시 — 저장소가 public 이라 그쪽 레포 릴리스에 올리고
      `projectDetails.ts` 다운로드 링크(현재 v1.4.0) 갱신.
- [ ] sh-dicom-studio 새 버전 릴리스 시 — 저장소가 public 이라 그쪽 레포 릴리스에 올리고
      `projectDetails.ts` 다운로드 링크(현재 v1.0.1)와 학습교재 PDF 링크 갱신.
- [ ] 이력서 PDF 갱신 시 `public/resume.pdf` 교체 + `src/data/` 동기화.
- [ ] 방문 통계(GoatCounter 등 무료 정적 친화 도구) 검토.
- [ ] **공개 레포 git history 에 남은 내부 IP** — `docs/session-log.md` 의 voice_server 줄에 사내
      내부 IP(포트 8000)가 평문으로 있었고 2026-08-05 에 마스킹했지만, **과거 커밋에는 그대로 남아
      있다.** 이 레포는 이미 public 이라 지금도 열람 가능한 상태.
      - **주의**: `git filter-repo --replace-text` + force push 만으로는 부족하다. 2026-08-15
        dicom-studio 작업에서 확인한 바로, force push 로 밀려난 옛 커밋은 GitHub 에 남아
        `gh api repos/<owner>/<repo>/commits/<옛SHA>` 로 내용이 그대로 읽힌다. 확실히 지우려면
        **레포 삭제 후 재생성**하거나 GitHub 지원팀에 GC 를 요청해야 한다.
      - 다만 이 레포는 dicom-studio 와 달리 **삭제 비용이 크다** — GitHub Pages 설정,
        Actions 배포 이력, `dicom-studio-v1.4.0` 외 릴리스 자산, 사용자 사이트 도메인 연결이
        모두 딸려 있다. 삭제·재생성 대신 지원팀 GC 요청이 현실적. 사용자 판단 후 진행.

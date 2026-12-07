# Demo/Beta 디자인 정비와 간격 QA · 2026-12-07

기준 main a4a16dc. 375×760 최대 데스크톱 모바일 프레임, 스크롤바 숨김, 기존 인증/추천/참가/DB 정책 유지.

- 추천 카드: 4/8/12/16px 간격 토큰, 흰색 카드, 16px 모서리, 추천 후보 수 및 확인한 경기 수, 기존 규칙 기반 추천 이유.
- 상세: 44px 탭/버튼 기준, 모집 포지션 경기장 대비와 마감 표시, 정보와 하단 행동 사이 간격.
- 3탭 내비게이션의 버튼 높이와 간격 정리. 별도 로그인/운영자/보고서 디자인 변경 제외.
- 데이터 수집, 결제, 서버 변경 없음. 모바일 후보 목록은 기존 한 경기 탐색 유지.

기존 CI의 demo-workflow.spec.cjs에 320×568, 375×760, 390×844, 430×932, 1440×900 간격 회귀 검사를 추가한다. 카드 경계/겹침, 실제 계산 간격, 가로 넘침, CTA 높이/가시성, 필터 시트, 상세 버튼 영역, 포지션 카드 경계/겹침, 복귀 초점, 탐색 상태를 검증하고 화면 PNG를 생성한다.

실행: `npx playwright test --project=chromium tests/e2e/demo-workflow.spec.cjs --grep "design spacing QA"`

실행 결과는 이 변경의 GitHub Actions 기준으로 판정한다. 실제 기기, 실계정, 실제 브라우저 200% 확대 및 시각적 승인 별도. 기존 스크린샷 기준은 갱신하지 않는다.

## 병합 후 확인 · 2026-12-07

[제품 `main` `083282d`](https://github.com/dohyunkimmm/footmate/commit/083282daea04588d102b0777d35942e37fdeb609)의 [FootMate QA #47832362392](https://github.com/dohyunkimmm/footmate/actions/runs/47832362392)에서 Change Impact·Regression 36·Browser E2E + axe·Deploy Cloudflare·Production Smoke가 모두 성공했습니다(Docs-only QA 생략). [#980](https://github.com/dohyunkimmm/footmate/pull/980) 병합 후 기준이며 개별 수동 시각 승인·실기기·실제 브라우저 확대·실계정 검증 또는 독립 Cloudflare 배포 객체 조회는 아닙니다.

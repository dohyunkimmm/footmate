# Comparison table spacing QA — 2026-12-07

Scope: /demo and /beta comparison and detail facts only. No backend, eligibility, ranking, auth or join changes.

- 12px vertical and 8px horizontal padding; compact <=360px: 8px/6px.
- First column 72–80px; equal remaining columns; 44px minimum row target.
- Header top aligned, body vertically centered. Subtle vertical dividers, 14px text (13px compact), tabular numerals, natural Korean word wrapping.
- Date and time split into two lines from unchanged formatted value.
- Detail facts: 44px minimum, 8px vertical padding and 8/12px column gap.
- Five viewport tests: long Korean titles/venues, cell geometry, 200% comparison text size, accessible buttons and detail facts. Existing regression tests preserved.
- Browser emulation is not physical-device verification. Merge after mandatory CI and verify production smoke.

## First CI follow-up
Chromium measured the first column at 117–135.33px at four non-compact widths because fixed table layout did not honor the mixed percentage clamp as intended. Use explicit 80px (72px compact) with the same geometry assertions; do not relax the tests. Run 47827942591: 26 passed, 4 failed in demo workflow; the 320px comparison test passed.

## 병합 후 확인 · 2026-12-07

[제품 `main` `083282d`](https://github.com/dohyunkimmm/footmate/commit/083282daea04588d102b0777d35942e37fdeb609)의 [FootMate QA #47832362392](https://github.com/dohyunkimmm/footmate/actions/runs/47832362392)에서 Change Impact·Regression 36·Browser E2E + axe·Deploy Cloudflare·Production Smoke가 모두 성공했습니다(Docs-only QA 생략). [#981](https://github.com/dohyunkimmm/footmate/pull/981) 병합 후 기준이며 개별 수동 시각 승인·실기기·실제 브라우저 확대·실계정 검증 또는 독립 Cloudflare 배포 객체 조회는 아닙니다. 초기 비교표 CI 실패 기록은 그대로 보존합니다.

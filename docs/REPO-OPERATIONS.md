## 2026-12-07 · main 목록·폴더 클렌징·문서 동기화

- [제품 `main` `083282d`](https://github.com/dohyunkimmm/footmate/commit/083282daea04588d102b0777d35942e37fdeb609) 재귀 트리(`truncated=false`): **파일 283개·디렉터리 37개**, 루트 파일 13개·최상위 폴더 8개, `docs/` 38개. 기존 문서만 수정하므로 인벤토리 수는 유지됩니다.
- 작업 브랜치 생성 전 원격 브랜치 **135개**(main 포함), 열린 PR **2건**([#976](https://github.com/dohyunkimmm/footmate/pull/976) Wrangler 4.171.0, [#977](https://github.com/dohyunkimmm/footmate/pull/977) OIDC 5.0.1), 열린 이슈 [#611](https://github.com/dohyunkimmm/footmate/issues/611) **1건**. 현재 package.json은 Wrangler ^4.165.0·OIDC 4.0.9·제품 6.0.0입니다. 열린 의존성 PR은 아직 반영되지 않았습니다.
- [#973](https://github.com/dohyunkimmm/footmate/pull/973) JWT 감사 정규식 오탐 수정, [#978](https://github.com/dohyunkimmm/footmate/pull/978) 데스크톱 375×760 최대 모바일 프레임 및 글씨 크기 조정, [#979](https://github.com/dohyunkimmm/footmate/pull/979) 스크롤 동작 유지·스크롤바 숨김, [#980](https://github.com/dohyunkimmm/footmate/pull/980) 추천·상세 디자인과 간격 QA, [#981](https://github.com/dohyunkimmm/footmate/pull/981) 비교표·상세 정보 간격 개선이 병합됐습니다.
- 기준 SHA의 [FootMate QA #47832362392](https://github.com/dohyunkimmm/footmate/actions/runs/47832362392): Change Impact·Regression 36·Browser E2E + axe·Deploy Cloudflare·Production Smoke **SUCCESS**, Docs-only QA **SKIPPED**. 이번 문서 PR의 QA, 실기기·실제 브라우저 200% 확대 또는 Cloudflare 배포 객체의 독립 SHA 검증과 구분합니다.
- 동일 Git blob은 적용 이력 SQL 2쌍뿐입니다. 파일명 기준 임시 파일·빌드 산출물은 발견되지 않았습니다. 보고서 전용 `qa/`·`src/case-study/` 분리 유지, 추가 삭제 확정 **0건**. 브랜치·태그·SQL·스냅샷·이력은 보존하며 새 패치 동등성 감사 및 외부 영구 백업은 미실시입니다.
- [보고서 `main` `f5b99ca`](https://github.com/dohyunkimmm/footmate-case-study/commit/f5b99cafff2e964c5d6d4d8dd148ce72753be637) 재귀 트리: 파일 117개·디렉터리 15개. 별도 저장소 변경 없음. #611 실서명 JWT·운영자 TOTP MFA는 OPEN 유지하며 운영 DB/Advisor를 새로 조회하지 않았습니다.

경로별 파일 수: .github/ 5, api/ 2, docs/ 38, scripts/ 11, src/ 87, supabase/ 36, tests/ 89, worker/ 2, 루트 13. 기존 [문서 인덱스](README.md)에서 최신 QA 및 보존 증빙 링크를 보완합니다. 이름·SHA 점검은 모든 파일의 런타임 사용 여부를 입증하지 않습니다.

---

## 2026-11-26 · 병합 후 QA와 운영 DB 읽기 전용 재점검

- [PR #972](https://github.com/dohyunkimmm/footmate/pull/972) `main` [`ee0d24d`](https://github.com/dohyunkimmm/footmate/commit/ee0d24d22121e755481fa8e876e642c7b3c28ad5) 병합 후 [Docs-only QA #45770212986](https://github.com/dohyunkimmm/footmate/actions/runs/45770212986)와 [전체 브랜치 감사 #45770213031](https://github.com/dohyunkimmm/footmate/actions/runs/45770213031) **SUCCESS**. 제품 배포·스모크는 문서 변경으로 생략. 파일 281개·디렉터리 37개 유지.
- 운영 `footmate-beta` ACTIVE_HEALTHY. `public` RLS 16/16, SECURITY DEFINER 38개 전부 search_path 지정, 익명 EXECUTE 0개, 인증 EXECUTE 21개, 사용자 수정 가능 raw_user_meta_data 정책 참조 0개, 활성 Cron 3개.
- 기존 읽기 전용 DB 회귀 검사 `definer-rpc-readonly-guards.sql`, `rls-operator-readonly-roles.sql`, `pgnet-boundary-readonly.sql`의 마지막 PASS 표식을 확인했습니다(모의 JWT claims/실제 DB 역할, 트랜잭션 rollback). 운영자 RPC 11개씩 비운영자 AAL2·운영자 AAL1 거부, auth.uid 누락 8개 거부, RLS 읽기 경계 및 Cron/확장 카탈로그 검증. 식별자 출력은 억제했습니다. 실제 서명 Auth 세션 검증은 아닙니다.
- `rls-advisor-readonly.sql`의 기존 대소문자 구분 정규식은 PostgreSQL의 `SELECT auth.jwt() AS jwt`를 직접 호출로 잘못 분류(11건)했습니다. 대소문자 무시로 래핑된 호출을 먼저 제거한 뒤 남은 직접 호출을 탐지하도록 수정했습니다. 운영 읽기 전용 재검사: 실행 가능 definer 21개 중 flag 0, 운영자 guard 11개 중 flag 0, 대상 정책 14개 중 직접 JWT 호출 flag 0. 대문자·소문자 래핑, 직접 호출, 혼합 호출 합성 사례 4/4 예상값 일치. 이 검사는 문자열 기반 보조 지표이며 Advisor 또는 인가 E2E를 대체하지 않습니다.
- Security Advisor WARN 23(인증 SECURITY DEFINER 21, pg_net 1, 유출 비밀번호 보호 1), INFO 2(정책 없는 RLS); Performance INFO 8(미사용 인덱스); Health 0. 기존 무료 플랜 제약 예외 유지. 경고 자체는 미해결.
- [#611](https://github.com/dohyunkimmm/footmate/issues/611) 실서명 JWT/TOTP, refresh·회복 검증은 승인된 전용 계정과 현행 TOTP/실제 세션 증빙 부재로 OPEN 유지합니다. 운영 DB·스키마·데이터·권한·Cron·요금제 변경 없음.

---

## 2026-11-26 · main 목록·미반영 사항·운영 근거 동기화

- [제품 `main` `c24ee256`](https://github.com/dohyunkimmm/footmate/commit/c24ee256b0fc9c980795792cab38ce871fe4c840)의 잘리지 않은 재귀 트리: **파일 281개·디렉터리 37개**, 루트 파일 13개·최상위 폴더 8개. `docs/` 36개. 이 문서 변경은 기존 파일만 수정하므로 파일 수는 변하지 않습니다.
- 작업 브랜치 생성 전 원격 브랜치 **133개**(main 포함), 열린 PR **0건**, 열린 이슈 [#611](https://github.com/dohyunkimmm/footmate/issues/611) **1건**. 11월 20일 패치 감사는 당시 기록으로 유지하며 새로운 전체 패치 동등성 판정이나 외부 영구 백업을 완료했다고 주장하지 않습니다.
- [#967](https://github.com/dohyunkimmm/footmate/pull/967) 추천 카드·조건 요약·포지션/전체 잔여석, [#968](https://github.com/dohyunkimmm/footmate/pull/968) 후보 상세 복귀 초점, [#969](https://github.com/dohyunkimmm/footmate/pull/969) Wrangler 4.165.0, [#970](https://github.com/dohyunkimmm/footmate/pull/970) 데스크톱 390px 폰 프레임 유지, [#971](https://github.com/dohyunkimmm/footmate/pull/971) 기본 높이의 후보 간격 개선이 병합됐습니다. 중복 의존성 PR [#966](https://github.com/dohyunkimmm/footmate/pull/966)은 미병합 종료이며 #969로 반영됐습니다.
- 기준 SHA의 [FootMate QA #45608267525](https://github.com/dohyunkimmm/footmate/actions/runs/45608267525): Change Impact·Regression 36·Browser E2E + axe·Deploy Cloudflare·Production Smoke **SUCCESS**, Docs-only QA **SKIPPED**. 이번 문서 PR의 별도 QA나 Cloudflare 배포 객체의 독립 SHA 검증을 대신하지 않습니다.
- 동일 blob은 적용 이력 SQL 2쌍뿐이며 명백한 임시 확장자 파일은 없습니다. 보고서 전용 `qa/`·`src/case-study/`는 분리 유지. 파일·폴더·브랜치 삭제, 이력 재작성, DB·권한·요금제 변경 **0건**. 일회성 원본 보존 워크플로는 [#965](https://github.com/dohyunkimmm/footmate/pull/965)에서 이미 제거했습니다.
- [보고서 `main` `f5b99ca`](https://github.com/dohyunkimmm/footmate-case-study/commit/f5b99cafff2e964c5d6d4d8dd148ce72753be637): **117개 파일·15개 디렉터리**. 보고서 원본·발표자료는 별도 저장소가 정본입니다. 실서명 JWT·운영자 TOTP MFA E2E는 승인된 테스트 세션 증빙 부재로 #611 미완료 유지. 새 운영 DB/Advisor 조회는 수행하지 않았습니다.

---

## 2026-11-20 · 브랜치 전수 감사 및 과거 PR 원본 보존

- [PR #963](https://github.com/dohyunkimmm/footmate/pull/963) 문서 동기화와 [PR #964](https://github.com/dohyunkimmm/footmate/pull/964) 원본 SHA 보존 워크플로는 **필수 QA 통과 후 `main` 병합**됐습니다. [최신 전수 Git 감사 #44694618167](https://github.com/dohyunkimmm/footmate/actions/runs/44694618167) 결과: 실행 시 비기본 브랜치 132개(임시 PR 브랜치 포함), 패치 동등 8개(병합 PR 6개·미병합 종료 PR 2개), 고유 패치 124개, 조상 관계로 정리 가능한 브랜치 0개, 현재 `main`과 정확히 동일한 tip tree 0개.
- [태그 보존 Actions #44697137487](https://github.com/dohyunkimmm/footmate/actions/runs/44697137487) **SUCCESS**. 병합된 PR #5·#7·#8·#9·#12·#13의 각 HEAD SHA를 `archive/merged/20261120/pr-<번호>/<브랜치>` 경로에 **여섯 개 검증 태그**로 보존했습니다. 태그 값과 각 기존 브랜치의 SHA가 일치했고, 기존 브랜치는 삭제하지 않았습니다. 서비스 코드·SQL·배포 소스 변경 0건.
- 이 정리 작업은 일회성 워크플로 `.github/workflows/archive-merged-six-once.yml`을 완료 뒤 [#965](https://github.com/dohyunkimmm/footmate/pull/965)에서 제거했습니다. **오프-GitHub 영구 bundle 백업과 외부 참조 확인은 여전히 미완료**이므로 자동 ref 대량 삭제·force rewrite는 하지 않습니다. 상세 원본/보존 결정은 [현황](REPOSITORY-STATUS-20261120.md)을 참조합니다.

---

## 2026-11-20 · 제품 저장소·운영 배포·외부 보고서 정합성

- [`main` `720ffc4`](https://github.com/dohyunkimmm/footmate/commit/720ffc45948b0b2d8e95f658f65b4883e8af246a) 재귀 트리 `truncated=false`: 파일 **280개·디렉터리 37개**, 상위 `.github/` 5·`api/` 2·`docs/` 35·`scripts/` 11·`src/` 87·`supabase/` 36·`tests/` 89·`worker/` 2·루트 13. [현황 문서](REPOSITORY-STATUS-20261120.md) 추가 후 파일 **281개**, 그 외 경로 수 동일. 정확히 중복된 blob 2쌍은 적용 이력 SQL이라 보존하며 임시·중복 삭제 확정 0건입니다.
- 원격 브랜치 **132개**, 열린 PR **0건** 확인. 2026-10-28 감사의 패치 등가 8개/고유 112개는 **과거 스냅샷**입니다. 병합 이력 확인된 브랜치 6개라도 현재 ref·패치/태그 보존·소유자 외부 영구 백업·외부 참조 확인 없이 삭제하지 않습니다. 최신 점검은 [상세 기록](REPOSITORY-STATUS-20261120.md)을 참조합니다.
- 2026-11-18 [`main` QA #44263406614](https://github.com/dohyunkimmm/footmate/actions/runs/44263406614): Change Impact·Regression 36·Browser E2E + axe·Deploy Cloudflare·Production Smoke **성공**. Cloudflare Worker `footmate` 최신 배포 조회는 `85dd335f-79ad-4342-8d35-c371a24f1ad5`, 버전 `930addaf-849d-4785-93d0-b8408e9f4903`, 100% 트래픽이었습니다. GitHub CI 배포 성공과 Cloudflare 개별 배포 객체의 독립 SHA 인증은 구분합니다.
- [FootMate 보고서 `main` `53d7e64`](https://github.com/dohyunkimmm/footmate-case-study/commit/53d7e64c24bc828caf8e6949aa877cd932fc5f7a)는 117파일/15폴더(보고서 전용 정본)입니다. 제품 저장소에 보고서 원본을 재복사하지 않습니다. [#611](https://github.com/dohyunkimmm/footmate/issues/611) 실서명 JWT/TOTP MFA E2E는 **미완료 OPEN**입니다. DB·권한·Cron·요금제·운영 세션 및 서비스/배포 소스 변경 없이 문서만 정리합니다.

---

## 2026-11-17 · `main` 재확인·의존성·연결 문서 동기화

- [제품 `main` `bf01a25`](https://github.com/dohyunkimmm/footmate/commit/bf01a25ad098b55cd4922141e8a5823edc1d8293) 재귀 트리(`truncated=false`): **파일 280개·디렉터리 37개**, 루트 파일 **13개**·최상위 폴더 **8개**. 경로별 `.github/` 5·`api/` 2·`docs/` 35·`scripts/` 11·`src/` 87·`supabase/` 36·`tests/` 89·`worker/` 2·루트 13. 11월 15일의 `279개→280개 예상`은 당시 스냅샷이며 [루트 README](../README.md#저장소-파일폴더-안내)와 [문서 인덱스](README.md)를 현행 목록으로 사용합니다.
- **클렌징 판정:** 보고서 전용 소스·QA는 이미 [별도 저장소](https://github.com/dohyunkimmm/footmate-case-study)로 이전했습니다. 동일 Git blob SHA 2쌍은 `supabase/migrations/20260922012426_beta_push_media.sql`/`20260922013306_beta_push_media.sql` 및 `20260922012607_beta_push_worker_schedule.sql`/`20260922013447_beta_push_worker_schedule.sql`이며 적용 이력 때문에 보존합니다. 나머지 HTML·Worker·테스트·회귀 스냅샷은 사용 또는 보존 근거가 있어 삭제 대상이 아닙니다. **신규 삭제 0건·브랜치 삭제 0건·이력 재작성 0건**.
- **의존성 PR 최종 상태:** [#954](https://github.com/dohyunkimmm/footmate/pull/954) Wrangler 4.161.0은 [PR QA #43779402635](https://github.com/dohyunkimmm/footmate/actions/runs/43779402635) Change Impact·Regression 36·Browser E2E + axe 성공 후 `main` `bf01a25`에 병합했습니다. [#955](https://github.com/dohyunkimmm/footmate/pull/955)의 `@vercel/oidc` 4.0.9는 새 기준 브랜치 QA [#44023302859](https://github.com/dohyunkimmm/footmate/actions/runs/44023302859) 전체 SUCCESS 후 `main` [`1ff7da8`](https://github.com/dohyunkimmm/footmate/commit/1ff7da883ebccfd9959de5cb08c6ea7a62fd5ad5)에 병합했습니다. 패키지 파일 2개의 blob SHA가 동일한 대체 [#956](https://github.com/dohyunkimmm/footmate/pull/956)은 중복 방지를 위해 **미병합 종료**했습니다. 변경 완료를 운영 Supabase 실서명 MFA·배포 스모크 완료로 해석하지 않습니다.
- **미완료 증빙:** [이슈 #611](https://github.com/dohyunkimmm/footmate/issues/611)은 무료 운영 범위 내 실서명 JWT·운영자 TOTP MFA E2E를 승인된 격리 계정/세션으로 검증하지 못한 상태입니다. 보안 Advisor 과거 결과와 CI는 실제 인증 검증을 대체하지 않습니다. 변경 범위는 문서와 의존성 PR이며 SQL·데이터·권한·배포 설정·요금제는 변경하지 않았습니다.
- **연결 문서:** [보고서 저장소 `main` `7df5503`](https://github.com/dohyunkimmm/footmate-case-study/commit/7df5503e9028e4f20075b591f30e12c5b553b977)은 **114개 파일·15개 디렉터리**로 확인했습니다. 본편 9장·5개년 전략 6장 외 별도 사업 전략 6장과 전략 문서가 추가된 상태로 관련 링크를 갱신했습니다. 보고서 사업 가정·배포·원본 자료를 제품 저장소로 다시 복사하지 않습니다.

---

## 2026-11-15 · `main` 파일·폴더 정리 및 문서 현행화

- 기준: [`main` `349a9fa`](https://github.com/dohyunkimmm/footmate/commit/349a9fab33f9c117c5a7aca5ac81e91b58a9db9d) 재귀 트리(`truncated=false`) **279개 파일·37개 디렉터리**(루트 파일 13개·최상위 폴더 8개). 날짜별 감사 기록을 [별도 이력 문서](REPO-AUDIT-TIMELINE.md)로 옮긴 후 **280개 파일·37개 디렉터리 예상**(`docs/` 35개)이며, 새 변경의 CI 및 병합 확인은 별도입니다.
- **2026-11-15 PR 처리 완료:** [#946](https://github.com/dohyunkimmm/footmate/pull/946)은 현행 UI에 이미 반영된 기능의 중복으로 미병합 종료, [#938](https://github.com/dohyunkimmm/footmate/pull/938)은 구형 화면과의 충돌로 미병합 종료한 뒤 필요한 전환만 [#951](https://github.com/dohyunkimmm/footmate/pull/951)로 이식했습니다. #951은 [Change Impact·Regression 36·Browser E2E + axe QA SUCCESS](https://github.com/dohyunkimmm/footmate/actions/runs/43658590778) 후 `main` [`ca75408`](https://github.com/dohyunkimmm/footmate/commit/ca754081f26b047cf4afb17dab63c5eed2289e64)로 병합했습니다. 이 PR의 런타임 화면 전환은 최초 자동 진입 1회, 모션 감소 설정에서 비활성으로 제한됩니다. 이전 '열린 PR 2건'은 #950 병합 당시 스냅샷입니다.
- **2026-11-15 Supabase 실운영 읽기 전용 재점검 (#611):** `footmate-beta` 프로젝트 ACTIVE_HEALTHY, `public` 테이블 **16/16 RLS**, `SECURITY DEFINER` **38개**(`anon EXECUTE` 0개·`authenticated EXECUTE` 21개), 활성 Cron **3개**. Auth 사용자 **4**, 운영자 등록 **1**, verified MFA factor **1**, 세션 레코드 **2**로 집계됐으나 실시간 로그인·AAL2 통과 증거는 아닙니다.
- **Advisor 현황:** Security `authenticated_security_definer_function_executable` **21 WARN**, `extension_in_public` **1 WARN**, `auth_leaked_password_protection` **1 WARN**(기존 무료 요금제 예외), `rls_enabled_no_policy` **2 INFO**; Performance `unused_index` **8 INFO**; Health **0건**. 이미 기록된 의존성을 해치지 않도록 DB·보안 권한·Cron·요금제·인덱스 변경은 없습니다.
- **실사용자 검증:** [실서명 JWT·MFA 검증 가이드](REAL-SIGNED-MFA-QA.md)와 [QA 스크립트](../scripts/qa-real-signed-auth.mjs)는 준비되어 있으나 승인된 격리 테스트 계정 비밀·당회차 TOTP가 없는 이 세션에서는 실계정 테스트를 실행할 수 없습니다. [#611](https://github.com/dohyunkimmm/footmate/issues/611)에 재점검 결과를 기록하고 미완료 유지했습니다. Auth 회복용 테스트 메일 역시 발송하지 않았습니다.
- 기준 SHA의 [FootMate QA #43650979599](https://github.com/dohyunkimmm/footmate/actions/runs/43650979599)는 **SUCCESS**. 이번 문서 변경의 CI 또는 Cloudflare/Supabase 운영 검증으로 간주하지 않습니다.
- 폴더 판정: 보고서 전용 소스·QA는 이미 [별도 저장소](https://github.com/dohyunkimmm/footmate-case-study)로 분리됐습니다. 중복 blob 마이그레이션 2쌍은 적용 이력 보존, 루트 HTML·시각 스냅샷은 서비스/회귀 참조 때문에 유지합니다. **새 삭제 확정 0건**, 브랜치·SQL·배포 설정 변경 0건입니다.
- [루트 목록](../README.md#저장소-파일폴더-안내)과 [문서 목록](README.md)을 현행 탐색 경로로 사용하고, 이전 날짜 점검 숫자는 [이력 문서](REPO-AUDIT-TIMELINE.md) 및 아래 당시 기록으로만 해석합니다.

---
## 2026-11-13 · 메인 목록 재점검·폴더 클렌징·문서 동기화

- GitHub [`main` `fc023a3`](https://github.com/dohyunkimmm/footmate/commit/fc023a33c235b6f7a422e6708544716ae2d48e48) 재귀 트리(`truncated=false`) 기준 **파일 279개·디렉터리 37개**(루트 파일 **13개**, 최상위 폴더 **8개**). 경로별 파일 수는 [루트 README](../README.md#저장소-파일폴더-안내)의 메인 목록을 기준으로 합니다. 문서 갱신 전 스냅샷이며 11월 11일의 **278개 파일**은 당시 기준입니다.
- [PR #911~#917](https://github.com/dohyunkimmm/footmate/pulls?q=is%3Apr+is%3Amerged+sort%3Aupdated-desc)의 데모 UI·플로우·아이콘 변경이 `main`에 포함됐고, 해당 HEAD [FootMate QA #43240267898](https://github.com/dohyunkimmm/footmate/actions/runs/43240267898)는 **SUCCESS**입니다. 이 실행을 이번 문서 PR의 QA나 실제 운영 배포·DB 검증으로 간주하지 않습니다.
- GitHub API에서 열린 PR **0건**, 이슈 **[#611](https://github.com/dohyunkimmm/footmate/issues/611) 1건**, 원격 브랜치 **126개(`main` 1·비기본 125)**를 확인했습니다. [기존 124개 브랜치 패치 전수 감사](REMAINING-AUDIT-2026-11-08.md)는 시점 스냅샷이며, 비기본 브랜치의 고유 커밋은 필요한 제품 기능의 누락이 입증된 것이 아닙니다.
- 디렉터리 정리 검토: `qa/`, `src/case-study/`, 이전 `index.html`은 [PR #909](https://github.com/dohyunkimmm/footmate/pull/909)에서 이미 이관·제거됐습니다. 동일 blob 마이그레이션 2쌍은 적용 이력 때문에 보존합니다. 현재 트리에 명백한 임시 확장자 파일이나 안전하게 삭제 확정된 경로가 없어 **파일·폴더·브랜치 삭제 0건**입니다. [#525](https://github.com/dohyunkimmm/footmate/issues/525)의 별도 보존 결정을 변경하지 않습니다.
- 문서만 동기화하며 런타임 코드·테스트·SQL·배포 설정·Git refs는 변경하지 않습니다. 신규 PR 검사는 별도로 확인해야 합니다.

## 2026-11-11 · 보고서 저장소 분리 후 파일·폴더 정리

- GitHub [`main` `caadcb6`](https://github.com/dohyunkimmm/footmate/commit/caadcb6e200241286607219a830a22bab5b4edeb) 재귀 트리(`truncated=false`): **파일 278개·디렉터리 37개**, 루트 파일 **13개**·최상위 폴더 **8개**. [11월 11일 파일·폴더 점검](REPO-CLEANUP-2026-11-11.md)과 [문서 목록](README.md)을 현행 인벤토리로 사용하며, 아래 11월 9일 이하 수치는 해당 시점의 이력입니다.
- [PR #909](https://github.com/dohyunkimmm/footmate/pull/909) 이후 `qa/`, `src/case-study/` 및 보고서 원본·발표자료·독립 QA는 [footmate-case-study](https://github.com/dohyunkimmm/footmate-case-study)에 위치합니다. 제품 코드·배포 진입점·Supabase 마이그레이션·서비스 회귀 QA는 유지합니다. 동일 blob인 SQL 마이그레이션 2쌍도 적용 이력을 위해 보존합니다.
- 조회 시 열린 PR **0건**, 열린 이슈 [#611](https://github.com/dohyunkimmm/footmate/issues/611) **1건**. 안전하게 제거할 추가 파일·폴더가 확정되지 않았으므로 임의 삭제·브랜치 정리·DB 변경·이력 재작성은 실행하지 않습니다. 이번 문서 동기화는 **새 서비스 QA·배포·실서명 MFA 검증 완료를 의미하지 않습니다**.

## 2026-11-09 · 의존성 통합과 무료 보안 재검증

- 최신 `main` [`895eae6`](https://github.com/dohyunkimmm/footmate/commit/895eae676ed252481640f98fb5af06714c71f833): 파일 345개·디렉터리 43개, 루트 파일 14개·최상위 폴더 9개. 열린 PR **0건**, 이슈 [#611](https://github.com/dohyunkimmm/footmate/issues/611) **OPEN**. 배포 진입점·SQL 중복 이력 2쌍·증빙·파일 구조를 유지합니다.
- [#898 setup-python v7](https://github.com/dohyunkimmm/footmate/pull/898)와 [#904 Wrangler 4.158.0 / OIDC 4.0.7](https://github.com/dohyunkimmm/footmate/pull/904)를 해당 PR 헤드의 Change Impact·Regression 36·Browser E2E + axe 모두 통과한 뒤 병합했습니다. [#894](https://github.com/dohyunkimmm/footmate/pull/894)·[#895](https://github.com/dohyunkimmm/footmate/pull/895)는 겹치는 lockfile 충돌을 피하기 위해 통합 반영 후 중복 종료. 이후 본문은 변경 당시의 기록입니다.
- `footmate-beta` 읽기 전용 Advisor·카탈로그 재확인에서 public RLS **16/16**, SECURITY DEFINER **38개**, 익명 실행 가능 **0**, 인증 실행 가능 **21**, `raw_user_meta_data` 정책 참조 **0**. 보안 WARN **23건**, 정책 없음 INFO **2건**, 미사용 인덱스 INFO **8건**, Health **0건**입니다. 운영자 실서명 AAL1/AAL2·TOTP 및 해당 RPC의 개별 실인가 검증 [#611](https://github.com/dohyunkimmm/footmate/issues/611)은 계속 미완료로 유지합니다. DB/권한·데이터·인덱스/마이그레이션은 수정하지 않았습니다.

## 2026-11-08 후속 · 패치 동등성 감사와 운영 보안 확인

- 기존 브랜치 124개 `main` 비교 및 [읽기 전용 전체 감사 #42485591883](https://github.com/dohyunkimmm/footmate/actions/runs/42485591883) 성공. 감사 시점 비기본 125개(감사용 새 브랜치 포함) 중 8개 동등 패치 후보·117개 고유 패치·0개 완전 동일 트리. 임의 병합·브랜치/태그 삭제·강제 이력 변경하지 않았습니다. [세부 기록](REMAINING-AUDIT-2026-11-08.md)과 [#525 보존 결정](https://github.com/dohyunkimmm/footmate/issues/525)을 유지합니다.
- [PR #888](https://github.com/dohyunkimmm/footmate/pull/888)의 감사 보강을 `main`에 병합했고, 새 [`main` 감사 #42486341433](https://github.com/dohyunkimmm/footmate/actions/runs/42486341433)은 **SUCCESS**(비기본 125개·동등 패치 8개·고유 패치 117개·동일 트리 0개). 비기본 개수에는 당시 작성 중인 문서 브랜치가 포함되며, 해당 수치는 시점 스냅샷입니다.
- `footmate-beta` RLS 16/16, SECURITY DEFINER 38개/명시적 search_path 38개/익명 EXECUTE 0개/인증 EXECUTE 21개, Cron 활성 3개를 읽기 전용 확인했습니다. Adviser 보안 WARN 23건과 운영 제약 예외 1건을 해결로 표시하지 않습니다. 실제 실서명 JWT·TOTP E2E 및 성능·인가 개별 검증 [#611](https://github.com/dohyunkimmm/footmate/issues/611)은 **미완료**입니다. 권한·DDL·인덱스·데이터 변경 없음.

## 2026-11-08 · 최신 `main` 점검 및 문서 클렌징

- 점검용 브랜치 생성 전 [`main` `dcc98b0`](https://github.com/dohyunkimmm/footmate/commit/dcc98b0af61474265c13fad8492fa1aa6d836d8e)의 재귀 트리는 파일 **339개·폴더 43개**(루트 14개 파일·9개 폴더)입니다. 원격 브랜치 **125개**(main 포함), 열린 PR **0건**, 열린 이슈 [#611](https://github.com/dohyunkimmm/footmate/issues/611) **1건**을 확인했습니다. 이 수치는 문서 PR 생성 전 스냅샷으로, 후속 변경은 별도 확인해야 합니다. [상세 점검](REPO-CLEANUP-2026-11-08.md).
- 동일 blob SHA의 SQL 마이그레이션 **2쌍**, 회귀 스냅샷·증빙 이미지·원본 PPTX/XLSX·호환 파일명을 **보존**합니다. 삭제 확정 대상은 없으며 브랜치/태그 삭제, force push, Git 이력 재작성도 하지 않습니다. [#525](https://github.com/dohyunkimmm/footmate/issues/525)는 `closed/not_planned`으로 유지됩니다. 분기별 패치 전수 비교 없이 브랜치 존재를 코드 미반영 증거로 해석하지 않습니다.
- 공개 Case Study는 **9개 섹션**, 본편 PPT **9장**, 5개년 전략 **6장**입니다. Rolling Forecast는 [#876](https://github.com/dohyunkimmm/footmate/pull/876)에서 제거했고, 발표자료 교차검증 및 미리보기·문구 정리는 [#878](https://github.com/dohyunkimmm/footmate/pull/878)·[#880](https://github.com/dohyunkimmm/footmate/pull/880)·[#884](https://github.com/dohyunkimmm/footmate/pull/884)·[#886](https://github.com/dohyunkimmm/footmate/pull/886)에 반영됐습니다. 공개 Excel 버튼은 제거됐지만 내부 계산용 XLSX는 보존합니다.
- 기준 SHA의 [FootMate QA #42482120022](https://github.com/dohyunkimmm/footmate/actions/runs/42482120022)는 Case Study QA·Cloudflare 배포·Case Study Production Smoke 성공, Docs-only·Regression·Browser E2E 생략. [PPT preview #42482119997](https://github.com/dohyunkimmm/footmate/actions/runs/42482119997) 성공. 신규 문서 PR의 성공은 이 기준선 결과로 대신하지 않습니다. 실서명 JWT/MFA 검증 [#611](https://github.com/dohyunkimmm/footmate/issues/611)은 미완료이며 무료 운영 결정·기존 보안 예외를 유지합니다.

## 2026-11-06 · 브랜치 보존 결정과 실제 Supabase 읽기 전용 감사

- [이슈 #525](https://github.com/dohyunkimmm/footmate/issues/525)는 **삭제하지 않고 보존**하는 기술적 결론으로 `closed/not_planned` 종결했습니다. 원격 패치 동등 후보 8/8 tip SHA 불변, 6개 병합 후보 가상 삭제 시 고유 대형 blob 0개(압축 commit 엔트리 합계 435바이트), 미병합 종료 PR의 고유 이력 보존 필요를 근거로 합니다. **Git ref 삭제·강제 이력 변경·실제 용량 회수는 0건**입니다. 향후 삭제를 새로 추진하면 오프-GitHub 영구 백업·외부 참조 확인·소유자 승인을 다시 충족해야 합니다.
- `footmate-beta` 운영 Supabase Advisor 및 PostgreSQL 카탈로그를 **읽기 전용 재조회**했습니다. `public` 테이블 16개 모두 RLS 활성, SECURITY DEFINER 함수의 익명 실행 허용 0개, authenticated 실행 허용 21개는 전부 명시적 search_path 설정, 운영자 전용 RPC 10개는 AAL2 가드 호출을 정적으로 확인했습니다. Security Advisor WARN: 인증 사용자 SECURITY DEFINER 21건, `pg_net` in public 1건, 유출 비밀번호 보호 1건(무료 요금제 예외); INFO: RLS 정책 없음 2건. Performance INFO: 미사용 인덱스 8건. 이는 **취약점 없음/보안 해결을 보증하지 않습니다.**
- 실제 서명된 JWT·TOTP/실계정 검증은 [#611](https://github.com/dohyunkimmm/footmate/issues/611)과 [수동 QA 가이드](REAL-SIGNED-MFA-QA.md)의 승인된 일반 사용자·운영자 테스트 계정 및 인증 앱 코드가 없어 완료로 선언하지 않습니다. 물리 iPhone/Android·네이티브 200% QA는 사용자의 **직접 테스트 전 항목 통과 보고**를 이슈 [#829](https://github.com/dohyunkimmm/footmate/issues/829)에 기록하고 `closed/completed` 처리했습니다. 기종/OS·캡처 원본은 제출되지 않아 독립 검증으로 표현하지 않습니다. DB 권한·Cron·인덱스·요금제·운영 데이터를 변경하지 않았습니다.
- 수정 전 `main` [`134fabf`](https://github.com/dohyunkimmm/footmate/commit/134fabf566c8e2a827330af9f828b8dbd5514711)은 파일 323개·디렉터리 41개. 이 문서의 이전 2026-10~11월 스냅샷은 해당 시점 관측으로 보존합니다.

## 2026-11-06 · 최신 `main` 목록과 보존 범위

- GitHub `main` [`070dabe`](https://github.com/dohyunkimmm/footmate/commit/070dabe8a5a48ee7c5f3a23d9ca546056c22ff4e) 재귀 트리 기준 **323개 파일·41개 디렉터리**(루트 14개 파일·9개 폴더). [11월 5일 파일 점검](REPO-CLEANUP-2026-11-05.md)의 **322개**는 이전 기준 SHA의 역사적 수치입니다.
- 최신 [FootMate QA #42216666549](https://github.com/dohyunkimmm/footmate/actions/runs/42216666549) 및 [PPT preview #42216666308](https://github.com/dohyunkimmm/footmate/actions/runs/42216666308)은 해당 `main` SHA에서 성공. 이후 문서 PR의 CI/배포는 별도 확인해야 합니다.
- **현행 이슈:** [#829 실기기 수동 QA](https://github.com/dohyunkimmm/footmate/issues/829)는 사용자 직접 통과 확인으로 `closed/completed`, [#525 브랜치 보존 결정](https://github.com/dohyunkimmm/footmate/issues/525)은 `closed/not_planned`. 열린 이슈는 [#611 무료 환경 실서명 계정 보안](https://github.com/dohyunkimmm/footmate/issues/611) **1건**. 의존성 PR [#799](https://github.com/dohyunkimmm/footmate/pull/799)·[#800](https://github.com/dohyunkimmm/footmate/pull/800)은 **미병합 종료**로 정정합니다. 기존 `package.json`의 버전 값은 별도로 확인합니다.
- 현재 Markdown 상대 경로 점검에서 누락은 발견되지 않았습니다. `scripts/check-local-doc-links.cjs`의 기존 Markdown·HTML 진입점 자동 검사를 유지하고, 링크 경로 검증을 실기기·배포 검증이나 삭제 근거로 혼동하지 않습니다.

## 2026-10-28 · 전수 Git 브랜치 패치 분석 완료

- [PR #720](https://github.com/dohyunkimmm/footmate/pull/720)으로 [전수 Git 패치 감사](https://github.com/dohyunkimmm/footmate/actions/runs/40604043505) 실제 실행 SUCCESS. `origin/main`을 제외한 원격 브랜치 **120개**에서 `ahead=0` 0개, patch-equivalent review 8개(과거 병합 PR 6, 미병합 종료 PR 2), unique-patch branch 112개, 현재 main 동일 트리 0개를 확인. [개별 SHA·PR·판단 기록](BRANCH-PATCH-AUDIT-2026-10-28.md) 참조. 8개 모두 별도 원본 SHA/백업·외부 참조 보존 필요, **자동 삭제 없음**. GitHub 클론 pack size 약 139864 KiB는 회수 가능한 저장 공간을 의미하지 않습니다.

# FootMate — 저장소 운영·보호 상태

## 2026-10-28 · 실제 단일 Git 브랜치 정리 결과

- [PR #718](https://github.com/dohyunkimmm/footmate/pull/718) 병합으로 검증된 구형 ref 하나를 삭제하는 CI를 추가했습니다. [Actions #40597913047](https://github.com/dohyunkimmm/footmate/actions/runs/40597913047) SUCCESS 및 GitHub API 재조회에서 `docs/compact-demo-release-654` **실제 삭제 확인**. PR #654 병합 SHA·ahead 0·보호 없음·열린 PR 없음·tip SHA 재검사 후 정확히 하나만 삭제했습니다.
- [기존 저장소 전체 브랜치 스냅샷](BRANCH-REFS-2026-10-28.csv)은 **삭제 직전 자료**로 보존됩니다. `main` 이력/다른 refs는 재작성하지 않았습니다. 남은 브랜치 patch-equivalence/외부 참조 검사 및 저장소 크기 검증 전 [이슈 #525](https://github.com/dohyunkimmm/footmate/issues/525)은 닫지 않습니다.
- 예전 섹션의 '삭제하지 않았다' 문구는 과거 점검 시점의 기록이며 이 1건의 최신 Git ref 삭제 결과를 대신하지 않습니다.

> 점검 기준일: **2026-10-22 (KST)**. 이 문서는 GitHub Ruleset, PR, GitHub Actions, Vercel 배포의 관측 스냅샷입니다. 제품 요구사항/릴리스 이력은 [docs/README.md](README.md)와 [RELEASE-HISTORY.md](RELEASE-HISTORY.md)를 우선합니다. CI 성공과 Production 검증은 별도 사실입니다.
>
> **배포 경로 변경 주의 (2026-10-25):** [PR #670](https://github.com/dohyunkimmm/footmate/pull/670)에서 Cloudflare Workers로 전환하고 [PR #671](https://github.com/dohyunkimmm/footmate/pull/671)에서 관련 Production Smoke를 수정했습니다. 현재 배포·검증 경로는 [GitHub Actions 워크플로](../.github/workflows/qa.yml)를 우선합니다. 아래 Vercel READY·WAF 기록은 **당시 운영 이력**이며 Cloudflare에서 같은 보호 정책이나 운영 상태가 검증됐다는 의미가 아닙니다.

## 2026-10-28 · 추가 누락 작업 증거

- Supabase 운영 DB [pg_net read-only 경계 감사](../tests/database/pgnet-boundary-readonly.sql)에서 이메일·푸시·경기 알림 Cron 3개 `active=true`, 실행 계정 `postgres`, 공개 앱이 아닌 `service_role`만 접근할 수 있는 스케줄 설정 함수 2개를 검증했습니다. 설치된 `pg_net`은 `supabase_admin` 소유의 비이동 확장이라 일반 `postgres`의 `REVOKE`가 효과가 없거나 Cron 의존성을 손상할 수 있습니다. [Supabase 공식 운영 지침](https://supabase.com/kb/troubleshooting/revoking-access-to-pg_net-objects-has-no-effect)에 따라 grant/extension/worker를 변경하지 않았습니다. 실제 Data API의 `net` 노출 여부는 Dashboard에서 추가 확인 대상입니다.
- [브랜치 ref SHA 전수 스냅샷](BRANCH-REFS-2026-10-28.csv)에 총 **122개** 브랜치의 이름·현재 tip SHA·protected 필드를 기록했습니다. snapshot은 `git bundle` 백업이 아니며 삭제 증거도 아닙니다. 기존 ahead=0 후보를 최신 base에서 재확인했으며 ref 삭제·force push 없음.
- 이전 PR #715 main `8ece337`의 [최종 Actions #40512585047](https://github.com/dohyunkimmm/footmate/actions/runs/40512585047)는 `SUCCESS`; 보안 Advisor 성능 `auth_rls_initplan=0`입니다.

## 2026-10-27 · 남은 Security Advisor 경고의 운영 검증

- [보안 Advisor 결정 기록](SUPABASE-SECURITY-ADVISOR-2026-10-27.md)과 [RPC 실제 거부 검증 SQL](../tests/database/definer-rpc-readonly-guards.sql)을 추가했습니다. 운영 DB에서 `BEGIN READ ONLY … ROLLBACK` 성공: `SECURITY DEFINER` 20개 중 `anon` 실행 0, 전체 명시적 `search_path` 확인, `operator_*` 10개 전부 일반 사용자/AAL2에서는 `OPERATOR_REQUIRED`, 운영자/AAL1에서는 `MFA_REQUIRED`, 8개 사용자 호출 경로는 UID 누락 시 `AUTH_REQUIRED`를 확인했습니다. 이는 **모의 JWT + DB role 검사**이며 실제 서명된 Auth 토큰 통합 테스트는 아닙니다.
- Supabase 조직 API의 실제 요금제는 **Free / tier_free**로 확인했습니다. 유출 비밀번호 보호 기능은 공식 문서상 Pro 이상에서 이용할 수 있으므로 비용 승인·플랜 변경 없이 이를 활성화했다고 주장하지 않습니다. `auth_leaked_password_protection` 경고는 별도 의사결정이 필요합니다.
- `pg_net`는 `public` 설치이며 설치 버전 `relocatable=false`를 확인했습니다. `net` 스키마의 anon/authenticated USAGE 및 GET/POST EXECUTE 권한도 존재하므로 PostgREST 노출 여부·Cron 의존성·권한 변경 영향을 확인하지 않고 이동·재설치·REVOKE하지 않습니다. `extension_in_public` 경고는 남아 있습니다.
- Git 브랜치는 [로컬 읽기 전용 patch-equivalence 감사](../tests/tools/branch-hygiene.cjs)를 추가했습니다. `docs/compact-demo-release-654`는 2026-10-27 `main 136bb9b`에서 `ahead=0, behind=55`를 재확인했으나 Git ref는 변경하지 않았습니다. 이전 121개/behind 52 수치는 그 당시 관측값입니다.

## 2026-10-27 · RLS 성능 적용 및 안전성 재검증

- [PR #713](https://github.com/dohyunkimmm/footmate/pull/713)을 squash 병합(`a2037df7`). [PR QA #40502212534](https://github.com/dohyunkimmm/footmate/actions/runs/40502212534)의 `Regression 36` 및 `Browser E2E + axe` 통과. 운영 Supabase에는 `apply_migration`으로 `optimize_beta_operator_rls_jwt`를 적용했으며 **실제 migration version은 `20261027122602`**입니다. 버전관리 SQL은 [동일한 타임스탬프 파일](../supabase/migrations/20261027122602_optimize_beta_operator_rls_jwt.sql)로 맞췄습니다.
- 변경은 기존 **11개 정책의 `auth.jwt()` → `(select auth.jwt())` 최적화**에 한정합니다. 정책명·역할·허용 대상·운영자 AAL2·사용자별 소유권 검사·RPC 권한은 보존했습니다. 사전 마이그레이션 `ROLLBACK` 리허설 및 운영 반영 후 [읽기 전용 역할 테스트](../tests/database/rls-operator-readonly-roles.sql)(anon, 회원 AAL1/AAL2, 운영자 AAL1/AAL2, 참가자 AAL1) PASS.
- 운영 DB 반영 후 Supabase Performance Advisor **`auth_rls_initplan` 11 → 0** 확인. `unused_index` INFO 8건은 안전 검증 없이 제거하지 않았습니다. Security Advisor의 `authenticated_security_definer_function_executable` 20 WARN, `extension_in_public` 1 WARN, `auth_leaked_password_protection` 1 WARN 및 no-policy INFO 2건은 여전히 별도 검토입니다.
- 읽기 전용 테스트의 JWT는 SQL 역할에서 모의한 claim이며 실제 서명된 OAuth/JWT E2E를 증명하지 않습니다. 과거 이력·알림 Cron/pg_net·마이그레이션 수정·인덱스 제거 및 Git history rewrite는 하지 않았습니다.

## 2026-10-27 · 후속 감사 및 재현 가능한 검증

- GitHub [브랜치 전수 감사](BRANCH-HYGIENE-2026-10-27.md): 122개 브랜치 중 `main` 제외 121개 전부의 ahead/behind를 재조회했습니다. `docs/compact-demo-release-654`만 `ahead_by=0`, `behind_by=52`이며, 나머지 120개는 고유 커밋이 있는 분기 상태입니다. Patch equivalence와 브랜치별 운영 의존성 확인 전 삭제하지 않습니다. 이 조사는 아래의 과거 “31개 표본, 모두 ahead>0” 판단을 **전수 점검 결과로 정정**합니다. 이번에 ref를 삭제하거나 `main`을 재작성하지 않았습니다.
- Supabase [읽기 전용 보안/성능 쿼리](../tests/database/rls-advisor-readonly.sql)를 운영 DB에서 실행했습니다. 인증 사용자에게 실행 가능한 `SECURITY DEFINER` 함수 **20개 중 anon/PUBLIC 호출 가능 0개**, `operator_*` 함수 10개 중 `require_beta_operator_aal2` 가드 누락 0개, 대상 RLS 정책 14개 중 직접 `auth.jwt()` 호출 **11개**입니다. 이는 문자열·ACL 검사이며 실제 계정별 접근/부작용 검증을 대체하지 않습니다. `Regression 36`의 [beta Supabase 계약](../tests/contracts/beta-supabase-hardening.contract.mjs)이 감사 SQL의 읽기 전용 구조를 검사합니다. DB 변경, 마이그레이션 적용, 권한 변경은 하지 않았습니다.

## 2026-10-27 · 현행 점검 및 과거 지침 정정

- GitHub `main` [`bf3aa123`](https://github.com/dohyunkimmm/footmate/commit/bf3aa1238589e70e1ab046256f273824aba8c980) 기준, [Actions #40490413086](https://github.com/dohyunkimmm/footmate/actions/runs/40490413086)의 Change Impact·Regression 36·Browser E2E + axe·Deploy Cloudflare·Production Smoke 모두 **SUCCESS**. 이는 해당 SHA의 CI/자동 운영 검증이며 OAuth·실제 이용자 성과의 수동 확인은 아닙니다.
- [PR #686](https://github.com/dohyunkimmm/footmate/pull/686) 병합으로 `vercel.json`, `scripts/vercel-ignore-build.cjs`, `tests/contracts/vercel-preview-deployment.contract.cjs`는 **현재 main에서 제거된 상태**입니다. 아래 10월 26일 초반의 “삭제하지 않는다/보존한다” 문장은 당시 안전 검토 이력이며 현행 작업 지시가 아닙니다. `@vercel/oidc`는 별개의 AI Gateway 의존성으로 유지합니다.
- 아래 당시 “미병합 UI PR #630/#631” 항목은 현행 열린 PR을 뜻하지 않습니다. 두 PR은 **미병합 종료**되었고 현재 열린 PR은 0건(점검 시점 기준)입니다.
- **2026-10-27 추가 확인:** Vercel `footmate` 프로젝트(`prj_qC9oub221ki6TDxlDSK1Ys07eGUV`)는 감사 이벤트 `project-delete` **2026-10-26 18:23 KST**를 확인했으며 동일 팀/ID 재조회는 404, 프로젝트 목록 검색은 0건입니다. [#685](https://github.com/dohyunkimmm/footmate/issues/685)는 근거 댓글을 남기고 **완료 종료**했습니다. 이 삭제는 이번 점검에서 실행한 것이 아닙니다. 현재 미완료는 [#611](https://github.com/dohyunkimmm/footmate/issues/611) Supabase Security/RLS 실사용 권한 검토와 [#525](https://github.com/dohyunkimmm/footmate/issues/525) Git 브랜치·이력 용량 정리 2건입니다. DB 권한 변경·force push·브랜치 삭제는 완료된 것으로 주장하지 않습니다.
- Supabase 2026-10-27 읽기 전용 재점검에서 `SECURITY DEFINER` 함수 20개 전부의 익명/`PUBLIC` 실행 권한이 없음을 확인했습니다. `auth_rls_initplan` 성능 경고 11건, 미사용 인덱스 8건 등의 검증·개선은 여전히 별도 과제입니다. 현재 브랜치 122개 중 31개를 비교했으며 모두 `main`에 없는 고유 커밋이 남아 있어 임의 삭제하지 않았습니다. 현재 트리 6.32 MiB 대비 GitHub 표시 저장소 크기는 136.38 MiB입니다.
- 최근 제품 변경 #703–#709의 현재 설명은 [릴리스 이력](RELEASE-HISTORY.md)과 [측정 준비 기준](BETA-MEASUREMENT-READINESS.md)을 참조합니다. 아래 10월 22–26일 Vercel·QA 기록의 당시 관측 사실 자체는 보존합니다.

## 확인 완료

| 영역 | 관측 결과 | 근거 |
| --- | --- | --- |
| 기본 브랜치 | `main` / 문서 갱신 직전 기준 SHA `60fd6a5face8869f9ebbcfcf3ae944b889af17de` | [main](https://github.com/dohyunkimmm/footmate/commits/main) |
| 브랜치 보호 | `Protect main` [Ruleset #22835628](https://github.com/dohyunkimmm/footmate/settings/rules/22835628) **active**; PR 필수, 강제 푸시·삭제 제한, strict 최신 브랜치 검사 | GitHub ruleset 조회 |
| 필수 상태 검사 | 정확한 검사명 `Regression 36`, `Browser E2E + axe` (둘 다 통과) | [main CI](https://github.com/dohyunkimmm/footmate/actions/runs/39617435276) |
| 배포 | 이전 런타임 SHA `85b9dd6`의 Vercel Production **READY** 및 `Production Smoke` 성공. 최신 문서-only SHA `60fd6a5`의 신규 Production 배포는 **CANCELED**, 해당 SHA에서 smoke는 **SKIPPED**. 새 런타임 배포 성공으로 오인 금지 | [기존 런타임 Smoke](https://github.com/dohyunkimmm/footmate/actions/runs/39617435276) · [docs sync PR #647](https://github.com/dohyunkimmm/footmate/pull/647) |
| 적용된 Beta SQL 마이그레이션 | 중복처럼 보이는 **이미 적용된** 4개 마이그레이션은 이력 보존; 삭제·수정·재적용 금지. 운영 가이드만 보강 | [PR #644](https://github.com/dohyunkimmm/footmate/pull/644) |
| 의존성 | `@vercel/oidc` 4.0.1 반영 | [PR #646](https://github.com/dohyunkimmm/footmate/pull/646) |

## 2026-10-22 검증 이후 동기화

- [문서 동기화 PR #647](https://github.com/dohyunkimmm/footmate/pull/647) 병합으로 운영 문서와 README 연결이 최신 `main`에 반영됐습니다. 해당 `main` SHA `60fd6a5`의 `Change Impact` / `Docs-only QA`는 **SUCCESS**, `Regression 36` / `Browser E2E + axe` / `Production Smoke`는 문서 변경이므로 **SKIPPED**입니다. 그 직전 런타임 SHA `85b9dd6`에서는 필수 회귀·브라우저 검사와 Production Smoke 모두 통과했습니다.
- Vercel에서 최신 문서 커밋 `60fd6a5`의 production deployment는 **CANCELED**, 이전 런타임 SHA `85b9dd6`의 배포는 **READY**였습니다. 문서 갱신만으로 새 런타임 배포 성공을 주장하지 않습니다.
- [Ruleset #22835628](https://github.com/dohyunkimmm/footmate/settings/rules/22835628) **active**, 정확한 필수 검사 `Regression 36` / `Browser E2E + axe`, `strict=true`를 재조회했습니다.
- 2026-10-23 기준 사용자가 Vercel WAF 관찰 규칙을 생성·게시했으며, Vercel 감사 이벤트에서 `footmate-ai-rate-limit` **active 규칙 삽입 및 Firewall config version 1 publish**를 확인했습니다. 아래 'WAF 1단계 종료'의 증거와 검증 한계를 따릅니다.

## 2026-10-23 Vercel WAF 1단계 배포·운영 종료 기록

- **배포됨(감사 이벤트 확인):** 사용자가 Vercel 대시보드에서 `footmate-ai-rate-limit`을 설정·Publish 완료. Vercel `firewall-config-promoted` 이벤트(2026-10-23 11:28 KST)에 이 프로젝트의 Firewall **version #1** 게시 및 규칙 `rule_footmate_ai_rate_limit_cXJt9l`(`active=true`, `rules.insert`) 기록이 있습니다.
- **설정 의도(사용자 입력 기준):** `POST /api/ai-match-assistant`, IP별 **5분에 10회**, 제한 초과 시 **Log(관찰 전용)**. Vercel API `GET /v1/security/firewall/config/active` 및 `/1`에서 계속 `404 Seawall Config not found`를 반환하여 **정확한 조건·시간·후속 액션은 API로 독립 검증하지 못했습니다**. Publish 사실은 별도 감사 이벤트로 확인됐습니다.
- **초기 안전성:** 설정 직후 Vercel에서 이 API의 최근 30분 집계 런타임 오류 클러스터는 없었으며 사용자는 화면에서 문제를 발견하지 않았다고 확인했습니다. 이는 **WAF 매칭/초과 로그 발생 또는 오탐 없는 운영을 증명하지 않으며**, 해당 기간에 관련 요청이 있었는지도 알 수 없습니다.
- **정리 기준:** 관찰 규칙 **게시·기본 확인 작업**은 여기서 종료합니다. 실제 차단(429), 공유 IP 오탐, 인스턴스 간 전역 rate-limit 효과 및 비용·트래픽 영향은 **검증/적용하지 않았으므로 완료로 기록하지 않습니다**. 필요해질 때 별도 보호 강화 작업으로 진행하세요. 현재 규칙은 사용자 설정대로 Log 단계로 유지합니다.
- 추적 기록: [운영 WAF 이슈 #645](https://github.com/dohyunkimmm/footmate/issues/645).

## 진행 중 / 외부 운영 확인 필요

1. **WAF 관찰 규칙 게시 — 1단계 완료**: [#645](https://github.com/dohyunkimmm/footmate/issues/645). 아래 2026-10-23 기록 참조. 앱 자체의 `Map` 제한(기본 IP 10회/5분, 인스턴스 집계 60회/5분)은 인스턴스 간 공유되지 않습니다. Vercel 규칙 게시와 실제 전역 초과 차단·효과 확인은 별개이며, **강제 차단(429) 및 다중 인스턴스 영향 검증은 미실시**입니다.
2. **Git 용량·이력 및 브랜치 위생 — 미완료**: [#525](https://github.com/dohyunkimmm/footmate/issues/525). 릴리스 SHA를 깨는 `main` force rewrite, 미병합 브랜치 일괄 삭제를 하지 않습니다.
3. **Supabase Security/RLS Advisor 후속**: [#611](https://github.com/dohyunkimmm/footmate/issues/611). 별도 운영 검증이 필요합니다.
4. **미병합 UI PR**: [#630](https://github.com/dohyunkimmm/footmate/pull/630)과 [#631](https://github.com/dohyunkimmm/footmate/pull/631)은 현재 `main` 반영 사항으로 기술하지 않습니다.

## 운영 변경 시 원칙

- 변경은 PR로 진행하고 정확한 필수 체크 이름을 유지합니다. 문서 전용 QA와 런타임 영향 QA를 구분합니다.
- Vercel `READY`만으로 Production Smoke 통과를 추정하지 않습니다.
- SQL 마이그레이션은 배포·적용 이력을 우선하며 단순 파일 유사성만으로 제거하지 않습니다.
- 서비스 경계를 변경한 경우 [릴리스 이력](RELEASE-HISTORY.md)과 [Beta 운영 런북](BETA-PILOT-RUNBOOK.md)을 함께 갱신합니다.

## 관련 저장소

[mosigo 운영 현황](https://github.com/dohyunkimmm/mosigo/blob/main/docs/REPO-OPERATIONS.md) · [onboardos 운영 현황](https://github.com/dohyunkimmm/onboardos/blob/main/docs/REPO-OPERATIONS.md)

## 2026-10-26 · 안전 클렌징 점검

- `.gitignore`: `node_modules/`, `dist/`, `.dev.vars*` 중복을 제거하고 `.env`/ `.env.*`와 중복되는 포괄 규칙 `.env*`를 하나만 둡니다. `!.env.example`은 마지막 환경파일 규칙 다음에 배치해 **예제 파일만 예외**로 적용합니다. 실제 환경값 파일이나 기존 배포 파일은 변경하지 않습니다.
- **`vercel.json`은 현재 삭제하지 않습니다.** 공식 배포는 Cloudflare Workers로 이동했지만 기존 Vercel 프로젝트가 남아 있으며 `tests/contracts/vercel-preview-deployment.contract.cjs`에서 설정 파일을 읽습니다. `.github/workflows/qa.yml`의 변경 영향 판정은 `scripts/vercel-ignore-build.cjs`를 사용하고, Regression 36도 이전 Vercel preview 계약을 검사합니다. 무작정 삭제하면 CI/과거 배포 경로 검증을 깰 수 있습니다.
- Vercel 설정·스크립트·QA 계약 제거는 **Vercel Git 자동 배포 중단 여부 확인 → Cloudflare 기준 변경 영향 판정과 테스트로 교체 → 회귀 및 Production Smoke 검증**을 별도 PR로 진행할 때 판단합니다. `@vercel/oidc`는 AI Gateway 토큰 취득 경로에서 참조되므로 Vercel 호스팅 이관을 이유로 삭제하지 않습니다.
- 본 점검은 `src/`, `worker/`, `supabase/`와 배포 설정을 변경하지 않습니다. `.gitignore`와 운영 문서만 수정하며, 실제 CI 분류·결과는 PR과 병합 후 워크플로에서 확인합니다.

## 2026-10-26 · Cloudflare 변경 영향 판정 이관

- 공식 GitHub Actions 배포 판단은 `scripts/classify-cloudflare-impact.cjs`로 분리합니다. `.github/workflows/qa.yml`의 `Change Impact`는 전체 `git diff` 파일 목록을 전달해 `runtime`·`production`·`production_smoke`의 **정확한 불리언**을 출력합니다. 목록이 비어 있거나 비정상적이면 검증·배포를 건너뛰지 않는 보수적 기본값을 사용합니다.
- `README.md`·`docs/` 등 문서 전용은 경량 QA, 테스트 파일은 회귀 QA, 런타임·Worker·Wrangler·빌드 스크립트 변경은 전체 QA와 Cloudflare 배포 대상으로 분류합니다. Production Smoke 검증 코드나 워크플로만 바뀌면 기존 배포를 대상으로 Smoke를 실행할 수 있으나 무조건 새 배포를 생성하지 않습니다.
- 새 분류 계약은 `tests/contracts/cloudflare-deployment-impact.contract.cjs`에 추가합니다. 병합 전 `Regression 36`·`Browser E2E + axe`, 병합 후 해당 커밋의 `Deploy Cloudflare`·`Production Smoke`를 각각 확인합니다. 이 항목은 검사 완료 전에는 결과를 주장하지 않습니다.
- `tests/production-smoke.cjs`와 `tests/production-ai.cjs`의 환경변수 미설정 기본 주소도 과거 Vercel에서 현재 공개 Cloudflare 주소(`https://footmate.fmate.workers.dev`)로 정정합니다. CI에서 지정하는 `FOOTMATE_PRODUCTION_URL`이 우선하는 계약은 유지하며, `tests/contracts/production-smoke.contract.cjs`에 재발 방지 단언을 추가합니다.
- **Vercel 설정은 보존합니다.** 별도 확인한 Vercel `footmate` 프로젝트가 아직 존재하고 과거 `main`의 Production READY 배포·도메인을 보유합니다. Git 연동 해제 및 과거 도메인 이용 중단은 확인되지 않았습니다. 기존 `vercel.json`, `scripts/vercel-ignore-build.cjs`, Vercel preview 호환 계약은 이전 운영·자동 배포 경로를 깨지 않도록 분리 보존하고, 현재 CI 배포 판정에는 사용하지 않습니다.
- `@vercel/oidc`는 `api/ai-match-assistant.js`의 AI Gateway 토큰 취득 코드에서 사용하므로 유지합니다. 잔여 Vercel 설정 삭제는 Git 연동 비활성화, 레거시 도메인 이용 여부, 회귀 대체 확인을 마친 뒤 별도 검토합니다.

## 2026-10-26 · Vercel 저장소 전용 설정 퇴역 심사

- 실제 Vercel Git 연결 컨텍스트를 조회한 결과 같은 팀의 `toolflow`, `mosigo`는 연결 프로젝트로 표시됐지만 `footmate`는 표시되지 않았습니다. **현재 해당 계정의 연결 목록에서 FootMate Git 연결이 확인되지 않음**을 의미하며, 향후 Git 재연결 가능성까지 없다는 의미는 아닙니다.
- GitHub [PR #684](https://github.com/dohyunkimmm/footmate/pull/684)의 병합 SHA `44d80a45`에 대해 [Actions #40227264401](https://github.com/dohyunkimmm/footmate/actions/runs/40227264401)에서 Regression 36·Browser E2E + axe·Deploy Cloudflare·Production Smoke가 모두 성공했습니다. 현재 CI의 빌드 영향 판정은 `scripts/classify-cloudflare-impact.cjs`이고 더는 Vercel 스크립트를 호출하지 않습니다.
- 이에 따라 저장소에서 `vercel.json`, `scripts/vercel-ignore-build.cjs`, `tests/contracts/vercel-preview-deployment.contract.cjs`를 제거하고, `qa.yml`의 구 Vercel 계약 실행 단계를 삭제합니다. `scripts/check-app-boundary.cjs`는 실제 Worker의 `/demo`, `/beta`, `/beta/operator`, `/prototype` 라우팅을 검사하고, `scripts/check-ai-boundary.cjs`는 `AI_RATE_LIMITER` 및 Wrangler 제한을 검증하도록 교체합니다. 기존 Vercel 프로젝트·과거 READY 프로덕션 배포·도메인은 **삭제하거나 일시 중지하지 않습니다.** 이는 저장소의 미사용 파일 정리이지, 실제 Vercel 서비스 종료가 아닙니다.
- Vercel `footmate`의 기존 프로덕션 도메인 `footmate-black.vercel.app`이 여전히 등록되어 있고 과거 READY 배포가 존재합니다. Web Analytics가 비활성화됐으며 최근 30분 로그 그룹이 비어 있어 **과거 도메인의 이용자 0명 또는 OAuth 사용 중단은 입증되지 않았습니다.** `src/beta/social-auth.js`와 `src/beta/infrastructure/supabase.js`는 접속 origin을 인증 복귀 URL로 사용합니다. Supabase OAuth redirect 허용 목록은 별도로 검증해야 합니다.
- `@vercel/oidc` 및 `api/ai-match-assistant.js`의 Vercel AI Gateway 참조는 **현재 AI 추론 의존성**으로 유지합니다. 위 변경이 포함된 PR의 전체 QA 및 병합 후 Cloudflare 배포·Smoke 결과는 성공한 실제 검사 결과에 따라서만 완료 처리합니다.
- Vercel 외부 프로젝트의 실제 종료·도메인 리디렉션 또는 해제·OAuth 허용 목록 정리는 [이슈 #685](https://github.com/dohyunkimmm/footmate/issues/685)에서 사용 현황을 검증한 후 별도 실행합니다. 과거 2026-10-22~23 기록은 당시 이력으로 남깁니다.

## 2026-10-26 · 현행 Cloudflare 운영 및 Vercel 퇴역 진행 상태 정정

- **현행 기준:** [이슈 #685](https://github.com/dohyunkimmm/footmate/issues/685)에 따르면 FootMate 공식 호스팅은 Cloudflare Workers이고, 사용자가 구 Vercel 호스팅을 사용하지 않으며 Supabase의 관련 리디렉션 설정을 정리했다고 확인했다. Supabase Auth 설정값을 연결 도구로 직접 재조회해 독립 검증했다는 뜻은 아니다.
- 구 Vercel FootMate 프로젝트에는 `Pause Project` 명령을 실행했으며 후속 조회에서 `live=false`였다. Git 연결 목록에 FootMate는 확인되지 않았다. **프로젝트 영구 삭제는 아직 완료가 확인되지 않았고, 소유자의 대시보드 최종 승인이 남았다.** 실행하거나 삭제된 것으로 표현하지 않는다.
- `send-beta-notification-email`·`process-beta-email-outbox`의 기본 Beta URL은 [PR #687](https://github.com/dohyunkimmm/footmate/pull/687) 및 이슈 #685 기록에 따라 Cloudflare 주소로 변경됐다. 운영 배포 소스와 GitHub 파일의 일치가 확인됐으나 환경변수 설정값과 실 이메일 발송 성공은 검증되지 않았다.
- 구 Vercel Git 재연결·OAuth 허용 목록을 **미확인이라서 퇴역 보류해야 한다**는 위 과거 지침은 사용자 운영 확인과 이슈 #685의 정정 기록으로 대체한다. 과거 READY·WAF·배포 증빙 자체는 해당 시점 이력으로 보존한다.
- AI Gateway 사용과 `@vercel/oidc` 의존성은 호스팅 퇴역과 별도이므로 유지한다. 문서 동기화 직전 `main` SHA `e29134aac02da85b4529d41ddb642099c489ff19`의 [Actions #40295186529](https://github.com/dohyunkimmm/footmate/actions/runs/40295186529)는 Regression/Browser/Deploy Cloudflare/Production Smoke 모두 SUCCESS였다. 후속 변경은 별도 검사로 확인한다.

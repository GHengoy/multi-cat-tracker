# Operations Log

## [2026-11-23] CONTENT | New post: Playing or Picking On? How to Tell If One Cat Is Bullying Another

- Added short comic-story post targeting "how to tell if one cat is bullying another" / "cats playing or fighting" queries, not previously covered
- Four-panel comic (owner thinks the cats are playing tag -> one cat hiding on the fridge -> noting who chases and who gets blocked -> log shows one cat guarding the hallway, add a second litter box), three takeaways, CTA for the Behavior Notes / Appetite Level / Litter Box Visits columns with the standard Paddle checkout link
- Added linked `<h2>` section to pillar-guide.html ("Telling Rough Play From Bullying") before the FAQ section
- Hero photo: two black cats side by side on a carpet (halseike, CC BY 2.0)
- Passes `validate_post.py`; site rebuilt via `build_site.py`; full unittest suite passes (55 tests)

## [2026-11-16] CONTENT | New post: New Kitten, Grumpy Resident: What to Track When Introducing a New Cat

- Added short comic-story post targeting "what to track when introducing a new cat" / "new cat introduction resident cat stress" queries, not previously covered
- Four-panel comic (new kitten arrives -> only watching the newcomer -> logging both cats daily -> log shows the resident cat skipping meals, slow down), three takeaways, CTA for the Appetite Level / Litter Box Visits / Behavior Notes columns with the standard Paddle checkout link
- Added linked `<h2>` section to pillar-guide.html ("Tracking Every Cat When a New One Arrives") before the FAQ section
- Hero photo: orange tabby kitten on a wooden table (Joseph SARDIN, CC BY 2.0)
- Passes `validate_post.py`; site rebuilt via `build_site.py`; full unittest suite passes (55 tests)

## [2026-11-09] CONTENT | New post: The Water Bowl Keeps Emptying: How to Tell Which Cat Is Drinking More

- Added short comic-story post targeting "how to tell which cat is drinking more water" / "one cat drinking a lot multi-cat" queries, not previously covered
- Four-panel comic (bowl emptying -> blaming the heat -> measured refills and watching who drinks -> log points to one cat, call the vet), three takeaways, CTA for the Water Intake (ml) / Cat Name columns with the standard Paddle checkout link
- Added linked `<h2>` section to pillar-guide.html ("Working Out Which Cat Is Drinking More") before the FAQ section
- Hero photo: cat drinking from a pet fountain (Lisa Zins, CC BY 2.0)
- Passes `validate_post.py`; site rebuilt via `build_site.py`; full unittest suite passes (55 tests)

## [2026-11-02] CONTENT | New post: Who Left That on the Rug? How to Tell Which Cat Is Throwing Up

- Added short comic-story post targeting "how to tell which cat is throwing up" / "which cat is vomiting multiple cats" queries, not previously covered
- Four-panel comic (blaming the guilty-looking cat -> logging time, place and contents -> notes point to the real cat), three takeaways, CTA for the Behavior Notes / Cat Name columns with the standard Paddle checkout link
- Added linked `<h2>` section to pillar-guide.html ("Finding Out Which Cat Is Throwing Up") before the FAQ section
- No hero photo: the image search API timed out on all three attempts
- Passes `validate_post.py`; site rebuilt via `build_site.py`; full unittest suite passes (55 tests)

## [2026-10-29] CONTENT | New post: How to Tell If One of Your Cats Isn't Eating When They Share Food

- Added search-intent post targeting "how to tell if one cat isn't eating" / "multiple cats sharing food bowl who is eating" queries, not previously covered (weight post only mentioned shared bowls in passing)
- Covers switching to scheduled supervised meals, behavioral signs one cat is eating less, ruling out food competition (comparison table + feed-alone test), when to call the vet (~24 hours), and per-cat appetite logging
- 984 words; all forbidden substrings avoided (diagnosis, prescribe, dosage, cures, treats your pet); ends with the standard Paddle checkout CTA
- Added linked `<h2>` section to pillar-guide.html ("Knowing Whether Every Cat Is Actually Eating") before the FAQ section, with a back-link from the new post
- Hero photo: Wikimedia Commons, black-and-white cat eating wet food from a glass bowl (CC BY 4.0, Jay KapLon)
- All posts pass `validate_post.py`; site rebuilt via `build_site.py`; full unittest suite passes (53 tests)

## [2026-10-19] CONTENT | New post: How to Tell Which Cat Is Using the Litter Box

- Added search-intent post targeting "which cat is using the litter box" / "which cat is peeing outside the box" queries, not previously covered (existing litter box post only addressed box count, not identifying the responsible cat)
- Covers direct observation, a short temporary-separation test, reading physical clues (clump size, paw prints, timing, digging style), camera/microchip-reading litter box options, and logging what's found instead of relying on memory
- 919 words; all forbidden substrings avoided (diagnosis, prescribe, dosage, cures, treats your pet); ends with the standard Paddle checkout CTA
- Added linked `<h2>` section to pillar-guide.html ("Figuring Out Which Cat Is Behind a Litter Box Mystery") before the FAQ section, with a back-link from the new post
- No hero photo: 3 Openverse searches (varied query broadening) returned only off-topic or already-used images (one duplicate of the existing how-many-litter-boxes-for-multiple-cats.jpg); published without a lead image per the no-photo fallback
- All posts pass `validate_post.py`; site rebuilt via `build_site.py`; full unittest suite passes (53 tests)

## [2026-10-12] CONTENT | New post: How Often Should You Weigh Each Cat in a Multi-Cat Household?

- Added search-intent post targeting "how often should you weigh your cat(s)" / weight-tracking queries, not previously covered by any post title
- Covers monthly weighing schedule for healthy adults vs. every-two-weeks for kittens/seniors/at-risk cats, what percentage of weight change is worth flagging, practical weighing methods (bathroom scale, carrier subtraction), and why shared food bowls make per-cat weight tracking especially useful in multi-cat homes
- 1003 words; all forbidden substrings avoided (diagnosis, prescribe, dosage, cures, treats your pet); ends with the standard Paddle checkout CTA
- Added linked `<h2>` section to pillar-guide.html ("Tracking Weight Across Multiple Cats") between the seasonal/life-stage section and the FAQ section, with a back-link from the new post
- All posts pass `validate_post.py`; site rebuilt via `build_site.py`; full unittest suite passes (35 tests)

## [2026-09-07] CONTENT | New post: How Many Litter Boxes for Multiple Cats

- Added search-intent post targeting "how many litter boxes for multiple cats" query
- Covers n+1 guideline, placement strategy, observable behavior signals, cleaning frequency impact
- 918 words; all forbidden substrings avoided (diagnosis, prescribe, dosage, cures)
- Added linked section to pillar-guide.html explaining relationship to tracking practice
- All 10 posts pass validation; 26 unit tests pass; 14 files built

## [2026-08-21] LAUNCH | Niche A pipeline (Multi-Cat Household Health & Litter Tracking)

- Selected niche: Multi-Cat Household Health & Litter Tracking (see decisions/niche-selection.md)
- Gumroad product live: https://kimnet8.gumroad.com/l/ecpqxa ($14.99, tracker CSV + guide, cover image included)
- Site live: https://ghengoy.github.io/multi-cat-tracker/
- 7 posts published, all passed content-safety validation (word count, no diagnostic language, real product link)
- Gumroad has no confirmed public API for product creation as of this launch (see decisions/gumroad-integration-decision.md) — product was listed manually by the user; future updates will follow the same manual-assist path unless that changes
- Success metric being tracked going forward: first paid sale (no fixed deadline — organic SEO/discovery takes time)

## [2026-08-25] FEATURE | Amazon 제휴 링크 도입 (검증 1주차 시작)

- 신규 포스트 게시: multi-cat-household-essentials (다묘 가정 실용 용품 14개, 카테고리 검색형 Amazon Associates 링크)
- 허브-스포크 연결: pillar-guide.html에서 링크, 새 포스트에서 pillar-guide.html로 역링크
- 검증 기준: 게시일로부터 1주 고정 기간, 성과와 무관하게 니치 B/C 복제 예정
- 복제 예정일: 2026-09-01 (니치 B/C의 구체적 제품 범위는 그 시점에 별도 브레인스토밍 필요 — 특히 니치 B는 "오디오 제작 기술 콘텐츠 금지" 제약 확인 필요)

## [2026-08-26] FEATURE | 뉴스레터 레이어 도입 (beehiiv, 니치 A)

- `templates/base.html` 푸터에 beehiiv 구독 링크 추가 (https://multi-cat-tracker.beehiiv.com/subscribe)
- 전체 10개 페이지(포스트 9개 + index)에 자동 반영, 별도 콘텐츠/스크립트 변경 없음
- 목적: 무료 재방문 채널 — 새 포스트 게시 시 재방문 유도, 구독자 수 게이팅 없이 니치 B/C로 복제 예정

## [2026-08-27] FEATURE | 결제 프로세서 마이그레이션 준비 (이용약관 페이지 신설)

- `build_site.py`에 unlisted 페이지 지원 추가, `posts/terms.html` 신설 — 사이트에 배포되지만 index엔 미노출
- Gumroad → Paddle 전환의 1단계: Paddle 심사 시 요구되는 라이브 이용약관 페이지 준비 완료
- 실제 결제 링크 교체(Task 5)는 Paddle 계정 승인 후 별도로 진행

## [2026-08-31] FEATURE | 개인정보처리방침 페이지 신설 (Paddle 도메인 승인 요건)

- `posts/privacy.html` 신설 — Paddle이 체크아웃 도메인 승인 심사 시 요구하는 개인정보처리방침 페이지, index엔 미노출
- nav에 Privacy 링크 추가 (Home / Terms 옆)

## [2026-08-31] FEATURE | 결제 프로세서 마이그레이션 완료 (Gumroad → Paddle)

- 9개 포스트의 구매 링크를 Paddle.js 체크아웃 오버레이 트리거(`data-paddle-price-id`)로 전체 교체
- `templates/base.html`에 Paddle.js 스크립트 + 전역 클릭 위임 리스너 추가(포스트마다 JS 반복 없음)
- `scripts/validate_post.py`의 필수 검사를 gumroad.com 링크에서 `data-paddle-price-id` 속성으로 변경, 관련 테스트 업데이트
- `posts/terms.html`의 판매자 실명/연락처 플레이스홀더를 실값으로 확정
- 기존 Gumroad 상품(kimnet8.gumroad.com/l/ecpqxa)은 삭제하지 않고 유지(비용 없음), 사이트에서만 링크 제거
- Paddle 도메인 승인(ghengoy.github.io)이 아직 Pending이라, 승인 완료 전까지는 실제 체크아웃이 거부될 수 있음 — 승인 완료 여부는 별도 확인 필요

## [2026-09-06] FEATURE | sitemap.xml 자동 생성

- `build_site.py`에 `site.json` 기반 sitemap.xml 생성 기능 추가(파일 없으면 기존과 동일 동작 — 하위 호환)
- Search Console 제출용 URL: https://ghengoy.github.io/multi-cat-tracker/sitemap.xml
- 개별 포스트/index 출력은 이번 변경으로 영향받지 않음

## [2026-09-07] FEATURE | Paddle 결제 후 상품 배송 (비밀 감사 페이지)

- 결제 완료 시 successUrl로 비밀 감사 페이지(thank-you-bbylbimjkt0u.html)에 리다이렉트, 페이지에서 zip 다운로드
- 다운로드 파일: docs/dl/mct-xwnxcbptip81.zip — **product/product.zip 재생성 시 이 사본도 수동 갱신 필요**
- 감사 페이지는 noindex + 사이트 내 미링크 + sitemap 자동 제외(posts/ 기반 생성)
- URL 난독화 기반 보호 — 슬러그 유출 시 새 슬러그로 교체, 매출 증가 시 웹훅+서버리스로 업그레이드 (스펙 참고)

## [2026-10-03] SEO | Meta descriptions, canonical, Open Graph + homepage product block

- Every post JSON now carries a `description`; `build_site.py` renders description/canonical/og tags via `{{HEAD_META}}` in base.html
- `site.json` gained `title`, `description`, `og_image`; index page title is now the site name instead of "Home"
- Added `homepage.json` (hero + $14.99 product box, Paddle checkout button) — previously the homepage had no buy button
- `build_site.py` unified across all three niche repos (unlisted posts, homepage hero, Paddle-or-URL buy button)
- Context: Search Console showed only the homepage indexed and sitemaps "couldn't fetch"; sitemaps resubmitted and indexing requested 2026-10-03

## [2026-10-29] CONTENT | 기존 포스트 12편을 4컷 만화+핵심 3줄 형식으로 변환

- 기존 포스트 12편을 4컷 만화+핵심 3줄 형식으로 변환 (본문 html만 교체, json/슬러그/URL 유지)
- 대상: how-to-tell-if-one-cat-is-not-eating, analyzing-patterns-with-your-vet, daily-tracking-routine, how-many-litter-boxes-for-multiple-cats, how-often-to-weigh-cats-multi-cat-household, how-to-use-the-tracker, multi-cat-household-essentials, seasonal-life-stage-adjustments, tracking-faq, tracking-mistakes-to-avoid, which-cat-is-using-the-litter-box, why-tracking-matters
- 제외: terms, privacy(법적 문서), pillar-guide(허브 페이지)
- 이전 장문 버전은 git 히스토리에 보존

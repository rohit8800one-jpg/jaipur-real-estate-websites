# QA report — Jaipur Real Estate JDA Property (pilot, S09 The Smart Investor)

- Client: Jaipur Real Estate JDA Property — Jaipur, Rajasthan
- Slug: `jaipur-real-estate-jda-property`
- Story: S09 The Smart Investor · cast west · style soft_morning_pastel (accent #D9A7A0) · headline H1
- Phone: +91 86193 37353 (wa/tel 918619337353)
- Project type: mixed
- Date: 2026-12-10
- Method: v2 mechanical backwards rebuild (S05-v2 method). Raw generations in
  `~/workspace/dive-story-rollout/pilot/jaipur-real-estate-jda-property/raw/` (s1–s6.webp
  1600×1600 + comp1–comp6.png). Original index.html backed up to
  `~/workspace/dive-story-rollout/pilot/jaipur-real-estate-jda-property/index-backup.html`.

## Images

- Generated: 6 · Used: 6 · Wasted: 0 (all 6 accepted on first attempt, no regenerations)
- Hero weight: 569 KB total (s1 85,006 B; s2 89,484 B; s3 89,632 B; s4 93,736 B;
  s5 124,614 B; s6 100,318 B) — every scene 1024×1024 and ≤ 150 KB, total ≤ 1.2 MB
- Composite asserts: inner paste max abs diff = 0 for comp1–comp5 (all 5 pass)
- `node --check story-ring.js`: OK
- All 6 raw generations viewed before use; all 6 composited scenes viewed after build.
  No stray AI text anywhere; laptop/tablet screens blank; paperwork blank; no
  numbers, charts with figures, or legible text in any image. Same family
  recognisable across scenes (man light-blue shirt, woman pink, girl, boy);
  note the woman's hairstyle varies (bun / ponytail / loose) between scenes.
- Portal check: s1 laptop screen, s2 tablet, s3 car windshield, s4 document folder,
  s5 binoculars all sit in the central 50% with plain/empty interiors; s6 anchor
  (family overlooking Jaipur, fort in the background, blank nameboard) kept as-is.

## QA gate (playbook §10)

- [x] Client name spelled exactly as `client_display_name` in headline, loader,
  and on the nameboard — **PARTIAL**: headline ("Find Your Dream Home / with
  Jaipur Real Estate JDA Property") and loader ("JAIPUR REAL ESTATE JDA PROPERTY")
  are exact. The s6 nameboard is BLANK — no logo/name compositing step was in
  this task's scope (same as the S05 samples). Needs a compositing pass if the
  name must appear on the board. (`logo.webp` exists in the site dir, unused.)
- [ ] Real logo composited (or `NEEDS_LOGO` logged); correct aspect ratio; legible
  at mobile size — **OPEN**: no logo was composited onto any scene in this task.
  Log as NEEDS_LOGO-COMPOSITE (logo file exists in the site dir).
- [ ] Seam test: scroll slowly through all 5 transitions on desktop and mobile,
  no visible rectangle, jump or colour pop — **NOT TESTED LIVE** (no live browser
  in this subagent). Pixel-diff asserts pass (0 for all 5). Static composited
  stills DO show the paste-rectangle edge — most visibly in s2 (paste extends
  above the tablet, cutting across the parents' faces) and s4 (paste top edge
  across the parents' foreheads), because the mechanical paste is a fixed central
  square regardless of portal size. The shared engine's feather (0.03→0.05) +
  crossfade is designed to hide this in motion, exactly as in S05-v2 — but the
  live scroll test must be done by the coordinator before sign-off.
- [x] Same person recognisable across scenes; hands and faces clean — **PASS**
  (minor hairstyle variation noted above; no distorted hands/fingers seen).
- [x] No stray AI text anywhere in the images — **PASS**.
- [x] Ritual/iconography matches `ritual` — **PASS** (neutral; no religious
  iconography shown).
- [x] No returns/appreciation claims anywhere (especially S09) — **PASS** for all
  story content: chapters, scene titles/lines, images. **FLAG (pre-existing site
  copy, NOT added by this task):** the #insights news row still carries a
  third-party RSS headline "…Jaipur record double-digit price growth", and the
  listing detail panel carries the pre-existing label "Price on request". Both
  predate this task; coordinator to decide whether to strip them. No price,
  return, appreciation or growth-percentage claim was added by this build, and
  no RERA number appears anywhere.
- [x] Footer disclaimer present; RERA shown only if provided — **PASS**: footer
  now reads "Demo listings — real properties replace them after the owner shares
  them. Visuals are representative." No RERA supplied, none shown.
- [x] Call and WhatsApp buttons work with the right number — **PASS (markup
  verified, not live-clicked)**: tel:+918619337353 and wa.me/918619337353
  throughout (hero call card, contact, footer, float button); SITE_CONFIG
  wa/tel 918619337353, displayPhone "+91 86193 37353".
- [x] Hero asset weight within target — **PASS** (569 KB ≤ 1.2 MB).
- [ ] Reduced-motion and no-WebGL fallbacks work — **NOT TESTED LIVE** (shared
  `story-engine.js` / `story-style.css` byte-identical to the verified samples;
  fallback uses scene 1 per the engine header). Coordinator to confirm in the
  live render check.

## Site build (Step C) — verified

- CSS `../new-style.css` → `../story-style.css`; scripts `../dive-ring.js` +
  `../dive-engine.js` → `./story-ring.js` + `../story-engine.js`;
  `../site.js` and `../effects-newstyle.js` kept. All five references resolve.
- SITE_CONFIG parses: scenes[6], chapters[3], brand {primary #101A35,
  accent #D9A7A0}, story {S09, west, soft_morning_pastel}; name/wa/tel/
  displayPhone/areas (["Jaipur"])/photos (6)/listings (6) unchanged.
- Hero initial text = chapter 1; Next card = scene 2 ("The Growth Map" /
  "Where the city is going"); loader-name exact client name; loader-sub
  "THE SMART INVESTOR".
- Section order now: listings → insights → contact → about (About block moved
  byte-identical — verified against the backup).
- No "Demo Homes" text anywhere; no demo ribbon; shared `story-engine.js` /
  `story-style.css` untouched (md5 matches the dive-story-samples copies).
- No push made (coordinator pushes).

## Needs review (for the coordinator)

1. Live scroll/seam test (all 5 transitions, desktop + mobile) — s2/s4 paste
   edges are visible in static stills; confirm the engine hides them in motion.
2. Nameboard/logo compositing — s6 nameboard is blank; decide whether to
   composite the client name/logo (logo.webp exists in the site dir).
3. Pre-existing "double-digit price growth" news headline and "Price on request"
   panel label — strip or keep (predates this task; conflicts with the S09
   no-claims rule if read strictly).
4. Reduced-motion / no-WebGL fallback live check.

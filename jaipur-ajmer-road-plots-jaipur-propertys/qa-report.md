# QA report — Jaipur Ajmer Road Plots - Jaipur Propertys · S01 The Happy Family (phase 3, B08)

Client: Jaipur Ajmer Road Plots - Jaipur Propertys, Jaipur · phone +91 78789 78525 ·
story S01, cast west, style golden_hour_cinematic, headline H1, accent #D9A7A0.
Group S01-west-golden_hour_cinematic-g1 (shared s3–s6). Built 2026-12-10. No push (coordinator pushes).

## QA gate (playbook §10) — honest verdicts

- [x] **PASS — Client name exact in headline, loader, nameboard.** Headline
  "Find Your Dream Home / with Jaipur Ajmer Road Plots - Jaipur Propertys", loader-name as on the original site, loader-sub
  "THE HAPPY FAMILY". Nameboard: S01-west-golden_hour_cinematic-g1 rect 546,131,187,163.
- [~] **PARTIAL — No logo on file (NEEDS_LOGO).** clients.csv has no logo_path for
  this client, so the site uses its text wordmark. No logo was invented or drawn.
- [ ] **FAIL (not live-verified) — Seam test.** No live scroll probe was possible
  from this build (no browser in this subagent); still-image review of the 5
  composited scenes only. The coordinator's live desktop + mobile scroll check
  is still required before this counts as passed.
- [x] **PASS — Same family recognisable across s1–s2 and the shared s3–s6.**
  Per-client character sheet used as reference for s1/s2; outfits match the
  group sheet. Hands and faces clean in all used images; no extra fingers or
  distorted hands visible. Children only in wholesome everyday settings, fully clothed.
- [x] **PASS — No stray AI text.** No legible text, logos or watermarks anywhere
  except the composited nameboard (real client name, by script). Portal
  interiors blank/plain as generated.
- [x] **PASS — Ritual neutral.** No religious iconography.
- [x] **PASS — No returns/appreciation claims anywhere** (no prices, no RERA
  number, no claims in text or images).
- [x] **PASS — Footer disclaimer present.** Footer reads "Demo listings — real
  properties replace them after the owner shares them. Visuals are representative."
  No RERA number anywhere (none supplied).
- [~] **PARTIAL — Call/WhatsApp numbers verified in markup, not live-clicked.**
  SITE_CONFIG wa/tel/displayPhone as recorded in story.json; links present in
  the call card, visit card, footer where the original site had them.
- [x] **PASS — Hero weight 612 KB (target ≤ 1.2 MB), each scene ≤ 150 KB.**
- [x] **PASS — Pixel-diff 0 for all 5 composite pastes** (composite.py asserts).
- [ ] **Not checked here — Reduced-motion and no-WebGL fallbacks.** Engine is
  the fixed shared story-engine.js; fallback behaviour unchanged from pilot.

## Defects / notes

- s1 v1 face-cover (regenerated, fixed)
- s2 pointing fingers cross paste edge (accepted - reads as pointing into portal)
- s2 retry face-cover (rejected, reverted to v1)

## Generation log

- Generated: 7 (used 5, wasted 2).
  Per-client: character sheet + s1 + s2. Shared: s3–s6 from S01-west-golden_hour_cinematic-g1.
- 

# 2025-2026 Ear-Clip Headphones Research Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Produce a source-auditable China-market buying report for true C-bridge ear-clip headphones, with independent fact checking, negative-signal analysis, current price bands, a Top 5, and a one-product decision.

**Architecture:** Research is separated into market inventory, product facts, comfort/sound/reliability evidence, price evidence, and final weighted judgment. Every decision-relevant assertion uses the requested confidence tags and traces to a row in `sources/source_matrix.md`; the final report distinguishes verified facts, multi-source inference, anecdotes, conflicts, and unknowns.

**Tech Stack:** Markdown, Git, primary-source web research, cross-platform user-review search, reproducible URL/date evidence matrix.

**Spec:** `C:/Users/1/.codex/attachments/6942a9ef-7f9e-4843-9c91-912b55054537/pasted-text.txt`

## Global Constraints

- Purchase region is mainland China; Pinduoduo is primary, with JD and Tmall as price cross-checks.
- Core budget is CNY 200; prioritize CNY 150-250 and consider CNY 70-150 legitimate OEM products.
- Include only genuine C-bridge/open ear-clip headphones; exclude bone conduction, in-ear TWS, ordinary ear-hook OWS, counterfeits, and lookalikes.
- Weighting: comfort 30%, reliability 25%, sound 25%, leakage 8%, connection 5%, battery 4%, domestic after-sales 3%.
- AI translation, AI assistants, gaming, and sports-only features receive zero weight.
- Scan products released or newly sold in China from 2025-08-24 through 2026-08-24, while retaining older mature models as comparisons.
- Important claims must be tagged `[CONFIRMED]`, `[LIKELY]`, `[ANECDOTAL]`, `[CONFLICT]`, or `[UNKNOWN]`.
- Prefer mainland direct networking; do not modify proxy/VPN/global network settings.
- Store project, evidence, and outputs on D drive.

---

### Task 1: Research schema and complete candidate inventory

**Files:**
- Create: `README.md`
- Create: `research/market_scan.md`
- Create: `sources/source_matrix.md`

**Interfaces:**
- Consumes: user specification and official product naming/release sources.
- Produces: canonical model names, brand ownership classification, release status, China availability, form-factor eligibility, and source-row IDs used by all later files.

- [ ] **Step 1:** Search official brand sites, manuals, launch news, certification records, and major China storefronts for every named brand/model and the required phone/IoT ecosystems.
- [ ] **Step 2:** Reject non-C-bridge products and record ambiguous/rebadged/SKU-confused models explicitly.
- [ ] **Step 3:** Write a candidate table with model, release date, official price, China availability, eligibility, and confidence tag.
- [ ] **Step 4:** Add one evidence-matrix row per source with brand, model, URL, source type, publication/access date, supported claim, official/promotion flags, confidence, and notes.
- [ ] **Step 5:** Verify every included candidate has at least one traceable source row.

### Task 2: Product facts, brand background, and phone-brand ecosystem

**Files:**
- Create: `research/brand_background.md`
- Create: `research/phone_brand_ecosystem.md`

**Interfaces:**
- Consumes: canonical candidates and source IDs from Task 1.
- Produces: corrected specifications, codec support, model-family distinctions, corporate/ecosystem classification, and missing strong candidates.

- [ ] **Step 1:** Verify official specifications and manuals, keeping MC2/MC2 Air/MC2 S, C50/C50S/C50i, HONOR/HONOR CHOICE, and all SE/Pro/channel SKUs separate.
- [ ] **Step 2:** Scan Xiaomi, REDMI, OPPO, OnePlus, vivo, iQOO, HONOR, HONOR CHOICE, realme, Huawei benchmark products, and other major phone/IoT brands.
- [ ] **Step 3:** Record explicit corrections to the previous ChatGPT hypotheses, including unsupported or contradicted claims.
- [ ] **Step 4:** Cross-check all decision-relevant facts against the evidence matrix and add missing source rows.

### Task 3: Comfort and sound-quality evidence

**Files:**
- Create: `research/comfort.md`
- Create: `research/sound_quality.md`

**Interfaces:**
- Consumes: eligible candidate inventory and verified specifications.
- Produces: normalized comfort and music-listening judgments for weighted scoring.

- [ ] **Step 1:** Collect weight, C-bridge material/geometry, contact-area, eyeglass, ear-size, looseness, and 2-hour/4-hour/all-day evidence.
- [ ] **Step 2:** Collect bass, midrange, vocal, treble fatigue, stage, volume, quiet-volume, leakage, and office-background-music evidence; prefer measurements and direct A/B comparisons.
- [ ] **Step 3:** Separate physical facts from reviewer inference and isolated fit anecdotes.
- [ ] **Step 4:** Assign evidence-limited comfort and sound scores with confidence levels, leaving unsupported dimensions unknown.

### Task 4: Reliability and independent negative search

**Files:**
- Create: `research/reliability.md`
- Create: `research/negative_feedback.md`

**Interfaces:**
- Consumes: shortlisted eligible products and exact model aliases.
- Produces: per-model negative-search log, failure-mode clusters, A/B/C/D classification, and reliability confidence.

- [ ] **Step 1:** For each prospective Top 10 model, run the complete Chinese negative keyword set specified by the user; for internationally sold models also run the complete English set.
- [ ] **Step 2:** Record platform, date, exact model, failure category, independence/duplication assessment, and source row for each useful signal.
- [ ] **Step 3:** Classify findings as isolated case, repeated pattern, model-level risk, or brand-level risk without inferring defect rates from review counts.
- [ ] **Step 4:** Mark new products as having unconfirmed long-term reliability even when complaints are scarce.
- [ ] **Step 5:** Answer the QCY C50S, Baseus MC2 sample-size, and mature Edifier-model questions directly.

### Task 5: Pricing and legitimate OEM/white-label audit

**Files:**
- Create: `research/pricing.md`
- Create: `research/oem_white_label.md`

**Interfaces:**
- Consumes: exact product/SKU identities and China storefront evidence.
- Produces: channel-aware current price ranges, historical lows, buy-price thresholds, and an OEM value/risk conclusion.

- [ ] **Step 1:** Record launch MSRP, current official price, common JD/Tmall/Pinduoduo prices, historical lows, access date, seller type, subsidy status, and SKU ambiguity.
- [ ] **Step 2:** Treat ephemeral or login-personalized prices as observations rather than universal prices.
- [ ] **Step 3:** Investigate legitimate OEM candidates for manufacturer, chipset, battery, driver, C-bridge, microphone, shell/rebrand relationships, and broad quality feedback.
- [ ] **Step 4:** For every OEM candidate above CNY 150, compare its evidence and warranty value against established-brand alternatives.
- [ ] **Step 5:** Give each finalist explicit strong-buy, normal-buy, and poor-value thresholds.

### Task 6: Weighted synthesis and final deliverables

**Files:**
- Create: `FINAL_RECOMMENDATION.md`
- Create: `CHATGPT_HANDOFF.md`
- Modify: `README.md`

**Interfaces:**
- Consumes: Tasks 1-5 evidence and scores.
- Produces: Top 10 table, Top 5, budget-specific choices, one final personal purchase, corrections, unresolved questions, and handoff metadata.

- [ ] **Step 1:** Build a weighted score table using exactly 30/25/25/8/5/4/3 and show evidence confidence separately from score.
- [ ] **Step 2:** Perform a sensitivity check so weak evidence cannot create false precision or outrank mature evidence without explanation.
- [ ] **Step 3:** Answer all ten mandatory user questions and identify any fully missed strong models.
- [ ] **Step 4:** Write `CHATGPT_HANDOFF.md` with all required fields; leave only remote-dependent fields explicitly blocked if the repository URL remains unavailable.
- [ ] **Step 5:** Validate links, required confidence tags, model-name consistency, Top 10 negative-search coverage, and source-matrix columns.

### Task 7: Git verification and delivery

**Files:**
- Modify: `CHATGPT_HANDOFF.md`

**Interfaces:**
- Consumes: complete verified report tree.
- Produces: committed research branch and, when a valid remote is supplied, pushed GitHub state.

- [ ] **Step 1:** Run repository-wide searches for placeholders, missing required sections, untagged major claims, and malformed URLs.
- [ ] **Step 2:** Review `git diff --check`, repository status, and the final rendered Markdown structure.
- [ ] **Step 3:** Commit all research and record branch and commit SHA in `CHATGPT_HANDOFF.md`; amend once if needed so the handoff points to the delivered commit.
- [ ] **Step 4:** If a valid GitHub remote exists, push the branch and verify it remotely; otherwise report the missing remote as the sole push blocker without inventing a URL.

## Self-Review

- Spec coverage: all requested brands, phone ecosystems, white-label scope, comfort/sound dimensions, negative-keyword protocol, reliability taxonomy, price channels, ten final questions, Top 5, and Git handoff are assigned above.
- Placeholder scan: no implementation step depends on unspecified research content; unknown evidence must be marked `[UNKNOWN]` rather than fabricated.
- Type consistency: `sources/source_matrix.md` is the single evidence ledger; all research files consume canonical model names and traceable source rows from it.

# Ad Creative Machine — Changelog

All notable changes to this skill are documented here. Each entry includes who requested/made the change and when.

---

## v3.9 — 2026-07-15
**Author:** Florin (audit executed by Claude)

### Consistency Audit — Mode 12 template modernized + 8 contradiction fixes

Full-skill audit found stale/contradictory guidance that could produce wrong output. All fixes are surgical; no behavior changes beyond resolving contradictions in favor of the newest rules (SKILL.md Rules 26-28).

**1. Mode 12 package template rewritten to the simplified format (layer_3):** The concrete template still showed the OLD format — per-shot shot lists on video simplu and dual "Varianta A (filming brief) / Varianta B (scene-by-scene AI prompts)" on scripts — directly contradicting SKILL.md Rule 28 and Mode 12 Key Rules 6-7. Template now shows: image ads = mandatory Nano Banana 2 prompt + text pe imagine; video simplu = one one-shot AI prompt (Kling/VEO via magnific-skill) + text pe ecran cu timing + muzică; scripts = word-by-word only + Tone VO. Scene-by-scene prompts moved to optional `prompturi-ai.md` on explicit request. Stale v3.5 changelog line ("dual format per scene") corrected; v3.6 entry added in layer_3's internal version history.

**2. Rule 15 exception:** "AI production is opt-in" now explicitly excepts Mode 12, whose standard format includes AI prompts by default (removable with `+numai filmare`). Previously Rules 15 and 28 contradicted each other.

**3. Hook names unified to canonical Layer 1 names:** Mode 12 references to "#2 Transformation/Demo", "#4 Mechanism/Authority", "#10 Curiosity/Identity" corrected to Transformation Reveal / Mechanism Reveal / Curiosity/Secret everywhere (SKILL.md + layer_3). "#10 Curiosity/Identity" was the riskiest — it mislabeled the hook's pillar pairing (Open Loop + Emotion, not Identity).

**4. Anti-repetition check hardened:** "From time to time, review ad_history/losing_angles" → "ALWAYS, before every batch" — aligning with Cross-Layer Rule 9 (losing angles are a hard constraint) and the library's "ALWAYS check" note.

**5. Rule 11 on-screen text exception:** Blanket "NO on-screen text overlays" now carves out Mode 12 video simplu (silent-first, deliberately built on on-screen text).

**6. "AI prompt (optional)" on image ads → mandatory,** matching the package composition and simplified format.

**7. Branding:** Onboarding intro said "Sunt Content Machine" — corrected to "Sunt Ad Creative Machine" to match the skill name.

**8. Dimensions/stack alignment:** Rule 27 image spec now covers both placements (9:16 Reels + 1:1 Feed); layer_4 Section 6 got a tool-stack note clarifying its 16:9/4K examples are illustrative, with defaults deferring to Rule 27 / magnific-skill (9:16 1080x1920 + 1:1).

### Polish pass (same audit, second sweep — deeper read of all layers)

**9. Quality Gate restored in the Mode Execution Protocol (layer_3):** The 7-step protocol in layer_3 was missing the Quality Gate entirely (SKILL.md has it as Step 5) and instead had a Step 6 "Intelligence Briefing" instructing to "explain WHY each creative choice was made" — directly contradicting the lean-output rules (1-line notă strategică, no pillar scores shown, research stays in background). Step 5 is now the silent Quality Gate (full pre-delivery checklist, fix-before-deliver); Intelligence Briefing removed, strategic reasoning constrained to the notă strategică + brief file.

**10. Unconditional guarantee purged from layer_1 script templates:** Templates 3.1 (PAS) and 3.4 (Curiosity/Mechanism) ended with "CTA: [... + guarantee]" / "[Try it risk-free + guarantee]" with no verification condition — a Claude filling the template would insert a guarantee by default, violating the verify-first rule. Both templates (plus the trust-hook line) now say "guarantee ONLY if verified on product page".

**11. Romanian layer guarantee trap fixed:** The translated-vs-native table recommended "Funcționează sau primești banii înapoi" as the better phrasing for "Rezultate garantate" — a money-back claim with no verification condition. Now conditional on verified guarantee, with a safe COD alternative ("Vezi produsul înainte să plătești — plata la livrare").

**12. Modifier stacking contradiction (layer_3):** "Avoid +depth with Quick Start" contradicted Mode 2's own `+depth` modifier. Clarified: heavy research stacking is what to avoid (use Full Analysis); Mode 2's `+depth` only bumps 3→5 scripts.

**13. Mode 2 script count aligned:** layer_3 said "3 scripts", SKILL.md mode table says "3-5". Now "3-5 (default 3; 5 with +depth)" in both.

**14. Naming convention reconciled:** SKILL.md pattern `[product]-[mode]-[date]` vs layer_3 multi-file pattern `[product]-[mode]-[date]-[type]` — SKILL.md now states both are valid and the per-mode spec in Layer 3 wins for multi-file modes.

---

## v3.8 — 2026-07-01
**Author:** Florin

### Price/Rating Hard Prohibition + Angle/CTA Diversity + Magnific Production Stack

Three coordinated changes applied from an updated SKILL spec, then propagated across all reference files for consistency.

**1. HARD PROHIBITIONS — no price, no star ratings (any mode):**
- Added a `HARD PROHIBITIONS` block to Core Identity: price is never spoken/written in any script, hook, CTA, or copy; star ratings ("4.8 stele") are never cited. Social proof uses people-counts and testimonials instead.
- Added "Default audience: 50+ (health/pain niche)" to Core Identity.
- Propagated the prohibition everywhere it contradicted old guidance: Quality Gate #7 and #13, Cross-Layer Rule #21, the Reference Routing table, layer_1 Section 5 (added a prohibition banner; removed "Price" from CTA components; rewrote 5.4 "Price Presentation" → "Price — Not in Creative"; reframed 5.6 tiers to price-free bundle framing; cleaned specificity examples and hook/proof templates of price and star scores), layer_3 Mode 12 CTA checkpoints, the romanian_language_layer social-proof example, and theory_reference (social-proof heuristic, Anchoring heuristic, Decoy heuristic, Most Aware stage, Redefinition technique, offer cross-reference — all stated-price examples removed, psychology reframed to anchor on effort/outcome/old-way instead of amounts).
- **Kept intentionally:** price *benchmarks* in layer_2 product library and price *psychology* in theory_reference remain — these inform research/positioning and the landing page, never the ad. Marked clearly as such.

**2. Angle Diversity & CTA Diversity — new core sections:**
- Added "Angle Diversity & Anti-Repetition (CORE RULE)" — every script a distinct angle, check history first, don't anchor on landing-page bullets, conversion is the only goal.
- Added "CTA Diversity (action-first)" — CTAs vary script to script, price-free, from direct to creative.
- Reinforced variety in Quality Gate #7/#13, Rule #21, and layer_1 Section 5 CTA elements.

**3. AI production stack → Magnific (replaces "echipa Florin" Manus/Sora stack):**
- Rewrote Cross-Layer Rule #27: production runs in Magnific; when AI specs are needed, hand off to `magnific-skill`. Stack: Nano Banana 2 (images, 2K 9:16), Kling 2.5 (silent b-roll), VEO 3.1 Fast (talking-head with audio), Kling 2.6 (first/last-frame transformations). Generation prompts in English; only spoken lines in Romanian (with diacritics, numbers spelled out).
- Aligned Rule #28, the Ask-First AI video prompt, and all of layer_3 (Mode 12 composition, tool-stack blocks, Variant B header, rules #7/#10, generic tool recommendation) to the Magnific stack. No more Manus / Sora / Runway / Pika / Midjourney references anywhere in active guidance.

**Also fixed:** architecture intro said "11 operational workflows" — corrected to 12 (Test CBO Package is Mode 12).

**Why this change:**
- Price and star ratings on-creative were causing compliance friction and sticker-shock in a COD market; the offer levers (plata la livrare, livrare 24-48h, 1+1 gratis) close better without them.
- Anti-repetition is the #1 requirement — codifying it as a core rule prevents the model from re-serving stale angles or anchoring on marketing bullets.
- Production fully moved to Magnific with a dedicated `magnific-skill`; the old US-tool defaults were dead references.

**Files changed:**
- `SKILL.md` — Core Identity (HARD PROHIBITIONS + default audience), new Angle/CTA Diversity sections, Quality Gate #7/#13, Rules #21/#27/#28, routing table, Ask-First prompt, intro mode count
- `references/layer_1_framework.md` — Section 5 rewrite (price-free), specificity + hook/proof/offer templates cleaned of price and star scores
- `references/layer_3_modes.md` — Mode 12 CTA checkpoints + full AI stack → Magnific
- `references/theory_reference.md` — social-proof heuristic, Most Aware stage, Redefinition technique, offer cross-reference (price-as-background-only notes)
- `references/romanian_language_layer.md` — social-proof example → people-count (no star)
- `CHANGELOG.md` — This entry

---

## v3.7 — 2026-04-20
**Author:** Florin

### Simplified Mode 12 Output Format + Team Tool Stack Default

After testing Mode 12 live on FixCearceaf™ product, two refinements:

**Simplified output format:**
- Output is now a SINGLE file (`pachet.md` + `.docx`) containing everything. No more separate `prompturi-ai.md` or `shot-list.md` files by default — redundant and confusing for the team.
- Per asset format is flat and direct:
  - **Image ADS:** AI prompt + text on image. Nothing else.
  - **Ads normale (Video Simplu):** "Cum arată" (short description) + ONE-SHOT AI prompt for the whole clip + text on screen with timing + music direction.
  - **Ads cu script:** Just the word-by-word script with hook label + VO tone. Team handles production.
- No more dual "Varianta A (filming) + Varianta B (scene-by-scene AI)" structure per script — too much. Scripts are the text, production method is team's call.

**Team tool stack default:**
- **Images:** Manus / Nano Banana (NOT Midjourney/Ideogram/Flux by default). Prompts optimized for these tools.
- **Video AI:** Sora / Kling (NOT Runway/Pika by default). One-shot prompts per clip (no scene-by-scene for simple ads).
- Added Cross-Layer Rules #27 (tool stack) and #28 (simplified output format) to make this explicit.

**Why this change:**
- Test run on FixCearceaf produced 5 files when 1 was enough. Team feedback: "prea multe pagini ciudate" on DOCX.
- Tool stack was defaulting to US creator tools (Midjourney/Runway) instead of team's actual tools.
- Scripts with scene-by-scene AI prompts were never used by the team — they prefer to decide filming vs AI themselves.

**Files changed:**
- `SKILL.md` — Added Cross-Layer Rules #27 (tool stack) and #28 (simplified format)
- `references/layer_3_modes.md` — Updated Mode 12 Package Composition + Key Rules + Output Structure to reflect simplified single-file format and default tool stack
- `CHANGELOG.md` — This entry

---

## v3.6 — 2026-04-20
**Author:** Florin

### Mode 12: Test CBO Package — Brand/Demo Test Pack, NO UGC

New operational mode dedicated to CBO test campaigns. Generates a **7-asset package** (Standard: 2 image ads + 2 video simple + 3 video cu script) designed specifically for the reality of Meta test dynamics: winning creatives continue getting spend even after new tests launch, so every asset must be **mainstream-quality from asset #1**, never "draft."

**Why this mode exists:**
- Mode 2 (Quick Start) delivered only 3 scripts — not a full CBO test package
- Team tests were inconsistent quality because "it's just a test" mindset
- Meta CBO continues spending on winners indefinitely → tests must be production-ready from start
- UGC was bleeding into tests when test mode should be 100% product-first brand/demo voice

**What's included in Mode 12:**
- Restricted hook pool: ONLY 6 hooks (#1, #2, #4, #5, #10, #11) — based on pattern analysis of the team's Pre-made Scripts library (~230 scripts)
- No UGC hooks allowed (#3 Neighbor/Testimonial explicitly excluded)
- Product in first 2 seconds of every asset
- Every video scriptat delivered in DUAL format (filming brief + AI prompts per scene)
- Every video simplu works on mute (text on screen, not voice-over narrative)
- New modifiers: `+minimal` (3 assets), `+agresiv` (10 assets), `+numai AI`, `+numai filmare`, `+cu garantie`

**Based on data, not theory:**
Pattern analysis of the Pre-made Scripts sheet (SISTEMUL_SISTEMELOR_exemplu.xlsx) revealed 6 recurring hook patterns for product-centric non-actor creatives:
- "Vrei să [result] fără [friction]?" → Problem Call-Out (Hook #1)
- "Uite cum [X] în [timeframe]" → Transformation (Hook #2)
- "Știai că [fact]?" → Shocking Fact (Hook #5)
- "Iată cum arată [X]" → Look-at-This (Hook #11)
- "Toți [audience] trebuie să vadă" → Curiosity/Identity (Hook #10)
- "[Product] folosit în [authority]" → Mechanism (Hook #4)

These 6 hooks became the Mode 12 test pool. Excluded: #3 (UGC), #7 (too complex), #8 (needs verified guarantee), #12 (too sophisticated for cold).

**Files changed:**
- `references/layer_3_modes.md` — Added Mode 12 full spec (after Mode 11, before Mode Interaction Rules). Updated Mode Detection Table. Added Test-first path to Mode Sequencing. Added 3 entries to Mode Incompatibilities. Updated document version to 3.5.
- `SKILL.md` — Added Mode 12 row to Mode Detection Table. Added 5 Mode 12 modifiers. Added Test-first path to Mode Sequencing. Added 2 new Key Mode Rules. Added Cross-Layer Rule #26. Updated header from "11 Modes" to "12 Modes".
- `CHANGELOG.md` — This entry.

**Cross-reference:**
Pattern source data: `SISTEMUL_SISTEMELOR_exemplu.xlsx` → sheet "Pre-made Scripts" (231 rows analyzed).

---

## v3.5 — 2026-04-05
**Author:** Florin

### CONTEXT.md — Live Session Memory
- New file: `CONTEXT.md` acts as the skill's short-term memory. Gets updated throughout a session with current product, decisions made, corrections applied, pending tasks.
- Auto-archives old context at session start (`CONTEXT-[date].md`), reads it for preferences before resetting.
- **Why:** If the context window closes mid-session or a new session picks up, reading CONTEXT.md gives instant continuity. No more "where were we?"

### Auto-Changelog System
- New rule: when any skill file is modified during a session, the skill automatically drafts a changelog entry and presents it to the user for confirmation before saving.
- **Why:** The changelog was being forgotten. Now it's enforced — every change gets documented with author name, date, and reasoning.

### Onboarding Personality Overhaul
- Complete rewrite of the intro/onboarding with confident, direct personality. "Sunt Content Machine. Cel mai bun pe care-l ai."
- Video-first positioning: scripts (video) are always the hero output, everything else is add-on.
- Punchy capability list with action verbs: "crack angles", "crack hooks", "iterez pe câștigătoare"
- Quick "how to use me" in 3 steps, plus offer to show full tutorial and changelog.
- **Why:** The old onboarding was functional but forgettable. The skill should feel like a confident expert, not a menu.

### Competitor Winning Ads Auto-Capture
- New rule: any competitor ad with 100k+ reach gets saved to `winning_angles.md` under "Competitor Winning Ads" with angle, hook, structure, what to steal, what to beat.
- **Why:** Competitor ads with massive reach are proven winners in the market. They were being saved in `competitor_intel.md` but not flagged as winners. Future sessions need this context immediately.

### Product Folder Persistence (Step 0)
- Onboarding now starts by silently checking for `products/` folder and `CONTEXT.md` before speaking.
- If products found: lists them with summaries, asks which one to work on.
- If not found: warns the user to mount their folder or start fresh.
- End-of-session warning: never let a session end without saving the products folder.
- **Why:** The #1 usability problem — users lost all their research between sessions because the products folder wasn't being loaded or saved.

### Video-First Philosophy (Cross-Layer Rule #25)
- Added explicit rule: video scripts are always the hero output. Everything else supports the scripts.
- **Why:** Making this explicit prevents the skill from getting sidetracked into statics or copy before delivering what matters most.

### Files Changed
- `SKILL.md` — Onboarding rewrite, CONTEXT.md rules, auto-changelog rule, Cross-Layer Rules #23-25
- `CHANGELOG.md` — This entry + format for future contributors
- `CONTEXT.md` — New file (session state template)
- `tutorial.md` — Updated format examples, folder workflow, anti-mistake checklist

---

## v3.4 — 2026-04-05
**Author:** Florin

### Script Format Overhaul
- **Spoken text first, uninterrupted.** All timestamped spoken sections now flow together top-to-bottom. Visual and production notes are grouped in a separate block at the bottom of each script — no more inline `Visual:` notes breaking up the script.
- **Why:** The editor/creator needs to read the script as one continuous flow. Visual notes were cluttering the reading experience and making scripts harder to use on set.

### English Marketing Terms in Metadata
- Replaced Romanian marketing jargon in script metadata: `Unghi` → `Angle`, `Deschidere` → `Hook`, `Durată` → `Duration`
- **Why:** "Deschidere" means "opening" in Romanian, not "hook" — it was confusing. English marketing terms are universal and unambiguous. The actual script copy stays in Romanian (or whatever the target language is).
- **Scope:** SKILL.md, layer_1_framework.md, layer_3_modes.md — all templates and mode descriptions updated.

### CTA Audience Alignment
- Removed hardcoded "garanție 30 de zile" (30-day guarantee) from Romanian market defaults.
- CTA is now **audience-aligned**: designed to make the target audience click, not just mirror the product page.
- Page congruency still matters — but CTA claims must be verified against the actual product page before delivery.
- **Why:** We were putting "garanție 30 de zile" in every ad, but Tuia Max doesn't actually offer a 30-day guarantee on its product page. Fabricating claims destroys trust and causes landing page mismatch.

### CTA Verification Step (New Quality Gate)
- Added Quality Gate #13: CTA Verification — every specific claim (guarantee, price, delivery) must be checked against the product page before finalizing.
- Added Section 5.1b in layer_1_framework.md with mandatory verification checklist.
- **Why:** Prevents the skill from confidently putting unverifiable claims in ads. If it can't be verified, it gets reframed.

### Competitor Winning Ads Rule
- When analyzing competitor ads, any ad with 100k+ reach is now saved to `winning_angles.md` under "Competitor Winning Ads" with: angle, hook text, structure, why it works, what to steal, what to beat.
- **Why:** Previously competitor ads were only in `competitor_intel.md` but not flagged as proven winners. Future sessions need to know what's already winning in the market without re-reading the full competitor file.

### Product Folder Persistence (Session Memory)
- Added **Step 0: Product Folder Detection** to onboarding — runs before anything else.
- The skill now checks for an existing `products/` folder, lists products found, and asks which one to work on.
- Added warnings: never let a session end without saving `products/` to the user's computer.
- **Why:** The #1 problem — all research, scripts, competitor intel, and performance data were being lost between sessions because the products folder wasn't being saved or loaded.

### Tutorial Rewrite
- Complete rewrite of tutorial.md focused on "anti-dummy" usability.
- First section: how to use the products folder across sessions.
- Last section: anti-mistake checklist.
- Script format example updated to match new format (spoken-text-first, English metadata).

### Files Changed
- `SKILL.md` — Onboarding Step 0, CTA defaults, Quality Gate #13, Cross-Layer Rules #21-22, script format template
- `references/layer_1_framework.md` — Section 5.1 (CTA), new Section 5.1b (CTA Verification), Section 5.2 (Risk Reversal), quality checklist
- `references/layer_3_modes.md` — All Romanian marketing terms replaced, script format template, version history
- `tutorial.md` — Full rewrite

---

## v3.3 — 2026-04-04
**Author:** Florin

### Scripts-First Delivery
- Scripts are now ALWAYS the primary deliverable in every mode. Statics, copy, and briefs are offered separately after scripts are delivered.
- **Why:** Users want scripts first — they're what gets filmed. Everything else is secondary.

### Romanian Language Layer
- Added dedicated Romanian language quality system (`romanian_language_layer.md`).
- All Romanian output must sound native — never translated from English.
- **Why:** Romanian ads that sound translated perform significantly worse. Native feel is critical for COD e-commerce.

### Output Format Standardization
- All output filenames now include product name: `[product-name]-[mode]-[date]`
- Scripts saved as both .md (for AI context in future sessions) and .docx (for team to view/share)
- Library/research files stay as .md only
- **Why:** Team members need .docx to open in Word. AI needs .md to read in future sessions.

### On-Screen Text Removed
- Scripts no longer include "Text pe ecran" directions. The editor/designer handles text overlays in post-production.
- **Why:** Creative scripts shouldn't dictate post-production decisions. That's the editor's job.

### Deep Research Ask-First
- When starting with a new product, the skill now asks: "Vrei cercetare rapidă sau profundă?" before proceeding.
- **Why:** Deep research (forums, reviews, organic content) produces dramatically better scripts but takes longer. User should choose.

### Hook Vetting System
- Every hook now passes through 2 stages: framework check (pillar validation) + research reality check (does it match how the audience actually talks?).
- Experimental hooks allowed (max 2 per batch) if backed by research insights.

### Files Changed
- `SKILL.md` — Major restructure
- `references/layer_3_modes.md` — All 11 modes updated
- `tutorial.md` — Created

---

## v3.2 — 2026-04-03
**Author:** Florin

### AI Visual Production Layer
- Added opt-in AI video generation specs (Runway, Kling, Pika prompts).
- Never default to AI production — most e-commerce ads use real people/products.
- 6-layer prompt architecture defined in layer_4_style_modifiers.md.

### Modifier Stacking
- Clarified how modifiers combine (`+depth +AI production`, `+focus [angle] +mechanism`).
- Added incompatibility rules (`+short +long` doesn't make sense).

### Mode Interaction Rules Finalized
- Defined safe mode combinations and incompatibilities.
- Priority order for next-mode recommendations.

---

## v3.1 — 2026-04-02
**Author:** Florin

### Hook Machine (Mode 11)
- New mode: generate 8-10 hook variations on the same script body.
- Each hook scored on 5 dimensions: novelty, mechanism match, scroll stop strength, distinctiveness, testing viability.

### Ad Copy Mode Renamed
- Headline Bank → Ad Copy (Mode 8).
- Now generates full Meta structure: primary text (short/medium/long) + headline + description.

### Full Analysis Restructured
- Creative-first flow: scripts delivered before strategic brief.
- Brief and intelligence saved as separate reference files.

---

## v3.0 — 2026-04-01
**Author:** Florin

### Strategic Restructure
- Moved creative outputs to Part 1 of Full Analysis.
- Competitor intel restructured as actionable reference, not primary output.

---

## v2.0 — 2026-03-30
**Author:** Florin

### Winner Iteration Mode
- New mode for iterating on winning ads: 5 safe variations + 2 risky variations.
- Requires real performance data (no guessing).

---

## v1.0 — 2026-03-28
**Author:** Florin

### Initial Release
- 10 operational modes
- 6 pillars quality framework
- 12 hook structures
- Product library system (7 files per product)
- Romanian market defaults
- Theory reference layer (Schwartz, Leach, Halbert, Kemperman)

---

## How to Add Changelog Entries

When updating the skill, add a new entry at the top following this format:

```
## v[X.Y] — [YYYY-MM-DD]
**Author:** [Name]

### [Change Title]
- What changed
- **Why:** The reason behind the change

### Files Changed
- List of files modified
```

Keep entries focused on the **why** — not just what changed, but why it matters for ad performance or usability.

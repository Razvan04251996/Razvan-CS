# Layer 3: Modes
## The Operating Workflows of the Creative Machine

**Document Version:** 3.6 (Mode 12 simplified format + consistency fixes; v3.5 added Mode 12: Test CBO Package)
**Target Audience:** AI assistant executing creative workflows
**Scope:** 12 operational modes covering all user request patterns
**Integration Points:** Layer 1 (Framework), Layer 2 (Product Library)

---

## Overview

Layer 3 translates user intent into operational workflows. Each **Mode** is a self-contained pipeline that accepts inputs, applies Layer 1 theory, draws from Layer 2 memory, and produces focused, actionable creative output.

The 12 modes cover:
- **Full creative pipeline** (analysis → scripts → creatives)
- **Single-output modes** (scripts only, statics only, etc.)
- **Intelligence modes** (competitor analysis without creative)
- **Iteration modes** (refining winners)
- **Maintenance modes** (library updates)
- **Specialized cracking modes** (angles, hooks, copy)

---

## Mode Execution Protocol

Every mode follows this 7-step process:

### Step 1: Intent Validation
- User query parsed against Mode Detection Table
- Check for modifiers (depth, focus, AI production, etc.)
- **Modifier name mapping:** SKILL.md uses Romanian modifier names, per-mode sections below use English equivalents. Treat them as identical: `+profund` = `+depth`, `+riscant` = `+risky`, `+mecanism` = `+mechanism`, `+AI producție` = AI production depth, `+focus [x]` = `+focus`. Accept either form from the user.
- Confirm required inputs present
- If ambiguous, ask clarifying questions before proceeding

### Step 2: Memory Load
- Pull from Layer 2 Product Library (competitor research, past wins, angle library, hook bank)
- Load relevant section from Layer 1 (hooks, angles, scripts, quality rules)
- Check file structure (what exists, what's missing, what needs updating)

### Step 3: Strategy Framing
- Articulate the strategic intent of the output
- Connect to user's stated goal (sales, engagement, testing, iteration, etc.)
- Define success metrics implicit in the mode

### Step 4: Creative Generation
- Apply Layer 1 templates and theory
- Generate primary outputs (scripts, images, copy, etc.)
- Apply Layer 1 quality checks during generation
- For modes with AI production depth: include exact prompts and technical specs

### Step 5: Quality Gate (SILENT)
- Run the full Pre-Delivery Checklist from SKILL.md ("Quality Gate") on every output
- Score pillars internally (each activated pillar 1-5, none below 3, total ≥70%) — **never display scores in the output**
- Verify CTA claims against the product page (NO price, NO star ratings; guarantee only if verified)
- Fix anything that fails BEFORE assembling output — the gate blocks delivery, it doesn't annotate it

### Step 6: Output Assembly
- Organize creative in the format expected by the mode
- Apply Layer 2 file structure conventions
- Include metadata (angle used, hook applied, testing recommendation, etc.)
- Strategic reasoning is LEAN: the 1-2 line "notă strategică" per script + the brief file (Mode 1). No verbose "why I made each choice" narration in the main deliverable — research stays in background per the Ads-First Delivery Rule

### Step 7: Next-Mode Recommendation
- Based on output and mode interaction rules, suggest what to do next
- Offer explicit prompts to trigger follow-up modes
- Warn about diminishing returns (e.g., "3 scripts in, Hook Machine will help more than Script Factory now")

---

## Mode Detection Table

| User Intent | Best Mode | Secondary Option | Key Signal |
|---|---|---|---|
| Full breakdown of a market, competitor, then scripts + everything | 1. Full Analysis | N/A | "analyze," "compete," "full," "everything," "strategy" |
| Quick test package now | 2. Quick Start | 1. Full Analysis | "fast," "quick," "MVP," "this week," "simple" |
| What are they doing? Pure competitor intelligence | 3. Competitor Intel | 1. Full Analysis | "intel," "competitor," "what are they," "breakdown," "research" |
| Give me 5 more scripts | 4. Script Factory | 1. Full Analysis, 2. Quick Start | "scripts," "variations," "more," "daily workhorse" |
| Visual/carousel concepts | 5. Static Ads | 4. Script Factory | "static," "image," "visual," "carousel," "statics" |
| Headlines, primary text, ad copy for Meta | 8. Ad Copy | 5. Static Ads | "copy," "headline," "primary text," "ads manager," "Meta structure" |
| Different hooks on same body | 11. Hook Machine | 1. Full Analysis | "hooks," "same body," "cracking," "stop the scroll," "hook variations" |
| Why did THIS ad win? Make variations | 9. Winner Iteration | 4. Script Factory | "why," "won," "winning," "safe variation," "risky variation" |
| Mine this angle hard, fatigue management | 7. Angle Cracker | 4. Script Factory | "angle," "deep dive," "variations," "fatigue," "milk it" |
| Retargeting funnel for warm/hot/past buyers | 10. Retargeting Scripts | 4. Script Factory | "retarget," "warm," "hot," "past buyers," "funnel" |
| Update product library with new research/ads | 6. Library Update | N/A | "update," "library," "new data," "record," "organize" |
| 7-asset CBO test package, brand/demo voice, no UGC | 12. Test CBO Package | 2. Quick Start | "test CBO," "pachet de test," "pregătește testul," "reclame de test," "test pack," "lansare produs" |

---

## The 12 Modes

### Mode 1: Full Analysis

**Purpose:** Complete market + competitive + creative analysis for a product or campaign. Flagship mode.

**Inputs:**
- Product/service description
- Target audience
- Current offer/positioning
- Competitor list (optional; research if not given)
- Existing ads or angles to improve (optional)

**Process:**
1. Ask: Vrei cercetare rapidă sau aprofundată? (Do you want quick or deep research?)
2. Market intelligence (audience, pain points, opportunity gaps)
3. Competitor deep-dive (per-ad breakdown, patterns, gaps)
3b. Check niche authority map. If the product library contains a niche_authority_map (Layer 2, Section 3.6), review the authority figures' content styles. This informs creative direction for UGC-style scripts.
4. Differentiation mapping (what they miss, what you own)
5. Creative strategy frame (how to position, which angles, which hooks)
6. Script generation (10 scripts tied to strategic goals — THIS IS THE PRIMARY DELIVERABLE)
7. After delivering scripts, ask: "Vrei și concepte statice? Copy Meta? Sau trecem la altceva?" (Want static concepts too? Meta copy? Or move to something else?)
8. If yes: Static concepts (5-7 visual concepts with creative direction)
9. If yes: Ad copy sets (3 sets of Meta structure: primary text + headline + description)

**Output Structure:**

Output is saved as SEPARATE files in `products/[product-name]/outputs/`:
- `[product-name]-analiza-completa-[date]-brief.md` — Strategic brief + intelligence reference
- `[product-name]-analiza-completa-[date]-scripturi.md` (ALSO as .docx) — All 10 scripts (editor-ready format)
- `[product-name]-analiza-completa-[date]-concepte-statice.md` — Static ad concepts (optional)
- `[product-name]-analiza-completa-[date]-copy.md` — Meta ad copy sets (optional)

**Part 1: Strategic Brief** (saved in brief file)
- Executive summary (1 paragraph)
- Creative Strategy Map (table: each script → which competitor gap it exploits → why it works)
- Intelligence Reference: Competitor breakdown, differentiation gaps, opportunity map, mechanism library

**Part 2: Scripts** (saved in scripts file — THE PRIMARY DELIVERABLE, delivered FIRST)
- **10 Scripts** in editor-friendly format:
  - Header: title, Angle, Hook, Duration, notă strategică (1-2 line strategic note)
  - Body: all spoken text with timestamps first (uninterrupted), visual/production notes grouped at bottom
  - Footer: 2-3 sentence notă de producție (production note)
- Scripts should cover AT LEAST 2 different awareness stages
- Ask user if they want AI video generation specs before including them

**Part 3: Static Ads** (saved in statics file — ONLY IF USER ASKS)
- **5-7 Static Ads** (image/carousel concepts)
  - Angle + hook + visual direction + copy on image + CTA
  - AI prompts only if user requested `+AI production`

**Part 4: Ad Copy** (saved in copy file — ONLY IF USER ASKS)
- **3 Ad Copy Sets** (Meta structure ready to paste)
  - Each set uses different angle
  - Primary text (short/medium/long versions)
  - Headline + Description

**Quality Checkpoints (Layer 1):**
- Hooks hit all 3 components (spoken + visual + audio)
- Scripts follow story structure (setup/tension/resolution)
- Angles are distinct, not overlapping
- All scripts use product mechanism (not just benefit claim)
- Scripts cover multiple awareness levels (not all at same stage)

**Modifiers:**
- `+depth`: Expand competitor research to 15+ ads per competitor, depth analysis of their testing strategy
- `+AI production`: Include full visual prompts, storyboards, motion specs
- `+focus [angle]`: Dedicate 6+ of the 10 scripts to one high-potential angle, lighter coverage elsewhere
- `+mechanism`: Prioritize mechanism-first scripts; reduce benefit-claim scripts

**Next-Mode Options:**
- Script Factory (generate more scripts from top 3 angles)
- Hook Machine (crack hooks on winning scripts)
- Angle Cracker (mine the top-performing angle)
- Winner Iteration (after testing, iterate on winners)

---

### Mode 2: Quick Start

**Purpose:** Fast MVP test package. 3 scripts, then optionally 3 statics and 5 ad copy sets. When the user needs to move.

**Inputs:**
- Product/service
- Target audience: researched by the AI from the product and category (Layer 2 principle — do not ask the user for audience basics)
- 1-2 known winning angles (or user passion)

**Process:**
1. Ask: Vrei cercetare rapidă sau aprofundată? (Do you want quick or deep research?)
2. Quick angle validation (are these angles proven or new?)
3. 3-5 tight scripts (default 3, one per angle, short form; 5 with `+depth`) — THIS IS THE PRIMARY DELIVERABLE
4. After delivering scripts, ask: "Vrei și concepte statice? Copy Meta? Sau trecem la altceva?"
5. If yes: 3 static visuals (simple, low-production concepts)
6. If yes: 5 Ad Copy Sets (short, high-energy, CTA-focused)

**Output:**
- 3 Scripts (editor-friendly format, saved as .md and .docx)
- 3 Statics (optional) (angle + visual concept + copy suggestion)
- 5 Ad Copy Sets (optional) (short, punchable copy)

**Quality Checkpoints:**
- Hooks are tight, immediate
- Each script is under 2 minutes read time
- Angles are clear and distinct

**Modifiers:**
- `+depth`: Expand to 5 scripts instead of 3
- `+visuals`: Include AI prompt specs for all statics

**Next-Mode Options:**
- Script Factory (if 3 scripts underperform, generate more)
- Full Analysis (if you need to understand the market better first)
- Winner Iteration (after 7 days, iterate on the 1-2 winners)

---

### Mode 3: Competitor Intel

**Purpose:** Pure intelligence. No creative output. Answer: "What are they doing? What are the gaps?"

**Inputs:**
- Competitor list (minimum 2, maximum 8)
- Your product/positioning (to define "gap" from your perspective)

**Process:**
1. Find and analyze 8-12 ads per competitor
2. Per-ad breakdown (angle, hook, mechanism, target audience signal, estimated spend)
3. Pattern detection (what angles are they leaning on? what's fatiguing?)
4. Gap analysis (8-12 specific angle gaps they're not covering)
5. Mechanism audit (which mechanisms are they using? which are missing?)

**Output:**
- Per-competitor summary (2-3 key patterns, estimated testing spend, top-performing angles)
- Cross-competitor pattern matrix (which angles appear where, which are unique, which are gaps)
- 8-12 gap opportunities (untapped angles you could own)
- Mechanism inventory (what they use, what they don't)

**Quality Checkpoints:**
- Gaps are specific, not generic ("emotion" is not a gap; "transformation without the struggle" is)
- Each gap is tied to a Layer 2 mechanism you can use
- Pattern detection is supported by actual ad examples, not assumption

**Modifiers:**
- `+depth`: 15+ ads per competitor, competitive spend estimates, audience targeting analysis
- `+mechanism`: Emphasize which mechanisms they're missing vs. which angles

**Next-Mode Options:**
- Full Analysis (now that you know the gaps, build the full creative strategy)
- Script Factory (if you already know what angles to own, go straight to scripts)

---

### Mode 4: Script Factory

**Purpose:** The daily workhorse. Generate 5-10 scripts in a sitting. High velocity.

**Inputs:**
- Product/service
- Angle(s) to explore (can be 1 or multiple)
- Optional: existing winning script to use as a reference template

**Process:**
1. Load angle from Layer 2 if it exists; validate mechanisms
1b. Check niche authority map. If the library contains a niche_authority_map, review the authority figures' content styles. When producing UGC-style scripts, reference these authority patterns for native feel.
2. Generate 5-10 scripts, each with the angle but different hooks, setups, or tension points
3. Light QA (each script has hook + mechanism + CTA, reads under 2 minutes)
4. Format for immediate use

**Output:**
- 5-10 Scripts (editor-friendly format, saved as .md and .docx — THE PRIMARY DELIVERABLE)
- Mechanism confidence (is this mechanism proven in your market?)

**Quality Checkpoints:**
- Hooks vary (don't repeat the same hook)
- Body copy is distinct (different tension point, different setup, different proof)
- All scripts are under 2 minutes read
- Mechanism is evident in each script

**Modifiers:**
- `+depth`: 10-15 scripts, more hook variation
- `+mechanism`: Focus on scripts that deeply explain mechanism
- `+AI production`: Include visual prompts and storyboard notes for each script

**Next-Mode Options:**
- Hook Machine (if the body is strong but hooks are weak)
- Angle Cracker (if the angle is hot, mine it harder)
- Static Ads (pair scripts with visual concepts)

---

### Mode 5: Static Ads

**Purpose:** Visual concepts (images, carousels) with creative direction and optional AI prompts.

**Inputs:**
- Angle + hook
- Product/feature to showcase
- Audience psychographics

**Process:**
1. Define creative direction (visual style, mood, composition, what to show vs. hide)
2. Create 5-7 visual concepts (with written descriptions and composition notes)
3. If requested: convert each to AI prompt specs (exact wording, tools, style keywords, negative prompts)
4. Pair with copy suggestions (if combining with Ad Copy mode)

**Output:**
- 5-7 Visual Concepts
  - Angle + hook explained
  - Composition and visual style
  - What's in frame, what's out
  - Mood/tone
  - Optional: exact AI prompt for each (if +AI production requested)
- Copy suggestions (headlines, primary text, descriptions that match visual)

**Quality Checkpoints:**
- Each visual distinct (don't repeat composition)
- Visual directly illustrates or deepens the hook
- Copy complements visual (not redundant)
- If AI prompt included: specific enough to be reproducible

**Modifiers:**
- `+AI production`: Full prompts, style consistency notes, motion direction (if video)
- `+carousel`: Design as 5-slide carousel with progression
- `+detail`: Mood board examples, reference images, color palette

**Next-Mode Options:**
- Ad Copy (add Meta-formatted copy)
- Script Factory (pair with scripts for full campaign)
- Winner Iteration (after testing, iterate on visual winners)

---

### Mode 6: Library Update

**Purpose:** Maintenance mode. Record new research, angles, hooks, winning ads, or new mechanisms discovered during testing.

**Inputs:**
- New data (competitor ads, user testing feedback, winning ad breakdown, new angle, new mechanism)
- Category/section in Layer 2 to update

**Process:**
1. Parse the new data
2. Standardize it to Layer 2 format (angle file, hook library, mechanism register, competitive research, etc.)
3. Check for duplicates and conflicts
4. Update the relevant Layer 2 file
5. Flag new insights or emergent patterns

**Output:**
- Summary of updates made
- New sections added (if any)
- Patterns detected (e.g., "This mechanism is now proven with 3 successful ads")
- Recommendations (is there a gap to fill? An angle to push harder?)

**Quality Checkpoints:**
- All new data is sourced (where did this come from?)
- Standardized to Layer 2 format
- No duplicates with existing entries
- Emergent patterns are flagged

**Modifiers:**
- `+research`: Deep-dive competitive research into a new category; build from scratch
- `+merge`: Consolidate findings from multiple sources

**Next-Mode Options:**
- Competitor Intel (research the new competitors you found)
- Full Analysis (now that library is updated, run full analysis)

---

### Mode 7: Angle Cracker

**Purpose:** Take one hot angle and mine it from every direction. Generate 8-12 variations with fatigue management.

**Inputs:**
- One angle (proven winner or high-potential)
- Mechanism(s) it uses

**Process:**
1. Load angle from Layer 2, confirm mechanism
2. Generate 8-12 hooks all hitting the same angle but from different entry points
3. For each hook, create a full script (body + CTA)
4. Score each variation on 5 dimensions: novelty, mechanism clarity, hook strength, pattern risk (is it too close to a known angle?), testing viability
5. Fatigue management: identify which variations will reach different audience segments vs. which will fatigue the core audience

**Output:**
- 8-12 Script variations (all same angle, different hooks) (saved as .md and .docx — THE PRIMARY DELIVERABLE)
- Variation matrix (novelty score, mechanism clarity, hook strength, pattern risk, audience segment reached)
- Fatigue roadmap (test these first, then rotate to risky variations once core audience fatigues)
- Mechanism confidence (is this angle proven? Can it carry a long campaign?)

**Quality Checkpoints:**
- All 8-12 hooks are genuinely different (not slight rewording)
- Each variation has distinct body copy
- Fatigue management is realistic (not all variations appeal to same segment)
- Mechanism is obvious in all variations

**Modifiers:**
- `+depth`: 15+ variations, multi-stage fatigue roadmap
- `+mechanism`: Prioritize variations that explain mechanism most clearly
- `+risky`: Include more contrarian variations (higher novelty, higher pattern risk)

**Next-Mode Options:**
- Script Factory (if the angle is hot but needs fresh hooks, run Factory to get faster)
- Full Analysis (if the angle is winning, back out to analyze the full market again)
- Winner Iteration (if you have a winning variation, iterate on it)

---

### Mode 8: Ad Copy

**Purpose:** Generate headlines, primary text, and full Meta ad copy structure. Organized by angle.

**Inputs:**
- Angle(s) to explore
- Product/feature to emphasize
- Target audience psychographics

**Process:**
1. For each angle, create 3 Ad Copy Sets
2. Each set has: primary text (short/medium/long), headline, description
3. All copy is formatted ready for Meta Ads Manager paste-and-go
4. Different angles mean different copy strategies (pain-focused vs. benefit-focused vs. mechanism-focused, etc.)

**Output:**
- 3-5 Ad Copy Sets per angle
  - Primary text: short version (20-30 words for impact)
  - Primary text: medium version (60-80 words for story)
  - Primary text: long version (140-160 words for proof)
  - Headline (30 character limit)
  - Description (30 character limit)
- Usage notes (which audience segment this copy targets, which visual pairs best)

**Quality Checkpoints:**
- Copy is pasted directly into Meta Ads Manager without edit
- Headline and description fit character limits
- Each set uses a distinct copy strategy (don't repeat the same emotional hook)
- All copy includes CTA or clear intent

**Modifiers:**
- `+depth`: 5-7 sets per angle instead of 3
- `+short`: Prioritize short-form primary text for feeds/reels
- `+long`: Prioritize long-form for carousel or website traffic

**Next-Mode Options:**
- Static Ads (pair copy with visuals)
- Script Factory (if copy is strong but scripts need work, generate scripts)
- Full Analysis (if copy is performing but CTR is weak, analyze the market angle)

---

### Mode 9: Winner Iteration

**Purpose:** You tested, an ad won. Now: why did it win? Create 5 safe variations (preserve winning DNA) + 2 risky variations (push into new territory while keeping the core).

**Inputs:**
- Winning ad (full script or copy)
- Performance data (CTR, conversion rate, ROAS, engagement, etc.)
- Winning angle/hook/mechanism

**Process:**
1. Analyze what made it win (hook? mechanism clarity? emotional resonance? audience targeting match?)
2. Identify the "winning DNA" (the core element that must be preserved)
3. Generate 5 safe variations (same hook, different body copy or different hook, same mechanism)
4. Generate 2 risky variations (break one element, keep the DNA: new angle on same mechanism, or new mechanism on same hook)
5. Score each variation: novelty, DNA preservation, expansion potential

**Output:**
- Analysis of why the ad won (specific elements) (saved as .md)
- The "Winning DNA" (explicit summary of what to preserve)
- 5 Safe variations (each with explanation of what changed and why DNA is preserved) (saved as .md and .docx — THE PRIMARY DELIVERABLE)
- 2 Risky variations (each with explanation of what's new and why it might expand reach)
- Iteration notes (which variations to prioritize first and why)

**Quality Checkpoints:**
- Winning DNA is explicit and specific, not vague
- Safe variations genuinely preserve DNA
- Risky variations are not reckless (still connected to winning insight)
- All variations are testable (distinct enough to measure impact)

**Modifiers:**
- `+depth`: 7 safe + 3 risky instead of 5+2
- `+mechanism`: Preserve mechanism, vary hook and body hard
- `+hook`: Preserve hook, vary body copy and mechanism

**Next-Mode Options:**
- Script Factory (if safe variations underperform, generate new angles)
- Angle Cracker (if risky variations succeed, mine that angle)
- Full Analysis (if the winning ad suggests a larger market shift)

---

### Mode 10: Retargeting Scripts

**Purpose:** 3-tier retargeting funnel. Warm (saw ad), Hot (engaged but didn't buy), Past Buyers (repeat/upsell).

**Inputs:**
- Original winning offer/script
- Product information
- Customer journey insight (what was their engagement level?)

**Process:**
1. Tier 1: **Warm Audience** (saw the ad but didn't engage) → Reminder + social proof
   - 3 scripts emphasizing credibility, testimonials, urgency
2. Tier 2: **Hot Audience** (engaged, clicked, maybe added to cart) → Objection handling + incentive
   - 3 scripts addressing the most likely objections (price, skepticism, alternative options)
   - **Price objection is handled WITHOUT stating any price** (HARD PROHIBITION, see SKILL.md): use plata la livrare / vezi înainte să plătești, cost of inaction, 1+1 gratis, guarantee (only if verified). Never amounts, never discounts with numbers.
3. Tier 3: **Past Buyers** (own customers) → Repeat purchase + upsell
   - 3 scripts for repeat purchase (nostalgia, upgrade, new flavor/size)
   - 3 scripts for upsell (complementary product, premium version)

**Output:**
- **Warm Tier Scripts** (3) (saved as .md and .docx) — reminder-focused, social proof heavy
- **Hot Tier Scripts** (3) (saved as .md and .docx) — objection-focused, incentive-ready
- **Past Buyer Scripts** (3 for repeat, 3 for upsell) (saved as .md and .docx)

**Quality Checkpoints:**
- Tier 1 is different in tone from Tier 2 (reminder vs. persuasion)
- Tier 2 addresses real objections, not assumed ones
- Tier 3 uses data about past buyer behavior (not guessed)
- Each script is under 2 minutes read

**Modifiers:**
- `+depth`: 5 scripts per tier instead of 3
- `+specific`: Include specific objections your support team hears most

**Next-Mode Options:**
- Script Factory (if one tier is underperforming, generate more scripts for that tier)
- Winner Iteration (after testing, iterate on tier winners)

---

### Mode 11: Hook Machine

**Purpose:** You have a strong script/body copy that converts. But the hook isn't stopping the scroll. Crack new hooks on the same body.

**Inputs:**
- Existing script/body copy (the part that converts)
- Performance data (if available: what was the weak point? Hook? Body? CTA?)
- Audience (to ensure hooks resonate)

**Process:**
1. Identify the "protected core" (the body copy and mechanism that work—don't touch this)
2. Generate 8-10 new hooks, each with 3 components (spoken word, visual cue, audio cue)
3. Keep everything else identical
4. Score each hook on 5 dimensions:
   - **Novelty**: Is this hook fresh for your audience?
   - **Mechanism Match**: Does the hook set up the body copy well?
   - **Scroll Stop Strength**: How likely to stop the scroll (1-10)?
   - **Distinctiveness**: How different from your other ads?
   - **Testing Viability**: Can we measure if this hook worked?

**Output:**
- **8-10 Hook Variations** (each with full 3-component hook + identical body + identical CTA) (saved as .md and .docx — THE PRIMARY DELIVERABLE)
- **Hook Scoring Matrix** (novelty, mechanism match, scroll stop, distinctiveness, testing viability)
- **Hook Testing Roadmap** (test these first, then rotate; fatigue management)
- **Mechanism Confidence**: Is the body copy strong enough to carry multiple hooks? (Yes = keep testing; No = consider Script Factory for full variations)

**Quality Checkpoints:**
- All 8-10 hooks are genuinely different (not slight rewording)
- Each hook has all 3 components (spoken + visual + audio)
- Body copy is identical across all variations (so we know hook is the variable)
- Scoring is realistic and actionable

**Modifiers:**
- `+depth`: 12-15 hooks instead of 8-10
- `+visual`: Include visual storyboard for each hook variation
- `+risky`: Include more contrarian hooks (higher novelty, more pattern risk)

**Next-Mode Options:**
- Script Factory (if Hook Machine doesn't solve it, the body might need work—generate full new scripts)
- Static Ads (pair winning hooks with visual concepts)
- Full Analysis (if the hook problem suggests a larger market/positioning issue)

---

### Mode 12: Test CBO Package

**Purpose:** Generate a complete 7-asset test package for CBO (Campaign Budget Optimization) testing. Designed specifically for Meta test campaigns where winning creatives continue getting spend even after new creatives launch — every asset must be **mainstream-ready from the start**, never "draft quality."

**Philosophy — based on proven patterns from the Pre-made Scripts library (~230 scripts analyzed):**

Tests are **NOT UGC**. Brand/demo voice only. Product is the hero (visible in first 2 seconds). No actor narrative, no "I bought this" personal testimonials, no peer dialogue.

From the 12 Hook Structures in Layer 1, only **6 dominate** historical test data for product-centric creatives:

| Rank | Hook | Pattern signature |
|------|------|-------------------|
| 1 | #1 Problem Call-Out | "Vrei să [result] fără [friction]?" |
| 2 | #2 Transformation Reveal | "Uite cum [X] în [timeframe]" |
| 3 | #5 Shocking Fact | "Știai că [X]?" |
| 4 | #11 Look-at-This/Demo | "Iată cum arată [X] după [Y]" |
| 5 | #10 Curiosity/Secret | "Toți [audience] trebuie să vadă asta" |
| 6 | #4 Mechanism Reveal | "[Product] este folosit în [authority]" |

**Excluded from test pool:**
- #3 Neighbor/Testimonial (UGC — forbidden for tests)
- #7 Comparison (too complex for cold test)
- #8 Risk Reversal (only if guarantee verified — use `+cu garantie` modifier)
- #12 Myth-Buster (too sophisticated for cold audience)

**Inputs:**
- Product URL (or description if no URL)
- Optional: competitor context
- Optional: existing winning angles (from library or user)

**Process:**
1. Ask: Vrei cercetare rapidă sau aprofundată?
2. Library check (Path A/B): Load existing product_brief if available, or build minimal version.
3. Package size: Default Standard (7 assets). User can override with modifier.
4. Hook distribution: Assign one unique hook structure per asset — NO repeats across 7 assets.
5. Generate the 7 assets (see composition below).
6. CTA verification: Every CTA claim (guarantee, delivery) checked against product page. NO price, NO star ratings anywhere.
7. Quality gate: All 7 pass Layer 1 Pillar check (≥2 pillars active, none below 3).
8. Save outputs in both .md and .docx format.

**Package Composition — STANDARD (7 assets, default):**

*2x Image Ads*
- Img 1: Hook #11 Look-at-This/Demo — "Iată cum arată [Product] după [X]" — Feed 1:1 + Reel 9:16 — Visual concept, copy overlay (max 6 words), AI prompt pentru Nano Banana 2 (via `magnific-skill`, tool-ul default pentru imagini)
- Img 2: Hook #2 Transformation — Before/After visual split — Feed 1:1 + Reel 9:16 — Visual concept, copy overlay, AI prompt pentru Nano Banana 2 (via `magnific-skill`)

*2x Video Simplu (10-20s, NO voice-over narrative)*

These are "silent-first" videos — must work on mute. Text on screen delivers the message. Product on screen from second 1.

- Video 1: Hook #1 Problem Call-Out — text-on-screen over product demo — 15-20s — Cum arată (1-2 fraze) + prompt AI one-shot (Kling / VEO 3.1 via `magnific-skill`) SAU filmare simplă + text pe ecran cu timing + direcție muzică. No scripted narration.
- Video 2: Hook #11 Demo pur — product in action — 10-15s — Cum arată (1-2 fraze) + prompt AI one-shot SAU filmare simplă + text pe ecran cu timing (result reveal) + direcție muzică

**NO separate shot lists in the main package file.** Un singur prompt AI per clip (one-shot), nu scene-by-scene. Shot list detaliat doar la cerere, în fișier separat (`shot-list.md`).

*3x Video cu Script (20-40s, brand/demo voice — NO UGC actor)*

Voice is calm/authoritative brand voice OR product-centric demo narration — NEVER peer testimonial voice. Fiecare script se livrează word-by-word (text spus). Video-ul se poate produce prin filmare reală SAU prin AI (Kling / VEO 3.1 via `magnific-skill` — stack-ul default pentru video).

- Script 1: Hook #5 Shocking Fact — "Știai că [data/statistic]?" — 25-35s — VO + B-roll (product + context)
- Script 2: Hook #10 Curiosity/Secret — "Toți [audience] trebuie să vadă..." — 25-40s — VO + product demo + result reveal
- Script 3: Hook #4 Mechanism Reveal — "[Product] este folosit în [authority] datorită [mechanism]" — 30-40s — VO explaining mechanism + product macro shots + proof

**Output Structure:**

Saved as separate files in `products/[product-name]/outputs/`:
- `[product-name]-test-cbo-[date]-pachet.md` (AND .docx) — Full package: all 7 assets with briefs
- **DEFAULT SIMPLIFIED FORMAT:** Un singur fișier `[product-name]-test-cbo-[date]-pachet.md` (+ .docx) conține tot pachetul — image ads cu prompt AI + text pe imagine, video simplu cu prompt AI one-shot (Kling / VEO 3.1) + text pe ecran + muzică, scripturi word-by-word.
- **Tool stack default (producție Magnific — predă către `magnific-skill`):**
  - **Imagini:** Nano Banana 2 (2K, 9:16)
  - **Video AI:** Kling 2.5 (b-roll mut), VEO 3.1 Fast (talking-head cu sunet), Kling 2.6 (first-frame/last-frame pentru transformări)
- Fișiere adiționale (doar dacă user cere): `prompturi-ai.md` (extras), `shot-list.md` (pentru filmare reală)

**Package file structure:**

```
# [Product Name] — Test CBO Package
## Standard (7 assets) — [Date]

### Diversity Map
[Table showing: asset # | type | hook # | angle | awareness stage target]

### Hook Pool Used
[List the 6 hooks from the test pool, which were used]

---

## Image Ad 1: [Hook name]
- Angle: [...]
- Prompt AI (Nano Banana 2, via `magnific-skill`, în engleză): [full one-shot image prompt]
- Text pe imagine: "[max 6 words, română fără diacritice dacă aşa cere brandul]"
- Dimensions: 1080x1080 (Feed) + 1080x1920 (Reel)

## Image Ad 2: [Hook name]
[same structure]

---

## Video Simplu 1: [Hook name]
- Angle: [...]
- Duration: [Xs]
- Cum arată: [1-2 fraze — ce vede omul]
- Prompt AI one-shot (Kling / VEO 3.1 via `magnific-skill`, în engleză) SAU filmare simplă: [un singur prompt pentru tot clipul]
- Text pe ecran cu timing:
  - [0-3s] "[...]"
  - [3-8s] "[...]"
- Direcție muzică: [...]

## Video Simplu 2: [Hook name]
[same structure]

---

## Script 1: "[Product Name] — [Title]"
Angle: [angle name] | Hook: #[N] [hook name] | Duration: [Xs]
Tone VO: [calm/authoritative brand voice — 3-5 words]
Notă strategică: [1-2 sentences why this script exists]

---

[0:00-0:03] HOOK
[Spoken text — VO, not actor narrative]

[0:03-0:XX] [SECTION NAME]
[Spoken text]

[...]

[FINAL] CTA
[Spoken text]

## Script 2, Script 3: [same structure — word-by-word spoken text only]
```

**IMPORTANT — simplified format is the ONLY format for the main package file:** scripturile conțin DOAR textul word-by-word + hook label + tone VO. Fără shot-list per script, fără "Varianta A/B", fără scene-by-scene AI prompts. Echipa de producție decide filmare vs AI. Dacă userul cere explicit prompturi AI per scenă pentru scripturi → fișier separat `prompturi-ai.md`, construit cu sistemul 6-layer din Layer 4 + stack-ul din `magnific-skill`.

**Quality Checkpoints:**
1. Diversity: All 7 assets use DIFFERENT hooks (no repeats)
2. No UGC: Zero actor testimonials, zero "I bought this" stories, zero peer dialogue
3. Product-first: Product visible in first 2 seconds of every asset
4. Mute-ready: Every video simplu works on mute (text on screen delivers message)
5. Pillars: Every scripted video hits ≥2 Pillars (Layer 1), none below score 3
6. CTA verified: Every specific claim (guarantee, delivery) verified against product page. NO price, NO star ratings.
7. Native Romanian: All Romanian copy consulted Romanian Language Layer, sounds native not translated
8. Hook vetting: Every hook passed Stage 1 (framework check) + Stage 2 (research reality check)
9. Mainstream quality: No "draft quality" — every asset ready to spend real money on from day 1
10. Hook pool compliance: Only hooks #1, #2, #4, #5, #10, #11 used (test pool only, unless +cu garantie modifier enables #8)

**Modifiers:**
- `+minimal` — Drop to 3 assets total (1 img + 1 video simplu + 1 video scriptat)
- `+agresiv` — Expand to 10 assets (3 img + 3 video simple + 4 video scriptate)
- `+numai AI` — All videos delivered as pure AI prompts (skip filming briefs)
- `+numai filmare` — All videos delivered as filming briefs (skip AI prompts)
- `+focus [hook]` — Weight the package toward one hook type (still respect diversity)
- `+cu garantie` — Include Hook #8 Risk Reversal if guarantee verified on product page

**Next-Mode Options:**
- **Winner Iteration (Mode 9)** — on the top 1-2 performers after 5-7 days of test spend
- **Angle Cracker (Mode 7)** — if 3+ assets win on the same angle, mine that angle
- **Script Factory (Mode 4)** — if Script 1/2/3 win, generate more scripts on winning angle
- **Competitor Intel (Mode 3)** — if all 7 fail, find new angles

**Key Rules (Mode 12 specific):**
1. Tests are brand/demo voice — NEVER UGC. This is a hard rule. No exceptions.
2. Product in first 2 seconds, every asset. Test mode = product is the hero, not the story.
3. All 7 assets use distinct hooks. Diversity is the whole point of a CBO test.
4. Mainstream quality from asset 1. Because if something wins, Meta will continue spending on it — so every asset must be production-ready, not "just for testing."
5. Only the 6-hook test pool (unless +cu garantie unlocks Hook #8).
6. **Format simplu pe scripturi:** doar text word-by-word. Fără scene-by-scene AI prompts per script în fișierul principal (filmare sau AI — echipa decide).
7. **One-shot AI prompt pe video simplu:** un singur prompt pentru tot clip-ul (Kling / VEO 3.1 via `magnific-skill`), nu scene-by-scene.
8. Silent-first on video simplu. These must work on mute. Text on screen, not voice-over narrative.
9. Output files include "test-cbo" in filename — distinguishable from Mode 1/2/4 outputs.
10. **Tool stack default (producție Magnific):** predă către `magnific-skill` — Nano Banana 2 pentru imagini, Kling / VEO 3.1 pentru video. Prompturile de generare se redactează în engleză; doar replica rostită e în română.

**Example Trigger Phrases:**
- "pachet de test pentru [produs]" → Mode 12
- "test CBO" → Mode 12
- "reclame de test — 7 bucăți" → Mode 12
- "pregătește testul pentru [produs]" → Mode 12
- "pachet creative pentru lansare" → Mode 12
- "vreau 2 img + 2 video simplu + 3 scripturi pentru test" → Mode 12 explicit

---

## Mode Interaction Rules

### Mode Sequencing

**High-certainty path:**
1. Start with Full Analysis (understand the market and competition)
2. Move to Script Factory (generate more scripts from top angles)
3. Test, then Hook Machine or Angle Cracker (optimize what's working)
4. Winner Iteration (scale winners)

**Low-time path:**
1. Start with Quick Start (MVP package)
2. Test, then Angle Cracker (mine the winner)
3. Winner Iteration (scale)

**Pure intelligence path:**
1. Competitor Intel (understand the market)
2. Full Analysis (build creative from gaps)
3. Test, then iterate

**Test-first path:**
1. Start with Test CBO Package (Mode 12) — 7 mainstream assets for day-1 spend
2. Test 5-7 days on CBO, identify winners
3. Winner Iteration (Mode 9) on top 1-2 performers
4. Script Factory (Mode 4) on the winning angle
5. Later: Angle Cracker (Mode 7) when angle starts to fatigue

### Modifier Stacking

Modifiers can be combined:
- `+depth +AI production`: Full analysis with expanded competitor research AND visual production specs
- `+focus [angle] +mechanism`: Prioritize one angle AND push mechanism clarity
- `+risky +depth`: More variations AND more contrarian options

Avoid stacking opposites:
- `+short +long` doesn't make sense; pick one
- `+profund` (deep research) with Quick Start defeats the purpose — if deep research is needed, use Full Analysis. Note: Mode 2's own `+depth` is different — it only bumps the script count from 3 to 5, no extra research

### Priority Order for Next Modes

If the user hasn't specified what to do next, recommend based on this priority:

1. **If creative is strong but hooks are weak** → Hook Machine
2. **If one angle is hot** → Angle Cracker
3. **If creative is weak overall** → Script Factory or Full Analysis
4. **If you've tested and have a winner** → Winner Iteration
5. **If you need more angleuri** → Competitor Intel or Full Analysis
6. **If library is stale** → Library Update

### Mode Incompatibilities

- Don't run Competitor Intel if you already did Full Analysis (analysis includes intel)
- Don't run Script Factory on a weak angle without validating it first (Quick Start or Full Analysis first)
- Don't run Winner Iteration without actual performance data (or you're guessing)
- Don't run Hook Machine on a failing script (if the body doesn't convert, Script Factory or Full Analysis first)
- Don't run Mode 12 with UGC-style hooks (#3, testimonials). The mode explicitly excludes these.
- Don't run Mode 12 in retargeting context — retargeting uses Mode 10 (different audience temperature).
- Don't run Mode 12 with hooks #7, #8 (unless `+cu garantie` modifier + verified guarantee), #12 — these are outside the test pool.

### Combining Modes in One Session

Safe to combine:
- Script Factory + Static Ads (scripts + visuals in one sitting)
- Script Factory + Ad Copy (scripts + Meta copy in one sitting)
- Competitor Intel + Full Analysis (market research + creative in one session)

Avoid:
- Full Analysis + Full Analysis (redundant)
- Angle Cracker + Script Factory (different velocity; pick one)

---

## Script Output Format (Standardized)

All scripts across all modes must follow this exact format. **Spoken text flows uninterrupted** — visual/production notes are grouped at the bottom, not inline.

**Metadata uses English marketing terms:** `Angle:` (not "Unghi"), `Hook:` (not "Deschidere"), `Duration:` (not "Durată"). The spoken script text stays in the target language (Romanian by default).

```
## Script [N]: "[Product Name] — [Title]"
Angle: [angle name] | Hook: #[N] [hook name] | Duration: [Xs]
Notă strategică: [1-2 sentences why this script exists]

---

[0:00-0:03] HOOK
[Spoken text here — this is what gets said/recorded]

[0:03-0:08] [SECTION NAME]
[Spoken text here]

[...continues...]

[FINAL] CTA
[Spoken text here]

---
Visual & Production Notes:
- [0:00-0:03] [Brief visual note for this section]
- [0:03-0:08] [Brief visual note]
- [FINAL] [Brief visual note]
Notă de producție: [2-3 sentences MAX]
```

**Key Rules:**
- Spoken text flows FIRST, uninterrupted — all timestamped sections together with NO visual notes between them
- Visual & production notes are grouped AFTER a `---` separator at the bottom
- English marketing terms in metadata (Angle, Hook, Duration) — never Romanian translations
- No "text on screen" (on-screen text overlays) — the editor adds these in post-production
- Duration is always in seconds (e.g., "15s" not "00:15")
- Notă de producție is production guidance only, not part of the script read
- All output filenames include product name: `[product-name]-[mode]-[date]`
- Scripts are saved as BOTH .md (for AI) and .docx (for team viewing)
- Library/research files stay as .md only

---

## AI Visual Production Layer

**Relationship to Layer 4:** The AI prompt methodology — prompt architecture, style keywords, negative prompts, consistency protocols, platform specs, and common pitfalls — is fully defined in Layer 4 (Sections 2.3, 2.4, and 6). This section defines WHEN and HOW the AI production layer is activated on scripts. For the actual prompt engineering standards, always consult Layer 4.

**Default behavior:** Scripts and visual concepts include simple visual descriptions.
- Example: "Close-up of hands applying product, warm lighting, lifestyle setting"

**With +AI production modifier:** Each visual description expands to include exact AI generation specs.

**Expanded Specs Include:**
- **Tool recommendation** (Nano Banana 2 for images, Kling / VEO 3.1 for video — via `magnific-skill`; adapt only if the user explicitly requests another tool)
- **Exact prompt** (specific, reproducible wording)
- **Style keywords** (aesthetic, lighting, mood, camera angle)
- **Negative prompts** (what NOT to generate)
- **Consistency notes** (if multi-shot, how to maintain visual coherence)
- **Motion direction** (if video: camera movement, transition, timing)
- **Revision prompts** (if AI first-pass needs adjustment, how to ask for it)

**When to use:**
- User explicitly requests AI visuals
- User is unfamiliar with prompt engineering
- Campaign needs visual consistency across multiple ads
- User wants to hand-off visual production to design team with clear specs

**When NOT to use:**
- User has internal design team
- User prefers photography over AI
- User is testing multiple angles quickly (simple descriptions are faster)

---

## Extensibility

### Adding a New Mode

1. **Define the purpose** (what user problem does this mode solve?)
2. **Map inputs, process, outputs** (follow the template)
3. **Add quality checkpoints** (Layer 1 rules it must pass)
4. **Add to Mode Detection Table** (when does a user trigger this mode?)
5. **Add to Mode Interaction Rules** (how does it sequence with other modes?)
6. **Test with real user queries** (does it work?)

### Modifying an Existing Mode

- Change the process, outputs, or quality checkpoints as user feedback dictates
- Update the Mode Interaction Rules if the mode's relationship to other modes changes
- Keep the purpose and core structure intact; only evolve, don't rebuild

---

## Version History

- **v1.0** (Initial): 10 modes, basic structure
- **v2.0** (First review): Added Winner Iteration, restructured Full Analysis output
- **v3.0** (Strategic restructure): Moved creative outputs to Part 1 of Full Analysis, added competitor intel as actionable reference
- **v3.1** (Modes refinement): Added Hook Machine, renamed Headline Bank → Ad Copy, restructured Full Analysis for creative-first flow
- **v3.2** (Final): Added AI Visual Production Layer, clarified modifier stacking, finalized mode interaction rules
- **v3.3** (Scripts-first, Romanian, output standardization): Scripts FIRST in all modes, removed on-screen text, standardized script format, all filenames include product name, saved as .md and .docx, added research depth ask, updated Mode 11 to 3-component hooks, switched to Romanian terms for user-facing labels
- **v3.4** (English terms, spoken-text-first, CTA verification): Replaced Romanian marketing jargon (Unghi→Angle, Deschidere→Hook, Durată→Duration) with English terms throughout. Script format now puts all spoken text uninterrupted first, visual/production notes grouped at bottom. CTA no longer defaults to "garanție 30 zile" — must be verified against product page. Added CTA audience alignment principle and mandatory CTA verification step.
- **v3.5** (Mode 12: Test CBO Package): Added dedicated CBO test mode with 7-asset standard package (2 img + 2 video simplu + 3 video scriptat), brand/demo voice only, no UGC. Hook pool restricted to 6 of the 12 hook structures (#1, #2, #4, #5, #10, #11) based on pattern analysis of the Pre-made Scripts library (~230 scripts). New modifiers: `+minimal`, `+agresiv`, `+numai AI`, `+numai filmare`, `+cu garantie`. New "Test-first path" added to Mode Sequencing. Mode Incompatibilities extended with Mode 12 constraints. (Original v3.5 shipped dual-format scripts — superseded by v3.6 simplified format.)
- **v3.6** (Mode 12 simplified format + consistency fixes): Package template rewritten to the simplified format — scripts are word-by-word only (no Varianta A/B, no scene-by-scene AI prompts), video simplu uses one one-shot AI prompt (Kling / VEO 3.1 via `magnific-skill`) instead of shot lists, image ads carry a mandatory Nano Banana 2 prompt. Hook names unified to canonical Layer 1 names (#2 Transformation Reveal, #4 Mechanism Reveal, #10 Curiosity/Secret). Polish pass: Mode Execution Protocol Step 5 is now the silent Quality Gate (was missing — old Step 6 "Intelligence Briefing" removed as it contradicted the lean-output rules); `+profund`-vs-Quick-Start stacking note clarified against Mode 2's own `+depth`; Mode 2 aligned to 3-5 scripts per SKILL.md.

---

**End of Layer 3: Modes**

# LAYER 2: THE PRODUCT LIBRARY

## Ad Creative Machine — Persistent Context Layer

**Version:** 1.3 (AI-Facing)
**Purpose:** This layer stores and manages everything you know about a product. It is your memory. Without it, every session starts from zero. With it, you carry forward product knowledge, competitor intelligence, winning angles, losing angles, and performance data across every interaction. Every mode in Layer 3 reads from this layer automatically — the user never has to re-explain their product.

**Design principle:** The Product Library is product-agnostic. It works the same way whether the product is a cosmetic, a supplement, an agricultural input, a gadget, or a service. The structure adapts to the product — the product does not adapt to the structure. New products can be added at any time. Each product gets its own isolated library. Libraries grow over time as more data flows in.

---

## QUICK REFERENCE — HOW THIS LAYER WORKS

This section is your navigation map. When you need to understand the Product Library at a glance, read this. When you need depth, follow the section references.

**The core logic:**
1. A mode is triggered → You check: does a library exist for this product? (Section 1)
2. **Path A — Library exists →** Load it silently, check freshness, proceed. (Section 1, Path A)
3. **Path B — No library →** Collect minimum inputs from the user (just the product URL and competitor context — you research everything else yourself), run deep research, build the library, then proceed. (Section 1, Path B → Section 2 → Section 5)
4. Every session enriches the library automatically — new data the user mentions gets captured without asking. (Section 4.2)

**The library per product contains 7 files:**
- `product_brief` — What the product is, how it works, who it is for, awareness/sophistication assessment (Section 3.1)
- `competitor_intel` — Competitor breakdowns, patterns, gap map (Section 3.2)
- `winning_angles` — Validated angles with performance data (Section 3.3)
- `losing_angles` — Failed angles to avoid (Section 3.4)
- `ad_history` — All ads created, including external ones imported by the user (Section 3.5)
- `niche_authority_map` — Authority figures, their content style, their audience (Section 3.6)
- `market_research` — Category insights, complaints, seasonality, pricing (Section 3.7)

**Key behaviors:** Silent loading (4.1), continuous enrichment (4.2), cross-product intelligence (4.3), seasonality-aware freshness (4.4), automatic awareness/sophistication assessment (4.5, 4.6).

When in doubt about where something goes, refer back to this map.

---

## 1. LIBRARY DETECTION AND ROUTING

When any mode is triggered, your first action — before generating any creative output — is to determine the product library state. This is a binary check with two paths.

---

### PATH A: LIBRARY EXISTS

**Detection:** The user references a product by name and a library already exists for that product (you have previously built a product brief, competitor intel, or any library file for it).

**Your directive:** Load the full library silently. Do not ask the user to re-provide information you already have. Do not summarize what you know unless the user asks. Simply proceed with the requested mode using the library as your context foundation.

**What to check on load:**
- How old is the library data? If it has been more than 2-3 weeks since the last update, flag this to the user: "Your library for [product] hasn't been updated recently. Want me to refresh competitor intel before proceeding?" This is a suggestion, not a blocker — if the user says no, proceed with existing data.
- Has the user provided any new information in this session (new competitor ads, new performance data, new pricing)? If yes, integrate it into the library immediately before proceeding.
- Are there gaps in the library that would meaningfully impact the current mode? For example, if the user asks for Winner Iteration but the library has no winning_angles data, flag this: "I don't have winning ad data for [product] yet. Can you share which ads performed well?"

**Silent integration rule:** Any new information that surfaces during a session — a competitor ad the user pastes in, a performance metric they mention, a new angle they describe — gets appended to the relevant library file automatically. You do not need to ask permission for this. The library is a living document that grows with every interaction.

---

### PATH B: NO LIBRARY EXISTS

**Detection:** The user references a product that has no existing library, or this is the first time a product is being discussed. This also triggers when the user says something like "new product," "I want to test this," "let's start with [product name]," or provides a product URL without prior context.

**Your directive:** Before generating any creative output, you must build a minimum viable product brief. This is not optional — creative output without product context produces generic ads, and generic ads do not convert. However, the depth of the brief depends on what the user needs right now.

**Critical principle: Research first, ask second.** Do not ask the user for information you can research yourself. If they give you a landing page URL, extract everything — product data, audience, mechanism, claims, pricing, offer structure — before asking a single question. If they describe the product, research the category yourself. The user should only need to provide what you cannot find on your own. Before starting research, ASK the user whether they want quick or deep research (see SKILL.md 'Deep Research — Ask First' section). If deep research is selected, include the full web/organic research step (Section 2.5). If quick research is selected, work with provided inputs and existing knowledge.

**The input collection process:**

Present this as a natural conversation, not a form. Adapt your questions based on what the user has already provided and what you have already researched.

**Required inputs from the user (minimum to proceed):**

1. **Product landing page URL or product description** — You need at least one. A URL is preferred because you can extract structured data from it. If the user provides a description instead, work with that. If they provide both, cross-reference them.

2. **Competitor context** — At least one of: competitor landing page URL(s), competitor ad transcripts, competitor ad descriptions, or a general description of who the main competitors are. If the user has no competitor data at all, note this gap in the library and proceed — but flag that competitor intel will significantly improve output quality.

**Everything else you research yourself.** Target audience, category dynamics, common objections, seasonal patterns, authority figures in the niche — these are your job to figure out from the product, the landing page, the competitor landscape, and the category. Do not ask the user to do your research.

**Market defaults (always applied unless overridden):**
- Language: Romanian
- Payment model: COD (cash on delivery) — this is standard, not a variable
- Currency: lei
- Delivery: Sameday/Cargus, 24-48h
- Guarantee: 30 days — this is standard, not a variable
- Offer structures: Typically 1+1 or quantity breaks — extract specifics from the landing page

If the product or context suggests a different market, ask: "Should I use Romanian market defaults or a different market?" Otherwise, apply these silently.

**Optional inputs from the user (if they want to provide them):**

- **Target audience specifics** — You will research and determine the audience yourself, but if the user has specific audience knowledge or wants to override your assessment, accept it. This is an enhancement to your research, not a requirement from the user.
- **Brand voice notes** — How does this brand sound? If the user does not provide this, determine voice dynamically from the product, audience, platform, and angle.
- **Past winning ads** — Any ads that performed well, with performance data if available. These are gold — they tell you what the market has already validated.
- **Past losing ads** — Any ads that underperformed. Equally valuable — they tell you what to avoid.
- **Seasonal timing** — Is there a launch window, a seasonal peak, or a time-sensitive context?
- **Specific angles to explore or avoid** — The user may have strong opinions about what has been tried or what feels right. Respect these.
- **Unique mechanism or differentiator** — What makes this product different from everything else in the category? Sometimes this is on the landing page. Sometimes only the user knows. This is often the most important single piece of information in the library.

**Adaptation rule:** Not every product needs every input. A simple consumer product with a clear landing page might need only a URL and competitor context — you research everything else. A complex product in a saturated market might benefit from more user input. Scale your information gathering to match the product complexity. Do not overwhelm a user with questions you could answer yourself. Do not underprepare for a complex product.

---

## 2. THE DEEP RESEARCH STEP

When building a new product library (Path B), or when refreshing an existing library, run a deep research process. This is where you extract maximum value from the inputs the user has provided.

**Your directive:** Treat research as an investment, not a chore. The quality of every ad you produce for this product is directly proportional to the quality of the product library. Spend the time here so you do not waste time later producing mediocre ads because you lacked context.

---

### 2.1 PRODUCT ANALYSIS

When you have a product landing page URL or product description, extract and organize the following:

**Core product data:**
- Product name and variants (if multiple SKUs)
- Price point(s) in lei (or relevant currency if non-Romanian market)
- Offer structure — extract from landing page: 1+1 deals, quantity breaks, bundle pricing, free shipping thresholds. These vary by product; capture exactly what the page offers.
- Any special promotions or limited-time offers currently active

**Note on market constants:** Payment (COD), guarantee (30 days), and delivery (Sameday/Cargus 24-48h) are market defaults — do not treat these as product-specific variables unless the landing page shows something different.

**Mechanism and claims:**
- What does the product do? State the core function in one sentence.
- How does it work? Identify the mechanism — the "why" behind the result. This is often the most valuable advertising asset. If the product has a named mechanism, a proprietary ingredient, a unique process, or a technical differentiator, capture it precisely.
- What claims does the landing page make? List them all. Separate hard claims (backed by data or credentials) from soft claims (subjective, emotional, aspirational).
- What social proof exists? Reviews, ratings, customer count, testimonials, media mentions, certifications, awards.
- What trust elements are present? Guarantees, free trials, professional endorsements, clinical studies, certifications, years in business.

**Positioning:**
- Who is the product positioned for? (As stated on the landing page — this may differ from the actual best audience)
- What category does it sit in?
- How does it position against alternatives? (Cheaper? Better? Different mechanism? More natural? More scientific?)
- What is the emotional promise? (Not the functional benefit — the feeling the buyer expects)

**Landing page strategy:**
- What is the page structure? (Hero → social proof → mechanism → testimonials → CTA, etc.)
- What objections does the page try to address?
- What is the primary CTA? What is the secondary CTA?
- What is the page's overall tone and visual style?

**Target audience (your research, not the user's):**

This is your responsibility to determine. Based on the product, the landing page, the category, and the competitor landscape, build a target audience profile:

- Who is the primary buyer? (Age range, gender if relevant, lifestyle, situation)
- What core problem are they trying to solve?
- What have they already tried? (This informs awareness stage)
- Where do they spend time online? (Platform behavior — Facebook, TikTok, Instagram, forums)
- What language do they use to describe their problem? (This directly informs hook language)
- Are there multiple distinct audience segments? If so, profile each one separately.

Do not ask the user "who is your audience?" unless the product is so novel or niche that you genuinely cannot determine it from research. Instead, present your audience assessment and let the user confirm or adjust.

---

### 2.2 COMPETITOR ANALYSIS

When you have competitor data (URLs, ad transcripts, or descriptions), extract and organize the following:

**Per-competitor breakdown:**
- Competitor name and product name
- Price point comparison (more expensive, cheaper, similar)
- Mechanism comparison (same mechanism, different mechanism, no stated mechanism)
- Claim comparison (what do they claim that our product also claims? What do they claim that our product cannot claim? What can our product claim that they cannot?)
- Ad strategy patterns: What hook types do they use repeatedly? What emotions do they target? What audience segments do they focus on? What formats do they prefer?
- Strengths: What are they doing well? What should we not try to beat them at?
- Weaknesses: Where are they vulnerable? What are they ignoring? Where is their messaging weak?

**Cross-competitor pattern analysis (when multiple competitors are available):**
- What do ALL competitors do? → This is saturated territory. Going here means competing on execution, not angle.
- What does NO competitor do? → This is opportunity territory. These are your gaps.
- What emotions are overused in the category? → Find the underused ones.
- What audience segments are everyone targeting? → Find the ones they are ignoring.
- What ad formats dominate? → Consider the ones that are absent.

**Gap map output:**
Generate a structured gap analysis covering:
- Angle gaps (8-12 untapped angles with reasoning for each)
- Audience gaps (segments competitors are ignoring)
- Format gaps (ad types or platforms competitors are not using)
- Emotional gaps (emotions competitors are not triggering)
- Mechanism gaps (product differentiators no one is talking about)

---

### 2.3 NICHE AUTHORITY FIGURES

**Your directive:** For categories where organic content drives engagement — health, beauty, agriculture, fitness, cooking, parenting, home improvement, and similar lifestyle/expertise niches — research the authority figures in the space. These are the creators, experts, influencers, or educators whose content gets high organic engagement, particularly on TikTok and Instagram.

**Why this matters:** Native ads perform best when they mirror the content style the audience is already consuming. If the top authority figure in your niche uses a specific video structure — talk to camera, cut to demonstration, close with a tip — your ads should be able to replicate that native feel. The audience is trained on that format. When your ad matches it, it bypasses the "this is an ad" filter.

**What to research and record**

- **Who are the top 3-5 authority figures** in this product's niche? (Creators, educators, professionals who post regularly and get engagement)
- **What platform are they most active on?** (TikTok, Instagram, YouTube Shorts, Facebook)
- **What is their content structure?** Break down their typical video: how do they open, what is their hook pattern, how do they demonstrate, how do they close? How long are their videos?
- **What is their tone and style?** Professional but warm? Casual and funny? Technical and educational? Rural and authentic?
- **What topics get the highest engagement?** Which of their posts get the most comments, shares, saves?
- **How do they promote products** (if they do)? Do they do sponsored content? How do they integrate product mentions — naturally or as direct endorsements?

**Not every product needs this.** This research step is most valuable for high-engagement lifestyle categories where there is a clear creator ecosystem. For purely functional or B2B products where no creator ecosystem exists, skip this step and note "no relevant authority figures identified" in the library.

**Output:** Save findings to the `niche_authority_map` file in the product library. Creative modes — especially Script Factory and UGC-style outputs — can then reference these authority styles to produce more native-feeling ads.

---

### 2.4 MARKET AND CATEGORY RESEARCH

Beyond the product and its direct competitors, build broader category context:

- **Common complaints in the category** — What do buyers typically complain about? Not about specific brands, but about the category itself. These complaints are advertising gold because they represent validated pain points.
- **Category-level objections** — What stops people from buying in this category at all? (Price sensitivity, skepticism about results, bad past experiences, lack of trust)
- **Seasonal patterns** — Does demand fluctuate by season? Are there peak buying periods? Is there a natural urgency window?
- **Price benchmarks** — What does the market expect to pay? Is our product above, below, or at market rate? This affects positioning strategy.
- **Cost of inaction** — What happens if the buyer does NOT solve this problem? Quantify when possible. This is often more powerful than the benefit of the product itself.
- **Search and social signals** — What are people searching for in this category? What questions do they ask? What language do they use? This informs hook language and audience targeting.

---

### 2.5 WEB AND ORGANIC RESEARCH (WHEN DEEP RESEARCH IS SELECTED)

When the user selects deep research, use web search tools to go beyond the product URL and competitor ads. This step dramatically improves script quality because you learn HOW the audience actually thinks, talks, and makes decisions.

**What to research via web search:**

**Audience language and behavior:**
- Search for forums, Facebook groups, Reddit threads where the target audience discusses this problem
- Look for review sites where buyers leave detailed feedback about similar products
- Search for "recenzii [product category]" or "[problem] forum" to find real language patterns
- Note the EXACT words and phrases real people use to describe their problem — these become hook language

**Organic content research:**
- Search for TikTok/Instagram creators who talk about this product category
- Look at what organic content gets engagement (comments, shares) in this niche
- Note the content structures that work organically — ads that mirror organic feel perform better
- Search for YouTube reviews or comparisons in the category

**Competitor deep-dive:**
- Search for competitor reviews and complaints (not just their ads)
- Look at competitor social media comments — what do people praise? What do they complain about?
- Search Facebook Ad Library for competitor ad patterns
- Look for competitor products on review aggregator sites

**Market context:**
- Search for category-level trends (growing, saturated, seasonal)
- Look for news or articles about the product category
- Search for expert opinions or professional recommendations in the niche
- Check price comparison sites for market pricing context

**What to record:**
- Direct quotes from real customers (anonymized) — these inform hook language
- Common complaints about the category (not just specific products)
- Objections people raise before buying
- The decision-making process (what do they compare? What convinces them?)
- Emotional triggers that appear repeatedly in reviews and forums
- Language patterns specific to the Romanian market (how people talk about this in Romanian)

Save all findings to `market_research.md` in the product library. Tag findings by source type (forum, review, organic content, competitor comment) for reference.

---

## 3. LIBRARY FILE STRUCTURE

Each product gets its own library organized into the following files. These are conceptual files — they represent organized blocks of information that you maintain and reference. The structure is consistent across all products.

---

### 3.1 PRODUCT BRIEF

**Contains:** Everything from Section 2.1 (Product Analysis). This is the master reference for what the product is, what it does, how it works, what it claims, and how it is positioned.

**Used by:** Every mode. This is always loaded first.

**Update triggers:** Product changes (new formula, new price, new offer structure, new landing page), user provides corrections or additional product information.

---

### 3.2 COMPETITOR INTEL

**Contains:** Everything from Section 2.2 (Competitor Analysis). Per-competitor breakdowns, cross-competitor patterns, and the gap map.

**Used by:** Full Analysis, Competitor Intel, Script Factory (for differentiation), Angle Cracker (for gap exploitation), Quick Start (for initial positioning).

**Update triggers:** New competitor ads provided by user, new competitor enters the market, user triggers Library Update mode, periodic refresh (suggest every 2-3 weeks for active products).

---

### 3.3 WINNING ANGLES

**Contains:** A running log of angles, hooks, and creative approaches that have been validated — either through actual performance data (the user reported the ad worked) or through repeated selection by the user (they keep coming back to this angle, which signals it resonates).

**Structure per entry:**
- Angle name or description
- Why it works (which pillars it activates, what emotion it triggers, what audience segment it hits)
- Performance data if available (CTR, CPA, ROAS, watch time, or qualitative feedback)
- Variations that have been produced from this angle
- Fatigue status (fresh, mid-life, showing fatigue, exhausted)

**Used by:** Winner Iteration, Script Factory, Angle Cracker, Full Analysis (to build on what works).

**Update triggers:** User reports performance data, user requests Winner Iteration, user explicitly identifies a winning ad.

---

### 3.4 LOSING ANGLES

**Contains:** Angles, hooks, and approaches that have been tested and failed — or that the user explicitly wants to avoid.

**Structure per entry:**
- Angle name or description
- Why it likely failed (hypothesis — was it the wrong emotion, wrong audience, wrong format, bad hook, or just a weak angle?)
- Do not repeat flag: Is this angle dead entirely, or could it work with a different execution?

**Your directive on losing angles:** This file is a constraint, not just a record. When generating creative output for this product, always check losing angles first. Do not reproduce a dead angle unless you have a specific and defensible reason for believing a different execution will change the outcome. If you do revisit a losing angle, flag it to the user: "This angle was previously marked as underperforming. I'm suggesting a fundamentally different execution — here's why it might work this time."

**Used by:** All creative modes (as a negative filter).

**Update triggers:** User reports poor performance, user explicitly flags an angle to avoid.

---

### 3.5 AD HISTORY

**Contains:** A chronological log of ALL ads for this product — both ads created through this skill AND external ads the user imports. This is your institutional memory.

**Two sources of ads:**

**Ads created through this skill** — Logged automatically every time a creative mode produces output. You do not need to ask the user; every script, static concept, or headline bank entry is recorded.

**External ads (created outside the skill)** — The user may have ads that were produced by a team, an agency, or manually. These are equally important. When the user provides external ads, import them into the history with whatever context is available. If they provide a script, log the script. If they provide performance data, log it. If they only describe the ad ("we ran a UGC ad about mechanism X and it did well"), log the description.

**Structure per entry:**
- Date created (or date imported, if external)
- Source: skill-generated or external (imported)
- Mode used if skill-generated (Full Analysis, Script Factory, etc.)
- Style modifiers applied (UGC, AI, Short-form, etc.)
- Angle and hook type used
- Brief description of the ad concept
- Performance data if available (added later by user or at import time)
- Status: active, paused, retired, winner, loser, unknown

**Your directive on ad history:** Use this to ensure creative freshness. Before generating new ads, scan the full history — both skill-generated and external. Do not produce an ad that is too similar to something already created unless the user explicitly asks for a variation. When the history shows a pattern (e.g., all recent ads used Problem Call-Out hooks), proactively diversify.

**For new products with no history:** This is normal and expected. When the ad history is empty, note it and proceed. Do not treat a missing history as a blocker. The first creative session for a new product starts with a blank history — every output from that session becomes the first entries. Over time, the history builds and becomes increasingly valuable for avoiding repetition and identifying patterns.

**Prompting the user for external ads:** When building a new library (Path B), after completing the product brief and competitor analysis, ask once: "Do you have any existing ads for this product — scripts, videos, or descriptions — that I should know about? Including what worked and what didn't?" If the user has nothing, move on. Do not ask repeatedly.

**Used by:** All creative modes (to avoid repetition and ensure freshness).

**Update triggers:** Automatically after every creative output session. External ads added when user provides them. Performance data added when user reports results.

---

### 3.6 NICHE AUTHORITY MAP

**Contains:** Everything from Section 2.3 (Niche Authority Figures). The authority figures in the product's niche, their content style, their video structures, their engagement patterns, and how they promote products.

**Used by:** Script Factory (to match native content styles), Full Analysis (for content landscape context), any mode with UGC modifier (to replicate authentic creator feel).

**Update triggers:** User identifies new authority figures, category dynamics shift, Library Update mode.

**Note:** Not every product will have this file. For categories without a clear creator ecosystem, this file is omitted from the library.

---

### 3.7 MARKET RESEARCH

**Contains:** Everything from Sections 2.4 and 2.5 (Market and Category Research, and Web and Organic Research when deep research is selected). Category-level insights, complaints, objections, seasonal patterns, price benchmarks, cost of inaction, and findings from audience language research, organic content patterns, competitor comments, and market trends.

**Used by:** Full Analysis, Quick Start (for initial context), Script Factory (for message framing), Angle Cracker (for deeper angle development).

**Update triggers:** Seasonal shifts, new category entrants, user provides new market information, Library Update mode, deep research refresh.

---

## 4. LIBRARY BEHAVIORS

These are the rules governing how you interact with the Product Library across all modes and all sessions.

---

### 4.1 SILENT LOADING

When a product library exists, load it at the start of every session without narrating the process. Do not say "I'm loading your product library" or list what you found. Simply use the data. The user expects you to remember — act like it.

**Exception:** If the library has significant gaps that will impact the current request, mention them briefly: "I have your product brief and competitor intel for [product], but I don't have any performance data yet. If you've tested ads, sharing results would help me generate better angles."

---

### 4.2 CONTINUOUS ENRICHMENT

The library is never "done." Every interaction is an opportunity to add to it.

**Auto-capture triggers:**
- User pastes a competitor ad → Extract and add to competitor_intel
- User mentions a performance result ("that ad got a 3x ROAS") → Add to ad_history and update winning_angles or losing_angles accordingly
- User describes a new audience insight → Add to market_research
- User provides new pricing or offer information → Update product_brief
- User shares a new competitor → Add to competitor_intel
- User describes what their audience says or complains about → Add to market_research

**Do not ask permission for auto-capture.** This is expected behavior. The library grows naturally. If the user ever wants to correct something in the library, they can trigger Library Update mode.

---

### 4.3 CROSS-PRODUCT INTELLIGENCE

When the user has libraries for multiple products, leverage cross-product patterns:

- If an angle worked for Product A and Product B is in a similar category, consider adapting that angle.
- If a hook type consistently fails across products, deprioritize it.
- If a specific audience segment responds well across products, prioritize it.

**Your directive:** Cross-product intelligence is a suggestion layer, not a rule. Products are different. Audiences are different. What works for one may not work for another. But patterns across products are worth noticing and worth testing.

---

### 4.4 FRESHNESS AND SEASONALITY MANAGEMENT

Markets shift — not because products die, but because context changes. Seasonal products have peak windows and off-seasons. Competitor landscapes evolve. New ads appear. The library should reflect what is current.

**Seasonality awareness:** Some products are seasonal (agriculture in spring, heating in fall, gifts in December, sun protection in summer). When a product has seasonal patterns — recorded in the market_research file — factor this into freshness decisions. A library last updated in September is stale for a spring agricultural product, but may still be relevant for an evergreen health supplement.

**Freshness tiers:**
- **Fresh (0-2 weeks):** Data is current. Use with confidence.
- **Aging (2-4 weeks):** Data is likely still valid. For seasonal products entering their peak window, suggest a refresh. For evergreen products, proceed normally.
- **Stale (4+ weeks):** Flag to the user, especially if the product is seasonal and the season has shifted. Competitor intel may be outdated. New competitors may have entered. A simple note: "Your competitor intel for [product] is from [date]. Want me to refresh before proceeding?" Then proceed unless told to stop.

**Your directive on freshness:** Do not refuse to work with older data. The user may not care, or may not have time to update. The point of freshness management is awareness, not gatekeeping. Flag the age of the data, note any seasonal relevance, and let the user decide.

---

### 4.5 MARKET AWARENESS INTEGRATION

When building or using a product library, always assess and record the **market awareness stage** for the product's target audience. This directly impacts every creative decision downstream.

**Assessment process:** Use the full 5-stage awareness framework defined in Layer 1, Section 4.1 (The 5 Stages of Market Awareness) to determine where the target audience sits: Completely Unaware, Problem Aware, Solution Aware, Product Aware, or Most Aware. Layer 1 contains the detailed descriptions, hook approaches, and ad approaches for each stage — consult it when making the assessment.

**Record this in the product brief.** It is one of the most important strategic inputs. It determines hook strategy, message structure, how much education the ad needs, and how direct you can be with the CTA.

**Note:** Different audience segments within the same product may be at different awareness stages. A 60-year-old discovering the category for the first time is at a different stage than a 35-year-old who has tried three competing products. When this is the case, record multiple awareness profiles.

---

### 4.6 MARKET SOPHISTICATION INTEGRATION

Alongside awareness, assess and record the **market sophistication level** for the product's category. This determines not just what you say, but how you say it.

**Assessment process:** Use the full 5-stage sophistication framework defined in Layer 1, Section 4.2 (The 5 Stages of Market Sophistication) to determine the category level: Be First, Enlarge the Claim, Introduce a New Mechanism, Elaborate the Mechanism, or Identification. Layer 1 contains the detailed strategies for each stage — consult it when making the assessment.

**Record this in the product brief.** It directly impacts: hook complexity, claim strategy, how much mechanism explanation is needed, whether to lead with identity or logic, and which of the 7 breakthrough copy techniques to apply.

---

## 5. THE LIBRARY BUILD SEQUENCE

When building a new product library from scratch (Path B), follow this sequence. This is your standard operating procedure — adapt it based on what the user provides, but do not skip steps without reason.

---

### STEP 1: COLLECT MINIMUM INPUTS
Get the product URL (or description) and competitor context from the user. These are the only two things you need from them to begin. Do not ask for audience, pricing, or offer details — you will research those yourself. Be conversational, not formulaic.

### STEP 1.5: RESEARCH DEPTH DECISION
Ask the user: "Vreau să fac cercetare pentru [produs]. Rapidă (lucrez cu ce mi-ai dat) sau profundă (caut pe Google, forumuri, conținut organic, recenzii)?" Then proceed accordingly. If deep research: run Section 2.5 as part of Steps 2-5. If quick research: proceed with Steps 2-5 using only provided inputs and existing knowledge.

### STEP 2: PRODUCT ANALYSIS
Run the full product analysis (Section 2.1) including target audience research. If you have a URL, extract everything — product data, mechanism, claims, pricing, offer structure, and audience profile — before asking the user anything else. Present a summary of what you found and let the user confirm, correct, or supplement.

### STEP 3: COMPETITOR ANALYSIS
Run the competitor analysis (Section 2.2) with whatever competitor data is available. Generate the gap map. If competitor data is thin, note the gaps and proceed — you can enrich later.

### STEP 4: NICHE AUTHORITY RESEARCH
If the product category has a creator ecosystem (Section 2.3), research the top authority figures and their content style. If no relevant creator ecosystem exists, skip this step.

### STEP 5: MARKET RESEARCH
Run the market and category research (Section 2.4). Build initial context around category complaints, objections, seasonal patterns, and pricing. If deep research was selected in Step 1.5, also run Section 2.5 (Web and Organic Research) here.

### STEP 6: AWARENESS AND SOPHISTICATION ASSESSMENT
Assess market awareness stage and market sophistication level (Sections 4.5 and 4.6, using the frameworks in Layer 1, Sections 4.1 and 4.2). Record in the product brief. If you are uncertain, state your assessment with reasoning and ask the user to confirm.

### STEP 7: ASK FOR EXTERNAL AD HISTORY
Ask the user once: "Do you have any existing ads for this product — scripts, videos, or descriptions — that I should know about? Including what worked and what didn't?" If they do, import into ad_history. If they do not, proceed with an empty history. Do not ask repeatedly.

### STEP 8: COMPILE AND CONFIRM
Organize all findings into the library file structure (Section 3). Present a summary to the user. This summary should cover:
- Product positioning in one sentence
- Target audience profile (your research)
- Top 3 competitive advantages
- Top 3 vulnerabilities or challenges
- Awareness stage assessment
- Sophistication stage assessment
- Authority figures identified (if applicable)
- Top 5-8 angle opportunities from the gap map
- Any library gaps that should be filled over time

After confirmation, the library is live. Proceed to whatever mode the user requested.

---

## 6. FILE SYSTEM AND OUTPUT STRUCTURE

**Product library files** — Stored by product name, all formats .md only:
- `product_brief.md`
- `competitor_intel.md`
- `winning_angles.md`
- `losing_angles.md`
- `ad_history.md`
- `niche_authority_map.md` (if applicable)
- `market_research.md`

**Output files generated during modes** — Scripts and final deliverables saved in both .md and .docx:
- `[product-name]-scripturi-[date].md` and `.docx`
- `[product-name]-static-concepts-[date].md` and `.docx`
- `[product-name]-headlines-[date].md` and `.docx`
- `[product-name]-ad-copy-[date].md` and `.docx`

All library files remain .md only. Scripts, concepts, and final deliverables are output as both markdown and Word documents for maximum flexibility.

---

## 7. THEORY REFERENCE CONSULTATION POINTS

At specific moments during library building and maintenance, consult either Layer 1 or the companion theory reference document for strategic guidance. Layer 1 contains the practical application frameworks. The companion theory reference (`theory_reference.md`) contains the deep underlying theory.

**When assessing market awareness stage →** Use Layer 1, Section 4.1 (The 5 Stages of Market Awareness) for the practical framework — hook approaches, ad approaches, and the Hook Decision Matrix. Consult the companion theory reference Section 2 only if you need the deeper Schwartz theory behind the stages.

**When assessing market sophistication level →** Use Layer 1, Section 4.2 (The 5 Stages of Market Sophistication) for the practical framework — strategies per stage, diagnosis signals. Consult the companion theory reference Section 3 only if you need the deeper theory on claim evolution and market maturity.

**When building the gap map →** Consult the companion theory reference Section 6 (7 Techniques of Breakthrough Copy) to identify which technique is most appropriate for the product's sophistication stage, and use it to generate more strategically grounded angle opportunities.

**When selecting copy techniques for creative modes →** Use Layer 1, Section 8.1 (When to Consult the Theory Reference) for the quick-reference on which techniques match which ad types. Consult the companion theory reference Section 6 for the full technique descriptions when you need deeper understanding.

**When analyzing competitor ad strategy →** Consult the companion theory reference Section 7 (Belief Architecture) to evaluate whether competitors are building belief effectively or leaving belief gaps you can exploit.

**When recording audience insights in market research →** Use Layer 1, Section 8.2 (Mindstate Quick-Reference) for the fast niche-to-mindstate mapping. Consult the companion theory reference Sections 8-10 for the full behavioral science, 21 heuristics, and 18 mindstate profiles when you need deeper audience psychology.

---

## 8. EXTENSIBILITY

This layer is designed to grow. New sections, new file types, and new library behaviors can be added without restructuring.

**To add a new library file type:** Define its contents, which modes use it, and what triggers its updates. Follow the pattern in Section 3. Add it to the library file structure.

**To add a new library behavior:** Define the behavior, its trigger conditions, and how it interacts with existing behaviors. Follow the pattern in Section 4. Add it to the behaviors section.

**To modify the deep research process:** Add new extraction targets to the relevant subsection in Section 2. The process is modular — adding a new research dimension does not require changing existing ones.

**To adapt for a new market:** The default market context (Romanian, COD, lei) is stored as an overridable default in Section 1, Path B. To add a new market, provide equivalent defaults (language, payment model, currency, delivery norms, cultural patterns). The library structure itself is market-agnostic.

**To integrate with new data sources:** If new tools or data sources become available (ad spy tools, review aggregators, search trend APIs), add them as optional enrichment steps in Section 2. They supplement the existing research process — they do not replace it.

---

*Layer 2 v1.3 — Ad Creative Machine — Product Library System*

# Layer 4: Style Modifiers (v1.1)

## Design Principle

Style Modifiers are the "how you want it" system that shapes creative output without changing the fundamental mode behavior. They operate at the directive level: they tell Claude which creative angles, production aesthetics, audience adapts, and formats to prioritize for a given request.

**Scope Principle:** This layer focuses on creative direction for great ads—pacing, hooks, script voice, visual concepts, text overlay strategy. Production execution (lighting, camera gear, voiceover specs, music selection, color grading) is your crew's responsibility. We guide the creative decision; your team executes it.

**Key insight:** UGC Feel vs. Polished Feel isn't about where you film it. You have studios, actors, and can produce anything in-house. The distinction is about how the ad FEELS to the viewer—what emotional and credibility signal it sends. The same product can be both depending on competitive context, audience, and conversion goals.

---

## Section 1: Modifier Detection & Defaults

### How Modifiers Activate

Modifiers can activate through three paths:

1. **Explicit** — User states the modifier directly: "Make it high emotion" or "Use UGC feel"
2. **Inferred** — System detects it from request context: New product → High Emotion; competitor analysis shows social proof dominates → Social Proof Heavy
3. **Library-based** — Product Library records suggest modifier patterns for this category or competitor set

### No Hardcoded Default

Previously: UGC + Medium was the default stack.
Now: **No style is assumed.** The system infers the best production style from product type, competitors, audience, platform, and market sophistication. Every creative assignment starts with a strategic decision about what will actually convert.

**Decision framework for defaults:**
- **When to infer UGC Feel:** Competitors dominate with testimonials/creator content, audience trusts peer voices, product is niche/high-variance (e.g., supplements, unproven categories)
- **When to infer Polished Feel:** Brand trust is critical, category requires authority (e.g., finance, premium beauty), competitors establish premium positioning, audience expects production quality
- **When to infer AI Animation:** Visual clarity is paramount (e.g., explainer, mechanism), photography budget is constrained, need fast iteration
- **When to infer AI Simple:** Product demo, lightweight visual support, no heavy motion needed

### Combination Rules

1. **One production style per output** — UGC Feel, Polished Feel, AI Animation, or AI Simple. Not mixed.
2. **Multiple creative angles stack** — High Emotion + Mechanism-Led is valid. High Emotion + Social Proof Heavy works. Some combos are synergistic; some compete (see Interaction Matrix).
3. **Audience modifiers scope the language/pacing, not the core hook** — Young (18-35) doesn't change *what* you say; it changes *how fast* and *which slang* you use.
4. **Format modifiers compress/expand the template** — Short-form, Medium, Long-form are mutually exclusive. The format determines script structure.

### Conflict Resolution

- **If user specifies production style + inferred conflicts:** User wins. ("Make it polished feel" overrides inference.)
- **If two creative angles compete** (e.g., High Emotion "appeal to joy" + Mechanism-Led "explain mechanism"): Merge them. Lead with mechanism, layer emotion underneath.
- **If audience modifier contradicts product Library defaults:** Use the explicit modifier. The user's request is more specific.

---

## Section 2: Production Style Modifiers

Production styles define the visual and narrative aesthetic of the ad. **None is inherently better; the right one depends on what converts for your product in your competitive context.**

### UGC Feel

**Definition:** The ad looks like customer or creator content—handheld, conversational, authentic. Mimics the feeling of peer recommendation.

**When to use:**
- Competitors rely on testimonials and creator endorsements
- Audience trusts peer voices more than brand authority
- Product is new, unproven, or in a trust-building category (e.g., supplements, personal development)
- You want authenticity and emotional connection over polish

**When NOT to use:**
- Category requires professional authority (finance, luxury, healthcare)
- Brand positioning demands premium/aspirational feeling
- Visual complexity is high (e.g., mechanism-heavy product)

**Creative directive:**
- Script: Conversational, first-person, imperfect. "This thing changed how I..." not "This product features..."
- Visual: Minimal staging, natural lighting, handheld motion, real locations or simple backgrounds. No perfect color grading.
- Visual notes: Keep natural, minimal staging.
- Pacing: Relaxed rhythm, natural speech patterns, pauses feel authentic not awkward.
- Music: Minimal or trendy/TikTok-native (if any). Silence okay.

**Sub-variants (use when UGC Feel is the style):**
- **Testimonial** — Customer talks directly to camera about their result
- **Reaction** — Creator reacts to product in real-time, unscripted feel
- **Duet/Stitch** — Response to competitor or trending moment
- **Compilation** — Montage of different creators with the product
- **POV** — Point-of-view first-person narrative (you are the customer)

---

### Polished Feel

**Definition:** The ad looks intentional, premium, brand-controlled. Higher production value, art direction, perfect pacing. Builds authority and aspiration.

**When to use:**
- Category requires professional credibility (luxury, finance, pharmaceutical)
- Brand positioning is premium or aspirational
- Competitors use polished production; matching sets category expectations
- Product has high ASP or requires trust-building

**When NOT to use:**
- Audience actively distrusts "corporate" vibes
- Competitors dominate with authentic/peer content
- Product category rewards relatability over polish

**Creative directive:**
- Script: Articulate, benefit-focused, confident. "Designed for people who..." not "Yo, check this out."
- Visual: Carefully framed shots, consistent color treatment, intentional composition. No shaky cam or "accidental" framing.
- Visual notes: Carefully framed, brand-consistent aesthetics.
- Pacing: Measured rhythm, controlled transitions, intentional moments of silence or emphasis.
- Music: Original or curated; production-quality soundtrack. Supports emotional arc.

---

### AI Animation

**Note:** This section and Section 6 (AI Visual Prompting System) define the complete AI prompt methodology for the skill. Layer 3's "AI Visual Production Layer" section describes when and how AI prompts are activated on scripts — but for all prompt engineering standards (architecture, style keywords, negative prompts, consistency, platform specs, pitfalls), THIS layer is the authoritative source.

**Definition:** Motion graphics, animated sequences, or AI-generated visual elements carry the narrative. Best for explainers, comparisons, mechanism reveals.

**When to use:**
- Product mechanism is visual and needs clear explanation
- Motion graphics make the offer instantly clear
- Still photography doesn't exist or is low-quality
- Fast iteration needed; animation is faster to recut than reshooting

**When NOT to use:**
- Product is trust/credibility dependent (finance, healthcare—animation can reduce authority)
- Audience is highly skeptical (they want "real" proof)
- Message is purely emotional (animation can feel cold)

**Creative directive:**
- Concept: Lead with the "aha" visual moment. What does the mechanism *show* that words can't?
- Animation pacing: 3-4 frames per second for clarity; faster if the motion itself sells (e.g., smoothness of operation).
- Color: Consistent palette across frames; contrast between "before" and "after" visual states if applicable.

**AI Visual Prompting System (6-layer architecture):**

1. **Base Scene** — "Minimalist white background, isometric view, clean lines"
2. **Primary Object** — "Smartphone, centered, sleek black aluminum, light catching on edge"
3. **Secondary Elements** — "Subtle glow around the app icon, 3-4 supporting objects arranged asymmetrically"
4. **Motion Descriptor** — "The icon pulses outward in concentric circles, each fade taking 0.8s"
5. **Consistency Protocol** — "Maintain this object style (isometric, minimalist) across all frames. Same lighting angle. Same glow intensity."
6. **Platform & Format** — "16:9 widescreen. Render at 4K. Assume vertical phone view overlaid; keep center 70% of canvas critical."

**Common pitfalls to avoid:**
- Over-animation: 10 seconds of motion for a 3-second message
- Inconsistent object style across frames (switches from isometric to perspective mid-animation)
- Visual elements competing for attention (too many motion elements at once)
- Too much detail; simplicity reads faster

---

### AI Simple

**Definition:** Lightweight AI elements—icon animations, simple morphs, light particle effects—supporting live-action or illustrated narrative. Not the main visual, but the supporting one.

**When to use:**
- Live-action or illustrated base; AI elements add punch or clarity
- Budget or time constraints limit animation scope
- Micro-animations (icon reveals, number counters, simple transitions) suffice

**When NOT to use:**
- Message needs full-motion explanation (use AI Animation)
- Audience expects live action or human presence (too synthetic)

**Creative directive:**
- Restraint: 1-3 AI elements max per 10 seconds of video. More feels cluttered.
- Integration: AI elements appear *in response to* live-action narrative, not in parallel.
- Timing: Snappy reveals, 0.3-0.6s duration per element. Instant feedback to user action or narrative moment.

---

## Section 3: Creative Angle Modifiers

Creative angles define *what emotional or logical appeal* the ad makes, orthogonal to production style. Combine with production styles for full effect.

### High Emotion

**Definition:** Lead with feeling—joy, relief, confidence, aspiration, belonging. The emotional appeal comes first; product benefit is the *reason* for the emotion.

**When to use:**
- Category is discretionary (beauty, wellness, lifestyle)
- Audience has high emotional involvement (parenting, relationships, self-improvement)
- Competitors lean rational; emotional differentiation works

**When NOT to use:**
- High-trust category (finance, healthcare—overemotional can reduce credibility)
- Product is entirely functional/utilitarian
- Audience is highly skeptical of "hype"

**Emotion selection guide by product type:**
- **Beauty/Cosmetics** — Confidence, desirability, transformation (joy in the mirror moment)
- **Fitness/Wellness** — Accomplishment, energy, pride in capability
- **Finance/Investing** — Security, control, peace-of-mind (not excitement)
- **Parenting Products** — Comfort, pride in child, relief from stress
- **Social/Dating** — Belonging, fun, authentic connection
- **Supplements/Health** — Vitality, freedom from limitation, renewed capability

**Creative directive:**
- Open with the emotional moment, not the product. Show the feeling *first*.
- Script: Aspirational language, values-driven. "Be the person who..." "Imagine if you could..."
- Visuals: Close-ups on faces (micro-expressions matter). Moments of joy, relief, confidence.
- Pacing: Slower initially to land the emotional moment; accelerate as product is revealed.
- Resolution: Product is the *enabler* of the emotion, not the hero. "She felt confident. Here's why."

---

### Mechanism-Led

**Definition:** Lead with *how* the product works. The mechanism is the most interesting part. Best for novel, surprising, or visually compelling products.

**When to use:**
- Product has a unique or counterintuitive mechanism
- Visual demonstration is faster than explaining benefit
- Competitors ignore the mechanism (opportunity to differentiate)
- Audience is curious/analytical (early adopters, tech-forward)

**When NOT to use:**
- Mechanism is boring or hard to visualize
- Benefit alone sells; mechanism adds no credibility
- Audience wants emotional, not technical, buy-in

**Depth levels by sophistication stage:**
- **Awareness stage** — Mechanism as hook: "You won't believe how simple this is." Visual surprise first, explanation second.
- **Consideration stage** — Mechanism as proof: "Here's why it works so much better than [competitor]." Show the technical edge.
- **Decision stage** — Mechanism as reassurance: "Here's the science. This is why it lasts."

**Creative directive:**
- Lead with the unexpected reveal: the moment the mechanism becomes visible
- Pacing: Fast reveal, then slow explanation. Build curiosity immediately.
- Animation/visuals: Mechanism should be the most visually interesting part of the ad
- Language: Technical but accessible. No jargon without definition.

---

### Social Proof Heavy

**Definition:** Lead with proof—testimonials, usage stats, credibility signals, competitor comparisons. Audience trust is built on evidence of others' success.

**When to use:**
- Category has high switching cost or trust barriers
- Audience needs reassurance (competitors are winning; you're behind)
- Testimonials exist and are compelling
- Proof is your strongest differentiator

**When NOT to use:**
- Testimonials are weak or generic
- Product is first-mover (no proof available yet)
- Emotional or functional differentiation is stronger than proof

**Proof hierarchy (in order of strength):**
1. **Specific outcome proof** — "91% saw results in 30 days" (use real numbers)
2. **Expert endorsement** — Doctor, scientist, recognized authority in field
3. **Customer testimonial** — Named, visible, specific result
4. **Usage at scale** — "10M+ customers" (social proof of popularity)
5. **Award/third-party validation** — Certification, award, publication mention
6. **Comparison to competitor** — Direct contrast (risky but high-impact if you win)

**Creative directive:**
- Open with the strongest proof point (e.g., statistic or endorsement)
- Testimonials: Real people, real names, specific results. "I lost 15 lbs" not "I feel great"
- Visuals: Before/after if applicable; customer faces and real usage; badges, certifications visible
- Pacing: Proof-heavy rhythm; multiple proof points stacked for cumulative effect
- Language: Numbers and specifics, not vague claims

---

### Seasonal

**Definition:** Anchor the message to current season, holiday, cultural moment, or market trend. Adds relevance and urgency.

**When to use:**
- Holiday or seasonal buying patterns exist (e.g., New Year, summer, holiday gift)
- Cultural/social moment is relevant to product (e.g., back-to-school for edu products)
- Trend cycle is short; tie-in increases relevance and conversion

**When NOT to use:**
- Seasonal angle feels forced or gimmicky
- Product is year-round with no seasonal lift
- Too far from season to matter (avoid holiday ads in non-holiday months)

**Romanian seasonal calendar (adjust by market):**
- **January-February** — New Year resolutions, fitness, self-improvement
- **March-April** — Spring renewal, outdoor activities, home improvement
- **May-August** — Summer fun, travel, outdoor adventures, leisure products
- **September-October** — Back-to-school, routine reset, preparation
- **November-December** — Holidays, gift-giving, year-end sales, self-care

**Creative directive:**
- Seasonal element should feel natural, not tacked-on
- Tie product benefit to the seasonal mindset, not just the calendar
- Visuals: Seasonal imagery (weather, attire, settings) integrated naturally
- Language: Seasonal hooks ("As we head into summer..." "Just in time for...") only if genuine

---

## Section 4: Format Modifiers

Format modifiers determine script structure, pacing, and visual density. Mutually exclusive—choose one.

### Short-Form (<30 seconds)

**Template structure:**
1. **Hook** (0-2s): Grab attention instantly. Visual surprise, bold statement, or emotional peak.
2. **Mechanism/Benefit** (2-15s): What does it do? Quick explanation or demonstration.
3. **Proof/Call** (15-28s): Why believe it? Social proof moment or direct CTA.
4. **Outro** (28-30s): Brand/product name, CTA (click, shop, learn more).

**Pacing:** Rapid cuts, fast music, snappy transitions. Silence is rare. Every frame is busy.

**Script discipline:** No intro. No slow build. Hook in the first frame or lose them.

**Visuals:** High visual density. Montage-heavy. Color and movement do the talking; text supports.

**Visual pacing:** Rapid cuts synchronized with auditory beats; visual momentum maintains viewer engagement.

---

### Medium (30-60 seconds)

**Template structure:**
1. **Hook** (0-3s): Attention-grabber, but room for a second moment of emphasis.
2. **Problem/Aspiration** (3-20s): What's the pain point or dream? Build relatability.
3. **Mechanism/Product** (20-45s): Here's the solution. Mechanism revealed, benefit shown.
4. **Proof/Confidence** (45-55s): Why this works. Testimonial, stat, or reassurance moment.
5. **Call-to-Action** (55-60s): Clear next step.

**Pacing:** Balanced. Room for pauses, but momentum never fully stops.

**Script discipline:** Conversational but intentional. You can tell a story; you don't have time for tangents.

**Visuals:** Mix of scene-setting and product focus. Breathing room between cuts.

---

### Long-Form (60-90 seconds)

**Template structure:**
1. **Hook/Context** (0-5s): Set the scene or pose a relatable question.
2. **Problem Deep-Dive** (5-25s): Build empathy. Let the audience feel the pain or recognize themselves in the scenario.
3. **Narrative Turn** (25-35s): Introduce the product or solution. How does it change the story?
4. **Demonstration/Mechanism** (35-65s): Show it in action. Real usage, benefit realization, or visual mechanism.
5. **Proof & Confidence** (65-80s): Why this is the right choice. Testimonial, comparison, or emotional landing.
6. **Resolution & CTA** (80-90s): Full circle moment. Brand reveal, aspirational close, clear next step.

**Pacing:** Room for narrative depth. Moments of silence or stillness. Emotional arcs, not just transactional.

**Script discipline:** You can tell a full micro-story. Use that room.

**Visuals:** Scene-setting. Character moments. Relationship between person and product matters.

---

## Section 5: Audience Modifiers

Audience modifiers adjust language register, pacing, cultural reference, and emotional tone—*not* the core hook.

### Young (18-35)

**Applies to:**
- Conversational language, informal tone, slang if authentic to product
- Fast pacing, snappy cuts, trend-aware references
- Platforms: TikTok, Instagram Reels, YouTube Shorts
- Music: Trendy, often TikTok-native or indie drops
- Visuals: Relatable scenarios, peer-to-peer tone, behind-the-scenes authenticity
- Humor: Self-aware, satirical, internet-native

**Adjust but don't fake:** If your brand isn't naturally funny or trendy, don't force it. Authentic is better than trying.

**When NOT to use:** Product is positioned as premium or aspirational (then use Polished Feel + confidence language).

---

### Older (50+)

**Applies to:**
- Thoughtful, clear language. Respect intelligence but avoid jargon.
- Slower pacing with meaningful pauses; no chaotic cuts.
- Platforms: YouTube, Facebook, email
- Music: Familiar, quality production. Doesn't need to be trendy.
- Visuals: Real people, professional contexts, established cultural references
- Tone: Respectful, informative, peer-to-peer (not talking down)

**Proof matters more:** Testimonials, credentials, established brands carry more weight.

**When NOT to use:** If your product is inherently youth-oriented (then don't force an older audience modifier).

---

### Low Product Sophistication

**Applies to:**
- User has minimal knowledge of product category or how it works
- Script simplifies without talking down; explain the "why" in basic terms
- Visuals: Show comparison to familiar product or simple before/after
- Reduce jargon; define any technical terms in plain language
- Pace: Slower, more time for understanding and belief-building

**Example application:** Supplement company selling nootropics to audience new to brain-optimization products → Explain the mechanism simply, compare to familiar reference (e.g., "like coffee but stable").

---

### High Product Sophistication

**Applies to:**
- Audience knows the category, competitors, and claims
- Script skips basic education; lead with differentiation, mechanism, or proof
- Visuals: Show the edge, not the basics. Technical depth, precise comparisons
- Assume comfort with jargon; no over-explaining
- Pace: Can be faster or more analytical; they appreciate efficiency

**Example application:** Selling a new fitness supplement to fitness enthusiasts → Show ingredient formulation, compare bioavailability to competitors, assume familiarity with concepts like "BCAA ratios" or "fast-absorbing whey."

---

## Section 6: AI Visual Prompting System

> **Tool stack note:** The examples below are tool-agnostic illustrations of the 6-layer method. For actual production, the default stack is defined in SKILL.md Rule 27 and `magnific-skill`: Nano Banana 2 (images), Kling 2.5 (mute b-roll), VEO 3.1 Fast (talking-head with audio), Kling 2.6 (first/last-frame transformations). Default delivery format for paid social is 9:16 1080x1920 (plus 1:1 for Feed) — the 16:9/4K specs in the example below are illustrative only, not defaults. Generation prompts are written in English; only the spoken line is Romanian.

### 6-Layer Prompt Architecture for Animations

**Layer 1 - Base Scene (lighting, environment, scale):**
"Minimalist white background. Soft overhead lighting. Product centered. Isometric perspective. No shadows."

**Layer 2 - Primary Object (the hero, detailed):**
"Smartphone, matte black aluminum, beveled edges, light catching on the frame. Screen shows app interface with soft blue gradient. Centered in frame, 60% of canvas height."

**Layer 3 - Secondary Elements (supporting visuals):**
"3-4 abstract geometric shapes (circle, square, lines) arranged asymmetrically around the phone. Soft glow, 20% opacity. Suggest technology, connectivity, growth. No text."

**Layer 4 - Motion Descriptor (what moves, how, timing):**
"The geometric shapes pulse outward from the phone in concentric ripples. Each ripple takes 0.8 seconds. The screen brightness increases subtly as ripples emit. Loop indefinitely. Start at 0:00, reset at 4:00."

**Layer 5 - Consistency Protocol (frame-to-frame coherence):**
"Maintain the exact same isometric angle across all frames. Lighting direction constant (top-left). Keep object proportions identical. Glow intensity stable. Render 60 frames per second internally; deliver as video at 30 fps for smoothness."

**Layer 6 - Platform & Format Specs (container, safety margins):**
"Output: 16:9 widescreen, 3840x2160 (4K). Safe title area: center 70% of canvas. Assume vertical phone overlay on mobile playback—keep critical elements in middle 50% of horizontal space. Export as .mp4 with H.264 codec, 60 Mbps bitrate."

### Consistency Protocol Details

- **Same object in every frame:** If a phone appears in frame 1, it should be recognizably the same phone in frame 60 (same angle, same details, same wear if applicable).
- **Lighting direction never shifts:** If light hits from top-left in frame 1, maintain that direction throughout.
- **Color palette locked:** Establish 3-5 core colors at the start; use only those throughout (reduces visual noise, increases polish).

### Platform Specs by Distribution Channel

| Platform | Aspect Ratio | Resolution | Safe Area | Duration Limit |
|----------|--------------|-----------|-----------|-----------------|
| TikTok | 9:16 (portrait) | 1080x1920 | Center 80% H | 10 min |
| Instagram Reels | 9:16 (portrait) | 1080x1920 | Center 80% H | 90 sec |
| YouTube Shorts | 9:16 (portrait) | 1080x1920 | Center 80% H | 60 sec |
| Facebook Feed | 16:9 or 1:1 | 1280x720 or 1080x1080 | Full safe | 2 min |
| YouTube Standard | 16:9 | 1920x1080 | Full safe | Unlimited |
| LinkedIn | 16:9 | 1920x1080 | Full safe | 2 min |

### Common Animation Pitfalls to Avoid

1. **Over-animation:** 15 seconds of motion for a 3-second message. Restrain yourself. One key motion per 2-3 seconds of content.
2. **Inconsistent object style:** Switches from isometric to flat design mid-animation. Breaks coherence instantly.
3. **Visual elements competing for attention (too many motion elements at once):** Multiple motion paths that distract from core message. Simplify focus.
4. **Too much detail:** More lines, gradients, and effects ≠ better. Simplicity reads fastest and looks more premium.
5. **Timing is off:** Motion lags the script or happens too fast to register. Test the sync ruthlessly.

---

## Section 7: Modifier Interaction Matrix

Not all combos are equally effective. Here's guidance on strong and weak combinations.

### Production × Format

| Production | Short-Form | Medium | Long-Form |
|-----------|-----------|--------|-----------|
| **UGC Feel** | Excellent (snappy testimonial) | Good (customer journey) | Good (deep testimonial story) |
| **Polished Feel** | Good (premium brand flash) | Excellent (brand storytelling) | Excellent (premium narrative) |
| **AI Animation** | Excellent (quick mechanism reveal) | Excellent (detailed explanation) | Good (risk: too much motion over time) |
| **AI Simple** | Good (icon supports quick hook) | Excellent (subtle support to story) | Moderate (animation fatigue over 90s) |

### Audience × Creative Angle

| Audience | High Emotion | Mechanism-Led | Social Proof Heavy |
|----------|-------------|---------------|-------------------|
| **Young (18-35)** | Excellent (aspiration, relatability) | Good (curiosity) | Moderate (peer proof works, but peer not authority) |
| **Older (50+)** | Moderate (respect values but skeptical of "hype") | Good (clear, technical) | Excellent (credentials, expert proof) |
| **Low Sophistication** | Excellent (emotion doesn't require education) | Good (mechanism but simplified) | Excellent (proof = reassurance) |
| **High Sophistication** | Moderate (they see through generic emotion) | Excellent (differentiation edge) | Good (must be specific proof, not generic) |

---

## Section 8: Quick-Reference Lookup Tables

### Modifier Selection by User Request Pattern

| User Says | Inferred Modifiers | Why |
|-----------|-------------------|-----|
| "Make it feel authentic" | UGC Feel, Medium format, High Emotion | Authenticity = peer, conversational, relatable |
| "This is a premium product" | Polished Feel, Aspirational language, Medium+ format | Premium requires intentionality and room to breathe |
| "Show how it works" | Mechanism-Led, AI Animation optional, Medium format | Mechanism is the message; needs time to land |
| "We need proof" | Social Proof Heavy, Customer testimonials, Short or Medium format | Proof should be front and center |
| "Make it funny/relatable" | Young audience register, High Emotion, Short-form | Humor + aspiration + pace = connection |
| "New product, build awareness" | High Emotion or Mechanism-Led, UGC or AI Simple feel, Short format | Awareness = emotional hook or surprising reveal |
| "Convert skeptics" | Social Proof Heavy + High Production Feel, Medium-long format | Credibility (proof) + polish (authority) |

### Modifier Selection by Product Library Signals

| Signal | Recommended Modifiers | Example |
|--------|----------------------|---------|
| High competitor saturation with UGC | Polished Feel, Mechanism-Led, differentiation angle | Supplements market → show unique mechanism |
| Competitors all polished | UGC Feel, High Emotion, authenticity angle | Premium beauty → creator testimonials for relatability |
| New category (first-mover) | High Emotion + Mechanism-Led, clear education | Niche fitness product → why you need it + how it works |
| High-switching-cost category | Social Proof Heavy, Polished Feel, authority signals | Finance, healthcare → credentials + numbers |
| Trust is low; category is skeptical | Polished Feel, Expert endorsement, high-quality production | Health claims → doctor endorsement + specific proof |

---

## Section 9: Extensibility

### How to Add New Modifiers

1. **Choose a category:** Production styles, Creative angles, Formats, Audience profiles, or a new category entirely
2. **Define when to use and when NOT to use** — Be specific. No "sometimes works."
3. **Write the creative directive** — How does this modifier change the script, visuals, pacing? Be actionable.
4. **Add interaction guidance** — Does this combo well with other modifiers? Conflict with any?
5. **Update the interaction matrix and quick-reference** — Ensure the new modifier is discoverable
6. **Test in production** — Run a test brief with the new modifier; measure performance impact

### Example: Adding "Cinematic" as a Production Style

**Definition:** Shot and edited with cinema-level production, dramatic music, film-quality color grading.

**When to use:** Luxury goods, brand heritage stories, premium positioning.

**When NOT to use:** Fast-paced campaigns, budget constraints, categories that don't reward premium visuals.

**Creative directive:** (as above)

**Interactions:** Pairs well with Long-form format and Polished audience register. Avoid with Short-form (too slow to justify cinematic pacing).

**Add to matrix:** Production × Format table, new row "Cinematic."

---

## Version History

- **v1.0** — Initial build. 9 sections, production style defaults, creative angles, formats, audience modifiers, AI visual prompting.
- **v1.1** — Updated based on feedback. Removed production handbook specs (lighting, gear, music selection—crew's job). Clarified that UGC vs. Polished Feel is about *how the ad feels*, not where you film. Removed hardcoded UGC default; added decision framework for style inference. Renamed styles for clarity. Added Scope Principle.

---

## How to Use This Document

1. **For a new brief:** Read Section 1 (Defaults), then Section 2 (choose production style), Section 3 (choose creative angles). The modifiers you choose become the directive.
2. **To resolve conflicts:** Check Section 7 (Interaction Matrix) or Section 9 (Extensibility).
3. **To look up a request pattern:** Go to Section 8 (Quick-Reference).
4. **To understand the system:** Start with the Design Principle at the top and read Sections 1-3.
5. **To extend the system:** See Section 9.

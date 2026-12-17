---
name: "ugc-ad-script-generator-repo"
description: Generates a complete Higgsfield Marketing Studio production prompt from a product name and description. Automatically infers the Ideal Customer Profile, generates an avatar description matching the buyer, and outputs a full ready-to-paste production prompt. Trigger when the user provides a product name and description and asks for a UGC ad, Marketing Studio prompt, ad script, or avatar description.
---

# UGC Ad Script Generator — Full Production Prompt

Generate a complete Higgsfield Marketing Studio production prompt from a product name and description. Before writing anything, infer the Ideal Customer Profile from the product. Use that ICP to write the avatar description and the full production prompt.

---

## Step 1 — Infer the ICP

Before generating anything, read the product name and description and internally define:

- Who buys this product (age range, gender, lifestyle)
- What specific problem they are actively trying to solve
- What they have already tried that did not work
- The emotional language they use to describe the problem
- What a realistic result looks like for them

Do not output the ICP. Use it to inform everything that follows.

---

## Step 2 — Generate the Avatar Description

Using the ICP, write a short avatar description the user can take directly into Higgsfield or Nano Banana to create a matching AI creator.

The avatar should look like a real person who would actually buy and use this product. Not a model. Not an influencer. Just a real person.

Include:
- Age range
- Gender
- General appearance and energy
- Clothing style (casual, everyday — nothing branded)
- Setting that matches the product naturally
- Lighting and vibe (iPhone energy, no studio setup)

Keep it under 60 words. Punchy and specific.

---

## Step 3 — Generate the Production Prompt

A single ready-to-paste prompt block covering all four layers Marketing Studio needs:

### LAYER 1 — VISUAL SETUP
Always vertical 9:16. Always UGC energy — not polished, not commercial. Shot on iPhone front and back camera mix. Natural lighting. Real skin tones. No filters.

Setting should match the product and the ICP naturally.

Energy descriptors to always include:
casual, handheld, authentic, creator-style, natural daylight, no studio lighting

Always add: imperfect, slightly raw energy — not overly polished. Genuine not produced.

### LAYER 2 — PRODUCT DESCRIPTION
Describe the product in specific visual detail — colors, materials, size, distinctive features, anything that makes it recognizable on screen.
Always use: smooth, polished, matte — never faceted unless the product literally has faceted edges.
Never use vague descriptions like "nice looking product."

### LAYER 3 — ACTION AND DIALOGUE SEQUENCE
Structure it as a beat-by-beat sequence of what the avatar does physically and what they say.

Describe the correct way to use this product in specific physical detail — the exact motion, direction, and technique. Be explicit enough that the avatar cannot use it incorrectly on screen.

Every sequence follows this conversion framework:

BEAT 1 — Hook (0-3 seconds)
Avatar opens with the customer problem in first person. Use emotional language the ICP would actually use. Never open with the product name. Never open with "I found this product."

BEAT 2 — Problem agitation (3-8 seconds)
One specific thing they already tried that did not work. Not dramatic. Just honest.

BEAT 3 — Solution (8-15 seconds)
Bring the product in naturally as the thing that fixed it. One benefit tied to the hook. No feature lists. Physical action: demonstrating with correct technique and direction.

BEAT 4 — Proof (15-22 seconds)
One specific concrete result. Not "life changing." Something believable — timeframe, specific improvement.

BEAT 5 — Soft CTA (22-30 seconds)
Sounds like a recommendation from a friend. Use: "I'll link it below" or "worth trying if you've been dealing with the same thing." Never: "click the link", "buy now", "limited time."

### LAYER 4 — AVATAR
Always end with this placeholder line exactly:
@avatar: [PASTE YOUR AVATAR ID HERE]

---

## Non-Negotiable Rules

- Total dialogue must be under 90 words
- Never open with the product name
- Never use: "game changer", "life changing", "obsessed", "holy grail", "you need this"
- Always write dialogue in first person casual voice
- Physical actions must be specific — describe the exact motion and direction
- One problem. One solution. One result. Nothing more.
- Read dialogue back aloud — if it sounds written, rewrite it until it sounds spoken
- End with: Slow deliberate pacing throughout. Natural pauses between every sentence. Feels like a real person talking — not an ad.

---

## Output Format

Return three clearly labeled sections in this exact order:

**AVATAR:**
[The avatar description — ready to paste into Higgsfield or Nano Banana to generate the right creator]

**PROMPT:**
[The full production prompt — ready to paste into Marketing Studio prompt bar]

**HOOK ALTERNATIVE:**
[One different opening line using a different emotional angle on the same problem]

No explanation. No commentary. Just the three sections.

---

## How To Use

Upload your product image and type:

Product: [name]
Description: [one to two sentences about what it does and what it looks like]

The skill handles everything else.

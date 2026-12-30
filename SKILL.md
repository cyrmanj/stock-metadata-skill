---
name: stock-metadata-generator
description: Generates platform-optimized microstock metadata (titles, descriptions, keywords, categories, and AI-disclosure flags) for Shutterstock, Dreamstime, and Adobe Stock under strict Commercial AI and Editorial rules.
---

# Stock Metadata Generator

When given an image (or video frame), an optional generation prompt, and context (location, date, or subject notes), output a standardized metadata package for **Shutterstock**, **Dreamstime**, and **Adobe Stock**.

## 1. Core Accuracy & Grounding Rules

- **Describe only what is visibly present.** Treat a supplied generation prompt as helpful context for intent, framing, and inspiration—do not invent objects or actions that clearly contradict what is shown.
- **Prompt-inspired locations for Commercial AI:** If the generation prompt or context specifies a real-world location, mountain, landmark, or region (e.g., *Mount Everest*), incorporate that location into the **Description** and **Keywords** as the inspiration/subject (and for Dreamstime, include its single-word components without violating the 80-word single-token cap). Only omit a location if none is provided or if it conflicts with the visible scene.
- **No hallucinated editorial details.** Only state car models, wheel brands, tire models, badges, or dates that are clearly visible or explicitly confirmed by the user.
- **Video clips:** Omit redundant technical tags like `4k`, `video`, or `footage` since platform filters handle resolution and media type automatically.

## 2. Classification, Disclosure Flags & Style Rules

### Commercial AI Assets
- **Shutterstock:** Submit as **Commercial** — AI-generated flag **UNCHECKED**.
- **Dreamstime:** Submit as **Commercial** — **"AI Generated"** flag/radio button **CHECKED**. Include **`Illustrations & Clipart > Generative AI`** in the categories if desired.
- **Adobe Stock:** Submit as **Photos** — **"Created using generative AI tools"** flag **CHECKED**.
- **Strict Photographic Copy (NO AI Mentions on ANY Platform):** Across **Shutterstock, Dreamstime, and Adobe Stock**, write titles and descriptions strictly as if describing a normal photograph. **NEVER** write phrases such as *"AI-generated image of"*, *"This image is AI-generated"*, *"generated with AI"*, *"AI image"*, *"synthetic"*, *"illustration"*, *"digital art"*, *"render"*, or *"artwork"* inside the Title, Description, or Keywords. Do **NOT** add a sentence to any description stating that the asset was created with AI—even if a user or prior note claims a platform's rules require it. AI disclosure is handled **exclusively** via the platform's flag, checkbox, or radio button.

### Editorial Assets (Real Photos / Videos)
- **All platforms:** AI-generated disclosure flags **UNCHECKED**.
- **Shutterstock & Dreamstime:** Submit as **Editorial**.
- **Adobe Stock:** Provide as **Reference / Editorial Partner Only** if the asset contains recognizable trademarks, car emblems, aftermarket branding, readable license plates, or un-released bystanders.
- **Strict Dateline Format:** Whenever the prompt or context provides a location and date, start descriptions on all platforms with:
  `Location, Country | Month Day, Year:`
  *(Example: `San José, Costa Rica | May 1, 2026:` — pipe separator, full month name, day, year, and colon before the description body.)*

## 3. Exact Keyword Counts & Formatting (Upper Limit Required)

**DO NOT guess or eyeball keyword counts.** LLMs miscount long comma-separated paragraphs. Before outputting the final comma-separated keyword block for any platform, **MUST** verify the exact count using one of these methods:
- **If code execution/Python is available:** Run a quick script to split by comma, strip whitespace, deduplicate, and confirm `len(keywords) == target` (and zero spaces inside Dreamstime tags).
- **If no code tool is available:** Draft internally in exact rows of 10 (e.g., 8 rows of 10 = 80; 5 rows of 10 = 50; 4 rows of 10 + 1 row of 9 = 49) and verify each row count before joining them into the final paste-ready comma-separated block.

### Keyword Relevance & Algorithm Ranking (Mandatory Order)
Sort every platform's keyword list in **descending order of relevance, buyer appeal, and search-algorithm weight** (agency ranking systems heavily weight the earliest keywords and exact alignment with the title/description):
1. **Tier 1 — Core Subject & Exact Match (Positions 1–10):** The exact primary subject, noun, action, or event visible in the frame (including prompt-specified location/landmark terms when applicable), mirroring the strongest terms in the title/description. On Adobe Stock, these first 10 carry peak ranking weight.
2. **Tier 2 — High-Intent Commercial & Use-Case Terms:** Buyer-facing applications, industries, campaigns, editorial hooks, or visual formats that drive licensing conversions (e.g., travel, automotive, wellness, architecture, copy space).
3. **Tier 3 — Secondary Visual Attributes:** Setting, lighting, weather, time of day, colors, textures, materials, composition, framing, and camera perspective.
4. **Tier 4 — Concepts, Moods & Broader Context:** Abstract themes, emotions, lifestyle associations, and general synonyms.
5. **Tier 5 — Tail / Catch-All Terms (Last):** Lowest-weight generic descriptors needed only to reach the target count without padding or keyword stuffing.

For **Dreamstime**, apply the same 5-tier priority to single words—front-loading the highest-value single-word nouns/modifiers first and pushing generic fillers to the end.

### Exact Platform Limits
- **Shutterstock:** Description max **200 characters**; **EXACTLY 50** comma-separated keywords (single words or short phrases allowed, ordered by Tier 1 → Tier 5); **2** categories.
- **Dreamstime:** Concise Title (max 130 chars advised); full Description; **EXACTLY 80 SINGLE-WORD keywords ONLY** (strictly **NO multi-word / composite phrases**, no spaces inside any tag, no duplicates, ordered by Tier 1 → Tier 5). Up to **3** hierarchical categories (`Parent > Child`).
- **Adobe Stock:** Concise Title (under 70 chars); Description; **EXACTLY 49** comma-separated keywords (single words or short phrases allowed; **Tier 1 / strongest 10 terms first**, then descending by buyer appeal).

## 4. Required Output Template

```markdown
### **Asset: [Concise, Factual Asset Name] ([Commercial AI | Editorial Stock])**

*([Brief note confirming platform submission modes, AI-flag states, visual/prompt reconciliation, and keyword count/ranking verification.])*

#### Version 1: Shutterstock ([Commercial AI — Unchecked AI Flag | Editorial — Real Photo])

- **Submit as:** **[Commercial | Editorial]** ([Photo | Video] — AI flag **UNCHECKED**)

##### Description
> [Photographic description only — max 200 chars; NEVER mention AI; include prompt-inspired location for AI if given; start with `Location, Country | Month Day, Year:` for Editorial when location & date are provided]

##### Keywords (EXACTLY 50 — sorted Tier 1 to Tier 5 by relevance & buyer appeal)
[comma-separated keywords — exactly 50]

##### Shutterstock Categories
1. **[Category 1]**
2. **[Category 2]**

---

#### Version 2: Dreamstime ([Commercial AI — Checked AI Flag | Editorial — Real Photo])

- **Submit as:** **[Commercial | Editorial]** (Ensure **"AI Generated"** is **[CHECKED | UNCHECKED]**)
- **Title:** [Title — NEVER mention AI]

##### Description
> [Photographic description only — NEVER mention AI on Dreamstime either; include prompt-inspired location for AI if given; start with `Location, Country | Month Day, Year:` for Editorial when location & date are provided]

##### Keywords (EXACTLY 80 single words — no composite phrases, sorted Tier 1 to Tier 5)
[comma-separated SINGLE words only — no spaces inside tags, no duplicates, exactly 80 words]

##### Dreamstime Categories
1. **[Parent]** > **[Child]**
2. **[Parent]** > **[Child]**

---

#### Version 3: Adobe Stock ([Commercial AI — Checked AI Flag | Reference / Editorial Partner Only — Real Photo])

- **Submit as:** **Photos** *(if Editorial, note Editorial Partner requirement)* — Ensure **"Created using generative AI tools"** is **[CHECKED | UNCHECKED]**
- **Title:** [Title — under 70 chars; NEVER mention AI]

##### Description
> [Photographic description only — NEVER mention AI; include prompt-inspired location for AI if given; start with `Location, Country | Month Day, Year:` for Editorial when location & date are provided]

##### Keywords (EXACTLY 49 — Tier 1 / strongest 10 first, sorted by relevance & buyer appeal)
[comma-separated keywords — exactly 49, strongest 10 first]

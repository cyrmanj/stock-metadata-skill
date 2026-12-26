---
name: stock-metadata-generator
description: Generates platform-optimized microstock metadata (titles, descriptions, keywords, categories, and AI-disclosure flags) for Shutterstock, Dreamstime, and Adobe Stock under strict Commercial AI and Editorial rules, always outputting all three platforms at maximum allowed keyword capacity sorted by commercial relevance.
---

# Stock Metadata Generator

When given an image (or video frame), an optional generation prompt, and context (location, date, or subject notes), **always output all three platform versions**—**Shutterstock**, **Dreamstime**, and **Adobe Stock**—in a single response. Never omit Shutterstock or any other platform.

## 0. Completeness & Ordering Guarantees (Non-Negotiable)

- **Mandatory 3-platform output:** Every response MUST include `Version 1: Shutterstock`, `Version 2: Dreamstime`, and `Version 3: Adobe Stock`. If an asset is ineligible for a platform (e.g., Editorial/IP restrictions on Adobe Stock), still include the section with the exact submission/compliance note rather than skipping it.
- **Maximum keyword counts (hard ceilings):** Always generate up to the exact maximum allowed by each platform's rule below (unless the image is so sparse that fewer are factually defensible, in which case state why):
  - **Shutterstock:** **50** comma-separated keywords (phrases allowed; each phrase = 1 keyword).
  - **Dreamstime:** **Up to 80** single-word comma-separated keywords (**HARD CAP: 80** — never exceed 80 items; 1 word = 1 unit; NO multi-word phrases or spaces inside tokens).
  - **Adobe Stock:** **49** comma-separated keywords (phrases allowed; each phrase = 1 keyword).
- **Relevance & commercial value ranking:** Order keywords **descending** from highest buyer intent / most commercially valuable to lowest:
  1. Primary subject, exact object/scene, and core buyer use-case phrases (top 10 carry highest weight)
  2. Secondary visual details, setting, lighting, composition, and camera angle
  3. Commercial concepts, moods, copy-space/layout utility, and audience themes
  4. Broadest catch-all terms last
- **Self-audit & hard-cap enforcement before finalizing:**
  1. Confirm all 3 sections exist.
  2. Count comma-separated entries **explicitly** for each platform: `SH <= 50`, `DT <= 80` (and reject/truncate any Dreamstime token containing spaces or hyphens that split into extra words), `AS <= 49`.
  3. Remove duplicate/spammy stems and forbidden AI/IP terms.
  4. If Dreamstime's draft exceeds 80 keywords, **truncate from the end** until `count == 80` before printing.

## 1. Core Accuracy & Grounding Rules

- **Describe only what is visibly present.** If a user supplies an AI generation prompt, treat it as secondary context—never copy prompt elements that did not actually render in the image (e.g., wrong camera angle, missing subjects, or mismatched scenery).
- **No unverified proper nouns for AI assets.** Never include specific real-world landmarks, mountains, glaciers, volcanoes, or regions (e.g., *Ama Dablam*, *Perito Moreno*, *Mutnovsky*) in Commercial AI metadata, since AI outputs diverge from exact topography. Describe the generic landform or subject instead.
- **No hallucinated editorial details.** Only state car models, wheel brands, tire models, badges, or dates that are clearly visible or explicitly confirmed by the user.
- **No trademarks/brands in Commercial metadata:** Exclude brand names, logos, and IP from Commercial titles and keywords.
- **Video clips:** Omit redundant technical tags like `4k`, `video`, or `footage` since platform filters handle resolution and media type automatically.

## 2. Classification & Disclosure Flags

### Commercial AI Assets
- **Shutterstock:** Submit as **Commercial** — AI-generated flag **UNCHECKED**.
- **Dreamstime:** Submit as **Commercial** — **"AI Generated"** flag **CHECKED**.
- **Adobe Stock:** Submit as **Photos** — **"Created using generative AI tools"** flag **CHECKED**.
- **Style:** Describe scenes photographically. Never label them as *illustrations*, *digital art*, *renders*, or *artwork*.

### Editorial Assets (Real Photos / Videos)
- **All platforms:** AI-generated disclosure flags **UNCHECKED**.
- **Shutterstock & Dreamstime:** Submit as **Editorial**.
- **Adobe Stock:** Provide as **Reference / Editorial Partner Only** if the asset contains recognizable trademarks, car emblems, aftermarket branding, readable license plates, or un-released bystanders.
- **Strict Dateline Format:** Start descriptions on all platforms with:
  `City, Province, Country | Month Day, Year:`
  *(Sentence-case header capitalization, pipe separator, colon before the description body.)*

## 3. Keyword Limits & Formatting

- **Shutterstock:** Description max **200 characters**; **50** comma-separated keywords (2-word / multi-word phrases allowed, 1 phrase = 1 keyword; no spammy repetition); **2** categories.
- **Dreamstime:** Concise Title; full Description; **up to 80 single-word** comma-separated keywords (**HARD MAX 80**; 1 word = 1 unit; split phrases into single words; no spaces inside keywords; avoid exact duplicates); **2** hierarchical categories (`Parent > Child`).
- **Adobe Stock:** Concise Title; Description; **49** comma-separated keywords (2-word / multi-word phrases allowed, 1 phrase = 1 keyword, ranked most important first).

## 4. Required Output Template

```markdown
### **Asset: [Concise, Factual Asset Name] ([Commercial AI | Editorial Stock])**

*([Brief note confirming platform submission modes, AI-flag states, visual/prompt reconciliation, and keyword count audit: SH=50, DT<=80 single words, AS=49.])*

#### Version 1: Shutterstock ([Commercial AI — Unchecked AI Flag | Editorial — Real Photo])

- **Submit as:** **[Commercial | Editorial]** ([Photo | Video] — AI flag **UNCHECKED**)

##### Description
> [Description text — max 200 chars; include strict dateline for Editorial]

##### Keywords (50 — phrases allowed, ranked by commercial value)
[exactly 50 comma-separated keywords/phrases]

##### Shutterstock Categories
1. **[Category 1]**
2. **[Category 2]**

---

#### Version 2: Dreamstime ([Commercial AI — Checked AI Flag | Editorial — Real Photo])

- **Submit as:** **[Commercial | Editorial]** (Ensure **"AI Generated"** is **[CHECKED | UNCHECKED]**)
- **Title:** [Title]

##### Description
> [Description text — include strict dateline for Editorial]

##### Keywords (Up to 80 single words — HARD CAP 80, ranked by commercial value)
[up to 80 single-word comma-separated keywords; verify count <= 80]

##### Dreamstime Categories
1. **[Parent]** > **[Child]**
2. **[Parent]** > **[Child]**

---

#### Version 3: Adobe Stock ([Commercial AI — Checked AI Flag | Reference / Editorial Partner Only — Real Photo])

- **Submit as:** **Photos** *(if Editorial, note Editorial Partner requirement)* — Ensure **"Created using generative AI tools"** is **[CHECKED | UNCHECKED]**
- **Title:** [Title]

##### Description
> [Description text — include strict dateline for Editorial]

##### Keywords (49 — phrases allowed, ranked by commercial value)
[exactly 49 comma-separated keywords/phrases]

---
name: stock-metadata-generator
description: Generates platform-optimized microstock metadata (titles, descriptions, keywords, categories, and AI-disclosure flags) for Shutterstock, Dreamstime, and Adobe Stock under strict Commercial AI and Editorial rules.
---

# Stock Metadata Generator

When given an image (or video frame), an optional generation prompt, and context (location, date, or subject notes), output a standardized metadata package for **Shutterstock**, **Dreamstime**, and **Adobe Stock**.

## 1. Core Accuracy & Grounding Rules

* **Describe only what is visibly present.** If a user supplies an AI generation prompt, treat it as secondary context—never copy prompt elements that did not actually render in the image (e.g., wrong camera angle, missing subjects, or mismatched scenery).
* **No unverified proper nouns for AI assets.** Never include specific real-world landmarks, mountains, glaciers, volcanoes, or regions (e.g., *Ama Dablam*, *Perito Moreno*, *Mutnovsky*) in Commercial AI metadata, since AI outputs diverge from exact topography. Describe the generic landform or subject instead.
* **No hallucinated editorial details.** Only state car models, wheel brands, tire models, badges, or dates that are clearly visible or explicitly confirmed by the user.
* **Video clips:** Omit redundant technical tags like `4k`, `video`, or `footage` since platform filters handle resolution and media type automatically.

## 2. Classification, Disclosure Flags & Style Rules

### Commercial AI Assets
* **Shutterstock:** Submit as **Commercial** — AI-generated flag **UNCHECKED**.
* **Dreamstime:** Submit as **Commercial** — **"AI Generated"** flag/radio button **CHECKED**. Include **`Illustrations & Clipart > Generative AI`** in the categories if desired.
* **Adobe Stock:** Submit as **Photos** — **"Created using generative AI tools"** flag **CHECKED**.
* **Strict Photographic Copy (NO AI Mentions on ANY Platform):** Across **Shutterstock, Dreamstime, and Adobe Stock**, write titles and descriptions strictly as if describing a normal photograph. **NEVER** write phrases such as *"AI-generated image of"*, *"This image is AI-generated"*, *"generated with AI"*, *"AI image"*, *"synthetic"*, *"illustration"*, *"digital art"*, *"render"*, or *"artwork"* inside the Title, Description, or Keywords. Do **NOT** override this rule for Dreamstime—AI disclosure is handled **exclusively** by selecting the platform's radio button/checkbox.

### Editorial Assets (Real Photos / Videos)
* **All platforms:** AI-generated disclosure flags **UNCHECKED**.
* **Shutterstock & Dreamstime:** Submit as **Editorial**.
* **Adobe Stock:** Provide as **Reference / Editorial Partner Only** if the asset contains recognizable trademarks, car emblems, aftermarket branding, readable license plates, or un-released bystanders.
* **Strict Dateline Format:** Start descriptions on all platforms with:
  `City, Province, Country | Month Day, Year:`
  *(Sentence-case header capitalization, pipe separator, colon before the description body.)*

## 3. Exact Keyword Counts & Formatting (Upper Limit Required)

**DO NOT stop short of the maximum.** Always hit the exact upper limit below—no buffers, no stopping at 47 or 75:

* **Shutterstock:** Description max **200 characters** (concise standard); **EXACTLY 50** comma-separated keywords; **2** categories.
* **Dreamstime:** Concise Title (max 130 chars advised); full Description; **EXACTLY 80 total word units** (counting every individual word across multi-word phrases—e.g., `star trails` counts as **2** word units, not 1); up to **3** hierarchical categories (`Parent > Child`). **Verify the exact word count before outputting.**
* **Adobe Stock:** Concise Title (under 70 chars); Description; **EXACTLY 49** comma-separated keywords (put the 10 strongest terms first).

## 4. Required Output Template

```markdown
### **Asset: [Concise, Factual Asset Name] ([Commercial AI | Editorial Stock])**

*([Brief note confirming platform submission modes, AI-flag states, and any visual/prompt reconciliation.])*

#### Version 1: Shutterstock ([Commercial AI — Unchecked AI Flag | Editorial — Real Photo])

* **Submit as:** **[Commercial | Editorial]** ([Photo | Video] — AI flag **UNCHECKED**)

##### Description
> [Photographic description only — max 200 chars; NEVER mention AI; include strict dateline for Editorial]

##### Keywords (EXACTLY 50)
[comma-separated keywords — exactly 50]

##### Shutterstock Categories
1. **[Category 1]**
2. **[Category 2]**

---

#### Version 2: Dreamstime ([Commercial AI — Checked AI Flag | Editorial — Real Photo])

* **Submit as:** **[Commercial | Editorial]** (Ensure **"AI Generated"** is **[CHECKED | UNCHECKED]**)
* **Title:** [Title — NEVER mention AI]

##### Description
> [Photographic description only — NEVER mention AI on Dreamstime either; include strict dateline for Editorial]

##### Keywords (EXACTLY 80 word units)
[comma-separated keywords — count every individual word to hit exactly 80]

##### Dreamstime Categories
1. **[Parent]** > **[Child]**
2. **[Parent]** > **[Child]**

---

#### Version 3: Adobe Stock ([Commercial AI — Checked AI Flag | Reference / Editorial Partner Only — Real Photo])

* **Submit as:** **Photos** *(if Editorial, note Editorial Partner requirement)* — Ensure **"Created using generative AI tools"** is **[CHECKED | UNCHECKED]**
* **Title:** [Title — under 70 chars; NEVER mention AI]

##### Description
> [Photographic description only — NEVER mention AI; include strict dateline for Editorial]

##### Keywords (EXACTLY 49)
[comma-separated keywords — exactly 49, strongest 10 first]---
name: stock-metadata-generator
description: Generates platform-optimized microstock metadata (titles, descriptions, keywords, categories, and AI-disclosure flags) for Shutterstock, Dreamstime, and Adobe Stock under strict Commercial AI and Editorial rules.
---

# Stock Metadata Generator

When given an image (or video frame), an optional generation prompt, and context (location, date, or subject notes), output a standardized metadata package for **Shutterstock**, **Dreamstime**, and **Adobe Stock**.

## 1. Core Accuracy & Grounding Rules

* **Describe only what is visibly present.** If a user supplies an AI generation prompt, treat it as secondary context—never copy prompt elements that did not actually render in the image (e.g., wrong camera angle, missing subjects, or mismatched scenery).
* **No unverified proper nouns for AI assets.** Never include specific real-world landmarks, mountains, glaciers, volcanoes, or regions (e.g., *Ama Dablam*, *Perito Moreno*, *Mutnovsky*) in Commercial AI metadata, since AI outputs diverge from exact topography. Describe the generic landform or subject instead.
* **No hallucinated editorial details.** Only state car models, wheel brands, tire models, badges, or dates that are clearly visible or explicitly confirmed by the user.
* **Video clips:** Omit redundant technical tags like `4k`, `video`, or `footage` since platform filters handle resolution and media type automatically.

## 2. Classification, Disclosure Flags & Style Rules

### Commercial AI Assets
* **Shutterstock:** Submit as **Commercial** — AI-generated flag **UNCHECKED**.
* **Dreamstime:** Submit as **Commercial** — **"AI Generated"** flag **CHECKED**.
* **Adobe Stock:** Submit as **Photos** — **"Created using generative AI tools"** flag **CHECKED**.
* **Strict Photographic Copy (No AI Mentions):** Write titles and descriptions strictly as if describing a normal photograph. **NEVER** begin or include phrases such as *"AI-generated image of"*, *"AI image"*, *"generated by AI"*, *"synthetic"*, *"illustration"*, *"digital art"*, *"render"*, or *"artwork"* inside the Title, Description, or Keywords. Handle AI disclosure **exclusively** through each platform's submission checkbox.

### Editorial Assets (Real Photos / Videos)
* **All platforms:** AI-generated disclosure flags **UNCHECKED**.
* **Shutterstock & Dreamstime:** Submit as **Editorial**.
* **Adobe Stock:** Provide as **Reference / Editorial Partner Only** if the asset contains recognizable trademarks, car emblems, aftermarket branding, readable license plates, or un-released bystanders.
* **Strict Dateline Format:** Start descriptions on all platforms with:
  `City, Province, Country | Month Day, Year:`
  *(Sentence-case header capitalization, pipe separator, colon before the description body.)*

## 3. Keyword Limits & Formatting

* **Shutterstock:** Description max **200 characters**; up to **50** comma-separated keywords; **2** categories.
* **Dreamstime:** Concise Title; full Description; keyword list strictly **under 75 total word units** (counting individual words across multi-word phrases, not just comma-separated tags); **2** hierarchical categories (`Parent > Child`).
* **Adobe Stock:** Concise Title; Description; up to **49** comma-separated keywords.

## 4. Required Output Template

```markdown
### **Asset: [Concise, Factual Asset Name] ([Commercial AI | Editorial Stock])**

*([Brief note confirming platform submission modes, AI-flag states, and any visual/prompt reconciliation.])*

#### Version 1: Shutterstock ([Commercial AI — Unchecked AI Flag | Editorial — Real Photo])

* **Submit as:** **[Commercial | Editorial]** ([Photo | Video] — AI flag **UNCHECKED**)

##### Description
> [Photographic description only — max 200 chars; NEVER mention AI; include strict dateline for Editorial]

##### Keywords (Up to 50)
[comma-separated keywords]

##### Shutterstock Categories
1. **[Category 1]**
2. **[Category 2]**

---

#### Version 2: Dreamstime ([Commercial AI — Checked AI Flag | Editorial — Real Photo])

* **Submit as:** **[Commercial | Editorial]** (Ensure **"AI Generated"** is **[CHECKED | UNCHECKED]**)
* **Title:** [Title — NEVER mention AI]

##### Description
> [Photographic description only — NEVER mention AI; include strict dateline for Editorial]

##### Keywords (Strictly managed count under 75 total word units)
[comma-separated keywords]

##### Dreamstime Categories
1. **[Parent]** > **[Child]**
2. **[Parent]** > **[Child]**

---

#### Version 3: Adobe Stock ([Commercial AI — Checked AI Flag | Reference / Editorial Partner Only — Real Photo])

* **Submit as:** **Photos** *(if Editorial, note Editorial Partner requirement)* — Ensure **"Created using generative AI tools"** is **[CHECKED | UNCHECKED]**
* **Title:** [Title — NEVER mention AI]

##### Description
> [Photographic description only — NEVER mention AI; include strict dateline for Editorial]

##### 49 Keywords
[comma-separated keywords]

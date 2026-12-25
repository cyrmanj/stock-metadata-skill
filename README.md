### `README.md`

```markdown
# Stock Metadata Skill for Claude

A lightweight Claude skill for generating standardized, platform-optimized microstock metadata across **Shutterstock**, **Dreamstime**, and **Adobe Stock**.

## What It Enforces
- **Grounded visual accuracy** (flags mismatches between AI prompts and rendered images; strips unverified place names from AI landscapes).
- **Platform-specific AI disclosure rules** (checked on Adobe Stock & Dreamstime for Commercial AI; unchecked on Shutterstock and all Editorial assets).
- **Strict Editorial datelines** (`City, Province, Country | Month Day, Year:`).
- **Keyword budgets** (Shutterstock ≤ 50, Adobe Stock ≤ 49, Dreamstime < 75 total word units).
- **Clean video tagging** (omits redundant tags like `4k`, `video`, and `footage`).

## Usage
1. Place `SKILL.md` in your Claude skills directory (or attach it to a Claude Project's instructions).
2. Upload an image and provide:
   - **Commercial AI:** Paste the generation prompt (optional) so the skill can reconcile it against the actual image.
   - **Editorial:** Provide the `City, Province, Country`, `Date`, and any confirmed details (e.g., veh

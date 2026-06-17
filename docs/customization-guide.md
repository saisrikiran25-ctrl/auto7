# Customization and Extension Guide

This guide explains how to adapt the **SEO Content Brief Builder** to your specific content operations team, SEO parameters, and brand constraints.

---

## 1. Modifying Content Types

By default, the workflow supports five content types: `blog post`, `landing page`, `comparison page`, `use case page`, and `glossary page`. 

To add new content types (e.g. `whitepaper`, `newsletter`, `case study`):
1. **Update Output Schema**: Open `schemas/seo-content-brief-output-schema.json`. If you enforce validation downstream, add your new content types to the relevant enum properties if applicable.
2. **Update Pre-AI Logic**: Double-click the `Run Deterministic Brief Checks` node in the n8n canvas. Locate the content type validation array in JavaScript and add your values:
   ```javascript
   const allowedTypes = ['blog post', 'landing page', 'comparison page', 'use case page', 'glossary page', 'whitepaper'];
   ```
3. **Update Prompts**: Update the allowed enums lists in `prompts/system-seo-content-brief-analysis.md` so that the model understands the strategic expectations of the new format.

---

## 2. Adjusting Search Intent Categories

If your organization uses a custom SEO framework (e.g., merging `commercial investigation` and `transactional` into `commercial-intent`):
1. **Modify Schema**: Open `schemas/seo-content-brief-output-schema.json`. Update the `search_intent_classification` enum properties to match your terms.
2. **Modify System Prompts**: Open `prompts/system-seo-content-brief-analysis.md`. Under **Search Intent Classification**, change the definitions and output structures.
3. **Modify Post-AI Safeguard**: Locate the `Deterministic Brief Quality Checks` Code node in n8n. Update the intent validation checklist to match your custom terms so that validation does not fail.

---

## 3. Customizing Brand Tone Options

If you have specific brand guidelines (e.g., standardizing on "Energetic & Bold" or "Academic"):
1. **Update Templates**: Open `prompts/user-seo-content-brief-template.md`. You can hardcode your brand voice rules or inject them dynamically from an external spreadsheet.
2. **Update Input Example**: Add your default tone parameters to `schemas/seo-content-brief-input-payload-example.json` as a reference.

---

## 4. Altering Internal Linking Logic

By default, the workflow recommends links selected strictly from the provided linking inventory. If you want to connect a database (e.g., Airtable or PostgreSQL) containing your live sitemap:
1. **Add Fetch Node**: Add an database fetch node in n8n after the Webhook.
2. **Pass to Prompt**: Pass the fetched page list into the `Prep SEO Brief Request` node, mapping it to the `existing_internal_links` array variable.

---

## 5. Adjusting Quality and Signal Thresholds

Pre-AI and post-AI checks use a confidence scoring algorithm implemented inside Code nodes:
1. **Pre-AI Thresholds**: Locate `Validate Signal Strength` node. By default, it evaluates signal strength as a number from `0` to `1`. You can edit the calculation logic in `Run Deterministic Brief Checks` to weigh factors (e.g. require `cta_goal` or fail immediately if absent).
2. **Post-AI Thresholds**: In `Deterministic Brief Quality Checks`, the script flags briefs for human review if they are missing outline sections or have low confidence scores. You can adjust these rules:
   ```javascript
   // Modify threshold to trigger human review if outline has fewer than 4 items
   if (brief.recommended_outline.length < 4) {
       brief.needs_human_review = true;
       brief.review_reason += "Outline is too short. ";
   }
   ```

---

## 6. Swapping LLM Providers

If you want to switch from OpenAI to Anthropic, DeepSeek, or a custom local model:
1. **Central Config**: Double-click `Provider Config` in n8n and update the base URL, endpoint path, and model variables.
2. **HTTP Request Structure**:
   * If switching to a provider that does not use the OpenAI-compatible chat format (e.g. Anthropic Messages API), update the request JSON payload shape inside the `AI: Generate SEO Brief` node.
   * Ensure headers (like api keys or versions) are bound correctly to your new provider.

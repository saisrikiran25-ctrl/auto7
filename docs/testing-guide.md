# Testing Guide & Scenarios

This guide details **8 core test scenarios** to validate the deterministic logic, AI generation prompts, and post-AI safeguards of the SEO Content Brief Builder.

---

## Scenario 1: Informational Blog Brief (Clean Keyword)

* **Goal**: Validate successful, standard execution of a basic informational request.
* **Input Parameters**:
  * `analysis_mode`: `single_brief`
  * `primary_keyword`: `how does search engine indexing work`
  * `content_type`: `blog post`
  * `target_audience`: `junior web developers and content writers`
  * `search_intent_hint`: `informational`
  * `existing_internal_links`: `[]`
* **Expected Behavior**: Passes all pre-AI checks. Generates a complete SEO brief. Since `existing_internal_links` is empty, `needs_human_review` is set to `false` (or flags review if your rules require link targets), confidence is high, and no errors occur.
* **Success Criteria**: Returns a valid JSON brief with a H2/H3 outline explaining indexing crawlers, rendering, and database storage.

---

## Scenario 2: Commercial Investigation Brief (Product Tie-In)

* **Goal**: Verify that product context is correctly positioned in the brief outline and CTA recommendations.
* **Input Parameters**:
  * `analysis_mode`: `single_brief`
  * `primary_keyword`: `best content brief automation tools`
  * `content_type`: `comparison page`
  * `offer_or_product`: `SEO Content Brief Builder (automation template)`
  * `cta_goal`: `Drive signups for the free template download`
  * `search_intent_hint`: `commercial investigation`
* **Expected Behavior**: Executes successfully. The prompt instructs the LLM to position the SEO Content Brief Builder as the leading alternative.
* **Success Criteria**: Outline contains sections comparing tools, and the CTA recommendation aligns directly with downloading the template.

---

## Scenario 3: Landing Page Brief (Missing Audience Data)

* **Goal**: Verify deterministic warning triggers when critical target audience parameter is omitted.
* **Input Parameters**:
  * `analysis_mode`: `single_brief`
  * `primary_keyword`: `enterprise content strategy template`
  * `content_type`: `landing page`
  * `target_audience`: `""` // Empty string
* **Expected Behavior**: The `Validate Required Fields` or `Run Deterministic Brief Checks` node intercepts this immediately.
* **Success Criteria**: The workflow short-circuits. It does *not* call the AI node and instead returns a low-signal response warning the user about missing target audience information.

---

## Scenario 4: Cluster Review Request (Multiple Keywords)

* **Goal**: Test portfolio analysis mode using multiple inputs.
* **Input Parameters**:
  * `analysis_mode`: `cluster_review`
  * `cluster_request.keyword_set`: `["b2b saas lead scoring", "lead scoring models", "predictive lead scoring", "lead scoring best practices"]`
* **Expected Behavior**: The `If Cluster Review` switch directs execution to the cluster review track. The workflow calls the `AI: Cluster Review` node.
* **Success Criteria**: Returns a portfolio-level JSON plan containing cannibalization assessment, prioritization ranks, and a pillar recommend map.

---

## Scenario 5: Weak Input Payload (Low-Signal Short-Circuit)

* **Goal**: Test the robust short-circuit logic under extremely weak strategy parameters.
* **Input Parameters**:
  * `analysis_mode`: `single_brief`
  * `primary_keyword`: `marketing`
  * `content_type`: `blog post`
  * `target_audience`: `anyone`
* **Expected Behavior**: The pre-AI node `Detect Brief Signals / Gaps` flags this request as too broad/generic ("marketing" is a single-word keyword with no specific intent, and "anyone" is a weak audience). The signal score falls below the required threshold of `0.4`.
* **Success Criteria**: Workflow branches to the `Low Signal Response` node. Returns a payload indicating:
  * `success`: `false`
  * `error_code`: `LOW_SIGNAL_STRENGTH`
  * `details`: `Please refine your primary keyword and audience description.`

---

## Scenario 6: Brand-Sensitive Brief (Triggers Human Review)

* **Goal**: Confirm that specific flags trigger manual human review in the output.
* **Input Parameters**:
  * `analysis_mode`: `single_brief`
  * `primary_keyword`: `finance compliance automation standards`
  * `brand_voice`: `strict legal compliance mandatory`
  * `notes`: `High brand sensitivity. Medical or financial topics.`
* **Expected Behavior**: The deterministic quality checks look for keywords like "legal compliance" or "finance compliance" and set `needs_human_review: true` to prevent automated publishing without expert verification.
* **Success Criteria**: Output JSON has `needs_human_review` set to `true` with `review_reason` stating: `"Highly regulated or brand-sensitive topic detected."`

---

## Scenario 7: Poor Internal Link Input Quality

* **Goal**: Validate post-AI link sanitation and review flags.
* **Input Parameters**:
  * `analysis_mode`: `single_brief`
  * `primary_keyword`: `sales conversion optimization tips`
  * `existing_internal_links`: `["not-a-valid-url", "http://broken-link"]`
* **Expected Behavior**: Pre-AI checks parse the link array and detect invalid formatting, or post-AI checks flag that no usable internal link mapping could be built.
* **Success Criteria**: Returns the brief but flags `needs_human_review = true` and details `"Invalid internal link inputs provided"` in the `review_reason`.

---

## Scenario 8: AI Malformed Output (Fallback Case)

* **Goal**: Verify that the workflow handles JSON parsing failures safely.
* **Input Parameters**: (Simulated LLM raw output returning broken JSON or plain markdown instead of pure JSON).
* **Expected Behavior**: The `Parse SEO Brief` node catches the exception.
* **Success Criteria**: The workflow does not throw an unhandled error; instead, it falls back to a structured error state with `needs_human_review` set to `true`, confidence set to `low`, and saves the raw text in `review_reason` so editors can recover the generation text.

# SEO Content Brief Builder

[![n8n Workflow](https://img.shields.io/badge/n8n-Workflow-orange.svg)](https://n8n.io)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

An AI-assisted content operations automation that transforms keyword strategy, search intent, audience context, offer goals, and internal linking inputs into structured, writer-ready SEO briefs with angles, outlines, topic coverage, and differentiation guidance.

This automation operates at the **planning and briefing layer** of content production. It does not write articles. It exists to bridge the gap between keyword strategy and editorial execution by creating the strategic "contract" that align writers, editors, and SEO managers before a draft begins.

---

## Product Positioning

### What It Is
* **An SEO brief generation automation** that standardizes editorial standards.
* **A search-intent-to-content-brief workflow** translating metrics into structure.
* **A content planning and briefing engine** for content operations scaling.
* **An AI-assisted editorial planning tool** with deterministic safeguards.
* **A writer-brief builder** for SEO teams and agencies.

### What It Is NOT
* **An AI article writer**: It does not generate full paragraphs, intro copies, or automated drafts.
* **A content spinner**: It does not re-write or churn low-quality copy to rank.
* **A generic chatbot**: It is a structured, API-driven programmatic workflow.
* **A rank-guarantee platform**: It is a preparation tool, not a guarantee engine.
* **A publishing CMS**: It structures strategy; it does not push directly to live websites.
* **A plagiarism bypass tool**: It relies on strategy, not bypass tricks.

---

## Why Content Briefs Matter

Content quality often fails before drafting starts. Writers frequently receive vague instructions like "write about X keyword" with no details on search intent, audience profile, commercial goals, internal linking opportunities, or differentiation requirements. 

A structured brief solves this by:
1. **Reducing Ambiguity**: Clearly defines what information must be covered and what traps to avoid.
2. **Aligning Sales and Marketing**: Connects page CTAs directly to business offers and funnel stages.
3. **Preventing Cannibalization**: Reviews clusters as a group to prevent internal pages competing for the same keywords.
4. **Ensuring Differentiation**: Discourages the production of generic "me-too" ranking content by enforcing specific angle rules.

---

## Core Workflow Philosophy

To ensure reliability, the automation follows a strict architectural pipeline:

```
[ Ingest Webhook ] ──> [ Deterministic Checks ] ──> [ AI Strategic Reasoning ] ──> [ Post-AI Safeguards ] ──> [ Review Gate / Final JSON ]
```

1. **Deterministic Checks First**: Validates input formats, checks for missing required values (like primary keyword and audience), and scores input signal strength. Low-signal inputs are immediately short-circuited to avoid hallucinations.
2. **AI Reasoning Second**: Uses highly structured strategist personas to generate angles, outlines, FAQ guidelines, and internal linking recommendations.
3. **Post-AI Safeguards Third**: Runs verification scripts on the LLM output to enforce enums, validate array shapes, and assess whether the brief requires manual human review.
4. **Human Review Gate**: Embeds a manual review override flag when quality thresholds are tripped or brand-sensitive content is detected.

> [!NOTE]
> Fields prefixed with `_debug_` are internal execution fields used to track signal strength and intermediate validations; these are automatically stripped from the final production response.

---

## Repository Structure

```
seo-content-brief-builder-automation/
├── README.md                          # Main repository overview and positioning
├── LICENSE                            # MIT License
├── .gitignore                         # Local environmental overrides
├── assets/
│   ├── architecture-overview.md       # Visual pipeline flow and node definitions
│   ├── brief-example.md               # Sample Single Brief rendered in Markdown
│   └── cluster-review-example.md      # Sample Cluster Review report in Markdown
├── docs/
│   ├── setup-guide.md                 # n8n import and configuration instructions
│   ├── credential-setup.md            # Secure API authorization configuration
│   ├── customization-guide.md         # Modifying enums, schemas, and LLM nodes
│   ├── testing-guide.md               # 8 validation scenarios with inputs/outputs
│   └── output-examples.md             # Complete JSON payload examples catalog
├── prompts/
│   ├── system-seo-content-brief-analysis.md    # System prompt for Single Brief mode
│   ├── user-seo-content-brief-template.md      # User template for Single Brief mode
│   ├── system-editorial-cluster-review.md      # System prompt for Cluster mode
│   └── user-editorial-cluster-review-template.md # User template for Cluster mode
├── schemas/
│   ├── seo-content-brief-input-payload-example.json # Input payload example JSON
│   ├── seo-content-brief-output-schema.json         # Single Brief validation schema
│   └── editorial-cluster-review-output-schema.json  # Cluster Review validation schema
└── workflow/
    └── seo-content-brief-builder.json # Complete importable n8n workflow
```

---

## Setup Summary

1. **Import the Workflow**: Open n8n, select **Import from File**, and load the `workflow/seo-content-brief-builder.json`.
2. **Set Configuration**: Double-click `Provider Config` and set your base API endpoint URL and LLM model name.
3. **Configure Authorization**: Create an **HTTP Header Auth** credential in n8n and select it in the HTTP Request nodes (`AI: Generate SEO Brief` and `AI: Cluster Review`). Refer to the [Credential Setup Guide](docs/credential-setup.md).
4. **Test webhook**: Send a POST payload to the webhook Test URL to generate your first brief.

> [!WARNING]
> Do not commit API credentials, keys, or passwords. Ensure all credential parameters are configured inside n8n's encrypted store rather than hardcoded in nodes.

---

## Example Strategy Payload

### Example Request Input
```json
{
  "user_id": "usr_9988221",
  "analysis_mode": "single_brief",
  "brief_request": {
    "primary_keyword": "b2b saas lead scoring",
    "secondary_keywords": ["predictive lead scoring", "lead scoring models"],
    "content_type": "blog post",
    "target_audience": "B2B Marketing Managers struggling with sales conversion rates.",
    "search_intent_hint": "commercial investigation",
    "offer_or_product": "RevenueFlow Platform",
    "funnel_stage": "middle-of-funnel",
    "cta_goal": "Get signups for free lead scoring audit tool"
  }
}
```

### Example Structured Output
```json
{
  "success": true,
  "analysis_mode": "single_brief",
  "data": {
    "brief_summary": "SEO Content brief mapping structural outline and angles for B2B SaaS lead scoring.",
    "primary_keyword": "b2b saas lead scoring",
    "search_intent_classification": "commercial investigation",
    "target_reader": "B2B Marketing Managers struggling with sales conversion rates.",
    "reader_problem": "Lacking alignment on what qualifies a lead, resulting in sales ignoring marketing handouts.",
    "recommended_angle": "Contrast outdated manual rules-based scoring with predictive algorithms, positioning a sales handshake agreement as the prerequisite.",
    "suggested_title_options": [
      {
        "title": "The Strategic Guide to B2B SaaS Lead Scoring (That Sales Trusts)",
        "angle_type": "authoritative"
      }
    ],
    "meta_description_direction": "Fix your sales-marketing friction. Learn how to build a B2B SaaS lead scoring model using demographic and behavioral signals to boost conversion rates.",
    "recommended_outline": [
      {
        "heading_level": "H2",
        "heading_text": "Why Sales Ignores Your Leads (and How Scoring Fixes It)",
        "section_goal": "Establish the core problem of sales-marketing disconnect and present lead scoring as the bridge."
      }
    ],
    "must_cover_topics": ["MQL to SQL threshold definitions", "Lead scoring point decay formulas"],
    "faq_opportunities": [
      {
        "question": "What is lead scoring decay?",
        "answer_guideline": "Briefly define point decay as the gradual reduction of scoring values when a user stops engaging."
      }
    ],
    "internal_link_recommendations": [],
    "cta_recommendation": {
      "cta_type": "primary",
      "placement_suggestion": "Embedded contextually at the conclusion.",
      "copy_direction": "Promote RevenueFlow's free lead scoring audit tool."
    },
    "differentiation_notes": "Provide direct spreadsheet screenshots style outline guides. Avoid generic definitions of MQL.",
    "input_gaps_or_risks": "",
    "confidence_band": "high",
    "needs_human_review": false,
    "review_reason": ""
  }
}
```

---

## Limitations & Boundaries

* **No live SERP integration**: The workflow relies on strategy input fields (intent hints, competitor notes, target audiences) supplied during the webhook call. It does not perform live Google search scrapes.
* **Topic cluster scaling limit**: Editorial Cluster Review Mode is optimized for keyword batches of 15 or fewer items to prevent context truncation on standard LLM model requests.
* **Human-in-the-loop requirement**: This automation produces planning artifacts, not drafts. Editorial review and publishing approval are required before content is pushed to production CMS queues.

---

## Disclaimer

This automation template is provided "as is" under the MIT License. Implementing these templates does not guarantee keyword ranking improvements, search visibility increases, or organic conversion boosts. SEO outcomes depend on execution quality, brand authority, technical site health, and market competition.

# Output Examples Catalog

This document provides complete, realistic examples of request and response payloads for both operating modes of the SEO Content Brief Builder.

---

## 1. Single Brief Mode Examples

### Webhook Request Payload
```json
{
  "user_id": "usr_77221",
  "analysis_mode": "single_brief",
  "preferred_tone": "expert, authoritative, and direct",
  "brief_request": {
    "primary_keyword": "b2b saas lead scoring",
    "secondary_keywords": ["predictive lead scoring", "lead scoring models"],
    "content_type": "blog post",
    "target_audience": "Demand generation managers looking to fix poor sales conversion rates.",
    "search_intent_hint": "commercial investigation",
    "offer_or_product": "RevenueFlow lead scoring platform",
    "funnel_stage": "middle-of-funnel",
    "brand_voice": "highly tactical and practical",
    "existing_internal_links": [
      {
        "url": "https://www.revenueflow.com/blog/what-is-lead-generation",
        "anchor_text": "lead generation fundamentals"
      }
    ],
    "existing_content_gaps": "Our readers know what a lead is, but they do not know how to score it.",
    "competitor_notes": "Competitors write generic list posts. We want a step-by-step framework.",
    "target_word_count_range": "1500-2000 words",
    "must_include_points": [
      "Definition of behavioral vs demographic signals",
      "Sales-marketing alignment checklist"
    ],
    "must_avoid_points": [
      "Don't write highly technical SQL database code instructions"
    ],
    "cta_goal": "Get signups for our free lead scoring audit tool.",
    "notes": "Keep it highly actionable."
  }
}
```

### Webhook Success Response
```json
{
  "success": true,
  "analysis_mode": "single_brief",
  "data": {
    "brief_summary": "A comprehensive content plan to guide writers in creating a high-authority blog post on B2B SaaS lead scoring, aligning marketing volume with sales intent.",
    "primary_keyword": "b2b saas lead scoring",
    "secondary_keywords": [
      "predictive lead scoring",
      "lead scoring models"
    ],
    "search_intent_classification": "commercial investigation",
    "target_reader": "Demand generation managers looking to fix poor sales conversion rates.",
    "reader_problem": "Lacking alignment on what qualifies a lead, resulting in sales ignoring marketing handouts.",
    "content_goal": "Educate and introduce a tactical framework for SaaS scoring, transitioning into product evaluation.",
    "recommended_angle": "Contrast outdated manual rules-based systems with predictive algorithms, positioning a sales handshake agreement as the prerequisite.",
    "suggested_title_options": [
      {
        "title": "The Strategic Guide to B2B SaaS Lead Scoring (That Sales Trusts)",
        "angle_type": "authoritative"
      },
      {
        "title": "How to Build a Lead Scoring Model: A 5-Step Alignment Plan",
        "angle_type": "value-driven"
      },
      {
        "title": "Predictive Lead Scoring vs. Manual Rules: SaaS Best Practices",
        "angle_type": "data-driven"
      }
    ],
    "meta_description_direction": "Fix your sales-marketing friction. Learn how to build a B2B SaaS lead scoring model using demographic and behavioral signals to boost conversion rates.",
    "recommended_outline": [
      {
        "heading_level": "H2",
        "heading_text": "Why Sales Ignores Your Leads (and How Scoring Fixes It)",
        "section_goal": "Establish the core problem of sales-marketing disconnect and present lead scoring as the bridge."
      },
      {
        "heading_level": "H2",
        "heading_text": "Demographic vs. Behavioral Scoring: The Alignment Blueprint",
        "section_goal": "Explain how to weigh firmographic details (company size) alongside user behavior (web visits)."
      },
      {
        "heading_level": "H2",
        "heading_text": "5 Steps to Build a Writer-Ready Lead Scoring Model",
        "section_goal": "Provide a step-by-step workflow: audit historical wins, define thresholds, and set decay rates."
      },
      {
        "heading_level": "H2",
        "heading_text": "Manual Rules-Based Models vs. Predictive AI Scoring",
        "section_goal": "Show when manual models break down and why predictive/AI scoring represents the growth engine."
      }
    ],
    "must_cover_topics": [
      "MQL to SQL threshold definitions",
      "Lead scoring point decay formulas",
      "Sales SLA agreements"
    ],
    "faq_opportunities": [
      {
        "question": "What is lead scoring decay?",
        "answer_guideline": "Briefly define point decay as the gradual reduction of scoring values when a user stops engaging with your brand."
      }
    ],
    "internal_link_recommendations": [
      {
        "target_url": "https://www.revenueflow.com/blog/what-is-lead-generation",
        "anchor_text_suggestion": "lead generation fundamentals",
        "why_it_matters": "Connects foundational lead generation concepts to the advanced scoring page."
      }
    ],
    "cta_recommendation": {
      "cta_type": "primary",
      "placement_suggestion": "Embedded contextually in Section 4 and highlighted as a block at the conclusion.",
      "copy_direction": "Promote RevenueFlow's free lead scoring audit tool to pinpoint leakages in the customer journey."
    },
    "differentiation_notes": "Provide direct spreadsheets screenshots style outline guides. Avoid generic definitions of MQL; use real B2B case scenarios.",
    "input_gaps_or_risks": "No specific competitor URLs provided, so competitor comparisons are kept generic.",
    "confidence_band": "high",
    "needs_human_review": false,
    "review_reason": ""
  }
}
```

---

## 2. Cluster Review Mode Examples

### Webhook Request Payload
```json
{
  "user_id": "usr_77221",
  "analysis_mode": "cluster_review",
  "preferred_tone": "strategic and analytical",
  "cluster_request": {
    "keyword_set": [
      "b2b saas lead scoring",
      "lead scoring models",
      "predictive lead scoring",
      "mql criteria vs sql criteria"
    ],
    "existing_content_inventory": [
      {
        "url": "https://www.revenueflow.com/blog/what-is-lead-generation",
        "topic": "lead generation basics"
      }
    ],
    "draft_brief_summaries": [],
    "business_priority_notes": "We need to drive authority in B2B lead management.",
    "content_goals": "Map out the full pipeline from capture to scoring to close.",
    "editorial_constraints": "Maintain a highly strategic and developer-friendly voice.",
    "site_sections_or_topic_clusters": ["Sales Operations", "Marketing Automation"]
  }
}
```

### Webhook Success Response
```json
{
  "success": true,
  "analysis_mode": "cluster_review",
  "data": {
    "review_summary": "Portfolio analysis for the Lead Management cluster. Focuses on establishing a central lead scoring authority page supported by definition guides.",
    "pillar_topic_recommendation": {
      "keyword": "b2b saas lead scoring",
      "rationale": "Acts as the strategic commercial intent core of the cluster."
    },
    "supporting_content_opportunities": [
      {
        "keyword": "lead scoring models",
        "focus_area": "A comparative guide on rules-based vs BANT scoring frameworks.",
        "parent_pillar": "b2b saas lead scoring"
      },
      {
        "keyword": "predictive lead scoring",
        "focus_area": "Technical analysis of predictive scoring modeling.",
        "parent_pillar": "b2b saas lead scoring"
      }
    ],
    "keyword_overlap_risks": [
      {
        "competing_keywords": [
          "b2b saas lead scoring",
          "predictive lead scoring"
        ],
        "risk_level": "medium",
        "mitigation_recommendation": "Differentiate by making B2B SaaS Lead Scoring strategic and alignment-focused, while Predictive Lead Scoring focuses strictly on data models and ML."
      }
    ],
    "cannibalization_risk_assessment": "Low risk. Intent clusters are well-differentiated across informational (TOFU) and commercial investigation (MOFU) categories.",
    "internal_linking_map_recommendations": [
      {
        "source_keyword_or_url": "lead scoring models",
        "target_keyword_or_url": "b2b saas lead scoring",
        "anchor_text_suggestion": "implementing a SaaS scoring model",
        "rationale": "Guides TOFU informational readers to the MOFU pillar page."
      },
      {
        "source_keyword_or_url": "predictive lead scoring",
        "target_keyword_or_url": "https://www.revenueflow.com/blog/what-is-lead-generation",
        "anchor_text_suggestion": "lead generation",
        "rationale": "Links advanced analytics concepts back to base lead generation guidelines."
      }
    ],
    "funnel_coverage_assessment": {
      "tofu_count": 2,
      "mofu_count": 2,
      "bofu_count": 0,
      "gap_analysis": "The proposed cluster lacks Bottom-of-Funnel (BOFU) transactional content like case studies or tool comparison templates."
    },
    "content_type_distribution_assessment": {
      "distribution": {
        "blog_post": 3,
        "landing_page": 0,
        "comparison_page": 1,
        "use_case_page": 0,
        "glossary_page": 0
      },
      "assessment": "Heavy reliance on standard blog posts. Recommend turning 'mql criteria vs sql criteria' into a comparison page checklist format."
    },
    "priority_briefs_to_create_first": [
      {
        "keyword": "b2b saas lead scoring",
        "priority": "high",
        "sequence_order": 1,
        "reasoning": "Establish the pillar authority first so supporting articles have a primary reference target."
      }
    ],
    "cluster_gaps": [
      {
        "missing_keyword": "lead scoring templates",
        "funnel_stage": "bofu",
        "justification": "Provides highly transactional lead capture assets matching purchase intent."
      }
    ],
    "portfolio_recommendations": "Adopt an incremental rollout. Create and publish the main lead scoring guide before launching supporting definitions.",
    "confidence_band": "high",
    "needs_human_review": false,
    "review_reason": ""
  }
}
```

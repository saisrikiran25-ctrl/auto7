# System Architecture Overview

The **SEO Content Brief Builder** is designed as a structured, deterministic-first business automation. It relies on a staged architecture that guarantees input hygiene, leverages AI for creative synthesis, runs post-generation validation, and enforces a human-in-the-loop editorial review gate before down-stream publication or writer hand-off.

---

## Staged Architecture Philosophy

Our design follows four core operating principles:

```mermaid
graph TD
    A[1. Ingestion & Normalization] --> B[2. Deterministic Pre-AI Validation]
    B --> C{Signal Strength Check}
    C -- High Signal --> D[3. AI Synthesis & Reasoning]
    C -- Low Signal --> E[Short-Circuit Low Signal Response]
    D --> F[4. Post-AI Safeguards & Quality Checks]
    F --> G{Requires Human Review?}
    G -- Yes --> H[Flags for Manual Review]
    G -- No --> I[Standard Production Queue]
    H --> J[5. Final Clean Response]
    I --> J
    E --> J
```

### 1. Deterministic Checks First (Input Validation)
Before any expensive API calls are made to an LLM provider:
* **Payload Normalization**: Normalizes inputs (strips whitespace, sets defaults, standardizes content types).
* **Missing Field Check**: Checks for critical strategist fields like `primary_keyword` and `target_audience`.
* **Strategy Signal Strength Calculation**: Evaluates the depth of the request parameters (e.g. checks if a CTA is present, internal links are provided, and differentiation parameters are detailed). If signal strength is insufficient, it immediately short-circuits to a helpful low-signal warning payload rather than generating a hallucinated brief.

### 2. AI Reasoning Second (Structured Synthesis)
Once input quality is assured, the workflow calls the LLM using:
* **Strict persona prompts**: Framing the LLM as a *Content Brief Strategist* (not an article writer).
* **Prohibition boundaries**: Outlining hard guardrails against writing drafts, hallucinating site pages, or promising page ranks.
* **Structured schemas**: Forcing the LLM to output structured JSON matching the output schemas.

### 3. Post-Processing Validations Third (Quality Safeguards)
After the LLM completes generation:
* **Payload Parsing**: Evaluates returned JSON integrity.
* **Structural Enforcement**: Ensures nested objects (e.g., outline headings, internal link mappings) are structured arrays rather than plain text.
* **Value Constraint Verification**: Validates enums (e.g., search intent matches allowed options).
* **Human Review Triggering**: Sets flags for manual review if confidence is low, or if the input had minor gaps (e.g., missing specific CTA target).

### 4. Human Review Gate at the End
* The final output provides a `needs_human_review` boolean and a `review_reason` string.
* By design, the workflow encourages content operations teams to review and edit briefs in an approval dashboard before passing them to the content drafting queue.
* Internal `_debug_` tracking objects are stripped from the final JSON payload to ensure a clean, production-ready final output.

---

## Staged n8n Node Sequence

The workflow is implemented in **n8n** as a single-entry pipeline executing 19 distinct nodes:

```mermaid
flowchart LR
    Webhook([1. Webhook]) --> Config[2. Provider Config]
    Config --> Normalize[3. Normalize Brief Input]
    Normalize --> Validate[4. Validate Required Fields]
    Validate --> RunChecks[5. Run Deterministic Brief Checks]
    RunChecks --> DetectSignals[6. Detect Brief Signals / Gaps]
    DetectSignals --> ValidateSignal[7. Validate Signal Strength]
    ValidateSignal --> IfValidSignal{8. If Valid Signal?}
    
    IfValidSignal -- No --> LowSignal[9. Low Signal Response]
    IfValidSignal -- Yes --> PrepBrief[10. Prep SEO Brief Request]
    
    PrepBrief --> AIGenerate[11. AI: Generate SEO Brief]
    AIGenerate --> ParseBrief[12. Parse SEO Brief]
    ParseBrief --> QualityChecks[13. Deterministic Brief Quality Checks]
    QualityChecks --> ReviewOverride[14. Human Review Override]
    
    ReviewOverride --> IfCluster{15. If Cluster Review?}
    IfCluster -- Yes --> PrepCluster[16. Prep Cluster Review]
    PrepCluster --> AICluster[17. AI: Cluster Review]
    AICluster --> ParseCluster[18. Parse Cluster Review]
    ParseCluster --> FinalResp[19. Final Response]
    
    IfCluster -- No --> FinalResp
    LowSignal --> FinalResp
```

---

## Operating Modes

The automation supports two distinct operating modes, determined by the `analysis_mode` property of the input payload:

### Mode 1: Single Brief Mode (`analysis_mode = "single_brief"`)
Takes a single strategic request and maps it to a single, writer-ready SEO brief artifact. This is optimal for scaling standard brief creation for individual pages, ensuring that keyword, outline, link, and CTA inputs are structured consistently before writing starts.

### Mode 2: Editorial Cluster Review Mode (`analysis_mode = "cluster_review"`)
Analyzes multiple content requests or brief outputs at a portfolio-level. It maps relationships, highlights cannibalization risks, identifies gaps in topical authority, suggests internal linking maps, and scores content creation priority. This mode acts as a portfolio strategic planner to prevent content silos.

# Setup and Import Guide

This guide explains how to import, configure, and execute the **SEO Content Brief Builder** workflow in n8n.

---

## Prerequisites

Before beginning, ensure you have:
1. A running instance of **n8n** (Cloud, Self-Hosted, or Desktop version 1.0+).
2. API credentials for your chosen LLM provider (such as OpenAI, Anthropic, or an OpenAI-compatible proxy gateway).
3. A client tool (like Postman, Insomnia, or `curl`) to send test HTTP requests to the webhook.

---

## Step 1: Import the Workflow

1. Open your n8n editor interface.
2. In the top-right corner, click on the **options icon (three dots)** or the main menu and select **Import from File**.
3. Select the `seo-content-brief-builder.json` file located in the `workflow/` directory of this repository.
4. Click **Import** to load the nodes into your canvas.

---

## Step 2: Configure Webhook Trigger

The workflow starts with a **Webhook** node labeled `Webhook`:
1. Double-click the webhook node to inspect its settings.
2. Under **HTTP Method**, keep it set to `POST`.
3. Under **Path**, it defaults to `seo-content-brief-builder`.
4. Note the URLs shown in the webhook configuration panel:
   * **Test URL**: Use this during active testing and debugging. It keeps execution logs in the n8n execution history database.
   * **Production URL**: Use this when publishing the workflow for live automation.

---

## Step 3: Set Provider Config

The `Provider Config` node (Edit Fields node) acts as a centralized configuration panel for the LLM API call:
1. Double-click the `Provider Config` node.
2. Update the following parameters to match your selected LLM service:
   * `llm_provider_url`: The API endpoint URL (e.g., `https://api.openai.com/v1/chat/completions` or `https://api.anthropic.com/v1/messages`).
   * `llm_model`: The model identifier (e.g., `gpt-4o`, `claude-3-5-sonnet-20240620`).
   * `temperature`: Set to `0.3` (default) for consistent, strategic structuring. Increase to `0.5` if you prefer more varied editorial angles.
   * `max_tokens`: Set to `4000` (default) to ensure full JSON briefs are not truncated.

---

## Step 4: Configure Credentials

API authorization is handled via n8n's credential store to avoid hardcoding secrets:
1. Double-click the `AI: Generate SEO Brief` node.
2. Select **Authentication** (typically Header Auth or Custom API Key authentication).
3. Refer to the [Credential Setup Guide](credential-setup.md) for step-by-step credentials binding instructions.

---

## Step 5: Test the Workflow

To verify the installation:
1. In the n8n editor, click **Listen for Test Event** at the bottom of the webhook configuration panel.
2. Send a test `POST` request to the webhook **Test URL** using the payload from [seo-content-brief-input-payload-example.json](../schemas/seo-content-brief-input-payload-example.json).
3. Example using `curl`:
   ```bash
   curl -X POST https://your-n8n-instance.com/webhook-test/seo-content-brief-builder \
     -H "Content-Type: application/json" \
     -d @schemas/seo-content-brief-input-payload-example.json
   ```
4. Verify that the execution completes successfully and outputs the expected response.

---

## Step 6: Interpret the Response

The workflow returns structured JSON matching the output schemas:
* **Single Brief Mode**: If input validation passes and `analysis_mode` is `single_brief`, the returned JSON contains the full content strategy blueprint (outline, target audience, intent classification, internal linking mapping).
* **Cluster Mode**: If `analysis_mode` is `cluster_review`, the returned JSON contains portfolio relationships, cannibalization risk scoring, and a prioritization roadmap.
* **Low Signal Short-Circuit**: If required inputs are missing, the response code will return standard warnings detailing what strategy inputs need strengthening.

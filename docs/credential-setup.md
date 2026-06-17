# Credential Configuration Guide

This guide explains how to secure your LLM API credentials within n8n. **No API keys or sensitive authorization parameters are hardcoded in the workflow JSON.**

---

## Security Best Practices

> [!WARNING]
> Never hardcode API keys, tokens, or passwords directly into n8n nodes, node descriptions, or settings. When exporting workflow JSON, hardcoded parameters are stored in plain text and can be easily leaked to public git repositories. Always use n8n credentials bindings.

---

## Step 1: Create an HTTP Header Auth Credential

Since the workflow utilizes standard HTTP Request nodes (`AI: Generate SEO Brief` and `AI: Cluster Review`) to communicate with LLM endpoints, authorization is bound via an **HTTP Header Auth** credential:

1. In n8n, navigate to **Credentials** in the left sidebar.
2. Click **Add Credential** in the top-right corner.
3. Search for **Header Auth** and select it.
4. Name the credential logically (e.g. `LLM API Provider Credentials`).
5. Configure the authentication header fields:
   * **Name**: The authorization header name. For most providers (OpenAI, DeepSeek, etc.), this is `Authorization`. For Anthropic, it is `x-api-key`.
   * **Value**: Your API key.
     * For OpenAI/compatible providers: `Bearer sk-proj-YOUR-KEY`
     * For Anthropic: `YOUR-KEY`
6. Click **Save** to encrypt and store the credentials in n8n's database.

---

## Step 2: Bind the Credential to the AI Nodes

Once the credential is created, you must wire it to the workflow's HTTP request nodes:

1. Open the imported workflow canvas.
2. Locate the HTTP Request node labeled `AI: Generate SEO Brief`.
3. Double-click the node to open its settings.
4. Scroll down to the **Authentication** section.
5. In the **Credential Type** dropdown, select **Header Auth**.
6. In the **Credential** field, select the credential you created in Step 1 (e.g., `LLM API Provider Credentials`).
7. If your provider requires secondary headers (for example, Anthropic requires `anthropic-version: 2023-06-01`), double-click the **Headers** field under parameters and add them manually as static header properties.
8. Repeat these exact steps for the node labeled `AI: Cluster Review`.

---

## Step 3: Test and Validate Connection

To ensure authentication works:
1. Temporarily activate the workflow test listening event on the Webhook node.
2. Send a valid test brief request payload.
3. Verify that the HTTP Request node executes without a `401 Unauthorized` or `403 Forbidden` response.
4. Inspect the execution logs in n8n to ensure your keys are hidden (shown as `[credentials]` in the raw logs).

# WhatsApp AI Lead Qualifier & Google Sheets CRM (Free n8n Workflow Template)

[![License: MIT](https://img.shields.io/badge/License-MIT-gold.svg)](./LICENSE)
[![n8n](https://img.shields.io/badge/n8n-Workflow%20Template-ff6d5a.svg)](https://n8n.io)
[![Gemini 2.5 Flash](https://img.shields.io/badge/AI-Gemini%202.5%20Flash-4285F4.svg)](https://aistudio.google.com)

A production-structured, **free n8n workflow template** that turns your WhatsApp Business Cloud API into an instant 24/7 AI lead qualifier powered by **Gemini 2.5 Flash** (free tier eligible) and **Google Sheets**.

---

## How It Works

```text
WhatsApp Cloud API Webhook
        │
        ▼
Extract Message Payload (filters text messages & sender info)
        │
        ▼
Gemini 2.5 Flash Lead Qualifier (structured JSON output)
   ├── Score: HOT / WARM / COLD
   ├── Intent + 1-sentence summary
   └── Tailored 2-sentence WhatsApp reply
        │
        ├──► Log Lead to Google Sheets CRM
        └──► Send Instant WhatsApp Reply
```

---

## Quick Start (5 Minutes)

1. **Download / Import JSON:**
   Download [`01-whatsapp-ai-lead-qualifier.json`](./01-whatsapp-ai-lead-qualifier.json) → Open **n8n** → Click **+** (New Workflow) → `...` → **Import from File**.
2. **Add Environment Variables in n8n:**
   - `GEMINI_API_KEY` — Free API key from [Google AI Studio](https://aistudio.google.com/apikey)
   - `WHATSAPP_TOKEN` — Meta WhatsApp Cloud API permanent access token
3. **Connect Google Sheets:**
   - Create a Google Sheet with a tab named `Leads` and header row:
     `Timestamp | Name | Phone | Score | Intent | Summary | RawMessage`
   - Paste your Sheet ID into the **Log Lead to Google Sheets CRM** node and connect your Google Sheets OAuth credential.
4. **Test Locally:**
   Activate the webhook or click **Listen for Test Event**, then send [`sample-webhook-payload.json`](./sample-webhook-payload.json) via `curl`:
   ```bash
   curl -X POST http://localhost:5678/webhook-test/whatsapp-lead-webhook \
     -H "Content-Type: application/json" \
     -d @sample-webhook-payload.json
   ```

---

## Want the Full 6-Workflow Self-Learning Vault?

This free starter is **Workflow #1** from the **[n8n AI Automation Vault](https://sefirah-digital-studio.noe-am.workers.dev)**, which includes:

- **01 — WhatsApp AI Lead Qualifier & CRM Logger** *(included free here)*
- **02 — WhatsApp AI Appointment Booker & Google Calendar Sync**
- **03 — YouTube to Multi-Platform Content Repurposing Engine** *(X Thread + LinkedIn + Shorts Script + Emails)*
- **04 — AI Gmail Inbox Triage & Auto-Draft Reply Assistant**
- **05 — Daily Competitor Pricing & Feature Monitor**
- **06 — Weekly Self-Learning Prompt Optimizer Loop** *(reads real `WON` vs. `LOST` lead outcomes and rewrites your bot's system prompt automatically)*

**[Explore the Full Vault & Studio Bundle →](https://sefirah-digital-studio.noe-am.workers.dev)**

*Prefer a managed visual automation platform instead of self-hosting n8n? Try [Make.com (free tier — partner link)](https://www.make.com/en/register?pc=noeships).*

---

## License

MIT — free to use, modify, and deploy for personal or commercial automation projects.

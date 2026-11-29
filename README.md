# 🤖 n8n AI Agents – Hamdi

A collection of AI agents I build with **n8n**, **LLMs** and real-world APIs.
Each project folder contains the workflow (`workflow.json`), a README and a screenshot.

## Projects

| # | Project | What it does | Stack |
|---|---|---|---|
| 1 | [Real Estate Lead Agent](workflows/real-estate-lead-agent) | Qualifies property clients on Telegram and saves serious leads | Telegram · OpenAI · Google Sheets |
| 2 | [AI Secretary](workflows/ai-secretary) | Books meetings with employees from text or voice | Telegram · OpenAI · Google Calendar · Gmail |
| 3 | [WhatsApp Personal Assistant](workflows/whatsapp-personal-assistant) | Meetings, emails, weather, flights and hotels on WhatsApp | WhatsApp Cloud API · OpenAI · Google · Open-Meteo · SerpApi |

## How to use a workflow
1. Import `workflow.json` into n8n (Workflows → Import from file).
2. Create the credentials listed in the project's README.
3. Replace placeholders like `YOUR_PHONE_NUMBER`, `YOUR_EMAIL`.

> No API keys or personal data are included. All secrets live in n8n credentials.

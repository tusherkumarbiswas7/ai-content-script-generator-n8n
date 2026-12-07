# AI Content Script Generator (n8n)

A beginner n8n automation workflow that takes a user's email and topic title via a form, generates Bangla content ideas/script using an AI Agent, and sends the result via Telegram and Gmail.

## How It Works
1. **Form Submission (`On form submission`):** Collects user details (`name`, `Email`, and topic info).
2. **Data Formatting (`Edit Fields`):** Prepares clean fields for the next steps.
3. **AI Generation (`AI Agent` + `OpenAI Chat Model`):** Uses `system-prompt.txt` to generate structured content ideas/scripts.
4. **Delivery (`Telegram` & `Gmail`):** Sends the generated output to Telegram and email.

## Tech Stack
- **Workflow Automation:** n8n
- **LLM:** OpenAI Chat Model
- **Messaging & Email:** Telegram Bot, Gmail

## Files in This Repository
- `first workflow.json` — Exported n8n workflow (credentials removed/unlinked).
- `system-prompt.txt` — Prompt instructions used by the AI Agent.

## Note
This is my first learning project in AI workflow automation built while exploring n8n and Python. Credentials/API keys are not included in the exported workflow JSON.
![Workflow Preview](workflow-preview.png)

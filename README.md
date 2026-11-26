# n8n Automation Workflows

n8n workflow automation templates — lead capture, Google Sheets, email and AI-powered business automation.

## What is in this repository

| Workflow | What it does | File |
| --- | --- | --- |
| Lead Capture to Google Sheets | Saves every website form lead to Google Sheets and sends an email alert | `workflows/lead-capture-automation.json` |
| AI Lead Follow-Up | Drafts a personalised follow-up email for each new lead using AI | `workflows/ai-lead-followup.json` |

## How to import a workflow

1. In n8n, go to **Workflows → Import from File** and choose the `.json` file.
2. Connect your own credentials (Google Sheets, Gmail, OpenAI, etc.).
3. Activate the workflow and test it with one real form submission.

## Important

- Never commit real API keys, passwords or credentials. Use n8n credentials for every secret.
- These are templates — adapt the Sheet names, email addresses and AI prompts to your own business before activating.

## About the developer

Muhammad Arslan — Software Engineer & Digital Solutions Developer.
WordPress, WooCommerce, Elementor, Local SEO and n8n Automation.

- LinkedIn: https://www.linkedin.com/in/muhammad-arslan42/
- Fiverr: https://www.fiverr.com/webnest72
- GitHub: https://github.com/webnest72

# n8n Automation Portfolio

Production n8n workflows I built as an Automation & CDP Implementation Specialist, shared with my employer's permission. All credentials, IDs, customer data, names, phone numbers, emails and internal links have been removed or replaced with placeholders.

**Stack:** n8n · JavaScript (Code nodes) · Slack API (Block Kit, interactivity, modals) · WhatsApp Cloud API · Retell AI (voice agent) · Google Sheets / Drive API · Zoho CRM API · Cloudflare API · Azure Monitor · PostgreSQL · n8n Data Tables

## Workflows

| # | Project | What it does | Highlights |
|---|---|---|---|
| 01 | [Lead Routing in Slack](workflows/01-lead-routing-slack) | New leads from ad forms and Google Forms are posted to Slack, assigned by rotation, and tracked until closed | Slack buttons and modals, round-robin assignment, dedupe, first-click-wins claims, 6 pm callback nudges |
| 02 | [WhatsApp ↔ Slack Intake](workflows/02-whatsapp-slack-intake) | Two-way bridge: each WhatsApp lead gets a Slack thread, and sales replies in the thread go back to WhatsApp | Meta webhook verification, 24-hour window rules, media forwarding, reply queue, idempotent delivery |
| 03 | [AI Calling Agent Tools](workflows/03-ai-calling-agent-tools) | The action layer for an AI voice agent: tools the agent calls mid-call, plus call-result tracking | Tool-calling webhook with shared-secret auth, dry-run mode, do-not-contact handling, Retell API polling |
| 04 | [CRM Stale Leads Report](workflows/04-crm-stale-leads-report) | Weekly report of CRM leads and contacts with no activity in 7 days | Zoho CRM API, creates a fresh Google Sheet each week, Slack summary |
| 05 | [Ops Monitoring](workflows/05-ops-monitoring) | Automated checks for the automation platform, email domains and cloud resources | n8n standards audit (SQL on n8n's DB), SPF/DMARC/blocklist checks, Azure change alerts |

## Patterns used across these workflows

- **Idempotency:** claim tables and static data so a retried webhook or a double click never sends twice
- **Fail loudly:** sends continue on error so everyone gets their message, then a final node fails the run so the error workflow alerts the team
- **Config in tables:** links, templates and switches live in data tables, not hard-coded, so the team can change them without editing the workflow
- **Dry-run and test modes:** risky actions (WhatsApp sends, AI agent actions) can be switched to dry run, and test webhooks inject fake leads

## How to import

1. In n8n: **Workflows → Import from File** and pick a `.json` file.
2. Re-create the credentials each node needs (Slack, Google Sheets, WhatsApp, etc.). None are included.
3. Replace placeholders such as `YOUR_GOOGLE_FILE_ID`, `YOUR_N8N_ID`, `C_CHANNEL_ID` and `U_USER_ID` with your own values.
4. Some workflows call sub-workflows that are not part of this repo (noted in each folder). Remove or replace those nodes.

## About me

Thanusri K S, Automation & Integration Engineer based in Chennai, India.

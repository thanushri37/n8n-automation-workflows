# 02 · WhatsApp ↔ Slack Intake

**Problem:** Leads messaged on WhatsApp, but the sales team works in Slack. Conversations were scattered across phones.

**Solution:** A two-way bridge. Each WhatsApp contact gets its own Slack thread; whatever the team types in that thread is sent back to the lead on WhatsApp.

| File | Trigger | What it does |
|---|---|---|
| `lead-funnel.json` | WhatsApp Cloud API webhook | Verifies Meta's webhook challenge, parses messages, finds or creates the lead's Slack thread, forwards text and media, matches chats to form submissions, reminds the team if nobody replies in 30 minutes |
| `slack-reply-out.json` | Slack Events webhook + every minute | Sends thread replies to WhatsApp, respects the 24-hour customer-service window (queues or uses an approved template outside it), handles keywords like `template` and `call`, confirms delivery in the thread |

**Skills shown:** WhatsApp Cloud API, Slack Events API, webhook verification, media download and upload, message queues, idempotent delivery (each WhatsApp message ID is claimed once), n8n Data Tables.

**Not included:** sub-workflows for template follow-ups and call requests.

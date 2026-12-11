# 01 · Lead Routing in Slack

**Problem:** Leads from ad forms sat in a spreadsheet and the sales team picked them up late, or two people called the same lead.

**Solution:** Every new lead is posted to Slack within about a minute with action buttons. Leads are assigned by rotation, and the whole lifecycle (picked, interested, not interested, no answer, closed) is tracked in a state sheet.

| File | Trigger | What it does |
|---|---|---|
| `notify-and-assign.json` | Every 1 min + test webhook | Reads new leads from the lead sheets, dedupes by phone and email, picks the next owner by rotation, posts a Slack card, writes lead state |
| `notify-from-google-form.json` | Every 1 min + test webhook | Same flow for Google Form leads, with "up for grabs" buttons |
| `button-handler.json` | Slack interactivity webhook | Handles button clicks and modal submits: pick, reassign, interested, not interested, close with comment. First click wins; late clickers are told politely |
| `no-answer-callback-6pm.json` | Daily 6 pm | Finds leads marked "no answer" today and nudges the owner in the lead's thread to call back |

**Skills shown:** Slack Block Kit, interactivity and modals, Google Sheets as a state store, round-robin assignment, dedupe, race-condition handling with claim tables.

**Not included:** sub-workflows called by `button-handler.json` (WhatsApp follow-up, call requests, reply out). Remove those nodes or point them at your own workflows.

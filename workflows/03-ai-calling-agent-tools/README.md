# 03 · AI Calling Agent Tools

**Problem:** An AI voice agent (built on Retell) could talk to leads but couldn't *do* anything during the call, and calls that weren't answered left no trace for the sales team.

**Solution:** An action layer the agent calls mid-conversation, plus a poller that reports unanswered calls.

| File | Trigger | What it does |
|---|---|---|
| `agent-tools-webhook.json` | Webhook called by the voice agent | Four tools: `send_booking_link`, `send_registration_link`, `log_call_outcome`, `mark_do_not_contact`. Finds the lead, sends WhatsApp or email, posts a call summary in the lead's Slack thread, and returns a short answer the agent says to the lead |
| `no-answer-lines.json` | Every 15 min | Checks recent calls with the Retell API and posts one line per unanswered call (no answer, busy, voicemail) with the next retry time |

**Safety built in:** shared-secret check on every tool call, dry-run mode by default, test-number allow list, opt-out always honoured, WhatsApp 24-hour window respected with email fallback, repeat summaries edit the first post instead of spamming.

**Skills shown:** AI agent tool calling, webhook APIs, Retell AI, WhatsApp Cloud API, Slack threads, guardrails for AI actions.

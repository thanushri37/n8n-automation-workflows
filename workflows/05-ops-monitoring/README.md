# 05 · Ops Monitoring

Three monitors that keep the automation platform, email domains and cloud resources healthy.

| File | Trigger | What it does |
|---|---|---|
| `n8n-standards-audit.json` | Daily 9:30 am | Reads workflows, credentials and executions straight from n8n's PostgreSQL database and checks every live workflow against 14 team rules: error alert switched on, no saved successful runs, owned by the company space, no Slack logins that post as a person, read steps retry on a blip (write steps never do), and more. It never changes a workflow. Findings repeat daily until fixed or confirmed through a form, and escalate to more people from day 3 and day 5 |
| `domain-email-health.json` | Daily 9 am | For every domain in Cloudflare, checks MX, SPF, DMARC policy and the Spamhaus blocklist, and checks API key expiry. Opens one Slack thread per problem with step-by-step fixes, and closes it when the domain is back to green |
| `azure-change-alert.json` | Azure Monitor webhook | Turns Azure activity-log alerts on a resource group into a short Slack message (what changed, who, when) |

**Skills shown:** SQL (PostgreSQL JSON functions), Cloudflare API, DNS and email authentication (SPF, DKIM, DMARC), Azure Monitor alerts, Slack threading, stateful alerting (open/close tracking).

# 04 · CRM Stale Leads Report

**Problem:** Leads and contacts went quiet in the CRM and nobody noticed.

**Solution:** Every Monday morning the workflow pulls leads and contacts from Zoho CRM, keeps the ones with no activity in the last 7 days, writes them to a new Google Sheet (one tab each), and posts the counts and sheet link in Slack.

**Flow:** Schedule → build cutoff date → create sheet with Drive API → set up tabs → Zoho Leads → filter → write → Zoho Contacts → filter → write → Slack summary.

**Skills shown:** Zoho CRM REST API, Google Drive and Sheets REST APIs, date handling across time zones, Slack rich-text blocks.

# AI Lead Qualification for a B2B SaaS · n8n + Gemini + HubSpot

**Every inbound lead is read by AI, qualified by fixed business rules, synced to HubSpot and answered in the lead's own language in a median of 13.5 seconds. Large accounts wait for a quick human approval from email.**

![n8n](https://img.shields.io/badge/n8n-self--hosted-EA4B71) ![HubSpot](https://img.shields.io/badge/HubSpot-CRM-FF7A59) ![Gemini API](https://img.shields.io/badge/Gemini-API-4285F4) ![License: MIT](https://img.shields.io/badge/license-MIT-blue)

**▶️ [Watch the 85-second demo](https://youtu.be/yjTOFYJHBrM)** · 📄 [Full case study](case-study/CASE_STUDY_EN.md) · [Leer en español](README.es.md)

![Results dashboard](images/dashboard_results.png)

## Results

Measured on 40 realistic test leads, sent end to end through the live system and scored against an answer key written before the build. The manual baseline was timed on 5 leads before automating anything.

| | By hand (timed) | With the system |
|---|---|---|
| Time per lead | 2 min 22 s | **13.5 s median** to a reply in the inbox (P95: 22 s) |
| Right plan suggested | 1 in 5 | **33 of 34 (97%)** |
| Large-account call right | 2 in 5 | **34 of 34** (all 7 large accounts flagged, 0 false flags) |
| Reply in the lead's language | 3 in 5 | **36 of 36** |
| Leads lost · CRM duplicates | not tracked | **0 · 0** |
| One week running on its own | n/a | **950 automated runs · 7 health checks, 0 failures · 1 internet drop, recovered by itself** |
| Monthly tooling cost | n/a | **$0** (free tiers + self-hosted n8n) |

How the 40 test leads add up: 4 were spam and blocked before any reply (36 replies), and 2 were follow-ups from contacts already in the CRM, so plan and large-account accuracy are measured on 34 unique leads. 33 of the 40 were handled with no human touch; the other 7 were the large accounts, paused on purpose for approval.

## How it works

![How it works](images/diagram_EN.png)

**AI extracts, rules decide, templates speak.** Gemini only turns the free-text message into strict JSON. Fixed, visible rules choose the plan, score and priority, and fixed templates write every email, so the system never promises a price or feature that doesn't exist.

- **Guarded AI.** Structured output, the message handled as data and never as instructions, and every channel or number checked word for word against the original text. Both manipulation attempts in the test set (one asked for Pro with a 90% discount) were flagged and kept on the plan their real data supported.
- **A clean CRM on HubSpot Free.** Unique company keys, one open deal per customer and follow-ups that only add information: zero duplicates across the test run.
- **A human where it matters.** Large accounts pause the workflow until someone approves from an email. Locks make sure a decision is never applied twice or on top of a manual change in the CRM.
- **Nothing fails silently.** Every lead is logged before processing. Failures reach Telegram in seconds with what failed, where, which lead and what to do. A watcher retries AI errors, a 9:00 digest confirms the system is alive, and an 8:30 health check tests the whole chain every morning.

## My role and key decisions

- **Role**: I designed and delivered the system end to end: requirements, business rules, data model, CRM policy, test plan and measurement.
- **Constraint**: $0 budget, leads in Spanish and English, and messy free-text messages.
- **Key decision**: Use AI only where it is strong (reading) and keep every business decision in rules that can be audited and tested. A separate 40-case regression test checks the rule engine in one second, with no AI calls, after every rule change.

## Reliability: one week unattended

From Dec 10 to 16, 2026 the system ran without anyone touching it: **950 automated workflow runs, 7 daily health checks with zero failures and 7 of 7 morning summaries delivered.** The single incident was a short internet outage at midnight. It raised a Telegram alert within 8 seconds, and the next scheduled run recovered by itself with nothing missed, because the meeting check looks back 48 hours.

**After the incident I refined the alert routing.** Brief internet drops in scheduled checks now arrive as one orange warning per hour, while real CRM errors, and any drop that may leave a lead incomplete, stay red. An alert that Telegram could not deliver is no longer blocked as a duplicate when it fires again.

**The main n8n workflow** (intake, AI extraction, rules, HubSpot, approval and reply):

![Main workflow](images/n8n_main_workflow.png)

| Daily health check: 12 of 12 PASS | HubSpot deal moved to "Demo booked" by itself |
|---|---|
| ![Health check 12 of 12](images/health_check_12_of_12.png) | ![HubSpot deal in Demo booked](images/hubspot_deal_demo_booked.jpg) |

**Telegram notification** sent to sales when the demo is booked:

<img src="images/telegram_demo_booked.jpg" alt="Demo booked alert on Telegram" width="640">

*Click any screenshot to see it full size.*

## Deployment and production readiness

The system and its one-week run used self-hosted n8n (Docker on macOS) to keep infrastructure at $0 a month. Scheduled runs pause while the machine sleeps and resume on their own, also after a reboot. The workflows are exported as portable JSON templates with placeholders, ready for 24/7 hosting on a Linux VPS or n8n Cloud. Before handling real customer data, the next steps would be a paid AI tier with a data-processing agreement and a public HTTPS entry point (the API is already locked with a secret key).

## What's in this repository

```
├── README.md / README.es.md   This page, in English and Spanish
├── LICENSE                    MIT
├── case-study/                Full case study (EN + ES): problem, design, tests, failure handling
├── workflows/                 8 n8n workflow templates + import guide (no credentials, no personal data)
├── metrics/                   Results of the 40-lead test run, as logged by the system
└── images/                    Dashboard, diagrams and screenshots
```

## Quick start

1. Install n8n (self-hosted or Cloud).
2. Create the credentials and the two data tables listed in [workflows/IMPORT_GUIDE.md](workflows/IMPORT_GUIDE.md).
3. Import the 8 JSON files in the order shown there and replace the placeholders (HubSpot stage IDs, Telegram chat, sender email).
4. Leave test mode on and send a test lead (use your own n8n address and key):

```bash
curl -X POST https://YOUR-N8N-HOST/webhook/stockelo/interesados \
  -H "X-Stockelo-Key: YOUR_SECRET_KEY" -H "Content-Type: application/json" \
  -d '{"name":"Ana Test","email":"ana@example.com","company":"Test Store","website":"teststore.example","message":"We sell on Shopify and Amazon, about 800 orders a month."}'
```

5. Run the health check: every row should say PASS.

---

**Designed and built by Javiera Arancibia** · Automation & AI Operations · [GitHub profile](https://github.com/javiera-arancibia)

Open to remote roles in AI Operations, Automation and RevOps.

Stockelo is a B2B SaaS demo company I designed so I could build its full sales operation end to end, with real tools, real APIs and a measured manual baseline.

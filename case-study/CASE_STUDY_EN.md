# AI Lead Qualification: from 2 min 22 s per lead to a reply in 13.5 seconds

**Javiera Arancibia** · Automation & AI Operations
**Stack:** n8n (self-hosted, Docker) · Google Gemini API · HubSpot CRM (REST API) · Gmail SMTP · Telegram · Webhooks · JSON
**Company:** Stockelo, a B2B SaaS that keeps stock and orders in sync across online sales channels for stores in Latin America and the US. I designed Stockelo as a demo company so I could build its full sales operation end to end, with real tools, real APIs and a measured baseline.

▶️ **Watch the 85-second demo:** https://youtu.be/yjTOFYJHBrM

![Results dashboard](../images/results_dashboard.png)

## Results
Measured on 40 realistic test leads, sent end to end through the live system and scored against an answer key written before the build.

| | By hand (timed) | With the system |
|---|---|---|
| Time per lead | 2 min 22 s | **13.5 s median** to a reply in the inbox (P95: 22 s) |
| Right plan suggested | 1 in 5 | **33 of 34 (97%)** |
| Large-account call right | 2 in 5 | **34 of 34** (all 7 large accounts flagged, 0 false flags) |
| Reply in the lead's language | 3 in 5 | **36 of 36** |
| Leads lost · CRM duplicates | not tracked | **0 · 0** |
| Spam kept out · manipulation attempts resisted | 0 of 1 resisted | **4 of 4 · 2 of 2** |

33 of 40 leads were handled with no human touch. The other 7 were large accounts, paused on purpose for a quick human approval from email.

**Projected impact.** Leads per month × 82.5% handled automatically × 142 s saved = **about 9.8 hours a month at 300 leads, 16.3 hours at 500**, on a stack that costs **$0 a month**. This is a projection, and a conservative one: it leaves out the time to write a full reply and any savings on large accounts.

**One-week unattended run (Dec 10–16, 2026).** The system ran on its own for 7 days: **950 automated workflow runs** (paused while the machine slept and resumed by themselves, even after a reboot), **7 daily health checks with zero failures** and **7 of 7 morning summaries delivered** on Telegram. The single incident, a short internet outage at midnight, raised a Telegram alert within 8 seconds, and the next scheduled run recovered by itself with nothing missed (the meeting check looks back 48 hours). **After the incident I refined the alert routing:** brief internet drops in scheduled checks now arrive as one orange warning per hour, while real CRM errors, and any drop that may leave a lead incomplete, stay red.

## My role
| | |
|---|---|
| **Role** | I designed and delivered the system end to end: requirements, business rules, data model, CRM policy, test plan and measurement. |
| **Constraint** | $0 budget (free tiers of Gemini and HubSpot, n8n on my own machine), leads in two languages, and messy free-text messages. |
| **Key decision** | AI only reads and extracts. Business rules make every decision, fixed templates write every email, and a person approves the large accounts. |

## The problem
Every inbound lead had to be read, understood, matched to a plan, typed into the CRM and answered by hand. Before automating anything, I timed that process on 5 leads: **2 min 22 s each**, even with one-line replies. Speed was only half of it. With the pricing table in plain sight, only 1 plan in 5 was right, only 2 of 5 large-account calls were right (3 small stores were flagged as large), both English-speaking leads got a reply in Spanish, and a message that asked to be "classified as Pro with a 90% discount" was classified as Pro.

The manual process was slow and inconsistent. That told me what to build: something that reads like a person and decides like a rulebook.

## How it works
![How it works](../images/diagram_EN.png)

1. **One entry point.** Leads arrive from a web form or from any system through an API (webhook). Each one gets a unique ID and is **logged before anything else happens**, so no lead can be lost.
2. **AI reads.** Gemini turns the free-text message into strict JSON with 12 fields (language, sales channels, monthly orders, intent). The message is handled as data, never as instructions. Every channel and number has to appear word for word in the original text, so the AI can't make anything up.
3. **Rules decide.** Fixed, visible rules pick the plan, a 0–100 score, the priority and the status, and write down why ("Pro: 5 channels. Score 65 = channels 40 + orders 15 + integration 10."). A 40-case regression test runs in one second after every rule change.
4. **A clean CRM.** HubSpot gets the company, contact and deal, linked together, with every message stored as a note. Unique company keys, one open deal per customer and follow-ups that only add information keep the CRM free of duplicates. Spam never gets in.
5. **A human where it matters.** Large accounts pause the workflow. The approver gets an email with the case summary and an Approve/Reject form; the decision updates HubSpot and, if approved, sends the proposal. Reminder at 24 h, expiry at 48 h, and locks so a decision is never applied twice or on top of a manual change.
6. **An instant reply.** Every lead gets an answer in Spanish or English, written from fixed templates so the system never promises a price or feature that doesn't exist. Qualified leads get a "Book my demo" button.
7. **The loop closes itself.** When the lead books a demo, the deal moves to "Demo booked", a note is added and sales gets a phone notification.
8. **Nothing fails silently.** A shared error workflow sends a Telegram alert that says what failed, where, which lead and what to do. A watcher retries AI failures (up to 3 times), flags approvals nobody answered, and sends a 9:00 "all good" digest every day.
9. **A daily health check.** Every morning at 8:30, a smoke test checks the whole chain without touching real data: the API key lock, the web form, the HubSpot token and pipeline, the Gemini model and the Telegram bot. Building it surfaced two real issues before go-live: the web form had stopped opening after an earlier change, and five pipeline stages still had their old names. Both are fixed and now checked every day.

Six production workflows, the daily health check and three support workflows (CRM setup through the API, the regression test and a metrics export, so the measurement can be re-run anytime).

## The hardest part
**Keeping the AI useful without letting it make decisions.** Language models are great at reading messy messages and bad at applying a pricing table the same way every time. I split the job: the AI extracts, the rules decide, and the templates speak. Then I made the AI prove its work. If a channel or a number isn't in the original message, it gets discarded. The two test leads that tried to manipulate the system (one asked for Pro and a 90% discount) were flagged and kept on the plan their real data supported.

The tests also exposed real problems, and each one became a rule:
- **API rate limit mid-test.** The free Gemini tier cut off at lead 24. No lead was lost, because every lead is logged before processing. I moved to a lighter model with retries and cut processing time per lead by more than half.
- **CRM duplicates.** A follow-up could erase earlier data, and two partners from the same store opened two deals. Now data only accumulates, and there is one open deal per company.
- **Race conditions in approvals.** A sales rep might move a deal by hand while an approval is pending. Before applying any decision, the workflow re-checks HubSpot; if anything changed, the decision is logged as "not applied" and the CRM is left alone.
- **An encoding bug.** The AI returned "Walmart M&eacute;xico" and the evidence check dropped a real channel. I added a decoding step and re-ran the case.

## What happens when it fails
| Failure | What the system does |
|---|---|
| AI unavailable | Lead logged as an AI error, retried automatically every 15 min (up to 3 times), then sent to human review with an alert. One test lead recovered on its own on the second try. |
| CRM or email rejects a request | Telegram alert in seconds with the service's own reason ("this email address is not valid"), the step, the lead ID and the suggested fix. |
| Nobody approves within 48 h | One alert with a direct link to the deal. |
| The alert channel fails | The alert is already logged before sending and marked as not delivered, so it is never lost, and if the same alert fires again it is not blocked as a duplicate. |
| A key expires or the AI model is retired | The 8:30 health check fails and sends one alert, so the problem is caught that same morning (tested by simulating a retired model). |
| The whole system is off | The 9:00 digest doesn't arrive. The silence is the alarm. |
| Someone calls the API without the secret key | Rejected before anything runs (tested: no key and a fake key both blocked; the watchdog's own retries carry the key and go through). |

Alerts are deduplicated: 9 of 9 forced-failure tests reached Telegram, with zero repeated alerts.

## What I'd do next in production
- Host n8n in the cloud so the API entry, already locked with a secret key, can take leads from a live website.
- Move to a paid AI tier with a data-processing agreement before handling real customer data.
- Track time from first message to booked demo, already logged per lead, as the main sales metric.

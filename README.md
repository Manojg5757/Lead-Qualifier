# AI Lead Qualifier for B2B SaaS (n8n + Gemini + Telegram)

An n8n workflow that captures inbound leads, validates them, scores them with an LLM, and alerts the sales team within seconds when a hot lead comes in.

## The problem

B2B SaaS teams get many inbound form leads, and most are not worth an immediate call. Sales reps waste time reading every submission by hand, while the few high-intent leads wait hours for a reply. Speed matters: the chance of converting a lead drops sharply after the first few minutes.

## What it does

1. A prospect fills in a **Tally** form: name, work email, company, team size, budget, role, timeline and the problem they want solved.
2. The form posts to an **n8n webhook**.
3. The raw lead is **saved to Google Sheets first** with status `pending`, so no lead is ever lost, even if a later step fails.
4. A **Code node validates** the data: required fields, email format, free email domains rejected (gmail.com, yahoo.com and others), allowed dropdown values, and obvious junk entries.
5. An **LLM (Google Gemini)** scores the lead from 0 to 100 using a BANT-style rubric (budget, authority, need, timeline) and returns strict JSON: score, label (`hot`, `warm` or `cold`), reason and spam flag.
6. The Sheets row is **updated** with the score, label, reason and status `done`.
7. **Hot leads (score 70+)** trigger an **instant Telegram alert** with the contact details and the reason for the score.

## Workflow diagram

```
Tally form
   │
   ▼
Webhook (n8n)
   │
   ▼
Google Sheets: save lead as "pending"
   │
   ▼
Code node: validate and clean
   │
   ▼
Basic LLM Chain (Gemini): score, label, reason, spam flag (JSON)
   │
   ▼
Google Sheets: update row to "done"
   │
   ▼
IF label = hot ──► Telegram alert to sales
```

Separate workflow:

```
Error Trigger ──► Telegram: "Workflow failed" alert
```

## Scoring

| Label | Score | Action |
|-------|-------|--------|
| Hot   | 70–100 | Instant Telegram alert to sales |
| Warm  | 40–69  | Logged for follow-up |
| Cold  | 0–39   | Logged only |

Example result from a live test: score 75, hot. Reason: decision-maker with a healthy budget and an urgent timeline, though the problem description was slightly vague.

## Reliability and edge cases handled

- **Save first, process later.** The lead is written to Sheets before any API call, so a failure never loses data. Tally also keeps a copy of every submission.
- **Two-layer validation.** Tally validates in the form for a good user experience, and n8n validates again because a public webhook can receive data that skips the form.
- **Retry on fail.** The LLM, Sheets and Telegram nodes retry up to 3 times with a wait between tries, to ride out rate limits (HTTP 429) and brief outages.
- **Global error workflow.** Any failure triggers a Telegram alert with the workflow name, the failing node and the error message, so problems are fixed fast. Tested by forcing an error in the Code node.
- **Structured LLM output.** The model must return fixed JSON, so the routing never breaks on free-form text.
- **Free email filtering.** Personal email domains are flagged, since the form asks for a work email.
- **No secrets in the workflow file.** API keys and bot tokens are stored in n8n credentials, not in the exported JSON.

## Tech stack

- **n8n** (self-hosted in Docker)
- **ngrok** (static public URL for the local webhook)
- **Tally** (form)
- **Google Sheets** (lead store and audit log)
- **Google Gemini** via the n8n Basic LLM Chain
- **Telegram Bot API** (alerts)

## Setup

1. Import `lead-qualifier.json` and the error handler workflow into n8n.
2. Add your own credentials in n8n: Google Sheets, Google Gemini and a Telegram bot (created with @BotFather).
3. Create a Google Sheet with columns matching the form fields, plus `status`, `score`, `label`, `reason` and `timestamp`.
4. Set the Telegram **Chat ID** to your own (get it from @userinfobot).
5. Expose n8n with ngrok and set the `WEBHOOK_URL` environment variable to your ngrok domain.
6. In Tally, point the form's webhook integration to the n8n production webhook URL.
7. In the main workflow's **Settings**, set **Error Workflow** to the error handler.
8. Publish the workflow and submit a test lead.

## Roadmap

- Push qualified leads to **HubSpot** (create or update the contact by email) and log follow-up activity.
- **Scheduled reprocessing** of rows left as `pending` or `failed`.
- Automatic follow-up emails for warm leads.
- **AI voice call** to hot leads within minutes using Sarvam.
- Duplicate detection by email and submission ID.

# Executive Daily Brief

> At 7am the executive gets one email: the day's priority, meeting prep, the 5 emails that matter and the news.

**Area:** Executive office · **Stack:** Schedule, Google Calendar, Gmail, Google News RSS, Claude · **Workflow file:** [`workflows/05-executive-daily-brief.json`](../workflows/05-executive-daily-brief.json)

```
7am → Calendar → Inbox → News → Claude brief → Executive inbox
```

## What is this project
At 7am the executive gets one email: the day's priority, meeting prep, the 5 emails that matter and the news.

## The problem it solves
Executives start the day by scrolling a flooded inbox and walk into meetings unprepared, while their assistant spends the first hour building a brief by hand.

## Why I built it
This is my actual job. I support six C suite executives, and the morning scramble is the most expensive hour of their day.

## How it helps
One calm email replaces the scroll. Every meeting has a prep note, only emails that truly need a reply are surfaced (with a suggested line), and deep work time is protected.

## What it does, step by step
1. Every weekday at 7am it reads today's Google Calendar
2. It reads unread email from the last 24 hours, skipping promotions and social
3. It pulls news for a watchlist of companies and topics
4. Claude writes the brief against the executive's quarterly priorities
5. The brief lands in the executive's inbox

## Measured impact
**11 sec per brief, vs 10 min by hand.** Measured: median of 3 runs building a brief from a sample calendar, inbox and news (11.0 sec). All 12 checks passed: the urgent contract email was flagged and the newsletter was not. Manual time is my own experience preparing executive briefs. See [`benchmarks/`](../benchmarks/) for the raw results.

## Build it yourself in 15 minutes
1. **Get n8n.** Use n8n Cloud (free trial) or self host it. Use a recent n8n 1.x; these workflows were imported and checked against n8n 1.123.
2. **Import the workflow.** In n8n open Workflows, then Import from file, and pick the JSON from the `workflows` folder.
3. **Add credentials.** Click each node with a red warning and connect: Anthropic API key, Google Calendar, Gmail.
   * Anthropic: create a key at console.anthropic.com, then in n8n add an "Anthropic" credential.
   * Google: use "Sign in with Google" in n8n for Sheets, Gmail, Drive and Calendar.
4. **Prepare the data.** No sheet needed.
5. **Make it yours.** Edit Brief settings: send_to, priorities, watchlist and timezone.
6. **Test it.** Press Test workflow. Make sure the connected calendar has events today. Watch every node turn green, then open the output.
7. **Switch it on.** Toggle the workflow to Active. Done.

## Design choices worth asking me about
* **Claude returns JSON only**, and a small parser keeps the workflow alive even if the model adds extra words.
* **AI reads, code decides** wherever money or rules are involved, so every number and every policy decision can be explained.
* **A human stays in the loop** for anything sent to a real person outside the team: invites, negotiations and win back emails are drafts, not auto sends.

## Loom walkthrough script (about 110 seconds)
* Hook (0 to 10 sec): "Executives start the day by scrolling a flooded inbox and walk into meetings unprepared, while their assistant spends the first hour building a brief by hand. Let me show you how I fixed that."
* Why it matters (10 to 20 sec): "This is my actual job."
* Live run (20 to 60 sec): Press Test workflow. Make sure the connected calendar has events today. Switch to n8n and narrate each node as it lights up: 7am, Calendar, Inbox, News, Claude brief, Executive inbox.
* Result (60 to 85 sec): Show the output (email, sheet or draft). Say: "One calm email replaces the scroll."
* Impact (85 to 100 sec): "Estimated 11 sec per brief, vs 10 min by hand. Measured: median of 3 runs building a brief from a sample calendar, inbox and news (11."
* Close (100 to 110 sec): "The workflow is on my GitHub, ready to import. I am Bugs, and I build operations that run themselves."

---
Built by **Bhagyshree Dangle (Bugs)**, Dubai · [LinkedIn](https://linkedin.com/in/bhagyshree-dangle) · AI Ops portfolio

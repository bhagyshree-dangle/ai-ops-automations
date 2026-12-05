# Complaint RCA Agent

> Groups a week of complaints into root causes, runs 5 whys and opens CAPA actions automatically.

**Area:** Quality and CX · **Stack:** Schedule, Google Sheets, Claude, Gmail · **Workflow file:** [`workflows/03-complaint-rca-agent.json`](../workflows/03-complaint-rca-agent.json)

```
Complaints sheet → Bundle week → Claude 5 whys → CAPA tracker → Tag complaints → Leadership email
```

## What is this project
Groups a week of complaints into root causes, runs 5 whys and opens CAPA actions automatically.

## The problem it solves
Teams fix the same complaint again and again because nobody has time to read hundreds of them and find the cause behind the symptom.

## Why I built it
Root cause analysis and CAPA were my daily work for years at WNS, where I lifted audit accuracy by up to 20%. Doing RCA by hand on every complaint is impossible at volume.

## How it helps
Leadership gets one page every Monday: the top themes, their share of complaints, the true root cause and what to fix now versus what stops it coming back. Every complaint is tagged, so trends become measurable.

## What it does, step by step
1. Every Monday the workflow reads untagged complaints from Google Sheets
2. Claude groups them into themes and runs a 5 whys on each
3. Each root cause is classed as people, process, system, policy or vendor
4. A CAPA Tracker row is created with corrective action, preventive action, owner role and success measure
5. Each complaint is tagged with its theme and leadership gets the summary by email

## Measured impact
**18 sec for a batch of complaints, vs 30 min by hand.** Measured: median of 3 runs grouping 12 sample complaints into root causes with 5 whys and CAPA (18.3 sec). All 12 checks passed, every complaint assigned to a theme. Manual time is my own experience analysing about 20 complaints. See [`benchmarks/`](../benchmarks/) for the raw results.

## Build it yourself in 15 minutes
1. **Get n8n.** Use n8n Cloud (free trial) or self host it. Use a recent n8n 1.x; these workflows were imported and checked against n8n 1.123.
2. **Import the workflow.** In n8n open Workflows, then Import from file, and pick the JSON from the `workflows` folder.
3. **Add credentials.** Click each node with a red warning and connect: Anthropic API key, Google Sheets, Gmail.
   * Anthropic: create a key at console.anthropic.com, then in n8n add an "Anthropic" credential.
   * Google: use "Sign in with Google" in n8n for Sheets, Gmail, Drive and Calendar.
4. **Prepare the data.** Create one Google Sheet, paste its URL into every Google Sheets node, and add tab **Complaints** with columns `id, date, channel, category, text, theme, root_cause, analysed_on`; tab **CAPA Tracker** (created automatically).
5. **Make it yours.** Set the leadership email in the Email leadership summary node.
6. **Test it.** Import samples/complaints.csv into the Complaints tab, then press Test workflow. Watch every node turn green, then open the output.
7. **Switch it on.** Toggle the workflow to Active. Done.

## Design choices worth asking me about
* **Claude returns JSON only**, and a small parser keeps the workflow alive even if the model adds extra words.
* **AI reads, code decides** wherever money or rules are involved, so every number and every policy decision can be explained.
* **A human stays in the loop** for anything sent to a real person outside the team: invites, negotiations and win back emails are drafts, not auto sends.

## Loom walkthrough script (about 110 seconds)
* Hook (0 to 10 sec): "Teams fix the same complaint again and again because nobody has time to read hundreds of them and find the cause behind the symptom. Let me show you how I fixed that."
* Why it matters (10 to 20 sec): "Root cause analysis and CAPA were my daily work for years at WNS, where I lifted audit accuracy by up to 20%."
* Live run (20 to 60 sec): Import samples/complaints.csv into the Complaints tab, then press Test workflow. Switch to n8n and narrate each node as it lights up: Complaints sheet, Bundle week, Claude 5 whys, CAPA tracker, Tag complaints, Leadership email.
* Result (60 to 85 sec): Show the output (email, sheet or draft). Say: "Leadership gets one page every Monday: the top themes, their share of complaints, the true root cause and what to fix now versus what stops it coming back."
* Impact (85 to 100 sec): "Estimated 18 sec for a batch of complaints, vs 30 min by hand. Measured: median of 3 runs grouping 12 sample complaints into root causes with 5 whys and CAPA (18."
* Close (100 to 110 sec): "The workflow is on my GitHub, ready to import. I am Bugs, and I build operations that run themselves."

---
Built by **Bhagyshree Dangle (Bugs)**, Dubai · [LinkedIn](https://linkedin.com/in/bhagyshree-dangle) · AI Ops portfolio

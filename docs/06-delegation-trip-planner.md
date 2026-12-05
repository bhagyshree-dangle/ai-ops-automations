# Delegation Trip Planner

> One form turns a traveller list into a visa checklist, rooming list, day by day itinerary and personal notes.

**Area:** Travel and events · **Stack:** n8n Form, Claude, Google Sheets, Gmail · **Workflow file:** [`workflows/06-delegation-trip-planner.json`](../workflows/06-delegation-trip-planner.json)

```
Trip form → Travellers → Claude plans → Master plan → Visa tracker → Personal drafts
```

## What is this project
One form turns a traveller list into a visa checklist, rooming list, day by day itinerary and personal notes.

## The problem it solves
Planning a group trip means days of spreadsheets: visa rules per nationality, who shares a room, timings with buffers, and chasing passport copies.

## Why I built it
I delivered a 16 person international delegation to Johannesburg on a fixed deadline with zero missed logistics. This is that playbook, automated.

## How it helps
The organiser gets a full first draft in minutes and spends their time checking, not building. Visa guidance is always marked to verify on the official source, because a wrong visa answer is expensive.

## What it does, step by step
1. The organiser fills in destination, dates, fixed events and one line per traveller
2. Claude builds the visa checklist by nationality, the rooming list, the itinerary with buffers, risks and a packing list
3. The master plan is emailed to the organiser
4. Every traveller gets a row in the Visa Tracker
5. A personal note per traveller is saved as a Gmail draft

## Measured impact
**40 sec per trip plan, vs 40 to 60 min by hand.** Measured: median of 3 runs planning a 6 person, 5 nationality trip (39.9 sec). All 12 checks passed: a visa line with an official source for every nationality and every traveller roomed. Visa guidance still needs a human check. Manual time is from my own delegation planning. See [`benchmarks/`](../benchmarks/) for the raw results.

## Build it yourself in 15 minutes
1. **Get n8n.** Use n8n Cloud (free trial) or self host it. Use a recent n8n 1.x; these workflows were imported and checked against n8n 1.123.
2. **Import the workflow.** In n8n open Workflows, then Import from file, and pick the JSON from the `workflows` folder.
3. **Add credentials.** Click each node with a red warning and connect: Anthropic API key, Google Sheets, Gmail.
   * Anthropic: create a key at console.anthropic.com, then in n8n add an "Anthropic" credential.
   * Google: use "Sign in with Google" in n8n for Sheets, Gmail, Drive and Calendar.
4. **Prepare the data.** Create one Google Sheet, paste its URL into every Google Sheets node, and add tab **Visa Tracker** (created automatically).
5. **Make it yours.** Nothing required. Optional: adjust the rooming rules in the Claude prompt.
6. **Test it.** Open the form and paste the travellers from samples/travellers.txt. Watch every node turn green, then open the output.
7. **Switch it on.** Toggle the workflow to Active. Done.

## Design choices worth asking me about
* **Claude returns JSON only**, and a small parser keeps the workflow alive even if the model adds extra words.
* **AI reads, code decides** wherever money or rules are involved, so every number and every policy decision can be explained.
* **A human stays in the loop** for anything sent to a real person outside the team: invites, negotiations and win back emails are drafts, not auto sends.

## Loom walkthrough script (about 110 seconds)
* Hook (0 to 10 sec): "Planning a group trip means days of spreadsheets: visa rules per nationality, who shares a room, timings with buffers, and chasing passport copies. Let me show you how I fixed that."
* Why it matters (10 to 20 sec): "I delivered a 16 person international delegation to Johannesburg on a fixed deadline with zero missed logistics."
* Live run (20 to 60 sec): Open the form and paste the travellers from samples/travellers.txt. Switch to n8n and narrate each node as it lights up: Trip form, Travellers, Claude plans, Master plan, Visa tracker, Personal drafts.
* Result (60 to 85 sec): Show the output (email, sheet or draft). Say: "The organiser gets a full first draft in minutes and spends their time checking, not building."
* Impact (85 to 100 sec): "Estimated 40 sec per trip plan, vs 40 to 60 min by hand. Measured: median of 3 runs planning a 6 person, 5 nationality trip (39."
* Close (100 to 110 sec): "The workflow is on my GitHub, ready to import. I am Bugs, and I build operations that run themselves."

---
Built by **Bhagyshree Dangle (Bugs)**, Dubai · [LinkedIn](https://linkedin.com/in/bhagyshree-dangle) · AI Ops portfolio

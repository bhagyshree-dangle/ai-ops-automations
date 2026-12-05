# Board Minutes Agent

> Turns a meeting transcript into formal minutes and an action register, then chases the owners.

**Area:** Governance · **Stack:** Google Drive, Claude, Google Sheets, Gmail, Schedule · **Workflow file:** [`workflows/02-board-minutes-agent.json`](../workflows/02-board-minutes-agent.json)

```
Drive folder → Transcript → Claude minutes → Draft for approval → Action register → Daily chaser
```

## What is this project
Turns a meeting transcript into formal minutes and an action register, then chases the owners.

## The problem it solves
After every leadership meeting someone spends two to three hours turning notes into minutes, and then actions quietly die because nobody chases them.

## Why I built it
I support six C suite executives and prepare governance material for board meetings. Minutes and follow ups take real hours every month.

## How it helps
Minutes go out the same day in a consistent format, every decision is recorded as a resolution, and owners get one friendly reminder email with everything due, so nothing rots.

## What it does, step by step
1. A transcript (.txt or .vtt from Teams, Zoom or Meet) is dropped into a Google Drive folder
2. Claude writes minutes: attendees, agenda, discussion, decisions, formal resolutions, open questions
3. The minutes are saved as a Gmail draft for the company secretary to approve
4. Every action goes into the Action Register with owner and due date
5. Every weekday at 9am, owners with actions due within 2 days or overdue get one grouped reminder

## Measured impact
**14 sec per meeting, vs 30 min by hand.** Measured: median of 3 runs turning a sample leadership meeting transcript into formal minutes (13.7 sec). All 12 checks passed, including the right owner on every action and the open question left open. Manual time is my own experience writing minutes. See [`benchmarks/`](../benchmarks/) for the raw results.

## Build it yourself in 15 minutes
1. **Get n8n.** Use n8n Cloud (free trial) or self host it. Use a recent n8n 1.x; these workflows were imported and checked against n8n 1.123.
2. **Import the workflow.** In n8n open Workflows, then Import from file, and pick the JSON from the `workflows` folder.
3. **Add credentials.** Click each node with a red warning and connect: Anthropic API key, Google Drive, Google Sheets, Gmail.
   * Anthropic: create a key at console.anthropic.com, then in n8n add an "Anthropic" credential.
   * Google: use "Sign in with Google" in n8n for Sheets, Gmail, Drive and Calendar.
4. **Prepare the data.** Create one Google Sheet, paste its URL into every Google Sheets node, and add tab **Action Register** with columns `action_id, meeting, task, owner, owner_email, due_date, status, last_chased`.
5. **Make it yours.** Paste your Drive folder URL into the trigger and the company secretary email into the draft node.
6. **Test it.** Upload samples/sample-board-transcript.txt into the watched folder and wait one minute. Watch every node turn green, then open the output.
7. **Switch it on.** Toggle the workflow to Active. Done.

## Design choices worth asking me about
* **Claude returns JSON only**, and a small parser keeps the workflow alive even if the model adds extra words.
* **AI reads, code decides** wherever money or rules are involved, so every number and every policy decision can be explained.
* **A human stays in the loop** for anything sent to a real person outside the team: invites, negotiations and win back emails are drafts, not auto sends.

## Loom walkthrough script (about 110 seconds)
* Hook (0 to 10 sec): "After every leadership meeting someone spends two to three hours turning notes into minutes, and then actions quietly die because nobody chases them. Let me show you how I fixed that."
* Why it matters (10 to 20 sec): "I support six C suite executives and prepare governance material for board meetings."
* Live run (20 to 60 sec): Upload samples/sample-board-transcript.txt into the watched folder and wait one minute. Switch to n8n and narrate each node as it lights up: Drive folder, Transcript, Claude minutes, Draft for approval, Action register, Daily chaser.
* Result (60 to 85 sec): Show the output (email, sheet or draft). Say: "Minutes go out the same day in a consistent format, every decision is recorded as a resolution, and owners get one friendly reminder email with everything due, so nothing rots."
* Impact (85 to 100 sec): "Estimated 14 sec per meeting, vs 30 min by hand. Measured: median of 3 runs turning a sample leadership meeting transcript into formal minutes (13."
* Close (100 to 110 sec): "The workflow is on my GitHub, ready to import. I am Bugs, and I build operations that run themselves."

---
Built by **Bhagyshree Dangle (Bugs)**, Dubai · [LinkedIn](https://linkedin.com/in/bhagyshree-dangle) · AI Ops portfolio

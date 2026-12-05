# Hiring Copilot

> Screens every CV against the job with quoted evidence, so managers only read the shortlist.

**Area:** HR operations · **Stack:** n8n Form, Extract from File, Claude, Google Sheets, Gmail · **Workflow file:** [`workflows/01-hiring-copilot.json`](../workflows/01-hiring-copilot.json)

```
Form + CV → Read PDF → Job spec → Claude scores → Sheet log → Manager brief
```

## What is this project
Screens every CV against the job with quoted evidence, so managers only read the shortlist.

## The problem it solves
A single open role can pull in 150 or more CVs. Someone reads each one for about six minutes, gets tired by CV forty, and good people slip through while weak ones get through on keywords.

## Why I built it
I ran hiring end to end at Bright Minds (a 25+ person team) and I am now sourcing MBA graduates for a management trainee program. Screening was always the bottleneck, and it was never consistent.

## How it helps
Every candidate is judged on the same must haves, with the exact CV line that proves each one. Names, age, gender and nationality are explicitly ignored. A human still decides, because the invite is only a draft.

## What it does, step by step
1. Candidate applies through a form and uploads a PDF CV
2. The CV text is extracted and the job description for that role is pulled from Google Sheets
3. Claude scores each must have as met, partial or missing, quoting evidence, and writes 3 interview questions that probe the gaps
4. Every candidate is logged with score, strengths and gaps
5. Score of 75 or more: the hiring manager gets a brief and an interview invite waits in Gmail Drafts

## Measured impact
**8 sec per CV, vs 5 to 10 min by hand.** Measured: median of 3 Claude runs scoring a sample CV against 4 must haves (7.7 sec), all 12 accuracy checks passed. Manual time is my own experience screening CVs. Across 150 CVs that is about 20 minutes instead of 12 to 25 hours. See [`benchmarks/`](../benchmarks/) for the raw results.

## Build it yourself in 15 minutes
1. **Get n8n.** Use n8n Cloud (free trial) or self host it. Use a recent n8n 1.x; these workflows were imported and checked against n8n 1.123.
2. **Import the workflow.** In n8n open Workflows, then Import from file, and pick the JSON from the `workflows` folder.
3. **Add credentials.** Click each node with a red warning and connect: Anthropic API key, Google Sheets, Gmail.
   * Anthropic: create a key at console.anthropic.com, then in n8n add an "Anthropic" credential.
   * Google: use "Sign in with Google" in n8n for Sheets, Gmail, Drive and Calendar.
4. **Prepare the data.** Create one Google Sheet, paste its URL into every Google Sheets node, and add tab **Roles** with columns `role, job_description, must_haves, hiring_manager_email`; tab **Candidates** (created automatically on the first run).
5. **Make it yours.** Add your roles to the Roles tab. Paste your booking link in the Draft interview invite node.
6. **Test it.** Open the form URL from the Candidate applies node, apply for a role that exists in Roles and upload samples/sample-cv.pdf. Watch every node turn green, then open the output.
7. **Switch it on.** Toggle the workflow to Active. Done.

## Design choices worth asking me about
* **Claude returns JSON only**, and a small parser keeps the workflow alive even if the model adds extra words.
* **AI reads, code decides** wherever money or rules are involved, so every number and every policy decision can be explained.
* **A human stays in the loop** for anything sent to a real person outside the team: invites, negotiations and win back emails are drafts, not auto sends.

## Loom walkthrough script (about 110 seconds)
* Hook (0 to 10 sec): "A single open role can pull in 150 or more CVs. Let me show you how I fixed that."
* Why it matters (10 to 20 sec): "I ran hiring end to end at Bright Minds (a 25+ person team) and I am now sourcing MBA graduates for a management trainee program."
* Live run (20 to 60 sec): Open the form URL from the Candidate applies node, apply for a role that exists in Roles and upload samples/sample-cv.pdf. Switch to n8n and narrate each node as it lights up: Form + CV, Read PDF, Job spec, Claude scores, Sheet log, Manager brief.
* Result (60 to 85 sec): Show the output (email, sheet or draft). Say: "Every candidate is judged on the same must haves, with the exact CV line that proves each one."
* Impact (85 to 100 sec): "Estimated 8 sec per CV, vs 5 to 10 min by hand. Measured: median of 3 Claude runs scoring a sample CV against 4 must haves (7."
* Close (100 to 110 sec): "The workflow is on my GitHub, ready to import. I am Bugs, and I build operations that run themselves."

---
Built by **Bhagyshree Dangle (Bugs)**, Dubai · [LinkedIn](https://linkedin.com/in/bhagyshree-dangle) · AI Ops portfolio

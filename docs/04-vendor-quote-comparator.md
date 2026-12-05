# Vendor Quote Comparator

> Claude reads messy supplier PDFs, code does the maths, and you get a ranked comparison plus a negotiation email.

**Area:** Procurement · **Stack:** n8n Form, Extract from File, Claude, Code, Gmail, Google Sheets · **Workflow file:** [`workflows/04-vendor-quote-comparator.json`](../workflows/04-vendor-quote-comparator.json)

```
Upload PDFs → Read quotes → Claude extracts → Code calculates → Claude negotiates → Ranked email
```

## What is this project
Claude reads messy supplier PDFs, code does the maths, and you get a ranked comparison plus a negotiation email.

## The problem it solves
Comparing four quotes means retyping line items from PDFs into Excel, missing hidden charges and payment terms, and rarely negotiating because there is no time.

## Why I built it
I manage vendors, billing and event budgets. Every quote comparison was a copy paste exercise with real room for expensive mistakes.

## How it helps
Totals are calculated by code, never guessed by AI. Each vendor is scored on price (60), delivery (20) and compliance (20). The negotiation email uses the competing offer without naming it, which is where the money is saved.

## What it does, step by step
1. Upload 2 to 5 quotation PDFs with your requirements
2. Claude extracts every line item, delivery time, payment terms, extra charges and missing requirements
3. Code calculates totals, spread and a weighted score
4. Claude drafts a negotiation email to the preferred vendor
5. The ranked comparison is emailed to you and logged in Google Sheets

## Measured impact
**5 sec for 3 quotes, vs 10 min by hand.** Measured: median of 3 runs extracting 3 sample quotes (5.1 sec). All 15 checks passed: every total matched to the dirham (AED 128,500, 122,000 and 136,000) and both gaps in the cheapest quote were caught. Manual time is my own experience. See [`benchmarks/`](../benchmarks/) for the raw results.

## Build it yourself in 15 minutes
1. **Get n8n.** Use n8n Cloud (free trial) or self host it. Use a recent n8n 1.x; these workflows were imported and checked against n8n 1.123.
2. **Import the workflow.** In n8n open Workflows, then Import from file, and pick the JSON from the `workflows` folder.
3. **Add credentials.** Click each node with a red warning and connect: Anthropic API key, Google Sheets, Gmail.
   * Anthropic: create a key at console.anthropic.com, then in n8n add an "Anthropic" credential.
   * Google: use "Sign in with Google" in n8n for Sheets, Gmail, Drive and Calendar.
4. **Prepare the data.** Create one Google Sheet, paste its URL into every Google Sheets node, and add tab **Quote Comparisons** (created automatically).
5. **Make it yours.** Change the weights (60, 20, 20) inside the Calculate and rank node if price matters more or less.
6. **Test it.** Open the form and upload the three PDFs in samples/quotes/. Watch every node turn green, then open the output.
7. **Switch it on.** Toggle the workflow to Active. Done.

## Design choices worth asking me about
* **Claude returns JSON only**, and a small parser keeps the workflow alive even if the model adds extra words.
* **AI reads, code decides** wherever money or rules are involved, so every number and every policy decision can be explained.
* **A human stays in the loop** for anything sent to a real person outside the team: invites, negotiations and win back emails are drafts, not auto sends.

## Loom walkthrough script (about 110 seconds)
* Hook (0 to 10 sec): "Comparing four quotes means retyping line items from PDFs into Excel, missing hidden charges and payment terms, and rarely negotiating because there is no time. Let me show you how I fixed that."
* Why it matters (10 to 20 sec): "I manage vendors, billing and event budgets."
* Live run (20 to 60 sec): Open the form and upload the three PDFs in samples/quotes/. Switch to n8n and narrate each node as it lights up: Upload PDFs, Read quotes, Claude extracts, Code calculates, Claude negotiates, Ranked email.
* Result (60 to 85 sec): Show the output (email, sheet or draft). Say: "Totals are calculated by code, never guessed by AI."
* Impact (85 to 100 sec): "Estimated 5 sec for 3 quotes, vs 10 min by hand. Measured: median of 3 runs extracting 3 sample quotes (5."
* Close (100 to 110 sec): "The workflow is on my GitHub, ready to import. I am Bugs, and I build operations that run themselves."

---
Built by **Bhagyshree Dangle (Bugs)**, Dubai · [LinkedIn](https://linkedin.com/in/bhagyshree-dangle) · AI Ops portfolio

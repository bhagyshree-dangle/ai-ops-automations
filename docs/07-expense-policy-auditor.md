# Expense Policy Auditor

> Claude vision reads receipts, coded policy rules decide, and employees hear back with the exact reason.

**Area:** Finance operations · **Stack:** Gmail trigger, Anthropic API, Code, Google Sheets, Gmail · **Workflow file:** [`workflows/07-expense-policy-auditor.json`](../workflows/07-expense-policy-auditor.json)

```
Receipt email → Split files → Claude vision → Policy rules → Claims log → Employee reply
```

## What is this project
Claude vision reads receipts, coded policy rules decide, and employees hear back with the exact reason.

## The problem it solves
Finance checks receipts one by one against a policy nobody remembers, so overspend, alcohol and old receipts slip through, and honest claims wait for days.

## Why I built it
My payroll years at ADP taught me that reconciliation errors cost real money. I cut payroll discrepancies by 20% with tighter audits. This applies the same discipline to expenses.

## How it helps
Every receipt is checked in seconds against the same rules. The policy lives in code, so every decision can be explained. Employees get a clear reason instead of a silent rejection.

## What it does, step by step
1. Employees forward receipts (photo or PDF) to an expenses mailbox
2. Claude vision extracts merchant, date, currency, total, guests and line items
3. Code converts to AED and applies the policy: meal cap per person, hotel cap per night, alcohol, receipt age, signs of editing
4. Every claim is logged in Google Sheets
5. Anything outside policy goes back to the employee with the exact reason

## Measured impact
**2 sec per receipt, vs 5 min by hand.** Measured: median of 3 runs reading a sample receipt as text (1.7 sec); reading a photo adds a few seconds. All 15 checks passed: exact total, 2 guests, alcohol caught and the meal cap breach flagged. Manual time is my own experience. See [`benchmarks/`](../benchmarks/) for the raw results.

## Build it yourself in 15 minutes
1. **Get n8n.** Use n8n Cloud (free trial) or self host it. Use a recent n8n 1.x; these workflows were imported and checked against n8n 1.123.
2. **Import the workflow.** In n8n open Workflows, then Import from file, and pick the JSON from the `workflows` folder.
3. **Add credentials.** Click each node with a red warning and connect: Anthropic API key (used by the HTTP Request node), Google Sheets, Gmail.
   * Anthropic: create a key at console.anthropic.com, then in n8n add an "Anthropic" credential.
   * Google: use "Sign in with Google" in n8n for Sheets, Gmail, Drive and Calendar.
4. **Prepare the data.** Create one Google Sheet, paste its URL into every Google Sheets node, and add tab **Expense Claims** (created automatically).
5. **Make it yours.** Edit the policy block at the top of the Apply policy rules node. Change to:expenses@yourcompany.com in the trigger.
6. **Test it.** Email samples/sample-receipt.pdf to the expenses address. Watch every node turn green, then open the output.
7. **Switch it on.** Toggle the workflow to Active. Done.

## Design choices worth asking me about
* **Claude returns JSON only**, and a small parser keeps the workflow alive even if the model adds extra words.
* **AI reads, code decides** wherever money or rules are involved, so every number and every policy decision can be explained.
* **A human stays in the loop** for anything sent to a real person outside the team: invites, negotiations and win back emails are drafts, not auto sends.

## Loom walkthrough script (about 110 seconds)
* Hook (0 to 10 sec): "Finance checks receipts one by one against a policy nobody remembers, so overspend, alcohol and old receipts slip through, and honest claims wait for days. Let me show you how I fixed that."
* Why it matters (10 to 20 sec): "My payroll years at ADP taught me that reconciliation errors cost real money."
* Live run (20 to 60 sec): Email samples/sample-receipt.pdf to the expenses address. Switch to n8n and narrate each node as it lights up: Receipt email, Split files, Claude vision, Policy rules, Claims log, Employee reply.
* Result (60 to 85 sec): Show the output (email, sheet or draft). Say: "Every receipt is checked in seconds against the same rules."
* Impact (85 to 100 sec): "Estimated 2 sec per receipt, vs 5 min by hand. Measured: median of 3 runs reading a sample receipt as text (1."
* Close (100 to 110 sec): "The workflow is on my GitHub, ready to import. I am Bugs, and I build operations that run themselves."

---
Built by **Bhagyshree Dangle (Bugs)**, Dubai · [LinkedIn](https://linkedin.com/in/bhagyshree-dangle) · AI Ops portfolio

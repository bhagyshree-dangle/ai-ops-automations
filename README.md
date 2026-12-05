# AI Ops Automations: seven back office workflows that run themselves

Seven production style n8n workflows powered by Claude, built around the operations work I have done for over ten years: hiring, governance, quality, procurement, executive support, travel and finance. Each one removes hours of manual work every week, and each comes with a step by step build guide.

| Workflow | What it does | Measured result | Case study |
|---|---|---|---|
| [Hiring Copilot](docs/01-hiring-copilot.md) | Screens every CV against the job with quoted evidence, so managers only read the shortlist. | **8 sec** per CV, vs 5 to 10 min by hand | [PDF](case-studies/01-hiring-copilot.pdf) |
| [Board Minutes Agent](docs/02-board-minutes-agent.md) | Turns a meeting transcript into formal minutes and an action register, then chases the owners. | **14 sec** per meeting, vs 30 min by hand | [PDF](case-studies/02-board-minutes-agent.pdf) |
| [Complaint RCA Agent](docs/03-complaint-rca-agent.md) | Groups a week of complaints into root causes, runs 5 whys and opens CAPA actions automatically. | **18 sec** for a batch of complaints, vs 30 min by hand | [PDF](case-studies/03-complaint-rca-agent.pdf) |
| [Vendor Quote Comparator](docs/04-vendor-quote-comparator.md) | Claude reads messy supplier PDFs, code does the maths, and you get a ranked comparison plus a negotiation email. | **5 sec** for 3 quotes, vs 10 min by hand | [PDF](case-studies/04-vendor-quote-comparator.pdf) |
| [Executive Daily Brief](docs/05-executive-daily-brief.md) | At 7am the executive gets one email: the day's priority, meeting prep, the 5 emails that matter and the news. | **11 sec** per brief, vs 10 min by hand | [PDF](case-studies/05-executive-daily-brief.pdf) |
| [Delegation Trip Planner](docs/06-delegation-trip-planner.md) | One form turns a traveller list into a visa checklist, rooming list, day by day itinerary and personal notes. | **40 sec** per trip plan, vs 40 to 60 min by hand | [PDF](case-studies/06-delegation-trip-planner.pdf) |
| [Expense Policy Auditor](docs/07-expense-policy-auditor.md) | Claude vision reads receipts, coded policy rules decide, and employees hear back with the exact reason. | **2 sec** per receipt, vs 5 min by hand | [PDF](case-studies/07-expense-policy-auditor.pdf) |

## Measured, not estimated
Every Claude step was benchmarked on fixed sample data: 3 timed runs per workflow, each answer checked by code against known correct results (exact totals, the right owners, the right flags). Across two rounds that is **54 runs and 222 of 222 checks passed**. Method and raw results: [`benchmarks/`](benchmarks/).

## Start in 2 minutes
1. Download a JSON from [`workflows/`](workflows/).
2. In n8n choose **Import from file**.
3. Follow the build guide in [`docs/`](docs/) for that workflow. Each guide explains what it is, why it exists, how it helps, every step, and includes a Loom script.

Sample test data lives in [`samples/`](samples/). Everything in it is fictional.

## How these are built
* Every workflow was imported into a real n8n instance, and every node type, version and parameter was checked against n8n's own node definitions.
* Prompts ask Claude for strict JSON, and each one has a parser fallback.
* Maths, scoring and policy rules run in code, not in the model.
* People outside the team never receive an AI message without a human approving it, except the Speed to Lead reply, which is the point of that workflow.

## Downloads
* **Case studies (PDF):** one 2 page PDF per workflow in [`case-studies/`](case-studies/), with the story on page 1 and the build guide on page 2. Best for recruiters and anyone who just wants to read.
* **Portfolio pack (PDF):** every case study in one file, in [`case-studies/`](case-studies/).
* **Workflows (JSON):** in [`workflows/`](workflows/), ready for n8n's Import from file.
* **Everything:** use the green Code button, then Download ZIP.

## Portfolio website
This repo is also a website: `index.html` sits at the root. To publish it free, open Settings, then Pages, choose Deploy from a branch, pick `main` and `/ (root)`, and save. It goes live at `https://bhagyshree-dangle.github.io/ai-ops-automations/`.

---
Built by **Bhagyshree Dangle (Bugs)** · Dubai, UAE · bhagyshreed12@gmail.com · [LinkedIn](https://linkedin.com/in/bhagyshree-dangle)

# Benchmarks

**54 timed runs, 222 of 222 accuracy checks passed** (5 Dec 2026).

## Method
- Each workflow's exact Claude prompt (the same text that is in the n8n JSON) was run 3 times in parallel on fixed, fictional sample data.
- Every call was timed end to end, from request sent to full answer received.
- Code then checked each answer against known correct results, for example that the three quotes total exactly AED 128,500, 122,000 and 136,000, that every action in the minutes has the right owner, and that alcohol on the receipt is caught.
- Two full rounds were run. Round 1's Hiring Copilot timing is excluded because it included waiting for a permission click; its accuracy checks are included.
- Times cover the Claude step only. Reading files, writing to Sheets or HubSpot and sending email add a few seconds.

## Round 2 results

| Workflow | By hand (my experience) | With Claude, median (range) | Checks passed |
|---|---|---|---|
| Hiring Copilot | 5 to 10 min per CV | **7.7 sec** (6.9 to 14.2) | 12/12 |
| Board Minutes Agent | 30 min per meeting | **13.7 sec** (13.0 to 24.7) | 12/12 |
| Complaint RCA Agent | 30 min for about 20 complaints (benchmark batch: 12) | **18.3 sec** (17.8 to 36.2) | 12/12 |
| Vendor Quote Comparator | 10 min for 3 quotes | **5.1 sec** (5.0 to 9.8) | 15/15 |
| Executive Daily Brief | 10 min per brief | **11.0 sec** (10.8 to 20.8) | 12/12 |
| Delegation Trip Planner | 40 to 60 min per trip | **39.9 sec** (26.8 to 64.8) | 12/12 |
| Expense Policy Auditor | 5 min per receipt (benchmark used receipt text, not a photo) | **1.7 sec** (1.6 to 3.3) | 15/15 |
| Speed to Lead (Claude step) | 5 min per lead | **5.4 sec** (5.3 to 10.9) | 12/12 |
| Closed Lost Win Back | not measured | **4.0 sec** (3.5 to 7.4) | 9/9 plus cold deal correctly scored 8 (wait) |

Raw summary: [`results.json`](results.json).

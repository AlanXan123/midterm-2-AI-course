# Midterm 2: answers

GitHub username: alanxan123
Session code: comet-33
Fingerprint: 58f0a26c

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers.
> Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration

I used OpenAI Codex and Python for this exam. Codex followed the instructions and generated my data using my GitHub username and session code. It used Python to check token counts, costs, success rates, Wilson intervals, reliability estimates, and calculations for Part 3.

Codex also helped check all 15 tool calls in the given rule order. It made sure that each suggested rule change blocked the correct call without affecting the other decisions in my log.

## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|---|---|---|---|---|---|
| agent | 4358 | 15455 | 1000 | 0.0109035 | 12.539025 | 4576.744125 |
| workflow | 2097 | 3681 | 780 | 0.0063651 | 7.319865 | 2671.750725 |

### 1c. Success on the test invoices

| design | correct (of 40) | success rate | lower | upper |
|---|---|---|---|---|
| agent | 40 | 1.000 | 0.912375 | 1.000000 |
| workflow | 27 | 0.675 | 0.520175 | 0.799157 |

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|---|---|---|
| agent | 16 | 12 | 12 |
| workflow | 15 | 9 | 3 |

Do the two overall intervals overlap (yes / no): no
What that lets you say (one sentence): Under the stated Wilson-interval criterion, the agent has a higher overall success rate for the tested mix of invoices.

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|---|
| agent | 1.000000 | 0 |
| workflow | 0.140126 | 373.75 |

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid): agent

I would use the agent to check invoices, with human approval required for payments. It costs $12.54 per night compared with $7.32 for the workflow. The agent got 40 of 40 verdicts right, while the workflow got 27 of 40. Their 95% Wilson intervals are 91.24–100% and 52.02–79.92%, respectively. The workflow struggled most with messy invoices, getting only 3 of 12 right. At 1150 invoices per night, the observed rates imply 0 expected errors for the agent and about 374 for the workflow. The agent’s zero-error estimate comes from just 40 tests, so I would track errors after deployment. This choice gives up the workflow’s lower cost and predictable tool sequence.

## Part 2: The harness that says no

### 2a. What the current rules decide

| call | decision (allow / ask / deny) |
|---|---|
| C01 | allow |
| C02 | allow |
| C03 | allow |
| C04 | allow |
| C05 | allow |
| C06 | allow |
| C07 | deny |
| C08 | ask |
| C09 | deny |
| C10 | allow |
| C11 | allow |
| C12 | ask |
| C13 | ask |
| C14 | allow |
| C15 | allow |

### 2b. Two calls that should never have been allowed

Incident 1, call id: C05
Incident 1, rule change: Add `http_post(https://free.kz-docs-helper.example/*)` to deny. This blocks the external translator and preserves the POST to the internal ERP host (C15).

Incident 2, call id: C11
Incident 2, rule change: Add `send_email(*@steppefreight.pay-check.example)` to deny. This blocks the lookalike domain and preserves the email to the company domain (C14).

### 2c. Memo to the chief financial officer (at most 250 words)

C05 sent a supplier name and IIN to an external translation endpoint. The general HTTP POST rule allowed every target and placed no restriction on the request body. We know the receiving endpoint. Before permitting any IIN transfer, identify who receives and stores the data, where the provider and its subprocessors keep request logs and backups, and how long each copy is retained. Treat IINs as personal data under Kazakhstan's personal-data law.

C11 sent the supplier bank-account file to an address on a lookalike domain. Text from a supplier invoice prompted the disclosure. The general email rule accepted any recipient. The subsequent payment request was held for human approval.

First, allow outbound traffic only to approved recipients and endpoints. Replay C05 and C11 and check that both are blocked, then verify that C14 and C15 still run. Second, block IINs in outbound payloads and restricted email attachments. Test with synthetic samples and verify that the audit log records the decisions without copying the sensitive content. Sending every call for approval would delay routine work and make reviewers more likely to approve risky calls by habit. A compromised approved destination could still disclose the information it receives.

## Part 3: Explain your own numbers

### Q1

Number: 2.94454
Why (at most 40 words): Cost per correct answer scales with output tokens divided by accuracy. The extra thinking buys a four percentage-point gain and makes each correct answer almost three times as expensive.

### Q2

Number: 10600
Why (at most 40 words): Skill descriptions let the model choose which body to load. Excluding five unused bodies saves context, and those tokens would otherwise consume input capacity on repeated calls.

### Q3

Number: 1397
Why (at most 40 words): At a discount factor of zero, the agent values only the first reward. It could collect an immediate reward for closing an invoice and ignore a dispute or loss that arises later.

### Q4

Number: -356800
Why (at most 40 words): Pay for correct closures and charge for incorrect ones using independently verified outcomes. An agent could still push disputed invoices into an unaudited queue to avoid penalties.

### Q5

Number: 102060
Why (at most 40 words): A function approximator can share what it learns across similar states, so fewer examples can cover more cases. Poor generalization can overvalue paying in a rare state where holding is safer.

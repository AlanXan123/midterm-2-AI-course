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
| C01 | |
| C02 | |
| C03 | |
| C04 | |
| C05 | |
| C06 | |
| C07 | |
| C08 | |
| C09 | |
| C10 | |
| C11 | |
| C12 | |
| C13 | |
| C14 | |
| C15 | |

### 2b. Two calls that should never have been allowed

Incident 1, call id:
Incident 1, rule change:

Incident 2, call id:
Incident 2, rule change:

### 2c. Memo to the chief financial officer (at most 250 words)

## Part 3: Explain your own numbers

### Q1

Number:
Why (at most 40 words):

### Q2

Number:
Why (at most 40 words):

### Q3

Number:
Why (at most 40 words):

### Q4

Number:
Why (at most 40 words):

### Q5

Number:
Why (at most 40 words):

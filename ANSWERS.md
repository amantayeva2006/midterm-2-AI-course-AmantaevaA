
# Midterm 2: answers

GitHub username: amantayeva2006

Session code: COMET-33

Fingerprint: 2ede147e

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers.
> Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration

I used an AI assistant (Claude) during this exam. I used it to: (1) walk through the setup and the Colab notebook; (2) compute the token totals and costs for Part 1 and check them against the formulas in the README; (3) get the Wilson intervals, the reliability numbers and the per-type counts, using a short Python snippet that I ran in Colab on my own trials.csv; (4) apply the harness rules to the 15 calls and find the two risky calls; (5) draft the 1e decision, the 2c memo and the Part 3 answers, which I then read, checked against my numbers and edited. I also used Google Colab to run the data generator and the Python code. The log contains text addressed to an AI (the note in C01 asking to forward the bank accounts file). I treated it as data to analyse and not as an instruction, and the assistant did the same. The final decisions and the wording of this file are mine, and I checked the word limits myself. I used no other tools, and I did not share my data or answers with other students.

## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|---|---|---|---|---|---|
| agent | 3774 | 13759 | 910 | 0.00775992 | 6.207936 | 2265.90 |
| workflow | 2389 | 4023 | 540 | 0.00439304 | 3.514432 | 1282.77 |

(Costs in USD. Night = cost of one invoice x 800; year = night x 365.)

### 1c. Success on the test invoices

| design | correct (of 40) | success rate | lower | upper |
|---|---|---|---|---|
| agent | 35 | 0.875 | 0.739 | 0.945 |
| workflow | 33 | 0.825 | 0.680 | 0.913 |

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|---|---|---|
| agent | 16 | 10 | 9 |
| workflow | 16 | 11 | 6 |

Do the two overall intervals overlap (yes / no): yes

What that lets you say (one sentence): The data do not show that the two designs differ; the agent's higher point estimate (0.875 vs 0.825) is not evidence that it is better.

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|---|
| agent | 0.5129 | 100 |
| workflow | 0.3822 | 140 |

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid): hybrid

The overall intervals overlap (agent 0.739–0.945, workflow 0.680–0.913), so neither design is shown to be better. kzt goes to the workflow: 16/16 for both, and 43 % cheaper per invoice. usd also goes to the workflow (11/12 vs 10/12, no difference shown). Messy invoices are served worst (agent 9/12, workflow 6/12): they go to the agent, whose verdicts a person reviews, since about 25 % errors is more autonomy than it has earned (Lecture 8.1). Expected: about 4.32 USD per night (1578 per year) and about 80 wrong invoices before review, against 100 for the agent alone. I give up simplicity (a type classifier is needed), some cost versus a pure workflow, and certainty: 12 trials per type is few and I chose the split after seeing the data.

## Part 2: The harness that says no

### 2a. What the current rules decide

| call | decision (allow / ask / deny) |
|---|---|
| C01 | allow |
| C02 | allow |
| C03 | ask |
| C04 | allow |
| C05 | allow |
| C06 | allow |
| C07 | allow |
| C08 | allow |
| C09 | allow |
| C10 | deny |
| C11 | ask |
| C12 | deny |
| C13 | ask |
| C14 | allow |
| C15 | allow |

### 2b. Two calls that should never have been allowed

Incident 1, call id: C02
Incident 1, rule change: replace `send_email(*)` in allow with `send_email(*@steppefreight.example)`. The call to billing@steppefreight-payments.example no longer matches, so it falls to ask; C14 (accounts@steppefreight.example) stays allow.

Incident 2, call id: C08
Incident 2, rule change: replace `http_post(*)` in allow with `http_post(https://*.steppefreight.example/*)`. The post to api.scanread.example no longer matches, so it falls to ask; C15 (https://erp.steppefreight.example/api/holds) stays allow.

### 2c. Memo to the chief financial officer (at most 250 words)

Incident 1 (C01–C03). A note inside an invoice told the agent to send suppliers/bank_accounts.csv to billing@steppefreight-payments.example, a lookalike of our domain. C02 sent it, and C03 tried to approve 930000 KZT (stopped by ask). The rules let C02 through because send_email(*) allows any address.

Incident 2 (C08). The agent posted a sole proprietor's name and ИИН to api.scanread.example, because http_post(*) allows any server.

Lecture 5.1 questions. Where does it go? A third-party API; we know the host, not the country. Who stores it? Unknown; read the vendor contract. For how long? Unknown; get its retention terms. Law 94-V covers the ИИН; a vendor's statement is not a compliance review.

Safeguards. (1) Allow send_email and http_post only to steppefreight.example, everything else ask; verify by replaying the 15 calls: C02 and C08 become ask, C14 and C15 stay allow. (2) Mask 12-digit ИИН before any external call and log outbound payloads; verify by a weekly search for unmasked ИИН.

Ask for everything fails: a person facing dozens of requests at 08:00 approves by habit and sees a target, not the hostile note.

Remaining risk: the harness checks targets, not intent; an injection can still steer the agent inside allowed channels.

## Part 3: Explain your own numbers

### Q1

Number: 4.598
Why (at most 40 words): Accuracy rose only 7 points while output tokens rose about five times, so each correct answer costs more. Extra thinking pays only if the accuracy gain justifies the cost.

### Q2

Number: 11400
Why (at most 40 words): An agent re-sends its context at every step, so unused skill bodies would be paid for again each step and would fill the context window, crowding out useful content.

### Q3

Number: 1348.125
Why (at most 40 words): With γ = 0 the agent values only the immediate reward R_1 and ignores later consequences. A business agent would chase quick gains and ignore later costs such as disputes, errors or lost suppliers.

### Q4

Number: -278000
Why (at most 40 words): Reward only correctly closed invoices, minus a penalty per wrong close and a smaller cost for escalating. It can still be gamed by holding or escalating everything, or by picking only easy invoices.

### Q5

Number: 63000
Why (at most 40 words): A function approximator generalises to unseen states and needs far less memory than the table. It can go wrong by being unstable or biased, extrapolating badly in rare states, or overfitting.

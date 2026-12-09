# 07. Experiment protocol

## 1. One iteration

```mermaid
sequenceDiagram
    participant A as Author
    participant P as Preregistration (manifest)
    participant H as Harness (Z7/Z4/Z3)
    participant O as Oracle (Z11)
    participant L as Ledger (Z8)
    participant M as MATTER
    A->>P: question, prediction, falsifier, thresholds
    P->>P: hash manifest, commit
    P->>H: start with frozen manifest
    H->>O: candidate results
    O-->>H: evaluation without disclosing oracle
    H->>L: all trials, including failures and breakdowns
    L->>A: report what worked, what failed, what was untested, cost
    A->>M: iteration + decision + claims following MATTER process
```

## 2. Minimum preregistration contents

Use [the preregistration manifest](templates/prereg_manifest.yaml).

- Question and ID (R/M/Q).
- Directional prediction **and** acceptable interpretations, including a tie.
- Falsifier.
- Factors, levels, exclusions and sampling method.
- Tasks/cases with hashes and a separate held-out set.
- Exact model versions, tools and seeds.
- One or two primary metrics and secondary metrics.
- Correctness, non-inferiority and budget thresholds.
- Selection rule between stages.
- Multiple-comparison correction.
- Stopping rule (budget, safety).

## 3. Statistics

| Situation | Method |
|---|---|
| Binary success, paired tasks | McNemar's test / logistic regression with a random task effect |
| Tokens (skewed) | Medians, bootstrap intervals, mixed model on log(tokens) with a task effect as in Tokenmaxxing |
| Multiple comparisons in S1–S3 | Exploratory only. No significance claims. |
| S4 | One preregistered primary hypothesis. Apply Holm correction to secondary hypotheses, if any. |
| Non-inferiority | Prespecified margin δ for Pass@1 (candidate: 5 percentage points, **[DECISION]**) |
| Lack of significance | Insufficient to establish equivalence. Report the interval. |

## 4. Outcome statuses

`accepted`, `rejected`, `unresolved`, `infrastructure_error`, `out_of_scope` (e.g. 32-entity limit), `not_covered` (variant does not support the task, distinct from model failure).

## 5. Iteration report

Use the fixed structure from MATTER and LAMB §22.3: what works / what fails / what was untested / cost (tokens, time, money) / how the hypothesis changes / next question. For negative results and ties, include a separate section entitled **“What this negative result may hide.”**

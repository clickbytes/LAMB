# 08. Roadmap

Week estimates assume one person working with agents and are indicative. Phases may overlap where dependencies allow.

## 1. Phases and exit criteria

| Phase | Scope | Main outputs | Exit criterion | Approx. weeks |
|---|---|---|---|---|
| **P0 Decisions** | Criterion 4 verdict, M01 (`conventions_added`), T-0005, L3 notation, δ margin, budget | Recorded decisions (MATTER `decisions/`, LAMB D-xx) | All **[DECISION]** items in file 10 resolved or explicitly deferred | 0–1 |
| **P1 Read adapters and harness** | Z1, Z2, Z3, Z8, Z9, Z10, Z11, Z7 | MATTER export, runnable core, protected harness | Invariant tests from file 04 §3 pass. S0 smoke test without paid calls. | 1–4 |
| **P2 MATTER tournament + EL-1/EL-2** | Z4, Z12, Q-0030, two outside cases, EL-1 on three operations | Matrix of up to 576 cells, candidate programs | Close iteration under MATTER rules and report tie/gain/loss | 3–8 |
| **P3 LAMB-Bench S1–S2** | Six surfaces, nine factors | Factor-effects model, 48 configurations | Exploratory report without significance claims | 5–10 |
| **P4 OmniThreads bridge + LAMB knowledge** | Z5, Z6, one task from TaskSpec to Acceptance | Working end-to-end example | Replay the run, verify no duplicate evidence (M10) | 8–12 |
| **P5 LAMB-Bench S3–S4** | 12 → 4 configurations + B1, B2, held-out set | Confirmatory result | Run preregistered S4 test and record outcome regardless of direction | 10–14 |
| **P6 Experience engine and promotion** | EL-5, EL-6, EL-7, recipes with amortization | Versioned catalog and routing | G(n) > 0 without contract regressions | 14–20 |
| **P7 Training (optional)** | SFT/distillation → RLVR on a model with accessible weights | Fine-tuned model | Held-out evaluation and comparison with improving tools instead of training | Conditional |
| **P8 Research as a program** | ScientificMethod@1 on MATTER ledger | Controlled hypothesis graphs | Preregistration, replay, correct failure statuses | Conditional |

## 2. Dependency graph

```mermaid
flowchart TD
    P0[P0 Decisions] --> P1[P1 Adapters + harness]
    P1 --> P2[P2 MATTER tournament + EL-1/EL-2]
    P1 --> P3[P3 LAMB-Bench S1-S2]
    P2 --> P4[P4 OmniThreads bridge + LAMB knowledge]
    P3 --> P5[P5 LAMB-Bench S3-S4]
    P4 --> P6[P6 Experience + promotion]
    P5 --> P6
    P6 --> P7[P7 Training - optional]
    P6 --> P8[P8 Research as a program]
    P2 --> P8
    P7 -. if worthwhile .-> P8
```

## 3. Timeline (ASCII Gantt, weeks)

```text
week      0    2    4    6    8   10   12   14   16   18   20
P0        ██
P1         ████████
P2                ██████████
P3                     ██████████
P4                               ████████
P5                                    ████████
P6                                              ████████████
P7                                                   ░░░░░░░░ (conditional)
P8                                                   ░░░░░░░░ (conditional)
```

## 4. Conditions for stopping or changing course

| Signal | Response |
|---|---|
| P2: seven ties become ten, including outside cases and adversarial baselines | Author narrows part 2 (option A) or ends the core research direction |
| P3: L1/L2 fail to beat B1 on both tokens and correctness | Record a tie. Consider “same price, more guarantees” only if recorded in P0. |
| P5: B2 (Anka-like) ≥ L2 | LAMB adds no advantage over a small DSL. Consider option A in LAMB §9.3 (extend FluNET). |
| Any phase: reward hacking detected in > X% of EL trials | Suspend EL in the affected area and strengthen Z10/Z11 |
| S0 cost > 3× the assumed 2,000 tokens/trial | Recalculate the budget before S1 |

# 11. Agent instructions (handoff)

Paste the following block into an agent session. For this plan it supersedes the handoff in LAMB v0.0.4 §22.4.

```text
You are working on the MATTER + LAMB programme (plan-0.1, 2026-12-09).

READ FIRST, in this order, before changing anything:
1. This package: README.md, 00_SUMMARY.md, 01_CURRENT_STATE.md, 10_RISKS_AND_DECISIONS.md.
2. In clickbytes/MATTER: AGENTS.md, HYPOTHESIS.md, build/BRIEF.md, docs/FRAMEWORK.md.
   MATTER's own rules override this package wherever they conflict.
3. Check which decisions DEC-01..DEC-10 the author has recorded. Do not act on an
   undecided one; do the preparatory work and stop at the decision.

HARD RULES
- Never write or change MATTER records (claims/, questions/, decisions/, sources/,
  iterations/, tasks/) outside MATTER's own process (python build.py --check,
  a version, a decision). Enforced-learning agents produce CANDIDATES and EVIDENCE,
  never statuses.
- A result against a part of the hypothesis is met by a decision that narrows it,
  never by rereading the part.
- Freeze a manifest (templates/prereg_manifest.yaml) before any run that can be
  scored. Record every attempt, including failures, timeouts and infrastructure errors.
- Oracles and held-out sets live outside the candidate's workspace (Z11). The
  verifier runs outside the candidate's container (Z10). No network, no Git history
  in candidate workspaces.
- No paid model calls before the S0 smoke test passes and DEC-06 is recorded.
- No external writes, publication, training or deployment without explicit author
  approval for that act.
- No invented measurements, no novelty claims, no AI output treated as evidence.
- Ties and negative results are valid results. Each report has a section
  "what this negative may hide".

ORDER OF WORK (phase P1 first)
Z1 matter-export -> Z2 matter-query -> Z3 nova-run -> Z9 token-meter -> Z10 sandbox
-> Z11 oracle-vault -> Z8 exp-ledger -> Z7 academy-harness -> S0 smoke test.
Each shim: spec from templates/adapter_spec.md, invariant tests from 04_ADAPTERS.md §3.

REPORT after each unit of work: what works, what fails, what was not tested,
cost (tokens, time), what changes in the hypothesis, next highest-value question.
```

## Agent roles

| Role | May | May not |
|---|---|---|
| Builder (adapters) | Write Z1–Z12 code and tests | Modify MATTER records |
| Case writer | Propose cases (EL-3) | Evaluate own cases |
| Baseline adversary (EL-2) | Write baselines | See references |
| Core synthesizer (EL-1) | Propose NOVA programs | Change the core or test driver |
| Verifier | Run the oracle | Be the same agent as the builder |
| Recorder | Draft a MATTER iteration | Approve decisions |
| Author (human) | Decide, issue verdicts, approve | — |

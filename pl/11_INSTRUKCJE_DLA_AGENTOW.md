# 11. Instrukcje dla agentów (handoff)

Blok do wklejenia agentowi. Zastępuje handoff z LAMB v0.0.4 §22.4 dla tego planu.

```text
You are working on the MATTER + LAMB programme (plan-0.1, 2026-12-09).

READ FIRST, in this order, before changing anything:
1. This package: README.md, 00_STRESZCZENIE.md, 01_STAN_FAKTYCZNY.md, 10_RYZYKA_I_DECYZJE.md.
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
Each shim: spec from templates/zawleczka_spec.md, invariant tests from 04_ZAWLECZKI.md §3.

REPORT after each unit of work: what works, what fails, what was not tested,
cost (tokens, time), what changes in the hypothesis, next highest-value question.
```

## Podział ról agentów

| Rola | Może | Nie może |
|---|---|---|
| Builder (zawleczki) | pisać kod Z1–Z12, testy | dotykać rekordów MATTER |
| Case writer | proponować przypadki (EL-3) | oceniać własnych przypadków |
| Baseline adversary (EL-2) | pisać baseline’y | widzieć referencji |
| Core synthesizer (EL-1) | proponować programy NOVA | zmieniać rdzenia ani drivera testów |
| Verifier | uruchamiać oracle | być tym samym agentem co builder |
| Recorder | przygotować szkic iteracji MATTER | zatwierdzić decyzji |
| Autor (człowiek) | decyzje, werdykty, akceptacje | — |

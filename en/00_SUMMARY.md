# 00. Summary

## Objective

Develop **MATTER** (a ledger of knowledge, evidence and research on NOVA's small, fixed relational core) and the surrounding layers, from small adapters to LAMB and Academy. The aim is to:

1. Run preregistered studies from the first week.
2. Use **Enforced Learning** (EL) wherever an independent oracle can verify the outcome.
3. Search as many variants as practicable while controlling the risk of selecting a false winner.

## Starting point

MATTER 0.33.0 has 84 standing claims and 33 releases, but has **tied the strongest baseline seven times in a row** (SQL, Datalog, recursive queries). Criterion 4 (“emptiness”) in `HYPOTHESIS.md` says that if an existing method handles every case equally well, the author must decide whether to narrow or stop this line of research. This decision remains open and comes first in MATTER's queue.

**The plan therefore starts with the author's decision (phase P0).** Three options are proposed in [03. MATTER development](03_MATTER_DEVELOPMENT.md).

| Option | Meaning | Risk |
|---|---|---|
| **A. Narrow the scope** | Use MATTER as a semantic and methodological layer (ledger) for LAMB/OmniThreads. Record a decision to defer or narrow part 2 (the core). | Loss of the most original part |
| **B. Final decisive series** | Three iterations using cases **written by others** and **adversarial baselines**, including baselines produced with EL | Further ties would provide strong evidence of emptiness |
| **C. A and B in parallel** (recommended) | Integrate LAMB using part 1 (host semantics) while giving the core a final fair test | Requires two separate tracks with distinct claims |

## Rethinking the “largest number of permutations”

- These are combinations of factor levels. The order of the factors is immaterial.
- LAMB-Bench has **46,656** configurations, **23,904** meaningful ones. With 32 tasks and three repetitions, this gives **2,294,784 trials**, or about 4.6 billion tokens at 2,000 per trial. Exhaustive testing is impractical.
- More comparisons increase the chance of an accidental winner (winner's curse, multiple comparisons). This is precisely the post-hoc selection error MATTER seeks to prevent.
- Screen broadly at low cost, then confirm a few candidates in depth. The staged plan calls for 8,704 trials (0.38% of the full trial count), with confirmation on a held-out task family.
- MATTER experiments are deterministic and inexpensive (no LLM), making a full factorial design feasible: 576 cells across case, baseline, encoding and case author.

```text
Planned LLM trials (█ = 250 trials)
S1 screening   4608  ██████████████████▍
S2 halving     2304  █████████▏
S3 refine      1152  ████▌
S4 confirm      640  ██▌
total          8704
full space 2,294,784 (≈ 9,179 × █)
```

## Where Enforced Learning fits

| Area | EL? | Oracle |
|---|---|---|
| EL-1 Program synthesis for NOVA (≤32 entities, 6 instructions) | **Yes — strongest candidate** | Core execution and independent reference |
| EL-2 Adversarial baselines for MATTER | Yes | Case reference |
| EL-3 Generating discriminating cases | Limited | Requires author review |
| EL-4 MATTER record hygiene | Gates only | `build.py --check` |
| EL-5 LAMB binding and repair | Yes | Binder and task oracle |
| EL-6 Recipe promotion | Yes | Contract tests and independent verifier |
| Claim status, novelty, criterion 4 verdict, scientific truth | No | Human decision, no oracle |

## Phases

P0 decisions → P1 read adapters → P2 MATTER tournament and EL-1/EL-2 → P3 LAMB-Bench S1–S2 → P4 OmniThreads bridge → P5 S3–S4 confirmation → P6 experience engine and promotion → P7 optional training → P8 research as a program. See [the roadmap](08_ROADMAP.md) for dependencies and exit criteria.

## In plain language

MATTER has tied conventional databases seven times. Before building a system around it, decide whether to give it a final test on other people's tasks against strong opponents or use it as a method for keeping scientific records. The proposal favors pursuing both in parallel. Testing variants works like recruitment: screen many quickly, examine a few closely, and finish with tasks the candidates have never seen.

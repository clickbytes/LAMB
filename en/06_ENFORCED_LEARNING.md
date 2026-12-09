# 06. Enforced Learning: where and how

**Working definition (LAMB §16):** a family of methods that require an AI proposal to face a verifiable outcome: execute → check → repair → record experience → optionally train weights. Enforced Learning (EL) is the research program's name, not an established ML method.

## 1. Eligibility test

An area qualifies only if **all four conditions** hold:

1. The oracle is independent of the candidate (different code, different author).
2. The oracle is deterministic or has known, low noise.
3. The candidate cannot read or modify the oracle.
4. Success produces a candidate or evidence without automatically changing scientific knowledge status.

## 2. Areas of application

| ID | Area | Oracle | Reward (gates × efficiency) | Hacking risk | Verdict |
|---|---|---|---|---|---|
| EL-1 | NOVA core program synthesis (tuples, arithmetic, graph readers) | Z3 execution + independent Python reference | `A = halted ∧ correct_all ∧ no_host_work`. `R = A·(w1 + w2·(1 − entities/32) + w3·(1 − instr/limit))` | Low: closed core, 6 instructions | **YES — priority** |
| EL-2 | Adversarial baselines (agent aims to beat or tie the form) | Case reference (Z11) | `A = correct_all`. `R = A·(1 − conventions_added/k)` | Medium: check case variants for hardcoded answers | **YES** |
| EL-3 | Generating discriminating cases | Incomplete: humans judge whether cases are contrived | Gates only: finite, frozen case with a reference, blind review | High: generator may favor the form | **LIMITED**: generate without rewards, author or external reviewer selects |
| EL-4 | MATTER record hygiene (format, references, extent of source review) | `build.py --check` | Gate only | Low | **Gates only**, no optimization |
| EL-5 | LAMB binding and repair (Academy curriculum 01–07) | Binder + task oracle | `A·(w1 + w2·E_tokens + w3·E_repairs)` | Medium: use protections from review §6 | **YES** |
| EL-6 | Recipe/capability promotion | Contract tests + independent verifier + amortization G(n) | Gates + G(n) > 0 | Medium | **YES** (candidates for approval) |
| EL-7 | Model routing / granularity | Academy measurements | Cost of a correct result | Low | **YES** (bandit, no weight training) |
| — | Claim status, novelty, criterion 4, scientific conclusions, truth of hypotheses | None | — | — | **NO** |

## 3. Loops

```mermaid
flowchart LR
    subgraph FAST[Fast loop - within a trial]
        G[proposal] --> C[check/run] --> V{oracle}
        V -- failure with budget left --> R[repair] --> C
    end
    subgraph EXP[Experience loop - between trials]
        V -- result --> L[(Z8 ledger)]
        L --> RET[retrieve similar cases]
        RET --> G
    end
    subgraph TRAIN[Training loop - optional]
        L --> DS[curate verified licensed examples]
        DS --> SFT[SFT / distillation]
        SFT --> RL[RLVR - cost optimization only]
        RL --> HO[held-out]
    end
```

Order suggested by the research: ICL → SFT/distillation → RLVR. Always report both pass@1 and pass@k at large k.

## 4. EL-1 in detail (best first candidate)

The core is small and closed (6 instructions, 32 entities), outcomes admit a binary check, and MATTER already showed encoding can change reach by an order of magnitude. A unary table of three hydrogen levels exceeds 32 entities (C-0045), whereas in-place bit addition lets orbital counting reach level 63 (C-0056). This resembles AlphaDev-style search for short programs.

Protocol:

1. List target operations from C-0013–C-0083: sum, product, comparison, dependency reader, orbital counting.
2. For each, provide a Python reference in Z11, freeze the test inputs and keep inputs hidden.
3. Have an LLM propose programs and apply local mutations (instruction substitution, order, entity reuse).
4. Execute in Z3 and reward according to the table.
5. The best programs become **candidates** for MATTER computation claims through the normal record process with Z3 evidence.
6. Measure whether programs move the boundaries in C-0031/C-0056, e.g. multiplying larger numbers in 32 entities.

EL-1 may strengthen part 2 of the hypothesis by fitting more in the core. Criterion 4 concerns advantage over baselines, a separate question from capacity.

## 5. EL-2 in detail

Give MATTER the strongest possible opponent. An agent receives a case and writes a SQL/Datalog/Python baseline that returns the reference answer with as few conventions as possible. If even an optimized opponent needs more conventions, the form has a genuine advantage under criterion 4. Otherwise the tie carries weight.

Check case variants with changed names, ordering and additional items to detect hardcoded answers.

## 6. Shared protection against reward hacking

See [Prior art](13_RESEARCH_PRIOR_ART.md) §6 for the full list. Minimum protections:

- Keep the oracle in Z11 and run the verifier outside the candidate container (Z10).
- Reset the entire tree. Exclude Git history and network access.
- Vary inputs and hold out task families.
- Use an LLM judge as a second detector alongside independent checks.
- Promote a change to weights or strategy only after held-out evaluation (S4).

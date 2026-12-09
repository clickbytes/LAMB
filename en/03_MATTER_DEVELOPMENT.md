# 03. MATTER development

## 1. Decision point: criterion 4

Under criterion 4 in `HYPOTHESIS.md`, the direction is empty if, after three consecutive iterations, no claim sharper than the formulation has been recorded and tested, **or every tested case is handled equally well by an existing method with no gain in what is made explicit**. The author then decides whether to narrow or stop.

The second condition holds for all seven cases with a baseline (C-0080, C-0084, C-0086). The first does not: sharper claims exist (C-0061 lists 13 tested refinements). The verdict belongs to the author.

**MATTER principle binding on this plan:** “A result against a part is met with a decision that narrows that part, never with a reinterpretation.” Track A therefore requires a **recorded decision narrowing the scope**. Describing MATTER as having always been about methodology would violate the principle.

### Three options

```mermaid
flowchart TD
    V{Criterion 4 verdict\nauthor} --> A[A: Narrow scope\ndefer or narrow part 2]
    V --> B[B: Decisive series\n3 iterations, external cases,\nadversarial baselines]
    V --> C[C: A and B in parallel]
    V --> S[Stop this line of research]
    B --> B1{Gain on ≥1 outside case\nunder rule I-0027?}
    B1 -- yes --> CONT[Continue part 2\nnew refinement]
    B1 -- no --> A
    C --> A
    C --> B
```

| | A | B | C (recommended) |
|---|---|---|---|
| Core | Limit its role to logging calls | Final series | Final series |
| LAMB integration | Immediately on part 1 (host) | After the series | Immediately on part 1 |
| Claims | New decision `formulation: changed` | Unchanged until series ends | Separate claim tracks |
| Cost | Low | Medium | Medium |

## 2. Research tracks

| Track | Goal | First steps | EL? |
|---|---|---|---|
| **MT-1 Discrimination** | Cases that could break the ties | Q-0030, cases from other lab projects and outsiders, baselines written by someone who *wants* to win | EL-2, EL-3 |
| **MT-2 Core limits** | What actually fits in 32 entities / 6 instructions | Synthesize programs for tuples, numbers and graph readers with an oracle. Compare with NOVA-X. | **EL-1** |
| **MT-3 Consolidation** | Move from checked to derived and establish novelty through literature | Q-0032, T-0006 (full texts), Q-0003, Q-0013 | No |
| **MT-4 Integration** | MATTER as the knowledge layer for LAMB/OmniThreads | Z1 export, Z2 queries, Z5 bridge | No (engineering) |
| **MT-5 Physics** | Q-0009 hydrogen → Q-0010 molecule | Low priority (D-0007) | No |
| **MT-6 Q-0031 compression** | “Pages of mathematics” → small statement, starting with AVED | Freeze catalog before comparison, share measure with NOVA | Partially (candidate generation) |

## 3. Why ties occur and how to design cases that might break them

Examine negative results on the principle that they can conceal an answer.

| Observation | Implication | Consequence for case design |
|---|---|---|
| I-0033: reachability cannot distinguish methods with equal reach | A tie is guaranteed when both sides can compute the answer | Ask how many conventions the baseline needs to avoid errors |
| The project wrote the cases that tied | The case author knows the solution in both forms | Use other authors' cases (already queued) |
| The same team wrote the baselines | They may know the trap and be unusually strong, or be too weak | Report both a naive baseline (a practitioner's first attempt) and an adversarial one (the best possible) |
| C-0078: the convention column is correct if and only if… | The conditions under which the baseline works have been proved | Design cases **outside those conditions** and preregister the deliberate boundary test to avoid tailoring it to the result |
| The core has 32 entities | Some cases do not fit | Classify a size-only failure as a scope limit under the “failure caused only by size” rule |

**Candidate metric for preregistration:** `conventions_added` counts the conventions, columns, flags or rules the baseline must add to a naive schema to return the reference answer on every item. Report alongside `host_work_counted`. A correctness tie with `conventions_added > 0` for the baseline and `= 0` for the form counts as a gain in explicitness under criterion 4 **only if the rule is recorded and accepted by decision before the first run**. MATTER already measures something similar in Q-0033 (“with no more conventions than the best baseline”).

## 4. Baseline tournament (full factorial design)

MATTER experiments are deterministic and cheap enough to justify examining every combination.

| Factor | Levels | n |
|---|---|---|
| case | Q-0030, Q-0031a (AVED closure), Q-0031b (CMB independence), Q-0031c (replaced assumption), T-0008a (observation order), T-0008b (step vs observation), EXT1, EXT2 | 8 |
| baseline | sql_null, sql_flags_fk, datalog_souffle, python_dict, belnap4_impl, asp_clingo, owl_reasoner, adversarial_llm_written | 8 |
| core_encoding | direct, tree, chain_bits_inplace | 3 |
| case_author | self, lab_other, external | 3 |
| **Total** | | **576 cells** |

Source: `data/matter_tournament_factors.json`. Each case has a single author, so `case_author` is a case attribute rather than a freely varied factor. Some cells will be empty. The full 576 is an upper bound.

Each cell returns `{correct_items, total_items, conventions_added, host_work, entities_used, halted, outcome ∈ {gain, tie, loss, out_of_scope}}`.

```text
Expected distribution for current in-house cases (HYPOTHESIS, unmeasured):
tie          ████████████████████  (7/7 to date)
gain         ?
loss         ?
out_of_scope ?   (32-entity limit)
```

## 5. Proposed questions (M candidates, pending entry in MATTER)

M01–M14 are working labels for this plan. With author approval, they become `questions/Q-xxxx` records under `AGENTS.md`.

| ID | Question | Resolution | Track |
|---|---|---|---|
| M01 | Is `conventions_added` an acceptable measure of a “gain in what is explicit”? | Author decision before use | MT-1 |
| M02 | On cases from other lab projects (NICEIL, AVED…), does the form beat the naive baseline and tie the adversarial one? | Preregistered tournament | MT-1 |
| M03 | Does any case force the adversarial baseline to use ≥1 extra convention for equal correctness? | Tournament + EL-2 | MT-1 |
| M04 | What minimal core programs (entities, instructions) can search find for operations in C-0013–C-0058? | EL-1, oracle | MT-2 |
| M05 | Does the loop reader from C-0082/C-0083 generalize to graphs with >3 dependencies per node within 32 entities? | Proof + tests | MT-2 |
| M06 | Where does NOVA-X change the reach limit while respecting part 2 and counting host work? | Compare NOVA with NOVA-X | MT-2 |
| M07 | Can LAMB types preserve the distinction “searched within scope, found nothing”? | Round-trip tests Z1 → LAMB | MT-4 |
| M08 | Does the MATTER record export (Z1) preserve all relations and the hash on round-trip? | Property test | MT-4 |
| M09 | Does LAMB's `Find claims without independent evidence` agree with MATTER for every claim? | Differential tests | MT-4 |
| M10 | Does the integrated ledger avoid counting the same evidence twice across OmniThreads Evidence and MATTER claims? | Q-0029 lineage case on integration data | MT-4 |
| M11 | Does an LLM agent using Z2 make fewer status errors (proposal vs evidence) than one without access? | Academy A/B | MT-4 |
| M12 | Q-0031: which AVED catalog problems reduce with host work counted? | Frozen catalog | MT-6 |
| M13 | Can “emptiness” be formalized as a statistical test after N cases? | Decision + protocol | MT-1 |
| M14 | Does an outside reviewer judge EL-3 cases to be uncontrived? | Blind review | MT-1 |

## 6. Proposed order for MATTER

1. Criterion 4 verdict and M01 decision (author).
2. T-0005 (divide the NOVA handoff) before expanding.
3. Q-0030 in queue order (record already exists).
4. P2 tournament with Q-0030 and two cases by other authors.
5. In parallel, MT-2 with EL-1 produces candidate programs without changing claims.
6. Consolidate every third iteration, as MATTER already requires.

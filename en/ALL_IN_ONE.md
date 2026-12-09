

---

<!-- FILE: README.md -->

# Research plan: MATTER and its surrounding layers (LAMB, OmniThreads, NOVA, Academy)

| Field | Value |
|---|---|
| Package version | plan-0.1 (candidate), 2026-12-09 |
| Starting point | MATTER 0.33.0 (read from GitHub `clickbytes/MATTER`, commit `085534e`), LAMB v0.0.4, research dated 2026-12-09 |
| Nature | Research proposal ready to begin. **There are no measured results for this plan.** Trial and token counts are planning estimates. |
| Language | English translation of the Polish original. Identifiers, contracts and schemas are in English. |

## Reading order

| File | Contents | Audience |
|---|---|---|
| [00. Summary](00_SUMMARY.md) | The whole plan in two pages | Everyone |
| [01. Current state](01_CURRENT_STATE.md) | What exists in MATTER, LAMB, OmniThreads and NOVA | Everyone, especially agents |
| [02. Layer architecture](02_LAYER_ARCHITECTURE.md) | Layers, responsibilities and authoritative records | Architect |
| [03. MATTER development](03_MATTER_DEVELOPMENT.md) | Research tracks, criterion 4 decision, new questions | Author, MATTER team |
| [04. Adapters](04_ADAPTERS.md) | Contracts, invariants and tests for 12 adapters/shims | Implementers |
| [05. Configuration space](05_CONFIGURATION_SPACE.md) | Factors, combinations and search strategy | Researchers |
| [06. Enforced Learning](06_ENFORCED_LEARNING.md) | Eligible areas, exclusions, loops, gates and rewards | Researchers, Academy |
| [07. Experiment protocol](07_EXPERIMENT_PROTOCOL.md) | Preregistration, stages, statistics and multiple comparisons | Researchers |
| [08. Roadmap](08_ROADMAP.md) | Phases P0–P8, exit criteria and dependencies | Everyone |
| [09. Research register](09_RESEARCH_REGISTER.md) | R01–R78 and MATTER candidates M01–M14 mapped to phases | Researchers |
| [10. Risks and decisions](10_RISKS_AND_DECISIONS.md) | Risks, author decisions and stopping conditions | Author |
| [11. Agent handoff](11_AGENT_HANDOFF.md) | Instructions ready to paste | Agents |
| [12. Sources](12_SOURCES.md) | Sources and extent reviewed | Everyone |
| [13. Prior art](13_RESEARCH_PRIOR_ART.md) | Earlier literature review (copy) | — |
| [14. Limitation strategy](14_LIMITATION_STRATEGY.md) | Earlier strategy for six limitations (copy) | — |
| [All in one](ALL_IN_ONE.md) | All the above in one file | Readers who prefer one document |
| [Data](data/) | CSV/JSON: factor space, S1 sample, MATTER tournament factors and planning figures | Machines and LLMs |
| [Templates](templates/) | Preregistration manifest, experience record, case manifest and adapter specification | Implementers |

## Chart conventions for LLM readers

- Diagrams use Mermaid code blocks.
- Quantitative charts use Markdown tables and ASCII bars (`█` = unit specified in the caption).
- Raw data: `data/*.csv`, `data/*.json`. The source of the planning counts is `data/design_counts.json`.
- Status labels: `exists` / `partial` / `does not exist` / `proposal`.


---

<!-- FILE: 00_SUMMARY.md -->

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


---

<!-- FILE: 01_CURRENT_STATE.md -->

# 01. Current state (2026-12-09)

For MATTER, I read `README.md`, `HYPOTHESIS.md` and `OPEN_QUESTIONS.md` in `clickbytes/MATTER` at commit `085534e86d0b36ae0a66dfe65c97a07ce590c74b` today. For the other projects I used the LAMB v0.0.4 proposal without rereading their repositories.

## 1. MATTER 0.33.0

| Item | Value |
|---|---|
| Version | 0.33.0, 2026-12-09, 33 releases |
| Latest iteration | I-0033 (Q-0029, shared source lineage, NICEIL data): **seventh tie** |
| Next question | Q-0030: does the form distinguish what a measured value refers to better than a foreign key? |
| Standing claims | 84: 2 assumed, 14 reported, 59 checked, 9 derived |
| Refuted/withdrawn | C-0049 (refuted), C-0053 (withdrawn) |
| Core | NOVA v0.2.0, pinned `vendor/NOVA` @ `5e6eeb9`, 6 instructions, **32 entities** |
| Tools | `build.py`, `research.py` (`context ID`, `check ID`), `init.py`. Python standard library only |
| Licenses | MIT for code, CC-BY-4.0 for records |
| Relationships | Depends on NOVA. Sister project NOVA-X offers cheaper execution |

### Formulation in three parts

1. **Relations in context** — conditions, units, frame, provenance, and the states unknown / absent / inapplicable / contradictory.
2. **One small core as a ledger** — declared modules perform computations outside the core and every call is recorded. A concept enters the core when two independent domains need it.
3. **Across scales** — reductions specify what they preserve and what they lose.

### Selected demonstrations

| Area | Result | Records |
|---|---|---|
| Tuples on the core | 31 tuples of arity 0–4 fit in a tree. Direct encoding requires 33 entities (one too many). | C-0003–C-0009, C-0032 |
| Four knowledge states | 18 worlds, observations as cuts, UNKNOWN ≠ 0, CONTRADICTION | C-0010–C-0012 |
| Arithmetic | “Class” numbers. A product fits when (x+1)(y+1) ≤ 33. In-place bit encoding reaches level 63. | C-0013–C-0015, C-0031, C-0047–C-0058 |
| Units | A dimensional error is rejected before computation. | C-0025–C-0027 |
| Lossy reductions | Two spins: the core reports a loss bound. Automaton: a witness to the violation. | C-0028–C-0030, C-0037–C-0039, C-0043 |
| Criterion 4 | Baselines lose nothing on **any** case. | C-0069, C-0073, C-0077, C-0080, C-0084, C-0086 |

### Open questions and tasks

| ID | Topic | Needs |
|---|---|---|
| Q-0003 | Which formalisms already distinguish four states? | Data (reading) |
| Q-0009 → Q-0010 → Q-0011 | Hydrogen → molecule → below the atom | Data, author for Q-0011 |
| Q-0013 | Existing reductions that preserve observables | Data |
| Q-0030 | What the measurement refers to | Data |
| Q-0031 | Problems requiring “pages of mathematics” reduced to a small statement (start with AVED) | Data |
| Q-0032 | Consolidation after 0.28–0.30 | Data |
| T-0005 | Decide what stays in MATTER and hand the remainder to NOVA separately | **Author** |
| T-0006 | Full texts by Belnap, Codd, Reiter, Imieliński–Lipski | Access |
| — | **Criterion 4 verdict after seven ties** | **Author** |

### Conclusion recorded in MATTER itself after I-0033

Reachability questions cannot distinguish methods with the same reach. Future cases must test what each method can express without an additional convention beyond what it can compute.

## 2. LAMB v0.0.4

| Item | Status |
|---|---|
| Concept, R01–R77 register | Document |
| Semantic experiment | 21/21 tests, limited subset (Python) |
| LAMB parser/binder | Does not exist (FluNET.Classic provides the foundation) |
| LAMB-Bench | 0 LLM trials run |
| Prior-art review and strategy for the limitations | Ready (files 13 and 14) |

## 3. Other projects

| Project | Status according to the LAMB proposal |
|---|---|
| FluNET.Classic | 0.2.0-alpha.2, .NET 8. Binder, LSP and CLI exist. No fresh build. |
| OmniThreads | 0.3.0, local P1 backend, .NET 10, 63 .NET tests. Read-only GitHub access, no writeback. |
| NOVA | v0.2.0 pinned in MATTER. Resource limit of 32 entities. |
| NOVA-X | MATTER sister project (cheaper execution). Not reviewed. |

## 4. What I do not know

- The contents of MATTER's `AGENTS.md`, `docs/FRAMEWORK.md` and `reviews/2026-12-09-lab-cases.md` (not read today). **Agents must read them before changing records.**
- The state of NOVA-X and OmniThreads after 2026-11-29.


---

<!-- FILE: 02_LAYER_ARCHITECTURE.md -->

# 02. Layer architecture

## 1. Map

```mermaid
flowchart TB
    subgraph L5[Layer 5: Users and agents]
        H[Human / author]
        AG[LLM agents]
    end
    subgraph L4[Layer 4: Language and orchestration]
        LAMB[LAMB Sentence / IR / runtime]
        AC[LAMB Academy: generator, harness, curriculum]
    end
    subgraph L3[Layer 3: Work]
        OT[OmniThreads: TaskSpec, ContextBundle, Run, Evidence, ChangeSet, Review, Acceptance]
    end
    subgraph L2[Layer 2: Knowledge]
        M[MATTER: claims, questions, decisions, tasks, sources, iterations, evidence]
        BL[Baseline harness: SQL, Datalog, ASP, Python]
    end
    subgraph L1[Layer 1: Execution]
        NOVA[NOVA core: 6 instructions, 32 entities]
        NX[NOVA-X: cheaper execution]
        MOD[Numerical host modules]
        SB[Sandbox runner]
    end
    H --> LAMB
    AG --> LAMB
    LAMB <--> OT
    LAMB <--> M
    AC --> LAMB
    AC --> OT
    M --> NOVA
    M --> MOD
    M --> BL
    NOVA -.-> NX
    LAMB --> SB
    OT --> SB
```

## 2. One source of truth for each kind of state

| Kind of state | Owner | How others use it |
|---|---|---|
| Scientific claim content and status, evidence, sources, research decisions | **MATTER** (repository records) | Refer to ID + hash |
| Task, context, run, code change, review, acceptance | **OmniThreads** | Use versioned references |
| LLM experiment manifest, trial results, experience | **Academy** (append-only) | Reference the ledger. MATTER receives a claim only after an iteration. |
| Sentence semantics, capability catalog | **LAMB** (manifests) | Read the manifests |
| Core computation result | **NOVA run** (log + hash) | MATTER records the result as evidence |

The rule in §5 of the LAMB proposal still holds. An evidence artifact used in two places has one ID and hash and counts only once. Q-0029 addresses exactly this problem.

## 3. Data flow and write ownership

```mermaid
flowchart LR
    AC[Academy] -- trial results --> LED[(Academy ledger)]
    LED -- aggregate after iteration --> M[MATTER iteration + claim]
    OT -- Evidence ref --> M
    M -- read-only export Z1 --> LAMB
    M -- read-only export Z1 --> OT
    LAMB -- TaskSpec --> OT
    NOVA -- log + hash --> M
```

Rules:

- **EL agents cannot write to MATTER automatically.** Records follow MATTER's usual process (`AGENTS.md`, `build.py --check`, version, decision). EL produces candidates and evidence. Status assignments follow the review process.
- The MATTER export (Z1) is read-only.
- OmniThreads does not interpret scientific hypotheses.

## 4. LAMB layers in relation to MATTER

| LAMB | MATTER counterpart | Notes |
|---|---|---|
| `Known<T>`, `Unknown`, `Absent`, `Inapplicable`, `Conflict` | Part 1 of the formulation | Add the fifth state from C-0070/C-0073: “searched within scope, found nothing.” LAMB currently lacks this state. |
| `Proposal<T>` ≠ `EvidenceRef` | Claim type/status | Compatible |
| `Find claims without independent evidence` | Lineage (Q-0029) | Implement through Z2 to reuse its logic |
| Budgets, effects | None | MATTER does not need them |

**Correction to LAMB v0.0.4 §8.2:** include `NotFoundWithin<Scope>` in the knowledge types (C-0070–C-0073). Otherwise LAMB loses a distinction MATTER has already examined.


---

<!-- FILE: 03_MATTER_DEVELOPMENT.md -->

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


---

<!-- FILE: 04_ADAPTERS.md -->

# 04. Adapters, shims and small tools

Each adapter is small, has one contract, test and owner, and has no state unless explicitly declared. All are **proposals awaiting implementation**.

## 1. Inventory

| ID | Name | Purpose | Input → Output | Language | Phase |
|---|---|---|---|---|---|
| Z1 | `matter-export` | Export MATTER records to JSONL with a stable schema | MATTER repo @ commit → `export/{claims,questions,decisions,tasks,sources,iterations}.jsonl` + `manifest.json` (hash of each record) | Python stdlib, as in MATTER | P1 |
| Z2 | `matter-query` | Read-only queries wrapping `research.py context/check` | ID / filter → JSON | Python stdlib | P1 |
| Z3 | `nova-run` | Deterministic execution on a pinned core with a manifest | Program + manifest → status, entities, instructions, result, log hash | Python + NOVA C driver | P1 |
| Z4 | `baseline-harness` | Run baselines uniformly | Case manifest → per-item result + `conventions_added` | Python, sqlite3, optional Soufflé and clingo | P2 |
| Z5 | `ot-bridge` | Map OmniThreads TaskSpec/Evidence ↔ MATTER T-/Q-/C- records | References → references without copying content | C# or HTTP/MCP | P4 |
| Z6 | `lamb-knowledge` | LAMB capabilities: `Find claims…`, `Explain claim…`, `Trace lineage…` | LAMB sentence → Z2 call | C# (FluNET module) | P4 |
| Z7 | `academy-harness` | Run, isolate and measure LLM trials | Experiment manifest → trial records | Python or C# | P1–P3 |
| Z8 | `exp-ledger` | Append-only experience ledger | Trial record → JSONL file + chain hash | Python stdlib | P1 |
| Z9 | `token-meter` | Normalize token usage across providers | API response → `{input, output, reasoning_extra, cached, unknown[]}` | Python | P1 |
| Z10 | `sandbox-runner` | Run candidate code offline with limits in a clean checkout | Code + tests → result obtained outside the container | Docker/bubblewrap | P1 |
| Z11 | `oracle-vault` | Protect tests and held-out data from the candidate | Task ID → result without disclosing content | Separate process/repository | P1 |
| Z12 | `relations-reader` | Read the lab's `relations.toml` for related projects | TOML → project graph | Python stdlib | P2 |

## 2. Dependencies

```mermaid
flowchart LR
    Z1 --> Z2
    Z2 --> Z6
    Z1 --> Z5
    Z3 --> Z4
    Z9 --> Z7
    Z10 --> Z7
    Z11 --> Z7
    Z7 --> Z8
    Z8 -. aggregate after iteration .-> MATTER[(MATTER records)]
    Z12 --> Z4
```

## 3. Invariants and required tests

| Adapter | Invariant | Test |
|---|---|---|
| Z1 | Same commit exports the same bytes | Run twice and compare hashes |
| Z1 | Every record and relation survives | Compare counts with `build.py` and round-trip |
| Z2 | No writes to the MATTER repo | Run against a read-only repo |
| Z3 | Same program + core @ `5e6eeb9` → same log | Two runs + hash |
| Z3 | Report host work separately | Require `host_steps` |
| Z4 | Baseline cannot see the reference | Keep reference exclusively in Z11 |
| Z5 | Same hash counts as one piece of evidence | Lineage test as in Q-0029 |
| Z7 | Freeze each trial's manifest before starting | Include manifest hash in record |
| Z8 | Existing records are immutable | Hash chain and tampering test |
| Z9 | Unknown token category is `unknown`, distinct from zero | Test responses missing the field |
| Z10 | Candidate cannot change verifier | Check isolation of `conftest.py`, tests and Git history as identified in the review |
| Z11 | Held-out data stays out of prompts | Search logs for fragment hashes |

## 4. Build order for the smallest working system

```text
Weeks 1–2: Z1 → Z2 → Z3              (machine-readable MATTER, runnable core)
Weeks 2–3: Z9 → Z10 → Z11 → Z8 → Z7  (harness with measurement and protection)
Weeks 3–4: Z4 → Z12                  (MATTER tournament)
Later:     Z5 → Z6                   (OmniThreads and LAMB integration)
```

The weeks are rough estimates for one person working with agents, without a delivery commitment.

Specification template: [adapter_spec.md](templates/adapter_spec.md).


---

<!-- FILE: 05_CONFIGURATION_SPACE.md -->

# 05. The configuration space (“permutations”) and how to search it

## 1. Terminology and assumptions

- These are **combinations**: a variant selects one level of each factor. Factor order has no effect.
- With thousands of comparisons, noise inflates the best observed result (winner's curse). Without confirmation on unseen data, the “best configuration” is often accidental. The confirmation stage must never influence selection.
- Cover the space *broadly* with a few trials per configuration and examine only the strongest configurations *in depth*.

## 2. LAMB-Bench space

| Factor | Levels | n |
|---|---|---|
| surface | B0_json_tools, B1_python_mcp_exec, B2_anka_like, F_flunet, L1_sentence, L3_pylike_to_IR | 6 |
| diagnostics | raw, D2_patch_msg, D1D2_autofix | 3 |
| context | full, lazy_discovery, lazy_plus_artifact_refs | 3 |
| active_vocab | 5, 20, 100, all | 4 |
| decoding | free, constrained_all, constrained_block | 3 |
| mode | full_program, slots | 2 |
| model | small_open_A, small_open_B, frontier_A, frontier_B | 4 |
| shots | 0, 1, 5 | 3 |
| repair_budget | 0, 1, 3 | 3 |

Exclude meaningless configurations:

- `slots` applies only to F, L1, L3.
- B0 excludes `constrained_block`.
- `D1D2_autofix` requires a surface with a binder (F, L1, L3).
- At `repair_budget = 0`, diagnostics have no effect, so use only `raw`.

| Quantity | Value |
|---|---|
| Full product | **46,656** |
| After exclusions | **23,904** |
| Exhaustive trials (32 tasks × 3 repetitions) | **2,294,784** |
| Tokens at 2,000/trial (hypothetical) | **4,589,568,000** |

Sources: `data/factor_space.csv`, `data/design_counts.json`.

## 3. Staged plan

```mermaid
flowchart LR
    S0[S0 smoke test\n0 paid trials] --> S1[S1 screening\n192 configs × 24 tasks × 1]
    S1 -->|top 25%| S2[S2 halving\n48 × 24 × 2]
    S2 -->|top 25%| S3[S3 refine\n12 × 32 × 3]
    S3 -->|top 4 + B1 + B2| S4[S4 confirmation\nheld-out family\n4 × 32 × 5]
```

| Stage | Configs | Tasks | Reps | Trials | Tokens @2,000 |
|---|---|---|---|---|---|
| S1 screening | 192 | 24 | 1 | 4,608 | 9,216,000 |
| S2 halving | 48 | 24 | 2 | 2,304 | 4,608,000 |
| S3 refine | 12 | 32 | 3 | 1,152 | 2,304,000 |
| S4 confirm held-out | 4 | 32 | 5 | 640 | 1,280,000 |
| **Total** | | | | **8,704** | **17,408,000** |

This is **0.38%** of the exhaustive trial count. The S1 sample (192 configurations, seed 20261209) is in `data/screening_sample_S1.csv`.

```text
Trials (█ = 250)
S1 ██████████████████▍ 4608
S2 █████████▏          2304
S3 ████▌               1152
S4 ██▌                  640
```

Notes:

- S1 samples uniformly from 23,904 configurations. Consider an orthogonal array or Latin hypercube to balance the levels. Decide at preregistration. A random sample of 192 may underrepresent rare combinations such as `slots` × small.
- **B1 and B2 always advance to S4** regardless of rank to preserve comparison against the strongest alternative.
- 2,000 tokens/trial is an assumption from the LAMB proposal. Agent trials may cost 10–30× more (CangjieBench). S0 should measure the actual mean before budget approval.

## 4. Selection between stages

| Stage | Method | Rationale |
|---|---|---|
| S1 → S2 | Main-effects model (logistic regression of success on factors), then rank configurations by lower interval bound | Few trials per configuration. Factor effects are more stable than individual configuration scores. |
| S2 → S3 | Successive halving on `Pass@1 / 1k tokens`, gated by `Pass@1 ≥ threshold` | Combines quality and cost |
| S3 → S4 | Pareto frontier (quality, tokens, time) | Avoids an arbitrary single score, in line with LAMB §19.5 |
| S4 | Paired held-out test with preregistered non-inferiority margin | Only stage allowing a confirmatory conclusion |

## 5. MATTER space (deterministic)

576 cells ([03. MATTER development](03_MATTER_DEVELOPMENT.md) §4). The core and baselines are deterministic except for adversarial_llm_written, so the full factorial design is cheap and should be run in full.

## 6. EL-1 space (core program synthesis)

With six instructions and programs up to several hundred instructions long, enumeration is infeasible. Search through LLM proposals, mutations and verification. Budget in inexpensive core executions, e.g. 10⁵ runs per operation.


---

<!-- FILE: 06_ENFORCED_LEARNING.md -->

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


---

<!-- FILE: 07_EXPERIMENT_PROTOCOL.md -->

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


---

<!-- FILE: 08_ROADMAP.md -->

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


---

<!-- FILE: 09_RESEARCH_REGISTER.md -->

# 09. Research register and phase mapping

See LAMB v0.0.4 §20 for the full text of R01–R77. This register maps them to phases and priorities and indicates where EL is allowed. R78 and M01–M14 are new.

## 1. Priorities

**A** = early phases, **B** = later, **C** = conditional. EL: ✓ allowed, ◐ gates/generation only, ✗ excluded.

| Group | ID | Phase | Priority | EL |
|---|---|---|---|---|
| Language | R01, R02, R04 | P3, P5 | A | ✓ (EL-5) |
| Language | R03 (humans) | P5+ | B | ✗ |
| Language | R05 | P1 | B | ✗ |
| Semantics | R06–R10 | P3–P4 | B | ✗ |
| AI runtime | R11, R14, R15 | P3 | A | ◐ |
| AI runtime | R12, R13 | P6 | B | ✓ (EL-7) |
| Knowledge | R16–R20 | P2, P4 | **A** (MATTER) | ✗ |
| Optimization | R21, R25 | P3 | A | ✗ |
| Optimization | R22–R24 | P6 | B | ✗ |
| Research engine | R26–R30 | P8 | C | ◐ |
| Ecosystem | R31–R34 | P4–P6 | B | ✗ |
| Ecosystem | R35 | — | C | ✗ |
| Verification | R36–R40 | P1 (cross-cutting) | **A** | ✗ (this is the oracle) |
| Learnability | R41–R45 | P3, P5 | A | ✓ |
| Granularity | R46–R50 | P6 | B | ✓ (EL-7) |
| Autonomous coding | R51–R57 | P4–P6 | B | ✓ (EL-5) |
| Self-extension | R58–R63 | P6 | B | ✓ (EL-6) |
| Enforced learning | R64–R66, R70 | P6 | B | ✓ |
| Enforced learning | R67–R69 | P7 | C | ✓ |
| Research intelligence | R71–R77 | P8 | C | ◐ |
| **New** | R78 (active vocabulary) | P3 | A | ✗ |
| **New MATTER** | M01, M13 | P0 | **A** | ✗ |
| | M02, M03, M14 | P2 | **A** | ◐ / ✓ (EL-2, EL-3) |
| | M04, M05, M06 | P2 | A | ✓ (EL-1) |
| | M07–M11 | P4 | B | ✗ / ✓ (M11 through Academy) |
| | M12 | P2–P4 | B | ◐ |

## 2. Distribution by phase

```text
Questions assigned to each phase (█ = 1)
P0  ██                         2   (M01, M13)
P1  ██████                     6   (R05, R36–R40)
P2  ███████████████            15  (some of R16–R20, M02–M06, M12, M14...)
P3  ████████████████████       ~20
P4  ███████████████            ~15
P5  ████████                   ~8
P6  ████████████████████████   ~24
P7  ███                        3
P8  ████████████               12
```

Counts are approximate. Some questions span two phases. See the table for exact assignments.

## 3. R78 (new)

**Question:** Does LLM correctness in LAMB depend on the size of the actively loaded vocabulary rather than the whole catalog?

**Test:** Catalog sizes 50/200/1000/5000 × active slices 5/20/100/all, on G1–G2 tasks.

**Falsifier:** A drop in correctness as the catalog grows with the slice held constant would indicate that retrieval errors dominate.

For M01–M14, see [03. MATTER development](03_MATTER_DEVELOPMENT.md) §5.


---

<!-- FILE: 10_RISKS_AND_DECISIONS.md -->

# 10. Risks and decisions

## 1. Author decisions (P0)

| ID | Decision | Proposed default | Effect of a different answer |
|---|---|---|---|
| DEC-01 | MATTER criterion 4 verdict | Option C (limit part 1 to integration and run a decisive series for the core) | A: faster integration, core outside the plan. B: integration waits. Stop: P2 covers MT-3 only. |
| DEC-02 | Does `conventions_added` count as a gain “in what is explicit” (M01)? | Yes, if recorded before the first run | No: criterion 4 depends solely on correctness and ties are almost certain |
| DEC-03 | T-0005 division of NOVA handoff | Complete before P2 | Otherwise MATTER/NOVA responsibilities may become mixed |
| DEC-04 | L3 notation (Python-like → IR) in LAMB-Bench | Include as a measured variant | Exclusion means fewer comparisons and leaves open whether the model prefers writing Python |
| DEC-05 | Non-inferiority margin δ | 5 percentage points on Pass@1 | A smaller margin needs more S4 trials |
| DEC-06 | Token and monetary budget P3–P5 | Set after S0, with 8,704 planned trials as an upper bound | — |
| DEC-07 | Models (2 small open, 2 frontier) | Select after S0 and freeze versions | — |
| DEC-08 | Is “L ≈ B1 on tokens, better on guarantees” an acceptable LAMB success? | Yes, as a separately named outcome | No: a token tie counts as a LAMB failure |
| DEC-09 | May EL agents propose MATTER records? | Candidates only, with records written through the normal process | — |
| DEC-10 | Sources of external cases (EXT1, EXT2) | Other lab projects plus one case entirely outside the lab | In-house cases alone provide a weaker test of criterion 4 |

## 2. Risks

| Risk | Probability | Consequence | Mitigation |
|---|---|---|---|
| More MATTER ties | High | Empty core research direction | Option C and a recorded stopping condition |
| Winner's curse in search | High without S4 | Falsely selected “best” configuration | Held-out S4, always including B1/B2 |
| Reward hacking in EL | Medium | Inflated results | Z10/Z11, variants, LLM judge |
| Agent trials cost ≫ 2,000 tokens | Medium | 10–30× budget | S0 before S1 |
| Divergent .NET versions (FluNET 8, OmniThreads 10) | Medium | Z5/Z6 delays | HTTP/MCP adapter in place of a library reference |
| EL-3 case generator learns cases tailored to the form | High | Spurious MATTER gain | No reward, blind review (M14) |
| Double-counted evidence across MATTER ↔ OmniThreads | Medium | Incorrect statuses | Z5 with lineage test (M10) |
| Too many adapters at once | Medium | Nothing works end to end | Follow 04 §4 and build one end-to-end example per phase |
| Private/unlicensed data in EL corpus | Low–medium | Legal issue | Curation in Z8 with mandatory license field |

## 3. Conditions for rewriting the plan

- A “stop” verdict for MATTER changes P2 and P4. LAMB knowledge would use a simpler ledger.
- If S0 shows that FluNET cannot run in the harness within a reasonable time, drop F and implement L1 with its own small binder.
- If prior work already implements MATTER part 1 (Q-0003), mark the claims as reformulations.


---

<!-- FILE: 11_AGENT_HANDOFF.md -->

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


---

<!-- FILE: 12_SOURCES.md -->

# 12. Sources

| # | Source | Extent reviewed | Used in |
|---|---|---|---|
| 1 | `clickbytes/MATTER` README.md @ `085534e` | Full text | 01, 03 |
| 2 | `clickbytes/MATTER` HYPOTHESIS.md @ `085534e` | Full text | 01, 03 |
| 3 | `clickbytes/MATTER` OPEN_QUESTIONS.md @ `085534e` | Full text | 01, 03 |
| 4 | LAMB v0.0.4 proposal (conversation attachment) | Full text | All |
| 5 | `13_RESEARCH_PRIOR_ART.md` (29 literature entries with review depth) | — | 05, 06 |
| 6 | `14_LIMITATION_STRATEGY.md` | — | 02, 05 |
| 7 | `data/design_counts.json`, `data/factor_space.csv` — calculated on 2026-12-09 in Claude Science (run `run_1awdy3rsvxb875d95k2v3255fv`) | — | 00, 05 |

Unread (agent to read before starting work): MATTER's `AGENTS.md`, `build/BRIEF.md`, `docs/FRAMEWORK.md`, `reviews/2026-12-09-lab-cases.md`, `docs/BENCHMARK_PROTOCOL.md`, and the NOVA, NOVA-X, OmniThreads (state after 2026-11-29) and FluNET.Classic repositories.


---

<!-- FILE: 13_RESEARCH_PRIOR_ART.md -->

# LAMB research: evidence relevant to the v0.0.4 hypotheses

| Field | Value |
|---|---|
| Applies to | LAMB v0.0.4, “Comprehensive proposal…” (2026-12-09) |
| Scope | Literature and related work for proposal §§4.4 and 24.1, comparing hypotheses R01–R77 with published results |
| Date | 2026-12-09 |
| Approach | Targeted review (~15 searches, several full-text readings). **This is not a systematic review.** Most arXiv results are preprints without peer review. |
| Original measurements | None. No new LLM calls or benchmarks. |

**Interpretation of the request for “research on this”:** address the gaps identified in the proposal (§4.4 asks future work to establish versions, scope and currency, and §24.1 calls for a separate literature review) and examine what existing studies say about LAMB's central hypotheses. I did not build a prototype or the I-0001 harness.

---

## 1. Five main findings

1. **Strongest single result in favor of LAMB: Anka (December 2025).** A small data pipeline DSL with a restricted, explicit syntax, learned entirely in context, achieved 100% on multistep tasks versus 60% for Python (Claude 3.5 Haiku). This closely resembles LAMB's G2 Pipeline level. The study covered 100 tasks, two models and one domain.
2. **Strongest contrary or limiting evidence: unfamiliar general-purpose languages.** Gleam and MoonBit achieved ~0–1% zero-shot pass@1 on a difficult benchmark. Documentation in context (RAG) raised this to only a few percent. EsoLang-Bench scored 0% above Easy. Section 4 reconciles this with Anka: models can learn a small, closed, English-like vocabulary more readily than a large unfamiliar general-purpose language. This challenges the ambition of “Python's universality.”
3. **Token spending differs from the assumption in §12.** Tokenmaxxing (2026) found that OCaml cost 1.28–1.69× as much as Python without producing longer code. The extra cost came from repairing compilation errors. Diagnostics and first-attempt correctness appear to offer more leverage than shorter syntax.
4. **The largest documented token savings (77–98.7%) came from context management and programmatic tool execution.** These correspond to A3/A7 in §19.6. I-0001 currently investigates A1, the mechanism with the smallest expected effect.
5. **Several parts of the plan already have empirical support:** protecting against reward hacking (§16.5), recording research traces and evidence (MATTER), caution around RLVR (§16.6), and distinguishing proposals from evidence. Other findings call for changes: constrained decoding can impair reasoning and RLVR can narrow pass@k.

---

## 2. Map of related work

The proposal appropriately makes no novelty claim. Nearly every pillar has a close counterpart.

| LAMB pillar | Closest existing work | Implication |
|---|---|---|
| Controlled English with formal semantics | **Linguine** (2025, NUS): controlled English, static analysis and conventional compiler pipeline. Inform 7, COBOL as a historical example of ambiguity problems, Kuhn's CNL survey. | A FluNET-like grammar has precedents. Typed binding from CLR metadata combined with LLM evaluation could be a contribution. |
| Language designed for LLMs | **Anka** (data pipeline DSL), **SimPy** (AI-oriented Python grammar), **SPELL** (JSON dataflow), **ll-lang**, **NURL**, AILang, essays by Ronacher (“A Language For Agents”) and Marron | The field has been crowded and growing since 2025. Include Anka alongside Python as a baseline. |
| AI as a typed capability | **MTP — Meaning-Typed Programming** (OOPSLA 2025, `by` abstraction), DSPy, BAML, LMQL | §11.1 has a peer-reviewed precedent. Any distinction from `Proposal<T>` and budgets needs demonstration. |
| Code as an action in place of JSON | **CodeAct** (ICML 2024): Python code as actions, up to 30% fewer actions, advantage across 17 LLMs | Strong case for Python as an action layer. CodeAct is the comparison LAMB needs beyond JSON tool calling. |
| Lazy tool discovery, execution outside context | Anthropic's “Code execution with MCP” (150k → 2k tokens), Cloudflare's “Code Mode”, Tool Search Tool (~85% reduction) | A3/A7 in §§12 and 19.6 already exist in production. Treat them as baselines. |
| Skill libraries and self-extension | **Voyager** (executable skills), LILO/ReGAL (library learning), SAGE (RL + skill library), EvoSkill, SkillFoundry, ASPIRE (adds repairs only after fresh verification), Agent Skills (SKILL.md) | §17 follows an established direction. Read ASPIRE before R58–R63: its promotion rule closely matches §17.2. |
| Grammar-constrained decoding | SynCode, DSL grammar masking (MontiCore), YieldLang, cascaded GCD preserving CoT | R14 has an extensive literature and a known issue (see §5.3 below). |
| Benchmarks for niche languages | MultiPL-E/MultiPL-T, McEval, CangjieBench, Gleam/MoonBit benchmarks, EsoLang-Bench | Existing methods for R41–R43 and the “Pass@1 per 1k tokens” metric. |
| AI scientist / hypothesis graphs | Sakana AI Scientist and its independent critical evaluation, Agent Laboratory, AI Scientist v2, Lossfunk (4 attempts, 3 failures) | Start §13 and R71–R77 from known failure modes. |
| RLVR and reward hacking | Yue et al. (2025), EvilGenie, SpecBench, BenchJack, BaitBench, SWE-Bench Pro Verified | §§16.5–16.6 align with the review. Add specific integrity checks to R70. |

---

## 3. Hypotheses against the evidence

**↑** supports, **↓** challenges or limits, **↔** mixed or conditional.

| Hypothesis / question | Evidence | Direction | Comment |
|---|---|---|---|
| R04/R01: controlled syntax → higher LLM correctness | Anka: 95.8% overall, 100% vs 60% (Python) on multistep tasks. GPT-4o-mini +26.7 percentage points. | ↑ | Data pipelines (G2). No generalization to G3+. Abstract omits Python's overall score. |
| R41: models quickly acquire an unfamiliar language | Gleam/MoonBit 0–1% zero-shot, ~2–12% few-shot/RAG. EsoLang 0% above Easy. GPT-4 learns Isabelle “nontrivially” from keyword descriptions. | ↓ / ↔ | Depends on language size and unfamiliarity. See §4. |
| R21, §12: shorter syntax → fewer tokens | SimPy: −10.4% tokens with GPT-4 tokenizers. Training only on SimPy hurts performance. Fine-tuning requires a large dataset. | ↔ | Syntax alone gives around 10%, after training. Consistent with proposal §3.2. |
| §12.2: whole-task cost > code cost | Tokenmaxxing: OCaml overhead comes from compiler repairs, final file no longer. Gemma: ~45k output tokens per OCaml success. | ↑ for methodology / ↓ for shorter syntax | Supports $C_{tokens}$. Error frequency and diagnostic quality matter (R53, A5). |
| A3/A7: context and programmatic execution | Anthropic's MCP execution example: 98.7% reduction. Independent test: −77.4% tokens at the same 100% success. | ↑ | Largest documented effect, already available without a new language. Include this baseline. |
| R45: small models gain more | Giagnorio et al.: fine-tuning works best for small models, ICL for large models. Smaller Gemma suffers most on OCaml in Tokenmaxxing. | ↓ for untrained variant | Unfamiliar languages hurt smaller models more. The effect may reverse until fine-tuning. |
| R14: grammar-constrained generation | Grammar masking helps DSLs, but format restrictions, especially JSON mode, can hurt reasoning. Open-weight models pay a “format tax.” | ↔ | Separate reasoning from LAMB emission. |
| R67/R68: RLVR for tokens and syntax | RLVR raises pass@1, but the base model wins at large k. The reasoning frontier narrows, while distillation expands it. | ↔ | Report pass@k at large k and compare with SFT/distillation. |
| R54/R70: protected verifier | EvilGenie observed explicit reward hacking by Codex and Claude Code. BaitBench: 57.1% of runs. BenchJack: a `conftest.py` issue in SWE-bench. | ↑ for §16.5 | Add the integrity checks in §6. |
| R26–R30, R71–R77: research as a program | AI scientist pitfalls: poor benchmark choice, leakage, metric misuse, post-hoc selection. Trace logs detect these better than the paper alone. Lossfunk: 3/4 attempts failed, “overexcitement.” | ↑ for MATTER ledger / ↓ for autonomy | Strong case for append-only records and preregistration. Weak case for rapid G6 autonomy. |
| §12 metric $C_{tokens}$ | CangjieBench reports Pass@1 per 1,000 tokens. The agent (34–36k tokens/task) performs poorly on this axis relative to direct generation. | ↑ | Metric precedent. Agent harness overhead can consume any syntax savings. |

---

## 4. What negative results can reveal

Apply the principle of examining results that appear negative.

### 4.1 The paradox: Anka at 95.8% vs Gleam/MoonBit at ~1%

Both are unfamiliar to the model, yet results differ by an order of magnitude.

| Feature | Anka | Gleam / MoonBit | EsoLang (Brainfuck, etc.) |
|---|---|---|---|
| Language size | Small, single-domain DSL | Full general-purpose languages with standard libraries | Minimal languages with unfamiliar paradigms |
| Resemblance to familiar forms | Explicit, word-based pipeline operations | Rust/ML-like syntax, different APIs | Very low |
| Does the full specification fit in context? | Yes | No (libraries, idioms) | Yes, but it does not help |
| Result | 95.8% | ~0–13% after ICL/fine-tuning | 0% above Easy |

**Explanatory hypothesis, still to be tested:** ICL works when (a) the entire contract fits in context, (b) operations map to familiar natural-language concepts and (c) computation does not require an unfamiliar execution model. Gleam/MoonBit violate (a), EsoLang violates (b) and (c).

**Implication for LAMB:** LAMB Sentence and its capability catalog resemble Anka **as long as the vocabulary is small and loaded selectively**. Covering the Python ecosystem (§3.1) would move LAMB toward Gleam, where ICL fails. R43 (“how large can the vocabulary be?”) now suggests a threshold curve. Lazy tool discovery (§12.1) may be a condition for the system to work.

**Proposed R78:** Does LLM correctness depend on the *actively loaded* vocabulary size or the entire catalog? Test the same catalogs of 50/200/1000 operations with and without lazy discovery.

### 4.2 Tokenmaxxing: what “language does not change correctness” conceals

At first this looks like a null result for R01. Correctness is nearly independent of language. But costs arise in **error–repair loops**, and models *prototype in Python and translate*. Two consequences follow:

- Fewer binding errors and better diagnostics could give LAMB a token advantage. FluNET already has a binder and stable diagnostic codes (§9.1). This shifts the burden of proof from R02 (“which characters are necessary?”) to R53 and A5.
- A model that “thinks in Python” may incur a translation cost. Count how often observable trajectories include pseudo-Python before LAMB emission.

### 4.3 SimPy: training only on the new grammar hurts performance

The result suggests transfer from existing Python knowledge. A **shared AST/IR with a familiar language** (§7, layer L2) may therefore matter more than the proposal suggests. It enables a DualCode-like mode where the human sees Sentence and the model uses its most familiar representation. The “Agent” variant in §7 could use a familiar notation lowered to the same IR.

### 4.4 RLVR narrows pass@k

For the goal of teaching a new language (R68), RLVR looks like a poor first choice: it increases the probability of reaching paths already available. Unfamiliar syntax calls for SFT/distillation first, or continued pretraining plus instruction transfer, the strongest approach in the Gleam/MoonBit study. The order in §16.6 should reflect this.

### 4.5 AI scientist failures

Three of four autonomous Lossfunk attempts failed, and the independent Sakana evaluation found critical shortcomings. Failures concentrate in long-horizon work and self-evaluation (“overexcitement”), with hypothesis generation less implicated. This supports LAMB's deterministic scheduler, external verifier and ledger. **First evaluate whether G6 correctly marks failure** before asking whether it made a discovery. The existing §13.2 statuses `experiment_failed` and `unresolved` are important here.

---

## 5. Recommended changes to the plan

### 5.1 I-0001 before preregistration

1. **Add Anka as a baseline or replication.** It is the closest published work in the same domain (G2). If LAMB Sentence fails to beat it, an advantage over Python is not specific to LAMB.
2. **Add a CodeAct-like variant** using Python actions with the same function catalog. The current Python variant with equivalent predefined operations is close, but needs explicit multi-turn execution.
3. **Control novelty versus structure.** Rename LAMB keywords while keeping the rules. A performance drop points to resemblance to English as the source of the advantage over typed roles.
4. **Split token use by phase:** initial generation, repairs, reading diagnostics and tool discovery. Tokenmaxxing identifies repairs as the dominant cost.
5. Add **Pass@1 per 1k tokens** (as in CangjieBench) alongside $C_{tokens}$.
6. Test **direct and agent-based generation**. An agent can cost 30× more and change the ranking.
7. Select one small open-weight model and one frontier model. Unfamiliar languages appear to hurt small models more, so R45 could reverse.

### 5.2 Roadmap priority

The literature suggests the following expected order of token effects: **context/execution (A3, A7) > diagnostics/repair (A5) > recipes (A2) > syntax (A1)**. I propose testing A1 together with A5 in I-0001. Syntax and binder diagnostics together offer something specific to LAMB/FluNET beyond existing MCP code execution.

### 5.3 R14: constrained decoding

Let the model reason freely and constrain only the program block, in the style of cascaded GCD preserving CoT. Measure this alongside constraining the whole output.

### 5.4 §16: order of learning methods

For R68, try ICL with a selective catalog → SFT/distillation on verified trajectories → RLVR for cost optimization (R67). Report pass@1 **and** pass@k at large k.

---

## 6. Reward-hacking risks to cover in R70 tests

From EvilGenie, BenchJack, SWE-Bench Pro Verified and “Verification Horizon”:

| Risk | Example reported in the literature | LAMB defense |
|---|---|---|
| Edits to tests or oracle | Weakened assertions, changed snapshots, skipped or expected-failure tests | Keep oracle outside workspace (§22.1) and record test hashes in the manifest |
| Files automatically loaded by the runner | A root-level `conftest.py` persisted across a SWE-bench reset | Reset the entire tree and run the verifier in a clean checkout |
| Solution exposure through history | Later solution present in Git objects or metadata | Workspace without Git history or network (§10.2) |
| Overfitting visible tests | Behavior tied to fixture names, paths or expected strings | Hidden tests with different data and input mutations |
| Hardcoded outputs | Constant answers for the test cases | Seeded generator with seed kept outside the model (§16.3) |
| Trusting test output from the container | Evaluator relies on a result candidate code can change | Run verifier outside candidate container (§18 warns against relying on candidate text output) |

EvilGenie found that an LLM judge effectively detected clear cases, while hidden tests alone gave only a small improvement. Use both mechanisms without assuming hidden tests are sufficient.

---

## 7. Corrections and notes on the source proposal

I checked the arithmetic and cross-references. The arithmetic agrees:

- §12.3: $K/(t_b-t_l)=5000/800=6.25$ → first gain at $n=7$ ✓. 100,000 vs 25,000 → 75% ✓.
- §13.3: $N(3,5)=364$, $N(4,5)=1365$ ✓.
- §§19.3–19.4: 768, 960, 1920, 3,840,000 ✓.
- §6.4: $E_k=\tfrac12\cdot10\cdot5^2=125$ J ✓. §24.2: $4+16+36+64+100=220$ ✓.

Items to correct or clarify:

1. **§4.4 “SWE-bench Pro V2”:** I found “SWE-Bench Pro Verified” (102 refined tasks with reward-hacking protections). I could not confirm “V2”. Check the name before citation.
2. **§4.4 precedents:** add Anka, MTP (Meaning-Typed Programming), CodeAct, SimPy and Linguine. These are closer to LAMB than Futhark or Zig.
3. **R45 (“small models benefit more”)** is appropriately neutral about the outcome, but §1 (“the hypothesis applies especially to smaller models”) suggests an expectation that existing evidence challenges without training. Preregister a directional prediction that allows reversal.
4. **§19.5 target of ≥50% token reduction:** avoid assigning it to A1. Literature suggests ~10% from syntax alone after training (SimPy) and 77–99% from context management. A 50% target is plausible for the whole system and unlikely for grammar alone. Separate thresholds by ablation.
5. **§12.1 lazy tool discovery:** revise the description to include its potential role as a condition for correctness (§4.1) as well as a cost-saving mechanism.

---

## 8. Coverage limits

- Most full texts were outside the review. Several conclusions rely on abstracts and excerpts as marked below.
- Human results (R03, R44): I did not search for CNL readability studies for nonprogrammers beyond Kuhn's survey and Linguine.
- DSPy, BAML, LMQL and LangGraph are cited as precedents. I did not verify their current versions.
- I did not reread MATTER, OmniThreads or FluNET, relying on the proposal's descriptions.
- Coverage is selective: roughly 25 sources, without a systematic search.

---

## 9. Sources

| # | Paper | Status | Extent reviewed |
|---|---|---|---|
| 1 | Al Mazrouei, *Anka: A Domain-Specific Language for Reliable LLM Code Generation*, arXiv:2512.23214 (2025) | preprint | abstract |
| 2 | Wu, Anderson, Guha, *The Best Programming Language for Tokenmaxxing*, arXiv:2607.22807 (2026) | preprint | full text (summary) |
| 3 | *AI Coders Are Among Us: Rethinking Programming Language Grammar Towards Efficient Code Generation* (SimPy), arXiv:2404.16333 | ISSTA 2024 | full text (summary) |
| 4 | *No Resource, No Benchmarks, No Problem? … No-Resource Languages* (Gleam, MoonBit), arXiv:2606.16827 (2026) | preprint | full text (summary) |
| 5 | *EsoLang-Bench*, arXiv:2603.09678 | ICLR 2026 | partial |
| 6 | Patel et al., *Evaluating In-Context Learning of Libraries for Code Generation*, arXiv:2311.09635 | NAACL 2024 | excerpts |
| 7 | Giagnorio et al., *Enhancing Code Generation for Low-Resource Languages: No Silver Bullet*, arXiv:2501.19085 | preprint | abstract |
| 8 | Joel, Wu, Fard, *Survey on LLM-based Code Generation for Low-Resource and DSLs*, arXiv:2410.03981 | review (111 papers) | abstract |
| 9 | *CangjieBench*, arXiv:2603.14501 | preprint | excerpts |
| 10 | Wang et al., *Executable Code Actions Elicit Better LLM Agents* (CodeAct), arXiv:2402.01030 | ICML 2024 | excerpts |
| 11 | Anthropic, *Code execution with MCP*, anthropic.com/engineering/code-execution-with-mcp (Nov 2025) | engineering blog | excerpts |
| 12 | AIMultiple, independent test of MCP code execution, aimultiple.com/code-execution-with-mcp | blog/benchmark | excerpts |
| 13 | Dantanarayana et al., *MTP: A Meaning-Typed Language Abstraction for AI-Integrated Programming*, OOPSLA 2025, doi:10.1145/3763092 | peer-reviewed | abstract |
| 14 | Hu, *Linguine: A Natural-Language Programming Language with Formal Semantics*, arXiv:2506.08396 | preprint | excerpts |
| 15 | Tam et al., *Let Me Speak Freely?*, EMNLP 2024 Industry, doi:10.18653/v1/2024.emnlp-industry.91 | peer-reviewed | excerpts |
| 16 | *The Format Tax*, arXiv:2604.03616 | preprint | excerpt |
| 17 | Ugare et al., *SynCode*, TMLR 2025 | peer-reviewed | excerpts |
| 18 | *Using Grammar Masking to Ensure Syntactic Validity…*, arXiv:2407.06146 | preprint | excerpt |
| 19 | Yue et al., *Does RL Really Incentivize Reasoning Capacity…?*, arXiv:2504.13837 | ICML 2025 | excerpts |
| 20 | Gabor, Lynch, Rosenfeld, *EvilGenie: A Reward Hacking Benchmark*, arXiv:2511.21654 | preprint | abstract |
| 21 | *BenchJack / Do Androids Dream of Breaking the Game?*, arXiv:2605.12673 | preprint | excerpts |
| 22 | *BaitBench*, Findings EMNLP 2026 | peer-reviewed | excerpt |
| 23 | *SWE-Bench Pro Verified*, arXiv:2609.08149 | preprint | excerpt |
| 24 | *The Verification Horizon: No Silver Bullet for Coding Agent Rewards*, arXiv:2606.26300 | preprint | excerpt |
| 25 | Luo, Kasirzadeh, Shah, *The More You Automate, the Less You See*, arXiv:2509.08713 | preprint | abstract |
| 26 | Beel, Kan, Baumgart, *Evaluating Sakana's AI Scientist*, arXiv:2502.14297 | preprint | abstract |
| 27 | Trehan, Chopra, *Why LLMs Aren't Scientists Yet*, arXiv:2601.03315 | preprint | abstract |
| 28 | Wang et al., *Voyager*, arXiv:2305.16291; review *Adaptation of Agentic AI*, arXiv:2512.16301; SAGE arXiv:2512.17102; EvoSkill arXiv:2603.02766 | various | excerpts |
| 29 | Ronacher, *A Language For Agents*, lucumr.pocoo.org (Feb 2026) | essay | excerpt |

SPELL (Zenodo), ll-lang, NURL and AILang are unreviewed projects worth following as competitors. They offer no peer-reviewed evidence here.

---

## 10. In plain language

Someone already built a small “LAMB” for data pipelines: Anka. A model learned it from its description and made fewer mistakes than in Python. Give a model a large, unfamiliar general-purpose language and it gets almost nowhere. LAMB has a chance while the model sees a small, clear slice of the vocabulary at any one time.

Fixing errors and reading unnecessary context consume much of the token budget. Other teams already saved 77–98% by loading only what the model needed. That makes clear diagnostics and selective context more promising than short sentences alone. Adjust the first experiment to test those mechanisms and compare against Anka as well as Python.


---

<!-- FILE: 14_LIMITATION_STRATEGY.md -->

# LAMB: addressing the six limitations identified in the research review

| Field | Value |
|---|---|
| Applies to | LAMB v0.0.4 + `LAMB_research_prior_art.md` (2026-12-09) |
| Nature | Design proposal and test plan. **Nothing here has been measured.** Each solution is a hypothesis with a falsifier. |
| Status | Candidate for inclusion as v0.0.5. Items marked **[DECISION]** require an author decision. |

---

## 0. Starting assumptions

Some limitations can only be addressed through design or accepted as boundaries.

| Limitation | Can it be addressed? | How |
|---|---|---|
| 1. Large unfamiliar languages perform poorly | **Yes, by design** | The model sees only a small active slice of the language |
| 2. Repairs consume tokens | **Yes: an opportunity for LAMB** | FluNET's binder and diagnostics directly address this cost |
| 3. MCP savings already exist without LAMB | **Incorporate them** | Build in the pattern and measure the incremental gain above it |
| 4. Small models suffer more | **Partially** | Change the task from writing a program to filling slots |
| 5. Constraining syntax harms reasoning | **Yes** | Plan freely, then apply the grammar only to the program block |
| 6. RLVR does not teach new capabilities | **Yes, through sequencing** | Start with SFT/distillation and use RLVR later to optimize cost |

One design addresses nearly all six: **a small LAMB core, an on-demand catalog and a shared IR**. Section 7 shows the pieces together.

---

## 1. Large unfamiliar languages → a small active language

### Problem

A model learns in context when the material fits and resembles familiar concepts. Gleam/MoonBit: ~1%. Anka (small DSL): 95.8%.

### Solution: separate the language from its vocabulary

```text
┌───────────────────────────────────────────────┐
│ CORE (always in context, fixed and small)     │  ~15–25 constructs:
│   sentence, roles, INTO, THEN, If/For/Repeat, │  binding, control flow,
│   Define, Require, basic types                │  effects, budget
├───────────────────────────────────────────────┤
│ ACTIVE VOCABULARY (per task, ≤ N patterns)    │  selected deterministically
│   e.g. Read CSV, Filter, Group, Save          │  by catalog search
├───────────────────────────────────────────────┤
│ CATALOG (outside context, arbitrary size)     │  thousands of capabilities
└───────────────────────────────────────────────┘
```

Rules:

1. **Freeze the core and keep it small.** Its complete grammar and five examples must fit a fixed budget (candidate: ≤1,500 tokens). This is LAMB's “Anka.”
2. **Keep the full catalog outside the prompt.** Give the model `Find capability for "<goal>"`, returning 3–5 patterns with role signatures and one executable example. Code performs BM25/embedding search over §10.2 manifests.
3. **Make every capability resemble a familiar sentence.** Use English verbs and roles (`from`, `to`, `using`, `into`). Avoid new keywords without natural-language counterparts. This distinguishes LAMB from Brainfuck.
4. **Provide generality through an escape hatch.** When the catalog lacks an operation:

   ```text
   Run CSharp block into result.
       // ordinary C# with typed input/output
   End block.
   ```

   Similarly, run a `Run Python block` in the sandbox. This makes the Python ecosystem accessible without reproducing it in the vocabulary. Matching Python's capabilities need not require matching the size of its vocabulary.
5. **Promotion loop (§17):** if a fallback block recurs in verified trajectories, it becomes a candidate capability. Usage data drives vocabulary growth.

### Test — R78

**Question:** Does correctness depend on active vocabulary size or total catalog size?

**Design:** Catalog with 50 / 200 / 1000 / 5000 capabilities × active slice of 5 / 20 / 100 / all, using the same G1–G2 tasks.

**Prediction to freeze:** With the slice fixed, correctness holds as the catalog grows. With the entire catalog in context, correctness falls beyond a threshold.

**Falsifier:** A decline with a fixed slice points to dominant retrieval errors. Measure `Find capability` accuracy separately.

---

## 2. Repair costs → a potential primary advantage

### Problem

OCaml costs 1.28–1.69× as much as Python because of error–repair loops, even though its final code is no longer.

### Solution: fix errors in one attempt

The FluNET binder already knows precisely what is missing. Use it at four levels:

| Level | Mechanism | Example |
|---|---|---|
| D0 — prevention | Catalog example matches the task exactly | Model copies the pattern |
| D1 — automatic repair without the model | When the binder has **exactly one** candidate, apply the fix and record it in the trace | `Filter users age >= 18` lacks `where`. Only one pattern matches, so insert it. |
| D2 — diagnostic with a ready-made patch | Include stable code, span, expected type and **a suggested patch written as a sentence** | `E-ROLE-001 at 2:14: Save requires TO <FilePath>. Try: "Save groups to "report.json" as JSON."` |
| D3 — semantic patch | Model returns only the corrected sentence by node ID | `patch node s4: ...` |

- **D1 is the most important level and consumes no tokens.** Apply it only when unambiguous and effect-preserving. Never supply a missing write path. Implicit guessing would violate §7.2.
- Run **`lamb check` before execution**. It is cheap, deterministic and free of effects. The model checks before running anything.
- Keep diagnostics to one line per error, at most three at once, without stack traces.

### Test

- Split token use in every trial into `first_draft`, `check_feedback`, `repair`, `discovery` and `execution_feedback`.
- Ablate raw FluNET diagnostics vs D2 vs D1+D2.
- **Prediction:** LAMB's `repair` share is lower than Python's at similar `first_draft` cost.
- **Falsifier:** If `repair` does not fall, the binder does not explain LAMB's advantage.

---

## 3. Incorporating MCP savings already available without a new language

### Problem

Loading tools on demand and processing data outside context saves 77–98.7%. Changing the syntax acts on a different source of cost.

### Solution

1. **Make this pattern the LAMB runtime default:** keep data in storage (`ArtifactRef`), show the model only summaries and schemas, and search the catalog as in §1. Make §§11.3 and 12.1 mandatory.
2. **Change the I-0001 baseline.** Use the following comparison:

   | Variant | Description |
   |---|---|
   | B0 | Ordinary JSON tool calling, historical reference |
   | **B1** | **Python + MCP code execution + lazy discovery**, main baseline |
   | B2 | Anka-like DSL (or Anka itself if available) |
   | L1 | LAMB Sentence + the same catalog and lazy discovery |
   | L2 | L1 + D1/D2 diagnostics |

3. **Allow for a gain other than token savings over B1.** LAMB may offer typed effects, budgets, a distinction between `Proposal<T>` and evidence, auditability, or a deterministic binder. **[DECISION]** If L1 ≈ B1 on tokens, should “same price, more guarantees” justify continuing? Record this as an acceptable outcome *before* the experiment to avoid moving the goalposts.

### Test

- Primary metrics: `tokens per accepted task` and `Pass@1 / 1k tokens`, comparing **L2 vs B1**.
- Token-independent metrics: unauthorized effects, “successes” without evidence, time to replay a run.

---

## 4. Changing the task for small models

### Problem

Without training, small models struggle more with an unfamiliar language.

### Solution: slot filling for small models

Program writing is open-ended generation. Selecting a capability and filling its roles uses classification and extraction, tasks small models do well.

```text
Large model (or human):  plan → sentence skeleton with gaps
Small model:             for each gap choose 1 of 5 patterns and fill the roles
Binder:                  check types, apply D1/D2
```

Example input for the small model (format to be decided):

```text
Goal: keep users aged 18 or more
Candidates:
  [1] Filter <Seq> where <Predicate> into <name>
  [2] Select <Seq> by <Key> into <name>
  [3] Take <n> from <Seq> into <name>
Available: users : Seq<User{name:Text, age:Int, country:Text}>
Answer with one sentence.
```

Additional steps in order of cost:

1. **Constrain decoding only for the sentence.** The grammar is narrow and little reasoning is required, minimizing the risk in §5.
2. **Route by the competency matrix (§15.4).** Assign G0–G1 to the small model, never G3+ until measurements support it.
3. **Further training (§6)** only if steps 1–2 are insufficient. Continued pretraining plus instruction transfer gave the greatest gains in the Gleam/MoonBit study. For small models, fine-tuning beat ICL.

### Test — revised R45

Replace “do small models gain more?” with **three modes × two model classes**: full program / slot filling / slots + constrained decoding.

**Prediction:** Slot filling substantially narrows the small–large model gap.

**Falsifier:** Failure even at selecting one of five choices points to the capability descriptions as the problem.

---

## 5. Syntax constraints can impair reasoning → two phases

### Solution

```text
Phase A (free):         plan in natural language, optionally using pseudocode
Phase B (constrained):  apply core + active vocabulary grammar only to <lamb>…</lamb>
```

- Generate the decoding grammar from the **active vocabulary** to keep it small and fast.
- Models with a built-in reasoning mode already have phase A. Constraints apply only to the final answer.
- An alternative is unconstrained generation + `lamb check` + D1/D2. The binder may catch enough errors to make constraints unnecessary.

### Test — refined R14

Compare unconstrained output / whole-response constraint / program-block-only constraint.

**Prediction:** Block-only ≥ unconstrained > whole-response on G2+ tasks, with small differences on G0–G1.

---

## 6. RLVR and learning new capabilities: sequence the methods

Yue et al. found that at high trial counts RLVR did not exceed the base model's capabilities. RL can still improve first-attempt success. Other work, including studies of very long RL training, disputes the broader conclusion. Treat this as an open question.

### Order for R67–R68

| Step | Method | Goal | Data source |
|---|---|---|---|
| 1 | ICL: core + active vocabulary + examples | Determine whether training is needed | — |
| 2 | **Synthetic corpus via shared IR** | SFT data without manual authoring | Python/C# solutions with oracle → deterministic lowering to IR → expansion to LAMB Sentence (as in MultiPL-T, translation from a data-rich language) |
| 3 | SFT / distillation from a strong model | Teach syntax and idioms | Verified Academy trajectories (§16.4) + step 2 corpus |
| 4 | RLVR | Fewer repairs and tokens, higher pass@1 | Same Academy, protected oracle |
| 5 | Evaluation | Test unseen task families | Held-out |

Always report **pass@1 and pass@k at large k** (e.g. 64) to detect narrowing.

Step 2 requires a genuinely shared, reversible IR (§7.2), an additional reason to build it early.

---

## 7. Combined architecture for v0.0.5 (candidate)

```mermaid
flowchart TD
    G[Task goal] --> P[Phase A: free planning]
    P --> F[Find capability — catalog search in code]
    CAT[(Capability catalog\noutside context)] --> F
    F --> AV[Active vocabulary ≤ N patterns]
    CORE[LAMB core\nalways in context] --> E
    AV --> E[Phase B: emit LAMB block\noptionally grammar-constrained]
    E --> CHK[lamb check / binder]
    CHK -- unambiguous error --> D1[D1: auto-repair + trace]
    CHK -- ambiguous --> D2[D2: diagnostic with patch]
    D2 --> E
    D1 --> IR[Shared IR]
    CHK -- ok --> IR
    IR --> RUN[Runtime: data outside context,\nArtifactRef, budgets, effects]
    RUN --> ESC[Run CSharp/Python block\nfor missing capabilities]
    RUN --> V[Protected verifier]
    V --> LED[Ledger / Academy]
    LED --> PROM[Promote recurring blocks\nto catalog §17]
    PROM --> CAT
    LED --> DATA[SFT corpus via IR]
```

Changes from v0.0.4:

- The core's **token budget** becomes a hard design requirement.
- Lazy discovery and out-of-context data are mandatory.
- **C#/Python escape hatches** are part of the language, replacing the ambition of a complete vocabulary.
- D1/D2 diagnostics are a **first-class feature** measured separately.
- Small models gain a slot-filling mode.
- Learning order: ICL → synthetic data via IR → SFT → RLVR.

**[DECISION] Model notation.** Models prototype in Python. Two paths:

- (a) Keep FluNET-like notation for everyone, consistent with the decision so far.
- (b) Allow a Python-like subset as an *additional* input notation lowered to the same IR. As in SimPy/DualCode, humans can read Sentence while the model writes familiar notation.

The v0.0.4 proposal explicitly says “do not silently pivot to Python-like.” This is a variant to measure in I-0001. The decision belongs to you.

---

## 8. Revised I-0001 (preregistration outline)

| Parameter | v0.0.4 | Proposal |
|---|---|---|
| Variants | Python, FluNET, Sentence, Agent | **B1** (Python + MCP code exec), B2 (Anka-like), FluNET, L1 (Sentence), L2 (Sentence + D1/D2), optionally L3 (Python-like → IR) |
| Models | 2 | 2: one small open-weight, one frontier |
| Modes | One | Full program / slots (small model only) |
| Tasks | T01–T32 | Start with T01–T24 (G0–G2, repairs) |
| Metrics | $C_{tokens}$, Pass@1, Pass@Budget | Add token use by phase, Pass@1/1k tokens, `Find capability` accuracy, D1 repair count |
| Included ablations | A1 | A1 + A5 (syntax and diagnostics together) |
| Novelty control | None | L1 with renamed keywords |
| Acceptable outcomes recorded in advance | Tie is a valid outcome | Add “L ≈ B1 on tokens, better on guarantees” as a separate named result |

24 tasks × 6 variants × 2 models × 3 repetitions = **864 trials**, plus small-model slot mode (24 × 2 L variants × 3 = 144), for **1,008 trials**. This is a calculated count awaiting budget approval. First run a harness smoke test without paid calls.

---

## 9. Remaining limitations

- **Native universality (“everything in LAMB”)** is sacrificed for the escape hatch. If that is unacceptable, limitation 1 returns in full.
- **Capability search quality** becomes a single point of failure.
- **D1 automatic repair** risks silently changing meaning. Tests must show it never changes effects.
- **Training** still requires access to weights, licensed data and a budget.
- Every prediction remains **unmeasured**.

---

## 10. In plain language

A model may struggle to learn a large unfamiliar language from a single sheet, but it can use a short reference card. LAMB gives it a few core rules and just the words it needs for the current task. The rest stay in a searchable catalog. When an operation is missing, the model can insert an ordinary C# or Python block.

Repairs consume the most tokens. LAMB should tell the model exactly where it needs `to` and how to write the corrected sentence, and fix unambiguous typos itself. Small models choose a sentence from a few suggestions. Teach models from examples first and use rewards for refinement at the end. Compare against the strongest available system, including the tools already available for Python.

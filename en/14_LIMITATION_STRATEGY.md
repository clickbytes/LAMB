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

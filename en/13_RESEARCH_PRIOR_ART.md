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

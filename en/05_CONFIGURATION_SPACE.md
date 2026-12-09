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

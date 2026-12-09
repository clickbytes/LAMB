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

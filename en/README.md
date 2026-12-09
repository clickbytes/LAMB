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

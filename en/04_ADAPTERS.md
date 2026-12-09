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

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

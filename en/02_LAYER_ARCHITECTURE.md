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

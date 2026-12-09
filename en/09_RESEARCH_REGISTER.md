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

# 09. Rejestr badań i mapa na fazy

Pełne brzmienia R01–R77: propozycja LAMB v0.0.4 §20. Tu: przypisanie do faz, priorytet i czy wolno EL. R78 i M01–M14 są nowe.

## 1. Priorytety

Legenda: **A** = w pierwszych fazach, **B** = później, **C** = warunkowo. EL: ✓ wolno, ◐ tylko bramki/generowanie, ✗ nie.

| Grupa | ID | Faza | Prio | EL |
|---|---|---|---|---|
| Language | R01, R02, R04 | P3, P5 | A | ✓ (EL-5) |
| Language | R03 (ludzie) | P5+ | B | ✗ |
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
| Verification | R36–R40 | P1 (przekrojowo) | **A** | ✗ (to oracle) |
| Learnability | R41–R45 | P3, P5 | A | ✓ |
| Granularity | R46–R50 | P6 | B | ✓ (EL-7) |
| Autonomous coding | R51–R57 | P4–P6 | B | ✓ (EL-5) |
| Self-extension | R58–R63 | P6 | B | ✓ (EL-6) |
| Enforced learning | R64–R66, R70 | P6 | B | ✓ |
| Enforced learning | R67–R69 | P7 | C | ✓ |
| Research intelligence | R71–R77 | P8 | C | ◐ |
| **Nowe** | R78 (aktywny słownik) | P3 | A | ✗ |
| **Nowe MATTER** | M01, M13 | P0 | **A** | ✗ |
| | M02, M03, M14 | P2 | **A** | ◐ / ✓ (EL-2, EL-3) |
| | M04, M05, M06 | P2 | A | ✓ (EL-1) |
| | M07–M11 | P4 | B | ✗ / ✓ (M11 przez Academy) |
| | M12 | P2–P4 | B | ◐ |

## 2. Rozkład liczności po fazach

```text
Liczba pytań przypisanych do fazy (█ = 1)
P0  ██                         2   (M01, M13)
P1  ██████                     6   (R05, R36–R40)
P2  ███████████████            15  (R16–R20 część, M02–M06, M12, M14...)
P3  ████████████████████       ~20
P4  ███████████████            ~15
P5  ████████                   ~8
P6  ████████████████████████   ~24
P7  ███                        3
P8  ████████████               12
```
Liczby przybliżone: część pytań jest w dwóch fazach. Dokładne przypisanie: tabela wyżej.

## 3. R78 (nowe)

**Pytanie:** czy poprawność LLM w LAMB zależy od rozmiaru aktywnie załadowanego słownika, a nie całego katalogu?
**Sprawdzian:** katalog 50/200/1000/5000 × aktywny wycinek 5/20/100/wszystko; zadania G1–G2.
**Falsyfikator:** spadek poprawności ze wzrostem katalogu przy stałym wycinku → dominują błędy wyszukiwania.

M01–M14: `03_MATTER_ROZWOJ.md` §5.

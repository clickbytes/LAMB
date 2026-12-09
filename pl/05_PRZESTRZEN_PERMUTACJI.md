# 05. Przestrzeń wariantów („permutacji”) i jak ją przeszukiwać

## 1. Korekta terminologii i założenia

- **Kombinacje, nie permutacje.** Wariant to wybór poziomu każdego czynnika; kolejność czynników nic nie zmienia.
- **Najwięcej wariantów ≠ najlepszy wynik.** Przy tysiącach porównań najlepszy wynik jest zawyżony przez szum (efekt zwycięzcy). Bez potwierdzenia na niewidzianych danych „najlepsza konfiguracja” jest często przypadkowa. Dlatego plan ma etap potwierdzający, którego wyniku nie wolno użyć do wyboru.
- **Cel praktyczny:** pokryć przestrzeń *szeroko* (wiele konfiguracji, mało prób każda), a *głęboko* tylko najlepsze.

## 2. Przestrzeń LAMB-Bench

| Czynnik | Poziomy | n |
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

Reguły wykluczeń (konfiguracje bez sensu):
- `slots` tylko dla F, L1, L3;
- `constrained_block` nie dla B0;
- `D1D2_autofix` tylko dla powierzchni z binderem (F, L1, L3);
- przy `repair_budget = 0` diagnostyka nie działa → tylko `raw`.

| Wielkość | Wartość |
|---|---|
| Pełny iloczyn | **46 656** |
| Po wykluczeniach | **23 904** |
| Próby pełne (32 zadania × 3 powtórzenia) | **2 294 784** |
| Tokeny przy 2000/próbę (hipotetycznie) | **4 589 568 000** |

Źródło: `data/factor_space.csv`, `data/design_counts.json`.

## 3. Plan etapowy

```mermaid
flowchart LR
    S0[S0 smoke test\n0 płatnych prób] --> S1[S1 screening\n192 konf. × 24 zad. × 1]
    S1 -->|top 25%| S2[S2 halving\n48 × 24 × 2]
    S2 -->|top 25%| S3[S3 refine\n12 × 32 × 3]
    S3 -->|top 4 + B1 + B2| S4[S4 potwierdzenie\nheld-out rodzina\n4 × 32 × 5]
```

| Etap | Konfiguracje | Zadania | Powt. | Próby | Tokeny @2000 |
|---|---|---|---|---|---|
| S1 screening | 192 | 24 | 1 | 4 608 | 9 216 000 |
| S2 halving | 48 | 24 | 2 | 2 304 | 4 608 000 |
| S3 refine | 12 | 32 | 3 | 1 152 | 2 304 000 |
| S4 confirm held-out | 4 | 32 | 5 | 640 | 1 280 000 |
| **Razem** | | | | **8 704** | **17 408 000** |

To **0,38%** pełnej przestrzeni. Próbka S1 (192 konfiguracji, ziarno 20261209): `data/screening_sample_S1.csv`.

```text
Próby (█ = 250)
S1 ██████████████████▍ 4608
S2 █████████▏          2304
S3 ████▌               1152
S4 ██▌                  640
```

Uwagi:
- S1 losuje konfiguracje jednostajnie z 23 904. **Lepsza alternatywa do rozważenia:** układ ortogonalny / Latin hypercube, który gwarantuje zrównoważenie poziomów — do decyzji w prerejestracji. Losowa próbka 192 może niedoreprezentować rzadkie kombinacje (np. `slots` × small).
- **B1 i B2 zawsze przechodzą do S4** niezależnie od rankingu — inaczej porównanie z najlepszą alternatywą zniknie.
- Liczba 2000 tokenów/próbę to założenie z propozycji LAMB, nie pomiar. Agentowe próby mogą kosztować 10–30× więcej (CangjieBench). S0 ma zmierzyć realną średnią przed zatwierdzeniem budżetu.

## 4. Jak wybierać zwycięzców między etapami

| Etap | Metoda | Dlaczego |
|---|---|---|
| S1 → S2 | Model efektów głównych (regresja logistyczna sukcesu na czynnikach) + ranking konfiguracji po dolnej granicy przedziału | Mało prób na konfigurację; efekty czynników są stabilniejsze niż wyniki pojedynczych konfiguracji |
| S2 → S3 | Successive halving na `Pass@1 / 1k tokenów` z bramką `Pass@1 ≥ próg` | Łączy jakość i koszt |
| S3 → S4 | Front Pareto (jakość, tokeny, czas) | Brak jednej arbitralnej punktacji (zgodnie z §19.5 LAMB) |
| S4 | Test sparowany na held-out, prerejestrowany próg non-inferiority | Jedyny etap, z którego wolno wyciągać wniosek |

## 5. Przestrzeń MATTER (deterministyczna)

576 komórek (`03_MATTER_ROZWOJ.md` §4). Brak losowości po stronie rdzenia i baseline’ów (poza adversarial_llm_written) → **pełny układ czynnikowy jest tani i powinien zostać wykonany w całości**.

## 6. Przestrzeń EL-1 (synteza programów rdzenia)

Przestrzeń programów 6 instrukcji o długości do kilkuset jest astronomiczna; tu nie wyliczamy kombinacji, tylko przeszukujemy (LLM-propozycje + mutacje + weryfikacja). Budżet ustalany w liczbie uruchomień rdzenia (tanie), np. 10⁵ uruchomień na operację.

# Pakiet planu: MATTER + warstwy dookoła (LAMB, OmniThreads, NOVA, Academy)

| Pole | Wartość |
|---|---|
| Wersja pakietu | plan-0.1 (kandydat), 2026-12-09 |
| Stan wejściowy | MATTER 0.33.0 (odczytane z GitHub `clickbytes/MATTER`, commit `085534e`), LAMB v0.0.4, research z 2026-12-09 |
| Charakter | Propozycja badawcza gotowa do rozpoczęcia prac. **Żaden wynik nie jest zmierzony.** Liczby prób i tokenów to obliczenia planistyczne. |
| Język | Polski; identyfikatory, kontrakty i schematy po angielsku |

## Jak czytać (kolejność)

| Plik | Co zawiera | Dla kogo |
|---|---|---|
| [00_STRESZCZENIE.md](00_STRESZCZENIE.md) | Cały plan na 2 stronach | wszyscy |
| [01_STAN_FAKTYCZNY.md](01_STAN_FAKTYCZNY.md) | Co naprawdę jest dziś w MATTER, LAMB, OmniThreads, NOVA | wszyscy, zwłaszcza agenci |
| [02_ARCHITEKTURA_WARSTW.md](02_ARCHITEKTURA_WARSTW.md) | Warstwy, granice odpowiedzialności, jedno źródło prawdy | architekt |
| [03_MATTER_ROZWOJ.md](03_MATTER_ROZWOJ.md) | Ścieżki rozwoju MATTER, decyzja kryterium 4, nowe pytania | autor, MATTER |
| [04_ZAWLECZKI.md](04_ZAWLECZKI.md) | 12 adapterów/shimów: kontrakt, niezmienniki, test | implementacja |
| [05_PRZESTRZEN_PERMUTACJI.md](05_PRZESTRZEN_PERMUTACJI.md) | Przestrzeń czynników, ile kombinacji, jak przeszukiwać | badania |
| [06_ENFORCED_LEARNING.md](06_ENFORCED_LEARNING.md) | Gdzie wolno i gdzie nie wolno, pętle, bramki, nagrody | badania, Academy |
| [07_PROTOKOL_EKSPERYMENTOW.md](07_PROTOKOL_EKSPERYMENTOW.md) | Prerejestracja, etapy, statystyka, wielokrotne porównania | badania |
| [08_ROADMAPA.md](08_ROADMAPA.md) | Fazy P0–P8, bramki wyjścia, zależności | wszyscy |
| [09_REJESTR_BADAN.md](09_REJESTR_BADAN.md) | R01–R78 + kandydaci M01–M14 dla MATTER, z mapą na fazy | badania |
| [10_RYZYKA_I_DECYZJE.md](10_RYZYKA_I_DECYZJE.md) | Ryzyka, decyzje autora, warunki stopu | autor |
| [11_INSTRUKCJE_DLA_AGENTOW.md](11_INSTRUKCJE_DLA_AGENTOW.md) | Handoff gotowy do wklejenia | agenci |
| [12_ZRODLA.md](12_ZRODLA.md) | Źródła z poziomem odczytu | wszyscy |
| [13_RESEARCH_PRIOR_ART.md](13_RESEARCH_PRIOR_ART.md) | Wcześniejszy research (kopia) | — |
| [14_STRATEGIA_OGRANICZEN.md](14_STRATEGIA_OGRANICZEN.md) | Wcześniejsza strategia 6 ograniczeń (kopia) | — |
| [ALL_IN_ONE.md](ALL_IN_ONE.md) | Wszystkie powyższe w jednym pliku | kto woli jeden plik |
| [data/](data/) | CSV/JSON: przestrzeń czynników, próbka konfiguracji S1, czynniki turnieju MATTER, liczby planu | maszyny i LLM |
| [templates/](templates/) | Szablony: manifest prerejestracji, rekord doświadczenia, manifest przypadku, specyfikacja zawleczki | implementacja |

## Konwencje wykresów (czytelne dla LLM)

- Diagramy: bloki ` ```mermaid `.
- Wykresy wartości: tabele Markdown + paski ASCII (`█` = jednostka podana w podpisie).
- Dane surowe: `data/*.csv`, `data/*.json` — wszystkie liczby w tekście pochodzą z `data/design_counts.json`.
- Statusy: `istnieje` / `częściowo` / `nie istnieje` / `propozycja`.

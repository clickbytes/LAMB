# 00. Streszczenie

## Cel

Rozwinąć **MATTER** (rejestr wiedzy, dowodów i badań na małym, stałym rdzeniu relacyjnym NOVA) oraz wszystkie warstwy wokół niego — od drobnych adapterów („zawleczek”) po LAMB i Academy — tak, by:

1. od pierwszego tygodnia dało się prowadzić badania z prerejestracją,
2. w obszarach z weryfikowalnym oracle można było stosować **Enforced Learning** (EL),
3. najlepszy wynik końcowy wyłaniał się z **przeszukania jak największej przestrzeni wariantów**, ale bez fałszywych zwycięzców.

## Najważniejszy fakt wejściowy

MATTER 0.33.0 ma 84 stojące twierdzenia i 33 wersje, ale **siedem kolejnych remisów** z najlepszym baseline’em (SQL, Datalog, zapytanie rekurencyjne). Kryterium 4 („pustość”) w `HYPOTHESIS.md` mówi: jeśli każdy przypadek jest robiony równie dobrze istniejącą metodą, kierunek uznaje się za pusty, a **autor decyduje, czy zawęzić, czy zatrzymać**. Ten werdykt jest otwarty i stoi na pierwszym miejscu kolejki MATTER.

**Dlatego plan zaczyna się od decyzji autora (faza P0), a nie od budowania.** Proponuję trzy opcje (szczegóły: `03_MATTER_ROZWOJ.md`):

| Opcja | Co znaczy | Ryzyko |
|---|---|---|
| **A. Zawęzić** | MATTER jako warstwa semantyki i metodyki (ledger) dla LAMB/OmniThreads; część 2 (rdzeń) odłożona lub zawężona decyzją | Utrata najbardziej oryginalnej części |
| **B. Ostatnia seria rozstrzygająca** | 3 iteracje na przypadkach pisanych **przez innych** + baseline’y pisane **adwersaryjnie** (także przez EL) | Kolejne remisy = mocny dowód pustości |
| **C. A + B równolegle** (rekomendacja) | Integracja z LAMB idzie na części 1 (semantyka na hoście), a rdzeń dostaje uczciwą ostatnią szansę | Wymaga dyscypliny: dwie ścieżki, osobne twierdzenia |

## Korekta założenia „największej liczby permutacji”

- To są **kombinacje czynników**, nie permutacje (kolejność czynników nie ma znaczenia).
- Pełna przestrzeń LAMB-Bench: **46 656** konfiguracji, **23 904** sensownych, × 32 zadania × 3 powtórzenia = **2 294 784 prób** (~4,6 mld tokenów przy 2000/próbę). Niewykonalne.
- **Więcej kombinacji ≠ lepszy wynik.** Im więcej wariantów, tym większa szansa, że „zwycięzca” wygrał przypadkiem (efekt zwycięzcy, wielokrotne porównania). To dokładnie błąd „post-hoc selection”, który MATTER tępi.
- Rozwiązanie: **szeroko przeszukać tanio, wąsko potwierdzić drogo**. Plan etapowy: 8 704 próby (0,38% pełnej przestrzeni), z potwierdzeniem na wstrzymanej rodzinie zadań.
- Wyjątek: eksperymenty MATTER są deterministyczne i tanie (bez LLM) — tam **pełny układ czynnikowy jest możliwy**: 576 komórek turnieju przypadek × baseline × kodowanie × autor przypadku.

```text
Próby LLM w planie etapowym (█ = 250 prób)
S1 screening   4608  ██████████████████▍
S2 halving     2304  █████████▏
S3 refine      1152  ████▌
S4 confirm      640  ██▌
razem          8704
pełna przestrzeń 2 294 784  (≈ 9179 × █)
```

## Gdzie Enforced Learning ma sens (skrót)

| Obszar | EL? | Oracle |
|---|---|---|
| EL-1 Synteza programów na rdzeń NOVA (≤32 encje, 6 instrukcji) | **Tak — najlepszy kandydat** | Uruchomienie na rdzeniu + niezależna referencja |
| EL-2 Adwersaryjne baseline’y dla MATTER | **Tak** | Referencja przypadku |
| EL-3 Generowanie przypadków rozstrzygających | Ograniczone | Wymaga recenzji autora |
| EL-4 Higiena rekordów MATTER | Tylko bramki | `build.py --check` |
| EL-5 Binding/naprawa LAMB | **Tak** | Binder + oracle zadań |
| EL-6 Promocja recipes | Tak | Testy kontraktu + niezależny verifier |
| Status twierdzeń, nowość, werdykt kryterium 4, prawda naukowa | **Nie** | Brak oracle; decyzja ludzka |

## Fazy

P0 decyzje → P1 zawleczki odczytu → P2 turniej MATTER + EL-1/EL-2 → P3 LAMB-Bench S1–S2 → P4 most OmniThreads → P5 S3–S4 potwierdzenie → P6 silnik doświadczeń i promocja → P7 opcjonalny trening → P8 research jako program. Szczegóły i bramki: `08_ROADMAPA.md`.

## Na chłopski rozum

MATTER siedem razy z rzędu wypadł „na remis” ze zwykłymi bazami danych. Zanim zbudujemy wokół niego cały świat, trzeba uczciwie zdecydować: albo dajemy mu ostatnią, twardą szansę na cudzych zadaniach i z przeciwnikami, którzy naprawdę chcą go pokonać, albo traktujemy go jako dobry sposób prowadzenia notatek naukowych, a nie jako przełomowy silnik. Najlepiej robić jedno i drugie naraz. Sprawdzanie „wszystkich wariantów” robimy jak w rekrutacji: najpierw szybkie sito dla wielu, potem dokładny test dla kilku, a na końcu sprawdzian na zadaniach, których nikt wcześniej nie widział.

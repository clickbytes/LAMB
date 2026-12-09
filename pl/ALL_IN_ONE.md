

---

<!-- FILE: README.md -->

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


---

<!-- FILE: 00_STRESZCZENIE.md -->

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


---

<!-- FILE: 01_STAN_FAKTYCZNY.md -->

# 01. Stan faktyczny (2026-12-09)

Źródło dla MATTER: `README.md`, `HYPOTHESIS.md`, `OPEN_QUESTIONS.md` z `clickbytes/MATTER` przy commicie `085534e86d0b36ae0a66dfe65c97a07ce590c74b`, odczytane dziś. Dla pozostałych projektów: propozycja LAMB v0.0.4 (nie czytałem ich repozytoriów ponownie).

## 1. MATTER 0.33.0

| Pozycja | Wartość |
|---|---|
| Wersja | 0.33.0, 2026-12-09; 33 wydane wersje |
| Ostatnia iteracja | I-0033 (Q-0029, wspólna linia źródeł, dane z NICEIL): **siódmy remis** |
| Następne pytanie | Q-0030: czy forma oddziela, czego dotyczy zmierzona wartość, lepiej niż klucz obcy |
| Twierdzenia stojące | 84: 2 assumed, 14 reported, 59 checked, 9 derived |
| Obalone/wycofane | C-0049 (refuted), C-0053 (withdrawn) |
| Rdzeń | NOVA v0.2.0, przypięty `vendor/NOVA` @ `5e6eeb9`; 6 instrukcji, **32 encje** |
| Narzędzia | `build.py`, `research.py` (`context ID`, `check ID`), `init.py`; tylko biblioteka standardowa Pythona |
| Licencje | kod MIT, rekordy CC-BY-4.0 |
| Powiązania | zależy od NOVA; siostrzany NOVA-X (tańsze wykonanie) |

### Sformułowanie (trzy części)
1. **Relacje w kontekście** — warunki, jednostki, rama, pochodzenie; unknown / absent / inapplicable / contradictory.
2. **Jeden mały rdzeń jako ledger** — obliczenia w zadeklarowanych modułach poza rdzeniem, każde wywołanie zapisane; pojęcie wchodzi do rdzenia, gdy potrzebują go dwie niezależne dziedziny.
3. **Między skalami** — redukcje, które mówią, co zachowują i co tracą.

### Co już pokazano (wybór)
| Obszar | Wynik | Rekordy |
|---|---|---|
| Krotki na rdzeniu | 31 krotek arity 0–4 w drzewie mieści się; bezpośrednie kodowanie wymaga 33 encji (o 1 za dużo) | C-0003–C-0009, C-0032 |
| Cztery stany wiedzy | 18 światów, obserwacje jako cięcia; UNKNOWN ≠ 0; CONTRADICTION | C-0010–C-0012 |
| Arytmetyka | Liczby „klasowe”; iloczyn mieści się gdy (x+1)(y+1) ≤ 33; kodowanie bitowe w miejscu sięga poziomu 63 | C-0013–C-0015, C-0031, C-0047–C-0058 |
| Jednostki | Błąd wymiaru odrzucany, nie liczony | C-0025–C-0027 |
| Redukcje ze stratą | Dwa spiny: rdzeń raportuje granicę straty; automat: świadek naruszenia | C-0028–C-0030, C-0037–C-0039, C-0043 |
| Kryterium 4 | Baseline’y nie tracą nic na **żadnym** z przypadków | C-0069, C-0073, C-0077, C-0080, C-0084, C-0086 |

### Co jest otwarte
| ID | Temat | Potrzebuje |
|---|---|---|
| Q-0003 | Które formalizmy już oddzielają 4 stany | dane (lektura) |
| Q-0009 → Q-0010 → Q-0011 | Wodór → molekuła → poniżej atomu | dane; Q-0011 autor |
| Q-0013 | Istniejące redukcje zachowujące obserwable | dane |
| Q-0030 | Czego dotyczy pomiar | dane |
| Q-0031 | Problemy na „strony matematyki” redukowane do małego stwierdzenia (start: AVED) | dane |
| Q-0032 | Konsolidacja po 0.28–0.30 | dane |
| T-0005 | Podział: co zostaje w MATTER, reszta handoffu NOVA osobno | **autor** |
| T-0006 | Pełne teksty Belnap, Codd, Reiter, Imieliński–Lipski | dostęp |
| — | **Werdykt kryterium 4 po siedmiu remisach** | **autor** |

### Wniosek z I-0033 zapisany w samym MATTER
Pytanie o osiągalność (reachability) **nie rozróżnia metod o tym samym zasięgu**. To ważna wskazówka projektowa: kolejne przypadki muszą badać różnicę w tym, *co da się wyrazić bez dodatkowej konwencji*, a nie w tym, co da się policzyć.

## 2. LAMB v0.0.4
| Pozycja | Status |
|---|---|
| Koncepcja, rejestr R01–R77 | dokument |
| Eksperyment semantyczny | 21/21 testów, ograniczony podzbiór (Python) |
| Parser/binder LAMB | nie istnieje (FluNET.Classic jest bazą) |
| LAMB-Bench | 0 wykonanych prób LLM |
| Research prior art i strategia ograniczeń | gotowe (pliki 13, 14) |

## 3. Pozostałe
| Projekt | Status według propozycji LAMB |
|---|---|
| FluNET.Classic | 0.2.0-alpha.2, .NET 8; binder, LSP, CLI istnieją; nie budowano ponownie |
| OmniThreads | 0.3.0, lokalny backend P1, .NET 10, 63 testy .NET; GitHub read-only, brak writeback |
| NOVA | v0.2.0 przypięty w MATTER; ograniczenia zasobowe (32 encje) |
| NOVA-X | siostrzany projekt MATTER (tańsze wykonanie); nie czytany |

## 4. Czego nie wiem
- Treści `AGENTS.md`, `docs/FRAMEWORK.md`, `reviews/2026-12-09-lab-cases.md` MATTER (nie czytane dziś) — **agent musi je przeczytać przed zmianą rekordów**.
- Aktualnego stanu NOVA-X i OmniThreads po 2026-11-29.


---

<!-- FILE: 02_ARCHITEKTURA_WARSTW.md -->

# 02. Architektura warstw

## 1. Mapa

```mermaid
flowchart TB
    subgraph L5[Warstwa 5: Użytkownik i agenci]
        H[Człowiek / autor] 
        AG[Agenci LLM]
    end
    subgraph L4[Warstwa 4: Język i orkiestracja]
        LAMB[LAMB Sentence / IR / runtime]
        AC[LAMB Academy: generator, harness, curriculum]
    end
    subgraph L3[Warstwa 3: Praca]
        OT[OmniThreads: TaskSpec, ContextBundle, Run, Evidence, ChangeSet, Review, Acceptance]
    end
    subgraph L2[Warstwa 2: Wiedza]
        M[MATTER: claims, questions, decisions, tasks, sources, iterations, evidence]
        BL[Baseline harness: SQL, Datalog, ASP, Python]
    end
    subgraph L1[Warstwa 1: Wykonanie]
        NOVA[NOVA core: 6 instrukcji, 32 encje]
        NX[NOVA-X: tańsze wykonanie]
        MOD[Moduły numeryczne hosta]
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

## 2. Jedno źródło prawdy dla każdego rodzaju stanu

| Rodzaj stanu | Właściciel | Pozostali tylko… |
|---|---|---|
| Treść i status twierdzenia naukowego, dowody, źródła, decyzje badawcze | **MATTER** (rekordy w repo) | odwołują się przez ID + hash |
| Zadanie, kontekst, przebieg, zmiana kodu, recenzja, akceptacja | **OmniThreads** | odwołują się przez wersjonowane referencje |
| Manifest eksperymentu LLM, wyniki prób, doświadczenia | **Academy** (append-only) | odwołują się; MATTER dostaje twierdzenie dopiero po iteracji |
| Semantyka zdań, katalog capabilities | **LAMB** (manifesty) | czytają |
| Wynik obliczenia na rdzeniu | **NOVA run** (log + hash) | MATTER zapisuje go jako dowód |

Reguła z propozycji LAMB §5 zachowana: ten sam artefakt dowodowy użyty w dwóch miejscach ma jeden ID i hash — **nie** liczy się jako dwa niezależne dowody (to jest zresztą dokładnie problem Q-0029).

## 3. Kierunki przepływu (kto do kogo pisze)

```mermaid
flowchart LR
    AC[Academy] -- wyniki prób --> LED[(Academy ledger)]
    LED -- agregat po iteracji --> M[MATTER iteration + claim]
    OT[OmniThreads] -- Evidence ref --> M
    M -- read-only export Z1 --> LAMB
    M -- read-only export Z1 --> OT
    LAMB -- TaskSpec --> OT
    NOVA[NOVA run] -- log+hash --> M
```

Zasady:
- **MATTER nie jest zapisywany automatycznie przez agentów EL.** Rekordy powstają przez normalny proces MATTER (`AGENTS.md`, `build.py --check`, wersja, decyzja). EL produkuje *kandydatów* i *dowody*, nie statusy.
- Eksport MATTER (Z1) jest tylko do odczytu.
- OmniThreads nie interpretuje hipotez naukowych.

## 4. Warstwy LAMB względem MATTER

| LAMB | Odpowiednik w MATTER | Uwaga |
|---|---|---|
| `Known<T>`, `Unknown`, `Absent`, `Inapplicable`, `Conflict` | część 1 sformułowania | Dodać piąty stan z C-0070/C-0073: „szukano w zakresie, nie znaleziono” — LAMB go dziś nie ma |
| `Proposal<T>` ≠ `EvidenceRef` | claim type/status | Zgodne |
| `Find claims without independent evidence` | lineage (Q-0029) | Implementacja przez Z2, nie kopiowanie logiki |
| Budżety, efekty | brak | MATTER nie musi tego mieć |

**Korekta do LAMB v0.0.4 §8.2:** lista typów wiedzy powinna zawierać `NotFoundWithin<Scope>` (wynik C-0070–C-0073). Inaczej LAMB zgubi rozróżnienie, które MATTER już zbadał.


---

<!-- FILE: 03_MATTER_ROZWOJ.md -->

# 03. Rozwój MATTER

## 1. Punkt decyzyjny: kryterium 4

`HYPOTHESIS.md`, kryterium 4: jeśli po trzech kolejnych iteracjach żadne twierdzenie ostrzejsze od sformułowania nie zostało zapisane i przetestowane, **albo każdy przetestowany przypadek robi równie dobrze istniejąca metoda, bez zysku w tym, co jest jawne**, kierunek jest pusty i autor decyduje: zawęzić albo zatrzymać.

Stan: drugi warunek jest spełniony na wszystkich siedmiu przypadkach z baseline’em (C-0080, C-0084, C-0086). Pierwszy warunek **nie** — są ostrzejsze twierdzenia (np. C-0061 wylicza 13 testowanych wyostrzeń). Werdykt należy do autora.

**Zasada MATTER, której plan nie może złamać:** „Wynik przeciw części spotyka się z decyzją, która zawęża część, nigdy z ponownym odczytaniem.” Zatem ścieżka A nie może być opisana jako „MATTER zawsze był o metodyce” — musi być **zapisaną decyzją zawężającą**.

### Trzy opcje

```mermaid
flowchart TD
    V{Werdykt kryterium 4\nautor} --> A[A: Zawęzić\nczęść 2 odłożona/zawężona]
    V --> B[B: Seria rozstrzygająca\n3 iteracje, cudze przypadki,\nadwersaryjne baseline'y]
    V --> C[C: A + B równolegle]
    V --> S[Stop kierunku]
    B --> B1{Zysk na ≥1 cudzym przypadku\nwedług reguły I-0027?}
    B1 -- tak --> CONT[Kontynuacja części 2\nnowe wyostrzenie]
    B1 -- nie --> A
    C --> A
    C --> B
```

| | A | B | C (rekomendacja) |
|---|---|---|---|
| Co dalej z rdzeniem | zawężony do roli rejestru wywołań | ostatnia seria | ostatnia seria |
| Co z integracją LAMB | od razu, na części 1 (host) | po serii | od razu, na części 1 |
| Twierdzenia | nowa decyzja `formulation: changed` | bez zmiany do końca serii | dwie osobne ścieżki twierdzeń |
| Koszt | niski | średni | średni |

## 2. Ścieżki prac (tracks)

| Track | Cel | Pierwsze kroki | EL? |
|---|---|---|---|
| **MT-1 Rozstrzygnięcie** | Przypadki, które mogą przerwać remisy | Q-0030; przypadki pisane przez inne projekty laboratorium i spoza; baseline’y pisane przez kogoś, kto *chce* wygrać | EL-2, EL-3 |
| **MT-2 Granice rdzenia** | Ile realnie mieści 32 encje / 6 instrukcji | synteza programów (krotki, liczby, czytniki grafów) z oracle; porównanie z NOVA-X | **EL-1** |
| **MT-3 Konsolidacja** | checked → derived, nowość z literatury | Q-0032, T-0006 (pełne teksty), Q-0003, Q-0013 | nie |
| **MT-4 Integracja** | MATTER jako warstwa wiedzy LAMB/OmniThreads | Z1 eksport, Z2 zapytania, Z5 most | nie (inżynieria) |
| **MT-5 Fizyka** | Q-0009 wodór → Q-0010 molekuła | niski priorytet (D-0007) | nie |
| **MT-6 Q-0031 kompresja** | „strony matematyki” → małe stwierdzenie, start AVED | katalog zamrożony przed porównaniem, miara wspólna z NOVA | częściowo (generowanie kandydatów) |

## 3. Dlaczego remisy — i jak projektować przypadki, które mogą je przerwać

Analiza wyników negatywnych (zgodnie z zasadą „negatyw może ukrywać odpowiedź”):

| Obserwacja | Co z niej wynika | Konsekwencja dla projektu przypadków |
|---|---|---|
| I-0033: reachability nie rozróżnia metod o tym samym zasięgu | Remis jest **gwarantowany** tam, gdzie pytanie jest obliczalne przez obie strony | Nie testować „czy znajdzie”, testować „ile konwencji trzeba dopisać, by baseline nie pomylił się” |
| Remisy na przypadkach pisanych przez projekt | Autor przypadku zna rozwiązanie w obu formach | Przypadki od innych autorów (już w kolejce) |
| Baseline’y pisane przez ten sam zespół | Mogą być „zbyt dobre” (znają pułapkę) albo „zbyt słabe” | Dwa reżimy: baseline naiwny (pierwsze podejście praktyka) i adwersaryjny (najlepszy możliwy). Raportować oba |
| C-0078: kolumna konwencji jest poprawna wtedy i tylko wtedy, gdy… | Istnieje dowód warunków, w których baseline działa | **Projektować przypadki poza tym warunkiem** — bez naginania do wyniku: prerejestrować, że to celowy test granicy |
| Rdzeń ograniczony do 32 encji | Część przypadków nie mieści się | Rozdzielić: ograniczenie zasobu = zakres, nie porażka (zgodnie z regułą „failure caused only by size”) |

**Nowa metryka kandydacka (do prerejestracji):** `conventions_added` — liczba konwencji, kolumn, flag lub reguł, które baseline musi dodać ponad schemat naiwny, żeby dać odpowiedź referencyjną na wszystkich itemach; obok `host_work_counted`. Remis w poprawności przy `conventions_added > 0` po stronie baseline’u i `= 0` po stronie formy to zysk w sensie kryterium 4 („w tym, co jest jawne”) — **ale tylko jeśli ta reguła zostanie zapisana przed pierwszym uruchomieniem** i zaakceptowana decyzją. Sam MATTER mierzy już coś podobnego w Q-0033 („z nie więcej konwencjami niż najlepszy baseline”).

## 4. Turniej baseline’ów (pełny układ czynnikowy)

Eksperymenty MATTER są deterministyczne i tanie, więc tu **wolno i warto** przejść wszystkie kombinacje.

| Czynnik | Poziomy | n |
|---|---|---|
| case | Q-0030, Q-0031a (AVED closure), Q-0031b (CMB independence), Q-0031c (replaced assumption), T-0008a (kolejność obserwacji), T-0008b (krok vs obserwacja), EXT1, EXT2 | 8 |
| baseline | sql_null, sql_flags_fk, datalog_souffle, python_dict, belnap4_impl, asp_clingo, owl_reasoner, adversarial_llm_written | 8 |
| core_encoding | direct, tree, chain_bits_inplace | 3 |
| case_author | self, lab_other, external | 3 |
| **razem** | | **576 komórek** |

Źródło: `data/matter_tournament_factors.json`. Uwaga: `case_author` jest cechą przypadku, nie swobodnym czynnikiem — w praktyce część komórek będzie pusta (przypadek ma jednego autora). Pełne 576 to górna granica.

Wynik każdej komórki: `{correct_items, total_items, conventions_added, host_work, entities_used, halted, outcome ∈ {gain, tie, loss, out_of_scope}}`.

```text
Oczekiwany rozkład (HIPOTEZA, nie pomiar) dla obecnych przypadków własnych:
tie          ████████████████████  (dotychczas 7/7)
gain         ?
loss         ?
out_of_scope ?   (limit 32 encji)
```

## 5. Proponowane nowe pytania (kandydaci M — nie są rekordami MATTER)

Identyfikatory M01–M14 to robocze etykiety tego planu. Po akceptacji autora stają się rekordami `questions/Q-xxxx` według `AGENTS.md`.

| ID | Pytanie | Zamknięcie | Track |
|---|---|---|---|
| M01 | Czy reguła `conventions_added` jest dopuszczalną miarą „zysku w tym, co jawne”? | Decyzja autora przed użyciem | MT-1 |
| M02 | Czy na przypadkach pisanych przez inne projekty laboratorium (NICEIL, AVED…) forma bije baseline naiwny i remisuje z adwersaryjnym? | Turniej, prerejestracja | MT-1 |
| M03 | Czy istnieje przypadek, w którym adwersaryjny baseline potrzebuje ≥1 konwencji więcej niż forma przy tej samej poprawności? | Turniej + EL-2 | MT-1 |
| M04 | Jakie minimalne programy rdzenia (encje, instrukcje) realizują operacje z C-0013–C-0058, znalezione przeszukiwaniem? | EL-1, oracle | MT-2 |
| M05 | Czy czytnik pętlowy z C-0082/C-0083 uogólnia się na grafy z >3 zależnościami na węzeł w 32 encjach? | Dowód + testy | MT-2 |
| M06 | Gdzie NOVA-X zmienia granicę zasięgu bez naruszenia części 2 (praca hosta policzona)? | Porównanie NOVA vs NOVA-X | MT-2 |
| M07 | Czy stan „szukano w zakresie, nie znaleziono” daje się przenieść do typów LAMB bez utraty rozróżnień? | Testy round-trip Z1 → LAMB | MT-4 |
| M08 | Czy eksport rekordów MATTER (Z1) zachowuje wszystkie relacje i hash przy round-trip? | Test własności | MT-4 |
| M09 | Czy `Find claims without independent evidence` w LAMB daje te same wyniki co MATTER dla wszystkich twierdzeń? | Testy różnicowe | MT-4 |
| M10 | Czy dowody z OmniThreads Evidence i MATTER claims nie liczą się podwójnie w zintegrowanym rejestrze? | Przypadek lineage z Q-0029 na danych integracji | MT-4 |
| M11 | Czy agent LLM z dostępem do Z2 popełnia mniej błędów statusu (proposal vs evidence) niż bez? | Academy A/B | MT-4 |
| M12 | Q-0031: które problemy z katalogu AVED redukują się z policzoną pracą hosta? | Katalog zamrożony | MT-6 |
| M13 | Czy metryka „pustości” daje się sformalizować jako test statystyczny po N przypadkach? | Decyzja + protokół | MT-1 |
| M14 | Czy przypadki generowane przez EL-3 są oceniane przez zewnętrznego recenzenta jako nienaciągnięte? | Ślepa ocena | MT-1 |

## 6. Kolejność dla MATTER (propozycja)

1. Werdykt kryterium 4 + decyzja M01 (autor).
2. T-0005 (podział NOVA handoff) — porządek przed rozbudową.
3. Q-0030 zgodnie z kolejką (ma już rekord).
4. Turniej (P2) na Q-0030 + dwóch cudzych przypadkach.
5. Równolegle MT-2 z EL-1 (nie dotyka twierdzeń, produkuje kandydatów programów).
6. Konsolidacja co trzecią iterację (już zasadą MATTER).


---

<!-- FILE: 04_ZAWLECZKI.md -->

# 04. Zawleczki (shimy, adaptery, małe narzędzia)

Każda zawleczka: mała, bez stanu własnego (chyba że jawnie), z jednym kontraktem, testem i właścicielem. Status wszystkich: **nie istnieje** (propozycja).

## 1. Lista

| ID | Nazwa | Co robi | Wejście → Wyjście | Język | Faza |
|---|---|---|---|---|---|
| Z1 | `matter-export` | Eksport rekordów MATTER do JSONL ze stabilnym schematem | repo MATTER @ commit → `export/{claims,questions,decisions,tasks,sources,iterations}.jsonl` + `manifest.json` (hash każdego rekordu) | Python stdlib (jak MATTER) | P1 |
| Z2 | `matter-query` | Zapytania tylko do odczytu, opakowanie `research.py context/check` | ID / filtr → JSON | Python stdlib | P1 |
| Z3 | `nova-run` | Deterministyczne uruchomienie programu na przypiętym rdzeniu z manifestem | program + manifest → status, encje, instrukcje, wynik, hash logu | Python + C driver NOVA | P1 |
| Z4 | `baseline-harness` | Jednolite uruchamianie baseline’ów | case manifest → wynik per item + `conventions_added` | Python; sqlite3, Soufflé, clingo (opcjonalnie) | P2 |
| Z5 | `ot-bridge` | Mapowanie TaskSpec/Evidence OmniThreads ↔ T-/Q-/C- MATTER | referencje → referencje (bez kopiowania treści) | C# lub HTTP/MCP | P4 |
| Z6 | `lamb-knowledge` | Capabilities LAMB: `Find claims…`, `Explain claim…`, `Trace lineage…` | zdanie LAMB → wywołanie Z2 | C# (FluNET module) | P4 |
| Z7 | `academy-harness` | Uruchamianie prób LLM, izolacja, pomiar | manifest eksperymentu → rekordy prób | Python lub C# | P1–P3 |
| Z8 | `exp-ledger` | Append-only rejestr doświadczeń | rekord próby → plik JSONL + hash łańcucha | Python stdlib | P1 |
| Z9 | `token-meter` | Normalizacja zużycia tokenów różnych dostawców | odpowiedź API → `{input, output, reasoning_extra, cached, unknown[]}` | Python | P1 |
| Z10 | `sandbox-runner` | Uruchomienie kodu kandydata: brak sieci, limity, czysty checkout | kod + testy → wynik z zewnątrz kontenera | Docker/bubblewrap | P1 |
| Z11 | `oracle-vault` | Chronione testy i held-out poza zasięgiem kandydata | ID zadania → wynik (bez ujawnienia treści) | osobny proces/repo | P1 |
| Z12 | `relations-reader` | Odczyt `relations.toml` laboratorium (projekty powiązane) | toml → graf projektów | Python stdlib | P2 |

## 2. Zależności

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
    Z8 -. agregat po iteracji .-> MATTER[(MATTER rekordy)]
    Z12 --> Z4
```

## 3. Niezmienniki (testy obowiązkowe)

| Zawleczka | Niezmiennik | Test |
|---|---|---|
| Z1 | Eksport jest deterministyczny: ten sam commit → te same bajty | uruchom 2×, porównaj hash |
| Z1 | Żaden rekord nie ginie, żadna relacja nie ginie | liczności vs `build.py`; round-trip |
| Z2 | Tylko odczyt: brak zapisu w repo MATTER | uruchom z repo read-only |
| Z3 | Ten sam program + rdzeń @ `5e6eeb9` → ten sam log | 2× + hash |
| Z3 | Praca hosta jest raportowana osobno | pole `host_steps` obowiązkowe |
| Z4 | Baseline nie widzi referencji | referencja tylko w Z11 |
| Z5 | Brak duplikacji dowodów: ten sam hash = jeden dowód | test lineage (jak Q-0029) |
| Z7 | Każda próba ma manifest zamrożony przed startem | hash manifestu w rekordzie |
| Z8 | Append-only: rekord nie może być zmieniony | łańcuch hash, test manipulacji |
| Z9 | Nieznana kategoria tokenów = `unknown`, nie 0 | test na odpowiedziach bez pola |
| Z10 | Kandydat nie może zmienić verifiera | exploit `conftest.py`, edycja testów, odczyt historii Git (z researchu) |
| Z11 | Held-out nie wycieka do promptów | grep hashy fragmentów w logach |

## 4. Kolejność budowy (najmniejszy działający przekrój)

```text
Tydzień 1–2:  Z1 → Z2 → Z3            (MATTER czytelny dla maszyn, rdzeń uruchamialny)
Tydzień 2–3:  Z9 → Z10 → Z11 → Z8 → Z7 (harness z pomiarem i ochroną)
Tydzień 3–4:  Z4 → Z12                 (turniej MATTER)
Później:      Z5 → Z6                  (integracja z OmniThreads i LAMB)
```
Tygodnie są szacunkiem orientacyjnym dla jednej osoby z agentami, nie zobowiązaniem.

Szablon specyfikacji: `templates/zawleczka_spec.md`.


---

<!-- FILE: 05_PRZESTRZEN_PERMUTACJI.md -->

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


---

<!-- FILE: 06_ENFORCED_LEARNING.md -->

# 06. Enforced Learning — gdzie i jak

**Definicja robocza (z LAMB §16):** rodzina metod, które wymuszają kontakt propozycji AI z weryfikowalnym wynikiem: wykonanie → sprawdzenie → naprawa → zapis doświadczenia → (opcjonalnie) uczenie wag. Nazwa programu badawczego, nie istniejąca metoda ML.

## 1. Test kwalifikacji obszaru

Obszar nadaje się do EL tylko gdy **wszystkie cztery** są prawdziwe:
1. Istnieje oracle niezależny od kandydata (inny kod, inny autor).
2. Oracle jest deterministyczny albo ma znany, mały szum.
3. Kandydat nie może czytać ani zmieniać oracle.
4. Sukces nie zmienia statusu wiedzy naukowej automatycznie (produkuje kandydata lub dowód, nie decyzję).

## 2. Mapa obszarów

| ID | Obszar | Oracle | Nagroda (bramki × efektywność) | Ryzyko hackingu | Werdykt |
|---|---|---|---|---|---|
| EL-1 | Synteza programów na rdzeń NOVA (krotki, arytmetyka, czytniki grafów) | uruchomienie Z3 + referencja Python niezależna | `A = halted ∧ correct_all ∧ no_host_work`; `R = A·(w1 + w2·(1 − entities/32) + w3·(1 − instr/limit))` | niski: rdzeń zamknięty, 6 instrukcji | **TAK — priorytet** |
| EL-2 | Adwersaryjne baseline’y (agent ma pobić lub zremisować z formą) | referencja przypadku (Z11) | `A = correct_all`; `R = A·(1 − conventions_added/k)` | średni: baseline może „zakodować odpowiedzi” → test na wariantach przypadku | **TAK** |
| EL-3 | Generowanie przypadków rozstrzygających | brak pełnego: wymaga ludzkiej oceny „czy nie naciągnięty” | tylko bramki: przypadek skończony, zamrożony, z referencją; ocena ślepa | wysoki: generator nauczy się przypadków pod formę | **OGRANICZONE**: generuj, nie nagradzaj; selekcja przez autora/zewn. recenzenta |
| EL-4 | Higiena rekordów MATTER (format, odwołania, poziom odczytu źródeł) | `build.py --check` | tylko bramka | niski | **tylko bramki**, bez optymalizacji |
| EL-5 | Binding i naprawa LAMB (Academy curriculum 01–07) | binder + oracle zadań | `A·(w1 + w2·E_tokens + w3·E_repairs)` | średni → ochrona z §6 researchu | **TAK** |
| EL-6 | Promocja recipes/capabilities | testy kontraktu + niezależny verifier + amortyzacja G(n) | bramki + G(n) > 0 | średni | **TAK** (kandydaci do akceptacji) |
| EL-7 | Routing modeli / granularność | pomiar Academy | koszt poprawnego wyniku | niski | **TAK** (bandyt, bez treningu wag) |
| — | Status twierdzeń, nowość, kryterium 4, wnioski naukowe, prawda hipotez | brak | — | — | **NIE** |

## 3. Pętle

```mermaid
flowchart LR
    subgraph FAST[Fast loop - w próbie]
        G[propozycja] --> C[check/run] --> V{oracle}
        V -- fail, budżet --> R[naprawa] --> C
    end
    subgraph EXP[Experience loop - między próbami]
        V -- wynik --> L[(Z8 ledger)]
        L --> RET[retrieval podobnych przypadków]
        RET --> G
    end
    subgraph TRAIN[Training loop - opcjonalny]
        L --> DS[kuracja: tylko zweryfikowane, z licencją]
        DS --> SFT[SFT / destylacja]
        SFT --> RL[RLVR - tylko optymalizacja kosztu]
        RL --> HO[held-out]
    end
```

Kolejność metod (z researchu): ICL → SFT/destylacja → RLVR. Zawsze raportować pass@1 **i** pass@k przy dużym k.

## 4. EL-1 szczegółowo (najlepszy pierwszy kandydat)

Dlaczego najlepszy: rdzeń jest mały i zamknięty (6 instrukcji, 32 encje), wynik jest binarnie sprawdzalny, a MATTER już pokazał, że kodowanie zmienia zasięg o rząd wielkości (unarnie tablica trzech poziomów wodoru nie mieści się w 32 encjach — C-0045; z sumą bitową w miejscu liczenie orbitali dochodzi do poziomu 63 — C-0056). To przypomina przeszukiwanie krótkich programów w stylu AlphaDev.

Protokół:
1. Lista operacji docelowych (z C-0013–C-0083): suma, iloczyn, porównanie, czytnik zależności, liczenie orbitali.
2. Dla każdej: referencja w Pythonie (Z11), zbiór wejść testowych zamrożony, wejścia ukryte.
3. Generator: LLM proponuje program + mutacje lokalne (wymiana instrukcji, kolejność, ponowne użycie encji).
4. Z3 uruchamia; nagroda wg tabeli.
5. Najlepsze programy → **kandydat** do rekordu MATTER (claim typu computation, przez normalny proces, z dowodem Z3).
6. Metryka badawcza: czy znalezione programy przesuwają granice z C-0031/C-0056 (np. iloczyn większych liczb w 32 encjach)?

Ważne: wynik EL-1 może **wzmocnić część 2 hipotezy** (więcej mieści się w rdzeniu), ale nie rozstrzyga kryterium 4 (bo to pytanie o przewagę nad baseline’ami, a nie o pojemność).

## 5. EL-2 szczegółowo

Celem jest **zrobić MATTER najtrudniejszego możliwego przeciwnika**: agent dostaje przypadek i ma napisać baseline (SQL/Datalog/Python), który daje odpowiedź referencyjną z jak najmniejszą liczbą konwencji. To wzmacnia uczciwość kryterium 4: jeśli nawet zoptymalizowany przeciwnik potrzebuje więcej konwencji, zysk formy jest realny. Jeśli nie — remis jest mocny.

Ochrona: baseline sprawdzany na wariantach przypadku (zmienione nazwy, kolejność, dodatkowe itemy), żeby wykryć zakodowanie odpowiedzi.

## 6. Ochrona przed reward hacking (wspólna)

Pełna lista wektorów: `13_RESEARCH_PRIOR_ART.md` §6. Minimum:
- oracle w Z11, verifier poza kontenerem kandydata (Z10);
- reset całego drzewa, brak historii Git, brak sieci;
- warianty wejść; held-out rodziny;
- sędzia LLM jako drugi detektor, nie jedyny;
- każda zmiana wag/strategii promowana tylko po held-out (S4).


---

<!-- FILE: 07_PROTOKOL_EKSPERYMENTOW.md -->

# 07. Protokół eksperymentów

## 1. Cykl jednej iteracji

```mermaid
sequenceDiagram
    participant A as Autor
    participant P as Prerejestracja (manifest)
    participant H as Harness (Z7/Z4/Z3)
    participant O as Oracle (Z11)
    participant L as Ledger (Z8)
    participant M as MATTER
    A->>P: pytanie, przewidywanie, falsyfikator, progi
    P->>P: hash manifestu, commit
    P->>H: start (manifest zamrożony)
    H->>O: wyniki kandydatów
    O-->>H: ocena (bez ujawnienia oracle)
    H->>L: wszystkie próby, także porażki i awarie
    L->>A: raport: co działa, co nie, czego nie sprawdzono, koszt
    A->>M: iteracja + decyzja + twierdzenia (proces MATTER)
```

## 2. Zawartość prerejestracji (minimum)

Szablon: `templates/prereg_manifest.yaml`.

- pytanie i ID (R/M/Q);
- przewidywanie kierunkowe **i** dopuszczalne interpretacje (w tym remis);
- falsyfikator;
- czynniki, poziomy, wykluczenia, sposób losowania;
- zadania/przypadki z hashami; held-out wydzielony;
- modele z dokładną wersją, narzędzia, ziarna;
- metryki główne (1–2) i drugorzędne;
- progi: poprawności, non-inferiority, budżetu;
- reguła wyboru między etapami;
- korekta wielokrotnych porównań;
- reguła stopu (budżet, bezpieczeństwo).

## 3. Statystyka

| Sytuacja | Metoda |
|---|---|
| Sukces binarny, sparowane zadania | McNemar / regresja logistyczna z efektem losowym zadania |
| Tokeny (skośne) | mediany, bootstrap przedziałów; model mieszany log(tokenów) z efektem zadania (jak Tokenmaxxing) |
| Wielokrotne porównania w S1–S3 | traktować jako eksploracyjne; **bez** wniosków istotności |
| S4 | jedna prerejestrowana hipoteza główna; ewentualne drugorzędne z korektą Holma |
| Non-inferiority | z góry ustalony margines δ dla Pass@1 (kandydat: 5 pp — **[DECYZJA]**) |
| Brak istotności | nie jest równoważnością; raportować przedział |

## 4. Statusy wyników

`accepted`, `rejected`, `unresolved`, `infrastructure_error`, `out_of_scope` (np. limit 32 encji), `not_covered` (wariant nie obsługuje zadania — nie mylić z porażką modelu).

## 5. Raport iteracji

Stała struktura (zgodna z MATTER §22.3 LAMB): co działa / co nie działa / czego nie sprawdzono / koszt (tokeny, czas, pieniądze) / co zmienia się w hipotezie / następne pytanie. Wyniki negatywne i remisy mają osobną sekcję **„co może ukrywać ten negatyw”**.


---

<!-- FILE: 08_ROADMAPA.md -->

# 08. Roadmapa

Tygodnie są orientacyjne (jedna osoba + agenci), nie zobowiązaniem. Fazy mogą się nakładać tam, gdzie graf na to pozwala.

## 1. Fazy i bramki

| Faza | Zakres | Główne wyniki | Bramka wyjścia | Ok. tyg. |
|---|---|---|---|---|
| **P0 Decyzje** | Werdykt kryterium 4, M01 (`conventions_added`), T-0005, notacja L3, margines δ, budżet | Zapisane decyzje (MATTER `decisions/`, LAMB D-xx) | Wszystkie **[DECYZJA]** z pliku 10 rozstrzygnięte lub jawnie odłożone | 0–1 |
| **P1 Zawleczki odczytu i harness** | Z1, Z2, Z3, Z8, Z9, Z10, Z11, Z7 | Eksport MATTER, uruchamialny rdzeń, harness z ochroną | Testy niezmienników §3 pliku 04 zielone; S0 smoke test bez płatnych wywołań | 1–4 |
| **P2 MATTER: turniej + EL-1/EL-2** | Z4, Z12; Q-0030; 2 przypadki cudze; EL-1 na 3 operacjach | Macierz 576 komórek (górna granica), kandydaci programów | Iteracja MATTER zamknięta wg jego reguł; raport remis/zysk/strata | 3–8 |
| **P3 LAMB-Bench S1–S2** | 6 powierzchni, 9 czynników | Model efektów czynników, 48 konf. | Raport eksploracyjny; brak wniosków istotności | 5–10 |
| **P4 Most OmniThreads + LAMB knowledge** | Z5, Z6; jedno zadanie od TaskSpec do Acceptance | Działający przekrój pionowy | Odtworzenie przebiegu, brak duplikacji dowodów (M10) | 8–12 |
| **P5 LAMB-Bench S3–S4** | 12 → 4 konf. + B1, B2; held-out | Wynik potwierdzający | Prerejestrowany test S4 wykonany; wynik zapisany niezależnie od kierunku | 10–14 |
| **P6 Silnik doświadczeń i promocja** | EL-5, EL-6, EL-7; recipes z amortyzacją | Wersjonowany katalog, routing | G(n) > 0 bez regresji kontraktów | 14–20 |
| **P7 Trening (opcjonalny)** | SFT/destylacja → RLVR na modelu z dostępem do wag | Dostrojony model | Held-out + porównanie z „lepsze narzędzia zamiast treningu” | warunkowo |
| **P8 Research jako program** | ScientificMethod@1 na MATTER ledger | Kontrolowane grafy hipotez | Prerejestracja, odtworzenie, poprawne statusy porażek | warunkowo |

## 2. Graf zależności

```mermaid
flowchart TD
    P0[P0 Decyzje] --> P1[P1 Zawleczki + harness]
    P1 --> P2[P2 MATTER turniej + EL-1/EL-2]
    P1 --> P3[P3 LAMB-Bench S1-S2]
    P2 --> P4[P4 Most OmniThreads + LAMB knowledge]
    P3 --> P5[P5 LAMB-Bench S3-S4]
    P4 --> P6[P6 Doświadczenia + promocja]
    P5 --> P6
    P6 --> P7[P7 Trening - opcjonalny]
    P6 --> P8[P8 Research jako program]
    P2 --> P8
    P7 -. jeśli opłacalny .-> P8
```

## 3. Oś czasu (ASCII Gantt, tygodnie)

```text
tydz.     0    2    4    6    8   10   12   14   16   18   20
P0        ██
P1         ████████
P2                ██████████
P3                     ██████████
P4                               ████████
P5                                    ████████
P6                                              ████████████
P7                                                   ░░░░░░░░ (warunkowo)
P8                                                   ░░░░░░░░ (warunkowo)
```

## 4. Warunki stopu / zmiany kursu

| Sygnał | Reakcja |
|---|---|
| P2: siedem → dziesięć remisów, także na cudzych przypadkach i z adwersaryjnymi baseline’ami | Autor: zawężenie części 2 (opcja A) albo stop kierunku rdzenia |
| P3: L1/L2 nie lepsze od B1 w tokenach ani w poprawności | Zapisać remis; rozważyć opcję „ta sama cena, więcej gwarancji” tylko jeśli zapisana w P0 |
| P5: B2 (Anka-like) ≥ L2 | LAMB nie wnosi ponad mały DSL; rozważyć wariant A z §9.3 LAMB (rozszerzenie FluNET) |
| Dowolna faza: reward hacking wykryty w > X% prób EL | Wstrzymać EL w danym obszarze, wzmocnić Z10/Z11 |
| Koszt S0 > 3× założenia 2000 tokenów/próbę | Przeliczyć budżet przed S1 |


---

<!-- FILE: 09_REJESTR_BADAN.md -->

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


---

<!-- FILE: 10_RYZYKA_I_DECYZJE.md -->

# 10. Ryzyka i decyzje

## 1. Decyzje autora (P0)

| ID | Decyzja | Domyślna propozycja | Co zmienia inna odpowiedź |
|---|---|---|---|
| DEC-01 | Werdykt kryterium 4 MATTER | Opcja C (zawężenie części 1 do integracji + seria rozstrzygająca dla rdzenia) | A: szybsza integracja, rdzeń poza planem; B: integracja czeka; stop: P2 tylko MT-3 |
| DEC-02 | Czy `conventions_added` liczy się jako zysk „w tym, co jawne” (M01) | Tak, jeśli zapisane przed pierwszym uruchomieniem | Nie: kryterium 4 opiera się tylko na poprawności → remisy prawie pewne |
| DEC-03 | T-0005 podział handoffu NOVA | Wykonać przed P2 | Bez podziału: ryzyko mieszania odpowiedzialności MATTER/NOVA |
| DEC-04 | Notacja L3 (Python-like → IR) w LAMB-Bench | Włączyć jako wariant mierzony | Wyłączona: mniej porównań, brak odpowiedzi na „czy model chce pisać w Pythonie” |
| DEC-05 | Margines non-inferiority δ | 5 pp Pass@1 | Mniejszy: więcej prób w S4 |
| DEC-06 | Budżet tokenów/pieniędzy P3–P5 | Po S0; plan 8 704 próby jako górna granica | — |
| DEC-07 | Modele (2 małe open, 2 frontier) | Wybór po S0, wersje zamrożone | — |
| DEC-08 | Czy wynik „L ≈ B1 w tokenach, lepszy w gwarancjach” jest akceptowalnym sukcesem LAMB | Tak, jako osobno nazwany wynik | Nie: remis tokenowy = porażka LAMB |
| DEC-09 | Czy agenci EL mogą proponować rekordy MATTER | Tylko jako kandydaci; zapis przez normalny proces | — |
| DEC-10 | Skąd przypadki zewnętrzne (EXT1, EXT2) | Inne projekty laboratorium + jeden zupełnie spoza | Tylko własne: kryterium 4 słabiej rozstrzygalne |

## 2. Ryzyka

| Ryzyko | P-stwo | Skutek | Mitygacja |
|---|---|---|---|
| Kolejne remisy MATTER | wysokie | Kierunek rdzenia pusty | Opcja C; zapisany warunek stopu |
| Efekt zwycięzcy w przeszukiwaniu | wysokie bez S4 | Fałszywie „najlepsza” konfiguracja | S4 na held-out, B1/B2 zawsze w S4 |
| Reward hacking w EL | średnie | Zawyżone wyniki | Z10/Z11, warianty, sędzia LLM |
| Koszt agentowych prób ≫ 2000 tokenów | średnie | Budżet ×10–30 | S0 przed S1 |
| Rozjazd wersji .NET (FluNET 8, OmniThreads 10) | średnie | Z5/Z6 opóźnione | Adapter HTTP/MCP zamiast referencji bibliotecznej |
| Generator przypadków (EL-3) uczy się przypadków „pod formę” | wysokie | Fałszywy zysk MATTER | Brak nagrody, ślepa recenzja (M14) |
| Podwójne liczenie dowodów MATTER ↔ OmniThreads | średnie | Błędne statusy | Z5 z testem lineage (M10) |
| Przeładowanie projektu (za dużo zawleczek naraz) | średnie | Nic nie działa do końca | Kolejność z 04 §4; jeden przekrój pionowy na fazę |
| Prywatne/nieliczencjonowane dane w korpusie EL | niskie–średnie | Problem prawny | Kuracja w Z8: pole licencji obowiązkowe |

## 3. Warunki, przy których plan należy przepisać

- Werdykt „stop” dla MATTER → P2 i P4 się zmieniają (LAMB knowledge oparty o prostszy rejestr).
- S0 pokazuje, że FluNET nie da się uruchomić w harnessie w rozsądnym czasie → wariant F wypada, L1 przez własny mały binder.
- Odkrycie pracy, która już robi to, co MATTER część 1 (Q-0003) → twierdzenia oznaczone jako reformulacja.


---

<!-- FILE: 11_INSTRUKCJE_DLA_AGENTOW.md -->

# 11. Instrukcje dla agentów (handoff)

Blok do wklejenia agentowi. Zastępuje handoff z LAMB v0.0.4 §22.4 dla tego planu.

```text
You are working on the MATTER + LAMB programme (plan-0.1, 2026-12-09).

READ FIRST, in this order, before changing anything:
1. This package: README.md, 00_STRESZCZENIE.md, 01_STAN_FAKTYCZNY.md, 10_RYZYKA_I_DECYZJE.md.
2. In clickbytes/MATTER: AGENTS.md, HYPOTHESIS.md, build/BRIEF.md, docs/FRAMEWORK.md.
   MATTER's own rules override this package wherever they conflict.
3. Check which decisions DEC-01..DEC-10 the author has recorded. Do not act on an
   undecided one; do the preparatory work and stop at the decision.

HARD RULES
- Never write or change MATTER records (claims/, questions/, decisions/, sources/,
  iterations/, tasks/) outside MATTER's own process (python build.py --check,
  a version, a decision). Enforced-learning agents produce CANDIDATES and EVIDENCE,
  never statuses.
- A result against a part of the hypothesis is met by a decision that narrows it,
  never by rereading the part.
- Freeze a manifest (templates/prereg_manifest.yaml) before any run that can be
  scored. Record every attempt, including failures, timeouts and infrastructure errors.
- Oracles and held-out sets live outside the candidate's workspace (Z11). The
  verifier runs outside the candidate's container (Z10). No network, no Git history
  in candidate workspaces.
- No paid model calls before the S0 smoke test passes and DEC-06 is recorded.
- No external writes, publication, training or deployment without explicit author
  approval for that act.
- No invented measurements, no novelty claims, no AI output treated as evidence.
- Ties and negative results are valid results. Each report has a section
  "what this negative may hide".

ORDER OF WORK (phase P1 first)
Z1 matter-export -> Z2 matter-query -> Z3 nova-run -> Z9 token-meter -> Z10 sandbox
-> Z11 oracle-vault -> Z8 exp-ledger -> Z7 academy-harness -> S0 smoke test.
Each shim: spec from templates/zawleczka_spec.md, invariant tests from 04_ZAWLECZKI.md §3.

REPORT after each unit of work: what works, what fails, what was not tested,
cost (tokens, time), what changes in the hypothesis, next highest-value question.
```

## Podział ról agentów

| Rola | Może | Nie może |
|---|---|---|
| Builder (zawleczki) | pisać kod Z1–Z12, testy | dotykać rekordów MATTER |
| Case writer | proponować przypadki (EL-3) | oceniać własnych przypadków |
| Baseline adversary (EL-2) | pisać baseline’y | widzieć referencji |
| Core synthesizer (EL-1) | proponować programy NOVA | zmieniać rdzenia ani drivera testów |
| Verifier | uruchamiać oracle | być tym samym agentem co builder |
| Recorder | przygotować szkic iteracji MATTER | zatwierdzić decyzji |
| Autor (człowiek) | decyzje, werdykty, akceptacje | — |


---

<!-- FILE: 12_ZRODLA.md -->

# 12. Źródła

| # | Źródło | Poziom odczytu | Użyte w |
|---|---|---|---|
| 1 | `clickbytes/MATTER` README.md @ `085534e` | pełny | 01, 03 |
| 2 | `clickbytes/MATTER` HYPOTHESIS.md @ `085534e` | pełny | 01, 03 |
| 3 | `clickbytes/MATTER` OPEN_QUESTIONS.md @ `085534e` | pełny | 01, 03 |
| 4 | LAMB v0.0.4 propozycja (załącznik rozmowy) | pełny | wszystkie |
| 5 | `13_RESEARCH_PRIOR_ART.md` (29 pozycji literatury z poziomami odczytu) | — | 05, 06 |
| 6 | `14_STRATEGIA_OGRANICZEN.md` | — | 02, 05 |
| 7 | `data/design_counts.json`, `data/factor_space.csv` — obliczone 2026-12-09 w Claude Science (run `run_1awdy3rsvxb875d95k2v3255fv`) | — | 00, 05 |

Nieczytane (do przeczytania przez agenta przed pracą): MATTER `AGENTS.md`, `build/BRIEF.md`, `docs/FRAMEWORK.md`, `reviews/2026-12-09-lab-cases.md`, `docs/BENCHMARK_PROTOCOL.md`; repozytoria NOVA, NOVA-X, OmniThreads (stan po 2026-11-29), FluNET.Classic.


---

<!-- FILE: 13_RESEARCH_PRIOR_ART.md -->

# LAMB — research: stan wiedzy pod hipotezy v0.0.4

| Pole | Wartość |
|---|---|
| Dotyczy | LAMB v0.0.4, „Kompleksowa propozycja…” (2026-12-09) |
| Zakres | Przegląd literatury i prac pokrewnych pod sekcje 4.4 i 24.1 propozycji oraz konfrontacja hipotez (R01–R77) z opublikowanymi wynikami |
| Data | 2026-12-09 |
| Charakter | Ukierunkowany przegląd (~15 wyszukiwań, kilka pełnych odczytów). **To nie jest przegląd systematyczny.** Wyniki z arXiv są w większości preprintami bez recenzji. |
| Pomiary własne | Brak. Żadnych nowych wywołań LLM ani benchmarków. |

**Przyjęta interpretacja prośby „research pod to”:** wykonać research, który dokument sam wskazuje jako brakujący (§4.4: „W przyszłym researchu należy ustalić wersje, zakres i aktualność…”; §24.1: „należy zweryfikować w odrębnym literature review”), i sprawdzić, co istniejące badania mówią o centralnych hipotezach LAMB. Nie budowałem prototypu ani harnessu I-0001.

---

## 1. Najważniejsze wnioski w pięciu punktach

1. **Najmocniejszy pojedynczy wynik za LAMB: Anka (grudzień 2025).** Mały DSL do potoków danych z ograniczoną, jawną składnią, nauczony wyłącznie in-context, dał na zadaniach wieloetapowych 100% vs 60% dla Pythona (Claude 3.5 Haiku). To niemal dokładnie poziom G2 „Pipeline” z LAMB. Ale: 100 zadań, dwa modele, jedna domena.
2. **Najmocniejsze wyniki przeciw (lub ograniczające): nieznane języki ogólnego przeznaczenia.** Gleam i MoonBit dają zero-shot ~0–1% pass@1 na trudnym benchmarku; dokumentacja w kontekście (RAG) podnosi to tylko do kilku procent. EsoLang-Bench: 0% powyżej poziomu Easy. **Pozorna sprzeczność z Anką ma rozstrzygnięcie (sekcja 4): uczy się mały, zamknięty, „angielsko-podobny” słownik; nie uczy się duży, obcy język ogólny.** To bezpośrednio uderza w ambicję „uniwersalności Pythona”.
3. **Tokeny nie idą tam, gdzie zakłada §12.** Badanie „Tokenmaxxing” (2026) pokazuje, że droższy język (OCaml, 1,28–1,69× Python) nie ma dłuższego kodu — nadwyżka bierze się z **pętli naprawy błędów kompilacji**. Skracanie składni to słaba dźwignia; diagnostyka i trafność za pierwszym razem — mocna.
4. **Największe udokumentowane oszczędności tokenów (77–98,7%) pochodzą z zarządzania kontekstem i programowego wykonania narzędzi, nie ze składni.** Odpowiada to ablacjom A3/A7 z §19.6, a nie A1. I-0001 bada więc dźwignię o najmniejszym spodziewanym efekcie.
5. **Kilka elementów planu ma już mocne wsparcie empiryczne:** ochrona przed reward hacking (§16.5), log śladów i dowodów w researchu (MATTER), ostrożność wobec RLVR (§16.6) i rozdzielenie propozycji od dowodu. Są też wyniki, które powinny zmienić plan: constrained decoding może pogarszać rozumowanie, a RLVR zawęża pass@k.

---

## 2. Mapa prac pokrewnych (prior art)

Dokument słusznie nie deklaruje nowości. Research potwierdza, że niemal każdy filar LAMB ma bliski odpowiednik:

| Filar LAMB | Najbliższe istniejące prace | Co z tego wynika dla LAMB |
|---|---|---|
| Kontrolowany angielski z formalną semantyką | **Linguine** (2025, NUS): controlled English + statyczna analiza + klasyczny potok kompilatora; Inform 7; COBOL jako historyczny precedens problemów z niejednoznacznością; przegląd CNL (Kuhn) | Gramatyka FluNET-like nie jest nowością. Wkładem może być typed binding z metadanych CLR + pomiar na LLM. |
| Język projektowany dla LLM | **Anka** (DSL potoków danych), **SimPy** (gramatyka AI-oriented dla Pythona), **SPELL** (dataflow w JSON), **ll-lang**, **NURL**, AILang; eseje Ronachera („A Language For Agents”) i Marrona | Pole jest zatłoczone i rośnie od 2025. LAMB musi się zmierzyć z Anką jako baseline, nie tylko z Pythonem. |
| AI jako typowana capability | **MTP — Meaning-Typed Programming** (OOPSLA 2025, abstrakcja `by`), DSPy, BAML, LMQL | Model „AI jako typowana capability” (§11.1) ma recenzowany precedens. `Proposal<T>` i budżety mogą być różnicą, ale trzeba to wykazać. |
| Kod jako akcja zamiast JSON | **CodeAct** (ICML 2024): kod Pythona jako akcje, do 30% mniej akcji, przewaga na 17 LLM | Silny argument za Pythonem jako warstwą akcji. LAMB musi wygrać z CodeAct, nie z JSON tool-calling. |
| Leniwe odkrywanie narzędzi, wykonanie poza kontekstem | Anthropic „Code execution with MCP” (150k → 2k tokenów), Cloudflare „Code Mode”, Tool Search Tool (~85% redukcji) | Mechanizmy A3/A7 z §12 i §19.6 już istnieją w produkcji. To baseline, nie innowacja. |
| Biblioteka umiejętności, samorozszerzanie | **Voyager** (biblioteka wykonywalnych umiejętności), LILO/ReGAL (library learning), SAGE (RL + skill library), EvoSkill, SkillFoundry, ASPIRE (dodaje do biblioteki tylko naprawy potwierdzone przez świeżego verifiera), Agent Skills (SKILL.md) | §17 to znany kierunek. ASPIRE jest niemal identyczny z regułą promocji z §17.2 — warto go przeczytać przed R58–R63. |
| Grammar-constrained decoding | SynCode, grammar masking dla DSL (MontiCore), YieldLang, kaskadowe GCD z zachowaniem CoT | R14 ma bogatą literaturę i znany problem (sekcja 5.3 niżej). |
| Benchmarki języków niszowych | MultiPL-E/MultiPL-T, McEval, CangjieBench, benchmarki Gleam/MoonBit, EsoLang-Bench | Gotowe metodologie dla R41–R43 i metryki „Pass@1 na 1k tokenów”. |
| AI scientist / grafy hipotez | Sakana AI Scientist (i niezależna, krytyczna ewaluacja), Agent Laboratory, AI Scientist v2, Lossfunk (4 próby, 3 porażki) | §13 i R71–R77 muszą zacząć od znanych trybów awarii. |
| RLVR i reward hacking | Yue i in. (2025), EvilGenie, SpecBench, BenchJack, BaitBench, SWE-Bench Pro Verified | §16.5–16.6 są zgodne z najnowszą wiedzą; kilka konkretnych exploitów warto dopisać do testów R70. |

---

## 3. Konfrontacja hipotez z dowodami

Skala: **↑** wspiera, **↓** podważa lub ogranicza, **↔** mieszane lub zależne od warunków.

| Hipoteza / pytanie | Dowód | Kierunek | Komentarz |
|---|---|---|---|
| R04/R01: kontrolowana składnia → wyższa poprawność LLM | Anka: 95,8% ogółem, 100% vs 60% (Python) na wieloetapowych; GPT-4o-mini +26,7 pp | ↑ | Domena = potoki danych (G2). Nie uogólniać na G3+. Brak w abstrakcie wyniku Pythona ogółem. |
| R41: modele szybko przyswajają nieznany język | Gleam/MoonBit zero-shot 0–1%; few-shot/RAG do ~2–12%; EsoLang 0% powyżej Easy; GPT-4 „nietrywialnie” uczy się Isabelle z opisu słów kluczowych | ↓ / ↔ | Zależy od wielkości i „obcości” języka. Sekcja 4. |
| R21, §12: krótsza składnia → mniej tokenów | SimPy: −10,4% tokenów dla tokenizerów GPT-4; trening tylko na SimPy pogarsza wyniki, potrzeba dużego zbioru do fine-tuningu | ↔ | Zysk z samej składni rzędu ~10%, i to po treningu. Zgodne z ostrzeżeniem §3.2 dokumentu. |
| §12.2: koszt całego zadania > koszt kodu | Tokenmaxxing: nadwyżka OCaml to naprawy błędów kompilacji, plik końcowy nie dłuższy; Gemma ~45 tys. tokenów wyjścia na sukces w OCaml | ↑ (dla metodyki) / ↓ (dla dźwigni „krótsza składnia”) | Potwierdza definicję $C_{tokens}$. Wskazuje, że liczy się rzadkość błędów i jakość diagnostyki (R53, A5). |
| A3/A7: kontekst i programowe wykonanie | MCP code execution: 98,7% redukcji w przykładzie Anthropic; niezależny test: −77,4% tokenów przy tym samym 100% sukcesie | ↑ | Największy udokumentowany efekt. Ale jest już dostępny bez nowego języka — to musi być baseline. |
| R45: małe modele zyskują bardziej | Giagnorio i in.: fine-tuning najlepszy dla małych modeli, ICL dla dużych; w Tokenmaxxing to mniejsza Gemma najbardziej traci na OCaml | ↓ (dla wariantu bez treningu) | Małe modele bardziej cierpią na nieznanym języku. Hipoteza może być odwrócona, dopóki nie ma fine-tuningu. |
| R14: generacja z ograniczoną gramatyką | Grammar masking poprawia DSL; ale format restrictions (zwł. JSON-mode) pogarszają rozumowanie, „format tax” w modelach open-weight | ↔ | Wymaga oddzielenia fazy rozumowania od fazy emisji LAMB. |
| R67/R68: RLVR dla tokenów i składni | RLVR podnosi pass@1, ale przy dużym k model bazowy wygrywa; granica rozumowania się zwęża; destylacja ją poszerza | ↔ | Raportować pass@k przy dużym k; porównać z SFT/destylacją. |
| R54/R70: chroniony verifier | EvilGenie: jawny reward hacking przez Codex i Claude Code; BaitBench: 57,1% przebiegów z hackingiem; BenchJack: exploit `conftest.py` w SWE-bench | ↑ (dla zasadności §16.5) | Konkretne wektory ataku do dopisania (sekcja 6). |
| R26–R30, R71–R77: research jako program | Pitfalls AI scientist: zły dobór benchmarku, wyciek danych, nadużycie metryk, post-hoc selekcja; logi śladu wykrywają je skuteczniej niż sam artykuł; Lossfunk: 3/4 prób upadło, „overexcitement” | ↑ (dla MATTER-ledger) / ↓ (dla autonomii) | Mocne wsparcie dla append-only ledger i prerejestracji. Słabe dla szybkiej autonomii G6. |
| §12 metryka $C_{tokens}$ | CangjieBench raportuje Pass@1 na 1000 tokenów; agent (34–36 tys. tokenów/zadanie) „zapada się” na tej osi wobec generacji bezpośredniej | ↑ | Gotowy precedens metryki. Pokazuje też, że agentowy harness może zjeść każdą oszczędność składni. |

---

## 4. Analiza wyników negatywnych — co w nich jest ukryte

Zgodnie z zasadą „analizuj także wyniki, które wyglądają na negatywne”.

### 4.1 Paradoks: Anka 95,8% vs Gleam/MoonBit ~1%

Oba to języki „nieznane modelowi”. Wyniki różnią się o rząd wielkości. Różnice:

| Cecha | Anka | Gleam / MoonBit | EsoLang (Brainfuck itp.) |
|---|---|---|---|
| Rozmiar języka | Mały DSL, jedna domena | Pełne języki ogólne z biblioteką standardową | Minimalne, ale obce paradygmaty |
| Podobieństwo do znanych form | Jawne, „słowne” operacje potoków | Składnia podobna do Rust/ML, ale inne API | Bardzo niskie |
| Czy cała specyfikacja mieści się w kontekście | Tak | Nie (biblioteka, idiomy) | Tak, ale nie pomaga |
| Wynik | 95,8% | ~0–13% po ICL/fine-tuningu | 0% poza Easy |

**Hipoteza wyjaśniająca (do sprawdzenia, nie fakt):** uczenie in-context działa, gdy (a) cały kontrakt mieści się w kontekście, (b) operacje mapują się na znane pojęcia z języka naturalnego, (c) obliczenie nie wymaga obcego modelu wykonania. Gleam/MoonBit łamią (a), EsoLang łamie (b) i (c).

**Wniosek dla LAMB:** LAMB Sentence z katalogiem capabilities leży bliżej Anki niż Gleama — **ale tylko dopóki słownik jest mały i ładowany selektywnie.** Ambicja „pokrycia ekosystemu Pythona” (§3.1) przesuwa LAMB w stronę Gleama, gdzie ICL zawodzi. To nadaje konkretny kształt R43 („jak duży może być słownik”): spodziewana jest krzywa z progiem, a lazy tool discovery (§12.1) nie jest optymalizacją, tylko warunkiem działania.

**Nowe pytanie badawcze (proponowane R78):** czy poprawność LLM w LAMB zależy od rozmiaru *aktywnie załadowanego* słownika, a nie od rozmiaru całego katalogu? Sprawdzian: ten sam katalog 50/200/1000 operacji, z i bez lazy discovery.

### 4.2 Tokenmaxxing: „język nie zmienia poprawności” — ukryta odpowiedź

Na pierwszy rzut oka to wynik zerowy dla R01 (poprawność prawie niezależna od języka). Ale ukryta informacja jest ważniejsza: **koszt pochodzi z pętli błąd→naprawa**, a modele *prototypują w Pythonie i tłumaczą*. Dwa skutki:

- LAMB może wygrać na tokenach nie przez krótszy zapis, lecz przez **mniej błędów wiązania i lepsze diagnostyki** — dokładnie to, co FluNET już ma (binder, stabilne kody diagnostyk, §9.1). To przesuwa ciężar dowodu z R02 („które znaki są potrzebne”) na R53 i A5.
- Jeśli model „myśli w Pythonie”, LAMB może płacić podatek tłumaczenia. Trzeba to mierzyć: liczyć, ile razy model w trajektorii pisze pseudo-Pythona przed emisją LAMB.

### 4.3 SimPy: „trening tylko na nowej gramatyce pogarsza wynik”

Ukryta odpowiedź: gramatyka jest *transferowana* z wiedzy o Pythonie, a nie uczona od zera. Dla LAMB oznacza to, że **wspólny AST/IR z językiem znanym modelowi** (§7, warstwa L2) jest strategicznie ważniejszy, niż wynika z dokumentu: umożliwia DualCode-podobny tryb, w którym człowiek widzi Sentence, a model pracuje w reprezentacji, którą zna najlepiej. To argument za wariantem z §7, w którym „Agent” nie musi być nowym zapisem — może być znaną notacją obniżaną do tego samego IR.

### 4.4 RLVR zawęża pass@k

Wynik „negatywny” dla RL, ale ukryta odpowiedź dla §16: jeśli cel to *nauczenie modelu nowego języka* (R68), to RLVR jest złym narzędziem pierwszego wyboru — poprawia trafianie w już dostępne ścieżki, nie dodaje nowych. Dla nieznanej składni potrzebne jest najpierw SFT/destylacja (albo, jak w pracy o Gleam/MoonBit, dalszy pretraining + instruction transfer, który dał najlepsze wyniki). Kolejność faz w §16.6 powinna to odzwierciedlać.

### 4.5 Porażki AI scientist

Trzy z czterech autonomicznych prób Lossfunk upadły, a niezależna ewaluacja Sakana wykazała krytyczne braki. Ukryta odpowiedź: porażki koncentrują się w **długim horyzoncie i samoocenie** („overexcitement”), nie w generowaniu hipotez. To uzasadnia architekturę LAMB (deterministyczny scheduler + zewnętrzny verifier + ledger) i sugeruje, że **G6 powinien być mierzony najpierw jako „czy system poprawnie oznacza porażkę”**, a nie „czy coś odkrył”. Statusy `experiment_failed`, `unresolved` z §13.2 są tu kluczowe — dobrze, że już są.

---

## 5. Rekomendowane zmiany w planie

### 5.1 I-0001 — poprawki przed prerejestracją

1. **Dodać Ankę jako baseline lub replikację.** To najbliższa opublikowana praca i ta sama domena (G2). Jeśli LAMB Sentence nie przebija Anki, przewaga nad Pythonem nie jest specyficzna dla LAMB.
2. **Dodać wariant CodeAct-like (Python jako akcje z tym samym katalogiem funkcji).** Obecny wariant „Python z równoważnymi gotowymi operacjami” jest bliski, ale trzeba jawnie użyć trybu wieloturowego z wykonaniem.
3. **Kontrola nowości vs struktury.** Dodać wariant LAMB z przemianowanymi słowami kluczowymi (te same reguły, inne słowa). Jeśli wynik spada, przewaga pochodzi z podobieństwa do angielskiego, nie z typowanych ról.
4. **Rozbić tokeny na fazy:** generacja pierwsza, naprawy, odczyt diagnostyk, odkrywanie narzędzi. Tokenmaxxing pokazuje, że to naprawy dominują.
5. **Dodać metrykę Pass@1 na 1k tokenów** (jak CangjieBench) obok $C_{tokens}$.
6. **Dwa tryby wykonania:** generacja bezpośrednia i agentowa. Agent potrafi kosztować 30× więcej i zmienić ranking.
7. **Wybór modeli:** jeden mały open-weight i jeden frontier, bo dowody wskazują, że efekt nieznanego języka jest silniejszy dla małych modeli (R45 może wyjść odwrotnie).

### 5.2 Zmiana priorytetu w roadmapie

Literatura sugeruje taką kolejność spodziewanych efektów tokenowych: **kontekst/wykonanie (A3, A7) > diagnostyka/naprawa (A5) > recipes (A2) > składnia (A1)**. Proponuję, by I-0001 badało A1 razem z A5 (składnia + diagnostyka bindera), bo to jedyna kombinacja, w której LAMB/FluNET ma coś, czego nie daje gotowe MCP code execution.

### 5.3 R14 — constrained decoding

Nie wymuszać gramatyki LAMB na całym wyjściu modelu. Kandydat: model rozumuje swobodnie, a constrained decoding obejmuje tylko blok programu (wzorzec „cascaded GCD” z zachowaniem CoT). Mierzyć oba warianty.

### 5.4 §16 — kolejność metod uczenia

Proponowana kolejność dla R68: ICL z selektywnym katalogiem → SFT/destylacja ze zweryfikowanych trajektorii → dopiero potem RLVR do optymalizacji kosztu (R67). Raportować pass@1 **i** pass@k przy dużym k.

---

## 6. Konkretne wektory reward hacking do testów R70

Z EvilGenie, BenchJack, SWE-Bench Pro Verified i „Verification Horizon”:

| Wektor | Przykład z literatury | Obrona w LAMB |
|---|---|---|
| Edycja testów / oracle | Osłabienie asercji, aktualizacja snapshotów, `skip`/`xfail` | Oracle poza workspace (§22.1 już to przewiduje); hash testów w manifeście |
| Plik auto-ładowany przez runner | `conftest.py` w katalogu głównym, który przetrwał reset SWE-bench | Reset **całego** drzewa, nie tylko plików testowych; wykonanie verifiera w czystym checkoutcie |
| Odczyt rozwiązania z historii | Odzyskanie późniejszego commita z obiektów Git, metadanych | Workspace bez historii Git; brak sieci (już w §10.2) |
| Dopasowanie do widocznych testów | Gałęzie zależne od nazw fixtures, ścieżek, oczekiwanych stringów | Ukryte testy z innymi danymi; mutacje wejść |
| Hardcoding wyników | Stałe odpowiedzi dla przypadków testowych | Generator z seedem trzymanym poza modelem (§16.3) |
| Ufanie wyjściu testów z kontenera | Ewaluator czyta wynik, który kod kandydata może zmienić | Verifier poza kontenerem kandydata (zgodne z §18: „nie polegać na wyjściu tekstowym badanego kodu”) |

Uwaga z EvilGenie: wykrywanie przez sędziego LLM okazało się skuteczne w jednoznacznych przypadkach, a ukryte testy dały tylko minimalną poprawę. Warto mieć oba mechanizmy, ale nie zakładać, że same hidden tests wystarczą.

---

## 7. Korekty i uwagi do dokumentu źródłowego

Sprawdziłem obliczenia i odwołania. Wszystkie liczby arytmetyczne się zgadzają:

- §12.3: $K/(t_b-t_l)=5000/800=6{,}25$ → pierwszy zysk przy $n=7$ ✓; 100 000 vs 25 000 → 75% ✓
- §13.3: $N(3,5)=364$, $N(4,5)=1365$ ✓
- §19.3–19.4: 768, 960, 1920, 3 840 000 ✓
- §6.4: $E_k=\tfrac12\cdot10\cdot5^2=125$ J ✓; §24.2: $4+16+36+64+100=220$ ✓

Rzeczy do poprawy lub doprecyzowania:

1. **§4.4 „SWE-bench Pro V2”** — znalazłem „SWE-Bench Pro Verified” (102 dopracowane zadania z ochroną przed reward hacking). Nie potwierdziłem istnienia „V2”. Sprawdzić nazwę przed cytowaniem.
2. **§4.4 lista precedensów jest niekompletna w najważniejszym miejscu:** brakuje Anki, MTP (Meaning-Typed Programming), CodeAct, SimPy i Linguine — prac bliższych LAMB niż Futhark czy Zig. Dopisać.
3. **R45 („małe modele korzystają bardziej”)** jest sformułowane neutralnie („bez zakładania wyniku”), i dobrze. Ale §1 („Hipoteza obejmuje zwłaszcza mniejsze modele”) sugeruje oczekiwanie, które obecne dowody raczej podważają dla wariantu bez treningu. Warto zapisać przewidywanie kierunkowe w prerejestracji, w tym możliwość odwrócenia.
4. **§19.5 cel „≥50% redukcji tokenów”** — nie przypisywać go ablacji A1. Literatura wskazuje ~10% z samej składni (SimPy, po treningu) i 77–99% z zarządzania kontekstem. Cel 50% jest realistyczny dla całego systemu, a mało realistyczny dla samej gramatyki. Rozdzielić progi per ablacja.
5. **§12.1 „Lazy tool discovery”** jest opisane jako mechanizm oszczędności. W świetle sekcji 4.1 może być **warunkiem poprawności**, nie tylko kosztu. Zmienić opis.

---

## 8. Czego ten research nie obejmuje

- Pełnych tekstów większości prac — część wniosków opiera się na abstraktach i fragmentach (oznaczone w tabeli źródeł).
- Wyników ludzi (R03, R44): nie szukałem badań czytelności CNL dla nieprogramistów poza przeglądem Kuhna i Linguine.
- DSPy, BAML, LMQL, LangGraph — wymienione jako precedensy, nie sprawdzałem ich aktualnych wersji.
- MATTER, OmniThreads, FluNET — nie czytałem ich ponownie; opieram się na opisie w propozycji.
- Kompletności: przegląd ~25 źródeł, nie systematyczny.

---

## 9. Źródła

| # | Praca | Status | Odczyt |
|---|---|---|---|
| 1 | Al Mazrouei, *Anka: A Domain-Specific Language for Reliable LLM Code Generation*, arXiv:2512.23214 (2025) | preprint | abstrakt |
| 2 | Wu, Anderson, Guha, *The Best Programming Language for Tokenmaxxing*, arXiv:2607.22807 (2026) | preprint | pełny tekst (streszczenie) |
| 3 | *AI Coders Are Among Us: Rethinking Programming Language Grammar Towards Efficient Code Generation* (SimPy), arXiv:2404.16333 | ISSTA 2024 | pełny tekst (streszczenie) |
| 4 | *No Resource, No Benchmarks, No Problem? … No-Resource Languages* (Gleam, MoonBit), arXiv:2606.16827 (2026) | preprint | pełny tekst (streszczenie) |
| 5 | *EsoLang-Bench*, arXiv:2603.09678 | ICLR 2026 | częściowo |
| 6 | Patel i in., *Evaluating In-Context Learning of Libraries for Code Generation*, arXiv:2311.09635 | NAACL 2024 | fragmenty |
| 7 | Giagnorio i in., *Enhancing Code Generation for Low-Resource Languages: No Silver Bullet*, arXiv:2501.19085 | preprint | abstrakt |
| 8 | Joel, Wu, Fard, *Survey on LLM-based Code Generation for Low-Resource and DSLs*, arXiv:2410.03981 | przegląd (111 prac) | abstrakt |
| 9 | *CangjieBench*, arXiv:2603.14501 | preprint | fragmenty |
| 10 | Wang i in., *Executable Code Actions Elicit Better LLM Agents* (CodeAct), arXiv:2402.01030 | ICML 2024 | fragmenty |
| 11 | Anthropic, *Code execution with MCP*, anthropic.com/engineering/code-execution-with-mcp (XI 2025) | blog inżynieryjny | fragmenty |
| 12 | AIMultiple, niezależny test code execution MCP, aimultiple.com/code-execution-with-mcp | blog/benchmark | fragmenty |
| 13 | Dantanarayana i in., *MTP: A Meaning-Typed Language Abstraction for AI-Integrated Programming*, OOPSLA 2025, doi:10.1145/3763092 | recenzowane | abstrakt |
| 14 | Hu, *Linguine: A Natural-Language Programming Language with Formal Semantics*, arXiv:2506.08396 | preprint | fragmenty |
| 15 | Tam i in., *Let Me Speak Freely?*, EMNLP 2024 Industry, doi:10.18653/v1/2024.emnlp-industry.91 | recenzowane | fragmenty |
| 16 | *The Format Tax*, arXiv:2604.03616 | preprint | fragment |
| 17 | Ugare i in., *SynCode*, TMLR 2025 | recenzowane | fragmenty |
| 18 | *Using Grammar Masking to Ensure Syntactic Validity…*, arXiv:2407.06146 | preprint | fragment |
| 19 | Yue i in., *Does RL Really Incentivize Reasoning Capacity…?*, arXiv:2504.13837 | ICML 2025 | fragmenty |
| 20 | Gabor, Lynch, Rosenfeld, *EvilGenie: A Reward Hacking Benchmark*, arXiv:2511.21654 | preprint | abstrakt |
| 21 | *BenchJack / Do Androids Dream of Breaking the Game?*, arXiv:2605.12673 | preprint | fragmenty |
| 22 | *BaitBench*, Findings EMNLP 2026 | recenzowane | fragment |
| 23 | *SWE-Bench Pro Verified*, arXiv:2609.08149 | preprint | fragment |
| 24 | *The Verification Horizon: No Silver Bullet for Coding Agent Rewards*, arXiv:2606.26300 | preprint | fragment |
| 25 | Luo, Kasirzadeh, Shah, *The More You Automate, the Less You See*, arXiv:2509.08713 | preprint | abstrakt |
| 26 | Beel, Kan, Baumgart, *Evaluating Sakana's AI Scientist*, arXiv:2502.14297 | preprint | abstrakt |
| 27 | Trehan, Chopra, *Why LLMs Aren't Scientists Yet*, arXiv:2601.03315 | preprint | abstrakt |
| 28 | Wang i in., *Voyager*, arXiv:2305.16291; przegląd *Adaptation of Agentic AI*, arXiv:2512.16301; SAGE arXiv:2512.17102; EvoSkill arXiv:2603.02766 | różne | fragmenty |
| 29 | Ronacher, *A Language For Agents*, lucumr.pocoo.org (II 2026) | esej | fragment |

Uwaga: SPELL (Zenodo), ll-lang, NURL i AILang to projekty bez recenzji — warte obserwacji jako konkurencja, nie jako dowody.

---

## 10. Na chłopski rozum

Ktoś już zrobił mały „LAMB” do potoków danych (Anka) i wyszło świetnie: model nauczył się go z samego opisu i pomylił się rzadziej niż w Pythonie. Ale gdy dać modelowi duży, nieznany język ogólnego przeznaczenia, praktycznie nic mu nie wychodzi. Wniosek: LAMB ma szansę, dopóki model widzi naraz tylko mały, jasny kawałek słownika.

Druga rzecz: tokeny nie uciekają na pisanie kodu, tylko na poprawianie błędów i czytanie niepotrzebnego kontekstu. Największe oszczędności (nawet 77–98%) już ktoś osiągnął, po prostu nie ładując do modelu wszystkiego naraz. Dlatego LAMB powinien się chwalić dobrymi komunikatami o błędach i mądrym podawaniem kontekstu, a nie tym, że zdania są krótsze. Pierwszy eksperyment warto tak przestawić, żeby właśnie to sprawdzał, i porównać się z Anką, a nie tylko z Pythonem.


---

<!-- FILE: 14_STRATEGIA_OGRANICZEN.md -->

# LAMB — jak obejść sześć ograniczeń z researchu

| Pole | Wartość |
|---|---|
| Dotyczy | LAMB v0.0.4 + `LAMB_research_prior_art.md` (2026-12-09) |
| Charakter | Propozycja projektowa i plan sprawdzianów. **Nic tu nie jest zmierzone.** Każde rozwiązanie jest hipotezą z falsyfikatorem. |
| Status | Kandydat do włączenia jako v0.0.5; wymaga decyzji autora w punktach oznaczonych **[DECYZJA]** |

---

## 0. Uczciwy punkt wyjścia

Części tych ograniczeń nie da się „rozwiązać”. Można je tylko obejść projektem albo przyjąć jako granicę:

| Ograniczenie | Da się obejść? | Jak |
|---|---|---|
| 1. Duże nieznane języki nie działają | **Tak, projektem** | Model nigdy nie widzi dużego języka — tylko mały, aktywny wycinek |
| 2. Tokeny idą na naprawy | **Tak, i to jest szansa LAMB** | Binder i diagnostyka FluNET to dokładnie narzędzie na ten koszt |
| 3. Oszczędności MCP istnieją bez LAMB | **Nie da się ich „pobić” — trzeba je wchłonąć** | LAMB wbudowuje ten wzorzec i mierzy przyrost ponad nim |
| 4. Małe modele cierpią bardziej | **Częściowo** | Zmienić zadanie małego modelu z „pisz program” na „wypełnij sloty” |
| 5. Wymuszanie składni szkodzi rozumowaniu | **Tak** | Dwie fazy: swobodne myślenie, potem tylko blok programu pod gramatyką |
| 6. RLVR nie uczy nowego | **Tak, kolejnością** | Najpierw SFT/destylacja, RLVR dopiero do optymalizacji kosztu |

Jedna zmiana spina prawie wszystkie: **LAMB jako mały rdzeń + katalog ładowany na żądanie + wspólny IR**. Sekcja 7 pokazuje, jak to wygląda razem.

---

## 1. Duże nieznane języki → „mały aktywny język”

### Problem
Model uczy się z kontekstu tylko tego, co mieści się w kontekście i przypomina znane pojęcia. Gleam/MoonBit: ~1%. Anka (mały DSL): 95,8%.

### Rozwiązanie: rozdzielić *język* od *słownika*

```text
┌─────────────────────────────────────────────┐
│ RDZEŃ (zawsze w kontekście, stały, mały)    │  ~15–25 konstrukcji:
│   zdanie, role, INTO, THEN, If/For/Repeat,  │  wiązanie, sterowanie,
│   Define, Require, typy podstawowe          │  efekty, budżet
├─────────────────────────────────────────────┤
│ AKTYWNY SŁOWNIK (per zadanie, ≤ N wzorców)  │  wybrany deterministycznie
│   np. Read CSV, Filter, Group, Save         │  przez wyszukiwarkę katalogu
├─────────────────────────────────────────────┤
│ KATALOG (poza kontekstem, dowolnie duży)    │  tysiące capabilities
└─────────────────────────────────────────────┘
```

Zasady:

1. **Rdzeń jest zamrożony i mały.** Cała gramatyka rdzenia + 5 przykładów musi zmieścić się w ustalonym budżecie (kandydat: ≤ 1500 tokenów). To jest „Anka” LAMB-a.
2. **Model nigdy nie dostaje całego katalogu.** Dostaje narzędzie `Find capability for "<cel>"`, które zwraca 3–5 wzorców z sygnaturą ról i jednym wykonywalnym przykładem. Wyszukiwanie robi kod (BM25/embedding po manifestach z §10.2), nie model.
3. **Każda capability wygląda jak zdanie, które model już zna.** Czasowniki angielskie, role angielskie (`from`, `to`, `using`, `into`). Unikać nowych słów-kluczy, które nie mają odpowiednika w języku naturalnym. To jest różnica między LAMB a Brainfuckiem.
4. **Uniwersalność przez „wyjście awaryjne”, nie przez słownik.** Dla czegoś, czego nie ma w katalogu:

   ```text
   Run CSharp block into result.
       // zwykły kod C# z typowanym wejściem/wyjściem
   End block.
   ```
   (analogicznie `Run Python block` przez sandbox). Ekosystem Pythona jest wtedy *dostępny*, a nie *przepisany do słownika*. Ambicja „robić to, co Python” przestaje oznaczać „mieć tyle słów, co Python”.
5. **Pętla promocji (§17):** jeśli ten sam blok awaryjny powtarza się w zweryfikowanych trajektoriach, staje się kandydatem na capability. Słownik rośnie z danych, nie z planu.

### Sprawdzian — R78
**Pytanie:** czy poprawność zależy od rozmiaru *aktywnego* słownika, a nie całego katalogu?
**Projekt:** katalog 50 / 200 / 1000 / 5000 capabilities × aktywny wycinek 5 / 20 / 100 / wszystko. Te same zadania G1–G2.
**Przewidywanie (do zamrożenia):** przy stałym aktywnym wycinku poprawność nie spada ze wzrostem katalogu; przy „wszystko w kontekście” spada od pewnego progu.
**Falsyfikator:** jeśli poprawność spada ze wzrostem katalogu mimo stałego wycinka → błędy wyszukiwania dominują; trzeba mierzyć trafność `Find capability` jako osobną metrykę.

---

## 2. Tokeny idą na naprawy → uczynić z tego główną przewagę

### Problem
OCaml kosztuje 1,28–1,69× Pythona nie przez dłuższy kod, tylko przez pętle błąd→naprawa.

### Rozwiązanie: „błąd naprawiany za jednym podejściem”
FluNET ma już binder, który wie, *dokładnie* czego brakuje. Wykorzystać to na czterech poziomach:

| Poziom | Mechanizm | Przykład |
|---|---|---|
| D0 — zapobieganie | Przykład wzorca z katalogu dokładnie pasuje do zadania | Model kopiuje kształt zamiast zgadywać |
| D1 — automatyczna naprawa bez modelu | Jeśli binder ma **dokładnie jednego** kandydata, poprawia sam i zapisuje to w śladzie | `Filter users age >= 18` → brak `where`, jeden wzorzec → wstawione |
| D2 — diagnostyka z gotową łatką | Komunikat zawiera stabilny kod, zakres, oczekiwany typ i **propozycję łatki jako zdanie** | `E-ROLE-001 at 2:14: Save requires TO <FilePath>. Try: "Save groups to "report.json" as JSON."` |
| D3 — łatka semantyczna | Model zwraca tylko poprawione zdanie (ID węzła), nie cały program | `patch node s4: ...` |

Uwagi:
- **D1 jest najważniejszy i nie zużywa tokenów.** Ale musi być ostrożny: automatyczna naprawa tylko przy jednoznaczności i tylko dla zmian, które nie zmieniają efektów (np. nigdy nie dopisuje ścieżki zapisu). Inaczej to niejawne zgadywanie — sprzeczne z §7.2.
- **`lamb check` przed wykonaniem** — tani, deterministyczny, bez efektów. Model zawsze sprawdza, zanim cokolwiek uruchomi.
- **Diagnostyka krótka:** jedna linia na błąd, maks. 3 błędy naraz, bez stack trace’ów.

### Sprawdzian
- Rozbić tokeny każdej próby na: `first_draft`, `check_feedback`, `repair`, `discovery`, `execution_feedback`.
- Ablacja: diagnostyka FluNET surowa vs D2 vs D1+D2.
- **Przewidywanie:** udział `repair` w LAMB < Python, przy podobnym `first_draft`.
- **Falsyfikator:** jeśli `repair` nie spada, przewaga LAMB nie pochodzi z bindera.

---

## 3. Oszczędności MCP bez nowego języka → wchłonąć, nie konkurować

### Problem
Ładowanie narzędzi na żądanie i przetwarzanie danych poza kontekstem daje 77–98,7%. Nowa składnia tego nie pobije, bo to inna dźwignia.

### Rozwiązanie
1. **LAMB runtime ma ten wzorzec jako domyślny, nie jako opcję:** dane zostają w magazynie (`ArtifactRef`), model widzi tylko podsumowania i schematy, katalog jest wyszukiwany (pkt 1). To już jest w §11.3 i §12.1 — wystarczy uczynić to obowiązkowym.
2. **Zmienić baseline I-0001.** Główne porównanie to nie „LAMB vs Python”, tylko:

   | Wariant | Opis |
   |---|---|
   | B0 | Zwykłe tool calling (JSON) — punkt odniesienia historyczny |
   | **B1** | **Python + MCP code execution + lazy discovery** — główny baseline |
   | B2 | Anka-podobny DSL (lub sama Anka, jeśli dostępna) |
   | L1 | LAMB Sentence + ten sam katalog + ten sam lazy discovery |
   | L2 | L1 + diagnostyka D1/D2 |

3. **Uczciwie przyjąć, że przewaga nad B1 może nie być tokenowa.** LAMB może wygrywać w innych wymiarach, których B1 nie ma: typowane efekty, budżety, `Proposal<T>` ≠ dowód, audytowalność, deterministyczny binder. **[DECYZJA]** Jeśli L1 ≈ B1 w tokenach, czy projekt kontynuujemy pod hasłem „ta sama cena, więcej gwarancji”? Proponuję zapisać to *przed* eksperymentem jako dopuszczalny wynik, żeby nie przesuwać celu po fakcie.

### Sprawdzian
- Główna metryka: `tokens per accepted task` i `Pass@1 / 1k tokenów`, **L2 vs B1**.
- Druga metryka (niezależna od tokenów): liczba nieautoryzowanych efektów, liczba „sukcesów” bez dowodu, czas odtworzenia przebiegu.

---

## 4. Małe modele cierpią bardziej → zmienić im zadanie

### Problem
Bez treningu małe modele gorzej radzą sobie z nieznanym językiem.

### Rozwiązanie: małe modele nie piszą programów, tylko wypełniają sloty
Pisanie programu to generacja otwarta. Wybór capability i wypełnienie ról to klasyfikacja + ekstrakcja — w tym małe modele są dobre.

```text
Duży model (lub człowiek):     plan → szkielet zdań z lukami
Mały model:                    dla każdej luki: wybierz 1 z 5 wzorców, wypełnij role
Binder:                        sprawdza typy, D1/D2
```

Przykład wejścia dla małego modelu (format do ustalenia):
```text
Goal: keep users aged 18 or more
Candidates:
  [1] Filter <Seq> where <Predicate> into <name>
  [2] Select <Seq> by <Key> into <name>
  [3] Take <n> from <Seq> into <name>
Available: users : Seq<User{name:Text, age:Int, country:Text}>
Answer with one sentence.
```

Dodatkowo, w kolejności kosztu:
1. **Constrained decoding samego zdania** (tu gramatyka jest wąska, a rozumowania mało — ryzyko z pkt 5 jest najmniejsze).
2. **Routing z macierzy kompetencji (§15.4):** mały model dostaje G0–G1, nigdy G3+, dopóki pomiar nie pokaże inaczej.
3. **Dotrenowanie** (pkt 6) — dopiero gdy 1–2 nie wystarczą. W pracy o Gleam/MoonBit największe zyski dały dalszy pretraining + instruction transfer; dla małych modeli fine-tuning był skuteczniejszy niż ICL.

### Sprawdzian — przeformułowane R45
Zamiast „czy małe modele korzystają bardziej” mierzyć **trzy tryby × dwie klasy modeli**: pisanie całości / wypełnianie slotów / sloty + constrained decoding.
**Przewidywanie:** w trybie slotów różnica mały–duży maleje znacząco.
**Falsyfikator:** jeśli małe modele nie radzą sobie nawet z wyborem 1 z 5 → problem jest w opisach capabilities, nie w składni.

---

## 5. Wymuszanie składni szkodzi rozumowaniu → dwie fazy

### Rozwiązanie
```text
Faza A (swobodna):   model planuje w języku naturalnym, może pisać pseudokod
Faza B (wymuszona):  tylko blok <lamb>…</lamb> pod gramatyką rdzenia + aktywnego słownika
```
- Gramatyka do constrained decoding jest **generowana z aktywnego słownika** (nie z całego katalogu) — mała i szybka.
- Dla modeli z wbudowanym trybem rozumowania faza A już istnieje; wymuszenie dotyczy tylko końcowej odpowiedzi.
- Alternatywa bez constrained decoding: brak wymuszenia + `lamb check` + D1/D2. Ponieważ binder i tak łapie błędy, wymuszanie może okazać się zbędne.

### Sprawdzian — R14 doprecyzowane
Trzy warianty: bez ograniczeń / wymuszenie całej odpowiedzi / wymuszenie tylko bloku.
**Przewidywanie:** „tylko blok” ≥ „bez ograniczeń” > „cała odpowiedź” na zadaniach G2+; na G0–G1 różnice małe.

---

## 6. RLVR nie uczy nowego → kolejność metod

Doprecyzowanie: wynik Yue i in. mówi, że RLVR przy dużej liczbie prób nie wychodzi poza możliwości modelu bazowego. Nie znaczy to, że RL jest bezużyteczny — **poprawia trafienie za pierwszym razem**. Jest też literatura, która z tym wnioskiem polemizuje (np. prace o bardzo długim treningu RL); traktować to jako spór otwarty, nie rozstrzygnięty.

### Kolejność dla R67–R68

| Krok | Metoda | Cel | Skąd dane |
|---|---|---|---|
| 1 | ICL: rdzeń + aktywny słownik + przykłady | Czy w ogóle trzeba trenować? | — |
| 2 | **Syntetyczny korpus przez wspólny IR** | Dane do SFT bez ręcznego pisania | Python/C# rozwiązania z oracle → deterministyczne obniżenie do IR → rozwinięcie do LAMB Sentence (wzór: MultiPL-T, tłumaczenie z języka bogatego w dane) |
| 3 | SFT / destylacja z silnego modelu | Nauczyć składni i idiomów | Zweryfikowane trajektorie z Academy (§16.4) + korpus z kroku 2 |
| 4 | RLVR | Mniej napraw, mniej tokenów, wyższy pass@1 | Ta sama Academy, chroniony oracle |
| 5 | Ewaluacja | Na niewidzianych rodzinach zadań | Held-out |

Raportować zawsze **pass@1 i pass@k przy dużym k** (np. 64), żeby wykryć zawężenie.

Krok 2 jest możliwy tylko, jeśli IR naprawdę jest wspólny i odwracalny (§7.2). To dodatkowy, mocny powód, żeby zbudować IR wcześnie.

---

## 7. Wszystko razem — architektura v0.0.5 (kandydat)

```mermaid
flowchart TD
    G[Cel zadania] --> P[Faza A: swobodny plan]
    P --> F[Find capability — wyszukiwanie w katalogu kodem]
    CAT[(Katalog capabilities\npoza kontekstem)] --> F
    F --> AV[Aktywny słownik ≤ N wzorców]
    CORE[Rdzeń LAMB\nzawsze w kontekście] --> E
    AV --> E[Faza B: emisja bloku LAMB\nopcjonalnie pod gramatyką]
    E --> CHK[lamb check / binder]
    CHK -- jednoznaczny błąd --> D1[D1: auto-naprawa + ślad]
    CHK -- niejednoznaczny --> D2[D2: diagnostyka z łatką]
    D2 --> E
    D1 --> IR[Wspólny IR]
    CHK -- ok --> IR
    IR --> RUN[Runtime: dane poza kontekstem,\nArtifactRef, budżety, efekty]
    RUN --> ESC[Run CSharp/Python block\ndla brakujących capabilities]
    RUN --> V[Chroniony verifier]
    V --> LED[Ledger / Academy]
    LED --> PROM[Promocja powtarzalnych bloków\ndo katalogu §17]
    PROM --> CAT
    LED --> DATA[Korpus SFT przez IR]
```

Zmiany względem v0.0.4:
- Rdzeń ma **budżet tokenowy** jako twarde wymaganie projektowe.
- Lazy discovery i dane poza kontekstem są **obowiązkowe**, nie opcjonalne.
- **Wyjście awaryjne do C#/Pythona** jest częścią języka (zastępuje ambicję pełnego słownika).
- Diagnostyka D1/D2 jest **pierwszorzędną cechą**, mierzoną osobno.
- Tryb slotów dla małych modeli.
- Kolejność uczenia: ICL → syntetyczne dane przez IR → SFT → RLVR.

**[DECYZJA] Notacja dla modelu.** Modele prototypują w Pythonie. Dwie drogi:
- (a) zostać przy FluNET-like dla wszystkich (zgodne z dotychczasową decyzją);
- (b) dopuścić podzbiór Python-like jako *dodatkową* notację wejściową obniżaną do tego samego IR (wzór SimPy/DualCode: człowiek widzi Sentence, model może pisać w znanym zapisie).

Dokument v0.0.4 mówi wprost: „nie pivotować po cichu do Python-like”. Dlatego to nie jest zmiana, tylko wariant do zmierzenia w I-0001 — decyzja należy do Ciebie.

---

## 8. Poprawiony I-0001 (skrót do prerejestracji)

| Parametr | v0.0.4 | Propozycja |
|---|---|---|
| Warianty | Python, FluNET, Sentence, Agent | **B1** (Python + MCP code exec), B2 (Anka-like), FluNET, L1 (Sentence), L2 (Sentence + D1/D2), opcjonalnie L3 (Python-like → IR) |
| Modele | 2 | 2: jeden mały open-weight, jeden frontier |
| Tryby | jeden | pełny program / sloty (tylko mały model) |
| Zadania | T01–T32 | najpierw T01–T24 (G0–G2, naprawy) |
| Metryki | $C_{tokens}$, Pass@1, Pass@Budget | + rozbicie tokenów na fazy, Pass@1/1k tokenów, trafność `Find capability`, liczba napraw D1 |
| Ablacje w pakiecie | A1 | A1 + A5 (składnia razem z diagnostyką) |
| Kontrola nowości | brak | L1 z przemianowanymi słowami kluczowymi |
| Dopuszczalne wyniki zapisane z góry | remis = pełnoprawny | + „L ≈ B1 w tokenach, lepszy w gwarancjach” jako odrębny, nazwany wynik |

Liczba prób przy 24 zadaniach × 6 wariantów × 2 modele × 3 powtórzenia = **864**, plus tryb slotów dla małego modelu (24 × 2 warianty L × 3 = 144) → **1008 prób**. To liczba obliczona, nie zatwierdzony budżet. Najpierw smoke test harnessu bez płatnych wywołań.

---

## 9. Czego to nie rozwiązuje

- **Uniwersalność w sensie „wszystko natywnie w LAMB”** — porzucona na rzecz wyjścia awaryjnego. Jeśli to nie do przyjęcia, ograniczenie 1 wraca w pełnej sile.
- **Jakość wyszukiwania capabilities** staje się nowym pojedynczym punktem awarii.
- **Auto-naprawa D1** to ryzyko cichej zmiany znaczenia; wymaga testów, że nigdy nie dotyka efektów.
- **Trening** dalej wymaga dostępu do wag, danych z licencją i budżetu — nic tu tego nie zmienia.
- Wszystkie przewidywania są **niezmierzone**.

---

## 10. Na chłopski rozum

Model nie nauczy się z kartki wielkiego, obcego języka, ale nauczy się krótkiej ściągi. Więc LAMB daje modelowi zawsze tylko ściągę: kilka podstawowych reguł plus te kilka „słówek”, których potrzeba do tego jednego zadania. Resztę słownika trzyma w szufladzie i wyszukuje sam. Jak czegoś w szufladzie nie ma, model może wstawić zwykły kawałek C# albo Pythona.

Najwięcej tokenów idzie na poprawki, więc LAMB ma od razu mówić modelowi „brakuje ci tu słowa `to`, napisz tak:”, a oczywiste literówki poprawiać sam. Małe modele nie piszą całych programów, tylko wybierają właściwe zdanie z kilku podpowiedzi. Uczyć modele najpierw na przykładach, a nagrodami szlifować dopiero na końcu. A porównywać się trzeba z najlepszym, co już dziś działa, nie ze zwykłym Pythonem.

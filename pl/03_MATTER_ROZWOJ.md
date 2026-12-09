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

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

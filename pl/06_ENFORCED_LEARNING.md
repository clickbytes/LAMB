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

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

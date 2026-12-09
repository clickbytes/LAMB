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

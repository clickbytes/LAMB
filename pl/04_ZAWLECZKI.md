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

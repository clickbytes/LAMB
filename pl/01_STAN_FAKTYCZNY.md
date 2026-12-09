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

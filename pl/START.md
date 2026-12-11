# Jak pracować nad LAMB

Zacznij od [briefu badawczego](../build/BRIEF.md). Pokazuje aktualne twierdzenia, otwarte pytania i decyzje. [Plan po polsku](README.md) opisuje zakres proponowanych badań. [English guide](../en/START.md).

## Skąd pochodzi projekt

Punktem wyjścia był MATTER 0.33.0 na rdzeniu NOVA oraz propozycja języka LAMB v0.0.4. Wersja `plan-0.1` obejmuje też przyszłe integracje z OmniThreads i Academy. Dwie edycje planu pochodzą z [commitu 96d87a8](https://github.com/clickbytes/LAMB/commit/96d87a8). [Commit 1c05b59](https://github.com/clickbytes/LAMB/commit/1c05b59) dodał rejestr oparty na `research-boilerplate`, walidator, testy i graf pierwszego tygodnia. Numer 0.1.0 odnosi się do roboczej wersji kompendium. Historię wydań zawiera [indeks wersji](../VERSIONS.md).

## Pierwszy eksperyment

1. **Odtwórz punkt wyjścia.** W osobnej kopii MATTER odszukaj iterację I-0033 w rewizji `085534e`. Zapisz polecenie, wersje wejść, wynik oczekiwany i faktyczny. Jeśli odtworzenie się zatrzyma, zapisz pierwszy błąd oraz warunki jego wystąpienia. [Zadanie LAMB T-0002](../tasks/T-0002.md)
2. **Uzgodnij ocenę.** Przy dwóch poprawnych odpowiedziach wynik może zależeć od tego, czy dodatkowa konwencja zapisu ma koszt. Autor ustala regułę oraz przykład policzalnej konwencji dla każdej reprezentacji przed oceną danych. [Decyzja do podjęcia](../tasks/T-0001.md)
3. **Przygotuj trzy rekordy pomiaru 21 °C.** W pierwszym źródło wskazuje powietrze, w drugim obudowę czujnika, w trzecim pozostawia obiekt nieokreślony. Zapisz przewidywanie, metodę, odpowiedzi referencyjne i regułę w rekordzie iteracji. Porównaj MATTER i SQLite na tych samych wejściach. Druga osoba odtwarza tabelę odpowiedzi i liczby użytych konwencji. [Pytanie LAMB Q-0001](../questions/Q-0001.md)
4. **Zapisz wynik i jego granice.** Remis, przewaga jednej metody i błąd wykonania prowadzą do różnych dalszych kroków. Wybierz scenariusz w [grafie pierwszego tygodnia](../output/matter-pierwszy-tydzien.html), otwierając lokalny plik w przeglądarce. Wybór w grafie zmienia podgląd planu. Oficjalny wynik trafia do rejestru.

Pilotaż bada przedmiot pomiaru. Sprawdzenie [hipotezy o koszcie języka LAMB](../HYPOTHESIS.md) wymaga osobnego porównania LAMB i Pythona z MCP. Liczby prób i tokenów w planie są szacunkami budżetu.

## Codzienna praca

Z katalogu głównego uruchom polecenia w Pythonie 3.10 lub nowszym. Rejestr korzysta z biblioteki standardowej.

```sh
python research.py work
python research.py context T-0002
python research.py context Q-0001
```

Nowy wpis utwórz przez `python research.py new KIND "TITLE"`. Dostępne rodzaje to `claim`, `question`, `decision`, `source`, `task` i `iteration`. Identyfikatory są trwałe. Dowody dopisuj do rekordu, podając pochodzenie. Przy odwołaniu do zewnętrznego rekordu dodaj nazwę projektu, np. `MATTER/Q-0030`. [Zasady pracy](../AGENTS.md)

| Chcesz zmienić | Edytuj |
|---|---|
| Pytanie, zadanie, dowód lub decyzję | Właściwy rekord w katalogu danego rodzaju |
| Treść artykułu | Rozdziały w [manuscript](../manuscript/) |
| Stałą część głównego README | [Szablon README](../tools/readme-template.md) |
| Plan proponowanych badań | Odpowiadające sobie rozdziały w [pl](./) i [en](../en/) oraz obie kopie zbiorcze `ALL_IN_ONE.md` |

Po zmianach uruchom kolejno:

```sh
python build.py
python build.py --check
python build.py --test
```

Pierwsze polecenie odtwarza widoki rejestru, m.in. [artykuł](../build/paper.md), [pytania](../OPEN_QUESTIONS.md) i [zadania](../TODO.md). Drugie sprawdza ich zgodność z rekordami, trzecie uruchamia testy narzędzi. CI działa dla pull requestów i pushów na gałęzie `research/**` oraz `version/**`. Przy bezpośrednim pushu na `main` kontrole wykonuje się lokalnie. Pochodzenie narzędzi i warunki ich wykorzystania podano w [CREDITS](../CREDITS.md).

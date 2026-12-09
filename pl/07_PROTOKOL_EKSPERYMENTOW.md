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

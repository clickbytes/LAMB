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

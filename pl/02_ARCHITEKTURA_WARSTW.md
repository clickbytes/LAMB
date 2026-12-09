# 02. Architektura warstw

## 1. Mapa

```mermaid
flowchart TB
    subgraph L5[Warstwa 5: Użytkownik i agenci]
        H[Człowiek / autor] 
        AG[Agenci LLM]
    end
    subgraph L4[Warstwa 4: Język i orkiestracja]
        LAMB[LAMB Sentence / IR / runtime]
        AC[LAMB Academy: generator, harness, curriculum]
    end
    subgraph L3[Warstwa 3: Praca]
        OT[OmniThreads: TaskSpec, ContextBundle, Run, Evidence, ChangeSet, Review, Acceptance]
    end
    subgraph L2[Warstwa 2: Wiedza]
        M[MATTER: claims, questions, decisions, tasks, sources, iterations, evidence]
        BL[Baseline harness: SQL, Datalog, ASP, Python]
    end
    subgraph L1[Warstwa 1: Wykonanie]
        NOVA[NOVA core: 6 instrukcji, 32 encje]
        NX[NOVA-X: tańsze wykonanie]
        MOD[Moduły numeryczne hosta]
        SB[Sandbox runner]
    end
    H --> LAMB
    AG --> LAMB
    LAMB <--> OT
    LAMB <--> M
    AC --> LAMB
    AC --> OT
    M --> NOVA
    M --> MOD
    M --> BL
    NOVA -.-> NX
    LAMB --> SB
    OT --> SB
```

## 2. Jedno źródło prawdy dla każdego rodzaju stanu

| Rodzaj stanu | Właściciel | Pozostali tylko… |
|---|---|---|
| Treść i status twierdzenia naukowego, dowody, źródła, decyzje badawcze | **MATTER** (rekordy w repo) | odwołują się przez ID + hash |
| Zadanie, kontekst, przebieg, zmiana kodu, recenzja, akceptacja | **OmniThreads** | odwołują się przez wersjonowane referencje |
| Manifest eksperymentu LLM, wyniki prób, doświadczenia | **Academy** (append-only) | odwołują się; MATTER dostaje twierdzenie dopiero po iteracji |
| Semantyka zdań, katalog capabilities | **LAMB** (manifesty) | czytają |
| Wynik obliczenia na rdzeniu | **NOVA run** (log + hash) | MATTER zapisuje go jako dowód |

Reguła z propozycji LAMB §5 zachowana: ten sam artefakt dowodowy użyty w dwóch miejscach ma jeden ID i hash — **nie** liczy się jako dwa niezależne dowody (to jest zresztą dokładnie problem Q-0029).

## 3. Kierunki przepływu (kto do kogo pisze)

```mermaid
flowchart LR
    AC[Academy] -- wyniki prób --> LED[(Academy ledger)]
    LED -- agregat po iteracji --> M[MATTER iteration + claim]
    OT[OmniThreads] -- Evidence ref --> M
    M -- read-only export Z1 --> LAMB
    M -- read-only export Z1 --> OT
    LAMB -- TaskSpec --> OT
    NOVA[NOVA run] -- log+hash --> M
```

Zasady:
- **MATTER nie jest zapisywany automatycznie przez agentów EL.** Rekordy powstają przez normalny proces MATTER (`AGENTS.md`, `build.py --check`, wersja, decyzja). EL produkuje *kandydatów* i *dowody*, nie statusy.
- Eksport MATTER (Z1) jest tylko do odczytu.
- OmniThreads nie interpretuje hipotez naukowych.

## 4. Warstwy LAMB względem MATTER

| LAMB | Odpowiednik w MATTER | Uwaga |
|---|---|---|
| `Known<T>`, `Unknown`, `Absent`, `Inapplicable`, `Conflict` | część 1 sformułowania | Dodać piąty stan z C-0070/C-0073: „szukano w zakresie, nie znaleziono” — LAMB go dziś nie ma |
| `Proposal<T>` ≠ `EvidenceRef` | claim type/status | Zgodne |
| `Find claims without independent evidence` | lineage (Q-0029) | Implementacja przez Z2, nie kopiowanie logiki |
| Budżety, efekty | brak | MATTER nie musi tego mieć |

**Korekta do LAMB v0.0.4 §8.2:** lista typów wiedzy powinna zawierać `NotFoundWithin<Scope>` (wynik C-0070–C-0073). Inaczej LAMB zgubi rozróżnienie, które MATTER już zbadał.

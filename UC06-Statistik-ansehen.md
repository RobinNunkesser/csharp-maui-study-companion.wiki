# UC06 Statistik ansehen

Diese Seite beschreibt den kanonischen Anwendungsfall `UC06`.

## Kurzprofil

| Feld | Inhalt |
|---|---|
| Ziel | Die bisherige Leistung und Quizhistorie anzeigen |
| Quellen | `SH01` |
| Akteure | `AC01` |
| Vorbedingung | Keine |
| Nachbedingungen | Keine |
| Wichtige UI-Bezüge | `SCR06` Statistik |

## Standardablauf

```mermaid
flowchart TD
    Start([Start]) --> A[Quizstatistik anzeigen]
    A --> Ende([Ende])
```

## Akzeptanzkriterien

- `SCR06` zeigt mindestens die Anzahl beantworteter, richtiger, falscher und übersprungener Fragen an.
- Die Werte stimmen mit den in der laufenden App-Session erfassten Quizaktionen überein.
- Die Statistikansicht ist aus dem Quizfluss heraus nachvollziehbar erreichbar.

## Nutzerperspektive

### US06-01 Statistik ansehen

Nach einigen beantworteten und übersprungenen Fragen interessiert Nadine sich dafür, wie sie sich bisher geschlagen hat. Sie schaut die Statistik an und stellt erfreut fest, dass sie einen Großteil der Fragen richtig beantwortet hat. Die übersprungenen Fragen wurden separat gezählt.

## Verweise

- [Anwendungsfaelle](Anwendungsfaelle)
- [Benutzerschnittstellendesign](Benutzerschnittstellendesign)
- [Traceability-Matrix](Traceability-Matrix)

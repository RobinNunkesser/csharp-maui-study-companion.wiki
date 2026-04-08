# UC02 Veranstaltung exportieren

Diese Seite beschreibt den kanonischen Anwendungsfall `UC02`.

## Kurzprofil

| Feld | Inhalt |
|---|---|
| Ziel | Eine Veranstaltung in den persönlichen Kalender exportieren |
| Quellen | `SH01` |
| Akteure | `AC01`, `AC02` |
| Vorbedingung | `UC01` |
| Nachbedingungen | Veranstaltung ist im persönlichen Kalender eingetragen |
| Wichtige UI-Bezüge | `SCR01` Stundenplan |

## Standardablauf

```mermaid
flowchart TD
    Start([Start]) --> A[Veranstaltung auswählen]
    A --> B[Ziel für den Export wählen]
    B --> C[Veranstaltung exportieren]
    C --> Ende([Ende])
```

## Akzeptanzkriterien

- Aus `SCR01` kann eine konkrete Veranstaltung zum Export ausgewählt werden.
- Vor dem Schreiben in den Kalender wird ein Zielkalender oder eine vergleichbare Bestätigung gewählt.
- Bei erfolgreichem Export ist der Termin im nativen Gerätekalender vorhanden.
- Bei fehlender Berechtigung oder fehlendem Kalender endet der Ablauf kontrolliert mit einer verständlichen Meldung.

## Nutzerperspektive

### US02-01 Nutzung eines eigenen Kalenders

Ralph hält Vorlesungen in verschiedenen Semstern und benötigt daher einen individuellen Stundenplan. Zu Beginn des Semester exportiert er sich daher all seine Veranstaltungen aus den einzelnen Stundenplänen in seinen persönlichen Kalender.

## Verweise

- [Anwendungsfaelle](Anwendungsfaelle)
- [Benutzerschnittstellendesign](Benutzerschnittstellendesign)
- [Traceability-Matrix](Traceability-Matrix)

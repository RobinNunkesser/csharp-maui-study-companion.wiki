## Detaillierte Abläufe

```mermaid
sequenceDiagram
    participant App as SYS01/SYS02 Mobile App
    participant Mensa as EXT01 Mensa Server

    App->>Mensa: Status zu aktuellem Datum abrufen
    Mensa-->>App: Öffnungsstatus

    alt Mensa geöffnet
        App->>Mensa: Mensaplan abrufen
        Mensa-->>App: Aktueller Mensaplan
    else Mensa geschlossen
        App-->>App: Meldung über geschlossene Mensa
    end
```

## Kernaussagen

- Der Mensafluss hängt von einer externen Quelle ab und benötigt daher sauberes Fehlerverhalten.
- Die App fragt zunächst den Status bzw. die Verfügbarkeit ab und reagiert dann unterschiedlich auf „geöffnet“ oder „geschlossen“.
- Dieser Ablauf ist ein zentrales Beispiel für die Qualitätsanforderung `REQ01` zur weiteren Nutzbarkeit bei Problemen externer Systeme.


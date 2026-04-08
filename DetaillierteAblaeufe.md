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


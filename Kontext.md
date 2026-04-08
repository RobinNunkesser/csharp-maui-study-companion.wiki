## Kontext

Für den Kontext sind zwei Alternativen möglich. In jedem Fall soll in
der App ein Mensaplan angezeigt werden, wofür der Zugriff auf ein
externes Backend nötig ist. Daten wie eine Professorenliste oder ein
Stundenplan ändern sich vergleichsweise selten und könnten mit
Appupdates aktualisiert werden.

```mermaid
flowchart LR
    AC01[AC01 Studierender]
    AC02[AC02 Dozent]
    AC03[AC03 Mitarbeiter]

    subgraph APPS[Apps]
        SYS01[SYS01 iOS App]
        SYS02[SYS02 Android App]
        SYS03[SYS03 macOS App]
        SYS04[SYS04 Windows App]
    end

    EXT01[EXT01 Mensa Server]

    AC01 --> APPS
    AC02 --> APPS
    AC03 --> APPS
    SYS01 -. REST/JSON .-> EXT01
    SYS02 -. REST/JSON .-> EXT01
    SYS03 -. REST/JSON .-> EXT01
    SYS04 -. REST/JSON .-> EXT01
```

Bei dieser einfachen Lösungsvariante ergibt sich folgende Übersicht über
Akteure, bestehende (externe) Systeme und geplante Systeme:

| ID    | Name         | Beschreibung                   |
|-------|--------------|--------------------------------|
| AC01  | Studierender | Studierende der Hochschule     |
| AC02  | Dozent       | Dozenten der Hochschule        |
| AC03  | Mitarbeiter  | Mitarbeiter der Hochschule     |
| EXT01 | Mensa Server | Server des Mensadienstleisters |
| SYS01 | iOS App      | App für iOS                    |
| SYS02 | Android App  | App für Android                |
| SYS03 | macOS App    | App für macOS                  |
| SYS04 | Windows App  | App für Windows                |

Wenn mehr Daten als nur der Mensaplan dynamisch integriert werden
sollen, ist der Aufbau eines eigenen Backends sinnvoll.

```mermaid
flowchart LR
    AC01[AC01 Studierender]
    AC02[AC02 Dozent]
    AC03[AC03 Mitarbeiter]
    AC04[AC04 Redakteur]

    subgraph APPS[Apps]
        SYS01[SYS01 iOS App]
        SYS02[SYS02 Android App]
        SYS03[SYS03 macOS App]
        SYS04[SYS04 Windows App]
    end

    subgraph MB[Mobile Backend]
        SYS05[SYS05 Server]
    end

    subgraph EB[Enterprise Backend]
        EXT02[EXT02 Web Server]
        EXT03[EXT03 DB Server]
    end

    EXT01[EXT01 Mensa Server]

    AC01 --> APPS
    AC02 --> APPS
    AC03 --> APPS
    AC04 --> EB
    APPS -. REST/JSON .-> SYS05
    SYS05 -. REST/JSON .-> EXT01
    SYS05 --> EXT02
    EXT02 -.-> EXT03
```

Ergänzt werden in der Übersicht noch:

| ID    | Name                  | Beschreibung                                  |
|-------|-----------------------|-----------------------------------------------|
| AC04  | Redakteur             | Redakteur der Hochschule                      |
| EXT02 | Web Server            | Server für die Internetpräsenz der Hochschule |
| EXT03 | DB Server             | Datenbank der Hochschule                      |
| SYS05 | Mobile Backend Server | Server für die zu erstellenden Apps           |

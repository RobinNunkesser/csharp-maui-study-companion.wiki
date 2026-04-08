# UC01 Veranstaltungsliste einsehen

Diese Seite beschreibt den kanonischen Anwendungsfall `UC01`.

## Kurzprofil

| Feld | Inhalt |
|---|---|
| Ziel | Veranstaltungen eines Studiengangs oder Semesters anzeigen |
| Quellen | `DOC01`, `SH02` |
| Akteure | `AC01`, `AC02` |
| Vorbedingung | Keine |
| Nachbedingungen | Keine |
| Wichtige UI-Bezüge | `SCR01` Stundenplan |

## Standardablauf

```mermaid
flowchart TD
    Start([Start]) --> A[Veranstaltungsliste wird angezeigt]
    A --> Ende([Ende])
```

## Alternativer Ablauf

```mermaid
flowchart TD
    Start([Start]) --> A[Veranstaltungsliste wird angezeigt]
    A --> B{Filter anwenden?}
    B -- Nein --> Ende([Ende])
    B -- Ja --> C[Filter anwenden]
    C --> D[Gefilterte Veranstaltungsliste wird angezeigt]
    D --> Ende
```

## Akzeptanzkriterien

- Beim Öffnen von `SCR01` wird eine nach sinnvollen Gruppen strukturierte Veranstaltungsliste angezeigt.
- Die Nutzerin oder der Nutzer kann mindestens eine Veranstaltung auswählen.
- Falls Filter oder Suche aktiv sind, wird die Liste entsprechend eingeschränkt dargestellt.
- Die Anzeige bleibt auch dann stabil, wenn keine Daten verfügbar sind; stattdessen wird ein leerer oder informativer Zustand gezeigt.

## Nutzerperspektive

### US01-01 Hilfe bei der Terminorganisation

Christian ist letztes Semester häufig zu spät zu den Vorlesungen gekommen. Für seine privaten Termine nutzt er häufig den Kalender seines Smartphones, für die Veranstaltungen an der Hochschule ist ihm das aber zu umständlich. Er wünscht sich eine App, die die Veranstaltungstermine direkt mit dem Kalender des Smartphones synchronisieren kann.

### US01-02 Dynamische Anpassung von Start- und Endzeiten

Ralph hält nichts von der akademischen Viertelstunde. Lieber passt er den Vorlesungsbeginn auf seine anderen Termine an. Manche Veranstaltungen beginnen pünktlich, manche 15, manche 30 Minuten nach Stundenplaneintrag. Er wünscht sich, dass diese Abweichungen vom offiziellen Stundenplan über eine App direkt bei den Studierenden ankommen.

## Verweise

- [Anwendungsfaelle](Anwendungsfaelle)
- [Benutzerschnittstellendesign](Benutzerschnittstellendesign)
- [Traceability-Matrix](Traceability-Matrix)

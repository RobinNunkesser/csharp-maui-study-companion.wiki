# UC03 Mensaplan abrufen

Diese Seite beschreibt den kanonischen Anwendungsfall `UC03`.

## Kurzprofil

| Feld | Inhalt |
|---|---|
| Ziel | Aktuelle Mensagerichte samt relevanter Merkmale anzeigen |
| Quellen | `SH01` |
| Akteure | `AC01`, `AC02`, `AC03` |
| Vorbedingung | Keine |
| Nachbedingungen | Keine |
| Wichtige UI-Bezüge | `SCR02`, `SCR08`, `SCR09` |

## Standardablauf

```mermaid
flowchart TD
    Start([Start]) --> A[Mensaplan des heutigen Tages anzeigen]
    A --> Ende([Ende])
```

## Alternativer Ablauf

```mermaid
flowchart TD
    Start([Start]) --> A{Mensa geöffnet?}
    A -- Nein --> B[Meldung: Mensa ist geschlossen]
    B --> Ende([Ende])
    A -- Ja --> C[Mensaplan des heutigen Tages anzeigen]
    C --> D{Filter für Allergene oder Zusatzstoffe anwenden?}
    D -- Nein --> Ende
    D -- Ja --> E[Filter auswählen]
    E --> F[Gefilterten Mensaplan anzeigen]
    F --> Ende
```

## Akzeptanzkriterien

- Beim Öffnen von `SCR02` wird der Mensaplan für den relevanten Tag geladen und dargestellt.
- Preise und Filterung berücksichtigen die gewählte Statusgruppe sowie die eingestellten Allergene und Zusatzstoffe.
- Ist die Mensa geschlossen oder die Datenquelle nicht erreichbar, wird ein verständlicher Hinweis statt eines Absturzes angezeigt.
- Die App bleibt auch bei Ausfall der externen Quelle grundsätzlich weiter benutzbar (`REQ01`).

## Nutzerperspektive

### US03-01 Schnelles Essen zwischen zwei Vorlesungen

Ralph hat nur eine kurze Pause zwischen zwei Vorlesungen. Er hat wenig Zeit für die Essensentscheidung oder ggfs. noch woanders zu essen falls ihm die Gerichte nicht zusagen. Über die App kann er auf dem Weg schnell den Mensaplan abrufen und bereits eine Entscheidung treffen.

### US03-02 Filterung des Essensangebots nach Kriterien

Christian hält momentan eine spezielle Diät ein. Außerdem hat er eine Unverträglichkeit. Da diese Filter fest in der App hinterlegt sind, kann er sehr schnell schauen, ob heute ein passendes Gericht für ihn in der Mensa verfügbar ist.

## Verweise

- [Anwendungsfaelle](Anwendungsfaelle)
- [Benutzerschnittstellendesign](Benutzerschnittstellendesign)
- [Traceability-Matrix](Traceability-Matrix)

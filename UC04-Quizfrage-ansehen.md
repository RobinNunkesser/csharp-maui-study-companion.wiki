# UC04 Quizfrage ansehen

Diese Seite beschreibt den kanonischen Anwendungsfall `UC04`.

## Kurzprofil

| Feld | Inhalt |
|---|---|
| Ziel | Eine Quizfrage anzeigen und zur Bearbeitung bereitstellen |
| Quellen | `SH01` |
| Akteure | `AC01` |
| Vorbedingung | Keine |
| Nachbedingungen | Keine |
| Wichtige UI-Bezüge | `SCR03` Quiz |

## Standardablauf

```mermaid
flowchart TD
    Start([Start]) --> A[Quizfrage wird angezeigt]
    A --> Ende([Ende])
```

## Alternativer Ablauf

```mermaid
flowchart TD
    Start([Start]) --> A[Quizfrage wird angezeigt]
    A --> B{Frage überspringen?}
    B -- Nein --> Ende([Ende])
    B -- Ja --> C[Quizfrage überspringen]
    C --> D[Neue Quizfrage wird angezeigt]
    D --> Ende
```

## Akzeptanzkriterien

- Auf `SCR03` wird jederzeit genau eine aktuelle Quizfrage angezeigt.
- Die Frage kann beantwortet oder übersprungen werden.
- Der Zugang zur Statistikansicht (`SCR06`) ist aus der Quizansicht erreichbar.

## Nutzerperspektive

### US04-01 Spielerisches Lernen

Nadine beantwortet privat gerne Quizfragen. In der App ihrer Hochschule ist ein Quiz zu Lerninhalten integriert, was sie direkt mal ausprobiert. Schon bei der ersten Frage ist sie sich allerdings unsicher und verliert ein bisschen die Lust am Quiz. Da entdeckt sie die Möglichkeit die Frage zu überspringen und geht zur nächsten Frage, die sie direkt beantworten kann.

## Verweise

- [Anwendungsfaelle](Anwendungsfaelle)
- [Benutzerschnittstellendesign](Benutzerschnittstellendesign)
- [Traceability-Matrix](Traceability-Matrix)

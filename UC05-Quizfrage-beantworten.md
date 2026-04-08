# UC05 Quizfrage beantworten

Diese Seite beschreibt den kanonischen Anwendungsfall `UC05`.

## Kurzprofil

| Feld | Inhalt |
|---|---|
| Ziel | Eine Quizantwort erfassen, auswerten und speichern |
| Quellen | `SH01` |
| Akteure | `AC01` |
| Vorbedingung | `UC04` |
| Nachbedingungen | Die Beantwortung der Frage wird für die Statistik gespeichert |
| Wichtige UI-Bezüge | `SCR03`, `SCR06` |

## Standardablauf

```mermaid
flowchart TD
    Start([Start]) --> A[Antwort auf die Frage abgeben]
    A --> B[Rückmeldung zur Korrektheit anzeigen]
    B --> Ende([Ende])
```

## Akzeptanzkriterien

- Nach der Antwort wird unmittelbar angezeigt, ob die Antwort richtig oder falsch war.
- Die zugehörigen Statistikwerte werden innerhalb der laufenden App-Session aktualisiert.
- In **V1** ist die Statistik mindestens **sessionspezifisch** verfügbar; eine dauerhafte geräteübergreifende Persistenz ist nicht vorausgesetzt.
- Das System bleibt erweiterbar, falls spätere Versionen die Statistik dauerhaft speichern sollen.

## Nutzerperspektive

### US05-01 Beantworten von Fragen

Nadine ist sich sicher die Antwort auf die angezeigte Frage zu wissen. Sie beantwortet die Quizfrage und freut sich über die Rückmeldung, dass sie richtig lag.

## Verweise

- [Anwendungsfaelle](Anwendungsfaelle)
- [Benutzerschnittstellendesign](Benutzerschnittstellendesign)
- [Traceability-Matrix](Traceability-Matrix)

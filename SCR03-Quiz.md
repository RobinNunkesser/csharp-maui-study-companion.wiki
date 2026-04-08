# SCR03 Quiz

Diese Seite beschreibt den Screen `SCR03` der App.

## Kurzprofil

| Feld | Inhalt |
|---|---|
| Zweck | Aktuelle Quizfrage anzeigen und beantworten |
| Von | Tabs |
| Nach | Tabs, `SCR06` |
| Zugehörige Use Cases | `UC04`, `UC05` |

## Wireframe

```text
+--------------------------------------------------+
| Quiz                                       [i]   |
|--------------------------------------------------|
|                                                  |
|                  Fragetext                        |
|                                                  |
|                                                  |
| [Falsch]                          [Wahr]          |
| [Überspringen]                                     |
|--------------------------------------------------|
| Kurse | Mensa | Quiz | Profs | Einstellungen     |
+--------------------------------------------------+
```

## Elemente

| Element | Anmerkung |
|---|---|
| `i`-Button | Tap wechselt zu `SCR06` |
| Falsch/Wahr-Button | Dient der Beantwortung einer Quizfrage |
| Überspringen-Button | Dient dem Überspringen einer Quizfrage |

## Textschlüssel

| Schlüssel | de | en |
|---|---|---|
| `button.answer.false` | Falsch | Wrong |
| `button.answer.true` | Wahr | Right |
| `button.answer.skip` | Überspringen | Skip |

## Verweise

- [Benutzerschnittstellendesign](Benutzerschnittstellendesign)
- [UC04 Quizfrage ansehen](UC04-Quizfrage-ansehen)
- [UC05 Quizfrage beantworten](UC05-Quizfrage-beantworten)
- [SCR06 Statistik](SCR06-Statistik)

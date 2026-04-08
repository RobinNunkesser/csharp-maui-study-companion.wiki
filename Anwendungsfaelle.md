# Anwendungsfälle

Diese Seite ist der **kanonische Katalog** der fachlichen Nutzungsszenarien der `ISD Companion App`. Für Planung, Rückverfolgbarkeit und Verlinkung werden die stabilen IDs `UC01` bis `UC08` verwendet.

## Überblick

| ID | Titel | Primäre Akteure | Leitende Persona(s) | Kernergebnis | Wichtige UI-Bezüge |
|---|---|---|---|---|---|
| `UC01` | [Veranstaltungsliste einsehen](UC01-Veranstaltungsliste-einsehen) | `AC01`, `AC02` | `PER09`, `PER08`, `PER10` | Veranstaltungen werden angezeigt | [SCR01](SCR01-Veranstaltungen) |
| `UC02` | [Veranstaltung exportieren](UC02-Veranstaltung-exportieren) | `AC01`, `AC02` | `PER09`, `PER08`, `PER10` | Termin wird in den persönlichen Kalender übernommen | [SCR01](SCR01-Veranstaltungen) |
| `UC03` | [Mensaplan abrufen](UC03-Mensaplan-abrufen) | `AC01`, `AC02`, `AC03` | `PER09`, `PER08` | aktuelle Essensangebote werden angezeigt | [SCR02](SCR02-Mensaplan), [SCR08](SCR08-Allergene), [SCR09](SCR09-Zusatzstoffe) |
| `UC04` | [Quizfrage ansehen](UC04-Quizfrage-ansehen) | `AC01` | `PER09`, `PER08` | eine Quizfrage wird angezeigt | [SCR03](SCR03-Quiz) |
| `UC05` | [Quizfrage beantworten](UC05-Quizfrage-beantworten) | `AC01` | `PER09`, `PER08` | Antwort wird gespeichert und bewertet | [SCR03](SCR03-Quiz), [SCR06](SCR06-Statistik) |
| `UC06` | [Statistik ansehen](UC06-Statistik-ansehen) | `AC01` | `PER09`, `PER08` | persönliche Quizstatistik wird angezeigt | [SCR06](SCR06-Statistik) |
| `UC07` | [Informationen über Professoren abrufen](UC07-Professoreninformationen-abrufen) | `AC01` | `PER09`, `PER10` | Kontaktdaten und Informationen werden angezeigt | [SCR04](SCR04-Professoren) |
| `UC08` | [Anwendung personalisieren](UC08-Anwendung-personalisieren) | `AC01`, `AC02`, `AC03` | `PER09`, `PER08`, `PER10` | Einstellungen werden gespeichert | [SCR05](SCR05-Einstellungen), [SCR08](SCR08-Allergene), [SCR09](SCR09-Zusatzstoffe) |

## Hinweise zur Nutzung

- Diese Seite ist die **fachlich verbindliche Referenz** für die Gesamtsicht.
- Die IDs sollten bei künftigen Änderungen **stabil** bleiben.
- Die **fachlichen Detailbeschreibungen** liegen jetzt auf den einzelnen `UC`-Seiten.
- Querverweise zu Architektur, UI und Entscheidungen werden ergänzend in der [Traceability-Matrix](Traceability-Matrix) gepflegt.

## Detailseiten

1. [UC01 Veranstaltungsliste einsehen](UC01-Veranstaltungsliste-einsehen)
2. [UC02 Veranstaltung exportieren](UC02-Veranstaltung-exportieren)
3. [UC03 Mensaplan abrufen](UC03-Mensaplan-abrufen)
4. [UC04 Quizfrage ansehen](UC04-Quizfrage-ansehen)
5. [UC05 Quizfrage beantworten](UC05-Quizfrage-beantworten)
6. [UC06 Statistik ansehen](UC06-Statistik-ansehen)
7. [UC07 Informationen über Professoren abrufen](UC07-Professoreninformationen-abrufen)
8. [UC08 Anwendung personalisieren](UC08-Anwendung-personalisieren)

## Dynamik

Die Dynamik der App wird vor allem durch die Anwendungsfälle beschrieben, die hier in einer Übersicht zu sehen sind:

```mermaid
flowchart LR
    AC01[AC01 Studierender]
    AC02[AC02 Dozent]
    AC03[AC03 Mitarbeiter]

    subgraph APP[ISD Companion App]
        UC01([UC01 Veranstaltungsliste einsehen])
        UC02([UC02 Veranstaltung exportieren])
        UC03([UC03 Mensaplan abrufen])
        UC04([UC04 Quizfrage ansehen])
        UC05([UC05 Quizfrage beantworten])
        UC06([UC06 Statistik ansehen])
        UC07([UC07 Professoreninformationen abrufen])
        UC08([UC08 Anwendung personalisieren])
        UCS0801([UCS08-01 Unverträglichkeiten erfassen])
        UCS0802([UCS08-02 Statusgruppe einstellen])
    end

    AC03 --> UC03
    AC03 --> UC08

    AC02 --> UC01
    AC02 --> UC02
    AC02 --> UC03
    AC02 --> UC08

    AC01 --> UC01
    AC01 --> UC02
    AC01 --> UC03
    AC01 --> UC04
    AC01 --> UC05
    AC01 --> UC06
    AC01 --> UC07
    AC01 --> UC08

    UC08 --> UCS0801
    UC08 --> UCS0802
```

Für ergänzende User Stories und Priorisierungsentscheidungen zur App werden insbesondere die folgenden Personas aus [Personas](Personas) verwendet:

| ID | Name | Alter | Persona-Typ | Besonders relevante Anwendungsfälle |
|---|---|---:|---|---|
| `PER09` | Nadine | 25 | Primärpersona | `UC01`, `UC02`, `UC04`, `UC05`, `UC06`, `UC08` |
| `PER08` | Christian | 20 | Ergänzende Persona | `UC01`, `UC02`, `UC03`, `UC04`, `UC05`, `UC08` |
| `PER10` | Ralph | 42 | Sekundärpersona | `UC01`, `UC02`, `UC07`, `UC08` |

Die Personas `PER01` bis `PER07` sind für die zu erstellende App Non-Personas.

## Pflegehinweis

Wenn ein Anwendungsfall erweitert oder geändert wird, sollten sowohl die jeweilige `UC`-Seite als auch die [Traceability-Matrix](Traceability-Matrix) aktualisiert werden.

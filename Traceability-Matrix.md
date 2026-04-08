# Traceability-Matrix

Diese Seite schafft eine kompakte, textuelle **Rückverfolgbarkeit** zwischen fachlichen Anforderungen, Anwendungsfällen, Screens, Planungsartefakten und technischen Dokumenten.

## Use Cases und ihre wichtigsten Bezüge

| Use Case | Titel | Quelle(n) | Wichtige Screens | Relevante technische Artefakte |
|---|---|---|---|---|
| [`UC01`](UC01-Veranstaltungsliste-einsehen) | Veranstaltungsliste einsehen | `DOC01`, `SH02` | `SCR01` Stundenplan | [Systembeschreibung](Systembeschreibung), [Schnittstellen](Schnittstellen), [ADR05](ADR) |
| [`UC02`](UC02-Veranstaltung-exportieren) | Veranstaltung exportieren | `SH01` | `SCR01` Stundenplan | [Schnittstellen](Schnittstellen) |
| [`UC03`](UC03-Mensaplan-abrufen) | Mensaplan abrufen | `SH01` | `SCR02`, `SCR08`, `SCR09` | [Schnittstellen](Schnittstellen), [Bausteinsicht](Bausteinsicht), [ADR03](ADR) |
| [`UC04`](UC04-Quizfrage-ansehen) | Quizfrage ansehen | `SH01` | `SCR03` Quiz | [Bausteinsicht](Bausteinsicht) |
| [`UC05`](UC05-Quizfrage-beantworten) | Quizfrage beantworten | `SH01` | `SCR03`, `SCR06` | [Bausteinsicht](Bausteinsicht) |
| [`UC06`](UC06-Statistik-ansehen) | Statistik ansehen | `SH01` | `SCR06` Statistik | [Bausteinsicht](Bausteinsicht) |
| [`UC07`](UC07-Professoreninformationen-abrufen) | Informationen über Professoren abrufen | `SH01` | `SCR04` Professoren | [Schnittstellen](Schnittstellen) |
| [`UC08`](UC08-Anwendung-personalisieren) | Anwendung personalisieren | `SH01` | `SCR05`, `SCR08`, `SCR09` | [Bausteinsicht](Bausteinsicht), [ADR03](ADR) |

## Querschnittliche Leitdokumente

| Artefakt | Zweck |
|---|---|
| [Projektvision](Projektvision) | Produktziel und Nutzenversprechen |
| [Qualitaetsanforderungen](Qualitaetsanforderungen) | nicht-funktionale Anforderungen |
| [ADR](ADR) | Entwurfsentscheidungen |
| [Backlog](Backlog) | priorisierte Arbeitspakete |
| [Roadmap](Roadmap) | grobe Umsetzungsreihenfolge |
| [OffeneFragen](OffeneFragen) | noch zu klärende Punkte |
| [Dokumentationskonventionen](Dokumentationskonventionen) | Regeln für Struktur und Pflege |
| [Projektstatus](Projektstatus) | aktueller Dokumentations- und Planungsstand |

## Pflegehinweis

Diese Matrix ist bewusst kompakt gehalten. Bei größeren Erweiterungen sollte sie bei jeder Änderung an Use Cases, Screens, Entscheidungen oder Planungsartefakten mit aktualisiert werden.

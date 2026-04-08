# Traceability-Matrix

Diese Seite schafft eine kompakte, textuelle **Rückverfolgbarkeit** zwischen fachlichen Anforderungen, Anwendungsfällen, Screens, Planungsartefakten und technischen Dokumenten.

## Use Cases und ihre wichtigsten Bezüge

| Use Case | Titel | Quelle(n) | Wichtige Screens | Relevante technische Artefakte |
|---|---|---|---|---|
| [`UC01`](UC01-Veranstaltungsliste-einsehen) | Veranstaltungsliste einsehen | `DOC01`, `SH02` | [SCR01 Veranstaltungen](SCR01-Veranstaltungen) | [Systembeschreibung](Systembeschreibung), [Schnittstellen](Schnittstellen), [ADR05](ADR) |
| [`UC02`](UC02-Veranstaltung-exportieren) | Veranstaltung exportieren | `SH01` | [SCR01 Veranstaltungen](SCR01-Veranstaltungen) | [Schnittstellen](Schnittstellen) |
| [`UC03`](UC03-Mensaplan-abrufen) | Mensaplan abrufen | `SH01` | [SCR02 Mensaplan](SCR02-Mensaplan), [SCR08 Allergene](SCR08-Allergene), [SCR09 Zusatzstoffe](SCR09-Zusatzstoffe) | [Schnittstellen](Schnittstellen), [Bausteinsicht](Bausteinsicht), [ADR03](ADR) |
| [`UC04`](UC04-Quizfrage-ansehen) | Quizfrage ansehen | `SH01` | [SCR03 Quiz](SCR03-Quiz) | [Bausteinsicht](Bausteinsicht) |
| [`UC05`](UC05-Quizfrage-beantworten) | Quizfrage beantworten | `SH01` | [SCR03 Quiz](SCR03-Quiz), [SCR06 Statistik](SCR06-Statistik) | [Bausteinsicht](Bausteinsicht) |
| [`UC06`](UC06-Statistik-ansehen) | Statistik ansehen | `SH01` | [SCR06 Statistik](SCR06-Statistik) | [Bausteinsicht](Bausteinsicht) |
| [`UC07`](UC07-Professoreninformationen-abrufen) | Informationen über Professoren abrufen | `SH01` | [SCR04 Professoren](SCR04-Professoren) | [Schnittstellen](Schnittstellen) |
| [`UC08`](UC08-Anwendung-personalisieren) | Anwendung personalisieren | `SH01` | [SCR05 Einstellungen](SCR05-Einstellungen), [SCR08 Allergene](SCR08-Allergene), [SCR09 Zusatzstoffe](SCR09-Zusatzstoffe) | [Bausteinsicht](Bausteinsicht), [ADR03](ADR) |

## Personas und ihre wichtigsten Bezüge

| Persona | Fokus | Wichtige Use Cases | Wichtige Screens |
|---|---|---|---|
| [`PER09` Nadine](Personas) | strukturierte Studienorganisation und Überblick | [`UC01`](UC01-Veranstaltungsliste-einsehen), [`UC02`](UC02-Veranstaltung-exportieren), [`UC04`](UC04-Quizfrage-ansehen), [`UC05`](UC05-Quizfrage-beantworten), [`UC06`](UC06-Statistik-ansehen), [`UC08`](UC08-Anwendung-personalisieren) | [SCR01](SCR01-Veranstaltungen), [SCR03](SCR03-Quiz), [SCR05](SCR05-Einstellungen), [SCR06](SCR06-Statistik) |
| [`PER08` Christian](Personas) | schneller mobiler Zugriff und organisatorische Unterstützung | [`UC01`](UC01-Veranstaltungsliste-einsehen), [`UC02`](UC02-Veranstaltung-exportieren), [`UC03`](UC03-Mensaplan-abrufen), [`UC04`](UC04-Quizfrage-ansehen), [`UC05`](UC05-Quizfrage-beantworten), [`UC08`](UC08-Anwendung-personalisieren) | [SCR01](SCR01-Veranstaltungen), [SCR02](SCR02-Mensaplan), [SCR03](SCR03-Quiz), [SCR05](SCR05-Einstellungen) |
| [`PER10` Ralph](Personas) | professioneller Lehralltag und verlässliche Informationen | [`UC01`](UC01-Veranstaltungsliste-einsehen), [`UC02`](UC02-Veranstaltung-exportieren), [`UC07`](UC07-Professoreninformationen-abrufen), [`UC08`](UC08-Anwendung-personalisieren) | [SCR01](SCR01-Veranstaltungen), [SCR04](SCR04-Professoren), [SCR05](SCR05-Einstellungen) |

## Querschnittliche Leitdokumente

| Artefakt | Zweck |
|---|---|
| [Projektvision](Projektvision) | Produktziel und Nutzenversprechen |
| [Qualitaetsanforderungen](Qualitaetsanforderungen) | nicht-funktionale Anforderungen |
| [ADR](ADR) | Entwurfsentscheidungen |
| [Backlog](Backlog) | priorisierte Arbeitspakete |
| [Roadmap](Roadmap) | grobe Umsetzungsreihenfolge |
| [OffeneFragen](OffeneFragen) | noch zu klärende Punkte |
| [Implementierungsabgleich](Implementierungsabgleich) | dokumentierter Abgleich zwischen Wiki und MAUI-Umsetzung |
| [Teststrategie](Teststrategie) | Prüfpunkte und Abnahmesicht |
| [Dokumentationskonventionen](Dokumentationskonventionen) | Regeln für Struktur und Pflege |
| [Projektstatus](Projektstatus) | aktueller Dokumentations- und Planungsstand |

## Pflegehinweis

Diese Matrix ist bewusst kompakt gehalten. Bei größeren Erweiterungen sollte sie bei jeder Änderung an Use Cases, Screens, Entscheidungen oder Planungsartefakten mit aktualisiert werden.

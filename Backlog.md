# Backlog

Dieses Backlog bündelt die wichtigsten fachlichen und technischen Arbeitspakete der `ISD Companion App` in priorisierter Form.

## Priorisierungsskala

- `Muss` = für den Kernnutzen essenziell
- `Soll` = stark empfohlen für eine runde erste Version
- `Kann` = optionale Erweiterung

## Epics und Arbeitspakete

| ID | Priorität | Thema | Bezug | Beschreibung |
|---|---|---|---|---|
| `BL-01` | Muss | Stundenplan | `UC01`, `UC02`, `SCR01` | Veranstaltungsliste anzeigen und Kalendereintrag ermöglichen |
| `BL-02` | Muss | Mensa | `UC03`, `SCR02`, `SCR08`, `SCR09` | Mensaplan laden, filtern und verständlich darstellen |
| `BL-03` | Soll | Quiz | `UC04`, `UC05`, `UC06`, `SCR03`, `SCR06` | Quizfragen anzeigen, beantworten und Statistik führen |
| `BL-04` | Soll | Professoreninfos | `UC07`, `SCR04` | Kontaktdaten und Basisinformationen zu Lehrenden bereitstellen |
| `BL-05` | Muss | Einstellungen | `UC08`, `SCR05` | Präferenzen und Statusgruppen persistent speichern |
| `BL-06` | Soll | Architekturqualität | `ADR01`, `ADR02` | saubere Trennung von Ports, Adaptern und UI sicherstellen |
| `BL-07` | Soll | Robustheit | `REQ01` | sinnvolle Fehlerbehandlung bei Nichterreichbarkeit externer Systeme |
| `BL-08` | Soll | Benutzbarkeit | `REQ02` | einfache, plattformtypische Interaktion absichern |

## Nächste sinnvolle Umsetzungsschritte

1. `BL-01` und `BL-02` als MVP-Funktionalität umsetzen.
2. Einstellungen (`BL-05`) früh mitdenken, da sie Mensa-Filter und Semesterlogik beeinflussen.
3. Quiz-Funktionen (`BL-03`) nachziehen, sobald die Grundnavigation steht.
4. Technische Entscheidungen regelmäßig mit [ADR](ADR) und [Traceability-Matrix](Traceability-Matrix) abgleichen.

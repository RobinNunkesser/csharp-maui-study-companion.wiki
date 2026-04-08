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
| `BL-09` | Muss | Produktive Datenquellen | `UC01`, `UC07`, [Schnittstellen](Schnittstellen) | echte Datenquellen für Veranstaltungen und Professoren festlegen |
| `BL-10` | Soll | Quiz-Persistenz | `UC05`, `UC06` | entscheiden, ob Statistiken nur pro Session oder dauerhaft gespeichert werden |
| `BL-11` | Soll | Testautomatisierung | [Teststrategie](Teststrategie) | bestehende Testbasis ausbauen und Smoke-Checks ergänzen |
| `BL-12` | Soll | Build- und Plattformhärtung | [Implementierungsabgleich](Implementierungsabgleich) | Warnungen, SDK- und Plattformkonflikte bereinigen |

## Nächste sinnvolle Umsetzungsschritte

1. `BL-09` zuerst klären, damit Veranstaltungen und Professoren nicht dauerhaft auf Mock-/Stub-Daten basieren.
2. `BL-01`, `BL-02` und `BL-05` als stabile Kernfunktionalität absichern.
3. `BL-10` für Quizdaten fachlich entscheiden und dann technisch sauber umsetzen.
4. `BL-11` und `BL-12` parallel zur Reifung der App nachziehen.
5. Technische Entscheidungen regelmäßig mit [ADR](ADR), [Implementierungsabgleich](Implementierungsabgleich) und [Traceability-Matrix](Traceability-Matrix) abgleichen.

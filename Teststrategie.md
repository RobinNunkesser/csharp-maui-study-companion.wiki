# Teststrategie

Diese Seite beschreibt, wie die `ISD Companion App` fachlich und technisch verifiziert werden soll.

## Ziel

Die Teststrategie soll sicherstellen, dass die Umsetzung durch **Menschen und Planning Agents** nachvollziehbar, reproduzierbar und qualitätsgesichert erfolgt.

## Testebenen

| Ebene | Ziel | Beispiele |
|---|---|---|
| Unit-Tests | fachliche Logik isoliert prüfen | Quizauswertung, Filterlogik, Mapping von Datenquellen |
| Integrations-Tests | Zusammenspiel mit Adaptern und Services prüfen | OpenMensa-Abruf, Datenmapping, Preferences-Zugriff |
| UI-/Smoke-Tests | Kernnavigation und Hauptflows absichern | Tab-Wechsel, Kalendereintrag, Quizstatistik, Einstellungen |
| Manuelle Abnahme | Nutzung aus Anwendersicht prüfen | Lesbarkeit, Verständlichkeit, Fehlersituationen |

## Abnahmesicht pro Use Case

| Use Case | Wichtige Prüfpunkte |
|---|---|
| `UC01` | Liste wird angezeigt, Gruppierung ist nachvollziehbar, Filterung funktioniert |
| `UC02` | Kalenderexport funktioniert mit Berechtigung und scheitert kontrolliert ohne Berechtigung |
| `UC03` | Mensadaten werden geladen, Preise/Filter passen zur Statusgruppe und zu den Einstellungen |
| `UC04` | Frage wird angezeigt, Überspringen ist möglich |
| `UC05` | Antwort wird bewertet, Statistik ändert sich korrekt |
| `UC06` | Summen für beantwortet/richtig/falsch/übersprungen sind konsistent |
| `UC07` | Professoreninformationen sind sichtbar und verlinkbar |
| `UC08` | Einstellungen werden lokal gespeichert und wirken sich auf relevante Screens aus |

## Aktueller nachgewiesener Stand

Die vorhandene MAUI-Lösung wurde lokal mit folgendem Kommando geprüft:

```bash
dotnet test StudyCompanion.sln --nologo
```

### Nachgewiesenes Ergebnis vom 08.04.2026

- **5 Tests erfolgreich**
- Core- und Infra-Testprojekte laufen erfolgreich
- Gesamtlauf endet trotzdem mit Exit Code `1`, weil iOS- und MacCatalyst-Builds lokal an einer Xcode-/SDK-Inkompatibilität scheitern

## Empfehlung für weitere Automatisierung

1. **Core-Tests ausbauen**
   - Quizlogik
   - Filterlogik für Allergene/Zusatzstoffe
   - Gruppierung und Darstellungsvorbereitung für Veranstaltungen

2. **Infra-Tests ausbauen**
   - Mapping von OpenMensa-Daten
   - Fehlerverhalten bei HTTP-/JSON-Problemen

3. **Smoke-Checks dokumentieren**
   - Start der App
   - Tab-Navigation
   - Kalendereintrag
   - Öffnen der Webansicht
   - Persistenz von Einstellungen

## Definition of Done für neue Features

Ein Feature gilt erst dann als ausreichend dokumentiert und umsetzbar, wenn:

- der zugehörige `UC` beschrieben ist,
- ein `SCR` oder ein anderer UI-/Ablaufbezug vorhanden ist,
- Akzeptanzkriterien vorliegen,
- der Bezug zu Schnittstellen und Datenquellen klar ist,
- und mindestens ein passender Test- oder Abnahmepunkt definiert ist.

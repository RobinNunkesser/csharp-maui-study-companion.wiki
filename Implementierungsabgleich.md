# Implementierungsabgleich

Diese Seite gleicht die **kanonische Projektdokumentation** mit der vorhandenen C#-MAUI-Implementierung unter
`/Users/nunkesser/repos/work/artifacts/csharp-maui-isd-companion/csharp-maui-study-companion`
ab.

## Verifizierter technischer Stand

Stand der lokalen Verifikation vom **08.04.2026** auf Basis des Kommandos:

```bash
cd /Users/nunkesser/repos/work/artifacts/csharp-maui-isd-companion/csharp-maui-study-companion && dotnet test StudyCompanion.sln --nologo
```

### Ergebnis

- **5 Tests erfolgreich**, **0 fehlgeschlagen**, **0 übersprungen**
- **Android-Build erfolgreich**, jedoch mit Warnungen
- **iOS- und MacCatalyst-Build fehlgeschlagen**, weil die lokal gefundene Xcode-/SDK-Kombination nicht zur verwendeten .NET-iOS-/MacCatalyst-Version passt
- zusätzliche Hinweise:
  - Warnung zu `System.Text.Json` `7.0.1` mit bekannter Sicherheitsanfälligkeit
  - diverse Nullable-/XAML-Compile-Warnungen

## Aktueller Implementierungsstand nach Use Case

| Use Case | Dokumentationsstatus | Codebasisstand | Evidenz | Bewertung |
|---|---|---|---|---|
| `UC01` Veranstaltungsliste einsehen | gut beschrieben | **weitgehend vorhanden** | `CoursesPage.xaml`, `CoursesPage.xaml.cs`, `MockGetCoursesService` | 🟡 Datenquelle noch Mock |
| `UC02` Veranstaltung exportieren | gut beschrieben | **vorhanden** | `CoursesPage.xaml.cs`, `Plugin.Calendars` | 🟢 |
| `UC03` Mensaplan abrufen | gut beschrieben | **vorhanden** | `MensaPage.xaml`, `OpenMensaGetMealsService`, `OpenMensaMealDataSource` | 🟢 |
| `UC04` Quizfrage ansehen | gut beschrieben | **vorhanden** | `QuizPage.xaml(.cs)`, `QuestionRepository` | 🟢 |
| `UC05` Quizfrage beantworten | jetzt klarer spezifiziert | **vorhanden, aber nur in Session** | `QuizViewModel`, `QuestionRepository` | 🟡 Persistenz offen |
| `UC06` Statistik ansehen | gut beschrieben | **vorhanden** | `QuizStatisticsPage` | 🟢 |
| `UC07` Professoreninfos | jetzt konkreter spezifiziert | **nur Stub** | `ProfsPage`, externer Weblink | 🔴 echte Datenquelle fehlt |
| `UC08` Anwendung personalisieren | gut beschrieben | **teilweise vorhanden** | `SettingsPage`, `AllergensPage`, `AdditivesPage`, `Settings.cs` | 🟡 Studiengang/weitere Personalisierung ausbaufähig |

## Wichtige Erkenntnisse aus der Codebasis

### Vorhandene Struktur

Die App ist als **MAUI-Shell mit TabBar** aufgebaut (`AppShell.xaml`) und verwendet eine klar erkennbare Ports-/Adapter-Struktur:

- `StudyCompanion` – UI und Navigation
- `StudyCompanion.Ports` – Schnittstellen und Domänenverträge
- `StudyCompanion.Core` – Kernlogik
- `StudyCompanion.Core.Mock` – Mock-Daten und Mock-Services
- `StudyCompanion.Infra` – externe Adapter, z. B. OpenMensa
- Testprojekte für Core und Infra

### Aktuelle inhaltliche Lücken für die Umsetzung

1. **Professorenfunktion** ist nur als Minimal-Stub vorhanden.
2. **Veranstaltungsdaten** kommen derzeit aus Mock-Daten; produktive Quelle ist nicht entschieden.
3. **Quizstatistik** wird aktuell nur innerhalb einer laufenden App-Session gehalten.
4. **Fallback-Strategien** bei Ausfall externer Systeme sind noch nicht ausreichend konkretisiert.
5. **Plattform- und Abhängigkeitswarnungen** sollten für eine produktionsnahe Umsetzung bereinigt werden.

## Konkrete Folgerungen für Menschen und Agents

Für die Umsetzung ist jetzt **eine sehr gute Basis** vorhanden, aber noch nicht alles bis zur Produktreife vollständig geklärt.

### Bereits gut genug für Umsetzung

- Navigationsstruktur und Screen-Zuschnitt
- Kern-Use-Cases und deren Zuordnung zu Screens
- grundlegende Architekturidee
- erste Schnittstellen- und Backlog-Sicht

### Noch offen bzw. bewusst zu entscheiden

- produktive Quelle für Stundenplan- und Professorendaten
- Persistenzstrategie für Quizdaten
- gewünschtes Offline-/Fallback-Verhalten pro Feature
- Zielplattform-Reifegrad und Build-Umgebung

## Empfohlene nächste Schritte

1. `UC07` durch echte Datenquelle oder klar definierte statische V1-Quelle absichern.
2. Für `UC01` eine produktive Datenquelle oder klare Importstrategie definieren.
3. Für `UC05`/`UC06` die Persistenzentscheidung explizit treffen.
4. Warnungen und Plattform-Setup der MAUI-Lösung systematisch bereinigen.
5. Die Testfälle aus [Teststrategie](Teststrategie) schrittweise automatisieren.

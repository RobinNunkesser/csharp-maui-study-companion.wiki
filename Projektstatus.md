# Projektstatus

Diese Seite fasst den Arbeitsstand der **kanonischen Projektdokumentation** und den Abgleich mit der vorhandenen MAUI-Implementierung zusammen.

## Kritische Einschätzung

Für die Umsetzung durch **Menschen und Planning Agents** ist inzwischen **vieles vorhanden**, aber **noch nicht alles abschließend geklärt**. Besonders produktive Datenquellen, Persistenzentscheidungen und die Professorenfunktion benötigen weitere Schärfung.

## Statusübersicht

| Bereich | Stand | Bemerkung |
|---|---|---|
| Projektvision und Kontext | 🟢 dokumentiert | Grundidee und Rahmen sind beschrieben. |
| Use Cases und UI-Struktur | 🟢 gut nutzbar | `UC01` bis `UC08` sowie `SCR01` bis `SCR09` sind referenzierbar. |
| Architektur und Schnittstellen | 🟡 brauchbar, aber ausbaufähig | zentrale Struktur ist dokumentiert, einige produktive Datenquellen bleiben offen. |
| Rückverfolgbarkeit | 🟢 strukturiert | Siehe [Traceability-Matrix](Traceability-Matrix). |
| Test- und Abnahmesicht | 🟡 ergänzt, aber noch nicht vollständig umgesetzt | siehe [Teststrategie](Teststrategie). |
| Implementierungsabgleich | 🟡 teilweise erfüllt | siehe [Implementierungsabgleich](Implementierungsabgleich); `UC07` ist nur als Stub vorhanden. |
| Umsetzungsplanung | 🟢 strukturiert | Siehe [Backlog](Backlog), [Roadmap](Roadmap) und [OffeneFragen](OffeneFragen). |

## Aktive Steuerungsseiten

- [Implementierungsabgleich](Implementierungsabgleich)
- [Teststrategie](Teststrategie)
- [Backlog](Backlog)
- [Roadmap](Roadmap)
- [OffeneFragen](OffeneFragen)
- [Traceability-Matrix](Traceability-Matrix)

## Verifizierter Technikstand

Die bestehende C#-MAUI-Lösung wurde lokal geprüft. Ergebnis vom **08.04.2026**:

- `dotnet test StudyCompanion.sln --nologo` → **5 Tests erfolgreich**
- Android-Build erfolgreich, aber mit Warnungen
- iOS- und MacCatalyst-Build lokal **nicht erfolgreich** wegen Xcode-/SDK-Abgleich

## Priorisierte nächste Schritte

1. Produktive Datenquellen für Veranstaltungen und Professoren festlegen.
2. Persistenzverhalten für Quizdaten explizit entscheiden und dokumentieren.
3. Fallback- und Offline-Verhalten gemäß `REQ01` pro Feature konkretisieren.
4. Build-/Abhängigkeitswarnungen der MAUI-Lösung systematisch bereinigen.
5. Testfälle aus [Teststrategie](Teststrategie) schrittweise automatisieren.

## Arbeitsregeln

- **Kanonisch** sind die Seiten **ohne** führenden Unterstrich.
- Seiten **mit** führendem Unterstrich dienen der **Erläuterung für Lehrzwecke**.
- Neue Inhalte sollten mit klaren Bezügen zu Use Cases, Screens, Schnittstellen und Tests ergänzt werden.

# Systembeschreibung

## Systemsteckbrief

| Aspekt | Beschreibung |
|---|---|
| Name | ISD Companion |
| Paket / Kennung | `de.hshl.isd` |
| Ziel | Unterstützung von Studierenden, Lehrenden und Mitarbeitenden im Hochschulalltag |
| Umsetzungsform | plattformübergreifende App mit .NET MAUI |

## Betriebssysteme und Zielgeräte

- iOS ab Version 14
- Android ab API 21
- macOS ab Version 12
- Windows ab Version 10

### Endgeräteklassen

- Optimierung für Hochformat auf mobilen Endgeräten
- zunächst keine gesonderte Optimierung für große Desktop-Layouts oder Querformat-Spezialfälle

## Umgebungen

- **Prototyp / Entwicklung** – teilweise mit Dummydaten und Mock-Services
- **Produktivumgebung** – mit echten externen Datenquellen, soweit verfügbar

## Lokalisierung

- Deutsch
- Englisch

## Aktuelle technische Struktur

Die vorhandene Referenzimplementierung unter C#/.NET MAUI ist in mehrere Projekte getrennt:

| Projekt | Rolle |
|---|---|
| `StudyCompanion` | UI, MAUI-Shell, Screens, Navigation |
| `StudyCompanion.Ports` | fachliche und technische Schnittstellen |
| `StudyCompanion.Core` | Kernlogik |
| `StudyCompanion.Core.Mock` | Mock-Daten und Mock-Services |
| `StudyCompanion.Infra` | externe Adapter, z. B. OpenMensa |
| `StudyCompanion.Core.Tests` / `StudyCompanion.Infra.Tests` | automatisierte Tests |

## Architekturprinzipien

- Trennung von **UI**, **Ports**, **Core** und **Infra**
- externe Systeme sollen möglichst über klar definierte Services und Datenverträge eingebunden werden
- Mock-Implementierungen sollen frühe Entwicklung und Testbarkeit erleichtern

## Aktueller fachlicher Reifegrad der Referenzimplementierung

| Bereich | Einschätzung |
|---|---|
| Veranstaltungen / Kalenderexport | weitgehend prototypisch vorhanden |
| Mensa | funktional vorhanden |
| Quiz / Statistik | funktional vorhanden, Persistenz noch zu schärfen |
| Professoren | nur rudimentär vorhanden |
| Einstellungen | teilweise vorhanden und lokal persistent |

## Fremdsoftware und relevante Bibliotheken

Folgende Software oder Bibliotheken sind im Kontext der aktuellen Umsetzung besonders relevant:

- `Microsoft.Maui` / .NET MAUI
- `System.Net.Http`
- `System.Text.Json`
- `System.Net.Http.Json`
- `Plugin.Calendars` für den Export in native Gerätekalender
- OpenMensa API als externe Datenschnittstelle

## Verweise

- [Schnittstellen](Schnittstellen)
- [ADR](ADR)
- [Implementierungsabgleich](Implementierungsabgleich)
- [Teststrategie](Teststrategie)

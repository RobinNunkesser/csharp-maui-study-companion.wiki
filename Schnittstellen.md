# Interne und externe Schnittstellen

Diese Seite dokumentiert die für die App relevanten **externen Datenquellen**, **lokalen Persistenzmechanismen** und **internen Verträge**. Sie ist so aufgebaut, dass sowohl Menschen als auch Planning Agents daraus konkrete Implementierungsaufgaben ableiten können.

## Übersicht der wichtigsten Schnittstellen

| Bereich | Quelle / Ziel | Kommunikation | Format | Aktueller Stand |
|---|---|---|---|---|
| Mensadaten | `EXT01` OpenMensa | HTTPS / REST | JSON | produktiv angebunden |
| Veranstaltungsdaten | aktuell App-interne Mock-Daten | In-Process | Objekte / künftig z. B. JSON | produktive Quelle noch offen |
| Quizfragen | App-Ressourcen / statisches Repository | In-Process | Ressourcen / Objekte | statisch vorhanden |
| Professoreninfos | aktuell Stub + externer Weblink | Browser / künftig REST oder statische Datei | URL / künftig JSON | nur teilweise umgesetzt |
| Einstellungen | lokaler Gerätespeicher (`Preferences`) | lokal | primitive Werte / Bitflags | vorhanden |
| Kalenderexport | Systemkalender des Endgeräts | Plattform-API über Plugin | nativer Kalendereintrag | vorhanden |

## Externe Schnittstelle: OpenMensa

Die OpenMensa-API ist unter `https://openmensa.org/api/v2` erreichbar.

| Methode | Pfad |
|---|---|
| `GET` | `/canteens` |
| `GET` | `/canteens/:id/days` |
| `GET` | `/canteens/:canteen_id/days/:day_date/meals` |

Die API-Aufrufe bauen aufeinander auf:

1. verfügbare Mensen laden,
2. verfügbare Tage für eine Mensa bestimmen,
3. Mahlzeiten für einen konkreten Tag abrufen.

### Implementierungshinweis

In der vorhandenen MAUI-Referenzimplementierung wird OpenMensa bereits genutzt. Laut `MauiProgram.cs` wird in Produktion aktuell ein `OpenMensaGetMealsService` mit einer fest gesetzten Mensa-ID (`35`) registriert. Diese Vorbelegung ist als **V1-Prototypannahme** zu verstehen und sollte bei Bedarf konfigurierbar gemacht werden.

## Interne Verträge und technische Zuordnung

| Fachlicher Bedarf | Geplanter / vorhandener Vertrag | Aktueller Stand |
|---|---|---|
| Veranstaltungen laden | `IGetCoursesService` | vorhanden, derzeit mit Mock-Service |
| Mensa laden | `IGetMealsService` | vorhanden und produktiv nutzbar |
| Mahlzeitenmodell | `IMeal`, `IMealCollection`, `IPrice` | vorhanden |
| Fragenmodell | `IQuestion`, `IYesNoQuestion` | vorhanden |
| Professoren laden | **noch zu schärfen**, sinnvoll wäre `IGetProfessorsService` | derzeit nicht vorhanden |
| lokale Einstellungen | `Settings` über `Preferences` | vorhanden |

## Daten- und Fallbacksicht

| Bereich | Primärquelle | Fallback / V1-Verhalten | Offene Entscheidung |
|---|---|---|---|
| Veranstaltungen | noch festzulegen | Mock-Daten oder lokale Bundled-Daten | produktive Quelle definieren |
| Mensa | OpenMensa | informative Fehlermeldung; perspektivisch Caching sinnvoll | Cache-Strategie offen |
| Quiz | App-interne Fragen | offline-first nutzbar | Persistenz der Statistik offen |
| Professoren | noch festzulegen | statische Daten oder externer Weblink | Datenquelle und Datenmodell definieren |
| Einstellungen | lokale Preferences | bereits lokal persistent | ggf. Default-Strategien schärfen |

## Quellen

- OpenMensa Canteens: <https://doc.openmensa.org/api/v2/canteens/>
- OpenMensa Days: <https://doc.openmensa.org/api/v2/canteens/days/>
- OpenMensa Meals: <https://doc.openmensa.org/api/v2/canteens/meals/>
- siehe auch: [Implementierungsabgleich](Implementierungsabgleich), [Teststrategie](Teststrategie)

# SCR01 Veranstaltungen

Diese Seite beschreibt den Screen `SCR01` der App.

## Kurzprofil

| Feld | Inhalt |
|---|---|
| Zweck | Veranstaltungen des Semesters anzeigen und filtern |
| Von | Tabs |
| Nach | Tabs, ggf. Kalenderexport |
| Zugehörige Use Cases | `UC01`, `UC02` |

## Wireframe

```text
+--------------------------------------------------+
| Veranstaltungen                         [Suchen] |
|--------------------------------------------------|
| Suchfeld: Suchbegriff                            |
|--------------------------------------------------|
| 3. Semester                                      |
| Betriebssysteme VL                               |
| Hörsaal HAM 5 (Nunkesser) · Mi 10:30             |
|--------------------------------------------------|
| 7. Semester                                      |
| Advanced App Development VL                      |
| H4.3-E00-110 (Nunkesser) · Mo 08:30              |
|--------------------------------------------------|
| Kurse | Mensa | Quiz | Profs | Einstellungen     |
+--------------------------------------------------+
```

## Elemente

| Element | Anmerkung |
|---|---|
| Suchfeld | Eingabe filtert die Liste |
| Veranstaltung | Tap ermöglicht Export in Kalender |

## Textschlüssel

| Schlüssel | de | en |
|---|---|---|
| `title.courses` | Veranstaltungen | Courses |

## Verweise

- [Benutzerschnittstellendesign](Benutzerschnittstellendesign)
- [UC01 Veranstaltungsliste einsehen](UC01-Veranstaltungsliste-einsehen)
- [UC02 Veranstaltung exportieren](UC02-Veranstaltung-exportieren)

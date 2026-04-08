# SCR05 Einstellungen

Diese Seite beschreibt den Screen `SCR05` der App.

## Kurzprofil

| Feld | Inhalt |
|---|---|
| Zweck | Nutzerspezifische Einstellungen verwalten |
| Von | Tabs |
| Nach | Tabs, `SCR08`, `SCR09` |
| Zugehörige Use Cases | `UC08`, indirekt `UC03`, `UC01` |

## Beschreibung

Die Umsetzung erfolgt betriebssystemspezifisch. Bei Android kann die Darstellung als Tab erfolgen, bei iOS nach Möglichkeit in der Settings App.

Einstellmöglichkeiten für:

- Statusgruppe (korrekte Preisanzeige im Mensaplan)
- Allergen- und Zusatzstofffilter (Filterung im Mensaplan)
- Studiengang (korrekte Anzeige des Stundenplans)

## Wireframe

```text
+--------------------------------------------------+
| Einstellungen                                    |
|--------------------------------------------------|
| Statusgruppe                             >        |
|--------------------------------------------------|
| Allergene                                >        |
|--------------------------------------------------|
| Zusatzstoffe                             >        |
|--------------------------------------------------|
| Studiengang                              >        |
|--------------------------------------------------|
| Kurse | Mensa | Quiz | Profs | Einstellungen     |
+--------------------------------------------------+
```

## Elemente

| Element | Anmerkung |
|---|---|
| Statusgruppe | Ermöglicht Auswahl der Statusgruppe |
| Allergene | Öffnet `SCR08` zur Auswahl von Allergenen |
| Zusatzstoffe | Öffnet `SCR09` zur Auswahl von Zusatzstoffen |
| Studiengang | Ermöglicht Auswahl des Studiengangs |

## Textschlüssel

| Schlüssel | de | en |
|---|---|---|
| `label.status` | Statusgruppe | Status |
| `label.allergens` | Allergene | Allergens |
| `label.additives` | Zusatzstoffe | Additives |
| `label.course` | Studiengang | Course |

## Verweise

- [Benutzerschnittstellendesign](Benutzerschnittstellendesign)
- [UC08 Anwendung personalisieren](UC08-Anwendung-personalisieren)
- [SCR08 Allergene](SCR08-Allergene)
- [SCR09 Zusatzstoffe](SCR09-Zusatzstoffe)

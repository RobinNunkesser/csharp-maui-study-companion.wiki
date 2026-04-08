# SCR02 Mensaplan

Diese Seite beschreibt den Screen `SCR02` der App.

## Kurzprofil

| Feld | Inhalt |
|---|---|
| Zweck | Mensaplan des aktuellen Tages anzeigen |
| Von | Tabs |
| Nach | Tabs |
| Zugehörige Use Cases | `UC03` |

## Wireframe

```text
+--------------------------------------------------+
| Mensa                                            |
|--------------------------------------------------|
| Essen                                            |
| [Bild] Big Veggie Burger                  >      |
|        2,80 €                                    |
|--------------------------------------------------|
| Suppen                                           |
| [Bild] Kichererbsensuppe mit Nudeln       >      |
|        1,80 €                                    |
|--------------------------------------------------|
| Beilagen                                         |
| [Bild] Kartoffelgnocchi                   >      |
|        0,60 €                                    |
|--------------------------------------------------|
| Desserts                                         |
| [Bild] Schokopudding                      >      |
|        1,20 €                                    |
|--------------------------------------------------|
| Kurse | Mensa | Quiz | Profs | Einstellungen     |
+--------------------------------------------------+
```

## Fehlersituationen

| Fehlersituation | Ergebnis |
|---|---|
| Kein Netzzugang | Anzeige eines entsprechenden Alerts |

## Textschlüssel

| Schlüssel | de | en |
|---|---|---|
| `title.mensa` | Mensa | Mensa |
| `section.maindishes` | Essen | Dishes |
| `section.soups` | Suppen | Soups |
| `section.sidedishes` | Beilagen | Side Dishes |
| `section.desserts` | Desserts | Desserts |

## Verweise

- [Benutzerschnittstellendesign](Benutzerschnittstellendesign)
- [UC03 Mensaplan abrufen](UC03-Mensaplan-abrufen)
- [SCR08 Allergene](SCR08-Allergene)
- [SCR09 Zusatzstoffe](SCR09-Zusatzstoffe)

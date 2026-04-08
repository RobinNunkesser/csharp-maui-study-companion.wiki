# SCR04 Professoren

Diese Seite beschreibt den Screen `SCR04` der App.

## Kurzprofil

| Feld | Inhalt |
|---|---|
| Zweck | Liste von Professoren anzeigen und durchsuchen |
| Von | Tabs |
| Nach | Tabs, `SCR07` |
| Zugehörige Use Cases | `UC07` |

## Wireframe

```text
+--------------------------------------------------+
| Professoren                              [Suchen] |
|--------------------------------------------------|
| Prof. Dr. Bernasconi                     >        |
| Mobile Computing                                  |
|--------------------------------------------------|
| Prof. Dr. Moriarty                       >        |
| Mathematik                                        |
|--------------------------------------------------|
| ...                                              |
|--------------------------------------------------|
| Kurse | Mensa | Quiz | Profs | Einstellungen     |
+--------------------------------------------------+
```

## Elemente

| Element | Anmerkung |
|---|---|
| Suchfeld | Zeigt Professoren passend zum Suchbegriff |
| Listenelement | Öffnet Detail- oder Webansicht in `SCR07` |

## Datenquelle und V1-Verhalten

- **Aktuelle Minimalanforderung:** Name, Fachgebiet bzw. Kontext und ein weiterführender Link
- **V1 zulässig:** statische lokale Liste oder externer Weblink
- **Zielbild:** klar definierter Service bzw. eine strukturierte Datenquelle für Professoreninformationen

## Textschlüssel

| Schlüssel | de | en |
|---|---|---|
| `title.profs` | Professoren | Profs |

## Verweise

- [Benutzerschnittstellendesign](Benutzerschnittstellendesign)
- [UC07 Informationen über Professoren abrufen](UC07-Professoreninformationen-abrufen)
- [SCR07 Webanzeige](SCR07-Webanzeige)

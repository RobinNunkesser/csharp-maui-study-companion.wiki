# UC07 Informationen über Professoren abrufen

Diese Seite beschreibt den kanonischen Anwendungsfall `UC07`.

## Kurzprofil

| Feld | Inhalt |
|---|---|
| Ziel | Kontaktdaten und Informationen zu Professoren anzeigen |
| Quellen | `SH01` |
| Akteure | `AC01` |
| Vorbedingung | Keine |
| Nachbedingungen | Keine |
| Wichtige UI-Bezüge | `SCR04` Professoren |

## Standardablauf

```mermaid
flowchart TD
    Start([Start]) --> A[Professor auswählen]
    A --> B[Basisinformationen anzeigen]
    B --> Ende([Ende])
```

## Datenmodell und Datenquelle

Für die Umsetzung sollten mindestens die folgenden Felder für einen Professoreintrag verfügbar sein:

| Feld | Pflicht in V1 | Bemerkung |
|---|---|---|
| Name | ja | sichtbarer Primärtext in der Liste |
| Fachgebiet / Kontext | ja | z. B. Lehrgebiet oder Funktion |
| E-Mail | wünschenswert | unterstützt `US07-01` direkt |
| Profil-URL | ja | Fallback für weiterführende Informationen |
| Raum / Telefon | optional | kann in späteren Iterationen ergänzt werden |

### V1-Annahme

Falls keine produktive Datenquelle bereitsteht, ist in V1 eine **statische lokale Liste** oder ein **statischer externer Weblink** zulässig. Für spätere Ausbaustufen sollte eine klar definierte Datenquelle oder ein eigener Service vorgesehen werden.

## Akzeptanzkriterien

- Auf `SCR04` ist mindestens eine nachvollziehbare Liste oder ein Satz von Professoreneinträgen sichtbar.
- Ein Eintrag kann ausgewählt werden und führt zu weiterführenden Informationen auf `SCR07` oder zu einer externen Profilseite.
- In V1 muss mindestens Name plus ein weiterführender Kontakt- oder Profillink verfügbar sein.
- Die Implementierung darf zunächst statisch sein, sollte aber auf eine spätere dynamische Datenquelle vorbereitbar bleiben.

## Nutzerperspektive

### US07-01 E-Mail an Professor

Nicole hat ein Anliegen, das sie gerne per E-Mail mit Ralph besprechen möchte. Da sie die E-Mail-Adresse vorher noch nicht benutzt hat und nicht kennt, muss sie diese nachschauen. Dies macht sie über die App.

## Verweise

- [Anwendungsfaelle](Anwendungsfaelle)
- [Benutzerschnittstellendesign](Benutzerschnittstellendesign)
- [Traceability-Matrix](Traceability-Matrix)

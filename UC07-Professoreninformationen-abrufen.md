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

## Nutzerperspektive

### US07-01 E-Mail an Professor

Nicole hat ein Anliegen, das sie gerne per E-Mail mit Ralph besprechen möchte. Da sie die E-Mail-Adresse vorher noch nicht benutzt hat und nicht kennt, muss sie diese nachschauen. Dies macht sie über die App.

## Verweise

- [Anwendungsfaelle](Anwendungsfaelle)
- [Benutzerschnittstellendesign](Benutzerschnittstellendesign)
- [Traceability-Matrix](Traceability-Matrix)

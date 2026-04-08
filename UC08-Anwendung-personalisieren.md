# UC08 Anwendung personalisieren

Diese Seite beschreibt den kanonischen Anwendungsfall `UC08`.

## Kurzprofil

| Feld | Inhalt |
|---|---|
| Ziel | Personenspezifische Einstellungen erfassen und speichern |
| Quellen | `SH01` |
| Akteure | `AC01`, `AC02`, `AC03` |
| Vorbedingung | Persistente Einstellungen oder Standardwerte stehen bereit |
| Nachbedingungen | Veränderte Einstellung wird persistiert |
| Wichtige UI-Bezüge | `SCR05`, `SCR08`, `SCR09` |

## Standardablauf

```mermaid
flowchart TD
    Start([Start]) --> A[Einstellungen anzeigen]
    A --> B[Einstellung ändern]
    B --> C[Änderung speichern]
    C --> Ende([Ende])
```

## Akzeptanzkriterien

- Nutzerinnen und Nutzer können auf `SCR05` mindestens Statusgruppe, Allergene und Zusatzstoffe einstellen.
- Änderungen werden lokal gespeichert und wirken sich auf betroffene Screens aus.
- Die App bleibt auch nach Neustart in einem konsistenten Zustand mit den zuletzt gewählten Einstellungen.

## Slices

Jede Einstellung sollte in einem eigenen Slice umgesetzt werden:

- `UCS08-01` Unverträglichkeiten erfassen
- `UCS08-02` Statusgruppe einstellen

## Nutzerperspektive

### US08-01 Filterung des Essensangebots nach Kriterien

Christian hält momentan eine spezielle Diät ein. Außerdem hat er eine Unverträglichkeit. Damit nur für ihn passende Gerichte und die korrekten Preise angezeigt werden, erfasst er seine Unverträglichkeiten und seine Statusgruppe.

## Verweise

- [Anwendungsfaelle](Anwendungsfaelle)
- [Benutzerschnittstellendesign](Benutzerschnittstellendesign)
- [Traceability-Matrix](Traceability-Matrix)

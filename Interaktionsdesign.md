## Interaktionsdesign

```mermaid
stateDiagram-v2
    [*] --> SCR01

    state "Tabs" as Tabs {
        SCR01 : SCR01\nVeranstaltungen
        SCR02 : SCR02\nMensaplan
        SCR03 : SCR03\nQuiz
        SCR04 : SCR04\nProfessoren
        SCR05 : SCR05\nEinstellungen\n(OS-spezifisch)
    }

    SCR06 : SCR06\nStatistik
    SCR07 : SCR07\nWebanzeige
    SCR08 : SCR08\nAllergene
    SCR09 : SCR09\nZusatzstoffe

    SCR03 --> SCR06 : Statistics Button
    SCR04 --> SCR07 : Prof
    SCR05 --> SCR08 : Allergene
    SCR05 --> SCR09 : Zusatzstoffe
```

## Kernaussagen

- Die App ist als **tabbasierte Navigation** mit klar getrennten Hauptbereichen gedacht.
- Vertiefende Ansichten entstehen vor allem aus **Quiz**, **Professoren** und **Einstellungen** heraus.
- Einstellungen wirken quer über mehrere Funktionen hinweg und sind daher ein zentraler Knotenpunkt im Navigationsmodell.


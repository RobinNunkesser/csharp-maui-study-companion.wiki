## Domäne

```mermaid
classDiagram
    class Gericht {
        +name
        +preis
        +vegetarisch
        +vegan
        +laktosefrei
        +halal
        +kategorie
        +allergene
        +zusatzstoffe
        +bild
        +kalorienarm
        +fettarm
    }

    class Nutzer {
        +statusgruppe
        +studiengaenge
        +allergene
        +zusatzstoffe
    }

    class Quiz {
        +questions
        +statistics
    }

    class Question {
        +text
        +answer
    }

    class Statistics {
        +answeredQuestions
        +correctAnswers
    }

    class Professor {
        +email
        +vorname
        +nachname
        +telefonnummer
    }

    class Statusgruppe {
        <<enumeration>>
        Studierende
        Bedienstete
        Gaeste
    }

    class Kategorie {
        <<enumeration>>
        Essen
        Beilage
    }

    class Allergen
    class Zusatzstoff

    class Studiengang {
        +name
    }

    class Veranstaltung {
        +raum
        +zeit
        +name
        +studiengang
    }

    Gericht --> Kategorie
    Gericht --> Allergen
    Gericht --> Zusatzstoff
    Studiengang --> Veranstaltung
    Nutzer --> Statusgruppe
    Nutzer --> Allergen
    Nutzer --> Zusatzstoff
    Nutzer --> Studiengang
    Quiz --> Question
    Quiz --> Statistics
```

## Kernaussagen

- Die App verbindet drei fachliche Kernbereiche: **Veranstaltungen**, **Mensa** und **Quiz**.
- Nutzereinstellungen wie Statusgruppe, Allergene und Zusatzstoffe beeinflussen die Darstellung der Mensadaten.
- Professoreninformationen sind als eigener Domänenbereich vorgesehen, müssen aber hinsichtlich Quelle und Detailtiefe noch geschärft werden.
- Das Modell ist bewusst so gehalten, dass Mock-Daten und echte Datenquellen denselben fachlichen Verträgen folgen können.


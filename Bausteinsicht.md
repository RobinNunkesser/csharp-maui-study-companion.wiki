## Bausteinsicht

Der konkrete Aufbau ergibt sich durch die Anwendung der Hexagonalen
Architektur. Für ausgewählte Bereiche ist hier ergänzend eine
Bausteinsicht angegeben. Das integrierte Quiz kann in einer ersten
Version mit statisch hinterlegten Fragen umgesetzt werden. Die konkrete
Umsetzung sollte aber natütlich trotzdem zukünftig einfach ergänzt
werden können.

```mermaid
classDiagram
    class QuizView {
        +viewModel : QuizViewModel
    }
    class StatisticsView {
        +viewModel : QuizViewModel
    }
    class QuizViewModel {
        +questions : YesNoQuestion[]
        +answeredQuestions : int
        +correctAnswers : int
        +falseAnswers : int
        +skippedQuestions : int
    }
    class Question {
        <<interface>>
        +text : string
    }
    class YesNoQuestion {
        <<interface>>
        +answer : bool
    }
    class ConcreteYesNoQuestion {
        +text : string
        +answer : bool
    }

    QuizView o-- QuizViewModel
    StatisticsView o-- QuizViewModel
    QuizView -- StatisticsView
    QuizViewModel --> ConcreteYesNoQuestion
    Question <|-- YesNoQuestion
    YesNoQuestion <|-- ConcreteYesNoQuestion
```

### Kernaussagen zum Quiz-Baustein

- Quiz und Statistik teilen sich ein gemeinsames ViewModel.
- Die Fragearten sind über Interfaces abstrahiert und damit grundsätzlich erweiterbar.
- Für V1 genügt ein statischer Fragenbestand; spätere Iterationen können auf eine andere Quelle umsteigen.

Die Anzeige von Mensaessen hängt von externen Daten ab, hier sind wir
also auf jeden Fall davon abhängig, ein Repository zu nutzen.

```mermaid
classDiagram
    class DataSource {
        <<interface>>
        +Retrieve(id)
        +RetrieveAll()
    }
    class MealRepository {
        +Retrieve(id)
        +RetrieveAll()
    }
    class MensaView {
        +viewModel : MensaViewModel
    }
    class MensaViewModel {
        +mainDishes : Meal[]
        +soups : Meal[]
        +sideDishes : Meal[]
        +desserts : Meal[]
    }
    class Meal {
        +date : Date
        +name : String
        +price : Price
        +allergens : Allergens
        +additives : Additives
        +category : Category
        +image : URL
    }
    class Price {
        +students : double
        +employees : double
        +others : double
    }
    class Category {
        <<enumeration>>
        none
        dish
        sidedish
        dessert
        soup
    }
    class Allergens {
        <<enumeration>>
        None
        Gluten
        Shellfish
        Eggs
        Fish
        Peanuts
        Soy
        Milk
        Nuts
        Celery
        Mustard
        Sesame
        Sulfur
        Lupine
        Mollusk
    }
    class Additives {
        <<enumeration>>
        None
        FoodColoring
        Preservatives
        Antioxidants
        FlavorEnhancer
        Phosphate
        Sweetener
        Caffeinated
        Quinine
    }

    MensaView o-- MensaViewModel
    MealRepository --> Meal
    MensaViewModel --> MealRepository
    MensaViewModel --> Meal
    DataSource <|-- MealRepository
    Meal --> Category
    Meal --> Allergens
    Meal --> Additives
    Meal --> Price
```

### Kernaussagen zum Mensa-Baustein

- Der Mensabereich ist explizit auf eine austauschbare Datenquelle ausgelegt.
- Filterung und Preisdarstellung hängen sowohl vom Gericht als auch von Nutzereinstellungen ab.
- Diese Struktur ist gut für Mock- und Produktivimplementierungen geeignet, solange die Verträge stabil bleiben.


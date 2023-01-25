## Benutzerschnittstellendesign

### SCR01 Veranstaltungen (Von: Tabs, Nach: Tabs)

Darstellung des Veranstaltungen des Semesters gruppiert nach regulär
geplantem Semester.

<img src="images/uml/scr1.svg" style="width:40.0%" />

| Element       | Anmerkung                         |
|---------------|-----------------------------------|
| Suchfeld      | Eingabe filtert die Liste         |
| Veranstaltung | Tap ermöglicht Export in Kalender |

| Schlüssel     | de              | en      |
|---------------|-----------------|---------|
| title.courses | Veranstaltungen | Courses |

### SCR02 Mensaplan (Von: Tabs, Nach: Tabs)

Darstellung des Mensaplans des aktuellen Tages. Links kann ein Bild des
Essens integriert werden, rechts Piktogramme z.B. für vegetarisch,
vegan, halal, etc. 

<img src="images/uml/scr2.svg" style="width:40.0%" />

| Fehlersituation | Ergebnis                            |
|-----------------|-------------------------------------|
| Kein Netzzugang | Anzeige eines entsprechenden Alerts |

| Schlüssel          | de       | en          |
|--------------------|----------|-------------|
| title.mensa        | Mensa    | Mensa       |
| section.maindishes | Essen    | Dishes      |
| section.soups      | Suppen   | Soups       |
| section.sidedishes | Beilagen | Side Dishes |
| section.desserts   | Desserts | Desserts    |

### SCR03 Quiz (Von: Tabs, Nach: Tabs, SCR06)

Zentrale Darstellung der aktuellen Quizfrage. Möglichkeit zur
Beantwortung, zum Überspringen oder zum Statistikaufruf.

<img src="images/uml/scr3.svg" style="width:40.0%" />

| Element             | Anmerkung                              |
|---------------------|----------------------------------------|
| „i”-Button          | Tap wechselt zu SCR06                  |
| Falsch/Wahr-Button  | Dient der Beantwortung einer Quizfrage |
| Überspringen-Button | Dient dem Überspringen einer Quizfrage |

| Schlüssel           | de           | en    |
|---------------------|--------------|-------|
| button.answer.false | Falsch       | Wrong |
| button.answer.true  | Wahr         | Right |
| button.answer.skip  | Überspringen | Skip  |

### SCR04 Professoren (Von: Tabs, Nach: Tabs, SCR07)

Anzeige einer Liste von Professoren.

<img src="images/uml/scr4.svg" style="width:40.0%" />

| Element       | Anmerkung                                                                    |
|---------------|------------------------------------------------------------------------------|
| Suchfeld      | Zeigt Professoren, die auf den Suchbegriff passen. Ein Tap wechselt zu SCR07 |
| Listenelement | Öfnet Webseite in SCR07                                                      |

| Schlüssel   | de          | en    |
|-------------|-------------|-------|
| title.profs | Professoren | Profs |

### SCR05 Einstellungen (Von: Tabs, Nach: Tabs, SCR08, SCR09)

Nutzerspezifische Einstellungen. Die Umsetzung erfolgt
betriebssystemspezifisch. Bei Android als Tab, bei iOS nach Möglichkeit
in der Settings App. Einstellmöglichkeiten für

-   Statusgruppe (für die korrekte Preisanzeige im Mensaplan)
-   Allergen- und Zusatzstofffilter (für eine Filterung im Mensaplan)
-   Studiengang (für die korrekte Anzeige des Stundenplans)

Die konkreten Einstellmöglichkeiten hängen von der Hochschule ab, für
die die App erstellt wird.

<img src="images/uml/scr5.svg" style="width:40.0%" />

| Element      | Anmerkung                                           |
|--------------|-----------------------------------------------------|
| Statusgruppe | Ermöglicht auf SCR05 eine Auswahl der Statusgruppe  |
| Allergene    | Ermöglicht auf SCR08 eine Auswahl von Allergenen    |
| Zusatzstoffe | Ermöglicht auf SCR09 eine Auswahl von Zusatzstoffen |
| Studiengang  | Ermöglicht auf SCR05 eine Auswahl des Studiengangs  |

| Schlüssel       | de           | en        |
|-----------------|--------------|-----------|
| label.status    | Statusgruppe | Status    |
| label.allergens | Allergene    | Allergens |
| label.additives | Zusatzstoffe | Additives |
| label.course    | Studiengang  | Course    |

### SCR06 Statistik (Von: SCR03, Nach: Tabs)

Darstellung von Statistiken.

<img src="images/uml/scr6.svg" style="width:40.0%" />

| Schlüssel     | de                  | en                 |
|---------------|---------------------|--------------------|
| label.sum     | Bearbeitete Fragen  | Total Questions    |
| label.correct | Richtig beantwortet | Answered correctly |
| label.wrong   | Falsch beantwortet  | Answered wronh     |
| label.skipped | Übersprungen        | Skipped            |

### SCR07 Webanzeige (Von: SCR04, Nach: Tabs)

Einfache vollflächige Anzeige von Webseiten

### SCR08/SCR09 Allergene / Zusatzstoffe (Von: SCR05, Nach: Tabs)

Konkreter Inhalt abhängig von der Mensaschnittstelle.

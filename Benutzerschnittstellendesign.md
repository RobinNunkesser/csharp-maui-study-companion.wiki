## Benutzerschnittstellendesign

Die folgenden Mockups sind bewusst als **textuelle Low-Fidelity-Wireframes** direkt im Markdown gepflegt. Dadurch bleiben sie für GitHub Wikis gut lesbar, diffbar und ohne zusätzliche Render-Werkzeuge bearbeitbar.

### SCR01 Veranstaltungen (Von: Tabs, Nach: Tabs)

Darstellung des Veranstaltungen des Semesters gruppiert nach regulär
geplantem Semester.

```text
+--------------------------------------------------+
| Veranstaltungen                         [Suchen] |
|--------------------------------------------------|
| Suchfeld: Suchbegriff                            |
|--------------------------------------------------|
| 3. Semester                                      |
| Betriebssysteme VL                               |
| Hörsaal HAM 5 (Nunkesser) · Mi 10:30             |
|--------------------------------------------------|
| 7. Semester                                      |
| Advanced App Development VL                      |
| H4.3-E00-110 (Nunkesser) · Mo 08:30              |
|--------------------------------------------------|
| Kurse | Mensa | Quiz | Profs | Einstellungen     |
+--------------------------------------------------+
```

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

```text
+--------------------------------------------------+
| Quiz                                       [i]   |
|--------------------------------------------------|
|                                                  |
|                  Fragetext                        |
|                                                  |
|                                                  |
| [Falsch]                          [Wahr]          |
| [Überspringen]                                     |
|--------------------------------------------------|
| Kurse | Mensa | Quiz | Profs | Einstellungen     |
+--------------------------------------------------+
```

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

```text
+--------------------------------------------------+
| < Zurück  Statistik                              |
|--------------------------------------------------|
| Bearbeitete Fragen                    10          |
|--------------------------------------------------|
| Richtig beantwortet                    7          |
|--------------------------------------------------|
| Falsch beantwortet                     1          |
|--------------------------------------------------|
| Übersprungen                           2          |
|--------------------------------------------------|
| Kurse | Mensa | Quiz | Profs | Einstellungen     |
+--------------------------------------------------+
```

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

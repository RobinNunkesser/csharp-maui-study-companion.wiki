# Dokumentationskonventionen

Diese Konventionen sorgen dafür, dass das Wiki sowohl für **Menschen** als auch für **Planning Agents** gut nutzbar bleibt.

## 1. Kanonische und erläuternde Seiten trennen

- Seiten **ohne** führenden Unterstrich sind die **kanonische Projektdokumentation**.
- Seiten **mit** führendem Unterstrich (`_*.md`) dienen der **Erläuterung, Didaktik und Vorlage**.
- Bei Widersprüchen gilt immer die **kanonische** Seite.

## 2. Stabile Bezeichner verwenden

- Use Cases: `UC01` bis `UC08`
- Screens: `SCR01` bis `SCR09`
- Akteure, Quellen und weitere Referenzen sollten konsistent weiterverwendet werden.
- Neue Anforderungen sollten möglichst als `REQ-*` ergänzt werden.

## 3. Empfohlene Mindeststruktur für neue Seiten

Jede neue oder stark überarbeitete Seite sollte diese Bausteine enthalten:

1. **Zweck / Kurzfassung**
2. **Bezug zu anderen Artefakten**
3. **Kerninhalt**
4. **Offene Fragen / Annahmen**
5. **Nächste relevante Verweise**

## 4. Diagramme nie ohne Text stehen lassen

Zu jedem Diagramm sollten zusätzlich 3–7 Bullet Points erläutern:

- was gezeigt wird,
- welche Kernaussagen daraus folgen,
- und welche Entscheidungen oder Anforderungen daran hängen.

## 5. Mermaid bevorzugen

- Neue Diagramme sollten nach Möglichkeit direkt als `mermaid`-Block im Markdown gepflegt werden.
- Bereits vorhandene PlantUML-basierte SVGs sollten schrittweise ersetzt werden, sofern die Diagrammart mit Mermaid sinnvoll abbildbar ist.
- Komplexe Screen-Mockups oder stark layoutgetriebene Darstellungen dürfen weiterhin als Bild eingebunden bleiben.

## 6. Mockups für GitHub Wikis

Für Mockups und Wireframes sind diese Formate besonders geeignet:

- **Excalidraw** mit Export nach `SVG` für einfache, kollaborative Low-Fidelity-Mockups
- **diagrams.net / draw.io** mit versionierbarem Export nach `SVG`
- **Figma** oder **Penpot** mit Export nach `SVG` oder `PNG` für detailliertere UI-Entwürfe
- **Markdown + Tabellen** für sehr einfache textuelle Screen-Skizzen

Empfehlung für dieses Wiki:

- Ablauf-, Kontext- und Strukturdiagramme: **Mermaid**
- Screen-Mockups: **SVG-Export** aus einem Wireframing-Tool

## 7. Rückverfolgbarkeit pflegen

- Änderungen an Use Cases, Screens oder Architektur sollten in der [Traceability-Matrix](Traceability-Matrix) nachvollziehbar sein.
- Größere Entscheidungen sollten zusätzlich als ADR dokumentiert werden.

## 8. Nutzung als Lehrvorlage

- Vor einer Abgabe müssen projektspezifisch **alle Beispielinhalte ersetzt** werden.
- Die Seitenstruktur darf übernommen werden; Inhalte und Entscheidungen müssen **neu und passend zum eigenen Projekt** formuliert werden.
- Für die Übernahme in ein neues Projekt sollten insbesondere [Anleitung](Anleitung) und [Abgabecheckliste](Abgabecheckliste) verwendet werden.

## 9. Schreib- und Linkkonventionen

- Seiten- und Linktitel möglichst konsistent halten.
- Einen fachlichen Begriff möglichst nur in **einer** kanonischen Bezeichnung führen.
- Bei Änderungen bestehende IDs und Überschriften möglichst stabil halten, damit Verweise nicht brechen.

## Beispiel-Template

```md
# Titel des Artefakts

## Zweck / Kurzfassung
2–5 Sätze zur Einordnung.

## Bezug zu anderen Artefakten
- Use Cases:
- Screens:
- Schnittstellen / ADRs:

## Kerninhalt
...

## Offene Fragen / Annahmen
- ...
```

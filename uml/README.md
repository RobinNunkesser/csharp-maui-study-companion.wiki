# Diagrammquellen

Dieses Verzeichnis enthält die Diagrammquellen des Wikis in aufgeräumter Form.

## Struktur

- `mermaid/` — bevorzugte, aktiv gepflegte Diagrammquellen für GitHub Wiki und Markdown
- `legacy-plantuml/` — archivierte PlantUML-Quellen für bereits ersetzte Diagramme
- `scr*.pu` — verbleibende Low-Fidelity-Screen-Wireframes für UI-Mockups

## Pflegehinweise

- Für neue Architektur-, Kontext- und Ablaufdiagramme sollte **Mermaid** verwendet werden.
- Für Screen-Mockups sind **SVG-Exporte** aus einem geeigneten Wireframing-Tool meist besser geeignet als Mermaid.
- Geeignete Tools für GitHub Wikis sind insbesondere **Excalidraw**, **diagrams.net / draw.io**, **Figma** und **Penpot**.
- Die im Markdown eingebetteten Mermaid-Blöcke gelten als kanonische Quelle; die `.mmd`-Dateien erleichtern Wiederverwendung und Pflege.

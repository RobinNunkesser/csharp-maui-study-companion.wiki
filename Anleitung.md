# Anleitung zur Nutzung als Vorlage

Diese Seite richtet sich an Studierende, die dieses Wiki **nicht inhaltlich übernehmen**, sondern als **Struktur- und Qualitätsvorlage** für ein anderes Projekt verwenden.

## Ziel der Vorlage

Die Vorlage soll helfen,

- ein Projekt systematisch zu strukturieren,
- fachliche und technische Inhalte sauber zu trennen,
- Entscheidungen nachvollziehbar zu dokumentieren,
- und eine Grundlage zu schaffen, mit der sowohl Menschen als auch Planning Agents arbeiten können.

## Was übernommen werden soll

Übernommen werden sollen vor allem:

- die **Struktur des Wikis**,
- die **Seitentypen** (`UC`, `SCR`, `ADR`, `REQ`, Backlog, Roadmap),
- die **Dokumentationskonventionen**,
- sowie die Idee von **Rückverfolgbarkeit** und **klaren IDs**.

Direkt nutzbare Blanko-Seiten findest Du unter [Vorlagen](Vorlagen).

## Was zwingend ersetzt werden muss

Die folgenden Inhalte sind **Beispielinhalt** und dürfen bei einem eigenen Projekt nicht unverändert stehen bleiben:

- Projektname und App-Bezeichnung
- Personas, Akteure und Fachdomäne
- konkrete Funktionen wie Mensa, Quiz oder Professorenliste
- Verweise auf HSHL, Robin Nunkesser oder die Beispielumsetzung
- Beispiel-Wireframes, Diagramme und Datenquellen

## Empfohlenes Vorgehen in 7 Schritten

1. **Projekt neu benennen**
   - `Home.md`, Vision, Systembeschreibung und Glossar auf das eigene Projekt umstellen.

2. **Scope festlegen**
   - Zielgruppen, Kernprobleme, Randbedingungen und fachlichen Kontext klären.

3. **Use Cases und Screens definieren**
   - zunächst die wichtigsten 3–6 Hauptfälle beschreiben,
   - dann passende Screens und Abläufe ergänzen.

4. **Architektur und Schnittstellen dokumentieren**
   - nur das beschreiben, was für das eigene Projekt wirklich relevant ist.

5. **Entscheidungen und offene Fragen festhalten**
   - wichtige Abwägungen als `ADR` dokumentieren,
   - Unklarheiten nicht verstecken, sondern explizit notieren.

6. **Planungs- und Testseiten ergänzen**
   - Backlog, Roadmap, Teststrategie und Implementierungsabgleich nutzen.

7. **Vor Abgabe bereinigen**
   - Beispielinhalte entfernen,
   - tote Links prüfen,
   - und mit der [Abgabecheckliste](Abgabecheckliste) gegenlesen.

## Minimalumfang für ein eigenes Projektwiki

Mindestens sinnvoll sind:

- [Projektvision](Projektvision)
- [Personas](Personas) oder Zielgruppenbeschreibung
- [Kontext](Kontext)
- [Domaene](Domaene)
- [Anwendungsfaelle](Anwendungsfaelle)
- [Qualitaetsanforderungen](Qualitaetsanforderungen)
- [Systembeschreibung](Systembeschreibung)
- [Schnittstellen](Schnittstellen)
- [Benutzerschnittstellendesign](Benutzerschnittstellendesign)
- [ADR](ADR)
- [Backlog](Backlog)
- [Roadmap](Roadmap)

## Häufige Fehler bei der Übernahme

- Beispielinhalte werden nur oberflächlich umbenannt, aber nicht fachlich ersetzt.
- Use Cases bleiben zu allgemein und ohne Akzeptanzkriterien.
- Screens werden beschrieben, aber nicht mit Use Cases verknüpft.
- Schnittstellen oder Datenquellen bleiben unklar.
- Entscheidungen werden implizit getroffen, aber nicht dokumentiert.
- Das Wiki enthält Widersprüche zwischen Vision, Use Cases und Umsetzung.

## Für die Bereitstellung durch Dozierende

Für die Verteilung an Studierende kann ein Bereitstellungsskript verwendet werden, das die Wiki-Vorlage in ein Team-Wiki kopiert und direkt committed.

Das aktuell verwendete Skript `clonewikigithub.sh` wurde so verbessert, dass es:

- robuster auf fehlende Eingaben reagiert,
- das Template-Verzeichnis prüft,
- vorhandene Git-Metadaten sicher erhält,
- mit `git add -A` vollständig staged,
- und den aktuellen Branch sauber pusht.

Wichtige Konfigurationsvariablen sind:

- `BASE_DIR` – Zielverzeichnis der bereitgestellten Wikis
- `TEMPLATE_DIR` – Pfad zur Wiki-Vorlage
- `REPO_OWNER` – GitHub-Owner der Wiki-Repositories
- `REPO_PREFIX` – Präfix der Team-Repositories

## Faustregel

> Die **Struktur** darf übernommen werden — der **Inhalt** muss projektspezifisch neu gedacht und neu formuliert werden.

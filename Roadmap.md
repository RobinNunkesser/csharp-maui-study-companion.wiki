# Roadmap

Diese Roadmap übersetzt die Projektdokumentation in eine grobe Umsetzungsreihenfolge und berücksichtigt den aktuellen Stand der vorhandenen C#-MAUI-Implementierung.

## Phase 1 – Fundament und Prototyp

**Ziel:** tragfähige Basis für die Kernfunktionen schaffen.

- Grundstruktur der App und Tab-Navigation aufsetzen
- Architektur gemäß `ADR01` und `ADR02` anlegen
- erste Mock-Daten und Basisscreens bereitstellen
- lokale Persistenz für Einstellungen vorsehen

## Phase 2 – Kernfunktionen stabilisieren

**Ziel:** wichtigsten Alltagsnutzen verlässlich nutzbar machen.

- `UC01` Veranstaltungsliste einsehen
- `UC02` Veranstaltung exportieren
- `UC03` Mensaplan abrufen
- `UC08` Anwendung personalisieren
- Fallback-Strategien für externe Datenquellen konkretisieren

## Phase 3 – Inhalte vervollständigen

**Ziel:** Mehrwert über die Basisfunktionen hinaus schaffen.

- `UC04` Quizfrage ansehen
- `UC05` Quizfrage beantworten
- `UC06` Statistik ansehen
- `UC07` Informationen über Professoren abrufen
- offene Datenquellen- und Persistenzentscheidungen abschließen

## Phase 4 – Qualität, Tests und Härtung

**Ziel:** Nutzbarkeit, Robustheit und Konsistenz verbessern.

- Qualitätsanforderungen aus [Qualitaetsanforderungen](Qualitaetsanforderungen) konkret nachweisen
- Testfälle aus [Teststrategie](Teststrategie) automatisieren und manuell ergänzen
- offene Entscheidungen als [ADR](ADR) fortschreiben
- Rückverfolgbarkeit in der [Traceability-Matrix](Traceability-Matrix) pflegen

## Phase 5 – Plattformreife und Produktnähe

**Ziel:** die bestehende MAUI-Lösung robuster und release-näher machen.

- Build- und SDK-Konflikte bereinigen
- Sicherheits- und Dependency-Warnungen reduzieren
- produktive Datenquellen statt Mock-/Stub-Verhalten integrieren
- Implementierungsstand regelmäßig mit [Implementierungsabgleich](Implementierungsabgleich) abgleichen

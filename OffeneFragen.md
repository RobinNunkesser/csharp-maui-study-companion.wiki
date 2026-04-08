# Offene Fragen

Diese Seite sammelt Punkte, die für weitere Planung, Klärung oder Entscheidung relevant sind.

## Fachliche Fragen

- Welche Detailfilter für Mensagerichte sollen in der ersten Version verpflichtend unterstützt werden?
- Soll der Stundenplan nur gelesen oder auch aktiv personalisiert werden können?
- Welche Professoreninformationen sind zwingend erforderlich (z. B. E-Mail, Raum, Sprechzeiten)?
- Soll die Quizstatistik nur pro Session gelten oder dauerhaft über App-Neustarts hinweg erhalten bleiben?

## Technische Fragen

- Welche externen Datenquellen stehen dauerhaft und stabil zur Verfügung?
- Wie wird mit Ausfällen externer Systeme im Sinne von `REQ01` konkret umgegangen?
- Welche Teile der Anwendung sollen offline oder mit Fallback-Daten weiter funktionieren?
- Sollen Veranstaltungs- und Professorendaten in V1 aus einer statischen Datei, einem Webservice oder einem separaten Backend kommen?
- Welche Plattformen haben in der ersten releasefähigen Version tatsächlich Priorität, falls Build- oder SDK-Konflikte auftreten?

## UX-Fragen

- Welche Plattformunterschiede müssen für `REQ02` bewusst berücksichtigt werden?
- Welche Standardwerte erleichtern den Ersteinstieg für neue Studierende?

## Pflegehinweis

Sobald eine Frage entschieden ist, sollte sie entweder:

- in eine kanonische Seite übernommen,
- im [ADR](ADR) dokumentiert,
- oder aus dieser Liste entfernt werden.

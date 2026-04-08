# Architekturentscheidungen (ADR)

Diese Seite dokumentiert die wichtigsten **Entwurfsentscheidungen** der App in stabiler, referenzierbarer Form.

## Überblick

| ID | Titel | Status | Kurzfassung |
|---|---|---|---|
| `ADR01` | Verzicht auf eigenes Backend | Akzeptiert | Erste Version nutzt ausschließlich bereits vorhandene externe Datenquellen |
| `ADR02` | Nutzung der Hexagonalen Architektur | Akzeptiert | fachliche und technische Entkopplung über Ports und Adapter |
| `ADR03` | Essensfilter in Einstellungen | Akzeptiert | dauerhafte Mensa-Filter werden zentral in den Einstellungen gepflegt |
| `ADR04` | Veranstaltungslisten nach Semester | Abgelöst | frühere Anzeigevariante wurde durch `ADR05` ersetzt |
| `ADR05` | Alle Veranstaltungen des Studiengangs werden angezeigt | Akzeptiert | Anzeige aller Veranstaltungen plus Filterfunktion |

## ADR01 Verzicht auf eigenes Backend

**Status:** Akzeptiert  
**Bezug:** Architektur, externe Datenquellen

### Kontext

Es ist möglich die App mit oder ohne eigenes Backend umzusetzen.

### Entscheidung

In der ersten Version der App wird auf ein eigenes Backend verzichtet.

### Konsequenzen

Ein Verzicht auf ein eigenes Backend bedeutet, dass nur die Daten dynamisch geladen werden können, die bereits in externen Backends bereit stehen. Für andere Datenaktualisierungen ist ein Update der App nötig.

## ADR02 Nutzung der Hexagonalen Architektur

**Status:** Akzeptiert  
**Bezug:** Gesamtarchitektur

### Kontext

Das Projekt soll in möglichst sauberer Arbeitsteilung umgesetzt werden. Perspektivisch können verschiedene Backendtechnologien in verschiedenen Umgebungen zum Einsatz kommen.

### Entscheidung

Als Makroarchitektur des Projekts wird die Hexagonale Architektur eingesetzt.

### Konsequenzen

Die saubere Entkopplung über Ports und Adapter erleichtert die Zusammenarbeit.

## ADR03 Essensfilter in Einstellungen

**Status:** Akzeptiert  
**Bezug:** `UC03`, `UC08`

### Kontext

Das Essensangebot der Mensa muss an sinnvoller Stelle nach Allergenen und Zusatzstoffen gefiltert werden können.

### Entscheidung

Die Filter für Mensagerichte werden in den Einstellungen vorgenommen. Im Normalfall sind Allergien und der Wunsch nach dem Ausschluss von Zusatzstoffen dauerhafte Filter. Daher sind sie in den Einstellungen am besten aufgehoben.

### Konsequenzen

Auch bei jedem Neustart der App sind die Filtereinstellungen aktiv.

## ADR04 Veranstaltungslisten nach Semester

**Status:** Abgelöst  
**Bezug:** `UC01`

### Kontext

Über die App lassen sich Veranstaltungslisten für das Studium einsehen.

### Entscheidung

Es wird jeweils die Veranstaltungsliste für das in den Einstellungen gewählte Semester angezeigt.

### Konsequenzen

Studierende, die nicht mehr im „Plan” sind, müssen ggfs. häufiger in den Einstellungen das Semester wechseln.

## ADR05 Alle Veranstaltungen des Studiengangs werden angezeigt

**Status:** Akzeptiert  
**Bezug:** `UC01`

### Kontext

Über die App lassen sich Veranstaltungslisten für das Studium einsehen.

### Entscheidung

Es werden alle Veranstaltungen des Studiengangs angezeigt. Zur einfachen Bedienung wird eine Filterfunktion bereitgestellt.

### Konsequenzen

Es werden mehr Veranstaltungen angezeigt als für das aktuelle Semester nötig. Durch Filter lassen sich effizient die nötigen Veranstaltungen finden.

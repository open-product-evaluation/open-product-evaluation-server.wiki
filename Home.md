# Open Product Evaluation Architektur

Dieses Wiki beschreibt die Architektur, Datenstrukturen und Schnittstellen des `open-product-evaluation-server`. Zu Beginn werden die Anforderungen an die Architektur und Schnittstellen formuliert und im Anschluss die dafür notwendige Datenstruktur beschrieben. Zuletzt wird die Datenstruktur für GraphQL beschrieben und welche Querys, Mutations und Subscriptions notwendig sind.

## Anforderungen

Für die Architektur wurden die folgenden Anforderungen formuliert:

* Die einzelnen Systemkomponenten sollen möglichst entkoppelt Arbeiten.
* Das System muss lokal arbeiten, als auch über das Internet erreichbar sein.
* Das System soll die Bewertung von Projektarbeiten anhand verschiedener Methoden ermöglichen.
* Das System soll auf verschiedenen Endgeräten verfügbar sein.
* Das System soll eine große Menge von Eingabegeräten unterstützen.

## Architektur

Zur Umsetzung des `open-product-evaluation-server` wurde die folgende Architektur entwickelt:

![Architektur](Architektur.png)

### Hardware
Mit dem Begriff "Hardware" ist zusätzliche Hardware gemeint, welche zusammen mit dem Device genutzt werden kann (z. B. Like-Button, Schieberegler, ...). Die Hardware schickt ihre Informationen an das Device über die Hardwareabhängige Verbindung an das Device.

### Device
Das Device ist ein externes Gerät, das zwischen Hardware und Backend vermittelt oder auch für sich allein stehen kann. Beispiele dafür sind Smartphones oder ein Raspberry Pi. An dieser Stelle werden die Signale der Hardware interpretiert und als Nachrichten über eine Socketverbindung an das Backend weitergeleitet. Außerdem nimmt das Device Nachrichten über die gleiche Verbindung vom Backend entgegen und kümmert sich um dessen Interpretation und ggf. deren Darstellung. Über GraphQL registriert sich das Device mit dem Backend um die Informationen für die Socketverbindung zu erhalten.

### Clientview
Die Clientview übernimmt die Darstellung der Umfrage oder digitalen Eingabemöglichkeiten (Beispiel: Virtueller Like-Button). Dieser Teil wird durch die Frontend-Teams implementiert und von dem Controller gesteuert. Die Clientview kann über eine Socketverbindung zum Backend Live-Updates zu Änderungen der Datensätze erhalten. Diese werden durch Subscriptions mittels GraphQL umgesetzt. 

### Controller
Der Controller registriert sich über GraphQL mit dem Backend und stellt eine Instanz einer Umfrage dar. An dieser Stelle wird auch die Verwaltung des Zustandes des Frontends übernommen. Die Daten der Umfrage werden über GraphQL abgerufen. Die Ergebnisse der Umfrage werden gesammelt und dann ebenfalls über GraphQL aktualisiert. Mit Hilfe der Socketverbindung kann das Frontend auf Ereignisse reagieren, wie z. B. einen Verbindungsabbruch von einem der Devices.

### Backend
Das Backend übernimmt die Verwaltung der registrierten Controller und Devices. Zusätzlich kümmert es sich um die Datenhaltung, Weiterleitung der Nachrichten zwischen Devices und Controllern, sowie einen Großteil der Anwendungslogik (Beispiel: Welche Devices gehören zu welchem Controller und welches Devices darf sich überhaupt zu welchem Controller verbinden?).

### Adminview
Die Adminview stellt eine Frontend-Implementierung des Backends dar. Hier können die Einstellungen für das Backend über den Browser durchgeführt werden. Mögliche Beispiele dafür sind die Verwaltung und Zuordnung von Controllern oder das Erstellen einer Umfrage. Das Adminview wird durch das Backend-Team implementiert.

#### Visualisation
Die Visualisation stellt ein Dashboard zur Interpretation der Daten dar. Diese Ansicht wird durch das Backend-Team implementiert.
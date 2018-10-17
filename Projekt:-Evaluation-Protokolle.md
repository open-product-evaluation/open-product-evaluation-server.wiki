# Projekt Verwertung

## Allgemein
* Benennung der Entitäten (Context, Devices, …)
* Bugfixes
* Nutzung von getrennten Repositories im neuen Semester?
* Getrennte Schnittstellen für User und Devices?
* Sicherheitsfaktoren
* Deployment
* Datenschutz
* Sprache: Englisch / Lokalisierung 
* Diskussion und Überarbeitung des Dokumentationsprozesses
* Keine persönliche Kommunikation mit anderen Teams, nur Issues
* Linter Regeln diskutieren
* Diskussion: Entfernen von Devices

## Backend
* Bilder getrennt von Entitäten löschen können
* Owner über E-mail zu Device oder Context hinzufügen (Diskussion: Datenschutz?)
* Evaluation der Sichtbarkeit von Contexts und Devices (beispielsweise bei Visualisierung)
* Registrierung von Devices (möglicherweise 2 Typen von Devices, kurz und langfristig)
* Automatische Verarbeitung von Files und Co (Cleaning)
* Diskussion Datenbank (Vertiefung)
* Dateimanagement (Checksum, Maximale Uploadgröße, Imagetypen, Thumbnails, Responsive Images)
* Timestamps bei Antworten für die Visualisierung
* CORS Einstellungen ausarbeiten
* Endpunkte / Deployment für Webclients und das Adminview diskutieren (Wo und wie?)
* Diskussion von externen Daten über den static Ordner (aktuell werden alle Dateien darüber ausgeliefert)
* Welche Dateien werden werden wie mit JWT geschützt?
* Tests vervollständigen, weitere Testarten
* Berechnung von Visualisierung im Backend
* Iteration des Hashing / ID Store
* Trennung der Survey und Context States, Survey: aktiv/inaktiv, Context: private/public
* Sinnvolle Seeds
* Diskussion und Iteration: Implementierung weiterer Loginverfahren
* Löschen von Votes (es sollte eine intelligentere Lösung geben als schlichtes Löschen)
* Evaluation der Shared States
* Evaluation der zusätzlichen Bilder bei Umfragen
* updateSurvey gibt bei isPublic „true“ oder „false“ zurück (String)
* Iteration: Benennung der Mutationen, zusätzliche Mutationen für bestimmte Änderungen (addUserToDevice, …)

## Frontend
* Filtern und Sortieren von Daten
* Pagination
* Durchsuchen von Datensätzen und nicht nur Namen
* Überarbeitung der Visualisierung
* History / Timeline für Devices und Context bei Survey
* Exportfunktion (PDF, CSV)
* Import von Daten (eher optional)
* Gebrauchstauglichkeit (Löschen von votes bei Questionupdate, Form Validation)
* (Global suche)
* Responsive images
* Rechteinformationen bei Anmeldung erhalten um nur die zugelassenen Daten zu erhalten
* Tests
* Cross Browser Testing
* Anleitung / Weitere Informationen auf der Login Seite
* UI Design
* Subscriptions im Admin UI (Ergebnisse und Contextdaten)
* Copy-to-Clipboard-Funktion bei Surveys und Contexts
* User bei Umfragen und Kontexten anzeigen
* Tags bei Images bearbeiten
# Projektverwertung

## Allgemein
* **Benennung der Entitäten (Domain, Clients, …)**
* _Bugfixes_
* **Nutzung von getrennten Repositories im neuen Semester?**
* **Getrennte Schnittstellen für User und Clients?**
* Sicherheitsfaktoren
* Deployment
* Datenschutz
* _Sprache: Englisch / Lokalisierung_
* Diskussion und Überarbeitung des Dokumentationsprozesses
* _Keine persönliche Kommunikation mit anderen Teams, nur Issues_
* Linter Regeln diskutieren
* **Diskussion: Entfernen von Devices**

## Backend
* _Bilder getrennt von Entitäten löschen können_
* _Owner über E-mail zu Client oder Domain hinzufügen_
* Evaluation der Sichtbarkeit von Domains und Clients (beispielsweise bei Visualisierung)
  * Zusammenfassen der Votes von flüchtigen Clients
  * Bei flüchtigen Clients wird keine ClientID gespeichert / geteilte ID (null)
  * Clients können alle öffentlichen Domains sehen
  * User können nur die eigenen Domänen sehen, sowie alle Clients der Domains
  * Als nicht Admin User sieht man nur die eigenen Clients in der Clientübersicht
* Registrierung von Clients (möglicherweise 2 Typen Clients Devices, kurz und langfristig)
  * Anmeldung kurzfristige Clients:
    * Geben bei Registrierung die ID der Domain an, Client hat keinen Namen 
    * Werden nach gelöscht, wenn der Answer Cache geleert wird
  * Anmeldung langfristige Clients:
    * Werden über den Adminview erstellt (mit Namen)
    * Wir kopieren AppleTV (mit Codezugriff)
    * Muss sich mit dem Code anmelden
    * Wird durch User über den Adminview entfernt
    * Nur diese Art von Client kann eine Liste öffentlicher Domänen erhalten
* _Automatische Verarbeitung von Files und Co (Cleaning)_
* Diskussion Datenbank (Vertiefung)
* _Dateimanagement (Checksum, Maximale Uploadgröße, Imagetypen, Thumbnails, Responsive Images)_
* _Timestamps bei Antworten für die Visualisierung_
* CORS Einstellungen ausarbeiten
* Endpunkte / Deployment für Webclients und das Adminview diskutieren (Wo und wie?)
  * Der Adminview wird fester Bestandteil des Servers
  * Clients laufen über eigene Prozesse/Server (entkoppelt vom Server) 
* Diskussion von externen Daten über den static Ordner (aktuell werden alle Dateien darüber ausgeliefert)
* Tests vervollständigen, weitere Testarten
* _Berechnung von Visualisierung im Backend_
* Iteration des Hashing / ID Store
  * Besseres Hashing
  * 10 Zeichen IDs
  * 32 Zeichen (2-9 und a-z ohne o und i)
* Trennung der Survey und Domain States, Survey: aktiv/inaktiv, Domain: private/public (läuft so)
* _Sinnvolle Seeds_
* Löschen von Votes (es sollte eine intelligentere Lösung geben als schlichtes Löschen)
  * Es gibt verschiedenen Versionen von Umfragen
  * Diese werden in den Antworten / Ergebnissen / Visualisierung dargestellt
  * Warnung, wenn Inhalte bearbeitet werden
* Evaluation der Domain Shared States
  * Wird im neuen Referenzclient genutzt
* Evaluation der zusätzlichen Bilder bei Umfragen
  * Wird im neuen Referenzclient genutzt (denken sich selbst Anwendungsfälle aus)
* _updateSurvey gibt bei isPublic „true“ oder „false“ zurück (String)_
* Iteration: Benennung der Mutationen, zusätzliche Mutationen für bestimmte Änderungen (addUserToDevice, …)
* Vorschaubild einer Umfrage explizit anlegen
* Exportfunktion (PDF, CSV)

## Frontend
* _Filtern und Sortieren von Daten_
* _Pagination_
* _Durchsuchen von Datensätzen und nicht nur Namen_
* _Überarbeitung der Visualisierung_
* History / Timeline für Clients und Domain bei Survey
* _Import von Daten (eher optional)_
* Gebrauchstauglichkeit (Löschen von votes bei Questionupdate, Form Validation)
* Responsive images
* _Rechteinformationen bei Anmeldung erhalten um nur die zugelassenen Daten zu erhalten_
* Tests
* Cross Browser Testing
* Anleitung / Weitere Informationen auf der Login Seite
* UI Design
* Subscriptions im Admin UI (Ergebnisse und Contextdaten)
* Copy-to-Clipboard-Funktion bei Surveys und Contexts
* User bei Umfragen und Kontexten anzeigen
* Tags bei Images bearbeiten

## Zusatzthemen, falls Langweile
* Diskussion und Iteration: Implementierung weiterer Loginverfahren
* (Global suche)

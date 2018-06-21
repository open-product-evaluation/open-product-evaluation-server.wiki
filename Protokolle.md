# Projekt Protokoll

Dieses Dokument enthält alle Protokolle zu Meetings des Backend Teams.

## 14.05. 

Teilnehmer
* Dennis
* Fabian
* Sascha

Inhalte: 
* GraphQL als Vertiefung
* MongoDB gesetzt
* Möglicherweise Client SDK anbieten für Webapps?
* Tests sind notwendig (Mocha, Supertest, etc)
* Normalisierung max/Min Diskussion
* Git: pull requests, feature branches, master protected
* Sockets + socket.io ist gesetzt
* Registry ist mehr Zuordnung als Connection Management (Ausnahme: Fehler / Disconnects)
* Registry = eignes Modul
* Session = eigenes Modul
* Logging / Monitoring
* Sprache = Englisch

Todo:
* Userrechtesystem? (Mit Christian besprechen)
* Wie authentifizieren sich Teilnehmer / User? 
* GraphQL einarbeiten

Einwand Noss:
* GraphQL legitim
* Buildprozess / Testing / Deployment früh festlegen

## 17.05. 

Teilnehmer:
* Dennis
* Fabian
* Sascha

Inhalte:
* GraphQL ist großartig, nehmen wir
* Aktuell kein SDK, sollten Open Source Library nehmen
* Wir arbeiten mit Node.js LTS
* Arbeiten an ganzen Tagen (Mittwochs 09:00 und Freitags: 10:00)
* Travis CI und Testing (Wollen wir das und wenn ja, wie?)

## 18.05. 

Teilnehmer:
* Anatol bis Mittags
* Dennis
* Fabian bis 17 Uhr
* Sascha

Inhalte:
* GraphQL Types und Queries ausgearbeitet (Fabian, Dennis, Anatol)
* Erste Version der Daten / Architektur im Github Wiki (Sascha)
* Einige Änderungen der internen Datenstruktur

Todo:
* Rechte / Roles
* Technologie / Frameworks
* Upload / Images
* Sockets

## 21.05. 

Teilnehmer:
* Sascha
* Dennis

Inhalte:
* Dennis hat Fileupload implementiert (Test)
* Und begonnen die ursprüngliche REST API in den GraphQL Kontext zu portieren
* Immer noch die Frage was für eine DB im Hintergrund läuft
* Evaluationtype in Question wird Objekt, ENUM macht keinen Sinn
* Bilder gehören allgemein zum Survey Objekt

## 22.05. 

Teilnehmer:
* Sascha
* Dennis
* Fabian
* Anatol

Inhalte:
* Controller Zuordnung zu Usern macht keinen Sinn, da sie über Surveys zugeordnet sind
* Controllern zu einzelnen Usern zuordnen ist auch blöd, da wir nicht wollen das die user alle Controller steuern können (bspw forum controller)
* Argument: Ein Admin Account für alle, Problem: DSGVO (wer darf wann was)
* Ein Adminaccount für alle macht auch bei unterschiedlichen / externen authentifizerungen keinen sinn (bsp: campusID - da gibt es keinen adminaccount für alle)
* Wir können es auch nur in die Hände der Admins legen, aber dann müssen die jedes mal die Inhalte selbst anlegen
* Wie siehts mit Teams aus? User zusammenfassen, damit sie mehrere Controller. / Devices verwalten können

## 23.05. 

Teilnehmer:
* Sascha
* Dennis
* Fabian
* Anatol

Inhalte: 
* Aufgaben der Architekturkomponenten im Wiki beschrieben
* Dennis hat mit Martin gesprochen (Diskussion Schwerpunkt in Labormeeting)
* Besprechung mit anderen Teams gehabt
* Userrechte / Rollen => Laut Christian „einfachste“ Form implementieren

## 25.05.

Teilnehmer:
* Dennis
* Fabian
* Anatol
* Sascha

Inhalte:
* Questions und Interfaces
  * Subtypen von Questions wollen wir haben (wie meint christian das jetzt?)
  * Interfaces und Subtypen von Questions werden übernommen
* Subscriptions in GraphQL
* Todos für Schema
  * Subscriptions
  * Rollen
  * Questions und Interfaces
  * Answers und Votes
* Sockets sind gesetzt
  * Unidirectional, Daten gehen vom Client aus
* Wie siehts mit mehreren Devices in einer Umfrage aus?
* Parallele Controller für mehrere Devices
* Client handelt Logik
* Question ist jetzt neues Interface
* Neue Typen für Questions
* Bei Ranking: Erste Item ist wichtigste Item

Todo:
* Recherche nach Implementierungsmöglichkeiten / Frameworks in GraphQL
* Besprechung GraphQL Schema

## 01.06.

Teilnehmer:
* Dennis
* Anatol
* (Sascha)

Inhalte:
* Surveys werden mit Passwort gesichert falls sie privat sind
* Die surveyID kann zu jeder Zeit im Adminview nachgeschlagen werden
* Controller sind einem oder mehreren Ownern zugeordnet oder einer Survey
* Devices sind einem oder mehreren Ownern zugeordnet oder einem Controller
* User können über den Adminview die Zuordnungen ihrer Devices und Controller tätigen
* Controller geben bei der Registrierung immer entweder eine surveyID (ggf. mit Passwort) oder ownerIDs an
* Devices geben bei der Registrierung immer entweder eine Controller-ConnectionID oder ownerIDs an
* Die connectionID eines Controllers wird im Frontend angezeigt (Terminal oder in der UI)
* Für die Nutzung der Backend-API wird eine Anleitung geschrieben da reine UML-Diagramme zu unübersichtlich und verwirrend sein würden (eine erste Version wird von Dennis erstellt und im Nachgang kollektiv überarbeitet)

Todo:
* Wird bei der Abfrage von Surveys eine Liste aller Surveys ausgegeben (hierbei auch die mit Passwort) sodass man die Möglichkeit hat aus einer Liste auszuwählen ohne die IDs zu kennen ? (hierbei wird jedoch ein spezieller SurveyTyp benötigt der nicht alle Informationen enthält)
* Welche Frameworks sollen genutzt werden? (graphql , sockets etc.)
* Ist die Anleitung vollständig / verständlich / richtig ?
* Wird trotzdem ein Login für das Frontend ermöglicht (wird eigentlich nicht mehr benötigt da jede Survey nun über ein PW gesichert werden kann) -> beim Adminview / für die Erstellung und Bearbeitung der Umfragen wird jedoch weiterhin der login benötigt
* Soll die API aufgeteilt werden damit nach Außen nur eine begrenzte Anzahl von Zugriffen gestattet sind ?

## 06.06.

Teilnehmer:
* Fabian
* Anatol
* Dennis
* Sascha

Inhalte:
* Issues abgearbeitet
  * Logging / Monitoring erstmal aufgeschoben
  * Codedokumentation durch JSDoc, wird im Review geprüft
  * Kriterien für Reviews / Pullrequests [festgelegt](https://github.com/th-koeln/open-product-evaluation-server/issues/20)
  * Erste JWT Attribute [festgelegt](https://github.com/th-koeln/open-product-evaluation-server/issues/17)
* Kopplung von Displays an Controller wird beim nächsten Termin diskutiert
* Programmierung muss endlich beginnen, Konzeptdefinitionen sollen bis Freitag erledigt sein

## 08.06.

Teilnehmer:
* Fabian
* Anatol
* Dennis
* Sascha

Inhalte:
* Alle CRUD Operationen werden über Socketverbindungen kommuniziert
* Jede Entität erhält eine Subscription
* Architekturänderungen:
  * Controller heißt jetzt Context
  * In der vorläufigen Version gibt es kein "Controller Device"
  * Jedes Device verfügt über eine eigene Session
  * Antworten werden einzeln geschickt, damit Live Updates möglich sind
  * "State" lässt sich im Context unterbringen
* GraphQL Yoga wird für die Implementierung genutzt

Todos:
* Alle: Implementieren von 1-2 Anwendungsfällen bis Mittwoch mit GraphQL Yoga und Modulen nach Wahl
* Mittwoch
  * Besprechen der Implementierungen
  * Übernahme in die Master Branch
  * Verteilung von Implementierungsaufgaben

## 13.06

Teilnehmer:
- Anatol
- Fabian
- Dennis
- Sascha

Inhalte:
- Anatol hat graphql-yoga mit mongoose / mongoldb gemacht
- Fabian hat graphql-yoga mit Prisma gemacht
  - Prisma macht gefühlt alles, lässt aber nicht viel Abwandlung zu
  - Kann keine Interfaces (Allerdings gibt es einen Workaround)
- Dennis hat graphql yoga mit Arango gemacht
  - Hat extra UI, was recht positiv ist
  - Mongodb auch, muss man aber extra installieren
- Sascha hat sich mit Projektgrundlagen beschäftigt (Lint, NPM, Organisation)
- Grundlagen von Sascha werden übernommen, Linter mit Einstellungen von Airbnb
- 15.06. ist Stichtag für GraphQL Schema
- Der Mittwoch darauf ist Besprechungstermin mit den Frontendgruppen

## 15.06

Teilnehmer:
- Sascha
- Anatol
- Dennis

Inhalte:
- Besprechung zu Subscriptions
  - Was brauchen wir und was setzen wir um?
- Grundsätzliche Schemadiskussionen
- Authorisierung
  - Wir bleiben bei einem Schema
  - Devices und User werden über JWT authorisiert

## 20.06

Teilnehmer:
- Sascha
- Anatol
- Fabian
- Dennis

Inhalte
- Erklärung der Setup Pullrequest
- Vue Development im Subordner klappt nicht mit Default Projekt
  - Entweder zwei verschiedene Ordner im Repository (Client / Server)
  - Entwicklung im anderen Repository
  - Komplett eigenes Setup im Server Subdirectory
  - Wir machen zwei Repositories, weniger Aufwand und klappt schneller bis Tech Demo Tag
- GraphQL Schema
  - Images brauchen keine Zeitdaten (creationDate, lastUpdate)
  - Url direkt in ImageData
  - Elemente müssen noch deutlicher dokumentiert werden (Beispiel: Choicequestion)
- Besprechen der Datenstrukturen / Seeds
  - Seeds gehen erstmal so in Ordnung, Anpassen durch Dennis und Fabian, soweit notwendig
- Aufgabenverteilung
  - Adminfrontend (Sascha, Anatol)
  - Backend (Dennis, Fabian)
  - Arbeiten getrennt um schneller voran zu kommen)

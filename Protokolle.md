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
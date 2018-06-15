# Open Product Evaluation Architektur

Dieses Wiki beschreibt die Architektur, Datenstrukturen und Schnittstellen des `open-product-evaluation-server`. Zu Beginn werden die Anforderungen an die Architektur und Schnittstellen formuliert und im Anschluss die dafür notwendige Datenstruktur beschrieben. Zuletzt wird die Datenstruktur für GraphQL beschrieben und welche Querys, Mutations und Subscriptions notwendig sind.

## Anforderungen

Für die Architektur wurden die folgenden Anforderungen formuliert:

* Die einzelnen Systemkomponenten sollen möglichst entkoppelt Arbeiten.
* Das System muss lokal arbeiten, als auch über das Internet erreichbar sein.
* Das System soll die Bewertung von Projektarbeiten anhand verschiedener Methoden ermöglichen.
* Das System soll auf verschiedenen Endgeräten verfügbar sein.
* Das System soll eine große Menge von Eingabegeräten unterstützen.

## Anleitung zur Nutzung des Backends:

In diesem Dokument werden zunächst alle wichtigen Architekur- und Softwarekomponenten des Umfragentools beschrieben, sowie ihre Aufgaben und Kommunikationswege erläutert. Anschließend wird die Nutzung des Backends anhand verschiedener Beispiele genauer beleuchtet.

![Architektur](Architektur.png)

### Architekturbestandteile und Softwarekomponenten:
Auf dem folgenden Bild wird die angedachte Architektur des Systems visualisiert. Anschließend werden die darin enthaltenen Bestandteile genauer erläutert, sowie die wichtigsten Softwarekomponenten beschrieben. Da viele der Elemente miteinander im Bezug stehen, kann es vorkommen, dass auf noch nicht beschriebene Elemente verwiesen wird. Auftretende Fragen sollten sich jedoch nach dem Lesen des vollständigen Dokuments selbst beantworten.

#### Adminview:
Die Adminview stellt eine Frontend-Implementierung des Backends dar. Hier können die Einstellungen für das Backend über den Browser durchgeführt werden. Dazu zählen:
* das Anlegen eines Users
* das Erstellen einer Umfrage 
* die Erstellung von Contexts
* die Verwaltung der User und Umfragen
* die Zuordnung von Devices zu einem Context
* die Zuordnung eines Contexts zu einer Umfrage
* die Auflistung wichtiger Umfragedaten in Form eines Dashboards

Der Adminview wird von dem Backend-Team implementiert.

#### Backend:
Das Backend übernimmt die Nutzerverwaltung, sowie die Verwaltung der Contexte und registrierten Devices. Zusätzlich kümmert es sich um die Datenhaltung, Übermittlung der Nachrichten an die Devices (Bereitstellung eines geteilten Speichers / States), Benachrichtigungen bei Umfragen-Updates, sowie weitere Logik.
Beispiele: 
* Welche Devices gehören zu welchem Context und welches Device darf sich überhaupt zu welchem Context verbinden? 
* Welche Devices erhalten welche Daten? 
* Die Erstellung eines Votes anhand der übermittelten Answers.

#### Survey:
Die Survey ist eine Softwarekomponente innerhalb des Backends. Sie wird über die Adminview erstellt und repräsentiert eine Umfrage. So befinden sich in der Survey verschiedene Question-Objekte (Fragen), welche es im Laufe der Survey zu beantworten gilt. Eine Survey wird in der Form eines Contextes instanziiert, sodass sie nun für Devices erreichbar bzw. beantwortbar ist. 

#### Context:
Der Context ist eine Softwarekomponente innerhalb des Backends. Er wird von einem User im Adminview angelegt und ist eine Instanz einer Umfrage. Dem Context werden nun von dem Ersteller eine Umfrage oder weitere Besitzer zugeordnet, welche dann ebenfalls die Berechtigung haben, diesen Context zu bearbeiten. Weiterhin können Devices mit dem Context verbunden werden. Innerhalb dieser Softwarekomponente befindet sich neben der aktiven Umfrage auch ein geteilter Key-Value Speicher, welcher von den Devices für den Austausch eigener Daten genutzt werden kann. Jeder Context ist über seine ID eindeutig identifizierbar und kann zur Wiedererkennung benannt werden. Möchte sich ein Device mit dem Context verbinden, so muss es dessen ID kennen und angeben. Soll ein Context privat genutzt werden, so kann dies im Adminview vermerkt werden (Standardeinstellung jedes Contexts). Dieser taucht nun in der Auflistung nicht mehr auf und kann lediglich von Devices erreicht werden, welche die contextID bereits im Vorfeld wissen (diese kann im Adminview nachgesehen werden).

#### Device:
Ein "Device" ist ein Gerät, welches sich an einen Context binden lässt. Da eine Survey an einen Context gebunden ist kann es nun Funktionen zur Darstellung und Beantwortung für diese Survey übernehmen. Beispiele für Devices sind:
* Ein Smartphone das z.B. über einen QR-Code die benötigten Context-Daten erhält und auf einen Webview weitergeleitet wird, wo nun die Umfrage-Elemente angezeigt und genutzt werden können.
* Ein Raspberry Pi an den ein oder mehrere Hardware-Buttons sowie ggf. ein Bildschirm angeschlossen sind. Der Pi interpretiert somit die Signale der Buttons und ist für die Kommunikation mit dem Backend zuständig.
* Ein Bildschirm, welcher den geteilten State des Contexts (z.B. Zusatzinformation unterschiedlicher Devices) oder eine Live-Visualisierung der Antworten anzeigt
* Ein Raspberry Pi, welcher keine Darstellung oder Evaluation vollzieht und lediglich die aktive Frage für die anderen Devices vorgibt.

Im Grunde kann jeder ein eigenes Device erstellen und dessen Tätigkeit (in Abhängigkeit der vom Backend gegebenen Informationen) selbst definieren. Welche Technologie zur Erstellung solch eines Devices genutzt wird, ist ebenfalls dem Ersteller überlassen, solange HTTP-Zugriffe und eine Socket-Connection möglich sind. Weiterhin ist jedes Device dazu angehalten, seinen eigenen State zu verwalten (“Wo befinde ich mich in der Umfrage? Was habe ich schon beantwortet, was ist noch offen?”) und eigenständig die Beantwortung einer ganzen Umfrage zu vollziehen.

Die Kopplung geschieht in zwei Schritten. Zunächst muss sich das Device im Backend registrieren. Hierzu wird die GraphQL-Mutation createDevice(data : DeviceCreateInput!) von dem Device aufgerufen. Als Rückgabe erhält das Device zum einen das neu erstellte Device-Objekt und zum anderen ein “JSON Web Token”. Dieses JWT muss nun lokal auf dem Device gespeichert und bei jedem weiteren Aufruf in dem Header (Authorization: Bearer <JWT>) mitgeschickt werden. Anschließend kann sich das Device eine Auflistung aller öffentlichen Contexte geben lassen und sich hier für einen Entscheiden (es sei denn, es kennt bereits die ID, dann ist auch eine Verbindung zu privaten Contexten möglich). Nun ruft das Device die GraphQL-Mutation updateDevice(data : DeviceUpdateInput!, deviceID : ID!) auf, kann hier die ID des gewünschten Contexts angeben und ist anschließend zu diesem Zugeordnet. Neben der Zuordnung zu einem Context kann ein Device auch direkt an einen oder mehrere Nutzeraccounts gebunden werden. In diesem Falle kann es remote von den angegebenen Besitzern einem Context zugeordnet oder von diesem abgezogen werden. Weiterhin ist es einem Device nun möglich die gewünschten Attribute des Contexts, der Survey oder anderer beteiligter Devices zu abonnieren, um auch auf deren Änderungen reagieren zu können.

Soll das Device zur Beantwortung einer Survey genutzt werden, so muss dieses jede Answer zunächst dem Backend bekannt geben (GraphQL-Mutation createAnswer(data : AnswerCreateData, contextID : ID!, deviceID : ID!, questionID : ID!)). Kann oder will das Device bzw. Dessen Nutzer eine Frage nicht beantworten, so wird eine leere Antwort an das Backend gesendet (hierbei nur die Pflichtfelder der Mutation ausgefüllt werden). Hat das Device alle Antworten gegeben (die Überprüfung muss hierbei auch auf dem Device stattfinden, da es keine weitere Benachrichtigung erhält), so werden diese automatisch vom Backend zu einem Vote zusammengesetzt und persistiert.

Möchte ein Device die Verbindung nun beenden, so sollte die GraphQL-Mutation deleteDevice(deviceID : ID!) aufgerufen werden. Ist das Device noch für die Nutzung in anderen Contexts angedacht, so reicht es hier auch lediglich das context-Attribut auf null oder den neuen Context zu setzen (mithilfe der GraphQL-Mutation updateDevice(data : DeviceUpdateData!, deviceID : ID!)).

(Alle weiteren Interaktionsmöglichkeiten eines Devices können anhand der GraphQL-Schnittstelle, sowie der Datenstrukturen ermittelt werden)

Von den Frontend-Teams werden Implementierungen erstellt und als Standard-Devices angeboten.

#### Hardware:
Die Hardware ist ein optionaler Bestandteil der Architektur, ist dann aber stets mit einem Device verbunden. Als Hardware werden hier z.B. Hardware-Buttons, Schieberegler oder Displays bezeichnet, welche an einen Microcontroller oder Kleinstcomputer (Device) angeschlossen sind und so unter anderem die Beantwortung einer Frage ermöglichen. Die Hardware enthält keinerlei Anwendungslogik. Sie erhält benötigte Informationen vom Device und schickt ebenso ihre Informationen / Signale über die Hardware-abhängige Verbindung an das Device, wo sie verarbeitet und als Antwort an das Backend gesendet werden. 

#### Question:
Die Question ist eine Softwarekomponente innerhalb des Backends. Sie wird über die Adminview erstellt und repräsentiert eine Frage innerhalb einer Survey. Questions können unterschiedliche Typen haben und besitzen somit auch teilweise variierende Attribute, welche zur Darstellung und Verwertung benötigt werden. Diese Typen haben folgende Bedeutung:
* Like: Eine Frage auf die lediglich mit “gefällt mir” (liked = true) geantwortet werden kann.
* LIKEDISLIKE: Eine Frage auf die mit “gefällt mir” (liked = true) oder “gefällt mir nicht” (liked = false) geantwortet werden kann.
* CHOICE: Eine Frage mit mehreren, vordefinierten Antwortmöglichkeiten.
* REGULATOR: Eine Frage, deren Antwort in einem bestimmten Zahlenbereich liegen muss (z.B. mithilfe eines Schiebereglers).
* RANKING: Eine Frage, bei welcher verschiedene Bilder in eine Reihenfolge gebracht werden müssen (von “gut” nach “schlecht”).
* FAVORITE: Eine Frage, bei welcher ein Favorit aus einer Menge von Bildern identifiziert werden muss.

Durch die unterschiedlichen Ausprägungen ist es sinnvoll bei der Abfrage einer Question mit der “…on type”-Unterscheidung zu arbeiten und nun speziell die jeweiligen Attribute anzufordern. Diese Unterscheidung könnte wie folgt aussehen:
```javascript
Questions {
    id
    type
    value
    description
    items {...}
    ... on LikeQuestion {
        likeIcon {
            url
            data {...}
        }
    }
    ... on LikeDislikeQuestion {
        likeIcon {
            url
            data {...}
        }
        dislikeIcon {
            url
            data {...}
        }
    }
    ... on ChoiceQuestion {
        choices {...}
        default
    }
    ... on RegulatorQuestion {
        labels{...}
        stepSize
        min
        max
        default
    }
}
```
Hierbei wurden die wichtigsten und Typ-spezifischen Attribute aufgelistet, verschachtelte jedoch nur mit drei Punkten angedeutet. Auffällig ist zudem, dass es für Fragen vom Typ RANKING und FAVORITE keine Unterscheidung gibt, da diese keine gesonderten Eigenschaften besitzen / benötigen.

Die Unterscheidung der QuestionTypes ist auch im Bezug auf deren Antworten wichtig, da hier unterschiedliche Attribute angegeben werden müssen.

#### Answer:
Eine Answer ist eine Softwarekomponente innerhalb des Backends. Sie stellt eine Antwort auf eine Question dar und wird von Devices an den jeweiligen Context gesendet und dort aufbewahrt (für jede Answer wird demzufolge ein gesonderter GraphQL-Aufruf vollzogen). Hat das Device alle Antworten geschickt, so kann es über das Backend ein Vote-Objekt zusammenstellen lassen, welches anschließend in der zugehörigen Survey persistiert wird. Answers haben unterschiedliche Typen, je nach Question-Type, und müssen dementsprechend passend zu der zugehörigen Frage erstellt werden (bei der Erstellung müssen jeweils andere Attribute ausgefüllt werden). Soll eine neutrale Antwort gegeben werden / kann sich der Nutzer nicht für eine Antwort entscheiden, so kann stets eine leere Antwort erstellt werden (hierbei müssen lediglich die Pflichtfelder / ID’s angegeben werden, weitere Attribute sind dann jedoch einfach wegzulassen).

#### Vote:
Ein Vote ist eine Softwarekomponente innerhalb des Backends. Sie stellt die vollständige Beantwortung einer Survey von einer einzigen Person dar und beinhaltet dementsprechend zu jeder Question ein Answer-Objekt. Weiterhin wird hier der zugehörige Context referenziert. Auf diese Weise kann bei einer späteren Auswertung der Daten zwischen verschiedenen Contexts unterschieden oder die unterschiedlichen Ergebnisse dieser sogar verglichen werden (z.B. zur auswertung örtlicher Einflüsse).

### Subscriptions:
In diesem Abschnitt werden die, für ein Device, nützlichen Subscription-Möglichkeiten genannt und ihre Verwendungszwecke erläutert. 

#### Context:
Um einen Context zu abonnieren, muss die Subscription context(contextID : ID!) genutzt werden.
Auf dieser Softwarekomponente sind folgende Subscriptions sinnvoll : 
* **activeQuestion** **:** Soll eines der Devices zur Steuerung des Umfragenflusses genutzt werden, so kann dieses jeweils die aktive Question im Context festhalten. Alle anderen Devices können nun dieses Attribut abonnieren, auf Änderungen reagieren und die Beantwortung der aktiven Question ermöglichen.
* **activeSurvey** **:** Wird über den Adminview die Survey beendet (activeSurvey = null) oder eine neue Survey für den Context festgelegt, so sollte dies jedem gekoppelten Device bekannt sein um darauf zu reagieren und die neue Survey anzuzeigen. Zu diesem Zweck sollte / muss jedes Device dieses Attribut abonnieren.
* **devices** **:** Über dieses Attribut lassen sich Veränderungen bezüglich der Anzahl verbundener Devices abonnieren. So kann dynamisch auf das Hinzufügen eines Devices oder dessen Verbindungsabbruch reagiert werden (z.B. jedes neu verbundene Device direkt abonnieren um dessen Antworten für ein Liveupdate abzugreifen).
* **states** **:** States bezeichnet den gemeinsamen Key-Value Speicher. Hier können eigene Daten abgelegt und so allen anderen Devices mitgeteilt werden, welche das Attribut abonniert haben.

#### Device:
Um ein Device zu abonnieren, muss die Subscription device(deviceID : ID!) genutzt werden.
Auf dieser Softwarekomponente sind folgende Subscriptions sinnvoll : 
* **context** **:** Wurde über den Adminview der Context des Devices geändert, so sollte das Device darauf reagieren und die Survey des neuen Contexts bearbeiten.

#### Answer:
Um eine die Zwischenantworten eines Devices zu abonnieren, muss die Subscription answer(deviceID : ID!) genutzt werden.
Wird eine neue Antwort von dem angegebenen Device geschickt, so kann es wichtig sein, dies auf einem anderen Device zu bemerken. Auf diese Weise könnte beispielsweise ein Steuerdevice erstellt werden, welches den Kommunikationsfluss der anderen Devices leitet und jeweils die “activeQuestion” vorgibt. Somit könnte die Subscription jedes Attributs des Answer-Objektes sinnvoll sein. Hier sollte jedoch wieder mit der “... on Type”-Unterscheidung gearbeitet werden, um die einzelnen Antwort-Typen unterscheiden zu können.

#### Vote:
Um sämtliche Votes einer Survey zu abonnieren, muss die Subscription vote(surveyID : ID!) genutzt werden. Auf diese Weise könnte ein Device eine Live-Auswertung und Visualisierung der Umfrageergebnisse vollziehen. Bei einem Vote-Objekt sind für das Device folgende Attribute interessant:
* **context** **:** Sollen Antworten nach Context sortiert werden, so kann dies anhand der, in diesem Feld gegebenen, contextID geschehen.
* **answers** **:** In diesem Feld befinden sich alle Antworten des Vote-Objektes. Diese werden für die Auswertung und Visualisierung benötigt (auch hier sollte wieder das “...on Type”-Prinzip genutzt werden).

### Beispielkompositionen:
Im folgenden Abschnitt werden drei Beispielkompositionen für die Nutzung von Devices vorgestellt, wobei die Rollen der Devices innerhalb des Contexts variieren. Dies sind die Hauptkonstellationen, welche in der Praxis auftreten werden, bilden jedoch keineswegs die Vollständigkeit aller möglichen Devicekompositionen innerhalb eines Contexts ab. Auch wenn sich in den folgenden Kompositionen jeweils drei Devices befinden, ist keine maximale Anzahl vorgegeben.

#### Komposition 1:
In dieser Komposition befinden sich drei Devices, welche jeweils eigenständig die Beantwortung einer ganzen Umfrage vollziehen. Diese sind alle im Backend registriert und haben sich an den gleichen Context gebunden. Jedes Device erhielt bei der Bindung an den Context ein aktualisiertes Device-Objekt / eine aktualisierte Device-Datenstruktur zurück, in welcher sich eine Referenz zum Context und somit zu der zugehörigen Umfrage befinden. Somit können sie nach der Bindung direkt mit der Umfrage beginnen. Für die Darstellung der Umfrage ist hier jedes Device selbst zuständig. 

Da jedes Device eigenständig arbeitet, müssen sie lediglich das Survey-Attribut des Contexts abonnieren, um auf eine Änderung der gesamten Umfrage reagieren zu können. 

Ein Sonderfall wäre, wenn eines der Devices zusätzlich an einen oder mehrere Nutzer gebunden wurde. In diesem Fall sollte es zusätzlich mindestens das Context-Attribut seiner eigenen Datenstruktur (Device-Objekt) abonnieren, um zu erfahren, ob es einem anderen Context zugeordnet wurde.

Device 1 ist hierbei beispielsweise ein Raspberry Pi, an welchen die benötigte Hardware angeschlossen wurde (Buttons, Slider, Display etc.). Device 2 könnte ein Smartphone repräsentieren, welches auf die interne Hardware (Bildschirm und Tasten) zugreift und Device 3 könnte ein PC sein.

#### Komposition 2:
Die zweite Komposition ist der ersten sehr ähnlich. Auch hier übernimmt jedes Device die Beantwortung einer vollständigen Umfrage. Der einzige Unterschied ist der Einsatz eines gemeinsamen Umfragen-Bildschirm. Dieser zeigt die Fragen an und entscheidet, welche Frage als nächstes beantwortet werden muss. Somit findet hier eine Synchronisation der Devices statt, da sie zu jeder Zeit dieselbe Frage parallel beantworten.

Damit diese Konstellation funktioniert, muss der Umfragen-Bildschirm jeweils das Attribut “activeQuestion” des Contexts über die GraphQL-Mutation updateContext(data : ContextUpdateInput) aktualisieren. Die anderen Devices müssen dieses Attribut abonniert haben und können nun die Beantwortung ermöglichen. Wichtig ist hier zudem, dass sich jedes Device die bereits behandelten Fragen eines Durchlaufs merkt und weiß, wann es das Vote-Objekt persistieren muss. Auch wenn die Umfragendarstellung von Survey Display übernommen wird, so kann es ggf. notwendig sein, auf den anderen Devices die Darstellung der Evaluations-Elemente anzubieten (z.B. virtuelle Buttons etc.). 

Eine mögliche Erweiterung dieser Komposition könnte dessen automatisierung darstellen. Hierbei müsste der Survey Display zusätzlich jedes Device des Contexts abonnieren um deren Beantwortung einer Frage mitzukriegen. Wurden Antworten von allen Devices gegeben, so könnte zur nächsten Frage gewechselt werden.
(Achtung: Hierbei ist es dringend notwendig, dass jedes Device eine neutrale Antwort gibt, falls es eine Frage nicht beantworten kann oder der Nutzer nicht möchte. Somit könnte eine zeitlich begrenzte Eingabedauer hilfreich sein.)

Der Survey Display könnte hier ein Raspberry Pi oder jedes andere Gerät sein, welches Logik verarbeiten und eine Darstellung ermöglichen kann.

#### Komposition 3:
Diese Komposition veranschaulicht den Nutzen des gemeinsamen Speichers eines Contexts. Die Evaluations-Devices bearbeiten hier wieder eigenständig die gesamte Umfrage. Zusätzlich findet sich hier jedoch ein Bildschirm, auf welchem, zwischen den Devices, geteilte Informationen dargestellt werden können.

Hierfür muss der Shared State Display das “states” Attribut des Contexts abonnieren. Dies ist der geteilte Key-Value-Speicher, welcher nun von den Devices über die GraphQL-Mutation createState(data : StateCreateInput) befüllt werden kann. Welche Keys genutzt und wie sie verarbeitet werden ist hierbei den Devices / dem Display überlassen.

Eine andere Alternative wäre, zusätzlich einen Display für Live-Visualisierung der Umfrageergebnisse zu nutzen. Dies kann auf zwei Arten geschehen.
Sollen die Ergebnisse der gesamten Umfrage angezeigt werden, so muss der Display das, zum Context gehörende, Survey-Objekt abonnieren (hier vor allem das Vote-Attribut). Zusammen mit den anfänglichen Votes (welche der Display bei der Bindung an den Context erhalten hat), kann er nun eine Visualisierung erstellen.
Sollen lediglich die Umfrageergebnisse des Contextes dargestellt werden, so kann dies auf dieselbe Weise wie im ersten Falle geschehen. Hierbei müssen die Votes im Display lediglich anhand der contextID gefiltert werden. Diese Live-Updates beziehen sich jedoch stets auf ein gesamtes Vote-Objekt, sodass einzelne Antworten nicht erfasst werden können. Ist dies gewünscht, so besteht für den Shared State Display die Möglichkeit, alle anderen Devices des Contexts zu abonnieren (hier vor allem das “answers” Attribut). Auf diese Weise erhält er direkte Updates, wenn irgendein Device eine Antwort abgibt. Da die Antworten von den Devices jedoch in unterschiedlicher Reihenfolge und Geschwindigkeit eintreffen können, sollte der Display, anhand der questionID einer Antwort, logische Zuordnungen vollziehen.

Ähnlich dem Survey Display aus Komposition 2 würde auch hier ein Raspberry Pi oder jedes andere Gerät genutzt werden, welches Logik verarbeiten und eine Darstellung ermöglichen kann.
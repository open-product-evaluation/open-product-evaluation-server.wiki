## Anleitung zur Nutzung des Backends:

In diesem Dokument werden zunächst alle wichtigen Architekur- und Softwarekomponenten des Umfragentools beschrieben, sowie ihre Aufgaben und Kommunikationswege erläutert. Anschließend wird die Nutzung des Backends anhand verschiedener Beispiele genauer beleuchtet.



### Subscriptions:
In diesem Abschnitt werden die, für ein Device, nützlichen Subscription-Möglichkeiten genannt und ihre Verwendungszwecke erläutert. 

#### Context:
Um einen Context zu abonnieren, muss die Subscription _**context(contextID : ID!)**_ genutzt werden.
Auf dieser Softwarekomponente sind folgende Subscriptions sinnvoll : 
* _**activeQuestion**_ _**:**_ Soll eines der Devices zur Steuerung des Umfragenflusses genutzt werden, so kann dieses jeweils die aktive Question im Context festhalten. Alle anderen Devices können nun dieses Attribut abonnieren, auf Änderungen reagieren und die Beantwortung der aktiven Question ermöglichen.
* _**activeSurvey**_ _**:**_ Wird über den Adminview die Survey beendet (activeSurvey = null) oder eine neue Survey für den Context festgelegt, so sollte dies jedem gekoppelten Device bekannt sein um darauf zu reagieren und die neue Survey anzuzeigen. Zu diesem Zweck sollte / muss jedes Device dieses Attribut abonnieren.
* _**devices**_ _**:**_ Über dieses Attribut lassen sich Veränderungen bezüglich der Anzahl verbundener Devices abonnieren. So kann dynamisch auf das Hinzufügen eines Devices oder dessen Verbindungsabbruch reagiert werden (z.B. jedes neu verbundene Device direkt abonnieren um dessen Antworten für ein Liveupdate abzugreifen).
* _**states**_ _**:**_ States bezeichnet den gemeinsamen Key-Value Speicher. Hier können eigene Daten abgelegt und so allen anderen Devices mitgeteilt werden, welche das Attribut abonniert haben.

#### Device:
Um ein Device zu abonnieren, muss die Subscription _**device(deviceID : ID!)**_ genutzt werden.
Auf dieser Softwarekomponente sind folgende Subscriptions sinnvoll : 
* _**context**_ _**:**_ Wurde über den Adminview der Context des Devices geändert, so sollte das Device darauf reagieren und die Survey des neuen Contexts bearbeiten.

#### Answer:
Um eine die Zwischenantworten eines Devices zu abonnieren, muss die Subscription _**answer(deviceID : ID!)**_ genutzt werden.
Wird eine neue Antwort von dem angegebenen Device geschickt, so kann es wichtig sein, dies auf einem anderen Device zu bemerken. Auf diese Weise könnte beispielsweise ein Steuerdevice erstellt werden, welches den Kommunikationsfluss der anderen Devices leitet und jeweils die “activeQuestion” vorgibt. Somit könnte die Subscription jedes Attributs des Answer-Objektes sinnvoll sein. Hier sollte jedoch wieder mit der “... on Type”-Unterscheidung gearbeitet werden, um die einzelnen Antwort-Typen unterscheiden zu können.

#### Vote:
Um sämtliche Votes einer Survey zu abonnieren, muss die Subscription _**vote(surveyID : ID!)**_ genutzt werden. Auf diese Weise könnte ein Device eine Live-Auswertung und Visualisierung der Umfrageergebnisse vollziehen. Bei einem Vote-Objekt sind für das Device folgende Attribute interessant:
* _**context**_ _**:**_ Sollen Antworten nach Context sortiert werden, so kann dies anhand der, in diesem Feld gegebenen, contextID geschehen.
* _**answers**_ _**:**_ In diesem Feld befinden sich alle Antworten des Vote-Objektes. Diese werden für die Auswertung und Visualisierung benötigt (auch hier sollte wieder das “...on Type”-Prinzip genutzt werden).

### Beispielkompositionen:
Im folgenden Abschnitt werden drei Beispielkompositionen für die Nutzung von Devices vorgestellt, wobei die Rollen der Devices innerhalb des Contexts variieren. Dies sind die Hauptkonstellationen, welche in der Praxis auftreten werden, bilden jedoch keineswegs die Vollständigkeit aller möglichen Devicekompositionen innerhalb eines Contexts ab. Auch wenn sich in den folgenden Kompositionen jeweils drei Devices befinden, ist keine maximale Anzahl vorgegeben.

#### Komposition 1:

![Komposition 1](https://th-koeln.sciebo.de/s/j1WnIn0HEp7TfM8/download)

In dieser Komposition befinden sich drei Devices, welche jeweils eigenständig die Beantwortung einer ganzen Umfrage vollziehen. Diese sind alle im Backend registriert und haben sich an den gleichen Context gebunden. Jedes Device erhielt bei der Bindung an den Context ein aktualisiertes Device-Objekt / eine aktualisierte Device-Datenstruktur zurück, in welcher sich eine Referenz zum Context und somit zu der zugehörigen Umfrage befinden. Somit können sie nach der Bindung direkt mit der Umfrage beginnen. Für die Darstellung der Umfrage ist hier jedes Device selbst zuständig. 

Da jedes Device eigenständig arbeitet, müssen sie lediglich das Survey-Attribut des Contexts abonnieren, um auf eine Änderung der gesamten Umfrage reagieren zu können. 

Ein Sonderfall wäre, wenn eines der Devices zusätzlich an einen oder mehrere Nutzer gebunden wurde. In diesem Fall sollte es zusätzlich mindestens das Context-Attribut seiner eigenen Datenstruktur (Device-Objekt) abonnieren, um zu erfahren, ob es einem anderen Context zugeordnet wurde.

Device 1 ist hierbei beispielsweise ein Raspberry Pi, an welchen die benötigte Hardware angeschlossen wurde (Buttons, Slider, Display etc.). Device 2 könnte ein Smartphone repräsentieren, welches auf die interne Hardware (Bildschirm und Tasten) zugreift und Device 3 könnte ein PC sein.

#### Komposition 2:

![Komposition 2](https://th-koeln.sciebo.de/s/grU9xfMeDef3MK7/download)

Die zweite Komposition ist der ersten sehr ähnlich. Auch hier übernimmt jedes Device die Beantwortung einer vollständigen Umfrage. Der einzige Unterschied ist der Einsatz eines gemeinsamen Umfragen-Bildschirm. Dieser zeigt die Fragen an und entscheidet, welche Frage als nächstes beantwortet werden muss. Somit findet hier eine Synchronisation der Devices statt, da sie zu jeder Zeit dieselbe Frage parallel beantworten.

Damit diese Konstellation funktioniert, muss der Umfragen-Bildschirm jeweils das Attribut “activeQuestion” des Contexts über die GraphQL-Mutation _**updateContext(data : ContextUpdateInput)**_ aktualisieren. Die anderen Devices müssen dieses Attribut abonniert haben und können nun die Beantwortung ermöglichen. Wichtig ist hier zudem, dass sich jedes Device die bereits behandelten Fragen eines Durchlaufs merkt und weiß, wann es das Vote-Objekt persistieren muss. Auch wenn die Umfragendarstellung von Survey Display übernommen wird, so kann es ggf. notwendig sein, auf den anderen Devices die Darstellung der Evaluations-Elemente anzubieten (z.B. virtuelle Buttons etc.). 

Eine mögliche Erweiterung dieser Komposition könnte dessen automatisierung darstellen. Hierbei müsste der Survey Display zusätzlich jedes Device des Contexts abonnieren um deren Beantwortung einer Frage mitzukriegen. Wurden Antworten von allen Devices gegeben, so könnte zur nächsten Frage gewechselt werden.
(Achtung: Hierbei ist es dringend notwendig, dass jedes Device eine neutrale Antwort gibt, falls es eine Frage nicht beantworten kann oder der Nutzer nicht möchte. Somit könnte eine zeitlich begrenzte Eingabedauer hilfreich sein.)

Der Survey Display könnte hier ein Raspberry Pi oder jedes andere Gerät sein, welches Logik verarbeiten und eine Darstellung ermöglichen kann.

#### Komposition 3:

![Komposition 3](https://th-koeln.sciebo.de/s/ycoUi7hIt5zlNTX/download)

Diese Komposition veranschaulicht den Nutzen des gemeinsamen Speichers eines Contexts. Die Evaluations-Devices bearbeiten hier wieder eigenständig die gesamte Umfrage. Zusätzlich findet sich hier jedoch ein Bildschirm, auf welchem, zwischen den Devices, geteilte Informationen dargestellt werden können.

Hierfür muss der Shared State Display das “states” Attribut des Contexts abonnieren. Dies ist der geteilte Key-Value-Speicher, welcher nun von den Devices über die GraphQL-Mutation _**createState(data : StateCreateInput)**_ befüllt werden kann. Welche Keys genutzt und wie sie verarbeitet werden ist hierbei den Devices / dem Display überlassen.

Eine andere Alternative wäre, zusätzlich einen Display für Live-Visualisierung der Umfrageergebnisse zu nutzen. Dies kann auf zwei Arten geschehen.
Sollen die Ergebnisse der gesamten Umfrage angezeigt werden, so muss der Display das, zum Context gehörende, Survey-Objekt abonnieren (hier vor allem das Vote-Attribut). Zusammen mit den anfänglichen Votes (welche der Display bei der Bindung an den Context erhalten hat), kann er nun eine Visualisierung erstellen.
Sollen lediglich die Umfrageergebnisse des Contextes dargestellt werden, so kann dies auf dieselbe Weise wie im ersten Falle geschehen. Hierbei müssen die Votes im Display lediglich anhand der contextID gefiltert werden. Diese Live-Updates beziehen sich jedoch stets auf ein gesamtes Vote-Objekt, sodass einzelne Antworten nicht erfasst werden können. Ist dies gewünscht, so besteht für den Shared State Display die Möglichkeit, alle anderen Devices des Contexts zu abonnieren (hier vor allem das “answers” Attribut). Auf diese Weise erhält er direkte Updates, wenn irgendein Device eine Antwort abgibt. Da die Antworten von den Devices jedoch in unterschiedlicher Reihenfolge und Geschwindigkeit eintreffen können, sollte der Display, anhand der questionID einer Antwort, logische Zuordnungen vollziehen.

Ähnlich dem Survey Display aus Komposition 2 würde auch hier ein Raspberry Pi oder jedes andere Gerät genutzt werden, welches Logik verarbeiten und eine Darstellung ermöglichen kann.
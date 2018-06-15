In diesem Abschnitt werden die, für ein Device, nützlichen Subscription-Möglichkeiten genannt und ihre Verwendungszwecke erläutert. 

## Context:
Um einen Context zu abonnieren, muss die Subscription _**context(contextID : ID!)**_ genutzt werden.
Auf dieser Softwarekomponente sind folgende Subscriptions sinnvoll : 
* _**activeQuestion**_ _**:**_ Soll eines der Devices zur Steuerung des Umfragenflusses genutzt werden, so kann dieses jeweils die aktive Question im Context festhalten. Alle anderen Devices können nun dieses Attribut abonnieren, auf Änderungen reagieren und die Beantwortung der aktiven Question ermöglichen.
* _**activeSurvey**_ _**:**_ Wird über den Adminview die Survey beendet (activeSurvey = null) oder eine neue Survey für den Context festgelegt, so sollte dies jedem gekoppelten Device bekannt sein um darauf zu reagieren und die neue Survey anzuzeigen. Zu diesem Zweck sollte / muss jedes Device dieses Attribut abonnieren.
* _**devices**_ _**:**_ Über dieses Attribut lassen sich Veränderungen bezüglich der Anzahl verbundener Devices abonnieren. So kann dynamisch auf das Hinzufügen eines Devices oder dessen Verbindungsabbruch reagiert werden (z.B. jedes neu verbundene Device direkt abonnieren um dessen Antworten für ein Liveupdate abzugreifen).
* _**states**_ _**:**_ States bezeichnet den gemeinsamen Key-Value Speicher. Hier können eigene Daten abgelegt und so allen anderen Devices mitgeteilt werden, welche das Attribut abonniert haben.

## Device:
Um ein Device zu abonnieren, muss die Subscription _**device(deviceID : ID!)**_ genutzt werden.
Auf dieser Softwarekomponente sind folgende Subscriptions sinnvoll : 
* _**context**_ _**:**_ Wurde über den Adminview der Context des Devices geändert, so sollte das Device darauf reagieren und die Survey des neuen Contexts bearbeiten.

## Answer:
Um eine die Zwischenantworten eines Devices zu abonnieren, muss die Subscription _**answer(deviceID : ID!)**_ genutzt werden.
Wird eine neue Antwort von dem angegebenen Device geschickt, so kann es wichtig sein, dies auf einem anderen Device zu bemerken. Auf diese Weise könnte beispielsweise ein Steuerdevice erstellt werden, welches den Kommunikationsfluss der anderen Devices leitet und jeweils die “activeQuestion” vorgibt. Somit könnte die Subscription jedes Attributs des Answer-Objektes sinnvoll sein. Hier sollte jedoch wieder mit der “... on Type”-Unterscheidung gearbeitet werden, um die einzelnen Antwort-Typen unterscheiden zu können.

## Vote:
Um sämtliche Votes einer Survey zu abonnieren, muss die Subscription _**vote(surveyID : ID!)**_ genutzt werden. Auf diese Weise könnte ein Device eine Live-Auswertung und Visualisierung der Umfrageergebnisse vollziehen. Bei einem Vote-Objekt sind für das Device folgende Attribute interessant:
* _**context**_ _**:**_ Sollen Antworten nach Context sortiert werden, so kann dies anhand der, in diesem Feld gegebenen, contextID geschehen.
* _**answers**_ _**:**_ In diesem Feld befinden sich alle Antworten des Vote-Objektes. Diese werden für die Auswertung und Visualisierung benötigt (auch hier sollte wieder das “...on Type”-Prinzip genutzt werden).

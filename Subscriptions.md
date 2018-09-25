Subscriptions werden auf client Seite mit Websockets realisiert. Hierzu ist folgende URL zu verwenden: _**ws://localhost:3000**_

## _**Sinnvolle Subscriptions für Devices**_
In diesem Abschnitt werden die, für ein Device, nützlichen Subscription-Möglichkeiten genannt und ihre Verwendungszwecke erläutert. 

### [_**contextUpdate(contextID : ID!)**_:](#contextupdatecontextid--id--contextupdatesubscriptionpayload)
Über den Context werden dem Device einige Möglichkeiten geboten, wie Beispielsweise eine Kommunikation mit anderen Devices des selben Contexts. So sind auf dieser Softwarekomponente folgende Subscriptions sinnvoll : 
* _**activeQuestion**_ _**:**_ Soll eines der Devices zur Steuerung des Umfragenflusses genutzt werden, so kann dieses jeweils die aktive Question im Context festhalten. Alle anderen Devices können nun dieses Attribut abonnieren, auf Änderungen reagieren und die Beantwortung der aktiven Question ermöglichen.
* _**activeSurvey**_ _**:**_ Wird über den Adminview die Survey beendet (activeSurvey = null) oder eine neue Survey für den Context festgelegt, so sollte dies jedem gekoppelten Device bekannt sein um darauf zu reagieren und die neue Survey anzuzeigen. Zu diesem Zweck sollte / muss jedes Device dieses Attribut abonnieren.
* _**devices**_ _**:**_ Über dieses Attribut lassen sich Veränderungen bezüglich der Anzahl verbundener Devices abonnieren. So kann dynamisch auf das Hinzufügen eines Devices oder dessen Verbindungsabbruch reagiert werden (z.B. jedes neu verbundene Device direkt abonnieren um dessen Antworten für ein Liveupdate abzugreifen).
* _**states**_ _**:**_ States bezeichnet den gemeinsamen Key-Value Speicher. Hier können eigene Daten abgelegt und so allen anderen Devices mitgeteilt werden, welche das Attribut abonniert haben.

### [_**deviceUpdate(deviceID : ID!)**_:](#deviceupdatedeviceid--id--deviceupdatesubscriptionpayload)
Ein Device sollte stets über Neuerungen der eigenen Datenstruktur informiert sein. Auf dieser Softwarekomponente sind folgende Subscriptions sinnvoll : 
* _**context**_ _**:**_ Wurde über den Adminview der Context des Devices geändert, so sollte das Device darauf reagieren und die Survey des neuen Contexts bearbeiten.

### [_**answerUpdate(contextID: ID!, deviceID : ID!)**_:](#answerupdatecontextid-id-deviceid--id--answerupdatesubscriptionpayload)
Wird eine neue Antwort von einem Device geschickt, so kann es wichtig sein, dies auf einem anderen Device zu bemerken. Auf diese Weise könnte beispielsweise ein Steuerdevice erstellt werden, welches den Kommunikationsfluss der anderen Devices leitet und jeweils die “activeQuestion” vorgibt. Somit könnte die Subscription jedes Attributs des Answer-Objektes sinnvoll sein. Hier sollte jedoch wieder mit der “... on Type”-Unterscheidung gearbeitet werden, um die einzelnen Antwort-Typen unterscheiden zu können. Jedes Device sollte zudem die eigenen Antworten abonnieren um ein mögliches "DELETE"-Event abzufangen. In diesem Falle hat es zu lange für eine Antwort gebraucht (zwischen Antworten >= 30 min), sodass im Backend davon ausgegangen wird, dass es die Umfrage abgebrochen hat. Nun sollte es den eigenen Zustand auf den Anfang der Umfrage zurücksetzen.

### [_**newVote(surveyID : ID!)**_:](#newvotesurveyid--id--newvotesubscriptionpayload)
Über die Subscription von Votes kann ein Device eine Live-Auswertung und Visualisierung der Umfrageergebnisse vollziehen. Bei einem Vote-Objekt sind für das Device folgende Attribute interessant:
* _**context**_ _**:**_ Sollen Antworten nach Context sortiert werden, so kann dies anhand der, in diesem Feld gegebenen, contextID geschehen.
* _**answers**_ _**:**_ In diesem Feld befinden sich alle Antworten des Vote-Objektes. Diese werden für die Auswertung und Visualisierung benötigt (auch hier sollte wieder das “...on Type”-Prinzip genutzt werden).

## Alle Subscriptions:
* [_**userUpdate(userID : ID!)**_](#userupdateuserid--id--userupdatesubscriptionpayload)
* [_**contextUpdate(contextID : ID!)**_](#contextupdatecontextid--id--contextupdatesubscriptionpayload)
* [_**deviceUpdate(deviceID : ID!)**_](#deviceupdatedeviceid--id--deviceupdatesubscriptionpayload)
* [_**answerUpdate(contextID: ID!, deviceID : ID!)**_](#answerupdatecontextid-id-deviceid--id--answerupdatesubscriptionpayload)
* [_**newVote(surveyID : ID!)**_](#newvotesurveyid--id--newvotesubscriptionpayload)

---

### _**userUpdate(userID : ID!) : UserUpdateSubscriptionPayload!**_
* **Rollen** **:** User / Admin.
* **Funktion** **:** Abonniert Änderungen eines Nutzer-Objekts.
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt oder der Nutzer nicht gefunden wurde.
  * **Standard User** **:**  Darf lediglich den eigenen Datensatz abonnieren.
  * **Admin** **:**  Ohne Beschränkung.
* **Input** **:**
  * _**userID**_ -> _**ID!**_ : Die ID des Nutzers, dessen Änderungen abonniert werden sollen.
* **Payload** **:**
  * _**UserUpdateSubscriptionPayload!**_
    * _**event**_ -> _**String!**_ : "UPDATE" bei der Änderung eines oder mehrer Attribute, "DELETE" wenn Nutzer gelöscht wurde.
    * _**changedAttributes**_ -> _**[String!]**_ : Die Attribute, die sich verändert haben, sodass gezielt auf diese Änderungen reagiert werden kann. (Nur bei einem "UPDATE"-Event)
    * _**user**_ -> _**User**_ : Das aktualisierte User-Objekt. (Nur bei einem "UPDATE"-Event)

---

### _**contextUpdate(contextID : ID!) : ContextUpdateSubscriptionPayload!**_
* **Rollen** **:** User / Admin, Device.
* **Funktion** **:** Abonniert Änderungen eines Nutzer-Objekts.
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt oder der Context nicht gefunden wurde.
  * **Device** **:**  Darf lediglich Contexte, in denen er sich befindet, abonnieren.
  * **Standard User** **:**  Darf lediglich Contexte, deren "owner" er ist, abonnieren.
  * **Admin** **:**  Ohne Beschränkung.
* **Input** **:**
  * _**contextID**_ -> _**ID!**_ : Die ID des Contexts, dessen Änderungen abonniert werden sollen.
* **Payload** **:**
  * _**ContextUpdateSubscriptionPayload!**_
    * _**event**_ -> _**String!**_ : "UPDATE" bei der Änderung eines oder mehrer Attribute, "DELETE" wenn Context gelöscht wurde.
    * _**changedAttributes**_ -> _**[String!]**_ : Die Attribute, die sich verändert haben, sodass gezielt auf diese Änderungen reagiert werden kann. (Nur bei einem "UPDATE"-Event)
    * _**stateKey**_ -> _**String**_ : Der key von dem State, der sich geändert hat. (Nur bei einem "UPDATE"-Event und nur wenn ein State hinzugefügt, verändert oder gelöscht wurde -> also "state" in changedAttributes-Array)
    * _**context**_ -> _**Contex**_ : Das aktualisierte Context-Objekt. (Nur bei einem "UPDATE"-Event)

---

### _**deviceUpdate(deviceID : ID!) : DeviceUpdateSubscriptionPayload!**_
* **Rollen** **:** User / Admin, Device.
* **Funktion** **:** Abonniert Änderungen eines Device-Objekts.
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt oder das Device nicht gefunden wurde.
  * **Device** **:**  Darf lediglich das eigene, sowie Devices innerhalb des selben Contexts, abonnieren.
  * **Standard User** **:**  Darf lediglich Devices, deren "owner" er ist, abonnieren.
  * **Admin** **:**  Ohne Beschränkung.
* **Input** **:**
  * _**deviceID**_ -> _**ID!**_ : Die ID des Devices, dessen Änderungen abonniert werden sollen.
* **Payload** **:**
  * _**DeviceUpdateSubscriptionPayload!**_
    * _**event**_ -> _**String!**_ : "UPDATE" bei der Änderung eines oder mehrer Attribute, "DELETE" wenn Device gelöscht wurde.
    * _**changedAttributes**_ -> _**[String!]**_ : Die Attribute, die sich verändert haben, sodass gezielt auf diese Änderungen reagiert werden kann. (Nur bei einem "UPDATE"-Event)
    * _**device**_ -> _**Device**_ : Das aktualisierte Device-Objekt. (Nur bei einem "UPDATE"-Event)

---

### _**answerUpdate(contextID: ID!, deviceID : ID!) : AnswerUpdateSubscriptionPayload!**_
* **Rollen** **:** User / Admin, Device.
* **Funktion** **:** Abonniert alle folgenden Antworten eines Device-Objekts.
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt, das Device / der Context nicht gefunden wurde oder sich das Device nicht in dem Context befindet.
  * **Device** **:**  Darf lediglich die Antworten des eigenen, sowie die von Devices innerhalb des selben Contexts, abonnieren.
  * **Standard User** **:**  Darf lediglich die Antworten von Devices, deren "owner" er ist, abonnieren.
  * **Admin** **:**  Ohne Beschränkung.
* **Input** **:**
  * _**contextID**_ -> _**ID!**_ : Die ID des Contexts, in dem sich das Device befindet. (Um nur Antworten des Devices zu kriegen, welche in diesem Context stattfinden)
  * _**deviceID**_ -> _**ID!**_ : Die ID des Devices, dessen Antworten abonniert werden sollen.
* **Payload** **:**
  * _**AnswerUpdateSubscriptionPayload!**_
    * _**event**_ -> _**String!**_ : "Insert" bei Erstellung einer neuen Antwort, "UPDATE" bei der Änderung einer Antwort, "DELETE" wenn Antwort gelöscht wurde. (Ein "DELETE"-Event wird nur ausgelöst, wenn ein Device eine Umfrage angefangen hat, jedoch zu viel Zeit zwischen den Antworten liegt -> 30min. Dann wird der Answer-Cache im Backend bereinigt da davon ausgegangen wird, dass der Teilnehmer die Umfrage abgebrochen hat.)
    * _**changedAttributes**_ -> _**[String!]**_ : Die Attribute, die sich verändert haben, sodass gezielt auf diese Änderungen reagiert werden kann. (Nur bei einem "UPDATE"-Event)
    * _**answer**_ -> _**Answer**_ : Das neue oder aktualisierte Antwort-Objekt. (Nur bei einem "Insert"- & "UPDATE"-Event)

---

### _**newVote(surveyID : ID!) : NewVoteSubscriptionPayload!**_
* **Rollen** **:** User / Admin, Device.
* **Funktion** **:** Abonniert alle folgenden Votes einer Umfrage.
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt oder die Umfrage nicht gefunden wurde.
  * **Device** **:**  Darf lediglich die Votes einer Survey abonnieren, wenn es sich in einem Context befinden, deren "activeSurvey" die gewünschte Survey ist.
  * **Standard User** **:**  Darf lediglich die Votes von eigenen Surveys abonnieren.
  * **Admin** **:**  Ohne Beschränkung.
* **Input** **:**
  * _**surveyID**_ -> _**ID!**_ : Die ID der Survey, deren neue Votes abonniert werden sollen.
* **Payload** **:**
  * _**NewVoteSubscriptionPayload!**_
    * _**event**_ -> _**String!**_ : "Insert" bei Erstellung eines neuen Vote-Objektes, "DELETE" wenn ein Vote gelöscht wurde.
    * _**surveyId**_ -> _**String!**_ : Die ID der Survey, in der das Vote-Objekt erzeugt wurde. (Falls mehrere Surveys parallel abonniert werden)
    * _**vote**_ -> _**Vote**_ : Das neue Vote-Objekt. (Nur bei einem "Insert"-Event)

---

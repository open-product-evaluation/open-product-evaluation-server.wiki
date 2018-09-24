## _**Sinnvolle Queries für Devices**_
In diesem Abschnitt werden die, für ein Device, nützlichen Query-Möglichkeiten genannt und ihre Verwendungszwecke erläutert. 

### [_**contexts(types: [QuestionType!])**_:](#contextstypes--questiontype--context)
Bevor ein Device sich einem Context zuordnet, kann es über diese Query eine Auflistung aller öffentlicher Contexte anzeigen, sodass sich der Teilnehmer einen Context aussuchen kann. Bei der Auflistung kann bereits auf die Survey innerhalb des Contexts zugegriffen werden, sodass Titel und ggf. Vorschaubilder bereits erreichbar sind. Über den types-Filter kann ein Device zudem die Auswahl auf, von diesem Device, vollständig bearbeitbare Umfragen reduzieren.

### [_**context(contextID : ID!)**_:](#contextcontextid--id--context)
Über diese Query kann ein Device auch private Contexte erreichen, soweit es die ID des Contexts kennt.

### [_**state(contextID : ID!, key : String!)**_:](#statecontextid--id-key--string--state)
Über diese Query kann ein Device gezielt die States des eigenen Contexts erfragen. (Praktisch für eine Kommunikation mit anderen Devices)

### [_**devices(userID : ID)**_:](#devicesuserid--id--device)
Über diese Query erhält ein Device die Informationen aller Devices aus dem selben Context. So können beispielsweise die IDs erfahren werden, um daraufhin die anderen Devices oder deren Antworten zu abonnieren. (Der Parameter userID ist nur für das AdminView relevant!)

### [_**device(deviceID : ID!)**_:](#devicedeviceid--id--device)
Über diese Query kann ein Device direkt Informationen über sich selbst oder ein anderes Device erfragen, solange es sich im selben Context befindet.

### [_**votes(surveyID : ID!)**_:](#votessurveyid--id--vote)
Möchte ein Device eine Live-Visualisierung der Votes oder Antworten machen, so benötigt es zunächst die bereits persistierten Votes als Grundlage. Daraufhin können diese Abonniert werden, um weitere Votes oder Antworten abzufangen und in der Visualisierung zu integrieren.

## Alle Queries:
* [_**users**_:](#users--user)
* [_**user(userID : ID!)**_:](#useruserid--id--user)
* [_**surveys**_:](#surveys--survey)
* [_**survey(surveyID : ID!)**_:](#surveysurveyid--id--survey)
* [_**votes(surveyID : ID!)**_:](#votessurveyid--id--vote)
* [_**contexts(types: [QuestionType!])**_:](#contextstypes--questiontype--context)
* [_**context(contextID : ID!)**_:](#contextcontextid--id--context)
* [_**state(contextID : ID!, key : String!)**_:](#statecontextid--id-key--string--state)
* [_**devices(userID : ID)**_:](#devicesuserid--id--device)
* [_**device(deviceID : ID!)**_:](#devicedeviceid--id--device)

### _**users : [User!]**_
* **Rollen** **:** User / Admin.
* **Funktion** **:** Gibt eine Liste von Nutzern aus.
  * _**Standard User**_  : Gibt lediglich den eigenen Datensatz zurück.
  * _**Admin**_ : Gibt alle angemeldeten User-Datensätze zurück.
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt.
* **Input** **:**
* **Payload** **:**
  * _**[User!]**_ : Liste von Nutzern oder null.

---

### _**user(userID : ID!) : User!**_
* **Rollen** **:** User / Admin.
* **Funktion** **:** Gibt den angeforderten Nutzer aus.
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt oder der Nutzer nicht gefunden wurde.
* **Input** **:**
  * _**userID**_ -> _**ID!**_ : Die Identifikation des angeforderten Nutzers.
* **Payload** **:**
  * _**User!**_ : Das angeforderte Nutzerobjekt.

---

### _**surveys : [Survey!]**_
* **Rollen** **:** User / Admin.
* **Funktion** **:** Gibt eine Liste von Umfragen aus.
  * _**Standard User**_ :  Gibt lediglich die eigenen Umfragen zurück.
  * _**Admin**_ :  Gibt alle vorhandenen Umfragen zurück.
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt.
* **Input** **:**
* **Payload** **:**
  * _**[Survey!]**_ :  Liste von Umfragen oder null.

---

### _**survey(surveyID : ID!) : Survey!**_
* **Rollen** **:** User / Admin.
* **Funktion** **:** Gibt die angeforderte Umfrage aus.
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt oder die Umfrage nicht gefunden wurde.
* **Input** **:**
  * _**surveyID**_ -> _**ID!**_ :  Die Identifikation der angeforderten Umfrage.
* **Payload** **:**
  * _**Survey!**_ :  Das angeforderte Umfragenobjekt.

---

### _**votes(surveyID : ID!) : [Vote!]**_
* **Rollen** **:** User / Admin, Device.
* **Funktion** **:** Gibt eine Liste aller Abstimmungen einer Umfrage aus.
* **Error** **:** Wirft einen Error wenn die Berechtigung fehlt.
  * _**Standard User**_  :  Muss Besitzer der Umfrage sein.
  * _**Device**_ : Muss sich in einem Context befinden, dem diese Umfrage zugeteilt wurde.
* **Input** **:**
  * _**surveyID**_ -> _**ID!**_ : Die Identifikation der angeforderten Umfrage.
* **Payload** **:**
  * _**[Vote!]**_ : Liste von Abstimmungen oder null.

---

### _**contexts(types : [QuestionType!]) : [Context!]**_
* **Rollen** **:** User / Admin, Device.
* **Funktion** **:** Gibt eine Liste von ggf. gefilterten Kontexten aus.
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt.
* **Input** **:**
  * _**types**_ -> _**[QuestionType!]**_ : Filtermöglichkeit nach Fragetypen. Nur Kontexte / Umfragen werden ausgegeben, welche vollständig aus diesen Fragetypen bestehen.
* **Payload** **:**
  * _**[Context!]**_ : Liste von Kontexten oder null.

---

### _**context(contextID : ID!) : Context!**_
* **Rollen** **:** User / Admin, Device.
* **Funktion** **:** Gibt den angeforderten Kontext aus.
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt oder die Umfrage nicht gefunden wurde.
* **Input** **:**
  * _**contextID**_ -> _**ID!**_ : Die Identifikation des angeforderten Kontexts.
* **Payload** **:**
  * _**Context!**_ : Das angeforderte Kontextobjekt.

---

### _**state(contextID : ID!, key : String!) : State!**_
* **Rollen** **:** User / Admin, Device.
* **Funktion** **:** Gibt den angeforderten State (Key-Value Paar) eines Kontexts aus.
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt oder die Umfrage nicht gefunden wurde.
  * _**Standard User**_  : Muss Besitzer des Kontext sein.
  * _**Device**_ : Muss sich in dem angeforderten Context befinden.
* **Input** **:**
  * _**contextID**_ -> _**ID!**_ : Die Identifikation des angeforderten Kontexts.
  * _**key**_ -> _**String!**_ : Der Key, zudem der Value abgefragt wird.
* **Payload** **:**
  * _**State!**_ : Das angeforderte Stateobjekt.

---

### _**devices(userID : ID) : [Device!]**_
* **Rollen** **:** User / Admin, Device.
* **Funktion** **:** Gibt eine Liste von Devices aus (ggf. gefiltert nach Besitzer).
  * _**Standard User**_  : Gibt alle Devices aus, welche dem Nutzer gehören.
  * _Device_ _:_ Gibt neben dem eigenen Device alle Devices, welche sich in dem selben Kontext befinden.
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt.
* **Input** **:**
  * _**userID**_ -> _**ID**_ : Filtermöglichkeit nach Besitzer der Devices.
* **Payload** **:**
  * _**[Device!]**_ : Liste von Devices oder null.

---

### _**device(deviceID : ID!) : Device!**_
* **Rollen** **:** User / Admin, Device.
* **Funktion** **:** Gibt das angeforderte Device aus.
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt oder die Umfrage nicht gefunden wurde.
  * _**Standard User**_ : Muss Besitzer des Devices sein.
  * _**Device**_ : Muss sich in einem Context mit dem angeforderten Device befinden.
* **Input** **:**
  * _**deviceID**_ -> _**ID!**_ : Die Identifikation des angeforderten Devices.
* **Payload** **:**
  * _**Device!**_ : Das angeforderte Deviceobjekt.

---
## _**createUser(data : UserCreateInput!) : UserCreatePayload!**_
* **Rollen** **:** Keine. (Zukünftiger User)
* **Funktion** **:** Erstellt einen User. (Für den AdminView / Kann anschließend Umfragen erstellen und Verwalten)
* **Error** **:**  Wirft einen Error wenn Email bereits vergeben ist.
* **Input** **:**
  * _**data**_ -> _**UserCreateInput!**_
    * _**firstName**_ -> _**String!**_ : Vorname des Nutzers.
    * _**lastName**_ -> _**String!**_ : Nachname des Nutzers.
    * _**email**_ -> _**String!**_ : Email-Adresse des Nutzers.
    * _**password**_ -> _**String!**_ : Passwort für den Nutzeraccount.
* **Payload** **:**
  * _**UserCreatePayload!**_
    * _**user**_ -> _**User!**_ : Das erstellte User-Objekt.
    * _**token**_ -> _**String!**_ : Ein JWT, welches zur Identifikation gilt und im Authorization-Header jedes Aufrufs mitgeschickt werden muss ("Authorization": "Bearer <JWT>").
   
## _**updateUser(data : UserUpdateInput!, userID : ID!) : UserUpdatePayload!**_
* **Rollen** **:** User / Admin.
* **Funktion** **:** Gibt eine Liste von Nutzern aus.
  * _**Standard User**_  : Gibt lediglich den eigenen Datensatz zurück.
  * _**Admin**_ : Gibt alle angemeldeten User-Datensätze zurück.
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt.
* **Input** **:**
* **Payload** **:**
  * _**[User!]**_ : Liste von Nutzern oder null.
    
## _**user(userID : ID!) : User!**_
* **Rollen** **:** User / Admin.
* **Funktion** **:** Gibt den angeforderten Nutzer aus.
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt oder der Nutzer nicht gefunden wurde.
* **Input** **:**
  * _**userID**_ -> _**ID!**_ : Die Identifikation des angeforderten Nutzers.
* **Payload** **:**
  * _**User!**_ : Das angeforderte Nutzerobjekt.

## _**surveys : [Survey!]**_
* **Rollen** **:** User / Admin.
* **Funktion** **:** Gibt eine Liste von Umfragen aus.
  * _**Standard User**_ :  Gibt lediglich die eigenen Umfragen zurück.
  * _**Admin**_ :  Gibt alle vorhandenen Umfragen zurück.
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt.
* **Input** **:**
* **Payload** **:**
  * _**[Survey!]**_ :  Liste von Umfragen oder null.

## _**survey(surveyID : ID!) : Survey!**_
* **Rollen** **:** User / Admin.
* **Funktion** **:** Gibt die angeforderte Umfrage aus.
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt oder die Umfrage nicht gefunden wurde.
* **Input** **:**
  * _**surveyID**_ -> _**ID!**_ :  Die Identifikation der angeforderten Umfrage.
* **Payload** **:**
  * _**Survey!**_ :  Das angeforderte Umfragenobjekt.

## _**votes(surveyID : ID!) : [Vote!]**_
* **Rollen** **:** User / Admin, Device.
* **Funktion** **:** Gibt eine Liste aller Abstimmungen einer Umfrage aus.
* **Error** **:** Wirft einen Error wenn die Berechtigung fehlt.
  * _**Standard User**_  :  Muss Besitzer der Umfrage sein.
  * _**Device**_ : Muss sich in einem Context befinden, dem diese Umfrage zugeteilt wurde.
* **Input** **:**
  * _**surveyID**_ -> _**ID!**_ : Die Identifikation der angeforderten Umfrage.
* **Payload** **:**
  * _**[Vote!]**_ : Liste von Abstimmungen oder null.

## _**contexts(types : [QuestionType!]) : [Context!]**_
* **Rollen** **:** User / Admin, Device.
* **Funktion** **:** Gibt eine Liste von ggf. gefilterten Kontexten aus.
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt.
* **Input** **:**
  * _**types**_ -> _**[QuestionType!]**_ : Filtermöglichkeit nach Fragetypen. Nur Kontexte / Umfragen werden ausgegeben, welche vollständig aus diesen Fragetypen bestehen.
* **Payload** **:**
  * _**[Context!]**_ : Liste von Kontexten oder null.

## _**context(contextID : ID!) : Context!**_
* **Rollen** **:** User / Admin, Device.
* **Funktion** **:** Gibt den angeforderten Kontext aus.
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt oder die Umfrage nicht gefunden wurde.
* **Input** **:**
  * _**contextID**_ -> _**ID!**_ : Die Identifikation des angeforderten Kontexts.
* **Payload** **:**
  * _**Context!**_ : Das angeforderte Kontextobjekt.

## _**state(contextID : ID!, key : String!) : State!**_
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

## _**devices(userID : ID) : [Device!]**_
* **Rollen** **:** User / Admin, Device.
* **Funktion** **:** Gibt eine Liste von Devices aus (ggf. gefiltert nach Besitzer).
  * _**Standard User**_  : Gibt alle Devices aus, welche dem Nutzer gehören.
  * _Device_ _:_ Gibt neben dem eigenen Device alle Devices, welche sich in dem selben Kontext befinden.
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt.
* **Input** **:**
  * _**userID**_ -> _**ID**_ : Filtermöglichkeit nach Besitzer der Devices.
* **Payload** **:**
  * _**[Device!]**_ : Liste von Devices oder null.

## _**device(deviceID : ID!) : Device!**_
* **Rollen** **:** User / Admin, Device.
* **Funktion** **:** Gibt das angeforderte Device aus.
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt oder die Umfrage nicht gefunden wurde.
  * _**Standard User**_ : Muss Besitzer des Devices sein.
  * _**Device**_ : Muss sich in einem Context mit dem angeforderten Device befinden.
* **Input** **:**
  * _**deviceID**_ -> _**ID!**_ : Die Identifikation des angeforderten Devices.
* **Payload** **:**
  * _**Device!**_ : Das angeforderte Deviceobjekt.
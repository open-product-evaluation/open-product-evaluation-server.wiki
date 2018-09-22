## _**createUser(data : UserCreateInput!) : UserCreatePayload!**_
* **Rollen** **:** User / Admin. (Jedoch noch kein JWT erforderlich)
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
* **Funktion** **:** Aktualisiert den angegebenen Nutzer mit übergebenen Daten.
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt oder der Nutzer nicht gefunden wurde.
  * _**Standard User**_  : Darf lediglich das eigene Nutzer-Objekt bearbeiten.
* **Input** **:**
  * _**userID**_ -> _**ID!**_ : Die ID des Nutzers, welcher aktualisiert werden soll.
  * _**data**_ -> _**UserUpdateInput!**_
    * _**firstName**_ -> _**String!**_ : Vorname des Nutzers.
    * _**lastName**_ -> _**String!**_ : Nachname des Nutzers.
    * _**email**_ -> _**String!**_ : Email-Adresse des Nutzers.
    * _**password**_ -> _**String!**_ : Passwort für den Nutzeraccount.
* **Payload** **:**
  * _**UserUpdatePayload!**_
    * _**user**_ -> _**User!**_ : Das erstellte User-Objekt.

## _**deleteUser(userID : ID!) : UserDeletePayload!**_
* **Rollen** **:** User / Admin.
* **Funktion** **:** Löscht den gewünschten Nutzer.
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt oder der Nutzer nicht gefunden wurde.
  * _**Standard User**_  : Darf lediglich das eigene Nutzer-Objekt löschen.
* **Input** **:**
  * _**userID**_ -> _**ID!**_ : Die ID des Nutzers, welcher aktualisiert werden soll.
* **Payload** **:**
  * _**UserDeletePayload!**_
    * _**success**_ -> _**Boolean!**_ : Gibt Auskunft darüber, ob der Löschvorgang erfolgreich war.
    
## _**login(data : LoginInput!) : LoginPayload!**_
* **Rollen** **:** User / Admin. (Jedoch noch kein JWT erforderlich)
* **Funktion** **:** Einloggen des angegebenen Nutzers um das JWT zu erhalten.
* **Error** **:**  Wirft einen Error wenn Email oder Passwort nicht stimmen.
* **Input** **:**
  * _**data**_ -> _**LoginInput!**_
    * _**email**_ -> _**String!**_ : Email-Adresse des Nutzers.
    * _**password**_ -> _**String!**_ : Passwort für den Nutzeraccount.
* **Payload** **:**
  * _**LoginPayload!**_
    * _**user**_ -> _**User!**_ : Das User-Objekt.
    * _**token**_ -> _**String!**_ : Ein JWT, welches zur Identifikation gilt und im Authorization-Header jedes Aufrufs mitgeschickt werden muss ("Authorization": "Bearer <JWT>").

## _**createSurvey(data : SurveyCreateInput!) : SurveyCreatePayload!**_
* **Rollen** **:** User / Admin.
* **Funktion** **:** Erstellt das Rohgerüst einer Umfrage, welcher über ein Update weiter gefüllt werden kann.
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt.
* **Input** **:**
  * _**data**_ -> _**SurveyCreateInput!**_
    * _**title**_ -> _**String!**_ : Titel der Umfrage.
    * _**description**_ -> _**String**_ : Nähere Beschreibung der Umfrage.
    * _**isPublic**_ -> _**Boolean**_ : Angabe, ob die Umfrage öffentlich ist. (Standard = false)
* **Payload** **:**
  * _**SurveyCreatePayload!**_
    * _**survey**_ -> _**Survey!**_ : Das erstellte Umfragen-Objekt.

## _**updateSurvey(data : SurveyUpdateInput!, surveyID : ID!) : SurveyUpdatePayload!**_
* **Rollen** **:** User / Admin.
* **Funktion** **:** Aktualisiert die Grundattribute einer Umfrage. (z.B. isPublic von false auf true)
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt.
  * _**Standard User**_  : Darf lediglich eine eigene Umfrage bearbeiten.
* **Input** **:**
  * _**surveyID**_ -> _**ID!**_ : ID der Survey, welche bearbeitet werden soll.
  * _**data**_ -> _**SurveyUpdateInput!**_
    * _**title**_ -> _**String!**_ : Titel der Umfrage.
    * _**description**_ -> _**String**_ : Nähere Beschreibung der Umfrage.
    * _**isPublic**_ -> _**Boolean**_ : Angabe, ob die Umfrage öffentlich ist. (Standard = false)
    * _**questions**_ -> _**[ID!]**_ : Aktualisierung der Reihenfolge der Fragen innerhalb dieser Umfrage. Die Position der ID einer Frage in diesem Array bestimmt dessen Position in der Umfrage. (Es dürfen und können keine neuen Fragen über dieses Attribut hinzugefügt werden, dafür ist die createQuestion-Mutation)
* **Payload** **:**
  * _**SurveyUpdatePayload!**_
    * _**survey**_ -> _**Survey!**_ : Das erstellte Umfragen-Objekt.

## _**deleteSurvey(surveyID : ID!) : SurveyDeletePayload!**_
* **Rollen** **:** User / Admin.
* **Funktion** **:** Löscht die gewünschte Umfrage.
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt oder der Nutzer nicht gefunden wurde.
  * _**Standard User**_  : Darf lediglich eine eigene Umfragen löschen.
* **Input** **:**
  * _**surveyID**_ -> _**ID!**_ : Die ID der Umfrage, welche gelöscht werden soll.
* **Payload** **:**
  * _**UserDeletePayload!**_
    * _**success**_ -> _**Boolean!**_ : Gibt Auskunft darüber, ob der Löschvorgang erfolgreich war.

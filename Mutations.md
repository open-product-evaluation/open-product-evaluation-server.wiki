## _**Sinnvolle Mutations für Devices**_
In diesem Abschnitt werden die, für ein Device, nützlichen Query-Möglichkeiten genannt und ihre Verwendungszwecke erläutert. 

### [_**updateContext(data : ContextUpdateInput!, contextID : ID!)**_:](#updatecontextdata--contextupdateinput-contextid--id--contextupdatepayload)
Soll ein Steuerungsdevice genutzt werd (siehe Mutation bzw. [Beispielkomposition 2](https://github.com/th-koeln/open-product-evaluation-server/wiki/Beispielkompositionen#komposition-2)), dann kann dieses über diese Mutation jeweils die aktive Frage (activeQuestion) vorgeben, welche anschließend von einem oder allen Evaluations-Devices beantwortet werden soll.

### [_**createState(data : StateCreateInput!, contextID : ID!)**_:](#createstatedata--statecreateinput-contextid--id--statecreatepayload)
Möchten Devices kommunizieren, so können sie in dem aktuellen Context States erstellen, welche zu kommunizierende Daten beinhalten. Haben andere Devices nun den Context abonniert, so erhalten sie eine Nachricht und können mit den State-Daten arbeiten.

### [_**updateState(data : StateUpdateInput!, contextID : ID!)**_:](#updatestatedata--stateupdateinput-contextid--id--stateupdatepayload)
Soll ein State wiederverwendet werden, so ist er mit dieser Mutation einfach neu zu befüllen.

### [_**deleteState(data : StateDeleteInput!, contextID : ID!)**_:](#deletestatedata--statedeleteinput-contextid--id--statedeletepayload)
Zum löschen von veralteten States, welche nicht mehr benötigt werden.

### [_**createDevice(data : DeviceCreateInput!)**_:](#createdevicedata--devicecreateinput--devicecreatepayload)
Die erste Mutation die ein zukünftiges Device machen muss, um sich am Backend zu registrieren.

### [_**updateDevice(data : DeviceUpdateInput!, deviceID : ID!)**_:](#updatedevicedata--deviceupdateinput-deviceid--id--deviceupdatepayload)
Über diese Mutation kann sich ein Device einem aktiven Context zuordnen um dessen Umfrage zu beantworten (context-Attribut). Weiterhin können hierüber die Besitzer (User) des Devices festgelegt werden, sodass es über das AdminView neuen Contexten zugewiesen werden kann. Hierzu kann weiterhin der Name des Devices geändert werden, sodass eine Wiedererkennung im AdminView ermöglicht wird.

### [_**deleteDevice(deviceID : ID!)**_:](#deletedevicedeviceid--id--devicedeletepayload)
Wird ein Device nicht mehr benötigt, so sollte dieses aus dem Backend entfernt werden.

### [_**createAnswer(data : AnswerCreateInput!)**_:](#createanswerdata--answercreateinput--answercreatepayload)
Möchte ein Device eine Umfrage beantworten, so muss dieses mithilfe dieser Mutation für jede Frage einzeln eine Antwort abschicken.

## Alle Mutations:
* [_**createUser(data : UserCreateInput!)**_](#createuserdata--usercreateinput--usercreatepayload)
* [_**updateUser(data : UserUpdateInput!, userID : ID!)**_](#updateuserdata--userupdateinput-userid--id--userupdatepayload)
* [_**deleteUser(userID : ID!)**_](#deleteuseruserid--id--userdeletepayload)
* [_**login(data : LoginInput!)**_](#logindata--logininput--loginpayload)
* [_**createSurvey(data : SurveyCreateInput!)**_](#createsurveydata--surveycreateinput--surveycreatepayload)
* [_**updateSurvey(data : SurveyUpdateInput!, surveyID : ID!)**_](#updatesurveydata--surveyupdateinput-surveyid--id--surveyupdatepayload)
* [_**deleteSurvey(surveyID : ID!)**_](#deletesurveysurveyid--id--surveydeletepayload)
* [_**createBonusImage(data : BonusImageCreateInput!, image : Upload!)**_](#createbonusimagedata--bonusimagecreateinput-image--upload--bonusimagecreatepayload)
* [_**updateBonusImage(data : BonusImageUpdateInput!, imageID : ID!)**_](#updatebonusimagedata--bonusimageupdateinput-imageid--id--bonusimageupdatepayload)
* [_**deleteBonusImage(imageID : ID!)**_](#deletebonusimageimageid--id--bonusimagedeletepayload)
* [_**createQuestion(data : QuestionCreateInput!)**_](#createquestiondata--questioncreateinput--questioncreatepayload)
* [_**updateQuestion(data : QuestionUpdateInput!, questionID : ID!)**_](#updatequestiondata--questionupdateinput-questionid--id--questionupdatepayload)
* [_**deleteQuestion(questionID : ID!)**_](#deletequestionquestionid--id--questiondeletepayload)
* [_**createItem(data : ItemCreateInput!, questionID : ID!)**_](#createitemdata--itemcreateinput-questionid--id--itemcreatepayload)
* [_**updateItem(data : ItemUpdateInput!, questionID : ID!, itemID : ID!)**_](#updateitemdata--itemupdateinput-questionid--id-itemid--id--itemupdatepayload)
* [_**deleteItem(questionID : ID!, itemID : ID!)**_](#deleteitemquestionid--id-itemid--id--itemdeletepayload)
* [_**createLabel(data : LabelCreateInput!, questionID : ID!)**_](#createlabeldata--labelcreateinput-questionid--id--labelcreatepayload)
* [_**updateLabel(data : LabelUpdateInput!, questionID : ID!, labelID : ID!)**_](#updatelabeldata--labelupdateinput-questionid--id-labelid--id--labelupdatepayload)
* [_**deleteLabel(questionID : ID!, labelID : ID!)**_](#deletelabelquestionid--id-labelid--id--labeldeletepayload)
* [_**createChoice(data : ChoiceDescriptionCreateInput!, questionID : ID!)**_](#createchoicedata--choicedescriptioncreateinput-questionid--id--choicedescriptioncreatepayload)
* [_**updateChoice(data : ChoiceDescriptionUpdateInput!, questionID : ID!, choiceID : ID!)**_](#updatechoicedata--choicedescriptionupdateinput-questionid--id-choiceid--id--choicedescriptionupdatepayload)
* [_**deleteChoice(questionID : ID!, choiceID : ID!)**_](#deletechoicequestionid--id-choiceid--id--choicedescriptiondeletepayload)
* [_**createContext(data : ContextCreateInput)**_](#createcontextdata--contextcreateinput--contextcreatepayload)
* [_**updateContext(data : ContextUpdateInput!, contextID : ID!)**_](#updatecontextdata--contextupdateinput-contextid--id--contextupdatepayload)
* [_**deleteContext(contextID : ID!)**_](#deletecontextcontextid--id--contextdeletepayload)
* [_**createState(data : StateCreateInput!, contextID : ID!)**_](#createstatedata--statecreateinput-contextid--id--statecreatepayload)
* [_**updateState(data : StateUpdateInput!, contextID : ID!)**_](#updatestatedata--stateupdateinput-contextid--id--stateupdatepayload)
* [_**deleteState(data : StateDeleteInput!, contextID : ID!)**_](#deletestatedata--statedeleteinput-contextid--id--statedeletepayload)
* [_**createDevice(data : DeviceCreateInput!)**_](#createdevicedata--devicecreateinput--devicecreatepayload)
* [_**updateDevice(data : DeviceUpdateInput!, deviceID : ID!)**_](#updatedevicedata--deviceupdateinput-deviceid--id--deviceupdatepayload)
* [_**deleteDevice(deviceID : ID!)**_](#deletedevicedeviceid--id--devicedeletepayload)
* [_**createAnswer(data : AnswerCreateInput!)**_](#createanswerdata--answercreateinput--answercreatepayload)

---

### _**createUser(data : UserCreateInput!) : UserCreatePayload!**_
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

---

### _**updateUser(data : UserUpdateInput!, userID : ID!) : UserUpdatePayload!**_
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
    * _**user**_ -> _**User!**_ : Das aktualisierte User-Objekt.

---

### _**deleteUser(userID : ID!) : UserDeletePayload!**_
* **Rollen** **:** User / Admin.
* **Funktion** **:** Löscht den gewünschten Nutzer.
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt oder der Nutzer nicht gefunden wurde.
  * _**Standard User**_  : Darf lediglich das eigene Nutzer-Objekt löschen.
* **Input** **:**
  * _**userID**_ -> _**ID!**_ : Die ID des Nutzers, welcher aktualisiert werden soll.
* **Payload** **:**
  * _**UserDeletePayload!**_
    * _**success**_ -> _**Boolean!**_ : Gibt Auskunft darüber, ob der Löschvorgang erfolgreich war.
    
---

### _**login(data : LoginInput!) : LoginPayload!**_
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

---

### _**createSurvey(data : SurveyCreateInput!) : SurveyCreatePayload!**_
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

---

### _**updateSurvey(data : SurveyUpdateInput!, surveyID : ID!) : SurveyUpdatePayload!**_
* **Rollen** **:** User / Admin.
* **Funktion** **:** Aktualisiert die Grundattribute einer Umfrage. (z.B. isPublic von false auf true)
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt oder die Umfrage nicht gefunden wurde.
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
    * _**survey**_ -> _**Survey!**_ : Das aktualisierte Umfragen-Objekt.

---

### _**deleteSurvey(surveyID : ID!) : SurveyDeletePayload!**_
* **Rollen** **:** User / Admin.
* **Funktion** **:** Löscht die gewünschte Umfrage.
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt oder die Umfrage nicht gefunden wurde.
  * _**Standard User**_  : Darf lediglich eine eigene Umfragen löschen.
* **Input** **:**
  * _**surveyID**_ -> _**ID!**_ : Die ID der Umfrage, welche gelöscht werden soll.
* **Payload** **:**
  * _**UserDeletePayload!**_
    * _**success**_ -> _**Boolean!**_ : Gibt Auskunft darüber, ob der Löschvorgang erfolgreich war.

---

### _**createBonusImage(data : BonusImageCreateInput!, image : Upload!) : BonusImageCreatePayload!**_
* **Rollen** **:** User / Admin.
* **Funktion** **:** Fügt einer Umfrage ein Zusatzbild hinzu. (z.B. Vorschaubild)
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt.
  * _**Standard User**_  : Darf Bilder lediglich einer eigenen Umfrage hinzufügen.
* **Input** **:**
  * _**image**_ -> _**Upload!**_ : Ein Multipart-Upload des Bildes.
  * _**data**_ -> _**BonusImageCreateInput!**_
    * _**surveyID**_ -> _**ID!**_ : ID der Umfrage, welcher das Bild hinzugefügt werden soll.
    * _**tags**_ -> _**[String!]**_ : Ein Array von Tags, über welche die gewünschten Verwendungszwecke des Bildes identifizierbar sind. (z.B. "preview")
* **Payload** **:**
  * _**BonusImageCreatePayload!**_
    * _**image**_ -> _**ImageData!**_ : Das erstellte Bild Daten-Objekt.

---

### _**updateBonusImage(data : BonusImageUpdateInput!, imageID : ID!) : BonusImageUpdatePayload!**_
* **Rollen** **:** User / Admin.
* **Funktion** **:** Aktualisiert das gewünschte Bild Daten-Objekt.
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt oder das Bild nicht gefunden wurde.
  * _**Standard User**_  : Darf lediglich ein eigenes Bild bearbeiten.
* **Input** **:**
  * _**imageID**_ -> _**ID!**_ : ID des Bildes, welches bearbeitet werden soll.
  * _**data**_ -> _**BonusImageUpdateInput!**_
     * _**tags**_ -> _**[String!]**_ : Ein Array von Tags, über welche die gewünschten Verwendungszwecke des Bildes identifizierbar sind. (z.B. "preview")
* **Payload** **:**
  * _**BonusImageUpdatePayload!**_
    * _**image**_ -> _**ImageData!**_ : Das aktualisierte Bild Daten-Objekt.

---

### _**deleteBonusImage(imageID : ID!) : BonusImageDeletePayload!**_
* **Rollen** **:** User / Admin.
* **Funktion** **:** Löscht das gewünschte Bild Daten-Objekt.
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt oder das Bild nicht gefunden wurde.
  * _**Standard User**_  : Darf lediglich eigene Bilder löschen.
* **Input** **:**
  * _**imageID**_ -> _**ID!**_ : Die ID des Bildes, welches gelöscht werden soll.
* **Payload** **:**
  * _**BonusImageDeletePayload!**_
    * _**success**_ -> _**Boolean!**_ : Gibt Auskunft darüber, ob der Löschvorgang erfolgreich war.

---

### _**createQuestion(data : QuestionCreateInput!) : QuestionCreatePayload!**_
* **Rollen** **:** User / Admin.
* **Funktion** **:** Erstellt eine neue Frage und fügt diese einer Umfrage hinzu.
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt oder die Umfrage nicht gefunden wurde.
  * _**Standard User**_  : Darf Fragen lediglich einer eigenen Umfrage hinzufügen.
* **Input** **:**
  * _**data**_ -> _**QuestionCreateInput!**_
    * _**surveyID**_ -> _**ID!**_ : ID der Umfrage, welcher die Frage hinzugefügt werden soll.
    * _**value**_ -> _**String**_ : Der Fragetext / Die textliche Frage selbst. (z.B. "Mögen sie diesen Prototypen?")
    * _**description**_ -> _**String**_ : Eine Erweiterung des Fragetextes, in welchem der Sachverhalt genauer erläutert werden kann, bzw. weitere Hintergrundinformationen gegeben werden können.
    * _**type**_ -> _**QuestionType!**_ : Der Typ der Frage.
* **Payload** **:**
  * _**QuestionCreatePayload!**_
    * _**question**_ -> _**Question!**_ : Das erstellte Frage-Objekt.

---

### _**updateQuestion(data : QuestionUpdateInput!, questionID : ID!) : QuestionUpdatePayload!**_
* **Rollen** **:** User / Admin.
* **Funktion** **:** Aktualisiert das gewünschte Frage-Objekt.
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt oder die Frage nicht gefunden wurde.
  * _**Standard User**_  : Darf lediglich eine eigene Frage bearbeiten.
* **Input** **:**
  * _**questionID**_ -> _**ID!**_ : ID der Frage, welche bearbeitet werden soll.
  * _**data**_ -> _**QuestionUpdateInput!**_
    * _**value**_ -> _**String**_ :  Der Fragetext / Die textliche Frage selbst. (z.B. "Mögen sie diesen Prototypen?")
    * _**description**_ -> _**String**_ :  Eine Erweiterung des Fragetextes, in welchem der Sachverhalt genauer erläutert werden kann, bzw. weitere Hintergrundinformationen gegeben werden können.
    * _**type**_ -> _**QuestionType**_ :  Der Typ der Frage.
    * _**stepSize**_ -> _**Float**_ :  Die Schrittgröße, welche die Antwortmöglichkeiten zwischen min und max eingrenzt. (Für Regulator-Questions)
    * _**min**_ -> _**Float**_ :  Die untere Grenze eines möglichen Ratings. (z.B. kleinster Wert des Sliders, für Regulator-Questions)
    * _**max**_ -> _**Float**_ :  Die obere Grenze eines möglichen Ratings. (z.B. kleinster Wert des Sliders, für Regulator-Questions)
    * _**regulatorDefault**_ -> _**Float**_ :  Der Standardwert. (z.B. als Anfangszustand eines Sliders, für Regulator-Questions)
    * _**choiceDefault**_ -> _**ID**_ :  Die ID der, vom Umfragenersteller vorgegebenen, Standardantwort. (Für Choice-Questions)
    * _**likeIcon**_ -> _**Upload**_ :  Das Bild, welches als Like-Icon vom Umfragenersteller vorgegeben wird. (Hier der Multipart-Upload, für Like- und LikeDislike-Questions)
    * _**dislikeIcon**_ -> _**Upload**_ :  Das Bild, welches als Dislike-Icon vom Umfragenersteller vorgegeben wird. (Hier der Multipart-Upload, für LikeDislike-Questions)
* **Payload** **:**
  * _**QuestionUpdatePayload!**_
    * _**question**_ -> _**Question!**_ : Das aktualisierte Frage-Objekt.

---

### _**deleteQuestion(questionID : ID!) : QuestionDeletePayload!**_
* **Rollen** **:** User / Admin.
* **Funktion** **:** Löscht das gewünschte Frage-Objekt.
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt oder die Frage nicht gefunden wurde.
  * _**Standard User**_  : Darf lediglich eigene Fragen löschen.
* **Input** **:**
  * _**questionID**_ -> _**ID!**_ : Die ID der Frage, welche gelöscht werden soll.
* **Payload** **:**
  * _**QuestionDeletePayload!**_
    * _**success**_ -> _**Boolean!**_ : Gibt Auskunft darüber, ob der Löschvorgang erfolgreich war.

---

### _**createItem(data : ItemCreateInput!, questionID : ID!) : ItemCreatePayload!**_
* **Rollen** **:** User / Admin.
* **Funktion** **:** Erstellt ein neues Item und fügt dieses einer Frage hinzu.
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt oder die Frage nicht gefunden wurde.
  * _**Standard User**_  : Darf Items lediglich einer eigenen Frage hinzufügen.
* **Input** **:**
  * _**questionID**_ -> _**ID!**_ : ID der Frage, welcher das neue Item hinzugefügt werden soll.
  * _**data**_ -> _**ItemCreateInput!**_
    * _**image**_ -> _**Upload**_ : Multipart-Upload des Bildes, welches zu dem Item zugeordnet werden soll.
    * _**label**_ -> _**String**_ : Die Beschriftung des Items (z.B. "Erster Prototyp der UI")
* **Payload** **:**
  * _**ItemCreatePayload!**_
    * _**item**_ -> _**Item!**_ : Das erstellte Item-Objekt.

---

### _**updateItem(data : ItemUpdateInput!, questionID : ID!, itemID : ID!) : ItemUpdatePayload!**_
* **Rollen** **:** User / Admin.
* **Funktion** **:** Aktualisiert das gewünschte Item-Objekt.
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt oder die Frage oder das Item nicht gefunden wurde.
  * _**Standard User**_  : Darf lediglich ein Item einer eigenen Frage bearbeiten.
* **Input** **:**
  * _**questionID**_ -> _**ID!**_ : ID der Frage, in welcher sich das Item befindet.
  * _**itemID**_ -> _**ID!**_ : ID des Items, welches bearbeitet werden soll.
  * _**data**_ -> _**ItemUpdateInput!**_
    * _**image**_ -> _**Upload**_ : Multipart-Upload des Bildes, welches zu dem Item zugeordnet werden soll.
    * _**label**_ -> _**String**_ : Die Beschriftung des Items (z.B. "Erster Prototyp der UI")
* **Payload** **:**
  * _**ItemUpdatePayload!**_
    * _**item**_ -> _**Item!**_ : Das aktualisierte Item-Objekt.

---

### _**deleteItem(questionID : ID!, itemID : ID!) : ItemDeletePayload!**_
* **Rollen** **:** User / Admin.
* **Funktion** **:** Löscht das gewünschte Item-Objekt.
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt oder die Frage oder das Item nicht gefunden wurde.
  * _**Standard User**_  : Darf lediglich eigene Items löschen.
* **Input** **:**
  * _**questionID**_ -> _**ID!**_ : ID der Frage, in welcher sich das Item befindet.
  * _**itemID**_ -> _**ID!**_ : ID des Items, welches gelöscht werden soll.
* **Payload** **:**
  * _**ItemDeletePayload!**_
    * _**success**_ -> _**Boolean!**_ : Gibt Auskunft darüber, ob der Löschvorgang erfolgreich war.

---

### _**createLabel(data : LabelCreateInput!, questionID : ID!) : LabelCreatePayload!**_
* **Rollen** **:** User / Admin.
* **Funktion** **:** Erstellt ein neues Label und fügt dieses einer Frage hinzu.
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt oder die Frage nicht gefunden wurde.
  * _**Standard User**_  : Darf Labels lediglich einer eigenen Frage hinzufügen.
* **Input** **:**
  * _**questionID**_ -> _**ID!**_ : ID der Frage, welcher das neue Label hinzugefügt werden soll.
  * _**data**_ -> _**LabelCreateInput!**_
    * _**image**_ -> _**Upload**_ : Multipart-Upload des Bildes, welches zu dem Label zugeordnet werden soll.
    * _**label**_ -> _**String**_ : Die schriftliche Form der Markierung. (z.B. "Finde ich gut", "Finde ich nicht gut")
    * _**value**_ -> _**Float**_ : Der Wert, an dem die Markierung platziert werden soll.
* **Payload** **:**
  * _**LabelCreatePayload!**_
    * _**label**_ -> _**Label!**_ : Das erstellte Label-Objekt.

---

### _**updateLabel(data : LabelUpdateInput!, questionID : ID!, labelID : ID!) : LabelUpdatePayload!**_
* **Rollen** **:** User / Admin.
* **Funktion** **:** Aktualisiert das gewünschte Label-Objekt.
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt oder die Frage oder das Lebl nicht gefunden wurde.
  * _**Standard User**_  : Darf lediglich ein Label einer eigenen Frage bearbeiten.
* **Input** **:**
  * _**questionID**_ -> _**ID!**_ : ID der Frage, in welcher sich das Label befindet.
  * _**labelID**_ -> _**ID!**_ : ID des Labels, welches bearbeitet werden soll.
  * _**data**_ -> _**LabelUpdateInput!**_
    * _**image**_ -> _**Upload**_ : Multipart-Upload des Bildes, welches zu dem Item zugeordnet werden soll.
    * _**label**_ -> _**String**_ : Die schriftliche Form der Markierung. (z.B. "Finde ich gut", "Finde ich nicht gut")
    * _**value**_ -> _**Float**_ : Der Wert, an dem die Markierung platziert werden soll.
* **Payload** **:**
  * _**LabelUpdatePayload!**_
    * _**label**_ -> _**Label!**_ : Das aktualisierte Item-Objekt.

---

### _**deleteLabel(questionID : ID!, labelID : ID!) : LabelDeletePayload!**_
* **Rollen** **:** User / Admin.
* **Funktion** **:** Löscht das gewünschte Label-Objekt.
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt oder die Frage oder das Label nicht gefunden wurde.
  * _**Standard User**_  : Darf lediglich eigene Labels löschen.
* **Input** **:**
  * _**questionID**_ -> _**ID!**_ : ID der Frage, in welcher sich das Label befindet.
  * _**labelID**_ -> _**ID!**_ : ID des Labels, welches gelöscht werden soll.
* **Payload** **:**
  * _**LabelDeletePayload!**_
    * _**success**_ -> _**Boolean!**_ : Gibt Auskunft darüber, ob der Löschvorgang erfolgreich war.

---

### _**createChoice(data : ChoiceDescriptionCreateInput!, questionID : ID!) : ChoiceDescriptionCreatePayload!**_
* **Rollen** **:** User / Admin.
* **Funktion** **:** Erstellt eine neue Auswahlmöglichkeit (Choice) und fügt diese einer Frage hinzu.
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt oder die Frage nicht gefunden wurde.
  * _**Standard User**_  : Darf Auswahlmöglichkeiten lediglich einer eigenen Frage hinzufügen.
* **Input** **:**
  * _**questionID**_ -> _**ID!**_ : ID der Frage, welcher die neue Auswahlmöglichkeit hinzugefügt werden soll.
  * _**data**_ -> _**ChoiceDescriptionCreateInput!**_
    * _**image**_ -> _**Upload**_ : Multipart-Upload des Bildes, welches zu der Auswahlmöglichkeit zugeordnet werden soll.
    * _**label**_ -> _**String**_ : Eine textliche Repräsentation der Auswahlmöglichkeit (z.B. "Finde ich gut", "Finde ich nicht gut")
    * _**code**_ -> _**String**_ : Eine Kurzform des Labels, welche für die Zuordnung innerhalb einer Visualisierung genutzt werden kann.
* **Payload** **:**
  * _**ChoiceDescriptionCreatePayload!**_
    * _**choice**_ -> _**ChoiceDescription!**_ : Das erstellte Choice-Objekt.

---

### _**updateChoice(data : ChoiceDescriptionUpdateInput!, questionID : ID!, choiceID : ID!) : ChoiceDescriptionUpdatePayload!**_
* **Rollen** **:** User / Admin.
* **Funktion** **:** Aktualisiert das gewünschte Choice-Objekt.
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt oder die Frage oder die Auswahlmöglichkeit (Choice) nicht gefunden wurde.
  * _**Standard User**_  : Darf lediglich eine Auswahlmöglichkeit einer eigenen Frage bearbeiten.
* **Input** **:**
  * _**questionID**_ -> _**ID!**_ : ID der Frage, in welcher sich die Auswahlmöglichkeit befindet.
  * _**choiceID**_ -> _**ID!**_ : ID der Auswahlmöglichkeit, welche bearbeitet werden soll.
  * _**data**_ -> _**ChoiceDescriptionUpdateInput!**_
    * _**image**_ -> _**Upload**_ : Multipart-Upload des Bildes, welches zu der Auswahlmöglichkeit zugeordnet werden soll.
    * _**label**_ -> _**String**_ : Eine textliche Repräsentation der Auswahlmöglichkeit (z.B. "Finde ich gut", "Finde ich nicht gut")
    * _**code**_ -> _**String**_ : Eine Kurzform des Labels, welche für die Zuordnung innerhalb einer Visualisierung genutzt werden kann.
* **Payload** **:**
  * _**ChoiceDescriptionUpdatePayload!**_
    * _**choice**_ -> _**ChoiceDescription!**_ : Das aktualisierte Choice-Objekt.

---

### _**deleteChoice(questionID : ID!, choiceID : ID!) : ChoiceDescriptionDeletePayload!**_
* **Rollen** **:** User / Admin.
* **Funktion** **:** Löscht das gewünschte Choice-Objekt.
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt oder die Frage oder die Auswahlmöglichkeit nicht gefunden wurde.
  * _**Standard User**_  : Darf lediglich eigene Auswahlmöglichkeiten löschen.
* **Input** **:**
  * _**questionID**_ -> _**ID!**_ : ID der Frage, in welcher sich die Auswahlmöglichkeit befindet.
  * _**choiceID**_ -> _**ID!**_ : ID der Auswahlmöglichkeit, welche gelöscht werden soll.
* **Payload** **:**
  * _**ChoiceDescriptionDeletePayload!**_
    * _**success**_ -> _**Boolean!**_ : Gibt Auskunft darüber, ob der Löschvorgang erfolgreich war.

---

### _**createContext(data : ContextCreateInput) : ContextCreatePayload!**_
* **Rollen** **:** User / Admin.
* **Funktion** **:** Erstellt einen neuen Context.
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt.
* **Input** **:**
* _**data**_ -> _**ContextCreateInput!**_
  * _**name**_ -> _**String**_ : Name des Contexts.
* **Payload** **:**
  * _**ContextCreatePayload!**_
    * _**context**_ -> _**Context!**_ : Das erstellte Context-Objekt.

---

### _**updateContext(data : ContextUpdateInput!, contextID : ID!) : ContextUpdatePayload!**_
* **Rollen** **:** User / Admin, Device.
* **Funktion** **:** Aktualisiert das gewünschte Context-Objekt.
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt oder der Context nicht gefunden wurde.
  * _**Standard User**_  : Darf lediglich Contexts bearbeiten, deren "owner" er ist. Hier jedoch alle Attribute.
  * _**Device**_  : Darf lediglich das activeQuestion Attribut von dem Context bearbeiten, in welchem es sich befindet.
* **Input** **:**
  * _**contextID**_ -> _**ID!**_ : ID des Contexts, welcher bearbeitet werden soll.
  * _**data**_ -> _**ContextUpdateInput!**_
    * _**name**_ -> _**String**_ : Name des Contexts.
    * _**owners**_ -> _**[ID!]**_ : Ein Array von User-IDs, welche anschließend zu Besitzern des Contexts ernannt werden und diesen nun bearbeiten können.
    * _**activeSurvey**_ -> _**ID**_ : Die ID der Umfrage, welche anschließend im Context beantwortet werden soll.
    * _**activeQuestion**_ -> _**ID**_ : Die ID der Frage (aus der activeSurvey), welche als aktive Frage des Contexts gesetzt werden soll.
* **Payload** **:**
  * _**ContextUpdatePayload!**_
    * _**context**_ -> _**Context!**_ : Das aktualisierte Context-Objekt.

---

### _**deleteContext(contextID : ID!) : ContextDeletePayload!**_
* **Rollen** **:** User / Admin.
* **Funktion** **:** Löscht das gewünschte Context-Objekt.
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt oder der Context nicht gefunden wurde.
  * _**Standard User**_  : Darf lediglich Contexts löschen, deren "owner" er ist.
* **Input** **:**
  * _**contextID**_ -> _**ID!**_ : ID des Contexts, welcher gelöscht werden soll.
* **Payload** **:**
  * _**ContextDeletePayload!**_
    * _**success**_ -> _**Boolean!**_ : Gibt Auskunft darüber, ob der Löschvorgang erfolgreich war.
    
---

### _**createState(data : StateCreateInput!, contextID : ID!) : StateCreatePayload!**_
* **Rollen** **:** Device.
* **Funktion** **:** Erstellt einen neuen State, innerhalb eines Contexts.
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt oder der Context nicht gefunden wurde.
  * _**Device**_  : Darf lediglich States in Contexten erstellen, in denen es sich befindet.
* **Input** **:**
  * _**contextID**_ -> _**ID!**_ : ID des Contexts, dem der State hinzugefügt werden soll.
  * _**data**_ -> _**StateCreateInput!**_
    * _**key**_ -> _**String**_ : Der Key, unter welchem ein Wert erreichbar sein soll.
    * _**value**_ -> _**String**_ : Der eigentliche Wert, welcher gespeichert werden soll.
* **Payload** **:**
  * _**StateCreatePayload!**_
    * _**state**_ -> _**State!**_ : Das erstellte State-Objekt.
   
---
 
### _**updateState(data : StateUpdateInput!, contextID : ID!) : StateUpdatePayload!**_
* **Rollen** **:** Device.
* **Funktion** **:** Aktualisiert das gewünschte State-Objekt.
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt oder der Context oder State nicht gefunden wurde.
  * _**Device**_  : Darf lediglich States in Contexten bearbeiten, in denen es sich befindet.
* **Input** **:**
  * _**contextID**_ -> _**ID!**_ : ID des Contexts, dessen State bearbeitet werden soll.
  * _**data**_ -> _**StateUpdateInput!**_
    * _**key**_ -> _**String**_ : Der Key, unter welchem der Wert, welcher bearbeitet werden soll, erreichbar ist.
    * _**value**_ -> _**String**_ : Der eigentliche Wert, welcher bearbeitet werden soll.
* **Payload** **:**
  * _**StateUpdatePayload!**_
    * _**state**_ -> _**State!**_ : Das aktualisierte State-Objekt.
  
---
  
### _**deleteState(data : StateDeleteInput!, contextID : ID!) : StateDeletePayload!**_
* **Rollen** **:** Device.
* **Funktion** **:** Löscht das gewünschte State-Objekt.
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt oder der Context nicht gefunden wurde.
  * _**Device**_  : Darf lediglich Contexts löschen, deren "owner" er ist.
* **Input** **:**
  * _**contextID**_ -> _**ID!**_ : ID des Contexts, welcher gelöscht werden soll.
  * _**data**_ -> _**StateDeleteInput!**_ : ID des Contexts, welcher gelöscht werden soll.
    * _**key**_ -> _**String**_ : Der Key von dem Wert, welcher gelöscht werden soll.
* **Payload** **:**
  * _**ContextDeletePayload!**_
    * _**success**_ -> _**Boolean!**_ : Gibt Auskunft darüber, ob der Löschvorgang erfolgreich war.

---

### _**createDevice(data : DeviceCreateInput!) : DeviceCreatePayload!**_
* **Rollen** **:** Device.
* **Funktion** **:** Erstellt ein neues Device.
* **Error** **:** 
* **Input** **:**
  * _**data**_ -> _**DeviceCreateInput!**_
    * _**name**_ -> _**String!**_ : Der Name des Device. (Vorwiegend für eine Wiedererkennung im AdminView, falls das Device einem oder mehreren Nutzern zugeordnet wird und auch diese es bearbeiten können)
* **Payload** **:**
  * _**StateCreatePayload!**_
    * _**device**_ -> _**Device!**_ : Das erstellte Device-Objekt.
    * _**token**_ -> _**String!**_ : Ein JWT, welches zur Identifikation gilt und im Authorization-Header jedes Aufrufs mitgeschickt werden muss ("Authorization": "Bearer <JWT>").

---

### _**updateDevice(data : DeviceUpdateInput!, deviceID : ID!) : DeviceUpdatePayload!**_
* **Rollen** **:** Device, User / Admin.
* **Funktion** **:** Aktualisiert das gewünschte Device-Objekt.
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt oder das Device nicht gefunden wurde.
  * _**Device**_  : Darf lediglich das eigene Device-Objekt bearbeiten.
  * _**Standard User**_  : Darf lediglich Devices bearbeiten, deren "owner" er ist.
* **Input** **:**
  * _**deviceID**_ -> _**ID!**_ : ID des Devices, welches bearbeitet werden soll.
  * _**data**_ -> _**DeviceUpdateInput!**_
    * _**name**_ -> _**String**_ : Der Name des Device. (Vorwiegend für eine Wiedererkennung im AdminView, falls das Device einem oder mehreren Nutzern zugeordnet wird und auch diese es bearbeiten können)
    * _**context**_ -> _**ID**_ : Die ID des Contexts, welchem das Device zugeordnet werden soll.
     * _**owners**_ -> _**[ID!]**_ : Ein Array von User-IDs, welche anschließend zu Besitzern des Devices ernannt werden und dieses nun bearbeiten können.
* **Payload** **:**
  * _**DeviceUpdatePayload!**_
    * _**device**_ -> _**Device!**_ : Das aktualisierte Device-Objekt.

---

### _**deleteDevice(deviceID : ID!) : DeviceDeletePayload!**_
* **Rollen** **:** Device, User / Admin.
* **Funktion** **:** Löscht das gewünschte Device-Objekt.
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt oder das Device nicht gefunden wurde.
  * _**Device**_  : Darf lediglich das eigene Device-Objekt löschen.
  * _**Standard User**_  : Darf lediglich Devices löschen, deren "owner" er ist.
* **Input** **:**
  * _**deviceID**_ -> _**ID!**_ : ID des Devices, welches gelöscht werden soll.
* **Payload** **:**
  * _**DeviceDeletePayload!**_
    * _**success**_ -> _**Boolean!**_ : Gibt Auskunft darüber, ob der Löschvorgang erfolgreich war.

---

### _**createAnswer(data : AnswerCreateInput!) : AnswerCreatePayload!**_
* **Rollen** **:** Device.
* **Funktion** **:** Erstellt die Antwort auf eine Frage einer Umfrage.
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt oder das Device nicht gefunden wurde.
  * _**Device**_  : Darf lediglich auf Umfragen antworten, welche als activeSurvey dem Context zugeordnet wurden, in welchem sich das Device befindet.
* **Input** **:**
  * _**data**_ -> _**AnswerCreateInput!**_
    * _**questionID**_ -> _**ID!**_ : Die ID der Frage, welche beantwortet wird.
    * _**favoriteItem**_ -> _**ID**_ : Die ID des favorisierten Items. (Nur falls Frage vom Typ "FavoriteQuestion")
    * _**liked**_ -> _**Boolean**_ : Antwort auf "Like-" oder "LikeDislikeQuestion".
    * _**choice**_ -> _**ID**_ : Die ID der ausgewählten Choice. (Nur falls Frage vom Typ "ChoiceQuestion")
    * _**rankedItems**_ -> _**[ID!]**_ : Die sortierten IDs der Items, welche es zu evaluieren galt. (Nur falls Frage vom Typ "RankingQuestion")
    * _**rating**_ -> _**Float**_ : Der ausgewählte Wert zwischen min und max, welcher mit der stepSize konform ist. (Nur falls Frage vom Typ "RegulatorQuestion")
* **Payload** **:**
  * _**AnswerCreatePayload!**_
    * _**answer**_ -> _**Answer!**_ : Das erstellte Answer-Objekt.
    * _**voteCreated**_ -> _**Boolean!**_ : Gibt Auskunft darüber, ob durch diese Antwort bereits ein Vote erstellt wurde. (Antworten werden auf dem Server gecached und nachdem alle Fragen von einem Device beantwortet wurden hierzu ein Vote-Objekt erstellt. Das "voteCreated"-Attribut dient somit als Vergewisserung für das Device, ob alle Antworten gegeben wurden. Es sollte jedoch stets selbst verfolgen, welche bereits gegeben wurden und welche ggf. noch fehlen.)

---
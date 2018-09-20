Hier werden zunächst alle grundlegenden Datentypen beschrieben, sowie die Sichtbarkeit ihrer Attribute erläutert. Weiterhin werden alle Queries, Mutations und Subscriptions genauer beschrieben. Jeder Abschnitt beginnt hier zudem mit einer genauen Erklärung der Funktion und der Voraussetzungen, gefolgt von den Attributen und deren Auswirkungen sowie Sichtbarkeiten. Anschließend findet eine vorwiegend chronologische Auflistung der, für eine bestimmte Rolle (Device, User / Admin (für den Adminview)), wichtigen Queries, Mutations und Subscriptions.

## Grundlegende Datentypen:
Jeder Datentyp besteht aus verschiedenen Attributen. Diese werden folgend aufgelistet und jeweils der Datentyp, sowie dessen Bedeutung erläutert. Steht hinter dem Datentyp ein Ausrufezeichen, so ist dieses Attribut auf jeden Fall vertreten, andernfalls kann es auch _**null**_ sein. _**[Datentyp!]**_ bedeutet, dass das gesamte Array _**null**_ sein kann, dessen Inhalt jedoch nicht, wohingegen _**[Datentyp]!**_ bedeutet, dass immer ein Array ausgegeben wird, dessen Inhalt jedoch _**null**_ sein kann.

### _**User**_ _**:**_
Der User stellt einen Nutzer bzw. Umfragenersteller dar. Diese Datenstruktur ist vorwiegend für den Adminview relevant. Folgende Attribute sind hier zu beachten:

* **id** -> **ID!**  :  Einzigartige Identifikation.
* **creationDate** -> **DateTime!** :  Erstellungsdatum des Nutzeraccounts.
* **lastUpdate** -> **DateTime!** :  Datum des letzten Nutzerupdates.
* **firstName** -> **String!** :  Vorname des Nutzers.
* **lastName** -> **String!** :  Nachname des Nutzers.
* **email** -> **String!** :  Angegebene Email des Nutzers.

### _**Survey**_ _**:**_
Die Survey stellt das Rohgerüst einer Umfrage dar. Sie wird von einem User im Adminview angelegt und Stück für Stück mit Questions (einzelnen Fragen) befüllt, bevor sie veröffentlicht, einem Context zugeordnet und von Devices beantwortet werden kann. Folgende Attribute sind hier zu beachten:

* **id** -> **ID!**  :  Einzigartige Identifikation.
* **creationDate** -> **DateTime!** :  Erstellungsdatum der Umfrage.
* **lastUpdate** -> **DateTime!** :  Datum des letzten Umfragenupdates.
* **creator** -> **User** :  Ersteller der Umfrage. (Nur für den Ersteller selbst und Admins sichtbar)
* **title** -> **String!** :  Titel der Umfrage.
* **description** -> **String!** :  Weitere Beschreibung der Umfrage (Kontext, Inhalt etc.).
* **isPublic** -> **Boolean!**  :  Ist diese Umfrage für alle sichtbar? (Nur für den Ersteller wichtig)
* **types** -> **[QuestionType!]** :  Alle Fragetypen, aus denen die Umfrage besteht.
* **questions** -> **[Question!]** :  Die einzelnen Fragen der Umfrage.
* **votes** -> **[Vote!]** :  Die bereits gesammelten Umfrageergebnisse.
* **contexts** -> **[Context!]** :  Die Contexte, in welchen diese Umfrage läuft. (Nur für den Ersteller sichtbar)
* **images** -> **[ImageData!]** :  Zusatzbilder, welche keiner Frage zugeteilt wurden, jedoch für die Survey wichtig sind. (z.B. Vorschaubilder für eine Auflistung, Bilder für Zusatzfunktionen eines Devices etc.). Diese sind mit Tags versehbar um eine Zuordnung zu gewährleisten.

  #### _**ImageData**_ _**:**_
  * **id** -> **ID!**  :  Einzigartige Identifikation.
  * **creationDate** -> **DateTime!** :  Erstellungsdatum des Bildes.
  * **name** -> **String!**  :  Name des Bildes.
  * **type** -> **String!**  :  Der Mimetype des Bildes.
  * **hash** -> **String!**  :  Der Hash-Wert des Bildes. (ein Teil der URL um das Bild zu bekommen)
  * **tags** -> **[String!]**  :  Ein Array von Tags, welche zur Identifikation des Bildes genutzt werden können.
  * **url** -> **String!**  :  Die URL, unter welcher das Bild heruntergeladen werden kann.

### _**Question**_ _**:**_
Die Question stellt eine einzelne Frage innerhalb einer Survey dar. Sie wird von einem User im Adminview angelegt und Stück für Stück mit, Fragetyp abhängigen, Daten befüllt. Folgende Attribute sind hier zu beachten:

* **id** -> **ID!**  :  Einzigartige Identifikation.
* **creationDate** -> **DateTime!** :  Erstellungsdatum der Frage.
* **lastUpdate** -> **DateTime!** :  Datum des letzten Fragenupdates.
* **type** -> **QuestionType!** :  Der Typ der Frage.
  * **LIKE** :  Eine Frage, die nur mit "Gefällt  mir" (liked = true) oder "Neutral" (liked = false/null) beantwortet werden kann.
  * **LIKEDISLIKE** :  Eine Frage, die mit "Gefällt  mir" (liked = true), "Gefällt mir nicht" (liked = false) oder "Neutral" (liked = null) beantwortet werden kann.
  * **CHOICE** :  Eine Frage, bei der aus unterschiedliche vorgegebenen Antwortmöglichkeiten (Choices) eine ausgewählt wird.
  * **REGULATOR** :  Eine Frage, bei der ein Rating mithilfe eines Schiebereglers (oder ähnlichen Objekten) gegeben wird.
  * **FAVORITE** :  Eine Frage, bei der das Favorisierte Item (Bild) ausgewählt werden muss.
  * **RANKING** :  Eine Frage, bei der die angebotenen Items (Bilder) in die favorisierte Reihenfolge gebracht werden müssen (von gut zu schlecht).
* **items** -> **[Item!]** :  Die Items (Bilder), welche ein Device darstellen muss, und welche es innerhalb der Frage zu evaluieren gilt.
* **value** -> **String** :  Der Fragetext / Die textliche Frage selbst. (z.B. "Mögen sie diesen Prototypen?")
* **description** -> **String** :  Eine Erweiterung des Fragetextes, in welchem der Sachverhalt genauer erläutert werden kann, bzw. weitere Hintergrundinformationen gegeben werden können.

  ##### _**Item**_ _**:**_
  * **id** -> **ID!**  :  Einzigartige Identifikation.
  * **label** -> **String**  :  Die Beschriftung eines Items (z.B. "Erster Prototyp der UI")
  * **image** -> **ImageData**  :  Ein Bild das dargestellt und evaluiert werden soll.

Neben diesen, zwischen alle Fragetypen geteilten Attributen, finden sich jedoch in jeder Frage auch Fragetyp-spezifische Attribute:

  #### _**LikeQuestion**_ _**:**_
  * **likeIcon** -> **ImageData!**  :  Das Bild, welches als Like-Icon vom Umfragenersteller vorgegeben wurde. (Beschriftung, Bild-Url und Zusatzinformationen)

  #### _**LikeDislikeQuestion**_ _**:**_
  * **likeIcon** -> **ImageData!**  :  Das Bild, welches als Like-Icon vom Umfragenersteller vorgegeben wurde. (Beschriftung, Bild-Url und Zusatzinformationen)
  * **dislikeIcon** -> **ImageData!**  :  Das Bild, welches als Dislike-Icon vom Umfragenersteller vorgegeben wurde. (Beschriftung, Bild-Url und Zusatzinformationen)

  #### _**ChoiceQuestion**_ _**:**_
  * **choices** -> **[ChoiceDescription!]**  :  Eine Auswahlmöglichkeit dieser Frage. (Werden in einem späteren Abschnitt genauer erläutert)
  * **default** -> **ID**  :  Die ID der, vom Umfragenersteller vorgegebenen, Standardantwort. (Choice)

    ##### _**ChoiceDescription**_ _**:**_
    * **id** -> **ID!**  :  Einzigartige Identifikation.
    * **label** -> **String**  :  Eine textliche Repräsentation der Auswahlmöglichkeit (z.B. "Finde ich gut", "Finde ich nicht gut")
    * **image** -> **ImageData**  :  Das Bild, welches die Auswahlmöglichkeit visuell repräsentiert.
    * **code** -> **String!**  :  Eine Kurzform des Labels, welche für die Zuordnung innerhalb einer Visualisierung genutzt werden kann.

  #### _**RegulatorQuestion**_ _**:**_
  * **min** -> **Float**  :  Die untere Grenze eines möglichen Ratings. (z.B. kleinster Wert des Sliders)
  * **max** -> **Float**  :  Die obere Grenze eines möglichen Ratings. (z.B. größter Wert des Sliders)
  * **stepSize** -> **Float**  :  Die Schrittgröße, welche die Antwortmöglichkeiten zwischen min und max eingrenzt.
  * **default** -> **Float**  :  Der Standardwert. (z.B. als Anfangszustand eines Sliders)
  * **labels** -> **[Label!]**  :  Markierungen, welche an einem Slider angezeigt werden sollen.

    ##### _**Label**_ _**:**_
    * **id** -> **ID!**  :  Einzigartige Identifikation.
    * **label** -> **String**  :  Die schriftliche Form der Markierung. (z.B. "Finde ich gut", "Finde ich nicht gut")
    * **image** -> **ImageData**  :  Die bildhafte Form der Markierung.
    * **value** -> **Float**  :  Der Wert, an dem die Markierung platziert werden soll.

  #### _**FavoriteQuestion & RankingQuestion**_ _**:**_
  Diese beiden Fragetypen benötigen keine weiteren Attribute, da sie vollständig mit den vorhandenen Items arbeiten.

### _**Survey**_ _**:**_
Die Survey stellt das Rohgerüst einer Umfrage dar. Sie wird von einem User im Adminview angelegt und Stück für Stück mit Questions (einzelnen Fragen) befüllt, bevor sie veröffentlicht, einem Context zugeordnet und von Devices beantwortet werden kann. Folgende Attribute sind hier zu beachten:

* **id** -> **ID!**  :  Einzigartige Identifikation.
* **creationDate** -> **DateTime!** :  Erstellungsdatum der Umfrage.
* **lastUpdate** -> **DateTime!** :  Datum des letzten Umfragenupdates.
* **creator** -> **User** :  Ersteller der Umfrage. (Nur für den Ersteller selbst und Admins sichtbar)
* **title** -> **String!** :  Titel der Umfrage.
* **description** -> **String!** :  Weitere Beschreibung der Umfrage (Kontext, Inhalt etc.).
* **isPublic** -> **Boolean!**  :  Ist diese Umfrage für alle sichtbar? (Nur für den Ersteller wichtig)
* **types** -> **[QuestionType!]** :  Alle Fragetypen, aus denen die Umfrage besteht.
* **questions** -> **[Question!]** :  Die einzelnen Fragen der Umfrage.
* **votes** -> **[Vote!]** :  Die bereits gesammelten Umfrageergebnisse.
* **contexts** -> **[Context!]** :  Die Contexte, in welchen diese Umfrage läuft. (Nur für den Ersteller sichtbar)
* **images** -> **[ImageData!]** :  Zusatzbilder, welche keiner Frage zugeteilt wurden, jedoch für die Survey wichtig sind. (z.B. Vorschaubilder für eine Auflistung, Bilder für Zusatzfunktionen eines Devices etc.). Diese sind mit Tags versehbar um eine Zuordnung zu gewährleisten.

  #### _**ImageData**_ _**:**_
  * **id** -> **ID!**  :  Einzigartige Identifikation.
  * **creationDate** -> **DateTime!** :  Erstellungsdatum des Bildes.
  * **name** -> **String!**  :  Name des Bildes.
  * **type** -> **String!**  :  Der Mimetype des Bildes.
  * **hash** -> **String!**  :  Der Hash-Wert des Bildes. (ein Teil der URL um das Bild zu bekommen)
  * **tags** -> **[String!]**  :  Ein Array von Tags, welche zur Identifikation des Bildes genutzt werden können.
  * **url** -> **String!**  :  Die URL, unter welcher das Bild heruntergeladen werden kann.

## Queries: 
### _**users : [User!]**_
* **Rollen** **:** User / Admin.
* **Funktion** **:** Gibt eine Liste von Nutzern aus.
  * _Standard User_  _:_ Gibt lediglich den eigenen Datensatz zurück.
  * _Admin_ _:_ Gibt alle angemeldeten User-Datensätze zurück.
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt.
* **Input** **:**
* **Payload** **:**
  * _[User!]_ _:_ Liste von Nutzern oder null.
    
### _**user(userID : ID!) : User!**_
* **Rollen** **:** User / Admin.
* **Funktion** **:** Gibt den angeforderten Nutzer aus.
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt oder der Nutzer nicht gefunden wurde.
* **Input** **:**
  * _userID : ID!_ _:_ Die Identifikation des angeforderten Nutzers.
* **Payload** **:**
  * _User!_ _:_ Das angeforderte Nutzerobjekt.

### _**surveys : [Survey!]**_
* **Rollen** **:** User / Admin.
* **Funktion** **:** Gibt eine Liste von Umfragen aus.
  * _Standard User_  _:_ Gibt lediglich die eigenen Umfragen zurück.
  * _Admin_ _:_ Gibt alle vorhandenen Umfragen zurück.
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt.
* **Input** **:**
* **Payload** **:**
  * _[Survey!]_ _:_ Liste von Umfragen oder null.

### _**survey(surveyID : ID!) : Survey!**_
* **Rollen** **:** User / Admin.
* **Funktion** **:** Gibt die angeforderte Umfrage aus.
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt oder die Umfrage nicht gefunden wurde.
* **Input** **:**
  * _surveyID : ID!_ _:_ Die Identifikation der angeforderten Umfrage.
* **Payload** **:**
  * _Survey!_ _:_ Das angeforderte Umfragenobjekt.

### _**votes(surveyID : ID!) : [Vote!]**_
* **Rollen** **:** User / Admin, Device.
* **Funktion** **:** Gibt eine Liste aller Abstimmungen einer Umfrage aus.
* **Error** **:** Wirft einen Error wenn die Berechtigung fehlt.
  * _Standard User_  _:_ Muss Besitzer der Umfrage sein.
  * _Device_ _:_ Muss sich in einem Context befinden, dem diese Umfrage zugeteilt wurde.
* **Input** **:**
  * _surveyID : ID!_ _:_ Die Identifikation der angeforderten Umfrage.
* **Payload** **:**
  * _[Vote!]_ _:_ Liste von Abstimmungen oder null.

### _**contexts(types : [QuestionType!]) : [Context!]**_
* **Rollen** **:** User / Admin, Device.
* **Funktion** **:** Gibt eine Liste von ggf. gefilterten Kontexten aus.
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt.
* **Input** **:**
  * _types : [QuestionType!]_ _:_ Filtermöglichkeit nach Fragetypen. Nur Kontexte / Umfragen werden ausgegeben, welche vollständig aus diesen Fragetypen bestehen.
* **Payload** **:**
  * _[Context!]_ _:_ Liste von Kontexten oder null.

### _**context(contextID : ID!) : Context!**_
* **Rollen** **:** User / Admin, Device.
* **Funktion** **:** Gibt den angeforderten Kontext aus.
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt oder die Umfrage nicht gefunden wurde.
* **Input** **:**
  * _contextID : ID!_ _:_ Die Identifikation des angeforderten Kontexts.
* **Payload** **:**
  * _Context!_ _:_ Das angeforderte Kontextobjekt.

### _**state(contextID : ID!, key : String!) : State!**_
* **Rollen** **:** User / Admin, Device.
* **Funktion** **:** Gibt den angeforderten State (Key-Value Paar) eines Kontexts aus.
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt oder die Umfrage nicht gefunden wurde.
  * _Standard User_  _:_ Muss Besitzer des Kontext sein.
  * _Device_ _:_ Muss sich in dem angeforderten Context befinden.
* **Input** **:**
  * _contextID : ID!_ _:_ Die Identifikation des angeforderten Kontexts.
  * _key : String!_ _:_ Der Key, zudem der Value abgefragt wird.
* **Payload** **:**
  * _State!_ _:_ Das angeforderte Stateobjekt.

### _**devices(userID : ID) : [Device!]**_
* **Rollen** **:** User / Admin, Device.
* **Funktion** **:** Gibt eine Liste von Devices aus (ggf. gefiltert nach Besitzer).
  * _Standard User_  _:_ Gibt alle Devices aus, welche dem Nutzer gehören.
  * _Device_ _:_ Gibt neben dem eigenen Device alle Devices, welche sich in dem selben Kontext befinden.
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt.
* **Input** **:**
  * _userID : ID_ _:_ Filtermöglichkeit nach Besitzer der Devices.
* **Payload** **:**
  * _[Device!]_ _:_ Liste von Devices oder null.

### _**device(deviceID : ID!) : Device!**_
* **Rollen** **:** User / Admin, Device.
* **Funktion** **:** Gibt das angeforderte Device aus.
* **Error** **:**  Wirft einen Error wenn die Berechtigung fehlt oder die Umfrage nicht gefunden wurde.
  * _Standard User_  _:_ Muss Besitzer des Devices sein.
  * _Device_ _:_ Muss sich in einem Context mit dem angeforderten Device befinden.
* **Input** **:**
  * _deviceID : ID!_ _:_ Die Identifikation des angeforderten Devices.
* **Payload** **:**
  * _Device!_ _:_ Das angeforderte Deviceobjekt.
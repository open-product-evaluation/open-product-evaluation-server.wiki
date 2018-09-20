Jeder Datentyp besteht aus verschiedenen Attributen. Diese werden folgend aufgelistet und jeweils der Datentyp, sowie dessen Bedeutung erläutert. Steht hinter dem Datentyp ein Ausrufezeichen, so ist dieses Attribut auf jeden Fall vertreten, andernfalls kann es auch _**null**_ sein. _**[Datentyp!]**_ bedeutet, dass das gesamte Array _**null**_ sein kann, dessen Inhalt jedoch nicht, wohingegen _**[Datentyp]!**_ bedeutet, dass immer ein Array ausgegeben wird, dessen Inhalt jedoch _**null**_ sein kann.

## _**User**_ _**:**_
Der User stellt einen Nutzer bzw. Umfragenersteller dar. Diese Datenstruktur ist vorwiegend für den Adminview relevant. Folgende Attribute sind hier zu beachten:

* **id** -> **ID!**  :  Einzigartige Identifikation.
* **creationDate** -> **DateTime!** :  Erstellungsdatum des Nutzeraccounts.
* **lastUpdate** -> **DateTime!** :  Datum des letzten Nutzerupdates.
* **firstName** -> **String!** :  Vorname des Nutzers.
* **lastName** -> **String!** :  Nachname des Nutzers.
* **email** -> **String!** :  Angegebene Email des Nutzers.

## _**Survey**_ _**:**_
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

  ### _**ImageData**_ _**:**_
  * **id** -> **ID!**  :  Einzigartige Identifikation.
  * **creationDate** -> **DateTime!** :  Erstellungsdatum des Bildes.
  * **name** -> **String!**  :  Name des Bildes.
  * **type** -> **String!**  :  Der Mimetype des Bildes.
  * **hash** -> **String!**  :  Der Hash-Wert des Bildes. (ein Teil der URL um das Bild zu bekommen)
  * **tags** -> **[String!]**  :  Ein Array von Tags, welche zur Identifikation des Bildes genutzt werden können.
  * **url** -> **String!**  :  Die URL, unter welcher das Bild heruntergeladen werden kann.

## _**Question**_ _**:**_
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

    #### _**Item**_ _**:**_
    * **id** -> **ID!**  :  Einzigartige Identifikation.
    * **label** -> **String**  :  Die Beschriftung eines Items (z.B. "Erster Prototyp der UI")
    * **image** -> **ImageData**  :  Ein Bild das dargestellt und evaluiert werden soll.

Neben diesen, zwischen alle Fragetypen geteilten Attributen, finden sich jedoch in jeder Frage auch Fragetyp-spezifische Attribute:

  ### _**LikeQuestion**_ _**:**_
  * **likeIcon** -> **ImageData!**  :  Das Bild, welches als Like-Icon vom Umfragenersteller vorgegeben wurde. (Beschriftung, Bild-Url und Zusatzinformationen)

  ### _**LikeDislikeQuestion**_ _**:**_
  * **likeIcon** -> **ImageData!**  :  Das Bild, welches als Like-Icon vom Umfragenersteller vorgegeben wurde. (Beschriftung, Bild-Url und Zusatzinformationen)
  * **dislikeIcon** -> **ImageData!**  :  Das Bild, welches als Dislike-Icon vom Umfragenersteller vorgegeben wurde. (Beschriftung, Bild-Url und Zusatzinformationen)

  ### _**ChoiceQuestion**_ _**:**_
  * **choices** -> **[ChoiceDescription!]**  :  Eine Auswahlmöglichkeit dieser Frage. (Werden in einem späteren Abschnitt genauer erläutert)
  * **default** -> **ID**  :  Die ID der, vom Umfragenersteller vorgegebenen, Standardantwort. (Choice)

    #### _**ChoiceDescription**_ _**:**_
    * **id** -> **ID!**  :  Einzigartige Identifikation.
    * **label** -> **String**  :  Eine textliche Repräsentation der Auswahlmöglichkeit (z.B. "Finde ich gut", "Finde ich nicht gut")
    * **image** -> **ImageData**  :  Das Bild, welches die Auswahlmöglichkeit visuell repräsentiert.
    * **code** -> **String!**  :  Eine Kurzform des Labels, welche für die Zuordnung innerhalb einer Visualisierung genutzt werden kann.

  ### _**RegulatorQuestion**_ _**:**_
  * **min** -> **Float**  :  Die untere Grenze eines möglichen Ratings. (z.B. kleinster Wert des Sliders)
  * **max** -> **Float**  :  Die obere Grenze eines möglichen Ratings. (z.B. größter Wert des Sliders)
  * **stepSize** -> **Float**  :  Die Schrittgröße, welche die Antwortmöglichkeiten zwischen min und max eingrenzt.
  * **default** -> **Float**  :  Der Standardwert. (z.B. als Anfangszustand eines Sliders)
  * **labels** -> **[Label!]**  :  Markierungen, welche an einem Slider angezeigt werden sollen.

    #### _**Label**_ _**:**_
    * **id** -> **ID!**  :  Einzigartige Identifikation.
    * **label** -> **String**  :  Die schriftliche Form der Markierung. (z.B. "Finde ich gut", "Finde ich nicht gut")
    * **image** -> **ImageData**  :  Die bildhafte Form der Markierung.
    * **value** -> **Float**  :  Der Wert, an dem die Markierung platziert werden soll.

  ### _**FavoriteQuestion & RankingQuestion**_ _**:**_
  Diese beiden Fragetypen benötigen keine weiteren Attribute, da sie vollständig mit den vorhandenen Items arbeiten.

## _**Answer**_ _**:**_
Eine Answer stellt die Beantwortung einer Frage dar. Sie wird von Umfrageteilnehmern mithilfe eines Devices erstellt und an das Backend übergeben, wo sie solange gespeichert wird, bis sämtliche Fragen einer Umfrage beantwortet wurden. Bei der Beantwortung der letzten Frage wird automatisch ein Vote-Objekt erstellt und innerhalb der Survey persistiert:

* **question** -> **ID!**  :  Die ID der Frage, zu welcher diese Antwort gegeben wurde.

Für jeden Fragetypen finden sich zudem entsprechende, erweiterte Answer-Objekte:

  ### _**LikeAnswer**_ _**:**_
  * **liked** -> **Boolean**  :  True = "Gefällt mir", False oder Null = Neutral / Unbeantwortet.

  ### _**LikeDislikeAnswer**_ _**:**_
  * **liked** -> **Boolean**  :  True = "Gefällt mir", False = "Gefällt mir nicht.", Null = Neutral / Unbeantwortet.

  ### _**ChoiceAnswer**_ _**:**_
  * **choice** -> **ID**  :  ID der gewählten Auswahlmöglichkeit (Choice), Null = Neutral / Unbeantwortet.

  ### _**RegulatorAnswer**_ _**:**_
  * **rating** -> **Float**  :  Wert zwischen min und max welcher mit der stepSize konform ist, Null = Neutral / Unbeantwortet.
  * **normalized** -> **Float**  :  Normalisierte Form des ratings. (Vorwiegend für Visualisierungen / Auswertungen)

  ### _**FavoriteAnswer**_ _**:**_
  * **favoriteItem** -> **ID**  :  ID des favorisierten Items, Null = Neutral / Unbeantwortet.

  ### _**RankingAnswer**_ _**:**_
  * **rankedItems** -> **[ID!]**  :  Sortiertes Array der Item-IDs, Null = Neutral / Unbeantwortet. (Reihenfolge = Bewertung, erstes Element = "bestes" Element)

## _**Vote**_ _**:**_
Eine Vote fasst alle Antworten eines Umfrageteilnehmers in einem Objekt zusammen. Zusätzlich beinhaltet es die Zuordnung zum Device, über welches die Antworten gegeben wurden und den Context, in welchem sich das Device zu dem Zeitpunkt befand:

* **id** -> **ID!**  :  Einzigartige Identifikation.
* **creationDate** -> **DateTime!** :  Erstellungsdatum des Votes.
* **context** -> **ID**  :  Die ID des Contexts, in welchem das Vote-Objekt entstand. (Hier lediglich die ID und nicht das ganze Objekt, da dieses zum Zeitpunkt der Vote-Daten bereits gelöscht worden sein kann, jedoch eine Unterscheidung auch anhand der ID möglich ist)
* **device** -> **ID**  :  Die ID des Devices, durch welches das Vote-Objekt entstand. (Hier lediglich die ID und nicht das ganze Objekt, da dieses zum Zeitpunkt der Vote-Daten bereits gelöscht worden sein kann, jedoch eine Unterscheidung auch anhand der ID möglich ist)
* **answers** -> **[Answer!]!**  :  Alle Antworten des Teilnehmers.

## _**Context**_ _**:**_
Ein Context stellt einen Endpunkt einer Umfrage dar. Ihm kann über das AdminView eine Umfrage zugeteilt werden und Devices haben die Möglichkeit sich mit dem Context zu verbinden, um die zugeteilte Umfrage zu beantworten. Er ist also das Bindeglied zwischen Devices und Surveys. Ein Context kann als Örtliche (z.B. "Forum Gummersbach") oder institutionelle Eingrenzung (z.B. "Firma XYZ") gesehen werden. So ist eine Umfrage zur selben Zeit in mehreren Contexten beantwortbar, wobei diese Abgrenzungen zusätzlich bei einer späteren Auswertung der Votes berücksichtigt werden kann. Weiterhin kann innerhalb von jedem Context ein eigener Zustand erstellt und verwaltet werden (States), sodass auch zugehörige Devices die Möglichkeit erhalten, untereinander zu kommunizieren. Ein Context setzt sich aus folgenden Attributen zusammen:

* **id** -> **ID!**  :  Einzigartige Identifikation.
* **creationDate** -> **DateTime!** :  Erstellungsdatum des Contexts.
* **lastUpdate** -> **DateTime!** :  Datum des letzten Contextupdates.
* **activeQuestion** -> **Question** :  Sollen mehrere Device zeitgleich die selben Fragen beantworten, so kann dieses Attribut von einem "Steuerdevice" genutzt werden, um die jeweils aktive Frage vorzugeben. (Eine Änderung dieses Attributs kann von den anderen Devices dann über eine updateContext-Subscription bemerkt werden, sodass diese darauf reagieren können)
* **activeSurvey** -> **Survey** :  Die aktive Umfrage, welche dem Context zugeordnet wurde und welche Devices beantworten sollen.
* **owners** -> **[User!]** :  Ein Kontext kann mehreren Nutzern (User) zugeordnet werden, sodass sie diesen über das AdminView bearbeiten können. (z.B. Zuteilung zu einer neuen Umfrage)
* **devices** -> **[Device!]**  :  Alle Devices, welche sich zu dem Zeitpunkt in dem Context befinden.
* **name** -> **String!** :  Der Name des Contexts. (z.B. für eine Identifikation im AdminView)
* **states** -> **[State!]** :  Ein Array von Key-Value Paaren, welche den aktuellen Zustand (State) des Contexts darstellen und über welche unterschiedliche Devices miteinander kommunizieren können.

  ### _**State**_ _**:**_
  * **key** -> **String!**  :  Der Key, unter welchem ein Wert erreichbar ist.
  * **value** -> **String!**  :  Der eigentliche Wert, welcher gespeichert wurde.

## _**Device**_ _**:**_
Ein Device ist ein Gerät, welches der Beantwortung einer Umfrage dient. Dieses verbindet sich mit einem Context, um an dessen aktive Survey zu gelangen. Devices können von unterschiedlichster Natur sein (siehe [[Architektur & Softwarekomponenten|Architektur und Softwarekomponenten]] oder [[Beispielkompositionen|Beispielkompositionen]]).Ein Device setzt sich aus folgenden Attributen zusammen:

* **id** -> **ID!**  :  Einzigartige Identifikation.
* **creationDate** -> **DateTime!** :  Erstellungsdatum des Contexts.
* **lastUpdate** -> **DateTime!** :  Datum des letzten Contextupdates.
* **activeQuestion** -> **Question** :  Sollen mehrere Device zeitgleich die selben Fragen beantworten, so kann dieses Attribut von einem "Steuerdevice" genutzt werden, um die jeweils aktive Frage vorzugeben. (Eine Änderung dieses Attributs kann von den anderen Devices dann über eine updateContext-Subscription bemerkt werden, sodass diese darauf reagieren können)
* **activeSurvey** -> **Survey** :  Die aktive Umfrage, welche dem Context zugeordnet wurde und welche Devices beantworten sollen.
* **owners** -> **[User!]** :  Ein Kontext kann mehreren Nutzern (User) zugeordnet werden, sodass sie diesen über das AdminView bearbeiten können. (z.B. Zuteilung zu einer neuen Umfrage)
* **devices** -> **[Device!]**  :  Alle Devices, welche sich zu dem Zeitpunkt in dem Context befinden.
* **name** -> **String!** :  Der Name des Contexts. (z.B. für eine Identifikation im AdminView)
* **states** -> **[State!]** :  Ein Array von Key-Value Paaren, welche den aktuellen Zustand (State) des Contexts darstellen und über welche unterschiedliche Devices miteinander kommunizieren können.
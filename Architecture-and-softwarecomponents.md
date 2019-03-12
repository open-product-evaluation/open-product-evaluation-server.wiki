The image below visualizes the thought of architecture of the system. Each component shown in there, as well as the most important softwarecomponents will be explained and discussed in the following sections of this document. There will be elements mentioned, which did not get explained to that moment, but after reading the whole thing every question should be answered.

In addition, more and deeper informations about all softwarecomponents can be looked up in the [API-documentation](https://th-koeln.github.io/open-product-evaluation-server/).

![Architecture](files/Architecture.png "Architecture")

## Adminview:
The adminview represents the administration UI for creating and managing surveys. Here, users can see all of their surveys, domains and client. In addition they have following possibilities:

* create a user
* create a survey 
* create a domain
* manage / update / delete users, surveys and domains
* assign owned clients to owned domains
* assign created surveys to owned domains
* look up results (visualizations and raw data)
* download results as .csv- or .pdf-file

The adminview is shipped with the backend. After starting this project, it is served at localhost:3000.

## Backend:
The backend takes the role of user management, as well as the management of surveys, domains and clients. Appart from data management it provides message distribution when entities get updated and a shared storage if clients need to communicate with each other. Lastly it handles all the authorization / authentication and other logic, like for example:

* Which clients belong to which domain and which clients are allowed to connect to which domain? 
* Which clients are notified when something is updated?
* The creation of a vote when a participant / client gave the answers to all questions.

## Survey:
A survey is a softwarecomponent inside of the backend. It represents a poll and is created by a user in the adminview. Inside of a survey, there can be questions of different types, which need to be answered by a participant. Before a survey can be voted on, it needs to be assigned to at least one domain, so that clients, which are connected to that domain, are allowed to display and answer it.

## Domain:
A domain is a softwarecomponent inside of the backend. It is created by a user inside of the adminview and represents a location or institution, where a survey can be carried out. Besides a survey, the owner can also assign other owners to a domain, which are now allowed to manage the domain themselves. In addition, clients can connect themselves to a domain, to see and answer it's connected survey. All in all, a domain can be seen as a nodal point, where different clients can answer one survey and might also work together to do so. To allow a kind of communication between connected clients, a domain provides a shared key-value storage, each of these clients can write to and read from.

Domains have a unique identifier which clients need to know, to be able to connect to them. It can also be named, to be able to recognize them in the adminview. Domains can be private or public. If it is public, it can be found by any client (without knowing its identifier), otherwise the client needs to know the identifier beforehand, to be able to see it (can be seen in the adminview).

## Client:
A client is a device, that is supposed to answer a survey. For this to happen, it needs to connect itself to a domain, the targetted survey is assigned to.

There are two types of clients. Permanent clients are, as the name suggests, permanently kept in the backend, until they get deleted manually by themeselves or one of their owners. They are ment for locations, where a lot of people use one device to vote (one after each other), like shopping malls or educational institutions. Like domains, it can also be assigned to multiple owners.

The second type of clients are temporary clients. These are supposed to only answer one survey and are deleted immediatly after. They also have a timelimit. If this timelimit is reached before answering all questions, they are automatically deleted, as well as all the answers given to that point.

Clients are diverse and not only supposed to display surveys or create votes (even though this is their most important task). Especially permanent clients have many more ways to use the data they get from the backend. Some examples for clients would be:

* A smartphone that reads a QR-code and is automatically redirected to a website, where it creates a temporary client and is shown the questions it now should answer.
* A Raspberry Pi, which registeres itself as permanent client and which is connected to some hardware-components like buttons and a screen. The Pi interprets the signals of the buttons and handles the communication to the backend.
* A screen, that is only supposed to show the shared state of a domain (e.g. images, a mini game, etc.) or which shows live-visualizations of already collected and newly incoming votes.
* A Raspberry Pi, which does not vote itself, but controls the speed and sequence of questions, other (temporary) clients have to vote on. It could show the qusetion, so that only answer possibilities are shown on the other devices.

(some of these compositions are explained in detail in chapter [[Example compositions|Example compositions]] and some are already implemented to show how it is done, see [client example](https://github.com/th-koeln/open-product-evaluation-client))

Clients can be created by anybody using this project and they are not restricted by the tasks that were explained before. Be creative and build your own client. The technology used does not matter, as long as it supports http-requests, as well as socket-connections (socket-connection for subscriptions). Every client should st least subscribe and react to changes of its own data-structure (has it been deleted? has a new domain been applied by its owner? etc.). If a client is supposed to give answers, it needs to give the answers to all of the questions contained in the survey (if it can not answer a specific question, it needs to answer it in a neutral why by providing the value 'null').

To create a temporary client, the mutation _**createTemporaryClient(data : TemporaryClientCreateInput)**_ needs to be called by the device. Because it is only allowed to answer one survey, the identifier of the domain it wants to be connected to needs to be provided when it is created. 

To create a permanent client, the mutation _**createPermanentClient(data : PermanentClientCreateInput)**_ needs to be called by the device. When creating such a client, it needs to provide the email of a registered user / owner it should belong to, as well as a name for recognizing it in the adminview. 

As response, they get the newly created client-object and a JWT, they need to add in the Authorization-header of every request to authorize it ('Bearer JWT'). In addition, permanent clients get a code. These clients have the possibility to login again, if they were shut down or a new device (hardware) should be used as a replacement. To login, they need to call the mutation _**loginClient(data : ClientLoginInput)**_ and provide the code as password, as well as the email of their owner.

After creating a temporary client, its deletion timer starts and it should immediatly begin to answer the questions.

Permenant clients on the other hand are now allowed to get a list of public domains and decide which one it wants to process (unless it already knows the domain identifier and directly connects to it or gets assigned by its owner). To connect to a domain, the _**updateClient(data : DeviceUpdateInput!, clientID : ID!)**_ mutation needs to be called and the domain identifier needs to be provided. Now the client is also allowed to subscribe to the changes of it's connected domain and all the clients, that are inside of that domain. Other now possible subscriptions are all the answers made in this domain and all votes persistet for the survey of that domain.

To answer a question, the _**createAnswer(data : AnswerCreateData, domainID : ID!, clientID : ID!, questionID : ID!)**_ mutation needs to be called and filled by question specific input. Is a client not able to give the answer or does the participant not want to giva an answer, the question specific field needs to be filled with 'null' (for a neutral answer). Did a client answer all questions, a vote (containing all answers and additional informations) is persistet and the _**voteCreated**_ flag (inside the payload of the createAnswer-mutation) is set to true, so that the client knows that it finished one voting.

To remove a client from a domain, the _**updateClient(data : DeviceUpdateInput!, clientID : ID!)**_ mutation must be called with the domain-attribute set to 'null'. Keep in mind that temporary clients will be deleted afterwards.

(every other interaction with clients can be seen in the API-documentation)

## Hardware:
The hardware is an optional component that is always connected to a client. It represents additional hardware used to enhance voting, like hardware-buttons, slider or additional displays. These are mostly used in addition to microcontroller, which interpret theirr signals and send valid answers tto the backend. It gets every information needed (that is survey specific) from the client.

## Question:
A question is a softwarecomponent inside of the backend. It is created by a user in the adminview and always a part of a survey. Questions can be of various types which have partly different attributes, such as: 

* _**Like**_ _**:**_ Represents a question where the participant can communicate that he / she liked something (or be neutral by answering with 'null' or false). Its mostly needed when there is only this single question and people could simply share a like when walking by (in crowded places).
* _**LIKEDISLIKE**_ _**:**_ Represents a question where the participant can communicate that he / she liked or disliked something (or be neutral by answering with 'null').
* _**CHOICE**_ _**:**_ Represents a question where the participant can choose between different choices / answer options (or be neutral by answering with 'null').
* _**REGULATOR**_ _**:**_ Represents a question where the participant can give a rating thats in between a minimum and maximum value (or be neutral by answering with 'null').
* _**FAVORITE**_ _**:**_ Represents a question where the participant can favorite one of the provided items (or be neutral by answering with 'null').
* _**RANKING**_ _**:**_ Represents a question where the participant can rank the provided items (or be neutral by answering with 'null').

Because of these different types of questions and the different attributes that are needed to represent them, it is favorable to use an '...on type'-differentiation when querying them. This should be done as follows:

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
(nested attributes are only signalized by a tripple dot, but the schema should be clear and understandable)

The questions of type FAVORITE and RANKING dont need any more attributes except for the items, because these are their answer possibility and not only a visual feedback of the question.

(more and deeper informations about questions and their nested entities like items, choices or labels can be seen in the API-documentation)

Die Unterscheidung der QuestionTypes ist auch im Bezug auf deren Antworten wichtig, da hier unterschiedliche Attribute angegeben werden müssen.

## Answer:
An answer is a softwarecomponent, created by a client and always connected to a single question. Just like questions, answer are of various. Every question type has a corresponding answer type, so that the attributes provided in an answer depend on the question type. To give a neutral answer, the attribute needs to be filled with 'null'. After creating an answer it is enhanced by the identifier of the corresponding question and cached in the backend, until a client gave the answers to all questions of a survey. Then they will be persistet as a vote and the participant is finished.

## Vote:
A vote is softwarecomponent that is created by the backend when all answers for a survey were collected by a single client / participant. It then contains all the answer-objects, as well as the identifiers of the voting client and its domain (and a timestamp). This way, later evaluations can seperate the votes by domain or client and have richer insights (they could potentially find out that the answers of different location vary pretty much).

A vote always belongs to a specific version of the survey. Versions are created when there are already votes for a survey and the creater changes for example a question. This could lead to invalid answers, so that a new version is created which saves the state of the votes and questions before the changes. This way the answers are always valid in their context and the different versions of a survey can be compared to see, if these changes made a difference.

(more about results, versions and votes can be seen in the API-documentation)
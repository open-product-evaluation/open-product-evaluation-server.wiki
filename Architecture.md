The image below visualizes the thought of architecture of the system. Each component shown in there, as well as the most important entities will be explained and discussed in the following sections of this document. There will be elements mentioned, which did not get explained to that moment, but after reading the whole thing every question should be answered.

In addition, more and deeper informations about all entities can be looked up in the [API-documentation](https://th-koeln.github.io/open-product-evaluation-server/).

![Architecture](files/Architecture.png "Architecture")

# Adminview:
The adminview represents the administration UI for creating and managing surveys. Here, users can see all of their surveys, domains and client.

# Backend:
The backend takes the role of user management, as well as the management of surveys, domains and clients. Appart from data management it provides message distribution when entities get updated and a shared storage if clients need to communicate with each other. Lastly it handles all the authorization / authentication and other logic, like for example:

* Which clients belong to which domain and which clients are allowed to connect to which domain? 
* Which clients are notified when something is updated?
* The creation of a vote when a participant / client gave the answers to all questions.

# Hardware:
The hardware is an optional component that is always connected to a client. It represents additional hardware used to enhance voting, like hardware-buttons, slider or additional displays. These are mostly used in addition to microcontrollers, which interpret their signals and send valid answers to the backend. It gets every information needed (that is survey specific) from the client.

# Entities

## Survey:
A survey is an entity inside of the backend. It represents a poll and is created by a user in the adminview. Inside of a survey, there can be questions of different types, which need to be answered by a participant. Before a survey can be voted on, it needs to be assigned to at least one domain, so that clients, which are connected to that domain, are allowed to display and answer it.

## Domain:
A domain is an entity inside of the backend. It is created by a user inside of the adminview and represents a location or institution, where a survey can be carried out. Besides a survey, the owner can also assign other owners to a domain, which are now allowed to manage the domain themselves. In addition, clients can connect themselves to a domain, to see and answer it's connected survey. All in all, a domain can be seen as a nodal point, where different clients can answer one survey and might also work together to do so. To allow a kind of communication between connected clients, a domain provides a shared key-value storage, each of these clients can write to and read from.

Domains have a unique identifier which clients need to know, to be able to connect to them. It can also be named, to be able to recognize them in the adminview. Domains can be private or public. If it is public, it can be found by any client (without knowing its identifier), otherwise the client needs to know the identifier beforehand, to be able to see it (can be seen in the adminview).

## Client:
A client is a device, that is supposed to answer a survey. For this to happen, it needs to connect itself to a domain, the targeted survey is assigned to.

There are two types of clients. Permanent clients are, as the name suggests, permanently kept in the backend, until they get deleted manually by themselves or one of their owners. They are ment for locations, where a lot of people use one device to vote (one after each other), like shopping malls or educational institutions. Like domains, it can also be assigned to multiple owners.

The second type of clients are temporary clients. These are supposed to only answer one survey and are deleted immediatly after. They also have a timelimit. If this timelimit is reached before answering all questions, they are automatically deleted, as well as all the answers given to that point.

Clients are diverse and not only supposed to display surveys or create votes (even though this is their most important task). Especially permanent clients have many more ways to use the data they get from the backend. Some examples for clients would be:

* A smartphone that reads a QR-code and is automatically redirected to a website, where it creates a temporary client and is shown the questions it now should answer.
* A Raspberry Pi, which registeres itself as permanent client and which is connected to some hardware-components like buttons and a screen. The Pi interprets the signals of the buttons and handles the communication to the backend.
* A screen, that is only supposed to show the shared state of a domain (e.g. images, a mini game, etc.) or which shows live-visualizations of already collected and newly incoming votes.
* A Raspberry Pi, which does not vote itself, but controls the speed and sequence of questions, other (temporary) clients have to vote on. It could show the qusetion, so that only answer possibilities are shown on the other devices.

(some of these compositions are explained in detail in chapter [[Example compositions|Example compositions]] and some are already implemented to show how it is done, see [client example](https://github.com/th-koeln/open-product-evaluation-client))

## Question:
A question is an entity inside of the backend. It is created by a user in the adminview and always a part of a survey. Questions can be of various types which have partly different attributes, such as: 

* _**LIKE**_ _**:**_ Represents a question where the participant can communicate that he / she liked something (or be neutral by answering with 'null' or false). Its mostly needed when there is only this single question and people could simply share a like when walking by (in crowded places).
* _**LIKEDISLIKE**_ _**:**_ Represents a question where the participant can communicate that he / she liked or disliked something (or be neutral by answering with 'null').
* _**CHOICE**_ _**:**_ Represents a question where the participant can choose between different choices / answer options (or be neutral by answering with 'null').
* _**REGULATOR**_ _**:**_ Represents a question where the participant can give a rating thats in between a minimum and maximum value (or be neutral by answering with 'null').
* _**FAVORITE**_ _**:**_ Represents a question where the participant can favorite one of the provided items (or be neutral by answering with 'null').
* _**RANKING**_ _**:**_ Represents a question where the participant can rank the provided items (or be neutral by answering with 'null').

Because of these different types of questions and the different attributes that are needed to represent them, it is favorable to use an '...on type'-differentiation when querying them. This should be done as follows:

```graphql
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
An answer is an entity, created by a client and always connected to a single question. Just like questions, answer are of various. Every question type has a corresponding answer type, so that the attributes provided in an answer depend on the question type. To give a neutral answer, the attribute needs to be filled with 'null'. After creating an answer it is enhanced by the identifier of the corresponding question and cached in the backend, until a client gave the answers to all questions of a survey. Then they will be persistet as a vote and the participant is finished.

## Vote:
A vote is an entity that is created by the backend when all answers for a survey were collected by a single client / participant. It then contains all the answer-objects, as well as the identifiers of the voting client and its domain (and a timestamp). This way, later evaluations can seperate the votes by domain or client and have richer insights (they could potentially find out that the answers of different location vary pretty much).

A vote always belongs to a specific version of the survey. Versions are created when there are already votes for a survey and the creator changes for example a question. This could lead to invalid answers, so that a new version is created which saves the state of the votes and questions before the changes. This way the answers are always valid in their context and the different versions of a survey can be compared to see, if these changes made a difference.

(more about results, versions and votes can be seen in the API-documentation)
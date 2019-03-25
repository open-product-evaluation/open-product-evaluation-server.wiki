Clients can be created by anybody using this project and they are not restricted by the tasks explained in the last section. Be creative and build your own client. The technology used does not matter, as long as it supports http-requests, as well as socket-connections (for subscriptions). Every client should at least subscribe and react to changes of its own data-structure (has it been deleted? has a new domain been applied by its owner? etc.). If a client is supposed to give answers, it needs to provide the answers to all the questions of a survey (if it can't answer a specific question, it needs to answer it in a neutral way by providing the value 'null').

To create a temporary client, the mutation _**createTemporaryClient**_ needs to be called. Because it is only allowed to answer one survey, the identifier of the domain, it wants to be connected to, needs to be provided. An example would be:
```graphql
createTemporaryClient(data: { domainID: "ID of the domain" }) {
    client {
        id
        name
        domain {
            activeSurvey {
                id 
                # ... Other survey-attributes that are needed
            }
            # ... Other domain-attributes that are needed
        }
        # ... Other client-attributes that are needed
    }
    token
}
```

To create a permanent client, the mutation _**createPermanentClient**_ needs to be called. When creating such a client, it needs to provide the email of a registered user / owner it should belong to, as well as a name for recognizing it in the adminview.
```graphql
createPermanentClient(data: { email: "Email of the user", name: "My client" }) {
    client {
        id
        name
        owners { 
            id
            # ... Other user-attributes that are needed
        }
        # ... Other client-attributes that are needed
    }
    code
    token
}
```

As response, they get the newly created client-object and a JWT, they need to add in the Authorization-header of every request to authorize it ( 'Authorization': 'Bearer JWT'). In addition, permanent clients get a code. These clients have the possibility to login again, if they were shut down or a new device (hardware) should be used as a replacement. To login, they need to call the mutation _**loginClient**_ and provide the code as password, as well as the email of their owner.
```graphql
loginClient(data: { code: "The code", email: "Email of the owner" }) {
    client {
        id
        name
        domain {
            activeSurvey {
                id
                # ... Other survey-attributes that are needed
            }
          # ... Other domain-attributes that are needed
        }
        # ... Other client-attributes that are needed
    }
    code
    token
}
```

After creating a temporary client, its deletion timer starts and it should immediately begin to answer the questions.

Permanent clients on the other hand are now allowed to get a list of public domains and decide which one they want to process (unless they already know the domain identifier and directly connect to it or get assigned by their owner). To connect to a domain, the _**updateClient**_ mutation needs to be called and the domain identifier needs to be provided.
```graphql
updateClient(clientID: "ID of the client", data: { domain: "ID of the domain" }) {
    client {
        id
        name
        domain {
            activeSurvey {
                id
                # ... Other survey-attributes that are needed
            }
            # ... Other domain-attributes are needed
        }
        # ... Other client-attributes that are needed
    }
}
```

Now the permanent client is allowed to subscribe to the changes of it's assigned domain and all the clients, that are inside of that domain. Other now possible subscriptions are all the answers made in this domain and all votes persisted for the survey of that domain.
```graphql
domainUpdate(domainID: "ID of the domain") {
    event
    changedAttributes
    stateKey
    domain { 
        id
        # ... Other domain-attributes that are needed
    }
}

clientUpdate(clientID: "ID of the client") {
    event
    changedAttributes
    client { 
        id
        # ... Other client-attributes that are needed
    }
}

answerUpdate(domainID: "ID of the domain") { # Optional: provide a clientID to only subscribe it's answers in that domain
    event
    changedAttributes
    answer { 
        questionID
        # ... Other survey-attributes that are needed
    }
    clientId
}

voteUpdate(surveyID: "ID of the survey") {
    event
    vote {
        id
        # ... Other vote-attributes that are needed
    }
    surveyId
    summaries {
        from
        to
        # ... Other survey-attributes that are needed (for visualizations)
    }
}
```

To answer a question, the _**setAnswer**_ mutation needs to be called and filled by question specific input. Is a client not able to give the answer or does the participant not want to give an answer, the question specific field needs to be filled with 'null' (for a neutral answer). Did a client answer all questions, a vote (containing all answers and additional information) is persisted and the _**voteCreated**_ flag (inside the payload of the setAnswer-mutation) is set to true, so that the client knows that it finished one voting.
```graphql
setAnswer(data: { questionID: "ID of the question", attributeThatMatchesQuestionType: answerThatMatchesAttribute }) {
    answer {
        questionID
        # ... Other answer-attributes that are needed
    }
    voteCreated
}
```

To remove a client from a domain, the _**updateClient**_ mutation must be called with the domain-attribute set to 'null'. Keep in mind that temporary clients will be deleted afterwards.
```graphql
updateClient(clientID: "ID of the client", data: { domain: null }) {
    client {
        id
        name
        # ... Other client-attributes that are needed
    }
}
```

(all interactions with clients are listed and explained in the API-documentation)

# GraphQL Queries

## User
**Alle User**
```graphql
{
  users {
    id
    firstName
    lastName
  }
}
```

**Bestimmten User**
```graphql
{
  user(userID: 1) {
    id
    firstName
    lastName
  }
}
```

**User erstellen**
```graphql
{
  createUser(
    data: {
      firstName: "<firstname>",
      lastName: "<lastname>",
      email: "<email>",
      password: "<password>"
    }
  ) {
    user {
      id
      creationDate
      lastUpdate
      email
      firstName
      lastName
    }
    token
  }
}
```
**User bearbeiten**
```graphql
{
  updateUser(
    userID: 1,
    data:{
      firstName: "<firstname>",
      email: "<email>"
    }
  ) {
    user {
      id
      firstName
      email
    }
  }
}
```

**Login**
```graphql
{
  login(data: {email: "<email>", password: "<pasword>"}) {
    user {
      id
      creationDate
      lastUpdate
      email
      firstName
      lastName
    }
    token
  }
}
```

**User entfernen**
```graphql
{
  deleteUser(userID: 1) {
    success
  }
}
```

## Umfragen
**Umfrage erstellen**
```graphql
{
  createSurvey(
    data: {
      title: "<title>",
      description: "<description>"
    }
  ) {
    survey {
      id
      title
      description
      isPublic
      types
      votes { id }
      images { id }
      contexts { id }
      questions { id }
      lastUpdate
      creationDate
      creator {
        id
        lastName
        firstName
        email
        creationDate
        lastUpdate
      }
    }
  }
}
```

**Umfrage bearbeiten**
```graphql
{
  updateSurvey(
    surveyID: 1,
    data: {
      title: "<title>",
      description: "<description>",
      isPublic: true,
      questions: [
        "1",
        "2",
        "3",
        "4", 
        "5"
      ]
    }
  ) {
    survey {
      id
      title
      description
      isPublic
      types
      votes { id }
      images { id }
      contexts { id }
      questions { id }
      lastUpdate
      creationDate
      creator {
        id
        lastName
        firstName
        email
        creationDate
        lastUpdate
      }
    }
  }
}
```

**Umfrage entfernen**
```graphql
{
  deleteSurvey(surveyID: 1) {
    success
  }
}
```

**Alle Umfragen**
```graphql
{
  surveys {
    id
    title
    isPublic
    types
    votes {
      id
      context
      answers {
        question
        ...on LikeAnswer {question liked}
        ...on LikeDislikeAnswer {question liked}
        ...on ChoiceAnswer {question choiceCode}
        ...on RegulatorAnswer {question rating normalized}
        ...on RankingAnswer {question rankedImages}
        ...on FavoriteAnswer {question favoriteImage}
      }
    }
    images { id }
    contexts { id }
    questions {
      id
      description
      ... on RegulatorQuestion {
        labels {
          image { id }
        }
      }
      ... on ChoiceQuestion {
        choices {
          image { id }
        }
      }
    }
    lastUpdate
    creationDate
    creator {
      id
      lastName
      firstName
      email
      creationDate
      lastUpdate
    }
  }
}
```

**Bestimmte Umfrage**
```graphql
{
  survey(surveyID: 1) {
    types
    questions {
      id
      description
      value
      items {
        image { url }
        label
      }
      ... on LikeQuestion {
        likeIcon {
          id
          url
          name
          hash
          tags
        }
      }
      ... on LikeDislikeQuestion {
        likeIcon {
          id
          url
          name
          hash
          tags
        }
        dislikeIcon {
          id
          url
          name
          hash
          tags
        }
      }
      ... on ChoiceQuestion {
        choices {
          image { url }
          label
          code
        }
        defaultChoice: default
      }
      ... on RegulatorQuestion {
        labels {
          image { url }
          label
          value
        }
        default
        max
        min
        stepSize
      }
      items {
        image { url }
        label
      }
    }
  }
}
```

## Bilder
**Bild bearbeiten**
```graphql
{
  updateImage(
    imageID: 1, 
    data: { tags: ["<tag1>", "<tag2>"] }) {
    image {
      id
      hash
      url
      creationDate
      tags
      name
      type
    }
  }
}
```

## Fragen
**Frage erstellen**
```graphql
{
  createLikeDislikeQuestion(
    data: {
      surveyID: 1,
      items: [
        {
          image: 1,
          label: "<label>"
        }
      ],
      value: "<frage>"
    }
  ) {
    survey { id }
  }
  createFavoriteQuestion(
    data: {
      surveyID: 1,
      items: [
        {
          image: 1,
          label: "<label>"}
      ],
      value: "<frage>"
    }
  ) {
    survey { id }
  }
  createRankingQuestion(
    data: {
      surveyID: 1,
      items: [
        {
          image: 1,
          label: "<label>"
        }
      ],
      value: "<frage>"
    }
  ) {
    survey { id }
  }
  createRegulatorQuestion(
    data: {
      surveyID: 1,
      items: [
        {
          image: 1,
          label: "<label>"
        }
      ],
      value: "<frage>",
      labels: [
        {
          image: 1,
          value: 0,
          label: "<label>"},
        {
          image: 2,
          value: 10,
          label: "<label>"
        }
      ],
      default: 5,
      stepSize: 1,
      min: 0,
      max: 10
    }
  ) {
    survey { id }
  }
  createChoiceQuestion(
    data: {
      surveyID: 1,
      items: [
        {
          image: 1,
          label: "<label>"
        }
      ],
      value: "<frage>",
      choices: [
       {
          image: 1,
          label: "<label>"
        },
        {
          image: 2,
          label: "<label>"
        }
      ],
      default: "<label>"
    }
  ) {
    survey { id }
  }
  createLikeQuestion(
    data: {
      surveyID: 1,
      items: [
        {
          image: 1,
          label: "<label>"
        }
      ],
      value: "<frage>"
    }
  ) {
    survey {
      types
      questions {
        id
        description
        value
        items {
          image { url }
          label
        }
        ... on LikeQuestion {
          likeIcon {
            id
            url
            name
            hash
            tags
          }
        }
        ... on LikeDislikeQuestion {
          likeIcon {
            id
            url
            name
            hash
            tags
          }
          dislikeIcon {
            id
            url
            name
            hash
            tags
          }
        }
        ... on ChoiceQuestion {
          choices {
            image { url }
            label
            code
          }
          defaultChoice: default
        }
        ... on RegulatorQuestion {
          labels {
            image { url }
            label
            value
          }
          default
          max
          min
          stepSize
        }
        items {
          image { url }
          label
        }
      }
    }
  }
}
```

**Frage bearbeiten**
```graphql
{
  updateLikeQuestion(
    questionID: 1,
    data: {
      items: [
        {
          image: 1,
          label: "<label>"}
      ],
      value: "<frage>"
    }
  ) {
    survey {
      types
      questions {
        id
        description
        value
        ... on LikeQuestion {
          likeIcon {
            id
            url
            name
            hash
            tags
          }
        }
        items {
          image { url }
          label
        }
      }
    }
  }
}
```

**Frage entfernen**
```graphql
{
  deleteQuestion(questionID: 1) { success }
}
```

## Kontexte
**Alle Kontexte**
```graphql
{
  contexts {
    owners{ id }
    id
    name
    activeSurvey {
      types
      questions {
        id
        description
        value
        items {
          image { url }
          label
        }
        ... on LikeQuestion {
          likeIcon {
            id
            url
            name
            hash
            tags
          }
        }
        ... on LikeDislikeQuestion {
          likeIcon {
            id
            url
            name
            hash
            tags
          }
          dislikeIcon {
            id
            url
            name
            hash
            tags
          }
        }
        ... on ChoiceQuestion {
          choices {
            image { url }
            label
            code
          }
          defaultChoice: default
        }
        ... on RegulatorQuestion {
          labels {
            image { url }
            label
            value
          }
          default
          max
          min
          stepSize
        }
        items {
          image { url }
          label
        }
      }
    }
    activeQuestion { id }
    states { key value }
  }
}
```

**Bestimmter Kontext**
```graphql
{
  context(contextID: 1) {
    id
    name
    activeSurvey {
      types
      questions {
        id
        description
        value
        items {
          image { id url }
          label
        }
        ... on LikeQuestion {
          likeIcon {
            id
            url
            name
            hash
            tags
          }
        }
        ... on LikeDislikeQuestion {
          likeIcon {
            id
            url
            name
            hash
            tags
          }
          dislikeIcon {
            id
            url
            name
            hash
            tags
          }
        }
        ... on ChoiceQuestion {
          choices {
            image { url }
            label
            code
          }
          defaultChoice: default
        }
        ... on RegulatorQuestion {
          labels {
            image { url }
            label
            value
          }
          default
          max
          min
          stepSize
        }
        items {
          image { url }
          label
        }
      }
    }
    activeQuestion { id }
    states { key value }
  }
}
```

**Kontext erstellen**
```graphql
{
  createContext(
    data: { name: "<name>" }
  ) {
    context {
      activeSurvey { id }
      activeQuestion { id }
      id
      name
    }
  }
}
```

**Kontext bearbeiten**
```graphql
{
  updateContext(
    contextID: 1,
    data: { activeSurvey: 2 }) {
    context {
      id
      name
      activeSurvey { id title }
    }
  }
}
```

**Kontext entfernen**
```graphql
{
  deleteContext(contextID: 1) { status }
}
```

## Geräte
**Gerät erstellen**
```graphql
{
  createDevice(data: { name: "<name>"}) { device { id } token }
}
```

**Bestimmtes Gerät**
```graphql
{
  device(deviceID: 1) { id }
}
```

**Alle Geräte**
```graphql
{
  devices {
    id
    context {
      id
      activeSurvey{ id title }
    }
  }
}
```

**Gerät bearbeiten**
```graphql
{
  updateDevice(
    data: {
      name: "<name>",
      context: 1
    },
    deviceID: 1
  ) {
      device{ id }
  }
}
```

**Gerät entfernen**
```graphql
{
  deleteDevice(deviceID: 1){ status }
}
```

## Antworten
**Antwort erstellen**
```graphql
{
  createAnswer(
    data: {
      questionID: 1,
      choiceCode: "A"
    }
  ) { voteCreated }
  like1: createAnswer(data: { questionID: 2, liked: true }) { voteCreated }
  like2: createAnswer(data: { questionID: 3, liked: true }) { voteCreated }
  regulator: createAnswer(data: { questionID: 4, rating: 3 }) { voteCreated }
  favorite: createAnswer(data: {questionID: 5, favoriteImage:"<id>" }) { voteCreated }
  ranked:createAnswer(data: {questionID: 6, rankedImages: ["<id>", "<id>"]}) { voteCreated }
}
```

**Bestimmte Antwort**
```graphql
{
  votes(surveyID: 1) {
    id
    context
    device
    answers{
      question
      ...on LikeAnswer { liked }
      ...on LikeDislikeAnswer { liked }
      ...on ChoiceAnswer { choiceCode }
      ...on RegulatorAnswer { rating normalized }
      ...on RankingAnswer { rankedImages }
      ...on FavoriteAnswer { favoriteImage }
    }
  }
}
```

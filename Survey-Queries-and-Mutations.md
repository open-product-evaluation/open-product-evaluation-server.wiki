# Umfragen
**Umfrage erstellen**
```graphql
mutation createSurvey {
  createSurvey(
    data: {
      title: "",
      description: ""
    }
  ) {
    survey {
      id
      title
      description
      isPublic
    }
  }
}
```

**Umfrage bearbeiten**
```graphql
mutation updateSurvey {
  updateSurvey(
    surveyID: "",
    data: {
      title: "",
      description: "",
      isPublic: false
    }
  ) {
    survey {
      id
      title
      isPublic
      description
    }
  }
}
```

**Umfrage entfernen**
```graphql
mutation deleteSurvey {
  deleteSurvey(surveyID: "") {
    success
  }
}
```

**Alle Umfragen**
```graphql
query getSurveys {
  surveys {
    id
    title
    isPublic
    description
    types
    questions {
      id
      value
      type
      description
      ... on RegulatorQuestion { labels { image { id } } }
      ... on ChoiceQuestion { choices { id code label image { id } } }
      ... on RankingQuestion { items { image { id } } }
      ... on FavoriteQuestion { items { image { id } } }
    }
    votes {
      id
      context
      answers {
        question
        ... on LikeAnswer {question liked}
        ... on LikeDislikeAnswer {question liked}
        ... on ChoiceAnswer {question choice}
        ... on RegulatorAnswer {question rating normalized}
        ... on RankingAnswer {question rankedItems}
        ... on FavoriteAnswer {question favoriteItem}
      }
    }
    images { id url name type hash tags creationDate }
    contexts { id }
    lastUpdate
    creationDate
    creator { id lastName firstName email creationDate lastUpdate
    }
  }
}
```

**Bestimmte Umfrage**
```graphql
query getSurvey {
  survey(surveyID: "${surveyID}") {
    id
    title
    isPublic
    description
    types
    questions {
      id
      value
      type
      description
      items {
        id
        label
        image { id }
      }
      ... on RegulatorQuestion {
        min
        max
        default
        stepSize
        labels {
          id
          label
          value
          image { id }
        }
      }
      ... on ChoiceQuestion {
        choiceDefault: default
          choices {
            id
            code
            label
            image { id }
          }
      }
    }
    votes {
      id
      context
      device
      creationDate
      answers {
        question
        ... on LikeAnswer { question liked }
        ... on LikeDislikeAnswer { question liked }
        ... on ChoiceAnswer { question choice }
        ... on RegulatorAnswer { question rating normalized }
        ... on RankingAnswer { question rankedItems }
        ... on FavoriteAnswer { question favoriteItem }
      }
    }
    images { id }
    contexts { id }
    lastUpdate
    creationDate
    creator { id }
  }
}
```

## Fragen
**Frage erstellen**
```graphql
mutation createQuestion {
  createQuestion(
    data: {
      surveyID: "",
      type: CHOICE,
      description: "",
      value: ""
    }
  ) {
    question {
      id
      type
      value
      lastUpdate
      description
      creationDate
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


## Bilder
**Bild zur Umfrage hinzufügen**
```graphql
mutation createImage($file: Upload!) {
  createBonusImage(
    data: {
      tags: [${tagData}],
      surveyID: "${surveyID}"
    },
    image: $file
  ) {
    image { id name }
  }
}
```

**Bild aus Umfrage entfernen**
```graphql
mutation deleteImage {
  deleteBonusImage(
    imageID: "${imageID}"
  ) { success }
}
```
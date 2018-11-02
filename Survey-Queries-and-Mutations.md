## Umfragen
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
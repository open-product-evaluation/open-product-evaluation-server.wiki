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
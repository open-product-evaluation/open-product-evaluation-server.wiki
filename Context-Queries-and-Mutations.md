# Kontexte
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
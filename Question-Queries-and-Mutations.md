# Fragen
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
mutation updateQuestion {
  updateQuestion(
    questionID: "",
    data: {
      value: "",
      description: ""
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

**Frage entfernen**
```graphql
mutation deleteQuestion {
  deleteQuestion(questionID: "") { success }
}
```
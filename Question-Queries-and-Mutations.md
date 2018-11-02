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

## Label

**Label hinzufügen**
```graphql
mutation createLabel {
  createLabel(
    data: {
      label: "",
      value: 0.0
    },
    questionID: "",
  ) {
    label {
      id
      label
      value
    }
  }
}
```

**Label bearbeiten**
```graphql
mutation updateLabel {
  updateLabel(
    data: {
      label: "",
      value: "",
    },
    questionID: "",
    labelID: "",
  ) {
    label {
      id
      label
      value
    }
  }
}
```

**Label entfernen**
```graphql
mutation deleteLabel {
  deleteLabel(labelID: "", questionID: "") { success }
}
```

## Choices

**Choice hinzufügen**
```graphql
mutation createChoice {
  createChoice(data: {label: ""}, questionID: "") {
    choice {
      id
      image { id }
      label
    }
  }
}
```

**Choice bearbeiten**
```graphql
mutation updateChoice {
  updateChoice(data : {
    label: ""},
    questionID: "",
    choiceID: ""
  ) {
    choice {
      id
      code
      label
    }
  }
}
```

**Choice entfernen**
```graphql
mutation deleteChoice {
  deleteChoice(questionID: "", choiceID: "") { success }
}
```

## Items

**Item hinzufügen**
```graphql
mutation createItem {
  createItem(data: {label: ""}, questionID: "") {
    item {
      id
      image { id }
      label
    }
  }
}
```

**Item bearbeiten**
```graphql
mutation updateItem {
  updateItem(data: {label: ""}, questionID: "", itemID: "") {
    item {
      id
      image { id name url hash }
      label
    }
  }
}
```

**Item entfernen**
```graphql
mutation deleteItem{
  deleteItem(itemID: "", questionID: "") { success }
}
```
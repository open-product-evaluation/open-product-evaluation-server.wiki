# Geräte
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

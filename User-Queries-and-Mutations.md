# User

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
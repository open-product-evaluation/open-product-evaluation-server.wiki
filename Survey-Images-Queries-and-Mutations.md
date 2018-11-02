# Bilder einer Umfrage

**Bild hinzufügen**
```graphql
mutation createImage($file: Upload!) {
  createBonusImage(
    data: {
      tags: ["", ""],
      surveyID: ""
    },
    image: $file
  ) {
    image { id name }
  }
}
```

**Bild entfernen**
```graphql
mutation deleteImage {
  deleteBonusImage(
    imageID: ""
  ) { success }
}
```
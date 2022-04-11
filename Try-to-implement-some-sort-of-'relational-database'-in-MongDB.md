Onderzocht door: [Jesse](https://github.com/JeffTC72)

# Relational database
Met een relational database wordt bedoeld dat alle documenten met elkaar verbonden zijn. Het voordeel van een relational data structuur is dat er minder aanvragen verstuurd hoeven worden naar de database en de informatie zo dus sneller opgehaal dkan worden. Er zijn 2 verschillende manieren van een relational database maken: Embedded relations en Referenced relations.

## Embedded relation.

Bij een embedded relation plaats je het hele data document in een object. Het main document waar ook de naam van het restaurant instaat is dan als het ware een eigen database voor het document van 'images', dit kan echter wel een nadeel zijn voor grotere documenten. Hier onder staat een voorbeeld:

```
{
  "name": "Wereldrestaurant A2",
  "slug": "wereldrestaurant-a2",
  "location": {
    "address": "Sijsjesbergweg 16, Amsterdam",
  },
  "images": {
    "bg": {
      "src": "/public/images/wereldrestaurant-a2.jpg ",
      "alt": "afbeelding"
    }
  },
}
```

## Referenced relations

Bij een referenced relation staat er in het field van het document geen data zoals een String, maar een objectId. Dit objectId refereerd dan naar een ander data document dat in een andere collectie staat. Deze objectId's kan je dan bij het inladen van de data vullen met het bijbehorende document door gebruik te maken van `.populate()`. Hier onder volgt een voorbeeld van data met een referenced relation:

```
{
  "restaurant": {
    "$oid": "6246f68bd332ce66c2cda4e9"
  },
  "reccomendation1": {
    "$oid": "625454c3895171c5de80d3ab"
  },
  "__v": 0
}
```

Het veld voor reccomendation1 wordt met `.populate()` gevuld met deze data.
```
{
  "item": "Kipsate",
  "restaurant": {
    "$oid": "625454c3895171c5de80d3ab"
  },
  "img": "https://www.eefkooktzo.nl/wp-content/uploads/2019/07/Kipsate.jpg"
}
```

### Bronnen
https://www.tutorialspoint.com/mongodb/mongodb_relationships.htm#:~:text=Relationships%20in%20MongoDB%20represent%20how,of%20storing%20addresses%20for%20users.

https://www.mongodb.com/docs/manual/tutorial/model-referenced-one-to-many-relationships-between-documents/
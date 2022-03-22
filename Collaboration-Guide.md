# Rules

## Git
Voor elke nieuwe feature moet er een branch aangemaakt worden met de naam 'feat/{featurenaam}'

## MVC
Deze applicatie maakt gebruik van een MVC structuur dat houdt een aantal dingen in:

### Structuur
Je gebruikt **models** om bepaalde datastructuren te maken voor bijvoorbeeld: "Users", "Restaurants" of "Reviews". Deze models kunnen opgehaald of aangepast worden met **controllers**. In de controllers gebeurt dus alle logica qua opslaan, updaten, error handling etx. En met de controllers kan je dus ook data meegeven aan de views, zodat je deze data kan weergeven.

### Waarom MVC?
MVC is handig om te gebruiken om je project zo gestructureerd mogelijk te houden door verschillende aspecten van een functie op te splitsen. Dit betekent dus dat je makkelijker kan debuggen, maar ook dat meerdere mensen aan een functie kunnen werken omdat niet alle code in 1 bestand plaats vind.

### Models
In de models folder komen alle Mongoose Models te staan.

**Index.js**
Er is ook een index.js. Daar moet elke model in geinclude worden, zodat we geen models uit verschillende files hoeven te includen, maar alle models kunnen includen vanaf de models/index zie het voorbeeld hieronder:

Model
```
const User = require('./User');
const Restaurant = require('./Restaurant');
const Review = require('./Review');
const Image = require('./Image');

module.exports = {
    User: User,
    Restaurant: Restaurant,
    Review: Review,
    Image: Image,
};

```

In een controller
```
const { User, Restaurant, Review } = require('../models');
```

### Views
In deze map komen alle HBS views te staan.

**Partials**
De partials zijn stukjes template die op elke pagina voorkomen die dus 1x gemaakt worden. Deze zijn terug te vinden in views/partials.



**Auth**
Deze map wordt specifiek gebruikt voor de login/register views

En voor elke andere functie wordt er ook een submap gemaakt in de views folder. Bijvoorbeeld:
Bij een restaurant lijst en detail pagina plaats je deze in /views/restaurants en dan is het eigenlijk gebruikelijk om de lijstpagina 'index.hbs' te noemen en de detailpagina 'show.hbs'. 

**Home**
Dit is de view van de home pagina.

### Routes
Voor elke functionaliteit moet er een route bestand aangemaakt worden in de routes folder.
Elke get of post route verwijst naar een passende controller, die geïncluded moet worden vanuit de controllers folder, met de functies voor deze route.

Voorbeeld:
```
const express = require('express');
const router = express.Router();
const {name}Controller = require("../controllers/{home}");

router.get('/', {name}.{functie);
router.get('/nog-een-route', {name}.{functie);

module.exports = router;
```

### Controllers
Voor elke functionaliteit moet er een controller bestand aangemaakt worden in de controllers folder.
In de controllers bestanden komen de functionaliteiten, zoals: ophalen van data en het renderen van views, van de bijhorende route.
De functionaliteiten van het registersysteem kunnen wel samen in een authorization.js.

Verder moet je niet vergeten de functionaliteiten toe te voegen in de module.exports, zodat deze gebruikt kunnen worden bij je routes. Zie het voorbeeld hieronder

```
const index = (req, res) => {
	const page = {
		title: "Home"
	};
    
	res.status(200).render('home', { 
		page: page,
	});
};

module.exports = {
	index: index
};
```

## Sass
Voor dit project wordt sass gebruikt op een gestructureerde manier. Alle sass bestanden zijn te vinden in resources/sass.
Dit houdt in dat er voor elke pagina een nieuw scss bestand gemaakt moet worden met **'_pagina.scss'.** Niet het laagstreepje vergeten.
Als er iets is dat op meerdere pagina's gebruikt moet worden kan dat in de _global.scss. Na het maken van je nieuwe _pagina.scss moet je niet vergeten deze toe te voegen onder // Pages in app.scss. Dit kan zonder de extentienaam. Zie het voorbeeld hieronder.

```
// Pages
@import 'restaurants';
@import 'pagina'

```

Wanneer je de sass aan het schrijven bent, moet `npm run sass` runnen, zodat de sass gecompiled(omgezet) wordt naar css.




## Extra Tools

### Functions.js

Als je een functie maakt die niet pagina speciek is, kan je deze plaatsen in de utils/Functions.js en dan includen in de controller. Zie het voorbeeld hieronder:

Functions.js
```
const exampleFunction = (param1, param2) => {
    console.log(param1);
    console.log(param2)
};

module.exports = {
    exampleFunction: exampleFunction,
};

```

In de controller
```
const { exampleFunction } = require('../utils/Functions');

const avg = exampleFunction(param1, 'param2');

res.status(200).render('restaurants/show', { 
    page: page,
    avg: avg,
});
```

### HBS Helpers

Als je een hbs functie hebt kan je deze plaatsen in de config/hbs-helpers.js
Deze werkt hetzelfde als de Functions.js


Onderzocht door: [Claudio](https://github.com/claudiobak)

## What are CSS preproccers & postprocessors

Developers gebruiken pre and postprocessors omdat het het makkelijke maakt om repetitive tasks te automatiseren, daarnaast vermindert het errors en kun je herbruikbare code snippets schrijven. Elke CSS preprocessor heeft een zijn eigen syntax die gecompiled wordt tot regular CSS zodat de browser het kan renderen aan de clientside.

## Which preprocessors & postprocessors are the most populair?
### 1. Sass/Scss

SASS is de meest mature en stabiele en populairste preprocessor die er beschikbaar is op het moment. SASS werdt gereleased in 2006, en is sindsdien erg populair. Sommige features zijn inmiddels als geïntergreed in regular css (zoals costum properties) maar desalniettemin blijft het een handige & populaire extentie voor developers. Met SASS gebruik je geen curly brackets bij het nesten van code, met SCSS doe je dit wel. Daarom vind ik persoonlijk SCSS prettiger werken omdat dit voor mij veel overzichtelijker is.

### 2. LESS
LESS werdt gereleased in 2009, en is daarmee een van de oudste. Het heeft veel dezelfde features als SASS. Denk hierbij aan functions en mixins. Ook is de syntax erg vergelijkbaar met regular CSS, daarom is de learning curve van LESS ook niet heel hoog.

### 3. Stylus
Stylus werg gelaunched in 2010. Ook is Stylus minder populair en heeft een kleinere userbase dan SASS en LESS. Het is gebouwd met Node.JS en wordt vaak ook in combinatie met Node gebruikt. Ook gebruikt Stylus geen curly brackets om code blocks te maken. Sommige developers vinden dit ook prettiger werken, echter ik vind het minder prettig omdat ik al zo gewend ben om brackets te gebruiken. Het maakt het voor mij alleenmaar onoverzichtelijk.

### 4. PostCSS
PostCSS is een van grootste alternatieven van SASS, LESS en Stylus. Het grootste verschil tussen PostCSS en de andere preprocessors is dat PostCSS de gebruiker laat kiezen welke functionaliteiten ze willen toevoegen om te gebruiken, terwijl de andere over het algemeen gelijk alle functionaliteiten out of the box hebben.

## SASS/SCSS 

Wij hebben er voor gekozen om SASS/SCSS te gebruiken voor dit project. De reden dat we SASS/SCSS gebruiken i.p.v. andere preprocessors is dat SASS/SCSS veruit de meest populaire preprocessors is. Ook wordt de github page van SASS/SCSS regelmatig geupdate, waaruit we kunnen concluderen dat SASS/SCSS goed gesupport wordt. [SASS Github page](https://github.com/sass/sass)

## Syntax
### Nesting:
SASS/SCSS laat de gebruiker toe om CSS selectors te nesten zodat de gebruiker niet onnodig lange CSS selector titels hoeft te typen. 

Dus stel je schrijft in regular CSS:

```css
section {
  background-color: #000000;
}

section article {
  padding: 1em;
}

section article div {
  margin: 1em;
}

section article div p {
  font-size: 1em;
  color: #fff;
  font-family: 'Poppins', sans-serif;
}
```


Dan schrijf je in SCSS:

```css
section {
  background-color: #000000;

  article { 
    padding: 2em;

    div{
      margin: 1em;

      p{
        font-family: 'Poppins', sans-serif;
        color: #fff;
        font-size: 1em;
      }
    }
  }
}
```


Of in SASS:

```css
section 
  background-color: #000000

  article 
    padding: 2em

    div
      margin: 1em

      p
        font-family: 'Poppins', sans-serif
        color: #fff
        font-size: 1em
      
    
  

```

### Mixins
Mixins maken het mogelijk om gemakkelijk meerdere CSS regels samen te voegen.

Dus stel je schrijft in regular CSS:
```css
nav ul {
margin: 0;
padding: 0; 
list-style: none;
}

nav ul li {
display: inline-block;
margin-left: -2px;
margin-right: 2em;
}
```


Dan schrijf je in SCSS:

```css
@mixin reset-list {
  margin: 0;
  padding: 0;
  list-style: none;
}

@mixin horizontal-list {
  @include reset-list;

  li {
    display: inline-block;
    margin: {
      left: -2px;
      right: 2em;
    }
  }
}

nav ul {
  @include horizontal-list;
}
```


Of in SASS:

```css
@mixin reset-list
  margin: 0
  padding: 0
  list-style: none


@mixin horizontal-list
  @include reset-list

  li
    display: inline-block
    margin:
      left: -2px
      right: 2em




nav ul
  @include horizontal-list
```
### Import
Doormiddel van de @import feature kan de developer de CSS opdelen in meerdere bestanden. Dit maakt de CSS een stuk overzichtelijker omdat je direct weet bij welke file je moet zijn om de styling van een bepaalde pagina of component aan te passen.
Vaak maakt de developer een app.scss aan waarin alle losse SCSS files worden geïmporteerd doormiddel van de @import feature.

Een voorbeeld van de indeling van een bestand waarin alle losse SCSS bestanden in worden geïmporteerd is:

```css
@import 'variables';
@import 'utility classes';
@import 'partials'

@import 'homepage';
@import 'register';
@import 'login';
```

## How do I run CSS preprocessors & postprocessors


### Script in node.js
Je kan SASS/SCSS runnen via node. Dit doe je door eerst Node te installeren in je project.
Type dan het volgende in de commandline/terminal:
```shell
npm install
```
Installeer vervolgens SASS/SCSS met het volgende command:
```shell
npm install -g sass
```
Vervolgens voeg je het volgende toe in de script sectie in de package.json file :
```shell
 "scripts": {
    "start": "node server.js",
    "sass": "node-sass --watch resources/sass/app.scss -o public/css --output-style compressed"
  },
```
Ook kan je zoals hierboven " --output-style compressed" erachter zetten. Dit zorgt ervoor dat de output van de SASS/SCSS gecompressed wordt waardoor de bestandsgrote kleiner is wat kan bijdragen aan snellere laad tijden voor je webapplicatie.

## Bronnen
* https://sass-lang.com/documentation
* https://www.npmjs.com/package/sass
* https://raygun.com/blog/css-preprocessors-examples/




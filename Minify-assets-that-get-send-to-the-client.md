# Editing Minify assets that get send to the client

Een minifier zorgt er met verschillende methoden voor dat de bestandsgrootte kleiner wordt. Bij 'cssnano' wordt dit onder andere bijvoorbeeld gedaan door waarden te vervangen voor een kleinere equivalent, door selectors samen te voegen en witruimte weg te halen.

Wij hebben geen 'cssnano' gebruikt, maar wel 'Sass'. Wij gebruiken dus 'Sass' om onze CSS te schrijven. De hoofdfeature van 'Sass' is het nesten, het importeren en exporteren van partials, maar 'Sass' is ook goed voor het verkleinen van het CSS bestand. De "sass" command vertaalt het Sass-bestand naar een verkleind CSS bestand (zie "Voorbeeld" hieronder).

## Voorbeeld

**Input:**

Nested Sass syntax:

```sass
.discover {
  h1 {
    font-size: 1.4em;
    position: relative;
    top: 1em;
    left: .5em;
    letter-spacing: .07em;
  }
```

**Output:**

Ter optimalisatie van de bestandsgrootte en snelheid van het uitlezen is bij de output hieronder de witruimte weggehaald.

```css
.discover h1{font-size:1.4em;position:relative;top:1em;left:.5em;letter-spacing:.07em}
```

## Bronnen
[1] https://cssnano.co/docs/introduction/
[2] https://sass-lang.com/guide
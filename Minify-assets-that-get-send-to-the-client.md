# Editing Minify assets that get send to the client

Wij gebruiken Sass om onze CSS te schrijven. De hoofdfeature van Sass is het nesten, het importeren en exporteren van partials, maar Sass is ook goed voor het verkleinen van het CSS bestand. Het "sass" command vertaald het sass bestand naar een verkleind CSS bestand (zie "Input & Output" hieronder).

## Input & Output

**Input:**
```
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
```
discover h1{font-size:1.4em;position:relative;top:1em;left:.5em;letter-spacing:.07em}
```
# Structuur

Mijn pagina heeft de volgende structuur:

![image](https://github.com/Robin1224/the-web-is-for-everyone-interactive-functionality-2024/assets/81151231/2fe23b42-0c49-4444-aefd-8f1e797d1ec9)

De pagina zelf heet `favorieten.ejs`, en gebruikt een aantal partials als components.
De partials die ik gebruik op mijn pagina zijn:

1. **head.ejs** - Metadata. Het HTML element <head> staat in deze partial.
2. **nav.ejs** - Header en navigatie. De header bovenaan de pagina staat in deze partial.
3. **house-card.ejs** - Card component voor een huis. Deze partial wordt voor ieder huis in de lijst gerenderd, en de lijst met huizen is in principe een groep van deze partials op een rij.
4. **footer.ejs** - Footer. Hier moet uiteindelijk een footer in komen. Dit is tot nu toe nog niet van belang geweest, dus hier staan nu alleen de closing tags in van </body> en </html> <html> <script src=1 href=1 onerror="javascript:alert(1)"></script> </html>

## Head.ejs

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <link rel="stylesheet" href="/styles/style.css" />
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <!-- Fallback met dns-prefetch, voor als preconnect niet ondersteund wordt -->
    <link rel="dns-prefetch" href="https://fonts.googleapis.com" />
    <link rel="dns-prefetch" href="https://fonts.gstatic.com" crossorigin />
    <title>Funda</title>
  </head>
  <body>
```

De code in head.ejs is erg simpel. Het is gewoon een normaal HTML <head> element.

Wat wel opvallend is, is dat ik een google font gebruik, en hiernaar link met het rel attribuut "preconnect". Dit vertelt de browser dat het meteen al een connectie kan openen naar de google servers, ook als de pagina nog niet geladen is. Dit betekent dat zodra de font aangeroepen wordt, er niet nog een connectie aangemaakt hoeft te worden, maar dat de browser de resource meteen kan ophalen. 

Preconnect is erg goed ondersteund, maar om toch nog een fallback te hebben voor browsers die het niet ondersteunen, heb ik dezelfde regels ook met "dns-prefetch" geschreven. Dit doet in principe hetzelfde, alleen is het iets minder snel en modern. Als de browser "preconnect" wel ondersteunt, dan negeert het de "dns-prefetch" regels.
# Structuur

Mijn pagina heeft de volgende structuur:

![image](https://github.com/Robin1224/the-web-is-for-everyone-interactive-functionality-2024/assets/81151231/88f8dd12-3c66-47fc-a0df-9f354778aebe)

De pagina zelf heet `favorieten.ejs`, en gebruikt een aantal partials als components.
De partials die ik gebruik op mijn pagina zijn:

1. **head.ejs** - Metadata. Het HTML element `<head>` staat in deze partial.
2. **nav.ejs** - Header en navigatie. De header bovenaan de pagina staat in deze partial.
3. **house-card.ejs** - Card component voor een huis. Deze partial wordt voor ieder huis in de lijst gerenderd, en de lijst met huizen is in principe een groep van deze partials op een rij.
4. **star-icon.ejs** - Een SVG van een ster. Dit staat in een partial zodat ik de SVG als inline HTML kon gebruiken, maar alsnog makkelijk meerdere keren kon aanroepen.
5. **foot.ejs** - Footer. Hier moet uiteindelijk een footer in komen. Dit is tot nu toe nog niet van belang geweest, dus hier staan nu alleen de closing tags in van `</body>` en `</html>`

# Code

## HTML

### Head.ejs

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

De code in head.ejs is erg simpel. Het is gewoon een normaal HTML `<head>` element.

Wat wel opvallend is, is dat ik een google font gebruik, en hiernaar link met het rel attribuut "preconnect". Dit vertelt de browser dat het meteen al een connectie kan openen naar de google servers, ook als de pagina nog niet geladen is. Dit betekent dat zodra de font aangeroepen wordt, er niet nog een connectie aangemaakt hoeft te worden, maar dat de browser de resource meteen kan ophalen. 

Preconnect is erg goed ondersteund, maar om toch nog een fallback te hebben voor browsers die het niet ondersteunen, heb ik dezelfde regels ook met "dns-prefetch" geschreven. Dit doet in principe hetzelfde, alleen is het iets minder snel en modern. Als de browser "preconnect" wel ondersteunt, dan negeert het de "dns-prefetch" regels.

### Nav.ejs

```html
<header>
  <nav>
    <ul class="nav">
      <div class="nav-left">
        <li class="li-logo">
          <a href="/"><img src="./assets/logo.svg" class="logo" /></a>
        </li>
        <li><a href="/">Kopen</a></li>
        <li><a href="/about">Huren</a></li>
        <li><a href="/contact">Verkopen</a></li>
      </div>
      <div class="nav-right">
        <li>
          <a href="/users">
            <img src="./assets/icons/house.svg"/>
            <span>Mijn Huis</span>
          </a>
        </li>
        <li>
          <a href="/profile">
            <img src="./assets/icons/profile.svg"/>
            <span>Robin</span>
          </a>
        </li>
      </div>
    </ul>
  </nav>
</header>
```

De code in Nav.ejs is ook erg simpel. Ik heb een `<header>` element, waarin ik een unordered list maak, en hierin vervolgens list items heb neergezet voor de navigatie links.

### House-card.ejs

```html
<li class="house-card">
  <a href="/house/<%= house.id %>">
    <form method="post" action="/delete/<%= house.id %>">
      <button type="submit" class="delete-house">X</button>
    </form>
    <img
      src="https://fdnd-agency.directus.app/assets/<%= house.poster_image %>"
      alt="<%= house.title %>"
    />
    <div>
      <h2><%= house.street %> <%= house.house_nr %></h2>
      <p>
        <% if (house.summary) { %> 
          <%= house.summary %> 
        <% } else { %> 
          Geen samenvatting beschikbaar 
        <% } %>
      </p>
      <span class="price">€<%= house.price %></span>
      <form class="rating-form" method="POST" data-current-rating="<%- Math.floor(Math.random() * 6) %>">
        <button type="submit" formaction="/rate/<%= house.id %>/1"><%- include('star-icon') %></button>
        <button type="submit" formaction="/rate/<%= house.id %>/2"><%- include('star-icon') %></button>
        <button type="submit" formaction="/rate/<%= house.id %>/3"><%- include('star-icon') %></button>
        <button type="submit" formaction="/rate/<%= house.id %>/4"><%- include('star-icon') %></button>
        <button type="submit" formaction="/rate/<%= house.id %>/5"><%- include('star-icon') %></button>
      </form>
    </div>
  </a>
</li>
```

House-card.ejs is waar het meeste gebeurt. 

Eerst maak ik een list item. Ieder huis in de lijst staat in een list item, en de gehele lijst met huizen is een unordered list. Vervolgens zet ik alles in een link element, zodat de gebruiker op de hele card kan klikken om naar de detailpagina van het huis te gaan. 

Vervolgens heb ik een form met 1 knop. Dit is de delete knop, die op submit een POST request stuurt naar de delete endpoint. Ik gebruik hier een form element, omdat het op vrijwel iedere browser ondersteund is, en ik dan geen clientside JS nodig heb om de knop te laten werken. Zo houd ik rekening met Progressive Enhancement bij het maken van deze knop, en werkt het in vrijwel iedere browser.

Dan heb ik een image van het huis, die ik uit Directus ophaal. Het meeste van de data gebruik ik daarna: ik maak een `<h2>` element aan waar ik het adres van het huis in zet. Dit is in principe de titel van de kaart, omdat huizen natuurlijk geen naam hebben. 

In de span hierna check ik of er een beknopte beschrijving is, omdat niet ieder huis dit heeft. Zo wel, dan toon ik deze. Als dit niet het geval is, dan toon ik een fallback tekst. Ook zet ik de prijs in een `<span>` element.

Ten slotte maak ik een form aan voor het rating systeem. In deze form zet ik 5 knoppen, ieder met een `formaction` attribuut. Zo kan ik voor iedere knop een andere submit URL gebruiken, en hiermee dus een andere rating meegeven in de URL, zonder Javascript of aparte submit knop. Volgens CanIUse is dit een goed ondersteund attribuut, maar ik ben er later wel achter gekomen dat dit wellicht beter gedaan kan worden met 5 radio buttons en een aparte submit knop, die via clientside JS verborgen wordt, en een eventListener op de radio buttons om de form te submitten.

### Star-icon.ejs

```html
<svg xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" viewBox="0 0 53.867 53.867" xml:space="preserve">
  <polygon points="26.934,1.318 35.256,18.182 53.867,20.887 40.4,34.013 43.579,52.549 26.934,43.798 10.288,52.549 13.467,34.013 0,20.887 18.611,18.182 "/>
</svg>
```

Het star-icon.ejs component is alleen een SVG. Deze staat in een partial zodat ik hem als inline CSS kan aanroepen, maar alsnog makkelijk meerdere keren kan gebruiken zonder dat mijn HTML onoverzichtelijk wordt.

## Foot.ejs

```html
  </body>
</html>
```

Het foot.ejs component is in principe nog leeg. Hier moet uiteindelijk een footer komen, maar dit was tot nu toe nog niet van belang. Daarom is dit component op dit moment alleen nog de closing tags van `</body>` en `</html>`

## CSS

### Ratings

```css
/* Fill rating stars up to current rating count */
/* Explanation: https://stackoverflow.com/a/74145405 (CC BY-SA 4.0) */

.rating-form[data-current-rating="1"] > button:not( :nth-child( 1 ) ~ button )  {
  color: var(--primary-color);
}

.rating-form[data-current-rating="2"] > button:not( :nth-child( 2 ) ~ button ) {
  color: var(--primary-color);
}

.rating-form[data-current-rating="3"] > button:not( :nth-child( 3 ) ~ button )  {
  color: var(--primary-color);
}

.rating-form[data-current-rating="4"] > button:not( :nth-child( 4 ) ~ button )  {
  color: var(--primary-color);
}

.rating-form[data-current-rating="5"] > button:not( :nth-child( 5 ) ~ button )  {
  color: var(--primary-color);
}
```

Mijn CSS is over het algemeen niet zo bijzonder, maar in de ratings interactie heb ik wel een data attribuut toegepast, samen met een iets ingewikkeldere selector, om zo de huidige rating van het huis te kunnen tonen.

In de HTML van het house-card.ejs component, zet ik een data attribuut op het form element van de ratings genaamd `data-current-rating`. Op dit moment is er nog geen back-end infrastructuur voor de ratings, dus heb ik ervoor gekozen om dit een willekeurig getal te maken tussen de 0 en de 5, om te kunnen aantonen dat het wel werkt. Uiteindelijk moet dit nummer natuurlijk uit de database gehaald worden.

Vervolgens heb ik in de CSS een aantal selectors staan, ieder voor een bepaalde rating. Deze selector bestaat eigenlijk uit twee delen. Eerst selecteer ik de forms die het data attribuut hebben met een bepaalde value, bijvoorbeeld 3. Vervolgens gebruik ik de first-child selector om de knoppen te selecteren binnen deze forms, in dit geval dus alle knoppen in de forms met een rating van 3.

Op deze knoppen voer ik dan de tweede selector uit, `button:not( :nth-child( 3 ) ~ button )`. Deze selector werkt zo:

1. ☆☆★☆☆ - `:nth-child( 3 )` - Selecteer het laatste element in de lijst die nog gemarkeerd moet worden
2. ☆☆☆★★ - `:nth-child( 3 ) ~ li` - Markeer alle elementen die hierna komen
2. ★★★☆☆ - `:not( :nth-child( 3 ) ~ li )` - Inverteer dit, zorg ervoor dat juist deze elementen _niet_ gemarkeerd zijn

## Javascript

### clientside

```js
const numberWithPeriods = (value) => {
  return value.replace(/\B(?=(\d{3})+(?!\d))/g, ".");
};

prices = document.querySelectorAll(".price");

prices.forEach((price) => {
  const priceValue = price.innerHTML.toString().replace("€", "");
  price.innerHTML = `€${numberWithPeriods(priceValue)}`;
});
```

Ik heb in deze sprint weinig clientside JS gebruikt. De enige clientside JS die ik wel heb staat in `public/scripts/main.js`.

Deze code is bedoeld om de nummers in de huisprijs leesbaarder te maken. Eerst maak ik een functie aan die punten in een nummer zet per duizenden (bijv 5000 -> 5.000). Dit doe ik met een regex expressie. Deze expressie werkt zo:

![image](https://github.com/Robin1224/the-web-is-for-everyone-interactive-functionality-2024/assets/81151231/9c7d89f2-464d-4736-a2c3-e581fb725d9a)

Vervolgens haal ik de prijs uit het `<span>` element in de card component, en haal ik daar eerst het euro teken vanaf, omdat dit niet werkt met de eerder gemaakte functie. Vervolgens voer ik de functie uit op dit nummer, en voeg ik het euro teken weer opnieuw toe.

Zo is de prijs makkelijker leesbaar, maar is het alsnog te zien op browsers die JS niet enabled hebben. De reden dat dit op de client gebeurt en niet op de server, is zodat de prijs een nummer blijft, in plaats van een string.

### server.js

Mijn server.js bestand is over het algemeen vrij standaard. Wel heb ik twee POST routes aangemaakt voor het verwijderen van een huis uit de lijst en het raten. Helaas heb ik het verwijderen van een huis echter niet aan de praat gekregen, en was er nog geen rating ondersteuning aangemaakt in de data layer in Directus.

De code voor de delete POST route ziet er op dit moment als volgt uit, maar helaas werkt het nog niet zoals het zou moeten:

```js
app.post("/delete/:id", function (request, response) {
  const id = request.params.id;
  // Gebruik de request parameter id en haal het juiste huis op
  fetchJson("https://fdnd-agency.directus.app/items/f_list/6").then((apiData) => {
    delete apiData.data.houses[id];

    fetch("https://fdnd-agency.directus.app/items/f_list/6", {
      method: "PATCH",
      headers: {
        "Content-Type": "application/json",
      },
      body: JSON.stringify(apiData),
    });

    console.log(`Deleted house with id: ${id}`);
  });
  response.redirect(303, "/favorieten");
});
```

## Conventies

Ik heb in deze sprint geprobeerd om zo veel mogelijk te denken aan de principes en conventies die aan ons aangeboden zijn.

### DRY

Ik heb geprobeerd om zo veel mogelijk te werken volgens DRY. Dit heb ik gedaan door bijvoorbeeld HTML code die meerdere keren voorkomt in partials te zetten. Zo heb ik bijvoorbeeld de card component in een partial gezet, en roep ik deze aan voor ieder item in de huizenlijst, en roep ik binnen deze card component weer meerdere keren een partial aan waarin ik de ster SVG gezet heb.

### Progressive Enhancement

Ook heb ik geprobeerd om te werken via Progressive Enhancement. Dit heb ik toegepast door bijvoorbeeld zo weinig mogelijk clientside JS te gebruiken, en zo veel mogelijk logica door de browser zelf te laten doen. Daarom heb ik alle knoppen die een API aanroepen bijvoorbeeld in een form gezet, zodat de browser deze logica zelf kan doen, en ik alleen op de server deze request hoef af te handelen. Dit zorgt ervoor dat ook mensen met een verouderde browser, of mensen die javascript uit hebben staan, alsnog de functies van de websites kunnen gebruiken. 

Daarnaast heb ik ook veel van mijn gebruikte elementen en CSS properties getest op CanIUse. Hierdoor kan ik zeker zijn dat de technieken die ik gebruik op mijn website goed ondersteund worden en dat (bijna) iedereen een werkende website en bruikbare te zien krijgen.

### Semantiek

Ten slotte heb ik geprobeerd om semantische HTML te schrijven. Ik heb geprobeerd om ieder element de juiste naam te geven, en de structuur van mijn HTML goed semantisch te houden. Zo heb ik bijvoorbeeld een `<header>` met een `<nav>` element, met hierin een `<ul>` en `<li>` elementen voor de navigatie links. Ook heb ik bijvoorbeeld een `<span>` element gebruikt wanneer ik 1 zin of woord moest tonen, en een `<p>` bij meerdere zinnen.
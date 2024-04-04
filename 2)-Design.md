Mijn design in deze sprint is erg simpel, omdat ik vooral doorbouw op wat ik de vorige sprint al heb gemaakt. Ik heb daarom geen uitgebreide schetsen hoeven maken en heb de designfase erg snel doorgelopen. 

Mijn design is dan uiteindelijk om 5 sterren naast elkaar te hebben als rating systeem, en een knop om huizen te kunnen verwijderen uit een lijst.

## UI States

Wel heb ik een wireflow gemaakt voor de verschillende UI states in mijn website. Deze ziet er als volgt uit:

![image](https://github.com/Robin1224/the-web-is-for-everyone-interactive-functionality-2024/assets/81151231/22b841ab-a9e6-4532-bbd8-29ec8405721e)

Uiteindelijk heb ik echter ervoor gekozen om sterren te kiezen voor mijn rating systeem in plaats van likes zoals in deze schets.

### Uitleg

De interactie in deze schets werkt als volgt:
1. Gebruiker kan klikken op like of dislike
2. Dit stuurt een POST request naar de API
3. De API updatet de likes op het huis
4. De pagina haalt opnieuw de geupdatete likes op en toont deze aan de gebruiker

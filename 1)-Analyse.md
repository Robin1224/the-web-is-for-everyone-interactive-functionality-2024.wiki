De analyse fase was deze sprint vrij kort. De user stories en ontwerpvraag waren in principe hetzelfde als de vorige sprint, maar in deze sprint ging het vooral over User Story 3: 

> _As a User, I want to be able to create custom ratting points so that so I have a better control over qualities of the object that I value._

Hierbij worden de _custom_ rating points nog niet per se verwacht, maar is het wel de bedoeling dat je een rating kan opsturen per huis.

Dit ga ik maken door middel van een POST request, die aangeroepen wordt door een form op de `house-card` component. Hier ben ik van plan om een form aan te maken met 5 knoppen die ieder een andere rating meegeven aan de request URL.

Ook wil ik proberen om een delete knop te maken voor de `house-card` components zodat een gebruiker huizen kan verwijderen uit zijn lijst. Dit was ook aangegeven als een focus punt in de feedback aan het einde van de vorige sprint.
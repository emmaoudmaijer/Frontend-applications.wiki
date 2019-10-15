### Template basics:

Nieuwe Ember templates maak je met de command line. De CLI helpt om ervoor te zorgen dat de nieuwe bestanden op de juiste plaats in de mapstructuur van de app komen.

```js
ember generate component my-component-name
ember generate route my-route-name
```
Je kunt scripttags niet rechtstreeks in een sjabloon gebruiken en moet acties of Component Lifecycle Hooks gebruiken om uw app te laten reageren op gebruikersinteracties en nieuwe gegevens. 

Voeg geen links toe aan uw eigen lokale CSS-bestanden binnen het hbs-bestand. Stijlregels zouden in plaats daarvan in de app / styles-map moeten staan. app / styles / app.css is standaard inbegrepen in de app-build. Voor CSS-bestanden in de stijlenmap kunt u meerdere stijlbladen maken en reguliere CSS-API's zoals importeren gebruiken om ze aan elkaar te koppelen. Als u CSS van een npm-pakket of iets dergelijks wilt opnemen, raadpleegt u Add-ons en afhankelijkheden voor instructies. Lees de volgende sectie hieronder om stijlen via een CDN te laden.

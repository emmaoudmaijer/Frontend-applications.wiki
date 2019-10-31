# Ember framework

Voor het project werk ik met het framework [Ember](https://emberjs.com/)

## Onderzoek naar Ember
Ik heb onderzoek gedaan naar hoe de template basics werken bij Ember en wat de voor en nadelen zijn. Ook lees je wat ik zelf van Ember vind nu ik het aan het gebruiken ben.

### Routing:
Een nieuwe route aanmaken in Ember:
```
ember generate route route-name
```
Als je deze commando uitvoerd in je terminal, word er automatisch een router.js file aangemaakt waar je route in komt te staan. Dit doet ember dus gelijk zelf al voor je.

```js
Router.map(function() {
  this.route('about', { path: '/about' });
  this.route('favorites', { path: '/favs' });
});
```
### Template basics:

Nieuwe Ember templates maak je met de command line. De CLI helpt om ervoor te zorgen dat de nieuwe bestanden op de juiste plaats in de mapstructuur van de app komen.

```js
ember generate component my-component-name
ember generate route my-route-name
```

### Do's & Don'ts:
* Je kunt scripttags niet rechtstreeks in een template gebruiken en moet acties of Component Lifecycle Hooks gebruiken om de app te laten reageren op gebruikersinteracties en nieuwe gegevens. 
* Voeg geen links toe aan je eigen lokale CSS-bestanden binnen het hbs-bestand. Stijlregels zouden in plaats daarvan in de app / styles-map moeten staan. app / styles / app.css is standaard inbegrepen in de app-build. 
* Statements als if & unless zitten in Ember als built-in helpers. Helpers kunnen op drie manieren worden ingeroepen:

1.
De eerste stijl van aanroep is inline-aanroep. Dit lijkt op het weergeven van een eigenschap, maar dan accepteren helpers argumenten.
<div>
  {{if this.isFast "zoooom" "putt-putt-putt"}}
</div>
```
{{if}} returns "zoooom" wanneer isFast true is, en "putt-putt-putt" wanneer isFast false is. Helpers worden aangeroepen als inline-expressies, geven een enkele waarde weer, net zoals eigenschappen een enkele waarde zijn.

2.
Nested invocation is een andere optie om een helper te helpen. Net als inline helpers, geneste helpers geven een single value terug. Deze template rendert alleen "zoooom" als isFast en isFueled beide true zijn:

```js
<div>
  {{if this.isFast (if this.isFueled "zoooom")}}
</div>
```
De geneste helper die wordt geroepen geeft eerst "zoooom" terug, alleen als isFueled true is. 

3.
De derde vorm van helper gebruik is block invocation. Gebruik blokhulpmiddelen om slechts een deel van een template weer te geven. De aanroep van een helper blokkeren is te herkennen aan het # voor de naam van de helper en de afsluitende {{/ dubbele accolade aan het einde van de aanroep.

Deze template toont voorwaardelijk alleen eigenschappen aan een persoon als deze aanwezig is:
```js
{{#if this.person}}
  Welcome back, <b>{{this.person.firstName}} {{this.person.lastName}}</b>!
{{/if}}
{{if}} checks for truthiness, which means all values except false, undefined, null, '', 0 or [] (i.e., any JavaScript falsy value or an empty array).
```

## Voor en nadelen van Ember
Voordelen van Ember:

* Duidelijke quickstart tutorial.
* Routing gaan makkelijk door middel van 1 commando in de terminal.
* Je kunt testen uitvoeren terwijl je bezig bent met een project om te zien of je applicatie niet stuk gaat. Dit kun je altijd doen wanneer je wilt.

Nadelen van Ember:

* Onoverzichtelijke normale tutorial met te veel stappen en informatie. Tutorial geeft weinig voorbeelden.
* Data inladen gaat erg lastig. Fake data toevoegen gaat daarintegen wel makkelijker.
* Weinig bekend over problemen als je zoekt op het internet.
* Tutorials niet up to date.
* Heel veel bestandjes die je project onoverzichtelijk maken.

## Wat vind ik zelf van Ember

Aan het begin van het project was ik sceptisch. Ember werd door de meeste studenten niet gekozen omdat het niet het beste framwork zou zijn. Ik wilde zelf op onderzoek uit gaan om te kijken wat mijn mening hierover was. Ik begon met het vergelijken van verschillende frameworks en het viel me op dat er niet heel veel positieve feedback was op het internet. Toch besloot ik om Ember te gaan proberen omdat ik ook nog geen ervaring had met andere frameworks en het me interessant leek om Ember uit te gaan testen.

Ik begon met de quickstart tutorial van Ember die ik fijn vond om te doen en ik had al snel een project opgestart gekregen door de makkelijke korte tutorial. Vervolgens ging ik verder met de gewone tutorial, daar liep ik eigenlijk gelijk vast. Ik vond dat je weinig feedback kreeg en het stoorde me dat ik vaak net wat anders op mijn scherm kreeg dan wat je moest krijgen. Dit kwam doordat de tutorial niet up to date was en je daardoor soms te oude voorbeelden kreeg. Routing met Ember vond ik wel fijn. Je moet het wel even door hebben maar met 1 command in de CLI heb je een route aangemaakt. Dit vond ik ook soepel gaan bij mij. Wat ik ook minder vind aan Ember is dat je een hele lijst met bestandjes automatisch mee download, terwijl je eigenlijk bijna de helft niet gaat gebruiken. Dit maakt je project wel onoverzichtelijk. 

## Conclusie:

Ik weet op dit moment niet of ik Ember nog een keer ga gebruiken. Het ligt er aan wat voor soort project je gaat doen. Het lijkt me namelijk ook interessant om andere frameworks uit te proberen. Dan kan je namelijk pas echt voor jezelf bepalen welke je fijner vindt.
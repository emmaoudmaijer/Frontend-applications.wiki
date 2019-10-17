# Week 1 Frontend applications

## Dag 1: Installatie en opzet
Op de eerste dag van het project ben ik begonnen met de opzet van mijn repo en mijn wiki en even gekeken hoe alles ook al weer zat met github en node.js. Na dat ik dit weer onder de knie had heb ik onderzoek gedaan naar Ember en dit proberen te installeren voor mijn project. 

Ik heb vooral onderzoek gedaan naar de template basics van Ember:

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


Na het installeren van Ember heb ik een quickstart gedaan waarmee ik alvast gelijk een opzet heb voor mijn project en verschillende routes aangemaakt.

## Dag 2: Concept bedenken

Tijdens de tweede dag van het project ben ik bezig geweest met het bedenken van een concept en schetsen gaan maken. Ook heb ik en doelgroep gekozen om verder mee te werken.

### Doelgroep: 
Fotografen en mensen in de filmwereld die geinteresseerd zijn in oude objecten in de film/fotografie wereld.
### Het concept:
Ik wil een website gaan maken waar de doelgroep informatie kan ophalen over oude objecten die te maken hebben met video en fotografie. Deze objecten moet je kunnen filteren op 
* Categorie (dus film, foto's, camera's, verschillende stijlen van foto's etc.)
* Jaartal
* land van herkomst

Ook lijkt het me interessant als de doelgroep bij elk object kan zien wat voor manieren zijn er toegepast tijdens het fotograferen zoals sepia en zwart-wit, de overige informatie bij het object te kunnen vinden en meer te weten komen over de technische onderdelen van de camera's voor vroeger en nu.

In de middag heb ik een pitch gegeven aan de opdrachtgever Cindy Zalm en meer geleerd over Sparql en hoe je data kunt ophalen voor je eigen concept.

## Dag 3:
Op de derde dag van het project in leiden ben ik verder gegaan met de tutorial van Ember en heb ik een goede basis opgezet voor mijn applicatie voor foto en film liefhebbers. Ik ben vervolgens verder gegaan met een goed begin aan de site om deze uit te werken en alvast de home pagina vorm te geven. In de middag heb ik even gekeken naar welke data ik precies op wil halen met Sparql:
* Afbeeldingen van tassen, foto's in bijvoorbeeld sepia zwart-wit, camera's etc.
* De informatie over elk voorwerp in de film/foto wereld.
* De titel, jaartal (mits deze aanwezig is), overige informatie.

## Dag 4:

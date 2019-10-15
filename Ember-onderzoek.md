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
Nested invocation is another way to use a helper. Like inline helpers, nested helpers generate and return a single value. For example, this template only renders "zoooom" if both isFast and isFueled are true:

```js
<div>
  {{if this.isFast (if this.isFueled "zoooom")}}
</div>
```
The nested helper is called first returning "zoooom" only if isFueled is true. Then the inline expression is called, rendering the nested helper's value ("zoooom") only if isFast is true.

3.
The third form of helper usage is block invocation. Use block helpers to render only part of a template. Block invocation of a helper can be recognized by the # before the helper name, and the closing {{/ double curly brace at the end of the invocation.

For example, this template conditionally shows properties on person only if that it is present:
```js
{{#if this.person}}
  Welcome back, <b>{{this.person.firstName}} {{this.person.lastName}}</b>!
{{/if}}
{{if}} checks for truthiness, which means all values except false, undefined, null, '', 0 or [] (i.e., any JavaScript falsy value or an empty array).
```


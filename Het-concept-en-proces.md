
Tijdens het project bij frontend applications ben ik bezig geweest met het bedenken van een concept voor het nationaal museum van wereldculturen [NMWC](https://www.afrikamuseum.nl/nl/themas/onze-collectie-1?gclid=Cj0KCQjw6eTtBRDdARIsANZWjYaDdzuJw6gfUXT65gssgV_yT2V9FASpszgdB04drYlTOWh2ZV4CmXQaAhKsEALw_wcB). 

Ik begon met een aantal schetsen maken van verschillende ideeen die in me op kwamen. 
![schets concept](images/schetsen.png)

Ook heb ik en doelgroep gekozen om verder mee te werken.

### Doelgroep: 
Fotografen en mensen in de filmwereld die geinteresseerd zijn in oude objecten in de film/fotografie wereld.
### Het concept:
Ik wil een website gaan maken waar de doelgroep informatie kan ophalen over oude objecten die te maken hebben met video en fotografie. Deze objecten moet je kunnen filteren op 
* Categorie (dus film, foto's, camera's, verschillende stijlen van foto's etc.)
* Jaartal (optioneel)
* land van herkomst (optioneel)
* omschrijving (optioneel)

Ook lijkt het me interessant als de doelgroep bij elk object kan zien wat voor manieren zijn er toegepast tijdens het fotograferen zoals sepia en zwart-wit, de overige informatie bij het object te kunnen vinden en meer te weten komen over de technische onderdelen van de camera's voor vroeger en nu.

Het idee is dat je op de site komt, en door de collectie kan scrollen van nieuwste voorwerpen tot oudste. je scrolt eigenlijk door de jaren heen. Je moet uiteindelijk  ook kunnen filteren op jaaral en categorie. Ook kan je de voorwerpen die je interessant vind opslaan door deze een like te geven. Als je klikt op lees meer bij een voorwerp tussen de collectie, wordt je gestuurd naar de detailpagina van het object waar je op geklikt hebt. Deze detailpagina staat op de website van het nationaal museum van wereldculturen.

### Welke data heb ik daar voor nodig om mijn idee uit te gaan werken?

Nadat ik mijn concept had bepaald, begon ik met nadenken over welke data ik nodig heb voor het concept en hoe ik dit kon gaan ophalen uit sparql. Ik had in ieder geval nodig:
* Alle type objecten die te maken hebben met film/fotografie. 
* De description ophalen bij elk object als deze aanwezig is.
* Linkje naar de detailpagina van het NMWC.
* Afbeeldingen ophalen bij elk object zodat ik deze kan laten zien op mijn pagina.
* Optioneel: Jaartallen (Uit welk jaar komt elk object). Dit kan interessant zijn voor op de pagina. 

#### Hoe ga ik deze data ophalen?
![data uit sparql](images/sparql.png)

### Uitwerking

* ![Collectie film en foto's nmwc](images/collectiehomepage.png)


* ![Collectie film en foto's nmwc](images/collectiehome.png)
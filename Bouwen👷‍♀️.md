> 05/03/2024 Server opzetten en starten
> 06/03/2024 server sucesvol starten en alle bestanden goed toevoegen.
> 07/03/2024 data fetchen uit api, renderen in html en displayen met html + eerste opzet layout.



### Code conventies
<details>
`Inspringen;` 

* het gebruik van consistente layout, en het inspringen van de code om de structuur ervan duidelijk te maken. Dus bijvoorbeeld 2 spaties om de code leesbaar te houden.

<details><summary>Voorbeeld toepassing</summary>
.
</details>

`Namen van classes en ID's;` 

* Duidelijke en beschrijvende namen aan mijn HTML-elementen geven om de structuur van mijn pagina gemakkelijker te begrijpen. Bijvoorbeeld, de kop van mijn pagina aangeven met een 'Header'

<details><summary>voorbeeld toepassing</summary>
.
</details>
`Scheiding HTML en CSS;` 

* De CSS en HTML code gescheiden houden van elkaar. Dit maakt het gemakkelijker om wijzigingen aan te brengen en maakt je code overzichtelijker.

<details><summary>voorbeeld toepassing</summary>
.
</details>

`Alt-tekst voor afbeeldingen;`
* Voor toegankelijkheid voeg je altijd een Alt-tekst toe aan afbeeldingen om de inhoud of betekenis ervan te beschrijven.
<details>
<summary>voorbeeld toepassing</summary>
.
</details>

`Comments;` 
* Voeg commentaar toe aan de code om te verklaren/uit te leggen wat het doet. Dit helpt jou en andere om je code te begrijpen.
<details><summary>voorbeeld toepassing</summary>
.
</details>
</details>

***

## Server opzetten en starten in Node

In deze fase leer ik meer over de basisprincipes van het maken van een webserver met behulp van Express en de EJS template engine. Ik ga stap voor stap uitleggen hoe ik een server heb opgezet.

### Express
Alleerst introduceer ik Express, een tool in Node.js die het gemakkelijker maakt om een webapplicatie te bouwen. Node.js is een runtime omgeving die het mogelijk maakt om JavaScript serverside uit te voeren. Express biedt functies die het eenvoudiger maken om in node een server te bouwen.

### EJS templates
Ejs is een tempate engine voor JavaScript en Node.js, waarmee je dynamische HTML pagina's kunt maken. Inplaats van statsische HTML wat vast staat, biedt EJS de mogelijkheid om delen van je pagina dynamisch te maken. Als je bijvoorbeeld de naam van een gebruiker op je website wilt laten zien, kun je ejs gebruiken om die naam in te voegen, als de naam verandert geeft de pagina dat automatisch weer. EJS maakt gebruik van speciale tags in je HTML bestand, zoals <%= ... %> voor het invoegen van variabelen. Het doel is dus om dynamisch content te genereren.

Opzetten van een server:

`1. Express pakket importeren`

Eerst importeer je het npm pakket genaamd express, om een webserver mee te maken en routes te kunnen definieren. De onderstaande code voegt alle benodigde functionaliteit toe aan je code.

```Server.js
// Dit is het startpunt van de server
// Hierin importeer je de benodigde pakketten en definieer je de server

// 1. Importeer het npm pakket express uit de node_modules map
import express from 'express';
```
`2. Express applicatie maken`

Vervolgens maak je een nieuwe Express applicatie. Hierin worden alle dingen geplaatst die nodig zijn om een website te bouwen.

```server.js
// 2. Hiermee maak je een nieuwe express app
// Deze app is een object met een aantal methodes die je kunt gebruiken om een server te maken en routes te definiëren
const app = express();
```
`3. Poort instellen`

Hiermee  stel je de poort in waarop de webserver zal luisteren. Het standaard poortnummer is 3000. De express app moet luisteren naar inkomende verzoeken op de opgegeven poort waarbij de server nu wordt gestart.
```Server.js

// 3. Hiermee maak je een nieuwe server op poort 3000
// De ('app') server luistert naar requests op poort 3000
// De server reageert op requests met de juiste route, de server stuurt een response terug naar de client
app.set('port', process.env.PORT || 3000)
app.listen(app.get('port'), function () {
  console.log(`Application started on http://localhost:${app.get('port')}`)
})
```
### De Express server starten via de terminal
* `npm install:` dit commando installeert alle pakketten die zijn gespecificeerd in je package.json bestand. Deze dingen omvatten ook onder andere het express pakket dat is geimporteerd om de server te bouwen
* `npm install express:`Dit commmando installeert het express pakket in je project.
* `npm start:` Dit commando start de server zoals gespecificeerd staat in het "start script" van je package.json bestand. Dit script wordt ingesteld om het bestand te starten waarin je express servercode zich bevindt


***

### Instellen van de EJS template engine
* Met deze code vertel je de server om EJS te gebruiken als de template engine. Dit houdt in dat je dynamische HTML paginas kan maken met gebruik van variabelen. 
* Vervolgens specificeer je de map waarin de EJS bestanden worden opgeslagen. Je stelt dus in dat de server de bestanden met EJS code moet zoeken in de vieuws map van mijn project.

```Server.js
// Hiermee zeg je dat de server de ejs template engine moet gebruiken
// De ejs template engine zorgt ervoor dat je dynamische html pagina's kunt maken
app.set('view engine', 'ejs')
// De server zoekt de ejs bestanden in de views map
app.set('views', './views')
```
### Statische bestanden op de server
Hiermee vertel je de server dat de public map gebruikt moet worden om statische bestanden, zoals css, JS en afbeeldingen te serveren. Dit maakt het mogelijk om deze bestanden direct te gebruiken in je HTML pagina's. Als een client bvb een css bestand wil ophalen kan de server dat direct uit de public map leveren.
```Server.js
// Hiermee zeg je dat de server de public map moet gebruiken voor statische bestanden
// De public map bevat bestanden die je kunt gebruiken in de html pagina's
app.use(express.static('public'))
```
### Index.ejs renderen (zonder data)
Hiermee vertel je de server om de index.ejs pagina te renderen wanneer een gebruiker de hoofdpagina van je website bezoekt (/). 
* Het res.render('index'); vertelt de server om de index.ejs pagina te vinden en te renderen. Deze pagina bevat Html code dat wordt gebruikt voor dynamisce inhoud.
```Server.js
// Hiermee render je de index.ejs pagina
// De server stuurt de index.ejs pagina terug naar de client
app.get('/', function (req, res) {
    res.render('index');
});
```
***

### Data ophalen uit een API

### Importeren van de fetch.json functie
Hier importeer je de fetchjson functie it het fetch-json.js bestand, in de helpers map. Deze functie wordt gebruikt om date op te halen van een API en om te zetten naar een JSON object dat je kan gebruiken in je servercode.

```Server.js
// 7. Hiermee importeer je de fetchJson functie uit het fetch-json.js bestand
// Deze functie haalt data op van een API en zet het om naar een json object
import fetchJson from './helpers/fetch-json.js'
```
### API URL definieren
Hiermee definieer je als constante variable de API URL waaruit je de Json gegevens gaat fetchen
```Server.js

// Hiermee maak je een constante variabele aan met de url van de API
// Deze url bevat de data die je wilt ophalen
const apiUrl = 'https://fdnd-agency.directus.app/items/f_houses';

```
### Index renderen (met data)
Nu de data van de API is opgehaald, kan je deze gebruiken in de renderfunctie van de indexpagina. Hier stuur je de 'index.ejs' pagina terug naar de client, samen met de opgehaalde data van de API. Deze data wordt doorgegeven als een object genaamd houses. De client zal de HTML pagina ontvangen en de opgehaalde data kunnen zien.

```Server.js
// Hiermee render je de index.ejs pagina
// De server stuurt de index.ejs pagina terug naar de client, de client ontvangt de pagina en ziet de html en css
// De client ziet de data van de API in de html pagina
app.get('/', function (req, res) {
    fetchJson(apiUrl).then((apiData) => {
        // Stuur de index.ejs pagina terug naar de client, samen met de opgehaalde data van de API
        res.render('index', { houses: apiData });
    });
});
```
## Index.ejs en CSS styling
De index.ejs template wordt gebruikt om de HTML structuur van de pagina te definiëren, waarbij EJS wordt gebruikt om dynamische inhoud in te voegen.

`<% ... %>:` Dit is een EJS kenmerk dat wordt gebruikt om JavaScript code binnen je HTML in te sluiten. Alles tussen `<%` en `%>` wordt geïnterpreteerd als JavaScript code, maar wordt niet rechtstreeks weergegeven op de pagina.


```Server.js
<section class="bewaarde-huizen">
<h2> Algemeen bewaarde huizen</h2>
<main class="houses">
    <% houses.forEach(function(house) { %>
```
* 
`<%= ... %>:` Dit is ook een EJS kenmerk, maar het wordt gebruikt om variabelen weer te geven binnen je HTML. Het zal de waarde van de variabele op die positie in de pagina invoegen.
* De JavaScript functie forEach() wordt gebruikt om door elk element in de houses array te loopen. Voor elk huis wordt dan de code binnen de {...} uitgevoerd.


```Server.js
 <section class="house">
        <img src="https://fdnd-agency.directus.app/assets/<%= house.poster_image %>">
```
* Dit is een HTML img tag die wordt gebruikt om een afbeelding van het huis weer te geven. De src waarde wordt dynamisch ingevuld met de gegevens die ik heb opgehaald uit de API met de waarde van house.poster_image.
* Voor elke bewaarde huis wordt de afbeeldings URL opgehaald en toegevoegd aan de img tag.



```Server.js
        <article>

            <div class="house-info">
                <div class="house-heading">
                    <h3><%= house.street %></h3>
                    <h3><%= house.house_nr %></h3>
                    <h3><%= house.nr_addition %></h3>
                </div>
                <div class="house-location">
                    <p><%= house.postal_code %></p>
                    <p><%= house.city %></p>
                </div>
                
                <p id="price">€<%= house.price %></p>
            <div class="house-details">
                <p><%= house.m2 %></p>
                <p><%= house.rooms %></p>
            </div>
        </article>
    <% }) %>       
```
*` <h3><%= house.street %></h3>, <h3><%= house.house_nr %></h3>, enz.:` Hier wordt EJS gebruikt om verschillende details van de woning weer te geven, zoals de straatnaam, huisnummer, enz. Deze details worden ingevuld met de werkelijke gegevens van elke woning in de lijst.
*` <p id="price">€<%= house.price %></p>:` Hier wordt de prijs van de woning toegevoegd, voorafgegaan door het eurosymbool. De prijs wordt ingevuld met de werkelijke prijsgegevens van elke woning.

<div class="house-details">: Binnen deze div voegen we extra details toe over de woning, zoals de oppervlakte en het aantal kamers. Deze details worden ingevuld met de werkelijke gegevens van elke woning.

</section>: Hier sluiten we de sectie voor één specifieke woning af.

<% }) %>: Hier sluiten we de forEach-lus af die begon bij <% houses.forEach(function(house) { %>. Dit betekent dat we klaar zijn met het doorlopen van elke woning in de lijst.
* 




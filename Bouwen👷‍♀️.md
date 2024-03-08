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
2. Express applicatie maken
Vervolgens maak je een nieuwe Express applicatie. 

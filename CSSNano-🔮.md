Met het minifyen van een CSS bestand kan de server een stuk sneller geladen worden, omdat door de minifier de enters en spaties in een CSS bestand verwijderd worden. De CSS wordt in een ander bestand verplaatst zonder dat er comments, spaties en enters in het bestand voorkomen. 

## CSSNano
Voor het minifien van onze CSS hebben we CSSNano gebruikt. Dit is makkelijk te installeren en het komt met een aantal opties. CSSNano is een minifier geschreven in Node.js 

#### Installatie
Het installeren en het gebruik van CSSNano is niet ingewikkeld. Eerst moet je ervoor zorgen dat er Node.js geïnstalleerd is in je project. Als dit niet het geval is, kan je [hier](https://nodejs.org/en/) lezen hoe dat moet. Daarna kan je CSSNano installeren via het volgende command: 
```
npm install cssnano postcss --save-dev
```
Vervolgens is het nodig om PostCSS in de dev dependencies te installeren. 
```
npm install --save-dev postcss-cli
```
Daarna is het nodig om een ```postcss.config.js``` bestand aan te maken. Hierin komen de instellingen voor de minifier. De standaard instellingen zien er als volgt uit en kunnen overgenomen worden: 
```
module.exports = {
    plugins: [
        require('cssnano')({
            preset: 'default',
        }),
    ],
};
```
Alles is nu gereed voor gebruik. Als het volgende command gerund wordt in de terminal wordt de CSS verkleint naar een minified bestand (met de juiste bestandsnamen ingevult):
```
npx postcss input.css > output.css
```
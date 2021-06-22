Met het minifyen van een CSS bestand kan de server een stuk sneller geladen worden, omdat door de minifier de enters en spaties in een CSS bestand verwijderd worden. De CSS wordt in een ander bestand verplaatst zonder dat er comments, spaties en enters in het bestand voorkomen. 

## csswring
Een voorbeeld van een package wat de css minified is csswring. Met behulp van PostCss kan de css geminified worden. De voordelen van deze package zijn dat het makkelijk te gebruiken is en dat er een aantal opties zijn die toegepast kunnen worden. Een nadeel is dat de package niet meer geüpdatet wordt, dus er is geen support meer voor nieuwere versies.

## CSSNano
Voor het minifien van onze CSS hebben we CSSNano gebruikt. Dit is makkelijk te installeren en het komt met een aantal opties. CSSNano is een minifier geschreven in Node.js. Deze package wordt nog wel geüpdatet, daarom hebben we voor deze package gekozen. 

#### Installatie
Het installeren en het gebruik van CSSNano is niet ingewikkeld. Eerst moet je ervoor zorgen dat er Node.js geïnstalleerd is in je project. Als dit niet het geval is, kan je [hier](https://nodejs.org/en/) lezen hoe dat moet. Daarna kan je CSSNano installeren via het volgende command: 
```
npm install cssnano postcss --save-dev
```
Vervolgens is het nodig om PostCSS en Gulp in de dev dependencies te installeren. 
```
npm install --save-dev postcss gulp-postcss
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

Het is ook nodig om een ```gulpfile,js``` aan te maken. Hierin komen de taken voor Gulp. Zo weet Gulp welke bestanden er gevolgd moeten worden en welke bestanden gecomprimeerd moeten worden. Het script ziet er als volgt uit: 

```
const gulp = require('gulp');
const postcss = require('gulp-postcss');
const cssnano = require('cssnano');

gulp.task('styles', gulp.series(function() {
  return gulp.src('public/css/*')
    .pipe(postcss(cssnano))
    .pipe(gulp.dest('public/min_css'));
}));

gulp.task('default', gulp.series(function() {
  gulp.watch('public/css/*.css', gulp.registry().get('styles'));
}));

```

Alles is nu gereed voor gebruik. Als het volgende command gerunt wordt worden de css bestanden gewatcht, zodat de veranderingen meteen gecomprimeerd worden naar de min.css bestanden. 
```
gulp
```
Met het minifyen van een CSS bestand kan de server een stuk sneller geladen worden, omdat door de minifier de enters en spaties in een CSS bestand verwijderd worden. De CSS wordt in een ander bestand verplaatst zonder dat er comments, spaties en enters in het bestand voorkomen. 

## Minifiers
### csswring
Een voorbeeld van een package wat de css minified is csswring. Met behulp van PostCss kan de css geminified worden. De voordelen van deze package zijn dat het makkelijk te gebruiken is en dat er een aantal opties zijn die toegepast kunnen worden. Een nadeel is dat de package niet meer geüpdatet wordt, dus er is geen support meer voor nieuwere versies.

### css-minify
Een ander voorbeeld voor een minifier is css-minify. Dit is een simpele minifier die niet met veel opties komt. Het enige dat deze minifier kan is de css in hetzelfde bestand minifien. 

### CSSNano
Voor het minifien van onze CSS hebben we CSSNano gebruikt. Dit is makkelijk te installeren en het komt met een aantal opties. CSSNano is een minifier geschreven in Node.js. CSSNano is ook te gebruiken met Gulp en PostCSS. Deze package wordt nog wel geüpdatet, daarom hebben we voor deze package gekozen. 

## Gulp
Gulp is een node.js package dat gebruikt kan worden voor meerdere taken. Gulp kan verschillende taken runnen, zodat dit niet handmatig hoeft te gebeuren. Zo kan Gulp bestanden bekijken en een opdracht uitvoeren wanneer deze bestanden worden gewijzigd. Dit kan bijvoorbeeld handig zijn om code te minifien. Dit kan via Gulp automatisch in plaats van met handmatig met ingewikkelde commands. Andere packages zoals Gulp zijn bijvoorbeeld: Webpack, Grunt en Slush. Dit zijn goede alternatieven, maar Gulp is de meest gebruikte, dus daar is veel documentatie over te vinden en bij Gulp zijn er heel veel opties en aanpassingen beschikbaar.

## Installatie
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

Het is ook nodig om een ```gulpfile.js``` aan te maken. Hierin komen de taken voor Gulp. Zo weet Gulp welke bestanden er gevolgd moeten worden en welke bestanden gecomprimeerd moeten worden. Het script ziet er als volgt uit: 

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
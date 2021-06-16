Door het minifien van een JavaScript bestand kan de server sneller de code lezen. De plugin zorgt ervoor dat de enters, spaties en comma's uit de code wordt verwijderd, zodat de code sneller gelezen kan worden. 

## UglifyJS
Voor het minifien van onze JavaScript gebruikten we UglifyJS. UglifyJS is een JavaScript-parser, minifier, en een compressor. Het zorgt ervoor dat de code minimaal wordt gemaakt, zodat de server de code sneller kan lezen. UglifyJS support de meeste JavaScript varianten, zoals ES6. 

De installatie en het gebruik van de plugin is niet lastig. Eerst moet je ervoor zorgen dat er Node.js geïnstalleerd is in je project. Als dit niet het geval is, kan je [hier](https://nodejs.org/en/) lezen hoe dat moet. Daarna kun je UglifyJS door middel van het volgende command:
```
npm install uglify-js
```

Als dit gedaan is kan de plugin gebruikt worden. Dit kan door middel van het volgende command: 
```
uglifyjs [input files] [options]
```

Er zijn heel veel verschillende opties beschikbaar voor de plugin. Zo kunnen er meerdere bestanden tegelijk verkleind worden, de plugin kan de JavaScript code netjes maken, zonder de spaties en enters te verwijderen en het kan er bijvoorbeeld voor zorgen om warnings te laten zien uit het desbetreffende JavaScript bestand. 
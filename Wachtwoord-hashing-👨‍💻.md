Met hasing encrypt je een wachtwoord zodat dit niet letterlijk opgeslagen hoeft te worden in een database. In plaats daarvan komt er een rij van random letters en cijfers. Hierdoor zijn de wachtwoorden van je gebruikers extra beschermd tegen hackers.
<br><br><br>

## [Bcrypt.js](https://www.npmjs.com/package/bcrypt)
<br>
### Installatie
Je installeerd Bcrypt.js via `npm install bcryptjs` en je zet `const bcrypt = require('bcryptjs');` bij je requirements. Nu is bcrypt geinstalleerd en kan je het gebruiken in je bestand!
<br><br><br>

### Gebruik
2 delen van bcrypt die wij gebruiken zijn het hashen van een wachtwoord en het teruglezen van een gehashed wachtwoord. Het hashen kan je doen door deze regel code toe te passen.

```javascript
const passwordHash = bcrypt.hashSync(req.body.wachtwoord, 10);
```

Hierin maak je een const aan die hashSync doet op het invoerveld wachtwoord. Daarmee geeft hij ook 10 als salt mee. Salt zijn de random nummers die de hash maakt van een wachtwoord.

Nu je de const passwordHash hebt kan je deze zetten in je user schema van MongoDB of andere database en staat het gehashde wachtwoord erin bij de registratie!

Nu dat je een wachtwoord in je database hebt staan wil je deze natuurlijk ook weer terug kunnen lezen als een gebruiker hem invoerd. Bij onze intern match app hebben we dit stukje code gebruikt om dit te kunnen doen.

```javascript
const submittedPass = req.body.password;
const storedPass = result.wachtwoord;

const verified = bcrypt.compareSync(submittedPass, storedPass);
```

In dit voorbeeld is `submittedPass` het wachtwoord die de gebruiker bij het invoerveld invult op de login pagina en `storedPass` is het wachtwoord die uit de database gehaald word op basis van de naam die is ingevoerd bij het andere deel van de login (req.body.name) Nu dat je deze data hebt kan bcrypt het gehashde wachtwoord vergelijken met het ingevoerde wachtwoord. Dit gebeurt dan ook op de laatste regel met `bcrypt.compareSync();` Vervolgens kan je de const verified gebruiken om de app te laten zien dat de login goed is.
<br><br><br>

### Waarschuwing
Vergis je bij het kijken van extra tutorials niet tussen bcrypt en bcrypt.js want dit zijn aparte hulpmiddelen. We zijn er zelf achter gekomen dat het fijner is om bcrypt.js te gebruiken omdat dit gemakkelijker is om te gebruiken. Er is minder code nodig om het zelfde te doen namelijk.
[SAMENVATTING SESSIONS]

[Express session](https://www.npmjs.com/package/express-session)

Als eerste stap in mijn research ben ik een simpel filmpje gaan volgen over het bijhouden van een viewcounter met express session. Hierin heb ik geleerd hoe ik express kan installeren en op een simpele manier kan gebruiken.

https://www.youtube.com/watch?v=hKYjSgyCd60&ab_channel=JuniorDeveloperCentral
<br><br><br>

## Sessions en cookies
Het verschil tussen een cookie en een session is de plek waar de data is opgeslagen. Bij een cookie word de data opgeslagen in de browser en zal de browser dus ook de cookie koppelen aan elke HTTP request die gemaakt word. Bij een session is de data opgeslagen op de server. Daarom is de data die opgeslagen word via een session groter dan die van een cookie. Je zou ook niet via een cookie belangrijke of geheime informatie opslaan. Dit zou makkelijk gehacked kunen worden.
<br><br><br>

## installatie

Express session is te installeren via `$ npm install express-session` Wanneer je dit gedaan hebt kan je een requirement toevoegen voor express. Deze regel ziet er zo uit: `var session = require('express-session')` Als alles is neergezet kan je beginnen aan de config!
<br><br><br>

## Config
Tijdens het implementeren van express-session moet je je app vertellen om de sessions te gebruiken. Met deze `app.use` zal je een paar opties mee moeten geven. Een voorbeeld daarvan is:
```javascript
app.use(session({
  secret: 'secretKey',
  resave: false,
  saveUninitialized: false,
}));
```
Hierbij zijn secret, resave en saveUninitialized opties.

Wanneer dit allemaal gelukt is kan je sessions gebruiken!
<br><br><br>

## Voorbeeld
In het stukje hieronder zal ik een voorbeeld geven vanuit onze app. Hier gebruiken we sessions om ervoor te zorgen dat een gebruiker in kan loggen en ingelogd blijft wanneer hij/zij naar een andere pagina gaan. Als een gebruiker namelijk niet is ingelogd worden ze herleid naar de login van onze app.

Wanneer bij onze app een gebruiker inlogt moeten ze eer geverifereerd worden door bcrypt. Dit is een password hasher die we gebruiken binnen onze app. 
Je kan via [deze link](https://github.com/Tomvandenberg11/PTTeam/wiki/Wachtwoord-hashing) meer informatie vinden over bcryt binnen onze app.

Wanneer je geverfieered bent start er een if statement die je hieronder kan zien.

```javascript
if (verified) {
        req.session.loggedIn = true;
        req.session.name = result.name;

        res.redirect('/users');
      } else {
        res.render('login', { status: 'Fout wachtwoord of gebruikersnaam' });
      }
```

Hier require ik session en zeg ik dat `loggedIn` true is. Dus vanaf die tijd weet de session dat de gebruiker is ingelogged. In de rij met `req.session.name` testen we of de session de naam kan vinden van het persoon die is ingelogd. Daarna word je doorgestuurd naar de home pagina. De else statement heeft meer te maken met de login. Hier word verteld dat als de session niet gestart is dat er iets mis is gegaan met de login en dat de gebruiker opnieuw moet proberen in te loggen.

Als we er nu vanuit gaan dat de gebruiker een goede login heeft opgegeven krijgt de session te horen dat loggedIn true is. Dit word daarna meegenomen met verschillende gets om te weten of de gebruiker is ingelogged. Wanneer dit dan niet het geval zou zijn word de gebruiker geredirect naar de login pagina om weer in te kunnen loggen. Dit checken doen we met een simpele if else statement.

```javascript
if (req.session.loggedIn) { 
//naar pagina
} else {
//naar login
};
```

Nu ben je ingelogd maar wat nou als de gebruiker zou willen uitloggen? Hiervoor heeft express sessions ook natuurlijk een oplossing! met de regel `req.session.destroy()` zorg je ervoor dat de session weg gegooid word. Vervolgens kan je aangeven dat als je de session breekt dat je dan naar de login paigna moet gaat. Wanneer dat is gelukt ben je full cirlce gekomen.

Session research

Express sessions
https://www.npmjs.com/package/express-session

Als eerste stap in mijn research ben ik een simpel filmpje gaan volgen over het bijhouden van een viewcounter met express session. Hierin heb ik geleerd hoe ik express kan installeren en op een simpele manier kan gebruiken.

https://www.youtube.com/watch?v=hKYjSgyCd60&ab_channel=JuniorDeveloperCentral

## Sessions en cookies
Het verschil tussen een cookie en een session is de plek waar de data is opgeslagen. Bij een cookie word de data opgeslagen in de browser en zal de browser dus ook de cookie koppelen aan elke HTTP request die gemaakt word. Bij een session is de data opgeslagen op de server. Daarom is de data die opgeslagen word via een session groter dan die van een cookie. Je zou ook niet via een cookie belangrijke of geheime informatie opslaan. Dit zou makkelijk gehacked kunen worden.

## Config
Tijdens het implementeren van express-session moet je je app vertellen om de sessions te gebruiken. Met deze `app.use` zal je een paar opties mee moeten geven. Een voorbeeld daarvan is
```javascript
app.use(session({
  secret: 'secretKey',
  resave: false,
  saveUninitialized: false,
}));
```
Hierbij zijn secret, resave en saveUninitialized opties.

## Een session opslaan in de database

Het opslaan van een session in je database kan je vinden op de website van [express-session npm](https://www.npmjs.com/package/express-session) onder het kopje `Session Store Implementation`

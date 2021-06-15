## Lokaal uploaden
Tijdens het testen op je lokale host mag er foto's geupload worden. Als je het wilt pushen naar Github moet je altijd zorgen dat de uploads folder matched met de gegevens van MongoDB.

## Communicatie

## Code regels
Bij het maken van een nieuwe route waar de gebruiker niet naartoe mag als die niet is ingelogd kan dit stukje code gebruikt worden:
```javascript
if (req.session.loggedIn) {
// zet hier de code die uitgevoerd moet worden
} else {
// ga naar de login
res.render('login', { status: '' });
}
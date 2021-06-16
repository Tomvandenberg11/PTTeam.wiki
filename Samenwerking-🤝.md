Samenwerking is key in een teamproject. Daarom hebben we een paar richtlijnen opgesteld waar we ons aan houden.

## Lokaal uploaden
Tijdens het testen op je lokale host mogen er foto's geupload worden. Als je het wilt pushen naar Github moet je altijd zorgen dat de uploads folder matched met de gegevens van MongoDB.
<br><br><br>

## Communicatie
### [Github](https://github.com/Tomvandenberg11/PTTeam)
Github gaat voor taakverdeling en progressie zijn. Hier zullen we ook een takenbord aanmaken zodat we weten wat er allemaal gedaan moet worden. Verder maken we op Github ook issues aan als we bugs vinden en reviewen we elkaars code.
<br><br>

#### Takenbord
- Bij het maken van taken moet een taak aangewezen worden aan iemand. Dit gaan we doen door `Naam -` voor de taak te zetten. Is het een taak die gedaan moet worden door meer dan 1 persoon? Dan laat je de naam leeg.

- Als er een nieuw idee is die nog niet besproken is zet je die in **Function ideas** tab. We gaan bij elke meeting nieuwe ideeen bespreken en kijken of we die kunnen toepassen.

- We hebben 3 statusen voor een taak die uitgevoerd moet worden. **To do** (wanneer iets nog niet begonnen is), **In progress** (Wanneer iets bezig is) en **Done** (wanneer alles van de taak klaar is)
<br><br>

#### Issues
- Wanneer je een bug bent tegengekomen in de main branch dan kan je een issue aanmaken. 

- Zorg ervoor dat iedereen kan begrijpen wat de fout is en als het gekoppeld is aan een regel geef je die mee
<br><br>

#### Reviews
- Voor elke merge met de mail moet iedereen de code bekeken hebben

- Is er iets mis? Dan lossen we dit samen op via een call

- Zorg ervoor dat je toelichting duidelijk is
<br><br><br>

### [Microsoft teams](https://www.microsoft.com/nl-nl/microsoft-teams/group-chat-software)
Teams gaat voornamelijk voor meeting zijn. Dit zou dus voor overleg zijn of als we een vraag hebben die je niet gemakkelijk in een berichtje stopt. Naast meeten is teams ook de manier van communicatie met andere studenten die ook dit vak volgen en om eventueel aan hun ook vragen te stellen.
<br><br>

#### Meeten

- Voor onze meetings hebben we een groep gemaakt. Probeer altijd in die groep te bellen ookal ben je maar met 2. Dan zou de 3e eventueel later ook mee kunnen doen

- Laat mensen buiten het project niet toe. Het zou kunnen zijn dat we belangrijke informatie delen via teams die buitenstaanders niet mogen zien
<br><br>

#### Het stellen van vragen aan medestudenten

- Stel de vraag duidelijk op. De student weet vaak nog niks van je project dus daar moet je rekening bij houden als je een vraag gaat stellen

- Is er een foutcode? Geef die altijd mee

- Stuur altijd de github repo mee van de app of van de branch waarmee je werkt
<br><br><br>

### [Whatsapp](https://www.whatsapp.com/?lang=nl)
Met Whatsapp spreken we af wanneer we een meeting hebben. Ook stellen we korte vragen aan elkaar en houden we elkaar op de hoogte van belangrijke dingen waardoor we eventueel vertraging op zouden kunnen lopen.
<br><br><br>

## Code regels

### Taal
We hebben afgesproken om in het engels onze code te schrijven. Ook voor onze database zijn de velden engels. Daarnaast maken we ook gebruik van camelCase. De app zelf zal voor de gebruikers nederlands zijn.
<br><br>

### linters
Linters helpen je om je code te debuggen. ze scannen je code voor gebruikelijke fouten. Dit is vooral handig als je in groepsverband werkt. Iedereen werkt namelijk anders en met een linter kan je richtlijnen opstellen waar iedereen zich aan moet houden.

Binnen ons project gaan we gebruik maken van [eslint](https://eslint.org/docs/rules/linebreak-style) met de configuratie van Airbnb. Iedereen moet zich dus ook aan deze linter houden.
<br><br>

### Hulpcode
Bij het maken van een nieuwe route waar de gebruiker niet naartoe mag als die niet is ingelogd kan dit stukje code gebruikt worden:
```javascript
if (req.session.loggedIn) {
// zet hier de code die uitgevoerd moet worden
} else {
// ga naar de login
res.render('login', { status: '' });
}
<br><br><br>
Socket.IO is een bibliotheek die realtime, twee-richting en op gebeurtenissen gebaseerde communicatie tussen de browser en de server mogelijk maakt. Socket.IO is gebouwd bovenop de WebSockets API (clientside) en Node.js. 

![socket.io](https://socket.io/images/bidirectional-communication.png)

Om de verbinding tot stand te brengen en gegevens uit te wisselen tussen client en server, gebruikt Socket.IO Engine.IO. Dit is een implementatie op een lager niveau die onder de motorkap wordt gebruikt. Engine.IO wordt gebruikt voor de serverimplementatie en Engine.IO-client wordt gebruikt voor de client.

Een populaire manier om de tweerichtingscommunicatie te demonstreren die Socket.IO biedt, is een eenvoudige chat-app

![chat_app](https://images.ctfassets.net/ee3ypdtck0rk/27G4lHu2Vj0Cm0CUC2x5p7/0183903c567558ca5b145b3987317c2f/socket-io-two-way-communication.png)

Hier stellen we Socket.IO in op de server. Het luistert naar een 'connection' en voert de functie uit wanneer dit gebeurt:
``` javascript
const express = require('express')
const server = require('http').Server(app)
const io = require('socket.io')(server)

io.on('connection', (socket) => {
    // new client connection
    socket.emit('connect', {message: 'a new client connected'})
})

server.listen(2400)
```

Voeg dit toe aan aan je body tag in je html pagina:
``` html
<script src="/socket.io/socket.io.js"></script>
<script>
 const socket = io();
</script>
```

Dit is de minimale instelling om de Socket.IO-verbinding werkend te krijgen.

Socket.io is op event gebaseerd, wat betekent dat de client en de server via events communiceren. Zowel de client als de server kunnen events versturen en ontvangen en elke event bevat een body die in de meeste gevallen een JSON-object is. Hieronder is een voorbeeld van een tweet-gebeurtenis die wordt verszonden door een node.js-server en wordt beluisterd door de client.

``` javascript
<script src="/socket.io/socket.io.js"></script>
<script>
io.on("connection", (socket) => {
    const tweet = {source: 'Peter', text: "Hello, world!"};
    socket.emit('tweer', tweet)
})
</script>
```
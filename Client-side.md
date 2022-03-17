## Javascript
De client side javascript bestaat grotendeels uit socket events. De reden dat deze events client side werken is omdat er op de chatpagina een socket.io script wordt geladen. Events worden (meestal) server side verzonden naar de client met het keyword `emit`. Met de het emit keyword geef je een naam mee die client side wordt opgevangen. Zie hier een voorbeeld van zo'n client side function.
```js
socket.on("message"), (msg) => {
//doe iets
}
```
In deze function wordt geluisterd naar de naam "message". Wanneer deze event wordt ge emit, wordt de function uitgevoerd.
<br>
<br>
Functions worden niet alleen server side ge emit. De voorbeeldfunctie van het kopje hierboven bijvoorbeeld, wordt vanuit de client side aangeroepen wanneer de gebruiker een bericht verstuurt. Het fijne aan socket.io is dat socket events bi directioneel kunnen worden verzonden en ontvangen. Hierdoor kan je zowel vanuit de server side als de client side dezelfde functie aanroepen. Of verschillende taken uitvoeren vanuit dezelfde emit event.
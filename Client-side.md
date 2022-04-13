## Javascript
De client side javascript bestaat grotendeels uit socket events. De reden dat deze events client side werken is omdat er op de chatpagina een socket.io script wordt geladen. De socket variabele wordt dan in `script.js` simpelweg aangemaakt met `const socket = io();` Deze variabele zorgt ervoor dat events tussen de server en client kunnen worden verzonden.

Events worden zowel server side als client side verzonden met het keyword `emit`. Met de het emit keyword geef je een naam mee die client side wordt opgevangen. Hieronder volgt een voorbeeld van zo'n client side function.

Aan de message form wordt een event listener gegeven met als listener `submit`. Wanneer de form wordt verstuurd wordt de default submit actie gestopt zodat de pagina niet herlaadt. De value wordt uit de form gehaald en wordt middels `socket.emit` meegegeven als waarde met de keyword "message". Daarna wordt de tekstbalk leeg gemaakt. Dit ziet er in 1 function zo uit:
#### Client-side
```js
  messageForm.addEventListener("submit", function (e) {
    e.preventDefault();
    if (messageInput.value) {
      socket.emit("message", messageInput.value);
      messageInput.value = "";
    }
  });
```

Server side wordt deze emit opgevangen middels ` socket.on("message", msg => {`. Wanneer het keyword "message" wordt ge emit, wordt dat hier opgevangen. Eerst wordt alle nodige metadata aan het bericht meegegeven. Deze metadata bestaat bijvoorbeeld uit de tijd, de verzender en een unieke id. Daarna wordt deze const met `io.to(user.room).emit("message", fullMsg);` ge emit naar de client-side. Via saveChat wordt het bericht opgeslagen in de database.
#### Server-side
``` js
    socket.on("message", msg => {
      // voeg metadata aan message object toe (tijd, id etc.)
      const fullMsg = formatMessage(user, msg);

      io.to(user.room).emit("message", fullMsg);

      // sla message object op in database
      saveChat(fullMsg);
    });
```

Nu we weer terug zijn bij de client-side, willen we luisteren naar de "message" event in plaats van deze verzenden. Dit gebeurt met `socket.on("message", function (msg) {`. Nu we deze event client-side opvangen, kunnen we middels `createElement` en `innerHTML` dit element vullen met alle data die server side verzonden is. Het `li` element krijgt een id, de tijd, de naam en het bericht. Wanneer het bericht verzonden is door de huidige gebruiker, krijgt het een class voor aparte styling.
#### Client-side
``` js
 socket.on("message", function (msg) {
    const liMessage = document.createElement("li");
    liMessage.setAttribute("id", msg.uniqid);
    liMessage.innerHTML = `<div><strong>${msg.naam}</strong><small>${msg.time}</small></div><p>${msg.bericht}
    </p>`;

    if (msg.naam == username) {
      liMessage.classList.add("yourmsg");
    };

    messages.appendChild(liMessage);
    messages.scrollTo(0, messages.scrollHeight);
  });
```

Functions worden dus niet alleen server side ge emit. De voorbeeldfunctie van het kopje hierboven bijvoorbeeld, wordt vanuit de client side aangeroepen wanneer de gebruiker een bericht verstuurt en vanuit de server side weer terug gestuurd naar de client. Het fijne aan socket.io is dat socket events bi directioneel kunnen worden verzonden en ontvangen. Hierdoor kan je zowel vanuit de server side als de client side functies aanroepen.
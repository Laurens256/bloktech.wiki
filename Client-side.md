## Javascript
De client side javascript bestaat grotendeels uit socket events. De reden dat deze events client side werken is omdat er op de chatpagina een socket.io script wordt geladen. De socket variabele wordt dan in `script.js` simpelweg aangemaakt met `const socket = io();` Deze variabele zorgt ervoor dat events tussen de server en client kunnen worden verzonden.

Events worden zowel server side als client side verzonden met het keyword `emit`. Met de het emit keyword geef je een naam mee die client side wordt opgevangen. Zie hier een voorbeeld van zo'n client side function.
```js
  messageForm.addEventListener("submit", function (e) {
    e.preventDefault();
    if (messageInput.value) {
      socket.emit("message", messageInput.value);
      messageInput.value = "";
    }
  });
```
In deze function wordt de value van de tekstbox meegegeven als parameter met het keyword "message". Deze socket event wordt server side opgevangen met:
``` js
    socket.on("message", msg => {
      // chat message van user
      const user = getCurrentUser(socket.id);

      // voeg metadata aan message object toe (tijd, id etc.)
      const fullMsg = formatMessage(user, msg);

      io.to(user.room).emit("message", fullMsg);

      // sla message object op in database
      saveChat(fullMsg);
    });
```

Functions worden dus niet alleen server side ge emit. De voorbeeldfunctie van het kopje hierboven bijvoorbeeld, wordt vanuit de client side aangeroepen wanneer de gebruiker een bericht verstuurt. Het fijne aan socket.io is dat socket events bi directioneel kunnen worden verzonden en ontvangen. Hierdoor kan je zowel vanuit de server side als de client side dezelfde functie aanroepen.
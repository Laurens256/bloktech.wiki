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


## CSS
Qua CSS houdt ik een strakke structuur aan. Bovenaan het CSS bestand begin ik met de gebruikelijke margin/padding reset. Daaronder staan alle kleur variabelen. Kleur variabelen worden aangemaakt wanneer een kleur vaker dan 1 keer wordt gebruikt of wanneer een kleur anders wordt in donker/licht thema.

Verder gebruik ik zo min mogelijk classes in mijn CSS. Iedere pagina is gewrapped in een div met een class zodat pagina's apart kunnen worden aangesproken. Boven ieder "onderdeel" van de site wordt een comment op deze manier neergezet:
``` css
/*****************************
chat (messages)
*****************************/
```
Boven deze comments zijn altijd (minstens) 3 witregels te vinden. Verder worden comments van 1 regel toegevoegd waar nodig. Een voorbeeld hiervan is wanneer `calc` wordt gebruikt. Hierbij wordt in de comment gezet wat er wordt berekend en waar de nummers vandaan komen. 

Al deze regels zorgen ervoor dat mijn css gestructureerd en beter te lezen is. Vooral voor dit project is dat belangrijk omdat ik later met anderen moet samenwerken.
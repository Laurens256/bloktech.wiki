## Wat is een database

## Mijn database structuur
Mijn database slaat alle chats, gesorteerd op de room op. Iedere chatroom krijgt dus zijn eigen collection met daarin objects voor ieder bericht. De data in deze objects is bijvoorbeeld de naam van de afzender, het tijdstip en het bericht zelf. Die structuur wordt gehandhaafd via `utils/io/messages.js`. Zo ziet dat eruit in de code:
``` js
function formatMessage (user, msg) {
  const allDate = getAllDate();
  return {
    naam: user.username || "Server",
    bericht: msg,
    room: user.room,
    time: `${allDate.hour}:${allDate.minute}`,
    tijdVolledig:
      allDate.year +
      allDate.month +
      allDate.day +
      allDate.hour +
      allDate.minute +
      allDate.second,
    uniqid: uniqid()
  };
}
```

In de database ziet dat er zo uit:
<img src="img/db.png" alt="database bericht structuur">
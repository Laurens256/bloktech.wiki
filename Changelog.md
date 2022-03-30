## 1.0.0
Eerste werkende versie. Chatten via `localhost` is mogenlijk met meerdere clients. Chats worden niet opgeslagen en er worden geen meldingen door de server gegeven wanneer gebruikers bijvoorbeeld joinen of leaven.

### 1.1.0
Chat gekoppeld aan mongodb database. Wanneer een client de chat joined, worden de 20 meest recente berichten geladen (aantal kan worden aangepast). Alle chatberichten staan in een grote collection zonder beveiliging/afscheiding.

### 1.1.1
Cross origin resource sharing of [CORS](https://www.npmjs.com/package/cors) toegevoegd zodat er gebruik gemaakt kan worden van de Socket.io admin ui. Hier worden o.a. verbonden clienten getoond.

### 1.1.2
Kleine aanpassing aan mappenstructuur. Tijdelijke oplossing voordat de hele structuur wordt aangepast.

## 2.0.0
Mappenstructuur volledig aangepast. Mapje voor utils, database, socket etc.

### 2.1.0
In plaats van statische html pagina, wordt er nu gebruik gemaakt van de [Handlebars](https://www.npmjs.com/package/handlebars) templating engine. Nog niet echt een nut voor maar kan handig zijn in de toekomst.

### 2.1.1
`timeCheck.js` toegevoegd aan utils. Deze file regelt alles mbt data en tijden. Voorheen werd dit gedaan in messages.js. Voordeel van deze structuur is dat het overzicht beter is en dat je makkelijker vanuit andere bestanden tijd-gerelateerde acties kan uitvoeren.

### 2.1.2
Naaminvoer scherm toegevoegd waar de gebruiker een naam in kan voeren en een room kan kiezen. Nog niet functioneel.

## 3.0.0
Rooms en "accounts" toegevoegd. "Accounts" zijn zonder validatie maar geven een impressie van hoe de chat zou werken met daadwerkelijke accounts. Aparte database collection voor iedere room waardoor chats zijn afgescheiden van elkaar.

### 3.1.0
Delete button toegevoegd en styles gemaakt voor berichten van je eigen "account". Delete button is nog niet ideaal omdat de Mongodb `id` niet makkelijk aan een message kan worden gehangen. Vereist nog werk. Routes folder is ook nog niet werkend waardoor routes nog in `server.js` staan.

### 3.1.1
Berichten worden nu eerst opgeslagen in de database en daarna verzonden in de chat. Dit zorgt ervoor dat het bericht dat verstuurd wordt de Mongodb `ObjectId` mee krijgt wat handig is voor het verwijderen van berichten.

### 3.1.2
Kleine bug fix, code in haakjes gezet die ervoor zorgde dat de verbinding met Socket io werd verbroken wanneer je de "d" toets indrukte.

### 3.1.3
[uniqid](https://www.npmjs.com/package/uniqid) node module toegevoegd aan het project. De module genereert een id die met het bericht wordt meegegeven. Dit zorgt ervoor dat in `messages.js` en id wordt gegeneerd die dus ook gebruikt kan worden om een bericht te verwijderen. Het voordeel van deze module is dat berichten dus niet eerst meer langs `mongodb.js` hoeven om een ObjectId te krijgen. Coole module👍

### 3.2.0
Database connection wordt aangemaakt in `mongoConnect.js`. Deze connection wordt 1 keer gemaakt waardoor er geen/nauwelijks delay is voor database acties. Er hoeft namelijk niet meer telkens gewacht te worden op `client.connect()` of `client.close()`.
Ook zijn in deze versie onnodige classes en id's weggehaald. Deze classes en id's werden alleen gebruikt in css. Weggehaald voor overzicht en ter voorbereiding op styling.

### 3.2.1
Styles aangepast en een donker thema toegevoegd.

### 3.2.2
Sidebar height voor kleinere schermen (niet < 768px width schermen) gefixed. Kleine aanpassing aan chat bubbles
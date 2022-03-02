## 1.0.0
Eerste werkende versie. Chatten via localhost is mogenlijk met meerdere clients. Chats worden niet opgeslagen en er worden geen meldingen door de server gegeven wanneer gebruikers bijv joinen of leaven.
### 1.1.0
Chat gekoppeld aan mongodb database. Wanneer een client de chat joined, worden de 20 meest recente berichten geladen (aantal kan worden aangepast). Alle chatberichten staan in een grote collection zonder beveiliging/afscheiding.
### 1.1.1
Cross origin resource sharing (CORS) toegevoegd zodat er gebruik gemaakt kan worden van de Socket.io admin ui. Hier worden o.a. verbonden clienten getoond.
### 1.1.2
Kleine aanpassing aan mappenstructuur. Tijdelijke oplossing voordat de hele structuur wordt aangepast.

## 2.0.0
Mappenstructuur volledig aangepast. Mapje voor utils, database, socket etc.
### 2.1.0
In plaats van statische html pagina, wordt er nu gebruik gemaakt van de Handlebars templating engine. Nog niet echt een nut voor maar kan handig zijn in de toekomst.
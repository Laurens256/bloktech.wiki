## Over de wiki
Deze wiki bevat de volledige documentatie van de chat feature gemaakt door Laurens Duin. Naast de documentatie van mijn werkproces vind je in deze wiki ook research over bijvoorbeeld [templating engines](https://github.com/Laurens256/bloktech/wiki/Templating-engine) of [progressive enhancement](https://github.com/Laurens256/bloktech/wiki/Progressive-enhancement). Alle andere stukken kan je vinden in de sidebar hiernaast.

## Concept & feature
Mijn feature is een room-gebaseerde chatting webapplicatie. Voordat je bij de chat komt, kies je een naam en een room. Een aantal van deze rooms (zoals "valorant" of "minecraft") zijn al gemaakt maar gebruikers kunnen ook zelf een room aanmaken met een unieke naam.

In deze rooms kunnen gebruikers chatten over van alles maar de focus van de applicatie ligt op games. Berichten worden automatisch opgeslagen in een mongodb database. Hierdoor worden oude berichten ook automatisch ingeladen wanneer je een kamer binnenkomt. Zo kan je makkelijker aanhaken aan bestaande gesprekken. Meer over de database lees je [hier](https://github.com/Laurens256/bloktech/wiki/Database).

Wanneer je per ongeluk een bericht hebt verzonden of een hele erge typfout hebt gemaakt, kan je je bericht verwijderen. Dit doe je door te hoveren over het bericht en op de vuilnisbak te klikken. Wanneer je een bericht verwijderd, wordt deze ook uit de database verwijderd zodat deze nooit meer getoond wordt. Berichten die verwijderd zijn, zijn dus permanent voor alle gebruikers niet meer zichtbaar.

Verder beschikt de applicatie over een donker en licht thema. Dit thema hoef je niet zelf in te stellen maar wordt automatisch dmv. browser/systeem-voorkeuren bepaald.
## Templating engine
Voor dit project had ik nog niet eerder gewerkt met een templating engine. Daarom heb ik eerste goed onderzoek moeten doen voordat ik er een heb gekozen. De drie engines die ik onderzocht heb zijn Pug, EJS en Handlebars(HBS). 
<br>
<br>
Eerste even in het kort mijn wat informatie op een rij:
<br>
<br>
EJS is de eerste engine die ik bekeken heb, dit is ook met een kleine marge de grootste van de drie. Wat ik meteen al niet fijn vond aan EJS was de syntax. Het sprak me meteen al niet zo aan om iedere keer "<=% %=>" te moeten typen om een klein woordje html aan te passen. De installatie van EJS ging wel relatief makkelijk. Dit kwam mede doordat de documentatie van de community erg goed is.

| Pros | Cons |
|----|----|
| Grote community | Ingewikkelde syntax |
| Veel community support | Slecht leesbaar |
| Relatief makkelijke setup |  |
| Goed voor beginners |  |
<br>
<br>
Uit de [Backend Development Github](https://github.com/cmda-bt/be-course-21-22/blob/main/week-2.md) had ik begrepen dat HBS moeilijk zou zijn om gebruiksklaar te maken. Toch wilde ik deze engine een kans geven omdat deze aangeraden werd door mijn docent. De syntax van HBS sprak me wel een stuk meer aan dan die van EJS ("{{ }}"). De installatie van HBS ging wel een stuk lastiger dan die van EJS. Toen ik er eenmaal achter kwam dat ik express-handlebars moest hebben en niet handlebars ging de installatie wel iets beter.

| Pros | Cons |
|----|----|
| Syntax van: "{{}}" is goed leesbaar | Geen makkelijke manier om loops te schrijven |
| Grote community | Minder support bij tekst editors |
| Een van de snellere templating engines | Officiële documentatie is minder |
| Specifieke module voor Express | Niet zo simpele setup |
| Duidelijk voor beginners | |
<br>
<br>
Als laatste heb ik Pug (voorheen Jade) onderzocht. De reden dat ik deze tot het laatst had bewaard was omdat deze engine aanzienlijk minder populair is dan de andere twee. Uit onderzoek wat ik nog wel over Pug had gedaan bleek dat Pug ook een zeer goede engine is vanwege de duidelijk leesbare syntax. Hoewel de syntax heel goed leesbaar is, is deze ook erg error gevoelig. Wat ook niet hielp was dat de officiële documentatie niet erg behulpzaam was (voor een beginner). Door deze redenen viel Pug vrij snel af.

| Pros | Cons |
|----|----|
| Overzichtelijke HTML | Error gevoelig |
| Goede community support | Slechte officiële documentatie |
|  | Syntax is heel specifiek |

## Conclusie
De templating engine die ik uiteindelijk gekozen heb is Handlebars. De reden dat ik Handlebars boven EJS heb verkozen is de syntax. 

### Resources

<br>
* https://www.slant.co/versus/181/185/~handlebars-js_vs_pug-jade
* https://handlebarsjs.com/guide/#what-is-handlebars 
* https://ejs.co/#install
* https://pugjs.org/api/getting-started.html
* https://github.com/cmda-bt/be-course-21-22/blob/main/week-2.md
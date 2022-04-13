## HTML
In html probeer ik zoveel mogelijk gebruik te maken van semantisch correcte namen. Dit helpt veel bij css omdat de selectoren makkelijker te lezen zijn. Ook gebruik ik geen onnodige id's of classes in html. Id's worden bijvoorbeeld gebruikt om `label` aan `input` te koppelen. Verder gebruik ik om states te togglen classes. Ik gebruik liever classes dan id's omdat classes minder specifiek zijn en hergebruikt kunnen worden. 

## CSS
Qua CSS houdt ik een strakke structuur aan. Bovenaan het CSS bestand begin ik met de gebruikelijke margin/padding reset. Daaronder staan alle kleur variabelen. Kleur variabelen worden aangemaakt wanneer een kleur vaker dan 1 keer wordt gebruikt of wanneer een kleur anders wordt in donker/licht thema.

CSS document reset:
``` css
* {
    margin: 0;
    padding: 0;
    list-style-type: none;
}
```


Verder gebruik ik zo min mogelijk classes in mijn CSS. Iedere pagina is gewrapped in een div met een class zodat pagina's apart kunnen worden aangesproken. Boven ieder "onderdeel" van de site wordt een comment op deze manier neergezet:
``` css
/*****************************
chat (messages)
*****************************/
```
Boven deze comments zijn altijd (minstens) 3 witregels te vinden. Verder worden comments van 1 regel toegevoegd waar nodig. Een voorbeeld hiervan is wanneer `calc` wordt gebruikt. Hierbij wordt in de comment gezet wat er wordt berekend en waar de nummers vandaan komen. 

``` css
height: calc(100% - 7.75em - 1px);   /* som van header en form + padding + header border */
```

Al deze regels zorgen ervoor dat mijn css gestructureerd en beter te lezen is. Vooral voor dit project is dat belangrijk omdat ik later met anderen moet samenwerken.

## Javascript
In Javascript maak ik zowel gebruik van ES5 en de nieuwere versie; ES6. Hier gebruik ik (naar mijn mening) het beste van beiden. Om string en variabelen te combineren, bijvoorbeeld in de console, gebruik ik template literals. Template literals is een ES6 functie die het makkelijker maakt om strings en variabelen te combineren. De syntax van een template literal is als volgt:
``` js
`Welkom op mijn website, ${naam}. Make yourself at home`;
```
Deze syntax is naar mijn mening een stuk duidelijker en sneller te typen dan de ES5 syntax van:
``` js
"Welkom op mijn website, " + naam + ". Make yourself at home";
```

Om variabelen te declareren gebruik ik de ES6 manier; met `let` en `const`. Ik gebruik let en const omdat het hiermee duidelijker te lezen is waar variabelen voor worden gemaakt. Wanneer je bijvoorbeeld een variabele met let aanmaakt, is het meteen duidelijk dat deze variabele van waarde kan/gaat veranderen. Wanneer const wordt gebruikt weet je dat de waarde vast staat.

Voor functions gebruik ik veelal de ES5 manier om function te schrijven (met het `function` keyword). Dit doe ik omdat ik deze manier van functies maken duidelijker is om te lezen dan de ES6 manier (arrow functions). Gelukkig is ES6 backwards compatible en kan je deze versies dus door elkaar gebruiken zoals je wil.
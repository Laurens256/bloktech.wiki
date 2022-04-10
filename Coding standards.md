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
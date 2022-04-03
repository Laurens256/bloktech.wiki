## Linters
Een linter is een tool die je helpt consistent, betere code te schrijven. Een linter analyseert je code en vindt bijvoorbeeld verouderde code, memory leaks of syntax fouten. In mijn project gebruik ik ook een linter; ESLint.

Voordat ik ESLint als mijn linter heb gekozen, heb ik onderzoek gedaan naar verschillende populaire Javascript linters. De linters die ik onderzocht heb zijn ESLint, JSLint en JSHint. Hieronder in het kort mijn bevindingen:
|  | ESLint | JSLint | JSHint |
|---|---|---|---|
| Documentatie | Goed | Slecht | Goed |
| Configureerbaar | Ja | Nee | Ja |
| Custom rules | Ja | Nee | Nee |
| Release jaar | 2013 | 2002 | 2011 |
| Configuratie nodig | Ja | Nee | Nee |

<img src="img/eslint.png" alt="ES lint icoon">

**ESLint** <br>
ESLint is in juni 2013 gereleased door Nicholas C. Zakas. De reden dat ik ESLint boven andere js linters heb gekozen is vooral de configureerbaarheid. Dit doe je in een .eslintrc.js bestand. De reden dat ik het configureren van linter regels belangrijk vind, is dat ik het fijn vindt om code op mijn eigen manier vorm te geven. Zo gebruik ik bijvoorbeeld dubbele quotes (") in plaats van enkele quotes ('). Ook gebruik ik zelf tab om regels in te springen maar ik vind het ook fijn om spaties te gebruiken om bijvoorbeeld structuur te geven aan if else statements. Al deze voorkeuren en meer zijn in te stellen in ESLint waardoor mijn voorkeur naar deze linter uitgaat. <br>

<img src="img/jslint.png" alt="JS lint icoon">

**JSLint** <br>
JSLint is (arguably) de eerste Javascript linter. JSLint is in tegenstelling tot ESLint een linter die out of the box gebruikt kan worden zonder config of instellingen. Dat er geen config is, is meteen naar mijn mening ook het grootste nadeel van JSLint. Hierdoor kan je niet de instellingen aanpassen. De regels die worden toegepast zijn dus de regels die JSLint heeft gekozen. Deze regels zijn vaak de "industry standard". JSLint kan dus een goede linter zijn als je een linter zoekt zonder teveel toeters en bellen, ik vind het echter fijner om zelf nog het een en het ander in te kunnen stellen. <br>

<img src="img/jshint.png" alt="JS hint icoon">

**JSHint** <br>
JSHint is een relatief nieuwere linter (net als ESLint) gereleased in februari 2011. Deze linter wordt net als de twee andere genoemde nog steeds actief onderhouden. Wat ik het beste aan deze linter vind is de documentatie/community. De documentatie over rules vond ik iets duidelijker dan die van ESLint. Wat ESLint daarentegen beter doet naar mijn mening, zijn de voorbeelden bij de rules. In de ESLint documentatie worden voorbeelden gegeven welke code met welke rules wel of niet een error zou geven. <br>

**Conclusie** <br>
In conclusie, de linter die je kiest hangt veel af van je persoonlijke voorkeur. Als je graag de community standard aanhoudt, kies dan JSLint. Dan hoef je je ook niet bezig te houden met instellingen en config. Als je wel graag zelf wat regels wil kunnen aanpassen, kies dan de linter die je het meest aanspreekt. You can't go wrong met ESLint of JSHint, daarnaast zijn er nog talloze andere linters als deze twee je toch niet het beste lijken. <br><br>

## Formatters
Een formatter is een tool die je helpt code netjes neer te zetten. Een formatter wordt meestal gebruikt om indents te regelen en om regels duidelijk onder elkaar neer te zetten. Hieronder een voorbeeld.
Zonder formatter:
``` js
if(condition) { console.log("if");} 
else {
console.log("else");
}
``` 
<br>

Met formatter:
``` js
if (condition) {
    console.log("if");
} else {
    console.log("else");
}
```

De regels die formatters aanhouden zijn vaak de industry standard. Omdat niet iedereen die standaard gebruikt, zijn er ook formatters die custom rules toestaan. Een voorbeeld van zo'n formatter is Beautify. Beautify is een formatter die te downloaden is als extensions in vscode. In eerste instantie was de custom rules mogelijkheid van beautify een groott aantrekpunt voor mij. Na het gebruiken van de extension met de default settings kwam ik er echter achter dat ik de default settings wel goed vond.

Een formatter die ik eerder gebruikt had is prettier. Ook dit is een extension die te downloaden is in vscode. De reden dat ik deze formatter niet meer gebruik is omdat deze formatter botste met mijn linter. Omdat prettier niet instelbaar is zoals beautify, kon ik niks doen aan dit probleem. Hierdoor ben ik overgestapt op beautify.
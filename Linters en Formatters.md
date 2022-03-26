## Linters
Een linter is een tool die je helpt consistent, betere code te schrijven. Een linter analyseert je code en vindt bijvoorbeeld verouderde code, memory leaks of syntax fouten. In mijn project gebruik ik ook een linter; ESLint.

Voordat ik ESLint als mijn linter heb gekozen, heb ik onderzoek gedaan naar verschillende populaire Javascript linters. De linters die ik onderzocht heb zijn ESLint, JSLint en JSHint. Hieronder in het kort mijn bevindingen:
|  | ESLint | JSLint | JSHint |
|---|---|---|---|
| Documentatie | Goed | Slecht | Oke |
| Configureerbaar | Ja | Nee | Ja |
| Custom rules | Ja | Nee | Nee |
| Release jaar | 2013 | 2002 | 2011 |
| Configuratie nodig | Ja | Nee | Nee |

**ESLint** <br>
ESLint is in juni 2013 gereleased door Nicholas C. Zakas. De reden dat ik ESLint boven andere js linters heb gekozen is vooral de configureerbaarheid. Dit doe je in een .eslintrc.js bestand. De reden dat ik het configureren van linter regels belangrijk vind, is dat ik het fijn vindt om code op mijn eigen manier vorm te geven. Zo gebruik ik bijvoorbeeld dubbele quotes (") in plaats van enkele quotes ('). Ook gebruik ik zelf tab om regels in te springen maar ik vind het ook fijn om spaties te gebruiken om bijvoorbeeld structuur te geven aan if else statements. Al deze voorkeuren en meer zijn in te stellen in ESLint waardoor mijn voorkeur naar deze linter uitgaat.

**JSLint** <br>
JSLint is (arguably) de eerste Javascript linter. JSLint is in tegenstelling tot ESLint een linter die out of the box gebruikt kan worden zonder config of instellingen. Dat er geen config is, is meteen naar mijn mening ook het grootste nadeel van JSLint. Hierdoor kan je niet de instellingen aanpassen. De regels die worden toegepast zijn dus de regels die JSLint heeft gekozen. Deze regels zijn vaak 
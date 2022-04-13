## Onderzoek naar voorbeelden progressive enhancement
Een voorbeeld waar ik aan denk bij progressive enhancements is fonts. Wanneer een gebruiker goed wifi en een goede device heeft, kunnen de meest gekke fonts worden ingeladen waardoor de ervaring van een website beter kan worden. Mocht de gebruiker geen goed wifi hebben of de fonts niet in wil laden, wordt de site nog steeds werkend getoond (al dan niet met de "primaire font"). Dit idee kan nog meer verbeterd worden door fallback fonts in te stellen.

## Mijn toepassingen
### Fallback fonts
Een van de makkelijkste manieren om progressive enhancement toe te passen is door middel van fallback fonts. Fallback fonts zijn fonts die worden ingeladen als het niet lukt om de primaire font in te laden. Fallback fonts stel je gemakkelijk met css in op deze manier: `font-family: -apple-system, Arial, Segoe UI, Roboto, Helvetica, BlinkMacSystemFont, sans-serif;` De website gaat zo het lijstje af met fonts totdat die er een vindt die gebruikt kan worden. In dit geval is de eerste font `-apple-system`. Omdat ik zelf een windows computer heb, heb ik deze font niet op mijn pc. Daarom wordt die font overgeslagen en wordt Arial (als ik die wel heb) toegepast. Het is altijd verstandig om meerdere fallback fonts te hebben. <br>
<img alt="fallback fonts" src="https://webdesignerwall.com/wp-content/uploads/2011/07/fallback-fonts.png" width="50%">

### Socket io
In mijn chat-feature pas ik progressive enhancement toe door gebruikers met slechter wifi toch nog gemakkelijk te kunnen laten chatten. Dit doe ik door gebruikers berichten te laten sturen (en lezen), zelfs wanneer ze even geen wifi hebben. De berichten worden dan automatisch verzonden wanneer de gebruiker wel wifi heeft. De gebruiker zal wel een verbinding nodig hebben om het bericht uiteindelijk aan te laten komen maar kan dus wel alvast het bericht verzenden.

Deze progresive enhancement heb ik toegepast door de volgorde van mijn code wat aan te passen. Voorheen werden berichten voordat ze verzonden werden, in de database opgeslagen. Dit is een actie waar altijd wifi voor nodig is. Als de gebruiker dus geen wifi had tijdens het verzenden, werd het bericht helemaal niet verzonden. De volgorde die ik nu aanhoudt zorgt ervoor dat berichten eerst worden verzonden en dan pas worden opgeslagen in de database. Deze volgorde zorgt ervoor dat de ["offline behavior"](https://socket.io/docs/v3/client-offline-behavior/) van Socket IO kan worden toegepast.

### Niet uitgewerkt
Een manier om de Socket io progressive enhancement nog verder toe te passen zou met localStorage zijn. Hiermee zouden verzonden berichten zonder wifi kunnen worden opgeslagen in de browser. Deze berichten zouden dan automatisch verzonden kunnen worden zodra de gebruiker weer verbonden is. Het voordeel van deze uitwerking ten opzichte van mijn huidige uitwerking is dat local storage opgeslagen blijft wanneer de gebruiker de browser verlaat (bij de meeste browsers). De reden dat ik deze uitwerking niet toepas is dat de toegevoegde waarde naar mijn mening niet enorm zou zijn en omdat ik geen tijd heb. <br>
<img alt="local storage" src="https://res.cloudinary.com/practicaldev/image/fetch/s--TBj8IRPA--/c_imagga_scale,f_auto,fl_progressive,h_420,q_auto,w_1000/https://dev-to-uploads.s3.amazonaws.com/uploads/articles/wfxoysb5lpm3msbutt16.png" width="50%" display="block">

## Resources 
* https://webdesignerwall.com/tutorials/css3-font-face-design-guide 
* https://socket.io/docs/v3/client-offline-behavior/ 
* https://dev.to/ansub/what-is-local-storage-1im9
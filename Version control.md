De nieuwe versiestrcutuur n.a.v. assessment 1 is nog steeds gebaseerd op het x.x.x. versieformaat. Echter zet ik nu bij de commit message ook een van de volgende keywords:
* \[Fix\] wanneer ik iets heb gefixt, bijvoorbeeld als iets gebroken is
* \[Change\] wanneer ik iets heb veranderd, bijvoorbeeld zodat het sneller/beter werkt
* \[Add\] wanneer ik iets nieuws toevoeg, bijvoorbeeld een nieuw bestand of functie

Wanneer meerdere van deze keywords van toepassing zijn, wordt de meest onderstaande uit de lijst gekozen. Dus als ik iets fix en ook wat toevoeg zal het keyword \[Add\] zijn.

Na het keyword volgt een korte beschrijving van de verandering die is gemaakt. Dit is een korte beschrijving van max ~65 karakters. In de changelog kan eventueel een langere beschrijving worden toegevoegd met het corresponderende versienummer.

<!-- ~~Ik houdt mijn voortgang voor dit project bij dmv versienummers met het formaat x.x.x.~~ -->
<br>
<img src="img/versiebeheer.png" alt="Versiebeheer uitleg"/>
<br>
<!-- Door deze versiestructuur plus een changelog kan je in nauwer detail bijhouden wat er precies is veranderd in de versies. In de commit messages staat dus het versienummer in plaats van de veranderingen zelf. Het voordeel van deze structuur is dat je in de changelog meer ruimte hebt om je verandering in detail te beschrijven. Dit is vooral fijn voor major updates, wanneer er veel veranderingen zijn. -->

### Resources
* https://www.linkedin.com/pulse/best-practices-when-versioning-release-faruque-hossain/
* https://stackoverflow.com/questions/2864448/best-practice-software-versioning
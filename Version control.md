De nieuwe versiestrcutuur n.a.v. assessment 1 is nog steeds gebaseerd op het x.x.x. versieformaat. Echter zet ik nu bij de commit message ook een van de volgende keywords:
* \[Fix\] wanneer ik iets heb gefixt, bijvoorbeeld als iets gebroken is
* \[Change\] wanneer ik iets heb veranderd, bijvoorbeeld zodat het sneller/beter werkt
* \[Add\] wanneer ik iets nieuws toevoeg, bijvoorbeeld een nieuw bestand of functie

Wanneer meerdere van deze keywords van toepassing zijn, wordt de meest onderstaande uit de lijst gekozen. Dus als ik iets fix en ook wat toevoeg zal het keyword \[Add\] zijn.

Na het keyword volgt een korte beschrijving van de verandering die is gemaakt. Dit is een korte beschrijving van max ~65 karakters. In de changelog kan eventueel een langere beschrijving worden toegevoegd met het corresponderende versienummer. Een aantal voorbeelden van mogelijke commit messages zijn:

* \[Fix\] 1.0.1: Fixed a bug causing user info to be public
* \[Change\] 1.1.0: Changed the order user data is handled in
* \[Add\] 1.2.0: Add user authentication

<img src="img/versiebeheer.png" alt="Versiebeheer uitleg"/>


### Resources
* https://www.linkedin.com/pulse/best-practices-when-versioning-release-faruque-hossain/
* https://stackoverflow.com/questions/2864448/best-practice-software-versioning
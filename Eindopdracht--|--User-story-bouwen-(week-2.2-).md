# Intro 
- Voor de eindopdracht zijn Polyfills en NPM-packages op de client niet toegestaan. Ik moet te werk gaan met HTML/CSS en JavaScript.
- Voor de eindopdracht heb ik de user story gekozen van het online foto album, die is als volgt:
- Ik wil een serie foto's van mijn vakantie kunnen bekijken, ik wil nieuwe foto's aan de serie kunnen toevoegen en een selectie in een carrousel kunnen bekijken.

## Vereisten User story Online foto album
Foto toevoegen aan een verzameling met meta-info zoals beschrijving, locatie, fotograaf, alt-tekst
1. Detailpagina foto
1. Overzichtspagina alle foto's
1. Serie samenstellen (welke foto's en in welke volgorde)
1. Overzichtspagina van een serie
1. Serie als carrousel aanbieden
1. Serie als slideshow aanbieden

## Process
In HTML. linkjes aangemaakt voor de belangrijkste pages zodat die makkelijk te bereiken zijn. Ook heb ik 3 secties gemaakt:
- Home-page (Kort uitleg, inhoud web-site)
- Beleef je herinneringen-page (Hierin wordt uitgelegd wat er te wachten staan op de site.)
- Album-page (waar de client zijn/haar foto's en video's kan droppen)
![2022-03-31 (4)](https://user-images.githubusercontent.com/97689634/161044014-cf28eb2e-8393-4c0f-8a88-b1b77ac40a4e.png)

## npm-packages
Voor de opdracht wordt gebruik gemaakt van npm-packages, hierbij heb ik de volgende items gedownload:
* npm init-y | j-son package
* node dotenv
* node-express
* node-express handlebars
* node-bodyparser
* node-fs filereader
* node-multer
* (ps: Om gebruik te maken van de 'import'-functie moet in package.json "type":module worden aangegeven
![2022-03-31 (7)](https://user-images.githubusercontent.com/97689634/161107951-586212fc-a337-4405-b596-dfb31ddd06e6.png)

## Side renderen met Node
* **node-handlebars** is een node-module die een template engine is. Deze kijkt Dynamisch naar mijn content (mappen)
* Index.html-file heb ik veranderd naar **index.handlebars**. Zodat de template engine het mapje kan vinden. 
* **node-express** wordt gebruikt om CSS en JS bestanden aan de client side uit te lezen.
* met node-dotenv worden variabelen geladen vanuit .env-file naar .env process.env. Deze variables worden niet weergeven in github. Handig voor wachtwoorden en andere keys. In de file zit mijn **port** variabele.
![2022-03-31 (6)](https://user-images.githubusercontent.com/97689634/161106581-d36babcc-4bc3-4258-a7b0-e7fa08b6da2b.png)
![2022-03-31 (8)](https://user-images.githubusercontent.com/97689634/161109731-aa60dfc8-14fd-47c2-ab9b-3424020e0698.png)

## Pages
* Voor een gebruiksvriendelijke website wil ik mijn server opdelen in pages. Dit doe ik met **partials** en de handlebars functie. 
* In de partials-folder heb ik in de header template 3 linkjes. (foto 1)
* In views is index.html verdeeld onder 3 templates: de home, about en album.handlebars. (foto 2)
* De routes hiervan zijn aangeroepen in main.js (foto 3)
* Met de header worden de linkjes gekoppeld aan de pages. 
1. ![2022-03-31 (12)](https://user-images.githubusercontent.com/97689634/161152355-e3fd5752-935a-440f-937a-660ae1433084.png)
1. ![2022-03-31 (11)](https://user-images.githubusercontent.com/97689634/161151175-9c3686cb-59d9-45cb-a246-66f0b01b843f.png)
1. ![2022-03-31 (13)](https://user-images.githubusercontent.com/97689634/161152561-390f5de5-4f8e-45f8-95e8-5008740feb28.png)

# Resources
- https://caniuse.com/
- https://html5test.com/
- https://css3test.com/
- https://kangax.github.io/compat-table/es6/
- https://www.npmjs.com/package/express
- https://www.npmjs.com/package/express-handlebars
- https://www.npmjs.com/package/body-parser
- https://www.npmjs.com/package/filereader
- https://www.npmjs.com/package/multer
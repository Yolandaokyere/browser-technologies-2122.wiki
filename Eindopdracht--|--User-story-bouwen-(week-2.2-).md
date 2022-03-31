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
1. ![2022-03-31 (10)](https://user-images.githubusercontent.com/97689634/161154676-aaf52872-8e0e-43c6-8ec8-3ad8abe545d7.png)
1. ![2022-03-31 (11)](https://user-images.githubusercontent.com/97689634/161151175-9c3686cb-59d9-45cb-a246-66f0b01b843f.png)
1. ![2022-03-31 (9)](https://user-images.githubusercontent.com/97689634/161154741-862e05d1-eba7-4b46-85eb-55a74f55d0ab.png)

## Images uploaden
* m.b.v. mnr. Roberts college de volgende code geschreven voor het uploaden en bewaren in een file van de afbeeldingen. (foto 1)
* Deze worden lokaal opgeslagen in de public/uploads. (foto 2)
Zie het eindresultaat voor vandaag. (foto 3)
1. ![2022-04-01](https://user-images.githubusercontent.com/97689634/161164073-cbd0a624-1f7e-4762-b239-0d17ba817525.png)
1. ![2022-04-01 (1)](https://user-images.githubusercontent.com/97689634/161164438-3d13a89f-6cb0-4534-80bc-7cc369e4674e.png)
1. ![ezgif com-gif-maker (4)](https://user-images.githubusercontent.com/97689634/161165156-be153395-d334-49ac-9007-0ae622ccb434.gif)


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
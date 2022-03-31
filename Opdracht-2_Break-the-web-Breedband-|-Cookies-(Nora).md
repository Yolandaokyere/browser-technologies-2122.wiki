## Intro
Voor breek het web heb ik gekeken naar cookies en local storage en dit gedocumenteerd in deze readme.

## Cookies niet accepteren
Wat gebeurd er als ze deels uit gaan? Er gebeurd niet zo veel als de cookies uitstaan op deze website. Er komt een balk rechts-onderin om je te vertellen dat de ‘navigatie ervaring verbeterd word’ als je cookies aanzet. Ik heb met beide getest, met en zonder cookie blocker en ik heb geen merkbaar verschil gezien.

Wat vind je van de cookiewet? Levert het voordelen op? De cookiewet geeft de bezoeker van een website de de controle om te kiezen of ze wel of geen cookies willen. Aan de gebruiker moet toestemming gevraagd worden of ze wel of niet cookies willen. Een cookiemuur kan gebruikt worden om de gebruiker bijna te dwingen om de cookies te accepteren. Ik vind het idee van de cookiewet goed (bezoeker bewust maken van cookies en ze een keuze geven om ze te accepteren) maar ik denk niet dat een popup op elke website een heel goed idee is. Op dit moment kijkt niemand er naar en vinden mensen het nog al irritant om doorheen te klikken. Ik denk dat dit algemener geregeld moet worden of je voorkeuren op een andere manier aangegeven moeten worden (via browser instellingen?)

Andere oplossingen? Voorkeuren instellen via de browser?

Local storage Local storage in Javascript is een manier om een klein beetje informatie tijdelijk op te slaan in de browser bij een specifieke domeinnaam. Het word gebruikt om bijvoorbeeld voorkeuren, kleuren of inleginformatie voor korte tijd te bewaren zodat je niet elke keer hoeft in te loggen.
localStorage doet het niet Ik heb de local storage verwijderd en uitgezet en zag geen verschil. Ook onder de netwerk tab staat niet dat local storage er is.

Voor en nadelen van local storage.

Voordelen: je kunt veel meer data opslaan dan in een cookie. Het is ook gebruiksvriendelijk voor de bezoeker van een website, ze hoeven namelijk niet bijvoorbeeld opnieuw in te loggen maar de browser onthoud informatie en voorkeuren.

Nadelen: Het kan onveilig zijn, ook localstorage kan misbruikt worden om mensen te tracken of gevaarlijke software ergens op los te laten.
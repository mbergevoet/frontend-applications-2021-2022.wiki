# Week 1

## Maandag 22 November

Ik ben begonnen met het opzetten van deze repo en een basis react app opgezet met `npx creat-react-app`. Die genereerd alle bestanden en dependacies automatisch voor je zodat je direct aan de slag kan gaan. Ik had wat moeite met het opzetten van de repo omdat ik een bestaande repo moest koppelen aan de map waarin ik de react app gemaakt had. Na wat geklooi was het me eindelijk gelukt om te pullen, committen en pushen. En ik kon wat testjes doen met nieuwe components aanmaken in React. Ik maakte eerste een knop die ik kon klikken en dat er dan een counter omhoog ging met de functie `useState`. Vervolgens maakte ik nog een elementeje er bij waarin die counter zichtbaar werd. Ik moest dan de counter globaal in `App.js` zetten en die doorgeven aan de knop en het element waar de count in zichtbaar werd. Daarbij vroeg ik hulp aan Angelo.

Ik besprak ook nog hoe ik het kon aanpakken qua data. Ik besloot de Swapi Star Wars API te gebruiken om character data uit te gebruiken. Ik had deze API al eerder gebruikt bij een opdracht in de Minor Web Design & Development. Om het wat makkelijker te maken om te werken met de data begon ik met een lokaal bestand om daar alle Character data in te zetten.

## Dinsdag 23 November

Voor de uitleg van Angelo ging ik nog verder met het ophalen van de character data uit de Star Wars API in een lokaal bestand. Ik moest steeds calls doen op de website en de data te kopiëren. En na dat gedaan te hebben probeerde ik al de data op te halen in de app via een `console.log`. En dat lukte toen wel.

Toen was het tijd voor de dagelijkste uitleg, dit keer over `useState()`, `useContext()` en `useEffect()`. Angelo liet verschillende voorbeelden zien en waarom en hoe je deze React functions gebruikt. Ik besloot daarna aan de slag te gaan met `useContext()` zodat ik de character data kan gebruiken door de hele App ongeacht in welke element het zit en hoe diep het genest staat. Met het voorbeeld van Angelo en zijn hulp was het gelukt om de de data op een pagina te krijgen. Hij liet me ook zien hoe ik de spread operator kon gebruiken

## Woensdag 24 November

's Ochtends heb ik de repo bijgewerkt door de Wiki aan te maken. Daarna was er een korte uitleg van Angelo over hoe je D3 kan intergreren in React door gebruik te maken van een `useRef` function die React bied. En gelijk daarna was er een gast college van level30wizards. Een bedrijfje opgezet door oud cmd studenten die vette dingen maken met Three.js en WebGL. Dit was niet heel relevant voor nu maar eigenlijk was het bedoeld vooral voor de andere opleiding die dit jaar gestart is. 

Na de college's heb ik `react-router` werkend gekregen met behulp van een [tutorial](https://www.youtube.com/watch?v=aZGzwEjZrXc) en wat documententie. Dat was verwassend makkelijk. Ik maakte drie routes; Home, Filter en Visulisation. Op filter zie je alle characters net als ik gedaan had de dag er voor en op visualisation ga ik nog een visualisatie maken met of zonder D3 maar dat weer ik voor nu nog niet. Ook heb ik de pagina's gestylt met styling die ik al eerder geschreven had voor een vak van de minor. Dat moest alleen nog een beetje omgezet worden naar sass.

Vicent hielp met nog met het voorbereiden van de data voor de visualisatie. Ik wilde de oogkleuren van de characters filteren en bij elkaar optellen en dat was even lastig. Maar met een foreach was het gelukt die door elk item heen gaat en checkt of de oog kleur al bestaat en het dan bij een counter optelt.

## Donderdag 25 November

De uitleg van Angelo ging over de `reduce`, `filter` en `sort` functions die standaard in JavaScript zitten en die erg krachtig zijn wanneer je ze goed gebruikt bij het opschonen van data die je in je React App gebruikt. Hij liet een voorbeeld zien van hoe je een filter functionaliteit kan maken in react met een dropdown menu waarin je een jaar selecteerd waarop je wilt filteren. Ook was er nog wat uitleg over `react-router` ook al had ik die al werkend in mijn project. Maar na de uitleg ben ik toch nog maar wat gaan verbeteren aan hoe het werkt door `Link` elementen toe te voegen in plaats van `<a>` tags en zette ik de `BrowserRouter` om de hele App heen in plaats van in de App om alles heen.

Ik ben gaan duiken in [het voorbeeld](https://www.d3indepth.com/force-layout/) wat Vincent mij had laten zien de dag er voor. Ik wil de oogkleuren daarin zetten en de grootte van de bolletjes laten afhangen van hoe vaak een kleur voor komt.

Angelo hielp me later nog ook een filter functionaliteit te schrijven voor mijn eigen App. En ik wilde de data anders structureren om beter te kunnen passen in mijn datavisualisatie. Daarvoor moest ook de code die ik eerder met Vincent bedacht had herschreven worden naar een `reduce` versie. Met de opgeschoonde data kon ik dan verder in Vizhub.

## Vrijdag 26 November

Eindelijk is het gelukt om mijn visualisatie werkend te krijgen in mijn React App. Na voorbeelden van Vicent en andere studenten te hebben gebruikt ben ik die eerst om gaan zetten naar mijn eigen data in Vizhub. Een code sandbox service speciaal voor D3. Ik had daar al eerder in gewerkt vorig jaar. De opgeschoonde data van de dag er voor probeerde ik er in te zetten en ik probeerde de D3 code te begrijpen. Toen was dat eindelijk gelukt en kon ik de bolletjes van de force layout de grootte maken als van hoe vaak een oogkleur voor kwam. 
Toen moest dat nog in React. Angelo had een voorbeeldje online gezet met code er in die het mogelijk maakt om direct D3 code in React te gebruiken zonder dat het herschreven hoeft te worden. Ik verwachtte niet dat het in één keer zou werken maar zodra ik mijn Vizhub code er in zette kreeg ik direct wat te zien in de App. Toen hoefde ik de visualisatie alleen nog maar op een goede positie op het scherm krijgen maar ook dat was redelijk eenvoudig aan te passen met D3.

Angelo hielp me later nog met toevoegen van de episode title aan de filter functie. Mij leek dat best makkelijk maar uiteindelijk bleek dat het toch nog best ingewikkeld was. Het moest met een `find()` functie.

Thuis was ik nog een beetje gaan sleutelen aan de D3 code omdat ik wilde dat elk bolletje een aparte kleur kreeg zodat je ook echt iets kan aflezen in de visualisatie. 

# Week 2

## Maandag 29 November

- Wiki schrijven
Deloyen op Heroku
Kijken naar tooltips op visualisatie
Legenda toevoegen
Router voor detail pagina opzetten

## Dinsdag 30 November

Ik heb geprobeert om verder te werken aan de detail pagina van de characters. De url werkte eerst nog niet goed met het id. Ik had het zo geschreven in mijn router

```html
<Route exact path="/filter/:characterId"><CharacterDetails /></Route>
```
In een character object zit dus de url van dat character binnen de API. Dus ik dacht, wat als ik de url daar van pak en het begin er af haal met een replace, dan werkt het id wel. En dat werkt ook
```js
const id = url.replace("https://swapi.dev/api/people/", "");
```
De data moet dan nog binnen krijgen van het character dat je aanklikt. Daarvoor dacht ik slim te zijn door adresbalk uit te lezen en dan weer het stukje wat ik er van af knip er weer aan te plakken zodat ik het kan opzoeken met een `map()` of `forEach()` het de context. Maar dat lukte niet helemaal.

```js
const path = window.location.pathname;
const query = path.replace("/filter/", "https://swapi.dev/api/people/");
```
 
Ik heb Daniël ook peer feedback gegeven op zijn repo. Ik keek naar zijn code, mappen structuur, Wiki, README en onnodige bestanden. 

## Woensdag 1 December

## Donderdag 2 December

## Vrijdag 3 December


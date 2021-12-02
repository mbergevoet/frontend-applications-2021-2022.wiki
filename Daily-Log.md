# Week 1

## Maandag 22 November

Ik ben begonnen met het opzetten van deze repo en een basis react app opgezet met `npx creat-react-app`. Die genereerd alle bestanden en dependacies automatisch voor je zodat je direct aan de slag kan gaan. Ik had wat moeite met het opzetten van de repo omdat ik een bestaande repo moest koppelen aan de map waarin ik de react app gemaakt had. Na wat geklooi was het me eindelijk gelukt om te pullen, committen en pushen. En ik kon wat testjes doen met nieuwe components aanmaken in React. Ik maakte eerste een knop die ik kon klikken en dat er dan een counter omhoog ging met de functie `useState`. Vervolgens maakte ik nog een elementeje er bij waarin die counter zichtbaar werd. Ik moest dan de counter globaal in `App.js` zetten en die doorgeven aan de knop en het element waar de count in zichtbaar werd. Daarbij vroeg ik hulp aan Angelo.

Ik besprak ook nog hoe ik het kon aanpakken qua data. Ik besloot de [swapi](https://swapi.dev/) Star Wars API te gebruiken om character data uit te gebruiken. Ik had deze API al eerder gebruikt bij een vak in de Minor Web Design & Development. Om het wat makkelijker te maken om te werken met de data begon ik met een lokaal bestand om daar alle character data in te zetten. Dit in plaats van de data de fetchen van de API. 

## Dinsdag 23 November

Voor de uitleg van Angelo ging ik nog verder met het ophalen van de character data uit de Star Wars API in het lokale bestand. Ik moest steeds calls doen op de website en de data te kopiëren naar het bestand tot ik alle characters had. En na dat gedaan te hebben probeerde ik al de data op te halen in de app via een `console.log`. En dat lukte toen wel door de data te importen.

```js
import peopleData from '../data/people-data.json';
console.log(peopleData);
```

Toen was het tijd voor de dagelijkste uitleg, dit keer over `useState()`, `useContext()` en `useEffect()`. Angelo liet verschillende voorbeelden zien en waarom en hoe je deze React functions gebruikt.

Ik besloot daarna aan de slag te gaan met `useContext()` zodat ik de character data kan gebruiken door de hele App ongeacht in welke element het zit en hoe diep het element genest staat. Met het voorbeeld van Angelo en zijn hulp was het gelukt om de de data op een pagina te krijgen. 

Eerst word een context aangemaakt die met een `useState()` en `useEffect()` gevuld word wanneer de data er is. Vervolgens word de json doorgegeven aan het StarWarsContext element die het weer door geeft aan al zijn children door `(children)`.

```js
const StarWarsContext = createContext(null);

export const StarWarsProvider = ({ children }) => {
    const [json, setJson] = useState(null);
    useEffect(() => {
        setJson(peopleData);
    }, []);

    return (
        <StarWarsContext.Provider value={json}>{children}</StarWarsContext.Provider>
    );
};
```

Hij liet me ook zien hoe ik de spread operator kon gebruiken om de properties van de characters door te geven en er uit te halen wat nodig is voor het component dat je wilt renderen. In mijn geval is dat een component dat voor elk character word aangemaakt genaamd `<CharacterCard>`. 

Ik gooi er de character data in die met de spread operator `{..character}` word door gegeven.

```js
{filtered?.map((character) => (
  <CharacterCard {...character} />
))}
```

In het `CharacterCard` component haal ik die er uit door die als argument mee te geven om weer te gebruiken in de elementen die het component returned.

```js
function CharacterCard({ name, height, mass, eye_color, birth_year }) {
    return (
        <div class="character-wrapper">
            <h2>{name}</h2>
            <img src={characterIcon} alt="Darth Vader Icon" />
            <ul>
                <li>{height}</li>
                <li>{mass}</li>
                <li>{eye_color}</li>
                <li>{birth_year}</li>
            </ul>
        </div>
    );
}
```

In de character card moest ook een afbeelding komen en daar zat ik nog mee te worstelen. Het lukte me niet om de url van het bestand werkend te krijgen dus besloot ik het te proberen via een `::before` pseudo element in css maar ook dat lukte niet. Ik kwam er toen achter dat je ook een afbeelding moet importen om hem te kunnen gebruiken.

```js
import characterIcon from '../images/character-icon.png';

<img src={characterIcon} alt="Darth Vader Icon" />
```

## Woensdag 24 November

's Ochtends heb ik de repo bijgewerkt door de Wiki aan te maken. Daarna was er een korte uitleg van Angelo over hoe je D3 kan intergreren in React door gebruik te maken van een `useRef` function die React bied waarmee je D3 in React kunt laten werken. En gelijk daarna was er een gast college van Level30wizards. Een bedrijfje opgezet door oud cmd studenten die vette dingen maken met Three.js en WebGL. Dit was niet heel relevant voor nu maar eigenlijk was het bedoeld vooral voor de andere opleiding die dit jaar gestart is. 

Na de college's heb ik `react-router-dom` werkend gekregen met behulp van een [tutorial](https://www.youtube.com/watch?v=aZGzwEjZrXc) en wat documententie. Dat was verwassend makkelijk. Ik maakte drie routes; Home, Filter en Visulisation. Dat ziet er dan zo uit in de code.

```html
<div className="App">
  <StarWarsProvider>
    <NavBar />
    <Route exact path="/"><Home /></Route>
    <Route exact path="/filter"><Filter /></Route>
    <Route exact path="/visualisation"><Visualisation /></Route>
  </StarWarsProvider>
</div>
```

De navigatie blijft altijd staan op elke pagina, vandaar dat die boven de rest staat. Alleen de 'body' van de app veranderd wanneer je van route wisselt.

Op de home route komt een landings pagina waar je kan kiezen of je de characters of de visualisatie wilt zien. Op de filter route zie je alle characters net als ik gedaan had de dag er voor. Op visualisation de route ga ik nog een visualisatie maken met of zonder D3 maar dat weet ik voor nu nog niet. Ook heb ik de pagina's gestylt met styling die ik al eerder geschreven had voor een vak van de minor. De CSS moest alleen nog een beetje omgezet worden naar SASS. Dat was eenvoudig te installeren net als alle andere npm packages door `npm i sass -D` te doen. de `-D` is voor een dev depedency omdat ik het allen daar voor nodig heb. SASS zorg er voor dat je CSS kunt nesten net als HTML wat zorg voor minder code. Hier onder een voorbeeldje hoe dat werkt.

```css
header {
   height: auto;
   width: 100vw;
   border-bottom: 1px solid #333333;

   div {
      display: flex;
      justify-content: center;
      border-bottom: 1px solid #333333;

      img {
         padding: 1.5rem 0;
      }
   }
}
```

Vicent hielp met nog met het voorbereiden van de data voor de visualisatie. Ik wilde de oogkleuren van de characters filteren en bij elkaar optellen en dat was even lastig. Maar met een `forEach` was het gelukt die door elk item heen gaat en checkt of de oog kleur al bestaat en het dan bij een counter optelt.

```js
if (starWarsJson) {
        // loopt over de json heen en returned alleen de oogkleur van elk character
        const eyeColor = starWarsJson.results.map((item) => {
            return { eye_color: item.eye_color }
        });
        // daarna moeten de waaren opgeteld worden
        const eyeColorCount = [];
        eyeColor.forEach(item => {
            // als de oogkleur nog niet bestaat maak een nieuwe
            if (!eyeColorCount[item.eye_color]) {
                eyeColorCount[item.eye_color] = 1;
            // als de oogkleur wel bestaat tel eentje op bij die oogkleur
            } else {
                eyeColorCount[item.eye_color]++;
            }
        });
        console.log(eyeColorCount);
    }
```

## Donderdag 25 November

De uitleg van Angelo ging over de `reduce`, `filter` en `sort` functions die standaard in JavaScript zitten en die erg krachtig zijn wanneer je ze goed gebruikt bij het opschonen van data die je in je React App gebruikt. Hij liet een voorbeeld zien van hoe je een filter functionaliteit kan maken in react met een dropdown menu waarin je een jaar selecteerd waarop je wilt filteren. Ook was er nog wat uitleg over `react-router-dom` ook al had ik die al werkend in mijn project. Maar na de uitleg ben ik toch nog maar wat gaan verbeteren aan hoe het werkt door `Link` elementen toe te voegen in plaats van `<a>` tags en zette ik de `BrowserRouter` om de hele App heen in plaats van in de App om alles heen.

Ik ben gaan duiken in [het voorbeeld](https://www.d3indepth.com/force-layout/) wat Vincent mij had laten zien de dag er voor. Ik wil de oogkleuren daarin zetten en de grootte van de bolletjes laten afhangen van hoe vaak een kleur voor komt en ook de oogkleur de kleur van de bolletjes laten zijn.

Angelo hielp me later nog ook een filter functionaliteit te schrijven voor mijn eigen App. En ik wilde de data anders structureren om beter te kunnen passen in mijn datavisualisatie die daar mee gemaakt moest worden. Daarvoor moest de code die ik eerder met Vincent bedacht had herschreven worden naar een `reduce` versie. De vorige code ie hierboven te lezen. Maar de code met behulp van Angelo kon de twee stappen in één keer doen.

De output van de `reduce()` word ook als object terug gegeven wat in de vorige code niet mogelijk was. `reduce()` werkt met een `accumulator` of `acc` in het kort die te tel bij houd.

```js
if (starWarsJson) {
   eyeColor = Object.values(starWarsJson.results.reduce((accumulator, item) => {
   if (!accumulator[item.eye_color]) {
      //als de oogkleur nog niet bestaat maak een nieuwe
      accumulator[item.eye_color] = { count: 1, eye_color: item.eye_color }
   } else {
      // als de oogkleur wel bestaat tel eentje op bij die oogkleur
      accumulator[item.eye_color].count++;
   }
   return accumulator
   }, {}));
}
```


Met de opgeschoonde data kon ik dan verder in [Vizhub](https://vizhub.com/). Ik kopieerde daar het voorbeeld in en probeerde mijn eigen data er in te zetten.

## Vrijdag 26 November

Eindelijk was het gelukt om mijn visualisatie werkend te krijgen in mijn React App. Na voorbeelden van Vicent en andere studenten te hebben gebruikt ben ik die eerst om gaan zetten naar mijn eigen data in Vizhub. Een code sandbox service speciaal voor D3. Ik had daar al eerder in gewerkt vorig jaar. De opgeschoonde data van de dag er voor probeerde ik er in te zetten en ik probeerde de D3 code te begrijpen. Toen was dat eindelijk gelukt en kon ik de bolletjes van de force layout de grootte maken als van hoe vaak een oogkleur voor kwam. 

Dit lukte door te mappen over de data en voor elke oogkleur `radius`, `category`. De `radius` is dus de optel som van alle oogkleuren van elke unieke kleur.

```js
const nodes = data.map(function (d, index) {
   return {
      radius: d.count * 7,
      category: index % 1
   }
});
```

Thuis wilde ik nog heel graag zorgen dat de bollen ook de kleur van de ogen hadden en ook dat lukte uiteindelijk door een appart array aan te maken met de kleuren in en dan de index uit dat array te pakken die overeen kwam met die van de opgetelde data.


```js
const eyeColorScale = ['#2E536F', '#F5FC6A', '#FF4D29', '#634E34', '#497665', '#000', 
'#FF8229', '#C3C185', '#FF8ad8', '#FFF', '#A72AC7', '#F7D000', '#06913B', '#FFF'];

const nodes = data.map(function (d, index) {
   return {
      radius: d.count * 7,
      category: index % 1,
      fill: eyeColorScale[index]
   }
});

```

Toen moest dat nog in React. Angelo had een voorbeeldje online gezet met code er in die het mogelijk maakt om direct D3 code in React te gebruiken zonder dat het herschreven hoeft te worden. 

```js
const useD3 = (renderChartFn, dependencies) => {
    const ref = React.useRef();

    React.useEffect(() => {
        renderChartFn(d3.select(ref.current));
        return () => { };
    }, dependencies);
    return ref;
};
```

```js
import useD3 from "../helpers/useD3";

const ref = useD3(
   (svg) => {
      // D3 code hier
   });
```

Door `useRef()` te gebruiken kun je D3 in React gebruiken en controle over de DOM geven. En door het een component een functie te maken kun je die weer importeren en direct je D3 code in zetten.

Ik verwachtte niet dat mijn code uit Vizhub in één keer zou werken maar zodra ik mijn Vizhub code er in zette kreeg ik direct wat te zien in de App. Toen hoefde ik de visualisatie alleen nog maar op een goede positie op het scherm krijgen maar ook dat was redelijk eenvoudig aan te passen met D3.

Angelo hielp me later nog met toevoegen van de episode title aan de filter functie. Mij leek dat best makkelijk maar uiteindelijk bleek dat het toch nog best ingewikkeld was. Het moest met een `find()` uiteindelijk.

Eerst moest in een select input maken die dynamisch opgebouwd is. Daarvoor maakte ik een array aan

```js
const Episodes = [
    { id: "https://swapi.dev/api/films/4/", label: "Episode 1", title: "The Phantom Menace" },
    { id: "https://swapi.dev/api/films/5/", label: "Episode 2", title: "Attack Of The Clones" },
    { id: "https://swapi.dev/api/films/6/", label: "Episode 3", title: "Revenge Of The sith" },
    { id: "https://swapi.dev/api/films/1/", label: "Episode 4", title: "A New Hope" },
    { id: "https://swapi.dev/api/films/2/", label: "Episode 5", title: "The Empire strikes Back" },
    { id: "https://swapi.dev/api/films/3/", label: "Episode 6", title: "Return Of The Jedi" }
];
```

Door in de return van het component te loopen over dit array kan ik voor elk item een select option aan maken met de juiste data.

```html
<select name="episodeSelector" id="select-episode" value={selectedEpisodeId} onChange={onEpisodeChange}>
   option value="">Select Episode</option>
   {Episodes.map(item => (
      <option value={item.id}>{item.label}</option>
   ))}
</select>
```



```js
const [selectedEpisodeId, setEpisode] = useState("");
const onEpisodeChange = (e) => {
   // sets the value of setEpisode to the value of the select input 
   setEpisode(e.currentTarget.value)
}
// get the star wars data from the context
const starWarsJson = useContext(StarWarsContext);

// if a episode id has been selected and there is an Episodes array find the item where they are the same as the selectedEpisodeId
const selectedEpisode = selectedEpisodeId && Episodes.find(item => item.id === selectedEpisodeId);

// if there is starWarsJson and there is a selectedEpisodeId filter the characters where the EpsiodeId is the same as selectedEpisodeId
const filtered = starWarsJson && selectedEpisodeId ? starWarsJson.results.filter(item => {
   return item.films.includes(selectedEpisodeId);
   // if they are both not there make filtered all the starWarsJson, which are all the characters unfiltered
}) : starWarsJson?.results

// if there is no filtered return nothing
if (!filtered) {
   return null
}
```

# Week 2

## Maandag 29 November

Tijdens de gezamelijke uitleg had Angelo over Prettier, een extention van VSCode die automatisch je code format wanneer je opslaat. In het verleden heb ik dat gebruikt maar weer uitgezet omdat sommige formatering irritant was voor CSS bijvoorbeeld. Vicent legde uit hoe je je App live kan zetten via Vercel of via Github pages wat wel iets meer werk vereist. 

Na de uitleg heb ik mijn app ook gedeplyed op Heroku. Daar had ik al wat meer ervaring mee en is wist hoe dat moest. Daarna heb ik me verdiept in het toevoegen van tooltips of interactie aan mijn visualisatie. Dat bleek nog best lastig. Ik heb meerdere voorbeelden([voorbeeld één](https://www.demo2s.com/javascript/javascript-d3-js-mouseover-on-force-layout-bubbles.html#LVD), [voorbeeld twee](https://bl.ocks.org/mbostock/1212215)) van force layout visualisaties bekeken en geprobeerd delen daar uit toe te voegen aan mijn eigen visualisatie. Helaas lukte dat niet. 

Wel kon ik nog een legenda toevoegen aan de visualisatie. De ruwe data die ik al eerder met reduce had opgeschoond gebruikte ik daar voor en een slim trucje waarbij ik het `eyeColorScale` array weer kon gebruiken. Ik loop door de data en voor elk item maak ik een list item aan met daarin een span. Die span geef ik de achtergrondkleur van het `eyeColorScale` array. De rest van de styling doe ik dan wel met SASS maar de achtergrondkleur is het belangrijkst.

```html
<ul class="visualisation-legend">
   {data.map((e, i) => (
      <li >
         <span style={{ background: eyeColorScale[i] }}></span>{e.eye_color}: {e.count}
      </li>
   ))}
</ul>
```

Ik wilde ook nog heel graag een detail pagina maken voor elk charater waarop je nog wat extra informatie ziet. Daarvoor moest ik een nieuwe route aan maken met `/:id` er in. De routes zagen er toen zo uit.

```html
<Route exact path="/"><Home /></Route>
<Route exact path="/filter"><Filter /></Route>
<Route exact path="/filter/:characterId"><CharacterDetails /></Route>
<Route exact path="/visualisation"><Visualisation /></Route>
```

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
const query = path.replace("/character/", "https://swapi.dev/api/people/");
```
 
Ik heb Daniël ook peer feedback gegeven op zijn repo. Ik keek naar zijn code, mappen structuur, Wiki, README en onnodige bestanden. Hij liet ook issue's voor mij achter om te verwerken en verbeteren.

## Woensdag 1 December

Ik heb aan mijn Wiki gewerkt en code vorbeelden toegevoegd met uitleg naar aanleiding van de feedback van Daniël. Ook heb ik code comments toegevoegd. 

Toen wilde ik nog heel graag de detail pagina werkend krijgen. Het was me al gelukt de dag er voor om de url uit te lezen. Het lukte me alleen nog niet om het juiste character te selecteren uit de data. Maar met deze functie was dat gelukt.

```js
const query = path.replace("/character/", "https://swapi.dev/api/people/");

const selectedCharacter = starWarsJson.results.filter(character => {
   return character.url === query;
});
```

De `query` is de zoekopdracht eigenlijk, vandaar dat ik hem zo genoemd heb. Hier haal herschrijf ik de url weer met hoe hij ook in de data staat door `https://swapi.dev/api/people/` weer toe te voegen aan het character id. Dan door `filter()` te gebruiken loop ik over alle `starWarsJson` heen en filter het character er uit die die url heeft. Die data kan ik dan weer gebruiken om de pagina te rendren.

Het probleem toen was weer dat het in een array zat en ik dus niet direct bij de data kwam zonder er nog een keer over heen te loopen. Dus wilde ik het zo hebben zodat ik er met de object notatie bij kon komen. Daar voor had ik nog code geschreven die dat zou doen 

```js
const objetify = Object.assign({}, selectedCharacter);
```

Maar het bleek dat dat toch niks deed uiteindelijk en ik toch met een rare notatie verder moest om bij de properties van de characters te komen. Ik moet er `[0]` voor zetten omdat het object zit in het eerste item van het array.

```js
<li>Is {selectedCharacter[0].name}</li>
```

Vervolgens kan ik voor elke property dit doen om de html elementen te vullen met data. Dat zag er dan zo uit

```js
<ul>
   <li>{selectedCharacter[0].name}</li>
   <li>Is {selectedCharacter[0].height}</li>
   <li>Weighs {selectedCharacter[0].mass}</li>
   <li>Has {selectedCharacter[0].skin_color}</li>
   <li>Has {selectedCharacter[0].eye_color} eyes</li>
   <li>{selectedCharacter[0].hair_color}</li>
   <li>{selectedCharacter[0].gender}</li>
   <li>{selectedCharacter[0].birth_year}</li>
   <li>{selectedCharacter[0].homeworld}</li>
   <li>{!selectedCharacter[0].species[0]}/li>
</ul>
```

Sommige waarden bij characters waren `n/a` of unknown. Daarvoor maakte ik nog inline if statements om dat af te vangen en te vervangen voor iets leesbaarders. 

```js
<li>{selectedCharacter[0].hair_color === "n/a" ? "Not applicable" : + selectedCharacter[0].hair_color}</li>

<li>{selectedCharacter[0].gender === "n/a" ? "Not applicable" : + selectedCharacter[0]}</li>

<li>{!selectedCharacter[0].species[0] ? "human" : selectedCharacter[0].species[0]}</li>
```

## Donderdag 2 December

Ik wilde de detail pagina stylen en de propperties van de characters nog leesbaarder maken. Ik voegde daarom nog extra tekst doe aan de `<li>` items.

```js
<ul>
   <li>{selectedCharacter[0].name}
   <li>Is {selectedCharacter[0].height} centimeters tall</li>
   <li>Weighs {selectedCharacter[0].mass} kilograms</li>
   <li>Has {selectedCharacter[0].skin_color} skin</li>
   <li>Has {selectedCharacter[0].eye_color} eyes</li>
   <li>{selectedCharacter[0].hair_color === "n/a" ? "Doesn't have hair" : "Has " + selectedCharacter[0].hair_color + " hair"}</li>
   <li>{selectedCharacter[0].gender === "n/a" ? "Has no gender" : "Is " + selectedCharacter[0].gender}</li>
   <li>Was born {yearNumber} years before the battle of Yavin</li>
   <li>Lives on planet {selectedCharacter[0].homeworld}</li>
   <li>{!selectedCharacter[0].species[0] ? "Is human" : selectedCharacter[0].species[0]}</li>
</ul>
```

Er was ook nog een property in de character data waarin staat in welke films ze voorkomen. Dit stond op de manier van `https://swapi.dev/api/films/1/`. Maar dat cijfer kan ik gebruiken om te renderen in de app maar ik besloot het nog anders te doen. Ik haal na het replacen van de url data op uit een andere array waarbij ik het id van de episode gebruik als index voor dat array. Daar moet dan weer 1 van afgetrokken worden omdat een array begint bij 0 en dan komt de juiste episode er uit. Dat gebeurt allemaal in een `map()` zodat voor elke film in het array een nieuw list item word aangemaakt. 

```js
<li>{selectedCharacter[0].name} appeared in:
  <ul>
      {selectedCharacter[0].films.map(film => {
      const lastSlash = film.replace("https://swapi.dev/api/films/", "")
      const episodeNumber = lastSlash.replace("/", "");
      return <li> {episodeOrder[episodeNumber - 1]} </li>
      })}
   </ul>
</li>
```

Toen heb ik de pagina weer gestylt zodat dat er mooi uit kwam te zien. Aan mijn visualisatie wilde ik ook graag nog een tooltip toevoegen. Dat was gelukkig ook vrij makkelijk. 

```js
const tooltip = d3.select("body").append("div").attr("class", "tool-tip");

...

.on("mousemove", function(event, d){
   tooltip
      .style("left", event.pageX - 0 + "px")
      .style("top", event.pageY - 40 + "px")
      .style("display", "inline-block")
      .html((d.name + ": " + d.radius / 7));
})
.on("mouseout", function(d){ tooltip.style("display", "none");});
```
Er word een div aangemaakt met class tool-tip. Als er over een bolletje heen gehoverd word de functie getriggered die de div `displat: inline-block` geeft enhem plaatst op de plek van je cursor met een offset. En als je er weer van af hoverd word de div weer op `display: none` gezet.

Na code comments toegevoegd te hebben aan alle bestanden ben ik mijn Wiki op orde gaan maken. De app heb ik ook nog een keer opnieuw gedeloyed op Vercel. En mijn README moest ook nog wat updates krijgen.

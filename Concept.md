# De Star Wars API

Voor dit vak heb ik de [Star Wars API](https://swapi.dev/)gebruikt. Dit is een open REST API waarvoor je geen key nodig hebt. Maar omdat hij gratis is is er wel een limiet van 10.000 per dag. De API return Json en zit best irritant in elkaar. Elk karakters, alien soort, planeet of ruimteschip bevat meerdere sub arrays met daar in weer data over in welke film ze voorkomen, op welke planeet een karakter woont, welk karater in welke film voor kwam, welke soort een alien is. Om die constructie wilde ik heen gaan door in één keer alleen de karacters op te halen en het lokaal op te slaan in een Json bestand zodat ik die kan gebruiken om op te filteren.

Base URL:

> https://swapi.dev/api/

Voorbeel requests:

> https://swapi.dev/api/films/

> https://swapi.dev/api/people/

> https://swapi.dev/api/planets/

> https://swapi.dev/api/species/

> https://swapi.dev/api/starships/

> https://swapi.dev/api/vehicles/

Voorbeeld single request:

> https://swapi.dev/api/people/1/

Response voorbeeld:

```js
{

    "name": "Luke Skywalker",
    "height": "172",
    "mass": "77",
    "hair_color": "blond",
    "skin_color": "fair",
    "eye_color": "blue",
    "birth_year": "19BBY",
    "gender": "male",
    "homeworld": "https://swapi.dev/api/planets/1/",
    "films": [
    	"https://swapi.dev/api/films/2/",
    	"https://swapi.dev/api/films/6/",
    	"https://swapi.dev/api/films/3/",
    	"https://swapi.dev/api/films/1/",
    	"https://swapi.dev/api/films/7/"
    ],
    "species": [
    	"https://swapi.dev/api/species/1/"
    ],
    "vehicles": [
    	"https://swapi.dev/api/vehicles/14/",
    	"https://swapi.dev/api/vehicles/30/"
    ],
    "starships": [
    	"https://swapi.dev/api/starships/12/",
    	"https://swapi.dev/api/starships/22/"
    ],
    "created": "2014-12-09T13:50:51.644000Z",
    "edited": "2014-12-20T21:17:56.891000Z",
    "url": "https://swapi.dev/api/people/1/"

}
```

# Concept

Als concept heb ik een React App gemaakt die een database van een hoop Star Wars karakters bevat. Die kun je filteren op film en je kunt in de lijst meer te weten komen over een karakter door er op te klikken en naar de detail pagina te gaan. Dan is er nog een visualisatie waarbij ik data gebruikt heb van alle karakters om bij te houden welke oogkleur het meeste voorkomt. Daarvan heb ik met behulp van D3 een Force Layout visualisatie te maken. Daarin correspondeert de grootte van de bollen met hoe vaak een oogkleur voor komt. De visualisatie bevat een legenda en wanneer je hovert over een bol is het aantal ook nog een keer te zien. 


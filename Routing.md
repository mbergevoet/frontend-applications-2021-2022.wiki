# `react-router-dom`

Om verschillende pagina's te renderen in mijn App gebruik ik het mini framework `react-router-dom`. Dit is zeer makkelijk te implementeren en het maakt een complexe app simpeler omdat hij uit meerdere pagina's bestaat.

```js
import { BrowserRouter as Router } from 'react-router-dom';

ReactDOM.render(
    <Router>
       <App />
    </Router>,
    document.getElementById('root')
);
```

In je index.js importeer je BrowserRouter als je `react-router-dom` via npm hebt geïnstalleerd. Dan moet je binnen je app een Route element aan maken voor elke route die je wilt maken. Een `Router` heeft een propery genaamd `path`. Hier in zet je naar welke route je component gerenderd moet worden. Daarbij is het belangrijk dat je `exact` gebruikt om te voorkomen dat de routes door elkaar gaan lopen. Binnen de `<Route>` zet je het component dat gerenderd moet worden op die route.

```js
return (
    <div className="App">
        <NavBar />
        <Route exact path="/"><Home /></Route>
        <Route exact path="/filter"><Filter /></Route>
        <Route exact path="/visualisation"><Visualisation /></Route>
    </div>
  );
```

Om van route te veranderen kun je een standaard HTML `<a>` gebruiken maar `react-router-dom` bied ook een `<Link>` component. Dit is wat geoptimaliseerder voor dit framework. De `to=""` property werkt net als een `href=""` van een `<a>`. Hier in zet je naar welke route je moet gaan wanneer je de `<Link>` aan klikt.

```js
import { Link } from 'react-router-dom';

function Home() {
    return (
        <div class="home-wrapper">
            <Link to="/filter">star Wars Character Filter</Link>
            <Link to="/visualisation">star Wars Visualisation</Link>
        </div>
    );
}

export default Home;
```

Je kunt ook nog een apparte route voor een id maken. Dit doe je door `:id` toe te voegen aan de route. Wel moet je er aan denken dat je er daadwerkelijk ook een cijfer als id toeveogd zodat de route juist verwijst.

```js
<Route exact path="/character/:characterId"><CharacterDetails /></Route>
```
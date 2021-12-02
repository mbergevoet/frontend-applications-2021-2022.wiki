# Components

Een React App is opgebouwd uit verschillende components om functies en interface onderdelen van elkaar te scheiden. Dit is om te voorkomen omdat een app te ingewikkeld wordt en logica word opgesplits en hergebruikt kan worden als dat nodig is. Met context, state en props kunnen components data aan elkaar door geven.

Zo ziet een basic component er uit:

```js
import React, { useState } from 'react';

function Box() {
const [count, setCount] = useState(0);

return (
   <div>
      <p>You clicked {count} times</p>
      <button onClick={() => setCount(count + 1)}>Click me</button>
   </div>
   );
}

export default Box;
```

Elk component doorloopt altijd drie fases. De **Mount**, *Update* en **Unmount** en dit word de component lifecycle genoemd. 

## Mount

In deze fase word het component toegevoegd aan de DOM.

## Update

In deze fase word het component aangepast of data gemanipuleerd.

## Unmount

In deze fase word het component verwijderd uit de DOM.

# Life cycle

# React hooks

React hooks zijn functies die React bied. Ze heten hooks omdat je als het ware 'in haakt' of een functie van React. 

## `useState()`

Met deze hook kan je state toevoegen aan een component. Het vult een variable waarvan de state eigenlijk onthouden word. `useState` bestaat uit een variabele en een functie om de variabelen te zetten, op te slaan of te updaten. Met een `onClick` of `onChange` kun je de functie laten werken waardoor dan de waarde weer geüpdatet word.

```js
const [count, setCount] = useState();

<button onClick={() => setCount(count + 1)}>
```

## `useEffect()`

Met deze hook zeg je tegen React dat het component iets moet doen na het renderen. React onthoudt de functie, het "effect", en roept hem later aan wanneer de DOM geüpdatet is. Na elke keer dat een component rendert word de `useEffect` hook aangeroepen.

```js
useEffect(() => {
    document.title = `You clicked ${count} times`;
});
```

## `useContext()`

Met deze hook kun je een context object toevoegen en geeft je de waarde terug van de huidige context. De huidige context word bepaald door de context provider `<MyContext.Provider>`. Deze staat vaak om te hele app heen en zorgt we voor dat je in elk child component die context kan gebruiken. 

```js
<MyContext.Provider>
   <ParentComponent>
     <ChildComponent />
   <ParentComponent>
</MyContext.Provider>
```

Wanneer de context wordt geüpdatet word er een rerender getriggerd met de vernieuwde context 

## `useRef()`

useRef returned een ref-object dat kan veranderen waarvan de property `.current` is geïnitialiseerd op het doorgegeven argument `(initialValue)`. Het gereturned object blijft het zelfde tijdens de volledige lifecycle van het component. `useRef()` is eigenlijk een doos dat een veranderbaar `.current` property.

```js
const refContainer = useRef(initialValue);
```

# Bronnen

[Bron lifecycle](https://medium.com/codex/the-lifecycle-of-a-react-component-8e01332a068d)
[Bron useState](https://reactjs.org/docs/hooks-state.html)
[Bron useEffect](https://reactjs.org/docs/hooks-effect.html)
[Bron useContext](https://reactjs.org/docs/hooks-reference.html#usecontext)
[Bron useRef](https://reactjs.org/docs/hooks-reference.html#useref)
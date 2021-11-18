Vandaag ben ik bezig geweest met het tonen van de data in het cocktailglas. Dit gaat nog vrij moeizaam. Het is me gelukt om de data te renderen, alleen wil het nog niet lukken om deze te verwijderen. Wederom denk ik dat ik te moeilijk denk.

**Update!**

Natuurlijk kon ik het niet laten en ben ik in mijn vrije tijd door gegaan, en met succes! Het is namelijk gelukt om de data ook te verwijderen! Soms moet je gewoon even logisch nadenken en je hele code even doorlopen om te kijken wat er nou precies gebeurd. Ik zat dus gewoon de hele tijd met de verkeerde gedachte te spelen waardoor ik geen steek verder kwam.

Hieronder zie je het resultaat tot zover:

<img src="https://user-images.githubusercontent.com/15923433/141679413-7eb85565-6108-47b2-83ef-91eb58da8b15.png" alt="first" width="500" />

<img src="https://user-images.githubusercontent.com/15923433/141679414-86332a93-3d9f-40d4-b0f9-3f3592bacff8.png" alt="second" width="500" />

<img src="https://user-images.githubusercontent.com/15923433/141679417-7e590bde-d5aa-4ffe-9c13-9d8f6e1172c5.png" alt="third" width="500" />

Ik kan dus nu verschillende ingrediënten van de cocktail toevoegen en weer verwijderen. Hieronder zie je de functie die ik heb herschreven vanuit deze tutorial: [G, S. (z.d.). D3 Tutorial. Https://Www.Sgratzl.Com/. Geraadpleegd op 14 november 2021](https://www.sgratzl.com/d3tutorial/)


``` javascript
d3.selectAll(".filter-us-only").on("change", function () {
    const checked = d3.select(this).property("checked");
    const name = d3.select(this).property("name");
    const filteredData = newData.filter((d) => d.type === name);
    if (checked === true) {
      update(filteredData);
    } else {
      remove(filteredData);
    }
  });
```

Met d3. roep ik de 3d libary aan, ik selecteer alle nodes met de .filter-us-only class aan. Wanneer er op deze nodes geklikt word dan voer ik het volgende uit:

* Ik maak een constante checked aan daar stop ik het de node aan die aangeroepen word door de class .filter-us-only alleen wanneer deze is aangevinkt (input veld). 
* Ik maak een constante aan genaamd name, daar stop ik de value van het attribuut name in.
* Daarna maak ik nog een constante aan genaamd "filteredData", daar stop ik een zoekterm / filter in die kijkt of het type dezelfde naam heeft als de variabele name.
* Als laatste maak ik een if statement aan, als het input veld "checked" is, oftewel true dan voert hij de update functie uit. Wanneer dit niet zo is voert hij de remove functie uit.

## Dash function 

Omdat ik het type ingrediënt ook als id wil meegeven moeten alle spaties veranderd worden in een -. Dit heb ik met de volgende functie gedaan:

```javascript
const addDash = (array) => {
  const emptyArray = [];

  array.forEach((str) => {
    const addDash = str.replaceAll(" ", "-");
    emptyArray.push(addDash);
  });

  return emptyArray;
};
```

Voor elke string die ik mee geef verander ik alle spaties voor een -. Deze push ik vervolgens in een lege array die ik heb aangemaakt zodat ik deze later weer kan aanroepen.

## Check-out
* **Vandaag** heb ik mijn eindopdracht grotendeels af, naja af is het nooit maar de basis functionaliteit staat.
* **Volgende week** wil ik de code zover mogelijk refactoren zodat ik wat meer overzicht heb in mijn code.

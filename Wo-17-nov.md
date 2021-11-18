Vandaag heb ik mijn code hier en daar lopen refactoren en alvast wat annotaties gemaakt voor het assesment. Hieronder heb ik een screenshot geplaatst als voorbeeld van hoe ik annotaties maak:

<img src="https://user-images.githubusercontent.com/15923433/142426057-d19dbd09-8b1a-48c8-b61b-7f30154a2c5c.png" alt="annotaties" />

## Refactoren

De meeste code die ik heb geschreven heb ik gelijk in modules gezet om overzicht te houden, dus qua refactoren heb ik niet heel veel kunnen doen. Natuurlijk zijn er altijd dingetjes die beter kunnen, bijvoorbeeld het voorbeeld hieronder:

```javascript
  d3.select(".data-container")
    .append("g")
    .attr("class", "data-group")
    .attr("id", new_data[0].type)
    .selectAll("rect")
    .data(new_data)
    .join((enter) => {
      const rect_enter = enter.append("rect");
      rect_enter.append("p").text((d) => d.value + " cl");
      return rect_enter;
    })
    .transition()
    .style("background", (d) => d.color)
    .attr("class", "data")
    .attr("id", (d) => d.type)
    .style("height", (d) => d.value * 12 + "px");
```

**naar**

```javascript
const g = d3
    .select(".data-container")
    .append("g")
    .attr("class", "data-group")
    .attr("id", new_data[0].type);

  g.selectAll("rect")
    .data(new_data)
    .join((enter) => {
      const rect_enter = enter.append("rect");
      rect_enter.append("p").text((d) => d.value + " cl");
      return rect_enter;
    })
    .transition()
    .style("background", (d) => d.color)
    .attr("class", "data")
    .attr("id", (d) => d.type)
    .style("height", (d) => d.value * 12 + "px");
```

Door de code meer op te delen ziet het er al een stuk logischer uit.

## Check-out
* **Vandaag** ben ik bezig geweest met annoteren en refactoren
* **Morgen** wil ik de laatste puntjes op de i zetten, mbt stylen, wiki, readme etc
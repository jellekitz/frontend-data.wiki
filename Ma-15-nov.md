Vandaag ben ik bezig geweest met het verduidelijken van de data in mijn datavisualisatie. Ik heb onder andere:
* De value in de data verwerkt
* De kleuren in het filter verwerkt
* Transities bij het verwijderen toegevoegd

## De value in de data verwerkt

Wanneer de data word ingeladen (op de join / enter functie) dan voeg ik een rect element toe. Deze stop ik in een constante zodat ik die op de volgende regel weer kan aanroepen. Daar ga ik verder met het toevoegen van een paragraph in dat "rect" element. Met .text() geef ik daar een waarde aan, dit is de value uit de meegegeven array + een string met cl. Vervolgens return ik die waarde weer.

```javascript
.join((enter) => {
      const rect_enter = enter.append("rect");
      rect_enter.append("p").text((d) => d.value + " cl");
      return rect_enter;
    })
```

<img src="https://user-images.githubusercontent.com/15923433/141977639-0e7d9ae8-a194-40ac-a0e0-cbdf4c3a7eed.png" alt="" width="200" />

<img src="https://user-images.githubusercontent.com/15923433/141978158-6ab5dbbb-7d95-4fc4-a10f-7d3d15c2c9bb.png" alt="" width="200" />

## De kleuren in het filter verwerkt

Voor het beter visualiseren van de data heb ik er voor gekozen om naast de filter knopjes een kleur te zetten zodat de gerbuiker ziet welke kleur bij welk ingrediënt hoort. Dit heb ik als volgt gedaan. Allereerst selecteer ik alle labels en voeg ik aan elke label een div toe. Elke div krijgt een class "color" mee zodat ik deze met css kan stylen. De background-color moet uit de array gehaald worden dus daarom geef ik een style attribuut mee zodat ik de background-color de kleur mee kan geven van het juiste object in de array.

```javascript
d3.selectAll("label")
    .append("div")
    .attr("class", "color")
    .style("background-color", (d) => d.color);
```

<img src="https://user-images.githubusercontent.com/15923433/141977637-29a84e4d-224e-4d40-b0a5-b010668293c1.png" alt="" width="200" />

## Transities bij het verwijderen toegevoegd

De transitie voor het removen van de data duurde voor mijn gevoel net even iets te lang. Maar het is uiteindelijk wel gelukt! Ik selecteer het id met de waarde vanuit de meegegeven array om te bepalen wanneer de data moet verdwijnen op een on-click van het filter (andere functie). Dus als er op het juiste filter word geklikt dan voert hij onderstaande functie uit. In eerste instantie verwijderd hij het element binnen de group als eerste om vervolgens de group met dezelfde id te verwijderen. Dit heb ik gedaan met behulp van een delay. Hij wacht dus heel even zodat er ruimte word gecreëerd om als eerst de transitie weer te geven voordat de group erna word verwijderd.

```javascript
const remove = (new_data) => {
  d3.select(`#${new_data[0].type}`)
    .select("rect")
    .transition()
    .style("height", "0px")
    .remove();

  d3.select(`#${new_data[0].type}`).transition().delay(0).remove();
};
```

<img src="https://user-images.githubusercontent.com/15923433/141978943-d7e7a7f7-6751-49f0-ab2f-fa2edde4d1da.gif" alt="" width="500" />

## Check-out
* **Vandaag** is het eindelijk gelukt om de transitie op het verwijderen werkend te krijgen, verder heb ik sommige functies een klein beetje kunnen refactoren.
* **Morgen** ga ik daar mee verder en wil ik zoveel mogelijk proberen af te ronden zodat ik woensdag annotaties kan gaan schrijven.
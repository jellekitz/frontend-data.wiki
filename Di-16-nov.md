Vandaag ben ik vooral met de wiki bezig geweest. Naast de wiki heb ik ook een aantal kleine toevoegingen gedaan mbt het filter. Ik heb het aantal cl van de ingrediënten bij elkaar opgeteld, dit deed ik als volgt:

```javascript
d3.select(".filter").append("p").text("Inhoud van Cocktail: ");

const valueArray = [];

new_data.forEach((obj) => {
  const values = obj.value;

  valueArray.push(values);
});

const sum =
  valueArray[0] +
  valueArray[1] +
  valueArray[2] +
  valueArray[3] +
  valueArray[4] +
  " cl";

d3.select(".filter").data(new_data).append("p").text(sum);
```

* Als eerste maak ik een standaard zin aan.
* Vervolgens maak ik een lege array aan zodat ik daar alle values ik kan stoppen.
* Per object in de meegegeven array (deze code speelt zich namelijk af in de filter functie) daar vraag ik de .value van op.
* Deze stop ik in de valueArray
* Daarna maak ik een sommetje die alles bij elkaar optelt.
* Vervolgens display ik deze som in het filter.

## Check-out
* **Vandaag** heb ik het filter aangepast en de wiki wat bijgewerkt voor de deadline.
* **Morgen** wil ik gaan beginnen met refactoren.
Vandaag ben ik begonnen met het plan te schrijven voor de eindopdracht. Ik wil dus op basis van ingrediënten een cocktailglas vullen. Een ingrediënt kan bijvoorbeeld de waarde 2cl bevatten. Deze waarde moet ik dan omzetten naar een number ipv een string. Als ik dat gedaan heb moet de data in een nieuwe array gestopt worden, dit geld ook voor alle andere schoongemaakte data. Vanuit hier kan ik dan vervolgens te werk gaan. Dit zal ik vandaag als eerste gaan doen.

```javascript
const removeText = (array) => {
  const emptyArray = [];

  array.forEach((str) => {
    const firstLetter = str.charAt(0);
    emptyArray.push(firstLetter);
  });

  return emptyArray;
};
```

Hierboven zie je een functie die voor elk object in de array de eerste letter pakt. Dit doe ik omdat in mijn dataset elk ingrediënt als string staat weergegeven. Dat ziet er ongeveer zo uit: "2 cl". Ik stop vervolgens alle eerste letters van die string in een nieuwe array, deze stuur ik vervolgens terug.

```javascript
const toNumber = (array) => {
  const emptyArray = [];

  array.forEach((str) => {
    const number = parseInt(str);
    emptyArray.push(number);
  });

  return emptyArray;
};
```

Vervolgens moet ik de string omzetten naar een number, dit doe ik door middel van de functie hierboven. Voor elk object in de array parseInt() ik de string om naar een number. Deze stop ik vervolgens in een array om deze weer door te sturen.

Nu de waarde van de ingrediënten zijn schoongemaakt kan ik deze nu toepassen met D3. 
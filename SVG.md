SVG oftewel "Scalable Vector Graphics" is een op XML gebaseerd vectorafbeeldingsformaat voor tweedimensionale afbeeldingen met ondersteuning voor interactiviteit en animatie.

Het fijne aan SVG is dat het mee schaalt. Bij een .JPG of een .PNG (die gebasseerd zijn op pixels) verlies je uiteindelijk de scherpte van het  formaat. Het word dan erg wazig, korrelig etc.

SVG afbeeldingen worden op een hele andere manier samengesteld. De plaatjes worden niet als pixels in het geheugen opgeslagen maar er wordt gekeken naar de lijnen waaruit de tekening is opgebouwd. Als zo’n afbeelding wordt vergroot komen deze punten verder uit elkaar te liggen, maar dit maakt voor de opbouw van de tekening niet uit. Er wordt gewoon een nieuwe lijn tussen de punten getrokken en het vlak wordt weer met de juiste kleur opgevuld.

## Voorbeeld

Hieronder zie je een voorbeeld hoe je een circle tekent in SVG.

```html
<svg width="100" height="100">
  <circle cx="50" cy="50" r="40" stroke="black" stroke-width="4" fill="blue" />
</svg>
```

### Resultaat

<img src="https://user-images.githubusercontent.com/15923433/142412927-3c2d200a-d53a-4a9d-99da-ccd65cfec718.png" />

Ik heb zelf ook geoefend met SVG's! Deze kan je [hier](https://github.com/jellekitz/frontend-data/wiki/Ma-8-nov) in mijn logboek vinden.
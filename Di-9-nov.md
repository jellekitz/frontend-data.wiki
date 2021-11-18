Vandaag zijn we aan de slag gegaan met [D3](https://github.com/jellekitz/frontend-data/wiki/D3). We beginnen met een oefen opdracht.

## Opdracht 1

**Probeer dmv de tutorial de bar chart aan de praat te krijgen**

Ik heb in eerste instantie een aantal videos gekeken die in de support group waren gegooid. Vervolgens heb ik de code van de tutorial overgenomen om even te spelen met D3. Een aantal dingen kwamen me bekend voor omdat ik gister thuis ook al aan de slag ben gegaan met D3. Nadat ik opdracht 1 aan de praat had ben ik verder gegaan met opdracht 2.

## Opdracht 2

**Probeer je eigen data in de bar chart in te laden**

Het inladen van mijn eigen data begon nogal stroef, dit kwam omdat ik een stomme **** up had gemaakt... Ik wilde namelijk een json bestand inladen dmv:

``` javascript
d3.csv()
```

ipv:

``` javascript
d3.json()
```

En dat... Werkt natuurlijk niet als je met een JSON bestand werkt.

Hieronder zie je het resultaat:

<img src="https://user-images.githubusercontent.com/15923433/141167944-4bc5cb1c-2636-4c7b-b969-dc664ca78676.png" alt="oefening-2" width="500" />

***************

Wanneer je op "geen alcohol" klikt dan krijg je alleen het aantal cocktails te zien die geen alcohol bevatten.

<img src="https://user-images.githubusercontent.com/15923433/141168136-b9506804-cd98-4520-ab95-26b3f23720a1.png" alt="oefening-2 filter" width="500" />

## Check-out
* **Vandaag** ben ik aan de slag gegaan met de tutorial voor het maken van een bar chart.
* **Morgen** wil ik deze opschonen en stylen, mocht er tijd over zijn dan wil ik alvast een begin maken aan de eindopdracht.
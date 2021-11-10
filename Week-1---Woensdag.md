## Intro

Vandaag kregen we een presentatie over Scales. Scales zijn javascript functies die:
* een input nemen (meestal een getal, datum of categorie) 
* een waarde terug geven (zoals een coordinaat, een kleur, een lengte of een straal)

Scales worden meestal gebruit om gegevenswaarden om te zetten (of in kaart te brengen(map functie)) is visuele variabelen (zoals positie, lengte en kleur) 

### Voorbeeld
Stel je hebt wat data:

```javascript
[ 0, 2, 3, 5, 7.5, 9, 10 ]
```

Je kan hiervan een scale functie maken door middel van:

```javascript
let myScale = d3.scaleLinear()
  .domain([0, 10])
  .range([0, 600]);
```
D3.js maakt een functie `myScale` die invoer tussen 0 en 10 (domain) accepteert en toewijst aan een uitvoer tussen 0 en 600 (range)

Je kan `myScale` gebruiken om posities te bereken op basis van de gegevens:

```javascript
myScale(0);   // geeft terug 0
myScale(2);   // geeft terug 120
myScale(3);   // geeft terug 180
...
myScale(10);  // geeft terug 600
```


## wat gedaan vandaag

Na de korte uitleg over de D3 library ben ik zelf aan de slag gegaan met bestaande code voor een bar chart. Dit was toch iets lastiger als verwacht. Ondanks dat ik van de zomer al met D3.js heb gewerkt begreep ik niet heel veel. Het is wel enorm interessant en erg leuk om te leren hoe je door middel van 3D.js een visualisatie kan maken. 



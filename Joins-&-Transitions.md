## Data Joins

Een data join is bedoeld om elementen van bestaande document in kaart(map) te brengen met de gegeven dataset. Het maakt een virtuele representatie van het document met betrekking tot de gegeven dataset en biedt methodes om de virtuele presentatie te laten werken.


### Update, enter en exit 

**Update:** als de data andere waarde heeft 

**Enter:** tijdens een join de dom krijgt toegang tot en zegt:
hey luister we hebben hier data en vul deze elementen in de DOM

**Exit:** Hij verwijdert de data uit de DOM. Met exit kan je zeggen kijk in de dom en de data punten die overblijven mag je weghalen

```javascript
   // DATA JOIN
  const rect = g
  .selectAll('rect')
  .data(new_data)
  .join(
     // ENTER 
     // nieuwe elementen
       (enter) => {
         const rect_enter = 
         enter.append('rect').attr('x', 0)
         rect_enter.append('title')
          return rect_enter
    },
    // UPDATE
    // Update de bestaande elementen
    (update) => update,
    // EXIT
    // de elementen die die niet geassocieert zijn met de data
    (exit) => exit.remove()
    )

```


**Append:** je voegt een nieuw element toe

## transitions

**Transitions:**
Je kan een duration en delay toevoegen aan de data. Hiermee kan je data visueel aantrekkelijker maken voor de eindgebruiker.
### SVG

Ik heb wel is vaker met SVG's gewerkt. Dit was om de iconen op een website te renderen en deze met de `fill` een andere kleur te geven. De SVG's zorgde er ook voor dat de website snel bleef omdat een SVG niet meer was dan 2kb in vergelijking tot een image.

## Idee

Mijn idee was om doormiddel van SVG een Micky Mouse poppetje na te maken. Hierbij heb geleerd hoe de volgende elementen van svg werken:
* circle
* rect
* ellipse

[!Micky mouse SVG](https://github.com/basv1996/FrontendData/tree/master/wiki_img/mikckyMouseSVG.png)

## Code

De code is met wat kleine tutorials van w3schools in elkaar gezet. 

```HTML

  <h2>Oefening SVG voor mijzelf</h2>
        <svg class="mikcyMouse" viewBox="0 0 100 100">
            <circle class="gezicht" cx="70" cy="70" r="20" fill="#323232" />
            <circle class="linkeOor" cx="50" cy="55" r="10" fill="black" />
            <circle class="rechterOor" cx="90" cy="55" r="10" fill="black" />
            <ellipse class="linkerOog" cx="60" cy="68" ry="5" rx="4" fill="white" />
            <ellipse class="linkerPupil" cx="61" cy="70" ry="4" rx="3" fill="black" />
            <ellipse class="rechterOog" cx="78" cy="68" ry="5" rx="4" fill="white" />
            <ellipse class="rechterPupil" cx="77" cy="70" ry="4" rx="3" fill="black" />
            <rect class="mouth" x="59" y="77" width="20" height="7"/>
            
            <!-- 
                CX = het x-coordinaat van het midden van de ellipse
                CY = het y-coordinaat van het midden van de ellipse
                RX = horizontale radius
                RY = verticale radius
                 
            -->

```
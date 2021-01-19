## Maandag
Vandaag sprak ik af met de andere techies van Ring Ring. Hier keken we naar hoe we de data konden plotten. Uiteindelijk bleek dit al snel bij iedereen te lukken. In feite hoefde je alleen maar een layer toe te voegen. De code voor de layer en het fetchen van de data is erg makkelijk en staat kant en klaar online bij examples. 
```javascript
map.on("load", function () {
    map.addSource("route", {
      type: "geojson",
      data: fetchedRingRingData,
    });
    map.addLayer({
      id: "route",
      type: "line",
      source: "route",
      layout: {
        "line-join": "round",
        "line-cap": "round",
      },
      paint: {
        "line-color": "#c42116",
        "line-width": 0.7,
        "line-opacity": 0.1,
      },
    });
  });
```

Vervolgens heb ik nog wat styling aangepast bij de dashboardbuttons en heb ik een feedback pagina aangemaakt.

## Dinsdag
Vandaag hadden we weer een feedback gesprek met de opdrachtgever. Hier liet ik de dashboard zien. Ik kreeg hier een paar feedbackpunten waar ik aan moet werken.
* De legendapunten lijken op filters 
* De legendapunten kunnen worden omgezet naar filters
* Tijd is een vaag begrip om te filteren in de stackedbarchart. Want iedereen fietst op een ander tempo. Lengte in kilometers is een interessanter onderwerp
* De smileys bij feedback zijn niet in de kleuren van de ring ring huistijl
[![afbeelding.png](https://i.postimg.cc/MKffn72w/afbeelding.png)](https://postimg.cc/GHrmNsmg)

Na de feedback sessie begon ik met de piechart. Ik wilde een simpele piechart weergeven in de sidebar die aangeeft hoeveel fietsritten er in het weekend gehouden worden en hoeveel buiten het weekend.
[![image.png](https://i.postimg.cc/TYDVRrLx/image.png)](https://postimg.cc/6yB2c4fb)

Vervolgens ging ik aan de slag met de stackedbarchart. Ik begon met de data om te zetten van duration naar distance. Dit keer zijn er meer layers in de stackedbarchart zodat er later ook beter gefiltered kan worden door de lagen te verwijderen. Ik splitste de layers op in:
* Fietsrit van meer dan 10 km
* Fietsrit tussen de 4 en 10 km
* Fietsrit tussen de 2 en 4 km
* Fietsrit tussen de 2 en 1 km
* Fietsrit korter dan 1 km
Voor de layers worden alle kleuren van de ring ring huisstijl gebruikt. Uiteindelijk ziet het er zo uit:
[![image.png](https://i.postimg.cc/5y1STygv/image.png)](https://postimg.cc/VrGtbY3L)

## Woensdag
Om de lagen als filters te gebruiken, heb ik verschillende functies geschreven die de lagen filteren. 
Dit kostte me veel tijd maar uiteindelijk heb ik de stackedbarchart werkend.
[![image.png](https://i.postimg.cc/TwPDDbtt/image.png)](https://postimg.cc/QBRCLFG7)

Nadat de filters van de stackedbarchart werkte, ging ik aan de slag met de filters van de map. Dit was even puzzelen maar uiteindelijk kwam ik eruit door simpelweg elke keer een nieuwe laag te maken. Ik maakte verschillende geojsons per tijdstip, en zet die vast per checkbox.
[![image.png](https://i.postimg.cc/Hs0QcbHC/image.png)](https://postimg.cc/6y37F2yH)
Ik koos ervoor om verschillende kleuren te gebruiken voor de nacht, overdag en de spits. Ik gebruikte de kleuren van ring ring (blauw, geel en rood).

[![image.png](https://i.postimg.cc/5y1STygv/image.png)](https://postimg.cc/VrGtbY3L)
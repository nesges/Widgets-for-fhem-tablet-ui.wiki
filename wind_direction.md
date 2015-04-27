![wind_direction screenshot](https://github.com/nesges/Widgets-for-fhem-tablet-ui/raw/screenshots/screenshots/wind_direction.png?raw=true)

Zeigt die Windrichtung auf einer Windrose an. Benötigt ein Reading mit einer Textdarstellung der Windrichtung in der Form "N", "NNW" etc. oder mit der Gradzahl der Windrichtung (0-360). Kann zusätzlich die Windgeschwindigkeit auswerten um Windstille statt Windrichtung anzuzeigen.

### HTML

    <div data-type="wind_direction" 
        data-device="WETTERCOM"
        data-direction="fc0_windDir"></div>

Zeigt die Windrichtung anhand der Gradzahl im Reading fc0_windDir eines Device vom Modul [OPENWEATHER](http://fhem.de/commandref.html#OPENWEATHER) an.

    <div data-type="wind_direction" 
        data-device="YAHOO"
        data-direction="wind_condition"
        data-part="2"></div>

Zeigt die Windrichtung anhand der Textdarstellung im Reading wind_condition eines Device vom Modul [Weather](http://fhem.de/commandref.html#Weather) an.

    <div data-type="wind_direction" 
        data-device="YAHOO"
        data-direction="wind_direction"
        data-speed="wind_speed"
        data-calm="-"
        data-size="150"
        data-tickstep="45"
        data-angleoffset="0"></div>

Zeigt die Windrichtung anhand der Gradzahl im Reading wind_direction eines Device vom Modul [Weather](http://fhem.de/commandref.html#Weather) an. 

### Attribute

#### direction

Reading mit der Windrichtung. Kann numerisch (0-360) oder in Textform ("NO") angegeben sein. Default: wind_direction

#### direction-part

Position der Windrichtungsangabe innerhalb des per direction-Attribut angegebenen Readings. Das Reading wird dafür an Leerzeichen gesplittet. Siehe data-part im label-Widget. Default: -1

#### speed

Reading mit der Windgeschwindigkeit. Wird nur verwendet um Windstille zu erkennen und entsprechend anzuzeigen. Default: wind_speed

#### speed-part

Position der Windgeschwindigkeitsangabe innerhalb des per speed-Attribut angegebenen Readings. Siehe direction-part. Default: -1

#### calm

Anzeigewert für Windstille. Default: -

#### size

Größe des Widgets in Pixeln. Höhe und Breite sind immer gleich. Default: 150

#### tickstep

Abstand der Ticks in Grad auf der Compassrosette. Aus dem Abstand ergibt sich die Anzahl der Ticks. Default: 45 (8 Ticks)

#### angleoffset

Drehung der Compassrosette in Grad. Default: 0

### Klassen

#### small

Voreinstellung für size=100

#### mini

Voreinstellung für size=52

#### tiny

Voreinstellung für size=12 und tickstep=90. Die Textdarstellung in der Mitte des Widgets wird bei class "tiny" nicht angezeigt.
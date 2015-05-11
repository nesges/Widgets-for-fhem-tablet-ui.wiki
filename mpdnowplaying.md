mpdnowplaying zeigt Titelinformationen eines per [MPD-Modul](http://fhem.de/commandref.html#MPD) angebundenen [Music Player Daemon](http://musicpd.org) an. 

### HTML

    <div data-type="mpdnowplaying"
        data-device="MPD"></div>

Zeigt die Readings name, artist, album, track und title mit Bindestrichen getrennt an.

    <div data-type="mpdnowplaying"
        data-device="MPD"
        data-album="now_album"
        data-artist="now_artist"
        data-name="now_name"
        data-track="now_track"
        data-title="now_title"
    ></div>

Zeigt die Readings now_name, now_artist, now_album, now_track und now_title mit Bindestrichen getrennt an. Da das MPD Modul Readings nur aktualisiert, wenn sie einen neuen Wert erhalten, nicht aber, wenn MPD keinen Wert mehr liefert, sind die Readings oft veraltet. Erkennbar ist das am ReadingsTimestamp, der in FTUI aber nur schwer auswertbar ist. Es empfiehlt sich daher eine [url=http://forum.fhem.de/index.php/topic,18517.msg293626.html#msg293626]"Zwischenschicht" aus Userreadings[/url] anzulegen, die nur die aktuellen Werte enthält.

### Attribute
#### album
Reading mit dem Albumnamen. Default: album
#### artist
Reading mit dem Künstlernamen. Default: artist
#### name
Reading mit dem Streamnamen. Default: name
#### track
Reading mit der Tracknummer. Default: track
#### title
Reading mit dem Titel. Default: title
#### class-(album|artist|name|track|title)

CSS-Klasse für das entsprechende Feld. Die Klasse wird auf ein span-Element das das Feld umschliesst angewendet. Kein Default.
### HTML

    <div data-type="svgplot"
            data-device="SVG_DBLOG1_KUECHE_300x300"
            data-gplotfile="SVG_DBLOG1_KUECHE_300x300"
            data-logdevice="DBLOG1"
            data-logfile="CURRENT"
            data-refresh="300"></div>

### Attribute
#### device

SVG-Device dessen Grafik angezeigt werden soll.

#### gplotfile

Bezeichnung des GPlot-Files, das vom SVG-Device verwendet wird (Internal: GPLOTFILE). Wenn das SVG-Device mit dem Ploteditor erstellt worden ist, ist die Bezeichnung des GPlot-Files idR gleich mit dem Namen des SVG-Devices. Default: Wert des Attributes device.

#### logdevice

Bezeichnung des Logdevices, dass die Daten für das SVG-Device zur Verfügung stellt (Internal: LOGDEVICE). 

#### logfile

Bezeichnung des Logfiles, dass die Daten für das SVG-Device zur Verfügung stellt (Internal: LOGFILE). Default: CURRENT

#### refresh

Zeit in Sekunden nach der die Grafik aktualisiert werden soll. Default: 300
**Aktuell noch im testing-Verzeichnis**

### HTML

    <div data-type="reload"
            data-device="RELOAD"
            data-get="action"
            data-reload-on="1"
            data-reset-to="0"></div>

Wenn RELOAD:action den Wert "1" hat wird ein Pagereload ausgelöst und der Wert wird auf "0" zurück gesetzt. Das ist notwendig um eine unendliche Reload-Schleife zu verhindern. Um das Widget zu verwenden, sollte man also einen Dummy definieren, den man gezielt setzt um Pagereloads anzustoßen.

### Attribute
#### data-reload-on

Readings-Wert bei dem ein Pagereload ausgeführt werden soll. Default: 1

#### data-reset-to

Wert auf den das Reading bei Durchführung des Pagereloads gesetzt werden soll. Default: 0
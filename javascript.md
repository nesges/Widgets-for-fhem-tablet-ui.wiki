**Aktuell noch im testing-Verzeichnis**

Ermöglicht die Ausführung beliebigen Javascript-Codes aus einem Reading.

### HTML

    <div data-type="javascript"
        data-device="JS"
        data-get="code"></div>

Führt den Inhalt von JS:code als Javascript aus. Mit `set JS location.reload()` lässt sich so zum Beispiel ein Endlosreload implementieren (siehe [reload](reload) für eine bessere Lösung)
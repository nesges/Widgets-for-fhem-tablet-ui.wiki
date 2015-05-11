**joinedlabel** verbindet mehrere Readings zu einem Feld

### HTML

    <div data-type="joinedlabel" 
        data-device="MCP"
        data-get='["artist","album","name"]'>

Zeigt die drei Readings MCP:artist, MCP:album und MCP:name durch ein Leerzeichen getrennt an.

    <div data-type="joinedlabel" 
        data-device="MCP"
        data-glue=" - "
        data-get='["artist","album","name"]'>

Zeigt die drei Readings MCP:artist, MCP:album und MCP:name durch die Zeichenfolge " - " getrennt an.

    <div data-type="joinedlabel" 
            data-device="W_XBMC"
            data-get='["W_XBMC:currentTitle","S_XBMC:currentTitle","K_XBMC:currentTitle","B_XBMC:currentTitle"]'>
    </div>
    <div data-device="S_XBMC"></div>
    <div data-device="K_XBMC"></div>
    <div data-device="B_XBMC"></div>

**joinedlabel** ist in der Lage Readings unterschiedlicher Devices anzuzeigen. Dazu muss das get-Array in der Notation "Device:Reading" befüllt werden. Ausserdem müssen die Nebendevices in echten Widgets oder als "Leerwidgets" angelegt werden. Der Hintergrund dafür ist die Art und Weise wie FTUI feststellt ob die Werte eines Devices gelesen werden sollen oder nicht. Zu beachten ist dabei auch, dass die Aktualisierungszeiten für die Nebendevices unterschiedlich sein können.

### Attribute

#### get
Ein Array von Readings eines Devices oder mehrerer in der Notation "Device:Reading" (siehe oben)

#### glue
Zeichenfolge mit der die Readings verbunden werden. Default: " "

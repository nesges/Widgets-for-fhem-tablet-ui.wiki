![clock screenshot](https://github.com/nesges/Widgets-for-fhem-tablet-ui/raw/screenshots/screenshots/clock.png?raw=true)

Das Widget "clock" stellt eine einfach Uhr zur verfügung.

### HTML

    <div data-type="clock"></div>

Zeigt eine Uhr in der Form HH:MM:SS an, die sekündlich aktualisiert wird.

    <div data-type="clock" data-format="Y-m-d H:i:s"></div>

Zeigt eine Uhr in der Form YYYY-MM-DD HH:MM:SS an, die sekündlich aktualisiert wird.

    <div data-type="clock" data-format="Y-m-d H:i:s.u" data-interval="1"></div>

Zeigt eine Uhr in der Form YYYY-MM-DD HH:MM:SS.MILI an, die im Milisekundentakt aktualisiert wird.

    <div data-type="clock" data-format="U"></div>

Zeigt eine Uhr im UNIX-Timestamp Format an.

### Attribute

#### format

Die Formatangabe nutzt die gleichen Kennzeichner wie php date(), unterstützt aber nur die folgenden:

    Y: Jahreszahl, vierstellig
    y: Jahreszahl, zweistellig
    m: Monatszahl, mit führender Null
    n: Monatszahl, ohne führende Null
    d: Tag des Monats, mit führender Null
    j: Tag des Monats, ohne führende Null
    H: Stunde des Tages, mit führender Null
    G: Stunde im 24-Stunden-Format, ohne führender Null
    i: Minute der Stunde, mit führender Null
    s: Sekunde der Minute, mit führender Null
    w: Wochentagszahl (Sonntag = 0)
    u: Millisekunden mit führender Null
    O: Zeitunterschied zur Greenwich time (GMT) in Stunden
    U: Sekunden seit Beginn der UNIX-Epoche (January 1 1970 00:00:00 GMT)
    l: Wochentag
    D: Wochentag gekürzt
    S: Anhang der englischen Aufzählung für einen Monatstag, zwei Zeichen
    F: Monat als ganzes Wort, wie January oder March
    M: Monatsname gekürzt
    g: Stunde im 12-Stunden-Format, ohne führende Nullen
    h: Stunde im 12-Stunden-Format, mit führenden Nullen
    a: am/pm
    A: AM/PM
    
Das Format wird als String angegeben, Kennzeichner werden ersetzt, die übrigen Zeichen bleiben stehen. Default "H:i:s"

#### interval

Das Aktualisierungsinterval in Milisekunden. Default 1000.

#### days

Array der Bezeichner für Wochentagsnamen. Werden zur Ersetzung für die Formate l und D verwendet. Statt eines Arrays kann das Keyword "english" verwendet werden um englische Wochentagsnamen zu verwenden. Default: ["Montag", "Dienstag", "Mittwoch", "Donnerstag", "Freitag", "Samstag", "Sonntag"] 

#### shortday-length

Länge des abgekürzten Wochentagsbezeichners im Format D. Default: 3

#### months

Array der Bezeichner für Monatsnamen. Werden zur Ersetzung für die Formate F und M verwendet. Statt eines Arrays kann das Keyword "english" verwendet werden um englische Monatsnamen zu verwenden. Default: ["Januar", "Februar", "März", "April", "Mai", "Juni", "Juli", "August", "September", "Oktober", "November", "Dezember"] 

#### shortmonth-length

Länge des abgekürzten Monatsbezeichners im Format M. Default: 3

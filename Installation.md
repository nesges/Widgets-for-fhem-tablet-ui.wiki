Die Widgets können auf zwei Arten installiert werden:

## Fhem Update Mechanismus ##

Der Update-Mechanismus von Fhem wird unterstützt. Mit folgendem Befehl in der Fhem-Eingabe werden die Widgets installiert/upgedatet:

    update all https://raw.githubusercontent.com/nesges/Widgets-for-fhem-tablet-ui/master/controls_widgets-for-fhem-tablet-ui.txt

In (New FHEM Tablet UI#968)[http://forum.fhem.de/index.php/topic,34233.msg287146.html#msg287146] ist eine Möglichkeit zur Implementierung von Updatebenachrichtigungen beschrieben.

## Clone des Github Repository ##

Wird FTUI ausserhalb von Fhem betrieben, sollte das Github-Repository geclont werden:

    git clone https://github.com/nesges/Widgets-for-fhem-tablet-ui.git

Ich empfehle bei dieser Installationsart die Widgets ins js-Verzeichnis von fhem-tablet-ui zu symlinken:

    cd <fhem-tablet-ui>/www/tablet/js/
    ln -s <Widgets-for-fhem/tablet-ui>/www/tablet/js/*.js .

Alternativ können die Widgets natürlich auch in js-Verzeichnis von fhem-tablet-ui kopiert werden. 
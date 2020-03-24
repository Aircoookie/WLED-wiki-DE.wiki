Sie können benutzerdefinierte Aktionen ("Makros") in den Zeit- und Makroeinstellungen für die folgenden Ereignisse festlegen:

- Spezifische Tageszeit
- Taste kurz / lang / doppelt drücken
- HTTP-API-Aufruf, der ein Makro mit "& M =" ausführt
- Alexa Ein / Aus
- Countdown vorbei
- Zeitgesteuerte Lichtdauer vorbei
- Gerät (neu) booten

Jedes Makro hat das Format eines Standard-HTTP-API-Aufrufs (https://github.com/Aircoookie/WLED-wiki-DE/wiki/HTTP-Anfrage-API) ohne IP. Optional kann das "win &" weggelassen werden.
Zum Beispiel setzt das Makro "A = 255" die Helligkeit auf Maximum. "R = 255 & G = 160 & B = 0" setzt die Farbe auf Orange.
Sie können bis zu 16 Makros angeben.

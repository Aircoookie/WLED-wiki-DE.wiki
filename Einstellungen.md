Alle im Web konfigurierbaren Einstellungen sind in 5 Unterseiten aufgeteilt.
Diese Seite soll den Zweck jeder Einstellung verdeutlichen.
Diese Dokumentation gilt für WLED 0.8.5.

## Wlan Einstellungen

Diese Unterseite bietet Optionen zum Verbinden des ESP mit verschiedenen WiFi / WLAN-Geräten.

Einstellungsname | Wertebereich | Beschreibung
| --- | --- | --- |
Netzwerkname | String 0..32 | Der Name (SSID) Ihres Heim-WLAN
Netzwerkkennwort | String 0..64 | Das Passwort Ihres Heim-WLAN
Statische IP | 4x 0..256 | Eine optionale statische IPv4-Adresse
Statisches Gateway | 4x 0..255 | In einer statischen Konfiguration die IPv4-Adresse Ihres Gateways
Statisches Subnetz | 4x 0..255 | In einer statischen Konfiguration ist dies normalerweise 255.255.255.0
mDNS-Adresse | String 0..32 | Name Ihres Geräts für das Bonjour / Zeroconf-Protokoll
Client IP | - | Die aktuelle IP des ESP im Heimnetzwerk
AP SSID | String 0..32 | Der Name des internen WLAN-Hotspots des ESP (Access Point)
AP-Namen ausblenden | J / N | Der ESP-Zugangspunkt wird nicht in WLAN-Listen anderer Geräte angezeigt
AP Passwort | String 0..64 | Das Passwort des ESPs WiFi Access Point
AP WiFi Kanal | 1..13 | Das 2.4G WiFi Band des AP. Für fortgeschrittene Benutzer
AP öffnet | Wählen Sie | Bedingung, wann der AP geöffnet werden soll
AP IP | - | Die IPv4-Adresse des Access Points des ESP (in den meisten Fällen 192.168.4.1)
WiFi Schlaf | J / N | Das Deaktivieren des WLAN-Schlafes kann die Zuverlässigkeit erhöhen, erhöht jedoch den Stromverbrauch

## LED Einstellungen

Diese Unterseite dient der Konfiguration Ihrer LED's

Einstellungsname | Wertebereich | Beschreibung
| --- | --- | --- |
LED Anzahl | 1..1500 | Wie viele LEDs befinden sich in Ihrem WS2812B-Streifen?
Automatischer Helligkeitsbegrenzer | J / N | Begrenzen Sie die Helligkeit, um in einem bestimmten Strombereich zu bleiben
Maximaler Strom | 300..65000 | Strombegrenzung in Milliampere
LED-Spannung | Wählen Sie | Spannung / Art der LEDs
Benutzerdefinierte max. aktuell | 1..255 | Benutzerdefinierter Strom pro LED auf Vollweiß
4-Kanal-LEDs (RGBW) | J / N | Unterstützung für SK6812 LEDs mit weißem Kanal
Farbreihenfolge | Wählen Sie | Wenn Ihre LEDs falsche Farben anzeigen (rot und grün vertauscht sind), versuchen Sie es zu ändern
Weiß automatisch berechnen | Wählen Sie | Weißkanal automatisch von RGB abrufen (gilt nur für RGBW)
Nach dem Einschalten einschalten | J / N | Ob die LED's nach einem Reset leuchten sollen
Voreinstellung anwenden | 0..16 | Voreinstellung zum Laden beim Booten
Aktuellen voreingestellten Zyklus einstellen ... | J / N | Die aktuelle voreingestellte Zykluskonfiguration wird als Startstandard verwendet
Verwenden Sie Gamma für die Helligkeit | J / N | Korrigiert Helligkeitsänderungen, um sie linearer erscheinen zu lassen. Empfohlen aus zulassen
Verwenden Sie Gamma für Farbe | J / N | Korrigiert die Farben so, dass sie mit denen auf einem Monitor übereinstimmen. Es wird dringend empfohlen, dies zu verwenden
Helligkeitsfaktor | 1..255 | Faktor zum Ändern der Master-Helligkeit, wenn diese für eine bestimmte Konfiguration gedimmt / hell sein soll
Überblendung | J / N | Gibt an, ob beim Ändern von Farben / Helligkeit ein Übergangseffekt mit sanftem Verblassen erzielt werden soll
Übergangszeit | 0..65535 | Wie viele Millisekunden dauert der Übergang?
Übergang für Sekundärfarbe aktivieren | J / N |
Palettenübergänge aktivieren | J / N | Übergänge für Paletten aktivieren (nicht heinflusst von der Übergangszeit)
Zeitgesteuerte Lichtdauer | 1..255 | Wie lange sollte das Nachtlicht an bleiben?
Zielhelligkeit | 0..255 | Welche Helligkeit die LED's haben sollen nachdem die Zeit abgelaufen ist. 0 = aus.
Verblassen | J / N | Blendet die LED's im Laufe der Zeit allmählich aus, anstatt es am Ende auszuschalten
Palettenmischung | Wählen Sie | Wählen Sie, wie die Palette am Ende (Naht) geändert wird.
LED-Reihenfolge umkehren | J / N | Spiegelt die LEDs (letzte LED ist erste)
Erste LED überspringen | J / N | Schaltet die erste LED aus und verschiebt die verbleibende um 1 (1. LED wird als Signalverstärker verwendet)

## Einstellungen der Benutzeroberfläche

Diese Unterseite ändert das Aussehen der Weboberfläche.

Einstellungsname | Wertebereich | Beschreibung
| --- | --- | --- |
Ein / Aus-Taste aktiviert | J / N | Überprüfen Sie, ob ein physischer Druckknopf an GPIO0 angeschlossen ist
Infrarotempfängertyp | Wählen Sie | Art des Infrarotempfängers
Broadcast-UDP-Port | 1..65535 | Alle WLED-Leuchten, die Sie gruppieren möchten, müssen denselben Port haben
Helligkeit empfangen | J / N | Wenn eine Synchronisierungsbenachrichtigung vorliegt, ob deren Helligkeit angewendet werden soll
Farbe | J / N | Gibt an, ob die Farbe des synchronisierten Geräts angewendet werden soll
Effekte | J / N | Ob die Effekteinstellungen angewendet werden sollen
Bei direktem Wechsel senden | J / N | Gibt an, ob eine Synchronisierungsbenachrichtigung gesendet werden soll, wenn sich der Status über die Web-Benutzeroberfläche oder die API ändert
Senden auf Knopfdruck | J / N | Gibt an, ob eine Synchronisierung gesendet werden soll, wenn die Taste umgeschaltet wird
Alexa-Benachrichtigungen senden | J / N | Gibt an, ob nach einer Änderung durch Alexa eine Synchronisierung gesendet werden soll (Sie können stattdessen Alexa-Gruppen verwenden).
Farbtonbenachrichtigungen senden | J / N | Gibt an, ob eine Synchronisierung gesendet werden soll, nachdem eine angeschlossene Philips-Anzeige geändert wurde
Makrobenachrichtigungen senden | J / N | Gibt an, ob eine Synchronisierung gesendet werden soll, nachdem ein Makro ausgelöst wurde
Benachrichtigungen zweimal senden | J / N | Sendet zweimal Benachrichtigungen (wenn Sie Probleme mit dem Verlust von UDP-Paketen haben)
UDP in Echtzeit empfangen | J / N | Empfangen Sie Live-UDP-Stream-Daten (DRGB, WARLS, ...)
Verwenden Sie E1.31 Multicast | J / N | Auf Multicast-IP statt auf Unicast hören
E1.31 Universum starten | 1..63000 | Gilt nur für Multicast. Wenn Sie unterschiedliche Inhalte festlegen möchten, stellen Sie ESPs mindestens 8 Universen voneinander entfernt ein
Zeitüberschreitung | 100..65000 | Zeit, nach der der normale Modus fortgesetzt wird, sobald der Stream gestoppt wurde
Maximale Helligkeit erzwingen | J / N | Echtzeit-Stream mit max. Helligkeit (sofern nicht durch den Leistungshelligkeitsbegrenzer begrenzt)
Zeitüberschreitung | 100..65000 | Zeit, nach der der normale Modus fortgesetzt wird, sobald der Stream gestoppt wurde
Maximale Helligkeit erzwingen | J / N | Echtzeit-Stream mit max. Helligkeit (sofern nicht durch den Leistungshelligkeitsbegrenzer begrenzt)
Deaktivieren Sie die Echtzeit-Gammakorrektur J / N | Überprüfen Sie, ob Ihre Host-Software bereits eine Gammakorrektur durchführt
Echtzeit-LED-Offset | -255..255 | Verschieben Sie den Echtzeit-Eingang um wie viele LEDs
Alexa-Gerät emulieren | J / N | Ermöglicht die Steuerung des Lichts über den Amazon Echo-Sprachassistenten. Erfordert einen Neustart
Alexa Aufrufname | String 1..32 | Der Name, den das Gerät zur Steuerung über Alexa haben soll. Wähle etwas Leichtes, das sie verstehen kann
Geräteauthentifizierungstoken | String 40 | Sie erhalten dies per E-Mail während des Blynk-Setups
MQTT Broker | IP oder String 0..32 | Stellen Sie eine Verbindung zu diesem Host-mqtt-Broker her
Gerätethema | String 0..32 | MQTT-Thema einzigartig für dieses Licht
Gruppenthema | String 0..32 | MQTT-Thema für alle Lichter in einer Gruppe (Raum, Boden, ...)
Hue Bridge IP | 4x 0..255 | Ihre IPv4-Adresse für die Hue Bridge. Sollte statisch sein, um eine Neuzuweisung zu vermeiden
Poll Hue Licht | 0..99 | Die ID der Farbtonlampe, mit der Sie WLED synchronisieren möchten
alle x ms | 100..65000 | Wie oft abfragen. Kleinere Zahlen verringern die Verzögerung, können jedoch die Reaktionsfähigkeit der Bridge beeinträchtigen
... | J / N | Schalten Sie die Abfrage ein / aus
Empfangen Ein / Aus | J / N | Ein- / Ausschalten wie die hue Lampe
Helligkeit | J / N | Stellen Sie die Helligkeit auf die der hue Lampes ein
Farbe | J / N | Stellen Sie die Farbe auf die Farbe des Farbtons ein
Hue Status | - | Zeigt den aktuellen Verbindungsstatus zu einer Hue Bridge an

## Sicherheitseinstellungen

Diese Unterseite verwaltet Berechtigungen und Aktualisierungen.

Einstellungsname | Wertebereich | Beschreibung
| --- | --- | --- |
OTA-Sperre aktivieren | J / N | Wenn aktiviert, können keine Firmware-Updates über WLAN durchgeführt werden und einige Einstellungen können nicht geändert werden.
Passphrase | String 0..32 | Um die OTA-Sperre zu deaktivieren, benötigen Sie ein Passwort. Der Standardwert ist "wledota". Ändern Sie es!
Zugriff auf WiFi-Einstellungen verweigern | J / N | Deaktiviert Änderungen an den WLAN-Einstellungen, während sie gesperrt sind
Deaktivieren Sie den Wiederherstellungs-AP | J / N | Wenn diese Option aktiviert ist, öffnet das Modul keinen Access Point, wenn die Verbindung zum Heim-WLAN fehlgeschlagen ist.
Werksreset | J / N | Löscht alle benutzerdefinierten Einstellungsdaten (Passwörter, Konfiguration, Makros, Voreinstellungen).
Handbuch OTA | - | Wenn OTA aktiviert ist, können Sie neue binäre Firmware hochladen
Aktivieren Sie ArduinoOTA | J / N | Nützlich für Entwickler. Seien Sie vorsichtig, kann sogar eingeschaltet bleiben, wenn OTA gesperrt ist!


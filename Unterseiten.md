Dies ist das Seitenverzeichnis des Modulservers.
Zugriff mit \<ESP-IP\>/Pfad (Beispiel: **192.168.8.4/settings**)

 Pfad | Beschreibung | OTA-Rechte erforderlich | Seit Version
| --- | --- | --- | --- |
/ | Standard-Benutzeroberfläche, Indexseite | Nein | 0,2
/ update | Neue Firmware hochladen | Ja | 0,3
/ win | HTTP-Anforderungs-API (seit 0.3) | Nein | 0,3
/ json | JSON API | Nein | 0.8.4
/ json / state | JSON-Statusobjekt | Nein | 0.8.4
/ json / info | JSON-Informationen | Nein | 0.8.4
/ json / eff | Liste der Effektnamen | Nein | 0.8.4
/ json / pal | Palettennamenliste | Nein | 0.8.4
/ json / live | Aktuelle Farben der LEDs | Nein | 0.9.0
/ liveview | Live-Vorschau der aktuellen LEDs | Nein | 0.9.0
/ url | Gibt die aktuelle URL der Licht-Setup-API | zurück Nein | 0.9.1
/ settings | Einstellungsindexseite | Nein | 0,2
/ settings / wifi | Seite WiFi-Einstellungen | Cnfg | 0,5,0
/ settings / led | Seite LED-Einstellungen | Nein | 0,5,0
/ settings / ui | Seite UI-Einstellungen | Nein | 0,5,0
/ settings / sync | Seite "Einstellungen synchronisieren" | Nein | 0,5,0
/ settings / time | Seite Zeiteinstellungen | Nein | 0,5,0
/ settings / sec | Seite Sicherheitseinstellungen | Ja | 0,5,0
/ willkommen | Begrüßungsseite für neue Benutzer | Nein | 0,5,0
/ Schieberegler | Benutzeroberfläche, Indexseite | Nein | 0,5,0
/ reset | Modul neu starten | Nein | 0,3
/ version | Gibt die Build-Version | zurück Nein | 0,3
/ Betriebszeit | Gibt die Laufzeit in ms | zurück Nein | 0,4
/ freeheap | Gibt freien Speicher zurück | Nein | 0,4
/favicon.ico | Seitensymbol | Nein | 0,2
/ Teekanne | :) | Nein | 0,5,0
/ edit | SPIFFS-Seite (falls USEFS) | Ja | 0,2

#### Websites entfernt
Pfad | Beschreibung | OTA-Rechte erforderlich | Versionen
| --- | --- | --- | --- |
/ list | Listet SPIFFS-Inhalte auf (falls USEFS) | Ja | 0,2-0,8,3
/ ostern | Scherzseite | Nein | Nur 0.6.2
/ power | Gibt eine Schätzung des verwendeten LED-Stroms | zurück Nein | 0.5.0-0.8.3
/ build | Gibt Details zum Build | zurück Nein | 0.5.0-0.8.3
/ Cleareeprom | Wird auf die Werkseinstellungen zurückgesetzt Ja | 0,3-0,6,4
/ down | Tötet Software. Hard Reset erforderlich. | Ja | 0,3-0,6,4

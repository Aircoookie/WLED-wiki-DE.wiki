### Noch im Aufbau, zögern Sie nicht, der Liste hinzuzufügen!

Diese Seite listet einige Hardware und / oder Tools von Drittanbietern auf, die mit WLED funktionieren!

Bitte verwenden Sie eine anständige und neutrale Beschreibung, wenn Sie Dinge zu dieser Liste hinzufügen.

## Adressierbare LED Strips
Type | Stromspannung | Bemerkungen
|---|---|---|
WS2812B | 5v |
WS2813 | 5v | 
SK6812 | 5v | RGBW
APA102 | 5v | C/D
WS2801 | 5v | C/D
LPD8806 | 5v | C/D
TM1814 | 12v | RGBW
WS2811 | 12v | 3-LED Segmente
WS2815 | 12v | 
GS8208 | 12v |


## ESP8266 / ESP32-Karten

Name | Chip | Beschreibung
|---|---|---|
[Wemos D1 mini](https://docs.wemos.cc/en/latest/d1/d1_mini.html) | ESP8266 | Ein erschwingliches ESP8266-Entwicklungsboard. Aircoookies Empfehlung, für WLED. Aktuelle Version: 3.1.0
[Wemos D1 mini Pro](https://docs.wemos.cc/en/latest/d1/d1_mini_pro.html) | ESP8266 | Eine neuere Entwicklungsplatine mit externem Antennenanschluss. Funktioniert sehr gut mit WLED. Aktuelle Version: 2.0.0
[NodeMCU](https://github.com/nodemcu/nodemcu-devkit-v1.0) | ESP8266 | Ein weiteres beliebtes ESP8266-Entwicklungsboard. Etwas größer als der D1 und mit vorgelöteten Stiften. Es gibt mehrere Versionen mit geringfügigen Unterschieden, nicht alle wurden getestet.
[Heltec WiFi Kit 8](https://heltec.org/project/wifi-kit-8/) | ESP8266 | Eine weitere Alternative zur ESP8266-Karte. OLED-Display 128X32 Pixel, Ladegerät an Bord. Fast die gleiche Funktionalität und der gleiche Preis wie das Wemos-Board. Plus kann in Projekten mit externen Batterien verwendet werden.
ESP-01 | ESP8266 | Eine der ersten und billigsten verfügbaren ESP8266-Karten. **_Nicht empfohlen für WLED_** (benötigt externen USB / seriellen Chip, Spannungswandler, hat nur 1 MB Flash, so dass bald keine drahtlosen Updates mehr möglich sind)
[Shelly RGBW2](https://shelly.cloud/wifi-smart-shelly-rgbw-2/) | ESP8266 | Für "analoge" LED-Verwendung! Läuft mit 12-24VDC. Eine Taste und ein Eingang.
[H803 WiFi](https://github.com/srg74/WLED/wiki/H803WiFi) | ESP8266 | ESP8266EX-basierter Controller mit Pegelumsetzer im Inneren. Daten-Pin GPIO1 Takt-Pin GPIO14. Getestet mit WS2813 Strip und WLED v0.9.1 Build 2003262.
[D1 mini-style ESP32](https://acrobotic.com/products/acr-00024) | ESP32 | Ein schönes kompaktes ESP32-Entwicklungsboard. D1 mini kompatibles Layout.
[ESP32 DevKitC v4](https://www.digikey.com/product-detail/en/espressif-systems/ESP32-DEVKITC-32D/1965-1000-ND/9356990) | ESP32 | Das Original ESP32 Development Board made by Espressif Systems.
NodeMCU-32s | ESP32 | Das am häufigsten verwendete ESP32-Entwicklungsboard. Funktioniert gut, je nach Karte müssen Sie möglicherweise die "Boot" -Taste drücken, während USB blinkt.
[Luminxa v2.2.2](https://luminxa.com/product/luminxa-2-2-2/) | ESP32 | ESP32 Basisplatine mit 12 integrierten WS2812-LEDs (6 auf jeder Seite) + Gyro-Sensor 
[Merkury MI-BW210-999W](https://www.walmart.com/ip/Merkury-Innovations-A21-Smart-Light-Bulb-75W-Color-LED-2-Pack/669037420) | ESP8285 | Tuya Style WiFi LED, Warmweiß + RGB analoge PWM LEDs. Ich kann nicht bestätigen, dass alle eine analoge PWM-Steuerung verwenden, aber die beiden, die ich gekauft habe, haben dies getan. Es wird berichtet, dass einige ähnliche Lampen den inkompatiblen SM16716-Chip verwenden. Mit Tuya-Convert und einem benutzerdefinierten Wled-Build mit der folgenden analogen Pinbelegung konnte das Flash-System ausgeführt werden: B: 4, G: 5, R: 13, W: 14. Extras deaktiviert, um OTA zu ermöglichen, OTA nur die Möglichkeit gibt es zu flashen, Programmier-Header sind intern nicht verfügbar.  
[Adafruit Feather Huzzah](https://learn.adafruit.com/adafruit-feather-huzzah-esp8266) | ESP8266 | Allzweck-ESP8266-Karte mit USB, Batterieanschluss usw.
[SP501e](https://www.amazon.com/RGBZONE-Controller-Compatible-Addressable-WS2812bB/dp/B07S3Z8GSH) | ESP8285 | 8285-basierter 1M-Controller, der sowohl adressierbare als auch PWM-basierte RGBWW-LED-Streifen unterstützt. 5-24 V DC-Eingang, 55 mm x 26 mm, erhältlich unter BTF-Lighting, RGBZone usw. Alle Anbieter geben "Fairynest" als unterstützende mobile Anwendung an. Das Board ist mit 'SP5XXe', aber ohne weitere Markierungen siebgedruckt. RS232-Pads sind auf der Rückseite der Platine freigelegt, wobei GND und GPIO0 direkt nebeneinander liegen und der Flash-Zugriff daher recht einfach ist. GPIO 0 muss beim Booten und während des gesamten Flash-Vorgangs auf GND gezogen werden. E/A-Konfiguration: LEDPIN ist 'GPIO03' für Adressierbar. PWM-Pinbelegung für RGBWW (UNTESTED): CW: 14, WW: 12, B: 13, R: 02 und G: GPIO04. Über PlatformIO, ESPHome und Tasmotizer geflasht. OTA-Updates ungetestet. Bilder von Board hier: https://github.com/Operation760/SP501e-RGB-LED-Controller-/blob/master/SP501e_top_bottom_traced.jpg
[SP511e](https://wled.shop/produkt/sp511e-wifi-musik-led-controller/) | ESP8285 | Ähnlich wie der SP501e kann hier WLED geflasht werden. [Anleitung](https://github.com/scottrbailey/WLED-Utils/blob/gh-pages/sp511e_wled.md ) Mit 2mb Speicher, funktionieren hier auch OTA Updates. Für den SP511e gibt es eine [angepasste Soundreaktive Version](https://github.com/scottrbailey/WLED-Utils/tree/gh-pages/firmware) (damit verschwinden die Fehlermeldungen und die Settings werden gespeichert) Damit die Fernbedienung funktioniert, muss noch die [38-key_ir.json](https://kno.wled.ge/interfaces/json-ir/38-key_ir.json) hochgeladen werden.
## Nützliche Boards und Addons

Name | Beschreibung
|---|---|
[Einfaches WLED Controller](https://github.com/wladwnt/wled) | Sehr einfaches WLED Controller Board zum Selberlöten, nur notwendigen Komponenten, Option für 5V/12V LEDs. Einfach zum Löten (keine SMD Bauteile). Viele erklärende Bidler.
[QuinLED Dig-Uno](https://quinled.info/2018/09/15/quinled-dig-uno/) | DIY Board für digitales LED-Betrieb. Integrierter Pegelumsetzer, Temperatursensoroption, 12-V-Kompatibilität, Pull-Up / Down-GPIO und Sicherheitsfunktionen. Funktioniert mit Wemos D1 Mini und ESP32-Karten im D1-Stil.
[WLED Wemos shield](https://github.com/srg74/WLED-wemos-shield) | DIY Board 100% kompatibel mit WLED Projekt. Integrierter Pegelumsetzer, Sicherung für LED-Streifen, rücksetzbare Sicherung für Entwicklungsplatine, freiliegende I2C-Schnittstelle für Anzeige oder Sensoren, Relais für Energieeinsparung und Temperatursensor. Funktioniert mit Wemos D1 Mini und ESP32-Karten im D1-Stil.
[WLED wasserdichter Controller mit externer Antenne](https://github.com/srg74/Controller-for-WLED-firmware) | DIY-Board für den dauerhaften Einsatz im Freien und für eine Wi-Fi-Verbindung mit größerer Reichweite. Keine SMD-Komponenten bedeuten für Heimwerker ein einfacheres Löten. 100% kompatibel mit WLED-Projekt. Pegelumsetzer, Sicherung für LED-Streifen, rücksetzbare Sicherung für Wi-Fi-Modul, freiliegende I2C-Schnittstelle für Anzeige oder Sensoren, Relais für Energieeinsparung und Temperatursensor. Aufbauend auf dem ESP-07S-Modul.
[Wemos D1 mini Level Shifter Shield](https://www.tindie.com/products/jasoncoon/wemos-d1-mini-esp8266-level-shifter-mini-shield/) | Ein Level Shifter Shield (74HCT125) - by Evil Genius Labs LLC.

## Levelshifter

Name | Description
|---|---|
SN74AHCT125N | Aircoookies empfohlener Levelshifter. Wird auf dem QuinLed Dig-Uno und verwendet <a href="https://github.com/srg74/WLED-wemos-shield">WLED Wemos shield</a>.
SN74HCT125N | Langsamere, billigere Version. Funktioniert genauso gut für WS2812, wird jedoch für APA102 nicht empfohlen.
TXS0102 | Ein bidirektionaler Levelshifter, der gut mit WLED zusammenarbeitet.

## USB/TTL Adapter

Name | Description
|---|---|
[CH340](https://www.aliexpress.com/item/32761423124.html) | CH340-Modul anstelle von CP2102, PL2303 oder FTDI / FTDT. Der CH340 kann je nach Kartentyp mehr Strom liefern, der während des Flash-Vorgangs benötigt wird. Das Timing ist auch viel stabiler. **Für Karten mit integriertem USB / TTL-Adapter wird dies NICHT benötigt**
[CH340](https://wled.shop/produkt/ch340g-ttl-konverter-adapter/) | Lieferung aus DE, wenns mal schnell gehen muss.
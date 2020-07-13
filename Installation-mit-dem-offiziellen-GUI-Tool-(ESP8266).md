## 1. Herunterladen der Firmware-Bin-Datei
Sie finden vorkompilierte .bin-Dateien auf der [Release Seite](https://github.com/Aircoookie/WLED/releases). Stellen Sie sicher, dass Sie die neueste Version herunterladen. Diese Datei sieht ungefähr so ​​aus:

`WLED_[...]_ESP[...].bin`

Wenn Sie nicht sicher sind, welche Binärdatei Sie verwenden sollen, sehen Sie sich diese Seite an:
[What binary should I use?](https://github.com/Aircoookie/WLED/wiki/Install-WLED-binary#what-binary-should-i-use)

## 2. Herunterladen der Flash-Download-Tools
Espressif hat ein offizielles GUI-Tool für Windows.
Es hat viele Optionen und kann für den ESP8266 und den ESP32 verwendet werden.
Sie finden es auf der Download-Seite von Espressif hier: https://www.espressif.com/en/support/download/other-tools<br>(Wenn sich der Link geändert hat, suchen Sie einfach nach dem Flash-Download-Tool`)

<img src="https://github.com/WoodyLetsCode/ESP-RGB-Controller/raw/master/images/ESP%20Flash%20Download%20Tools.png">

Entpacken Sie die Datei nach dem Herunterladen und starten Sie "flash_download_tools_v3.6.8.exe".

## 3. Flashen der Firmware-Bin-Dateien
<img src="https://github.com/WoodyLetsCode/ESP-RGB-Controller/raw/master/images/ESP8266%20DownloadTool.png" height="400px" align="right"><img src="https://github.com/WoodyLetsCode/ESP-RGB-Controller/raw/master/images/ESP-RGB-DownloadTool_Dev.png" height="150px" align="right">Nach dem Start `flash_download_tools_v[...].exe` Es sollten zwei kleine Fenster auftauchen. Klicken Sie nun einfach auf die Schaltflächen "Developer Mode" und "ESP8266 DownloadTool".
Jetzt öffnet sich ein neues Fenster. 
- Wählen Sie im Abschnitt SPIDownload die Option `WLED_[...]_ESP[...].bin` Datei durch Klicken auf die erste `...` button
- Geben Sie im Textfeld neben dem Zeichen "@" diese Adresse ein: `0x0`
- Dann stellen Sie sicher, dass die Datei aktiviert ist (klicken Sie auf das Kontrollkästchen)
- **Klicken Sie auf `Default` button**
- Stellen Sie die SPI-Geschwindigkeit auf `80Mhz` ein
- Stellen Sie die Flash Größe auf `32Mbit` ein
- Wählen Sie den COM-Port Ihres ESP (eventuell ist es nicht **nicht** `COM1`)
- BAUD kann auf eingestellt werden `921600`
- Stellen Sie sicher, dass alles wie auf den beiden Bildern unten aussieht
<br><img src="https://i.ibb.co/1qk16XL/esptool.png" width="33%">
- _(optional)_ auf **ERASE** klicken um den gesamten Flash-Chip zu löschen
- klicke auf `START`

Jetzt wird die Firmware auf das ESP geflasht. Wenn das Flashen der Firmware erfolgreich war, sehen Sie Folgendes: <img src="https://github.com/WoodyLetsCode/ESP-RGB-Controller/raw/master/images/ESP8266%20DownloadTool_finish.png" width="50px">. Starten Sie zum Schluss Ihr Board neu.

**Nächste Schritte:** [Quick start guide](https://github.com/Aircoookie/WLED/wiki#quick-start-guide)

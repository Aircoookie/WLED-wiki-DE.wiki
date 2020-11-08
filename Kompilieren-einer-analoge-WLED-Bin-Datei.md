Viele Leute fragen, wie sie ihre eigene WLED .bin-Datei kompilieren können, sei es für einen benutzerdefinierten Pin oder analoge LEDs. In dieser Bildanleitung wird gezeigt, wie das geht.

Laden Sie zunächst den neuesten Quellcode von https://github.com/Aircoookie/WLED im Dropdown-Menü `Code` herunter.

![](https://i.ibb.co/2hnGhyb/Screen-Shot-2020-11-03-at-5-25-18-PM.png)

Laden Sie dann VSCode herunter, installieren Sie es und öffnen Sie es (https://code.visualstudio.com/download). Installieren Sie die PlatformIO IDE-Erweiterung über das Menü VSCode-Einstellungen> Erweiterungen.

![](https://i.ibb.co/SNv8TtH/Screen-Shot-2020-11-03-at-6-27-58-PM.png)

Starten Sie nach der Installation von PlatformIO IDE VSCode neu und öffnen Sie den entpackten WLED-Quellcodeordner.

![](https://i.ibb.co/pXs1G0j/Screen-Shot-2020-11-03-at-5-27-03-PM.png)
![](https://i.ibb.co/10ykGxk/Screen-Shot-2020-11-03-at-5-27-17-PM.png)

Jetzt müssen Sie herausfinden, welche GPIO-Pins zu welcher Farbe gehören, und diese Anpassungen in Ihrem Code vornehmen.

* PWM1 - Red
* PWM2 - Blue
* PWM3 - Green
* PWM4 - White1
* PWM5 - White2

Der beste Ort, um Ihre Pins zu finden, ist das Tasmota Device Repo. https://templates.blakadder.com


![](https://i.ibb.co/51k3ck2/Screen-Shot-2020-11-03-at-7-43-25-PM.png)

Oben sehen Sie, welcher GPIO-Pin zu jedem PWM-Kanal gehört.

Fügen Sie diese Informationen in die Datei `NpbWrapper.h` in den VSCode ein.

![](https://i.ibb.co/tpHgGRx/Screen-Shot-2020-11-03-at-5-30-36-PM.png)

Jetzt können Sie Ihre Build-Flags in der `platformio.ini` anpassen, wenn Sie bestimmte Dinge deaktivieren möchten.

![](https://i.ibb.co/wQKNcwk/Screen-Shot-2020-11-03-at-5-32-20-PM.png)

Klicken Sie nun auf das PlatformIO-Logo in der linken Leiste und suchen Sie nach `env: esp8285_4CH_MagicHome`. Klicken Sie dann auf `Allgemein"> "Erstellen`

![](https://i.ibb.co/rbB9vLy/Screen-Shot-2020-11-03-at-5-32-57-PM.png)
![](https://i.ibb.co/30sRrDM/Screen-Shot-2020-11-03-at-5-33-25-PM.png)

Es wird wahrscheinlich beim ersten Mal scheitern. Klicken Sie einfach erneut auf Erstellen.

![](https://i.ibb.co/WGPcNnn/Screen-Shot-2020-11-03-at-5-35-28-PM.png)

Es könnte wieder fehlschlagen. Zum dritten Mal ein Zauber.

![](https://i.ibb.co/727JZKx/Screen-Shot-2020-11-03-at-5-35-48-PM.png)

Na, bitte!

![](https://i.ibb.co/QdW361W/Screen-Shot-2020-11-03-at-5-36-18-PM.png)

Die .bin-Datei befindet sich in einem versteckten Ordner namens ".pio" in Ihrem WLED-Ordner. Da es sich in einem versteckten Ordner befindet, müssen Sie es herausziehen, um es zu verwenden.

Sie müssen nur noch diese .bin-Datei auf Ihren esp-Chip flashen und dann mit WLAN verbinden.

Hier ist ein gutes Video-Tutorial zum Flashen eines MagicHome-Controllers wie dem oben abgebildeten. https://www.youtube.com/watch?v=qgBAU39v07k

Sie müssen stattdessen nur die `firmware.bin` verwenden.

![](https://i.ibb.co/bdj0WNb/Screen-Shot-2020-11-03-at-5-38-43-PM.png)

Ich bevorzuge ESPHome-Flasher, nur weil ich damit das meiste Glück hatte. https://github.com/esphome/esphome-flasher/releases

## Installation

<details>
<summary>Welche Binärdatei soll ich verwenden?</summary>

Bitte beachten Sie [diese Seite](https://github.com/Aircoookie/WLED-wiki-DE/wiki/WLED-Binary-installieren).</details>

<details>
<summary>Ich habe eine bin geflasht, aber ich bekomme überhaupt keine Antwort</summary>

Einige Benutzer berichten, dass das erste Löschen des Flash (ja, sogar auf einem neuen Gerät) manchmal hilfreich ist.</details>

## Verbindungsprobleme

<details>
<summary>Ich habe meine WiFi-Anmeldeinformationen eingegeben und neu gestartet, kann aber jetzt keine Verbindung zum Modul herstellen!</summary>

Wenn Sie keine statische IP eingegeben haben, erhält das Modul automatisch eine dynamische IP vom Router.
Sie können in der Routerkonfiguration oder auf der Einstellungsseite überprüfen, ob der Access Point noch aktiviert ist.
Eine einfachere Möglichkeit ist die Verwendung der WLED-Android-App mit automatischer Erkennung!
</details>
   
<details>
<summary>Das Modul war einmal verbunden, aber ich kann es nicht mehr erreichen.</summary>

Stellen Sie zunächst sicher, dass Sie das verbundene WLAN selbst erreichen können (mit einem anderen Gerät).
Überprüfen Sie, ob Sie eine Verbindung zum Access Point herstellen können, und fahren Sie mit ** 4.3.2.1 / reset ** fort.
Andernfalls schalten Sie das Modul manuell aus und wieder ein.
</details>

<details>
<summary>Die Adresse wled-xxx.local (mDNS) funktioniert nicht.</summary>

Dies funktioniert nur mit sofort einsatzbereiten Apple-Geräten. Sie können Bonjour installieren, damit es unter Windows funktioniert.
Für Android gibt es keine bequeme Möglichkeit, dies zu erreichen, obwohl Sie Apps wie "Bonjour-Suche" verwenden können, um die IP zu finden.
Ich empfehle Ihnen dringend, die WLED-App zu installieren, die die automatische Erkennung vereinfacht!
</details>
   
<details>
<summary>Ist es sicher, eine Portweiterleitung zum öffentlichen Internet durchzuführen, um die Lichter von überall aus zu steuern?</summary>

Siehe Seite [this] (https://github.com/Aircoookie/WLED-wiki-DE/wiki/Sicherheit).
</details>
   
<details>
<summary>Mein Gerät reagiert nicht oder Animationen verzögern sich!</summary>

Sie verwenden wahrscheinlich zu viele Synchronisierungsschnittstellen. Bitte aktivieren Sie jeweils nur eine der Farben Hue Sync, MQTT oder Blynk.
Verwenden Sie für eine optimale Leistung zwei Geräte und synchronisieren Sie sie über den UDP-Notifier.
Möglicherweise verwenden Sie auch sehr viele LEDs. 750 ist das empfohlene Maximum.
</details>
   
<details>
<summary>Ich habe einen Bootloop! (LEDs leuchten alle ~ 5 Sekunden auf)</summary>

Bitte öffnen Sie ein Problem oder senden Sie mir eine Nachricht auf Discord, um Ihr Problem zu beheben. In den meisten Fällen wird das Problem durch Löschen des Flashs (Arduino IDE-Kompilierungseinstellung: Flash löschen -> Alle Flash-Inhalte) behoben. Leider werden auch alle Ihre Einstellungen und Voreinstellungen zurückgesetzt. Sie können auch versuchen, das Problem durch Verwendung eines anderen ESP zu beheben. Wenn Sie mit lwip Version 2 kompiliert haben, versuchen Sie stattdessen Version 1.4 Höhere Bandbreite!
</details>

<details>
<summary>Immer noch Verbindungsprobleme/Verbindungsabbruch: Was kann ich noch überprüfen?</summary>

Überprüfen Sie, ob mDNS ein- oder ausgeschaltet ist, und schalten Sie es um: Macht es einen Unterschied? Gleiches gilt für 'NTP'. Gleiches gilt für 'Sync Send'. Überprüfen Sie Ihren Router: Ist Ihr 2,4 GHz auf Band 1: Wenn nicht, versuchen Sie es bitte. Wenn Sie die Möglichkeit haben, einen anderen 8266 zu testen, versuchen Sie es bitte.</details>

## LED-Probleme

<details>
<summary>Meine LEDs leuchten überhaupt nicht.</summary>

Bitte stellen Sie sicher, dass Sie den Strip an GPIO2 angeschlossen haben und ausreichend mit Strom versorgt sind.
</details>
   
<details>
<summary>Meine LEDs werden nicht so hell wie sie sollten!</summary>

Wenn der Helligkeitsregler in der Benutzeroberfläche bereits maximal ist, überprüfen Sie den automatischen Helligkeitsbegrenzer in den LED-Einstellungen.
Stellen Sie die Milliampere-Grenze leicht unter die Nennleistung Ihres Netzteils ein.
Wenn die LEDs gegen Ende des Streifens immer noch zu dunkel sind oder ihre Farbe ändern, kann es zu einem erheblichen Spannungsabfall kommen. Versuchen Sie, am Ende oder in der Mitte des Streifens 5 V mit einer geeigneten Verkabelung zu versorgen.
</details>

<details>
<summary>Wenn ich grün auswähle, werden die LEDs rot!</summary>

Abhängig von der Art der verwendeten LEDs können Rot und Grün oder andere Farben umgekehrt werden. Sie können die Reihenfolge in den LED-Einstellungen ändern.
WS2812B und die meisten verwandten Chips verwenden GRB, WS2811 verwendet in den meisten Fällen RGB.
</details>
   
<details>
<summary>Meine LEDs wirken lustig und flackern zufällig.</summary>

#### Grund 1
Wenn Sie ein externes 5-V-Netzteil für Ihre LEDs verwenden, schließen Sie bitte die GND des Netzteils, der LEDs und des ESP an.
Andernfalls können die LEDs das Datensignal vom ESP nicht lesen.

#### Grund 2
Der ESP8266 ist ein 3,3-V-Mikrocontroller, während die WS2812B-LED 5 V verwendet.
Ich persönlich bin in den meisten Fällen damit durchgekommen, aber Sie sollten technisch einen Level Shifter hinzufügen.
Eine Zeichenfolge von WS2811 funktionierte in einem Fall nicht (reines statisches Weiß).
Eine mögliche Problemumgehung besteht darin, ein einzelnes WS2812B-Pixel vor sich zu verketten und in den Einstellungen die Option "Erste LED überspringen" zu aktivieren.

#### Grund 3
Ihre Datenleitung kann nur [so lang] sein (https://youtu.be/ZFO_QOBG9Bs?t=657). Probieren Sie es mit weniger oder dickerem Kabel zwischen Ihrem Daten-Pin an Ihrem Controller und dem LED-Streifen aus oder fügen Sie (siehe Video) einen Spannungsverstärker hinzu (der sogar eine Länge von 40 m Datenkabel ermöglichen kann ;-)).

#### Grund 4
Wenn sie nicht flackern, sondern lustige Farben anzeigen, versuchen Sie, in den LED-Einstellungen zwischen den RGB / RGBW-Modi zu wechseln.
</details>
   
<details>
<summary>Nicht alle meine LEDs leuchten auf.</summary>

#### Grund 1
Standardmäßig ist die LED-Anzahl auf 30 eingestellt.
Wenn Sie mehr haben und diese mit Strom versorgen können, gehen Sie zu den LED-Einstellungen und erhöhen Sie die LED-Anzahl!
Bitte geben Sie auch die Milliampere-Leistung Ihres 5-V-Netzteils für eine optimale Helligkeit in das Feld darunter ein.
Erhöhen Sie die mA-Zahl nicht, wenn Sie LEDs direkt über den 5-V-Pin des ESP mit Strom versorgen!

WLED unterstützt derzeit bis zu 1500 einzelne LEDs (empfohlen werden maximal 750 LEDs).

#### Grund 2
Eine LED in Ihrer Kette ist möglicherweise defekt. Versuchen Sie es mit einem anderen Streifen oder entfernen Sie die erste LED, die nicht aufleuchtet. Stellen Sie sicher, dass Sie sich im Solid-Effekt-Modus befinden und die LED-Anzahl zuerst hoch genug eingestellt ist!
</details>
   
<details>
<summary>Wie schalte ich die hellblaue Onboard-LED aus?</summary>

Diese LED kann sehr ablenkend sein. Leider kann es nicht einfach deaktiviert werden, da es den gpio2 / D4-Pin mit dem LED-Ausgang teilt. Derzeit gibt es 3 Problemumgehungen:
- Decken Sie die LED ab
- Entfernen Sie die LED dauerhaft (Entlöten oder Druck ausüben, z. B. mit einem Schlitzschraubendreher).
- Verwenden Sie eine andere LEDPIN, obwohl die Standardeinstellung für einen stabilen Betrieb empfohlen wird
</details>

<details>
<summary>Warum ist gpio2/D4 der Standard-LED-Pin??</summary>

Obwohl die Pins D1 und D2 normalerweise als die besten GPIO-Pins für ein ESP8266-Projekt angesehen werden, ist D4 in WLED die Standardeinstellung, obwohl es zwei große und einen kleinen Nachteil gibt. Die Hauptnachteile sind die permanent leuchtenden blauen Onboard-LEDs und die Tatsache, dass der Pin-Pegel beim Einschalten hoch sein muss (Pullup), sonst startet der Controller nicht. Ein kleiner Nachteil ist, dass der "Serial1" -Bus nicht verwendet werden kann, dies ist jedoch in den meisten Fällen irrelevant, da der USB/Seriell-Wandler an die andere "Serial" -Schnittstelle angeschlossen ist. Der Grund für die Verwendung dieses Pins liegt in der Verwendung von UART-Hardwaretreibern, die die Stabilität erhöhen und den CPU-Overhead verringern, insbesondere bei größeren Pixelmengen.
</details>
   
## Allgemeine Fragen

<details>
<summary>Was bedeutet der Name WLED?</summary>

WiFi Lichteffekt-Treiber. Es hat auch LED im Namen und ähnelt dem offiziellen Begriff für WiFi, WLAN!
</details>

<details>
<summary>Welche LED-Streifenhardware wird von WLED unterstützt?</summary>

Die kompatiblen Chipsätze für die Farbcodierung sind

- 1 Stift:

  - WS2812B (5 V)
  - WS2811 (12 V Stromversorgung, mit 5 V Signal)
  - WS2813 (WS2812 mit redundanten Daten auf 2 Drähten DI und BI, um einem LED-Ausfall zu widerstehen)
  - WS2815 (wie WS2813, jedoch 12 V), 5 V-Signal an BI senden.
      - BTF2815 (billiger 12V)
  - SK6813 (redundant wie WS2813)
  - SK6812 (kann bis zu 4 Farben unterstützen, üblicherweise GRBW)
      - SK6805 (3 Farben)

- 2 Pins (Clock CI und Data DI) Chips:

  - APA102
  - SK9822
  - WS2801 (verwendet gpio0 und 2)
  - LPD8806

Neben den ** digital adressierbaren ** LED-Streifen werden auch die guten alten ** analogen ** LED-Streifen unterstützt:
- 4 Pins: RGB
- 5 Pins: RGBW / RGBWW / RGBCW / RGBNW (RGB + ein weißer Kanal)
- 6 Pins: RGBCT (RGB + 2 weiße Kanäle)
</details>

## Meine Frage oder Lösung befindet sich nicht auf dieser Seite

<details>
<summary>Vielleicht schauen Sie sich das Forum an?</summary>

Sie können [das WLED Discord-Forum] (https://wled.discourse.group) auschecken und verwenden.
</details>

<details>
<summary>Durchsuchen Sie die Probleme</summary>

Vielleicht hat bereits jemand Ihr Problem gemeldet, daher wäre jeder, der Support leistet, dankbar, wenn Sie sich etwas Zeit nehmen, um [die vorhandenen Probleme zu durchsuchen] (https://github.com/Aircoookie/WLED/issues).
</details>

<details>
<summary>Wenn ich ein neues Problem melde, was muss ich dann teilen?</summary>

Wenn Sie ein Ticket erstellen, teilen Sie bitte:

- Ihre Geräte
 - exakter Controller, möglicherweise ein Link zu dem Shop, in dem Sie ihn gekauft haben
 - LED-Streifentyp
 - Anzahl der LEDs
 - Spezifikationen Ihres Netzteils
- wie Sie alle Komponenten verkabelt haben (ein Diagramm und / oder Bild hilft oft)
- die BIN-Datei, die Sie flashen wollten (Version und Dateiname)
- Mit welcher Software, Befehl und Konfiguration haben Sie versucht, Mode zu machen
- ob Sie den Schnellstart- und Kompilierungseinstellungen unter https://github.com/Aircoookie/WLED-wiki-DE/wiki gefolgt sind?
- ob es jemals funktioniert hat
- wenn es ohne angeschlossene LEDs funktioniert (zum Beispiel der Controller, der gerade über USB an Ihren PC angeschlossen wurde)
- ob Sie DHCP oder statische IP verwenden / versuchen
- ob Sie versucht haben, einen mobilen Hotspot anstelle Ihres WLAN-AP zu verwenden
</details>

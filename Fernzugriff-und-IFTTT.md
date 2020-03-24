WLED ist eine Open-Source-DIY-Software. Dies bedeutet, dass alle Dienste lokal auf Ihrem ESP8266 gehostet werden.
Aus diesem Grund können Sie Ihre Beleuchtung nur von Ihrem lokalen (Heim-) Netzwerk aus steuern.

Wenn Sie WLED von überall (dem öffentlichen Internet) aus steuern müssen, können Sie dies auf verschiedene Arten tun, wobei einige zusätzliche Hardware erfordern:

### 1. Verwenden Sie Blynk

Ab Version 0.7.1 unterstützt WLED die kostenlose IoT-Cloud Blynk! Siehe [Dies] (https://github.com/Aircoookie/WLED-wiki-DE/wiki/Blynk/) für Details! Es hat eine schöne App, mit der Sie die Lichter von überall aus steuern können!

### 2. Verwenden Sie ein Amazon Echo-Gerät
Wenn Sie Ihr Alexa-Gerät für die Steuerung von WLED eingerichtet haben, können Sie einfach die Alexa-App oder ein anderes mit Ihrem Konto verknüpftes Echo-Gerät verwenden, um Ihre Lichter zu steuern (nur Ein / Aus und Helligkeit).

### 3. Erstellen Sie eine Portweiterleitung
** Warnung: Es wird eine unsichere HTTP-Verbindung verwendet. Bitte bearbeiten Sie KEINE vertraulichen Informationen wie die WLAN-Einstellungen, wenn Sie über die Portweiterleitung verbunden sind! **
Diese Methode bietet mehr Flexibilität, ist aber auch aufwändiger.
** Beachten Sie, dass dadurch jeder mit Ihrer IP-Adresse Zugriff auf Ihren ESP8266 hat! **
Das Einrichten eines [OTA-Sperrkennworts] (https://github.com/Aircoookie/WLED/wiki/Security) ist ein Muss, um zu verhindern, dass Angreifer Ihre WiFi-Anmeldeinformationen erwerben!

Um WLED für das Internet verfügbar zu machen, erstellen Sie in Ihrer Routerkonfiguration eine Portweiterleitung für die IP Ihres ESP.
Wenn sich Ihre öffentliche IP-Adresse stark ändert, stellen Sie sicher, dass Sie auch einen dynamischen DNS-Dienst verwenden, damit Ihre Anzeigen immer zugänglich sind.
_Sichern Sie sich, was dies bedeutet oder wie es geht? Google für "[Ihr Routermodell] Portweiterleitung"! _

Darüber hinaus eröffnet dies viele neue Möglichkeiten für die Automatisierung! Sie können einen Dienst wie [IFTTT] (https://ifttt.com/) Webhooks verwenden, um automatisierte WLED-API-Aufrufe zu senden, die alles tun können, vom Einschalten des Lichts zu einer festgelegten Zeit bis zum Ändern der Farbe, wenn Sie eine neue E-Mail erhalten!

### 4. Verwenden Sie die Farbsynchronisation

Wenn Sie über ein Philips-Hue-Setup verfügen und WLED damit synchronisieren, können Sie Ihre WLED-Lichter so steuern, dass Sie Ihre Hue Lampen steuern können (Hue-App, Alexa (einschließlich Farben), jeder andere Dienst, der die Philips-Hue-API verwendet).

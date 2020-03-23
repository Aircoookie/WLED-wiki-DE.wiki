Es ist möglich, WLED mit Hausautomationssystemen und anderer Software von Drittanbietern zu verbinden.
Sie können jede von WLED bereitgestellte API verwenden (JSON, HTTP, UDP, MQTT). JSON wird bevorzugt. Diese Seite ist für Beispielcode gedacht und konfiguriert andere zur Steuerung von WLED über verschiedene Software von Drittanbietern:

[HomeAssistant- und NodeRED-Flows] (https://github.com/Snipercaine/WLED-HomeAssistant)

## Domoticz:
Bitte sehen Sie https://github.com/frustreermeneer/domoticz-wled-plugin!

## Openhab:
Die Verbindung wird über MQTT Broker & Openhab MQTT Binding (1.x) hergestellt.

Details finden Sie in
https://community.openhab.org/t/wled-please-make-this-work-in-openhab/82783/7?u=sujitrp
und Konfigurationsdateien unter https://github.com/sujitrp/OPenHab-WLED-configuration-

## Indigo Domotics:
Bitte sehen Sie https://www.indigodomo.com/pluginstore/214/!

## Heimassistent

### Native Integration verwenden:

WLED kann mithilfe der Integrationen im Home Assistant-Frontend konfiguriert werden.

Menü: ** Konfiguration ** -> ** Integrationen **.

In den meisten Fällen werden die WLED-Geräte vom Home Assistant automatisch erkannt. Diese automatisch erkannten WLED-Geräte werden auf der Integrationsseite aufgelistet.

Wenn das WLED-Gerät aus irgendeinem Grund (z. B. aufgrund mangelnder mDNS-Unterstützung in Ihrem Netzwerk) nicht erkannt wird, kann es manuell hinzugefügt werden.

Klicken Sie auf das Pluszeichen, um eine Integration hinzuzufügen, und klicken Sie auf ** WLED **. Nach Abschluss des Konfigurationsablaufs wird die WLED
Integration verfügbar sein.

### MQTT verwenden

Alternativ kann MQTT verwendet werden (nicht empfohlen).
Die automatische Erkennung wird seit Version 0.9 von WLED nicht mehr unterstützt.
Falls Sie das Gerät manuell konfigurieren möchten:


```
light:
  - platform: mqtt
    name: "Kitchen Floor Lights"
    command_topic: "wled/all"
    brightness_command_topic: "wled/all"
    rgb_command_topic: "wled/all/col"
    rgb_command_template: "{{ '#%02x%02x%02x' | format(red, green, blue)}}"
    effect_command_topic : "wled/all/api"
    effect_list:
    - "FX=0"
    - "FX=1"
    - "FX=2"
    - "FX=3"
    - "FX=4"
    - "FX=5"
    - "FX=6"
    - "FX=7"
    - "FX=8"
    - "FX=9"
    - "FX=10"
    - "FX=11"
    - "FX=12"
    - "FX=13"
    - "FX=14"
    - "FX=15"
    - "FX=16"
    - "FX=17"
    - "FX=18"
    - "FX=19"
    - "FX=20"
    - "FX=21"
    - "FX=22"
    - "FX=23"
    - "FX=24"
    - "FX=25"
    - "FX=26"
    - "FX=27"
    - "FX=28"
    - "FX=29"
    - "FX=30"
    - "FX=31"
    - "FX=32"
    - "FX=33"
    - "FX=34"
    - "FX=35"
    - "FX=36"
    - "FX=37"
    - "FX=38"
    - "FX=39"
    - "FX=40"
```
by @acid2000

Config json, das per Autodiscovery gesendet wird:
```json
{
	"name": "WLED Light",
	"stat_t": "wled/840d8e989815/c",
	"cmd_t": "wled/840d8e989815",
	"rgb_stat_t": "wled/840d8e989815/c",
	"rgb_cmd_t": "wled/840d8e989815/col",
	"bri_cmd_t": "wled/840d8e989815",
	"bri_stat_t": "wled/840d8e989815/g",
	"fx_cmd_t": "wled/840d8e989815/api",
	"fx_stat_t": "wled/840d8e989815/api",
	"bri_val_tpl": "{{value}}",
	"rgb_cmd_tpl": "{{'#%02x%02x%02x' | format(red, green, blue)}}",
	"rgb_val_tpl": "{{value[1:3]|int(base=16)}},{{value[3:5]|int(base=16)}},{{value[5:7]|int(base=16)}}",
	"qos": 0,
	"opt": true,
	"pl_on": "ON",
	"pl_off": "OFF",
	"fx_val_tpl": "{{value}}",
	"fx_list": [
		"[FX=00] Solid", "[FX=01] Blink", "[FX=02] Breathe", "[FX=03] Wipe", "[FX=04] Wipe Random", 
		"[FX=05] Random Colors", "[FX=06] Sweep", "[FX=07] Dynamic", "[FX=08] Colorloop", 
		"[FX=09] Rainbow", "[FX=10] Scan", "[FX=11] Dual Scan", "[FX=12] Fade", "[FX=13] Chase", 
		"[FX=14] Chase Rainbow", "[FX=15] Running", "[FX=16] Saw", "[FX=17] Twinkle", "[FX=18] Dissolve",
		"[FX=19] Dissolve Rnd", "[FX=20] Sparkle", "[FX=21] Dark Sparkle", "[FX=22] Sparkle+", 
		"[FX=23] Strobe", "[FX=24] Strobe Rainbow", "[FX=25] Mega Strobe", "[FX=26] Blink Rainbow", 
		"[FX=27] Android", "[FX=28] Chase", "[FX=29] Chase Random", "[FX=30] Chase Rainbow", 
		"[FX=31] Chase Flash", "[FX=32] Chase Flash Rnd", "[FX=33] Rainbow Runner", "[FX=34] Colorful", 
		"[FX=35] Traffic Light", "[FX=36] Sweep Random", "[FX=37] Running 2", "[FX=38] Red & Blue", 
		"[FX=39] Stream", "[FX=40] Scanner", "[FX=41] Lighthouse", "[FX=42] Fireworks", "[FX=43] Rain", 
		"[FX=44] Merry Christmas", "[FX=45] Fire Flicker", "[FX=46] Gradient", "[FX=47] Loading", 
		"[FX=48] In Out", "[FX=49] In In", "[FX=50] Out Out", "[FX=51] Out In", "[FX=52] Circus", 
		"[FX=53] Halloween", "[FX=54] Tri Chase", "[FX=55] Tri Wipe", "[FX=56] Tri Fade", 
		"[FX=57] Lightning", "[FX=58] ICU", "[FX=59] Multi Comet", "[FX=60] Dual Scanner", 
		"[FX=61] Stream 2", "[FX=62] Oscillate", "[FX=63] Pride 2015", "[FX=64] Juggle", 
		"[FX=65] Palette", "[FX=66] Fire 2012", "[FX=67] Colorwaves", "[FX=68] BPM", 
		"[FX=69] Fill Noise", "[FX=70] Noise 1", "[FX=71] Noise 2", "[FX=72] Noise 3", "[FX=73] Noise 4",
		"[FX=74] Colortwinkle", "[FX=75] Lake", "[FX=76] Meteor", "[FX=77] Smooth Meteor", 
		"[FX=78] Railway", "[FX=79] Ripple"
	]
}
```


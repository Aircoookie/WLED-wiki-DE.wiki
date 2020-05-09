Ab WLED 0.9.0 werden Segmente unterstützt.

Mit dieser Funktion können Sie verschiedene Zonen auf dem LED-Streifen festlegen, die jeweils einen anderen Effekt oder eine andere Farbe haben.

Ein Segment wird ausgewählt, wenn das Häkchen neben der Segmentnummer aktiviert ist. Änderungen an Farben oder Effekten gelten für alle ausgewählten Segmente. Die Farbe/Effekt, die in der Web-Benutzeroberfläche angezeigt wird, ist die des ersten ausgewählten Segments.

Es gibt ein _Hauptsegment_, standardmäßig Segment 0. Dieses Segment weist einige wichtige Unterschiede zu den übrigen Segmenten auf.
- Farbübergänge funktionieren nur im Hauptsegment
- Die Farbe des Hauptsegments wird an die HTTP- und MQTT-APIs gemeldet

Tipp: Wenn Sie Ihren Streifen in zwei Segmente teilen, das zweite umkehren und beide auswählen, können Sie sehr schöne symmetrische Effekte erzielen!

Segment 0 hat eine Start-LED von 0 und eine Stopp-LED, die der LED-Anzahl entspricht, die Sie unter Konfiguration, LED-Einstellungen definiert haben. _Die Stopp-LED ist **nicht** im Segment enthalten._ Derzeit können Sie maximal 10 Segmente erstellen. Die Voreinstellungen 1-15 verwenden standardmäßig nur Segment 0. Voreinstellung 16 ist die einzige Voreinstellung, die Einstellungen für die Segmente 1-10 speichert.

Um Segmentinformationen anzuzeigen, wählen Sie den Abwärtspfeil im Feld Segment. Um ein Segment hinzuzufügen, wählen Sie „+ Segment hinzufügen“. Geben Sie die entsprechende Start- und Stopp-LED ein. Gruppierung und Abstand steuern die Organisation der LEDs innerhalb des ausgewählten Effekts. Um die Richtung eines Effekts umzukehren, wählen Sie Richtung umkehren. Um ein Segment zu löschen, wählen Sie den Papierkorb. Um Ihre Segmenteinstellungen zu speichern, aktivieren Sie das Häkchen rechts neben den Start- und Stopp-LED-Nummern.

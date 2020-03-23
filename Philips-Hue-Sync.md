WLED kann mit Ihren Philips-Hue Lampen synchronisiert werden.

Um es zu aktivieren, gehen Sie bitte zu Synchronisierungseinstellungen und geben Sie die IP Ihrer Hue Bridge ein. Außerdem müssen Sie die numerische ID der Hue Lampe eingeben, mit der Sie synchronisieren möchten. Diese finden Sie im Abschnitt "Info" der Hue-App.

Das Abfrageintervall gibt an, wie oft WLED die Hue Bridge nach einem Lichtwechsel fragt. Niedrigere Werte bedeuten eine schnellere Reaktion von WLED auf Änderungen des Hue Lampe, verringern jedoch auch die Reaktionsfähigkeit und Stabilität von WLED und möglicherweise der Hue Bridge.
Es wird empfohlen, den Wert auf 1000-2000 ms einzustellen.

Aufgrund der Art des Farbtonprotokolls kann sich WLED nur mit einer nativen Hue Birne synchronisieren. Derzeit gibt es keine Möglichkeit, der Hue Bridge WLED hinzuzufügen und sie einzeln zu steuern, als wäre es ein natives Licht.

Erwarten Sie nicht das gleiche Maß an Stabilität, wenn diese Funktion aktiv ist. Das ESP kann sich aufgrund des erhöhten Datenverkehrs, den es verarbeiten muss, selbst zurücksetzen.

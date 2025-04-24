# Fehlerbehebungsanleitung für OVBOX-Systeme mit Raspberry Pi 4B

## Überprüfen der LEDs an deinem Raspberry Pi

1. **So findest du die LEDs:**
- Auf der Seite, wo das Netzwerkkabel angeschlossen ist, solltest du zwei LEDs sehen: eine grüne und eine orange. Diese LEDs sollten leuchten oder blinken, wenn das Gerät eingeschaltet und das Netzwerkkabel angeschlossen ist.
- Auf der gegenüberliegenden Seite des Geräts (in der Nähe des SD-Kartensteckplatzes) befindet sich eine weitere LED, die rot leuchten sollte, wenn das Gerät eingeschaltet ist. Während des Startvorgangs kann diese LED auch grün blinken.

2. **Erwartetes Verhalten:**
- Wenn alles richtig funktioniert, sollten die grünen und orangefarbenen LEDs auf der Netzwerkseite leuchten oder blinken und die rote LED auf der SD-Kartenseite während des Startvorgangs dauerhaft leuchten oder grün blinken.

3. **Mögliche Probleme erkennen:**
- **Wenn nur die rote LED (auf der SD-Kartenseite) leuchtet und nie grün blinkt, ständig blinkt oder gar nicht leuchtet:**
- Das könnte bedeuten, dass der Raspberry Pi selbst defekt ist. Das kann an Problemen wie statischer Entladung oder anderen Hardwareproblemen liegen.
- Oder die SD-Karte ist nicht richtig eingesetzt oder beschädigt.

- **Wenn die rote LED auf der SD-Kartenseite leuchtet oder unregelmäßig blinkt, aber auf der Netzwerkseite (grüne/orangefarbene LEDs) keine Aktivität zu sehen ist:**
- Das könnte bedeuten, dass das Netzwerkkabel nicht richtig angeschlossen oder an einem oder beiden Enden beschädigt ist.
- Überprüfe die Netzwerkkabelverbindungen sowohl am Raspberry Pi als auch am anderen angeschlossenen Gerät (z. B. Router oder Switch).

## Was als Nächstes zu tun ist:
- **Überprüfe die Stromversorgung:**
- Stell sicher, dass der Raspberry Pi ausreichend mit Strom versorgt wird. Ein defektes oder zu schwaches USB-Kabel kann zu unerwartetem Verhalten führen.

- **Überprüfe die SD-Karte:**
- Vergewissere dich, dass die SD-Karte vollständig in den Steckplatz eingesetzt ist. Wenn das Problem weiterhin besteht, versuch es mit einer anderen SD-Karte, um Probleme mit der aktuellen Karte auszuschließen.

- **Teste das Netzwerkkabel:**
- Probier ein anderes Netzwerkkabel aus, um zu sehen, ob das Problem damit behoben ist. Wenn das Problem weiterhin besteht, überprüfe die Verbindung am anderen Ende des Kabels (z. B. Router oder Switch).

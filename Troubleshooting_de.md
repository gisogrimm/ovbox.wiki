# Fehlerbehebungsanleitung für OVBOX-Systeme mit Raspberry Pi 4B

## Ich kann die anderen Musiker hören, aber sie können mich nicht hören.

Wenn Sie die anderen Musiker hören können, diese Sie jedoch nicht hören können, kann dies verschiedene Ursachen haben.

1. **Paketverlust:**<br/>Auf der Seite „Statistiken” wird der Paketverlust in einer Matrix angezeigt. Wenn Ihr Verlust als Sender hoch ist (rot angezeigt), könnte dies bedeuten, dass Ihre Upload-Bandbreite nicht ausreicht. Sie können Ihre Internetverbindung mit Websites wie https://meter.net/ testen. Idealerweise sollte Ihre Upload- und Download-Bandbreite deutlich über 10 MBit/s liegen.

    - Wenn Ihre Upload-Bandbreite zwischen 1 und 10 MBit/s liegt, gibt
      es Möglichkeiten, die erforderliche Bandbreite zu
      reduzieren. Sie könnten beispielsweise nur einen statt zwei
      Audiokanäle senden. Wenn mehr als ein anderer Musiker beteiligt
      ist, könnten Sie den „Peer-to-Peer”-Modus des Geräts
      deaktivieren.  
    - Wenn Sie ein mobiles Netzwerk verwenden (obwohl dies auch bei
      anderen Verbindungstechnologien auftreten kann), ist die
      Netzwerkadressübersetzung möglicherweise nicht
      symmetrisch. Durch Deaktivieren des „Peer-to-Peer”-Modus wird
      dieses Problem behoben.  
    - Wenn die Upload-Bandbreite weit über 10
      MBit/s liegt, aber dennoch Paketverluste auftreten, beschränkt
      Ihr Internetprovider möglicherweise kleine Nachrichten
      (z. B. SFR in Frankreich). Aktivieren Sie in diesem Fall
      „TCP-Tunnel zum Server verwenden” und deaktivieren Sie den
      „Peer-to-Peer”-Modus in den Experteneinstellungen.

2. **Schlechte Verstärkungseinstellungen oder deaktivierte Phantomspeisung**<br/>
Wenn Sie ein Kondensatormikrofon verwenden, müssen Sie wahrscheinlich die Phantomspeisung (+48V-Regler) aktivieren. Wenn die Verstärkung zu gering ist, erhöhen Sie sie mit den Verstärkungsreglern an Ihrem Audio-Interface, bis die Pegelanzeige während der Wiedergabe gelegentlich orange blinkt. Wenn die Pegelanzeige rot blinkt, verringern Sie die Verstärkung.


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

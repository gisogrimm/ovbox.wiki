# ORLANDOviols consort box

Dies ist die Bedienungsanleitung der ORLANDOviols Consort Box, oder kurz 'ovbox'. Für Installationsanweisungen, siehe
[Installation on the Wiki pages](https://github.com/gisogrimm/ovbox/wiki/Installation_de).

## Die box anschließen

Bevor du das Gerät einschaltest, musst du alle Komponenten
anschließen:

1. Schließe das Netzwerkkabel an. Verbinde ein Ende mit der
   Netzwerkbuchse des Raspberry Pis und das andere Ende mit einer
   LAN-Buchse deines Routers, oder mit einer anderen aktiven
   LAN-Buchse in deiner Nähe (Hinweise siehe unten).<br/>
   ![Netzwerkanschluss](con1.jpg)

2. Schließen Sie die externe Soundkarte per USB-Kabel an. Es kann jede USB-Buchse
   verwendet werden.<br/>
   ![USB-Anschluss](con2.jpg)

3. Verbinden Sie ein Mikrofon mit dem Mikrofoneingang Ihrer Soundkarte.<br/>
   ![XLR-Anschluss](con3.jpg)

4. Wenn Sie zusätzlich einen elektrischen Ausgang des Instruments verwenden (z.B.,
   E-Gambe, Bass oder Gitarre), können Sie diesen mit dem zweiten
   Eingang verbinden.<br/>
   ![instrumenteneingang](con4.jpg)

5. Schließen Sie den Kopfhörer an.<br/>
   ![Kopfhörer](con5.jpg)


## Das Gerät an- und ausschalten

Einige Soundkarten mit USB-Stromversorgung starten nicht richtig, wenn
die Phantomspeisung eingeschaltet ist, während der Raspberry Pi
startet. Schalte deswegen immer die Phantom Spannung aus, bevor du das
Gerät einschaltest. Stelle außerdem sicher, dass alle
Kabelverbindungen vor dem Einschalten hergestellt sind - die
ovbox-Software erkennt die Soundkarte nicht automatisch, wenn sie erst
nach dem Systemstart eingesteckt wird. Außerdem muss das Netzwerkkabel
angeschlossen sein, wenn das Gerät eingeschaltet wird.

Um das Gerät einzuschalten, schließe einfach das Steckernetzteil des
Raspberry Pis an die Steckdose an. Es dauert etwa eine Minute, bis die
ovbox gestartet und eine Verbindung zum ovbox-Dienst hergestellt
ist. Sobald die Soundkarte aktiviert ist (die Kontrollleuchte der
Soundkarte leuchtet) kannst Du die Phantomspeisung einschalten.

Zum Ausschalten kann einfach das Netzteil von der Steckdose getrennt
werden.


## Konfiguration der ovbox

Das Gerät kann über das Webportal
[box.orlandoviols.com](http://box.orlandoviols.com) konfiguriert
werden. Dort kannst du dich für ein Konto registrieren. Bitte beachte,
dass es sich hierbei um ein komplett nicht-kommerzielles System
handelt, ohne jegliche Garantie und Haftung.

### Connecting your device with your account

Wenn Sie Ihr Gerät zum ersten Mal starten, muss es mit Ihrem Konto
verknüpft werden. Loggen Sie sich dazu in das Webportal ein. Kurz nach
Einschalten Ihres Geräts sollte es als ein nicht beanspruchtes Gerät
('unclaimed device') aufgeführt sein.Sie können auf die Geräte-ID
(MAC-Adresse) klicken, um das Gerät für sich zu beanspruchen.

![Gerät beanspruchen](unclaimed.png)

Wenn Ihr Gerät nicht als nicht beanspruchtes Gerät angezeigt wird,
kann dies folgende Gründe haben mehrere Gründe haben. Prüfen Sie
zunächst, ob Ihr Gerät richtig mit dem Internet verbunden ist und dass
Ihr Router ausgehende Netzwerkverbindungen zulässt
(http). Möglicherweise müssen Sie Ihr Gerät neu starten und die
Webportalseite neu laden. Wenn Ihr Gerät immer noch nicht angezeigt
wird, wurde es möglicherweise von einem anderen von einem anderen
Benutzer beansprucht. In diesem Fall können Sie versuchen, es manuell
zu beanspruchen. Benutzen Sie dazu das Formular im Benutzerprofil. Sie
benötigen die MAC-Adresse Ihres Geräts Geräts. Diese Information
finden Sie möglicherweise in den Einstellungen Ihres Routers. Wenn Sie
versehentlich ein Gerät beansprucht haben, das Ihnen nicht gehört,
klicken Sie bitte klicken Sie bitte im Geräteeinstellungsdialog auf
"not my device", damit es vom vom tatsächlichen Besitzer beansprucht
werden kann.

Sobald das Gerät mit Ihrem Konto verbunden ist, finden Sie es in der
der Liste Ihrer Geräte.

Bitte beachten Sie, dass Geräte nur in den ersten 10 Minuten nach dem
Start beansprucht werden können. Sie können diese Phase reaktivieren,
indem Sie Ihren Client für mindestens 30 Sekunden ausschalten und neu
starten.

### Device settings


Nachdem Sie Ihr Gerät ausgewählt haben, können Sie die
Geräteeinstellungen ändern. Unter dem Dialog "device settings"
finden Sie fünf Abschnitte:

**general settings** - die menschenlesbare Bezeichnung Ihres Geräts
und die Soundkarten-Einstellungen. Die Gerätebezeichnung ist für
andere Benutzer sichtbar.

In den **audio settings** können Sie alle Parameter ändern, die mit
der Audio-Aufnahme und Wiedergabe zusammenhängen, z. B. Anschlüsse,
Verstärkung, Raumklang usw.

In den **network settings** finden Sie Parameter, die sich auf die
beziehen Netzwerkverbindung.

Im Bereich **device version** werden die aktuellen
Versionsinformationen Ihres Geräts angezeigt. Von hier aus kann ein
Firmware-Update gestartet werden, wenn eine neuere Version verfügbar
ist.

Schließlich kann im Abschnitt **device ownership** das Gerät einem
anderen bestehenden Besitzer zugewiesen werden, und versehentlich
beanspruchte Geräte können durch Drücken von 'nicht mein Gerät'
zurückgegeben werden.

![device settings](settings.png)

#### Audio settings

In the *input port* fields you may define to which sound card input
your microphone or instrument is connected. Typically you will have
your microphone connected to `system:capture_1` (the first hardware
input) and your electric instrument to `system:capture_2` (the second
hardware input). If you leave one of the fields empty, no connection
is made and no signal is transmitted for that channel. If both fields
are left empty, no signal is sent at all (see also section 'network
structure' below for information on the network load). To connect two
inputs, but send only one channel, you may set input port 1 to
`system:capture_[12]` (or any other regular expression for port
matching) and leave the second field empty.

The *playback gain* field controls the volume of your sound at the
others and yourself - changing this value is equivalent to changing
the input gain of your amplifier.

The *master gain* field controls the output volume, and affects only
your own device. It corresponds to turning the knob of the headphone
volume.

Please note that in general these values should be used only to
fine-tune the volume settings - always try to control the input and
output volume using your hardware knobs first.

The *ego monitor gain* field controls the level of your own channels
in your own mix. This value does not affect the mix of the others. The
'ego monitor' can also be completely deactivated.

#### Netzwerkeinstellungen

Hier können Sie die Pufferlänge einstellen, mit der Ihr
Netzwerk-Jitter kompensiert wird. Die Verzögerung im Feld
*sender jitter* ist der Wert, der beim Empfang Ihres Signals zum
Puffer aller anderen Teilnehmer addiert wird. Die Verzögerung im Feld
*receiver jitter* wird zu Ihrem Puffer addiert. Beide Werte werden in
Millisekunden angegeben. Die Gesamtverzögerung setzt sich zusammen aus
der Netzwerkverzögerung (die Hälfte der Ping-Latenz), der
Gesamtpufferlänge (Summe aus Ihrem Empfänger-Jitter und dem
Sender-Jitter der Peers) und der Hardware-Verzögerung der Soundkarten
(die Hälfte Ihrer Roundtrip-Verzögerung und die Hälfte der
Roundtrip-Verzögerung Ihrer Peers). Das Kontrollkästchen
*Peer-to-Peer*-Modus schaltet zwischen dem *Peer-to-Peer*-Modus
(direkte Verbindung zwischen Ihrem Gerät und Ihren Peers) und dem
*Server*-Modus (Verbindung über den Raumrelais-Server) um.

- Wenn Sie Aussetzer hören, Ihre Kollegen aber nicht, sollten Sie den
  Empfänger-Jitter erhöhen.

- Wenn alle Ihre Kollegen Aussetzer von Ihnen hören, aber nicht von
  den anderen, dann sollten Sie den Sender-Jitter erhöhen.


## Einen Raum auswählen

Die verfügbaren Räume werden unterhalb des Geräteauswahlschalters
aufgelistet. Um einen Raum zu betreten, klicken Sie auf 'enter'. Wenn
Sie Ihre Position in der virtuellen akustischen Wiedergabe ändern
möchten, können Sie auf den Namen eines Teilnehmers klicken, um ihn zu
tauschen. Es kann bis zu 15 Sekunden dauern, bis die im Webportal
vorgenommenen Änderungen auf Ihrem Gerät übernommen werden.

Es werden nur öffentlich zugängliche Räume oder Räume, die zu einer
Ihrer Gruppen gehören, angezeigt. Wenn Sie Eigentümer eines Raums
sind, können Sie auch die akustischen Parameter des Raums oder den
Raumnamen ändern. Einige Räume können von allen Benutzern des Raums
bearbeitet werden.

Nicht verwaltete Räume werden "'gereinigt", wenn alle Geräte in diesem
Raum eine Stunde lang inaktiv sind.

![enter a room](enterroom.png)

## Open remote mixer

Die Pegel des eigenen Instruments, der anderen Instrumente und des
Nachhalls können in einem Remote-Mixer gesteuert werden. Dieser Mixer wird
von Ihrem Raspberry Pi-Gerät bereitgestellt. Wenn sich Ihr Browser im
gleichen Netzwerk wie Ihr Gerät befindet, können Sie ihn durch Klicken
auf den Link "Open mixer" öffnen.

Bitte beachten Sie, dass die im Remote-Mixer vorgenommenen
Einstellungen nach einer Änderung der Raumauswahl, nach einer Änderung
der Netzwerk- oder Audioeinstellungen Ihres Gerätes oder des Gerätes
Ihrer Peers im Webportal oder nach einem Neustart Ihres Gerätes
verloren gehen.

Neben einem Mixer steht auf der Seite auch ein Aufnahmegerät zur
Verfügung. Aufnahmen müssen vor dem Ausschalten auf einen PC
heruntergeladen werden, da sie beim Ausschalten verloren gehen.

![remote mixer](mixerlink.png)

## Network quality

Die Audioqualität und die Latenzzeit zwischen den Peers hängt
hauptsächlich von der Qualität Ihres Internets ab. Wir empfehlen
dringend, Ihr Gerät direkt an Ihren Router anzuschließen, oder nur
über Ethernet-Technologie. WiFi-Bridges oder Powerline-Ethernet sollte
vermieden werde! Diese Technologien führen zu deutlich häufigeren
Paketverlusten, mehr Jitter und Latenzzeiten.

Als grober Anhaltspunkt sind hier Verzögerungen und Jitter, die durch
lokale Netzwerkverteilungsmethoden verursacht werden angeben (von uns
gemessen, Werte können an Ihrem Standort abweichen):


|                  | additional delay | additional jitter  |
|------------------|------------------|--------------------|
| network switch   | < 1 ms           | < 1 ms             |
| powerline eth.   | 5 ms             | 10-15 ms           |
| WiFi             | 0-5 ms           | 10-30 ms           |

## Network structure

Am ORLANDOviols Consort-Box-System sind drei Hauptkomponenten
beteiligt: Die Box (Ihr Gerät und das Ihrer Gesprächspartner), das
Webportal zur Konfiguration und Raumbuchung und der
Raumrelais-Server. Die Audioverbindung wird zwischen dem
Raumrelais-Server und Ihrem Gerät abgewickelt.

Im *Peer-to-Peer*-Modus wird der Raumrelais-Server zur Ermittlung der
IP-Adressen und Portnummern der Peers und zum Aufbau der
Peer-to-Peer-Verbindung (Mesh-Struktur) verwendet. Ihr Gerät sendet
Ihr(e) Audiosignal(e) an alle Peers. Wenn Sie zum Beispiel mit vier
Musikern spielen, sendet Ihr Gerät vier Kopien Ihres Signals. Dies
entspricht etwa 1 MBit/s pro Kanal und Peer, d. h., wenn Sie zwei
Kanäle an drei Peers senden, benötigen Sie eine Upload-Rate von
mindestens 6 MBit/s. Sie erhalten auch ein Signal von jedem Peer -
wenn zwei Peers einen Kanal senden und ein weiterer Peer zwei Kanäle
sendet, würde dies eine Downstream-Bandbreite von etwa 4 MBit/s
ergeben.

Im *Server*-Modus wird der gesamte Audioverkehr über den Server
gesendet. Auf der Empfängerseite ist die Menge des Verkehrs die
gleiche (nur dass der gesamte Verkehr vom Server und nicht von den
Peers direkt empfangen wird). Allerdings erstellt nun der Server die
Kopien für die Peers, und Ihr Gerät sendet nur eine Kopie, was in der
gleichen Situation wie oben zu 2 MBit/s Upload-Anforderungen führen
würde. Die Verzögerung könnte jedoch größer sein, da die Ping-Zeit von
Ihrem Gerät zum Server und vom Server zum Peer addiert werden
muss. Außerdem kann der Peer einen zusätzlichen Jitter einführen, der
eine größere Puffergröße erfordert. Daher sollte normalerweise der
Peer-to-Peer-Modus bevorzugt werden.

Es ist möglich, einige Geräte im Peer-to-Peer-Modus und andere im
Server-Modus innerhalb derselben Sitzung zu betreiben.

## Virtual acoustic scene

Neben der optimierten Latenz und Audiobandbreite ist ein wesentlicher
Unterschied zu Netzwerkkommunikationslösungen wie Skype, jitsi oder
zoom die räumliche Wiedergabe des Klangs: Der Klang des Ensembles wird
mit virtueller Akustik wiedergegeben. Sie und die Mitspieler sind
virtuell in einem Kreis mit einem Durchmesser von 2,4 Metern
angeordnet. Dieser Kreis von Musikern befindet sich in der Mitte des
Raumes. Frühe und späte Reflexionen werden aufgrund der
raumakustischen Eigenschaften simuliert.

----

Documentation and images [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

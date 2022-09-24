# Installationsanleitung

[english version](https://github.com/gisogrimm/ovbox/wiki/Installation)

Um die ovbox (oder den ov-client für Linux) zu nutzen, brauchst du
einen Zugang zur Webseite
[https://box.orlandoviols.com/](https://box.orlandoviols.com/). Am
besten legst du einen Account vor der Installation an, damit es später
einfacher ist, das Gerät mit dem Account zu verbinden.

Die ovbox gibt es als [hardware Lösung](https://github.com/gisogrimm/ovbox/wiki/Installation_de#vorkonfiguriertes-installations-system-f%C3%BCr-den-raspberry-pi-herunterladen) oder als Desktop-Anwendung für [Ubuntu Linux](https://github.com/gisogrimm/ovbox/wiki/Installation_de#installation-auf-ubuntu-linux) und [macOS](https://github.com/gisogrimm/ovbox/wiki/Installation_de#installation-auf-macos).


## Vorkonfiguriertes Installations-System für den Raspberry Pi herunterladen

Dies ist der einfachste Weg, eine ovbox zu installieren. Du brauchst
dazu einen Computer (egal ob Windows-PC, Apple oder Linux-Computer),
einen SD-Kartenleser und eine ovbox (also einen Raspberry Pi mit
USB-Soundkarte). Auf dem Computer musst du den Raspberry Pi imager
([https://www.raspberrypi.org/downloads/](https://www.raspberrypi.org/downloads/))
oder ein anderes Programm zum Beschreiben der SD-Karte installieren.

Lade das ovbox Installations-System auf den Computer:
[https://box.orlandoviols.com/2021-05-07-raspios-buster-armhf-lite-ovinstaller.zip](https://box.orlandoviols.com/2021-05-07-raspios-buster-armhf-lite-ovinstaller.zip) (444 MB).

Wenn du sichergehen möchtest, dass der Download richtig funktioniert
hat, kannst du die Integrität der Datei zu prüfen. Dazu musst du die
md5sum berechnen - öffne die Kommandozeile, und gebe unter Linux oder
MacOS `md5sum <datei>` ein, oder unter Windows 
`CertUtil -hashfile <datei> MD5`.  `<datei>` ist der vollständige Pfad zur
heruntergeladenen Datei. Die md5-Summe sollte diese sein:
````
b247843bf0d181bf36e9f3f815925367  2021-05-07-raspios-buster-armhf-lite-ovinstaller.zip
````

Jetzt öffne den Raspberry Pi imager, wähle das System aus, indem du
auf "CHOOSE OS" und dann "Use custom" (ganz unten in der Liste)
klickst. Wähle das vorher heruntergeladene
`2021-05-07-raspios-buster-armhf-lite-ovinstaller.zip`
aus. Anschließend muss die SD-Karte ausgewählt werden. Mit "write"
wird dann das System auf die SD-Karte geschrieben. Bitte warte, bis
der Schreibvorgang und die Überprüfung abgeschlossen sind.

![raspberry pi imager](imager_custom.png)

Nimm nun die SD-Karte aus dem Kartenleser und stecke sie in den Raspberry Pi.

Vor dem Einschalten des Raspberry Pi stelle bitte sicher, dass

- er über ein Kabel mit dem Internet verbunden ist;
- eine "class compliant" USB-Soundkarte angeschlossen ist (Class
  compliant Geräte können mit dem Standard-Treiber für USB-Soundkarten
  betrieben werden und brauchen keine speziellen Treiber);
- Kopfhörer an der Soundkarte angeschlossen sind;
- die neue SD-Karte richtig eingesteckt ist.

Jetzt kann der Raspberry Pi eingeschaltet werden. Bei diesem ersten
Mal wird einiges aus dem Netz nachinstalliert, dabei sollte man nicht
unterbrechen, da die SD-Karte Schaden nehmen kann.  Nach etwa 5-10, in
manchen Fällen auch bis zu 30 Minuten (es werden ca. 1,5 GByte Daten
aus dem Internet geladen und installiert) sollte dann eine Ansage über
die Kopfhörer hörbar sein, und ein neues Gerät sollte in der Webseite
box.orlandoviols.com angezeigt werden. Jetzt kannst du das Gerät mit
deinem Account verbinden:
[wiki](https://github.com/gisogrimm/ovbox/wiki/Home_de#konfiguration-der-ovbox).

Verbinde dein Gerät so schnell wie möglich mit deinem Account, damit
es nicht versehentlich von anderen beansprucht wird. Die Verbindung
mit dem Account ist nur nach der ersten Installation nötig.


## Installation auf Ubuntu Linux

Es gibt die "ovbox" auch für LTS-Systeme (andere Debian-basierte Systeme können auch funktionieren). Öffne ein Terminal und gebe folgende Befehle ein:

Ubuntu 20.04:

    wget -qO- http://apt.hoertech.de/openmha-packaging.pub | sudo apt-key add -
    sudo apt-add-repository 'deb [arch=amd64] http://apt.hoertech.de focal universe'

Ubuntu 18.04:

    wget -qO- http://apt.hoertech.de/openmha-packaging.pub | sudo apt-key add -
    sudo apt-add-repository 'deb [arch=amd64] http://apt.hoertech.de bionic universe'

Ubuntu 16.04:

    wget -qO- http://apt.hoertech.de/openmha-packaging.pub | sudo apt-key add -
    sudo apt-add-repository 'deb [arch=amd64] http://apt.hoertech.de xenial universe'

Debian Buster on ARM (Raspberry Pi):

    wget -qO- http://apt.hoertech.de/openmha-packaging.pub | sudo apt-key add -
    (echo "";echo "deb [arch=armhf] http://apt.hoertech.de bionic universe")|sudo tee -a /etc/apt/sources.list


Dann für alle Systeme:

````
sudo apt update
sudo apt install --assume-yes ov-client-gui
````

Du findest die ovbox-Anwendung im Anwendungsmenü "Sound & Video". Um die ovbox manuell zu starten, öffne ein Terminal und schreibe:

````
ovbox
````

Du kannst die jack-Ports jetzt mit deiner bevorzugten Audiosoftware verwenden. Bitte beachte, dass die Ports nach der Konfiguration deines Systems über das Webinterface oder einer deiner Gegenstellen verschwinden und wieder auftauchen können. Um dauerhafte Port-Verbindungen zu gewährleisten, kannst du das Feld "extra ports Ports" in den "Experteneinstellungen" des Dialogs "Device settings" verwenden.

## Installation auf MacOS

Um die ovbox unter macOS zu betreiben, werden einige zusätzliche Tools
benötigt. Diese können über Homebrew, einen Paketmanager für macOS,
installiert werden. Um sie zu installieren, öffne zunächst ein
Terminal (gehe dazu in den Launcher und gib "terminal" in das Suchfeld
ein). 

![search for terminal](macosterm.png)

Kopiere dann diese Zeile in das Terminal, gefolgt von der
Eingabetaste:

````
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/gisogrimm/ov-client/development/packaging/Darwin/install_dependencies.sh)"
````

Es sollte etwa so aussehen:

![enter installation command](macosinstdep.png)

Du wirst möglicherweise aufgefordert, dein Anmeldekennwort einzugeben
(nicht die Apple ID). Außerdem musst du die Installation eventuell
durch mehrmaliges Eintippen bestätigen. Dieser Vorgang wird ein paar
Minuten dauern.

Gehe jetzt zur
[ov-client release Seite auf github](https://github.com/gisogrimm/ov-client/releases) und lade die
neueste Version von `ovbox_X.Y.Z-*_Darwin_x86_64.tgz` herunter. Sobald
du sie heruntergeladen hast, entpacke sie mit einem Doppelklick.

![unpack downloaded file](macosdownloads.png)

Du kannst *ovbox* starten, indem du auf das ovbox-Symbol klickst. Beim ersten Start kann es nötig sein, die CMD-Taste zu drücken, um das Starten von der heruntergeladenen App zu ermöglichen.

![start ovbox](macosovbox.png)

Bitte bedenke, dass die Gerätekennung unterschiedlich ist, je nachdem du im WLAN bist oder ein Netzwerkkabel verwendest.

### Aktualisierung

Um die ovbox unter macOS zu aktualisieren, reicht es in der Regel aus, die neueste veröffentlichte Version von Github herunterzuladen und zu entpacken.


Für weitere Installationsmöglichkeiten siehe [Englische
Seiten](https://github.com/gisogrimm/ovbox/wiki/Installation#option-2-install-with-installer-script).

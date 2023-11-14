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

Alternativ findest du ein experimentelles Image für arm64 [hier](https://box.orlandoviols.com/2023-05-03-raspios-bullseye-arm64-lite-ovinstaller.zip), mit der md5sum `41392711aaf392b5776ad9cb3db4e860`. Mit diesem Image ist die Leistung etwas besser, aber du musst das Audiogerät im Abschnitt "Geräteeinstellungen" des Webfrontends explizit auswählen.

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

In Ubuntu 22.04 (jammy jellyfish, also Debian 12 bookworm):

    sudo apt install software-properties-common
    wget -qO- http://apt.hoertech.de/openmha-packaging.pub | sudo tee /etc/apt/trusted.gpg.d/openmha-packaging.asc
    sudo apt-add-repository 'deb [arch=amd64] http://apt.hoertech.de jammy universe'

In Ubuntu 20.04 (focal, also Debian 11 bullseye):

    wget -qO- http://apt.hoertech.de/openmha-packaging.pub | sudo apt-key add -
    sudo apt-add-repository 'deb [arch=amd64] http://apt.hoertech.de focal universe'

In Ubuntu 18.04 (bionic, also Debian 10 buster):

    wget -qO- http://apt.hoertech.de/openmha-packaging.pub | sudo apt-key add -
    sudo apt-add-repository 'deb [arch=amd64] http://apt.hoertech.de bionic universe'

In Debian Buster on ARM (Raspberry Pi):

    wget -qO- http://apt.hoertech.de/openmha-packaging.pub | sudo apt-key add -
    (echo "";echo "deb [arch=armhf] http://apt.hoertech.de bionic universe")|sudo tee -a /etc/apt/sources.list


Dann für alle Systeme:

````
sudo apt update
sudo apt install --assume-yes ov-client-gui
````

Um möglichst kurze Latenzen und eine stabile Verbindung zu erhalten, sollte das Audiosystem optimiert werden. Die dafür notwendigen Schritte sind [hier](https://github.com/gisogrimm/ovbox/wiki/LinuxLatency_de) beschrieben.

Du findest die ovbox-Anwendung im Anwendungsmenü "Sound & Video". Um die ovbox manuell zu starten, öffne ein Terminal und schreibe:

````
ovbox
````

Du kannst die jack-Ports jetzt mit deiner bevorzugten Audiosoftware verwenden. Bitte beachte, dass die Ports nach der Konfiguration deines Systems über das Webinterface oder einer deiner Gegenstellen verschwinden und wieder auftauchen können. Um dauerhafte Port-Verbindungen zu gewährleisten, kannst du das Feld "extra ports Ports" in den "Experteneinstellungen" des Dialogs "Device settings" verwenden.

## Installation auf MacOS

Die ovbox wurde unter macOS 12 (monterey) und macOS 13 (ventura) getestet. Frühere Versionen von macOS werden wahrscheinlich nicht funktionieren.

Um die ovbox unter macOS zu betreiben, werden einige zusätzliche Tools benötigt. Das wichtigste davon ist das Audio-Backend *jack audio connection kit*. Dieses kann von [jackaudio.org](https://jackaudio.org/) installiert werden. Navigiere zum Abschnitt Downloads und installiere den neuesten Universal Installer. Die andere Abhängigkeit ist node-js, die für den lokalen Webmixer benötigt wird. Diese kann von [nodejs.org](https://nodejs.org/) installiert werden. Um node-js zu installieren, lade das macOS-Installationsprogramm herunter und führe es aus.

Alternativ können diese Tools auch über brew installiert werden, wenn du mit dem Homebrew-System vertraut bist:
```
brew install jack node
```

Sobald du die Abhängigkeiten installiert hast, gehe bitte auf die [ov-client release page on github](https://github.com/gisogrimm/ov-client/releases) und lade die neueste Version von `ovbox_X.Y.Z-*_Darwin_x86_64.tgz` herunter. Sobald du sie heruntergeladen hast, entpacke sie mit einem Doppelklick.

![unpack downloaded file](macosdownloads.png)

Du kannst *ovbox* starten, indem du auf das ovbox-Symbol klickst. Beim ersten Start kann es nötig sein, die CMD-Taste zu drücken, um das Starten von der heruntergeladenen App zu ermöglichen.

![start ovbox](macosovbox.png)

Bitte bedenke, dass die Gerätekennung unterschiedlich ist, je nachdem du im WLAN bist oder ein Netzwerkkabel verwendest.

### Aktualisierung

Um die ovbox unter macOS zu aktualisieren, reicht es in der Regel aus, die neueste veröffentlichte Version von Github herunterzuladen und zu entpacken.


Für weitere Installationsmöglichkeiten siehe [Englische
Seiten](https://github.com/gisogrimm/ovbox/wiki/Installation#option-2-install-with-installer-script).

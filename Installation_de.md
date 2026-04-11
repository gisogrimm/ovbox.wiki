# Installationsanleitung

[english version](https://github.com/gisogrimm/ovbox/wiki/Installation)

Um die ovbox (oder den ov-client für Linux) zu nutzen, brauchst du
einen Zugang zur Webseite
[login.ovbox.de](https://login.ovbox.de/). Am
besten legst du einen Account vor der Installation an, damit es später
einfacher ist, das Gerät mit dem Account zu verbinden.

Die ovbox gibt es für:
[Raspberry Pi](#rpi) /
[Linux Desktop](#linux) /
[MacOS](#macos) /
[Windows](#win)

<a name="rpi"></a>
## Raspberry Pi

### Fertiges System für den Raspberry Pi 4B und 5 installieren

Dies ist der einfachste Weg, eine ovbox zu installieren. Du brauchst
dazu einen Computer (egal ob Windows-PC, Apple oder Linux-Computer), eine Mikro-SD-Karte mit mindestens 16 GB Speicherplatz,
einen SD-Kartenleser und eine ovbox (also einen Raspberry Pi mit
USB-Soundkarte). Auf dem Computer musst du den Raspberry Pi imager
([https://www.raspberrypi.org/downloads/](https://www.raspberrypi.org/downloads/))
oder ein anderes Programm zum Beschreiben der SD-Karte installieren.

Lade das ovbox System auf den Computer:

[2025-11-24-raspios-bookworm-arm64-lite-ovbox-0.31.35-aarch64.img.xz](https://github.com/gisogrimm/ov-client/releases/download/v0.31.35-1/2025-11-24-raspios-bookworm-arm64-lite-ovbox-0.31.35-aarch64.img.xz) (1.2 GB)

Wenn du sichergehen möchtest, dass der Download richtig funktioniert
hat, kannst du die Integrität der Datei zu prüfen. Dazu musst du die
md5sum berechnen - öffne die Kommandozeile, und gebe unter Linux oder
MacOS `md5sum <datei>` ein, oder unter Windows 
`CertUtil -hashfile <datei> MD5`.  `<datei>` ist der vollständige Pfad zur
heruntergeladenen Datei. Die md5-Summe sollte diese sein:

```
93170ca8005e1e03b71084bcd3ba3237  2025-11-24-raspios-bookworm-arm64-lite-ovbox-0.31.35-aarch64.img.xz
```

Jetzt öffne den Raspberry Pi imager, wähle das System aus, indem du
auf "Operating System" und dann "Use custom" (ganz unten in der Liste)
klickst. Wähle das vorher heruntergeladene ovbox-System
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

Jetzt kann der Raspberry Pi eingeschaltet werden. Nach etwa einer Minute
sollte eine Ansage über
die Kopfhörer hörbar sein, und ein neues Gerät sollte in der Webseite
box.orlandoviols.com angezeigt werden. Jetzt kannst du das Gerät mit
deinem Account verbinden:
[wiki](https://github.com/gisogrimm/ovbox/wiki/Home_de#konfiguration-der-ovbox).

Verbinde dein Gerät so schnell wie möglich mit deinem Account, damit
es nicht versehentlich von anderen beansprucht wird. Die Verbindung
mit dem Account ist nur nach der ersten Installation nötig.

<!--

### Vorkonfiguriertes Installations-System für Raspberry Pi 3B+ und 4B

Diese Installation funktioniert genauso wie beim fertigen System, nur muss eine andere Datei ausgewählt werden. Für den Raspberry Pi 3B+ und 4 ist es diese:

[https://ovbox.de/2024-03-12-raspios-bullseye-arm64-lite-ovinstaller.zip](https://ovbox.de/2024-03-12-raspios-bullseye-arm64-lite-ovinstaller.zip) (508 MB)

Wenn du sichergehen möchtest, dass der Download richtig funktioniert
hat, kannst du die Integrität der Datei zu prüfen. Dazu musst du die
md5sum berechnen - öffne die Kommandozeile, und gebe unter Linux oder
MacOS `md5sum <datei>` ein, oder unter Windows 
`CertUtil -hashfile <datei> MD5`.  `<datei>` ist der vollständige Pfad zur
heruntergeladenen Datei. Die md5-Summe sollte diese sein:
```
59c4a291438b366e0669d6957771ab85  2024-03-12-raspios-bullseye-arm64-lite-ovinstaller.zip
```

### Vorkonfiguriertes Installations-System für Raspberry Pi 5

Für den Raspberry Pi 5 ist es dieses Image:

[https://ovbox.de/2024-11-19-raspios-bookworm-arm64-lite-ovinstaller.zip](https://ovbox.de/2024-11-19-raspios-bookworm-arm64-lite-ovinstaller.zip) (672 MB)

Bitte beachte, dass die Unterstützung für Raspberry Pi 5 noch in einem experimentellen Stadium ist. Die md5-Summe ist:

```
77d405264285382955d266e6433da55b  2024-11-19-raspios-bookworm-arm64-lite-ovinstaller.zip
```


Beim ersten Einschalten werden viele Systemkomponenten aus dem Internet nachinstalliert. Diesen Vorgang sollte man nicht unterbrechen, da die SD-Karte Schaden nehmen kann.  Nach etwa 5-10, in
manchen Fällen auch bis zu 30 Minuten (es werden ca. 1,5 GByte Daten
aus dem Internet geladen und installiert) sollte eine Ansage über
die Kopfhörer hörbar sein, und ein neues Gerät sollte in der Webseite
box.orlandoviols.com angezeigt werden. Jetzt kannst du das Gerät mit
deinem Account verbinden:
[wiki](https://github.com/gisogrimm/ovbox/wiki/Home_de#konfiguration-der-ovbox).

Verbinde dein Gerät so schnell wie möglich mit deinem Account, damit
es nicht versehentlich von anderen beansprucht wird. Die Verbindung
mit dem Account ist nur nach der ersten Installation nötig.

-->

<a name="linux"></a>
## Desktop Linux

### Installation über apt repository (Ubuntu LTS / Debian) auf x86_64 and 32-Bit arm Prozessoren

**Leider steht diese Art der Installation wegen eines Problems auf dem Server zur Zeit nicht zur Verfügung.**

Es gibt die "ovbox" auch für LTS-Systeme (andere Debian-basierte Systeme können auch funktionieren). Öffne ein Terminal und gebe folgende Befehle ein:

In Ubuntu 24.04 (noble numbat), x86_64:

    sudo apt install software-properties-common
    wget -qO- http://apt.hoertech.de/openmha-packaging.pub | sudo tee /etc/apt/trusted.gpg.d/openmha-packaging.asc
    sudo apt-add-repository 'deb [arch=amd64] http://apt.hoertech.de noble universe'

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

```
sudo apt update
sudo apt install --assume-yes ov-client-gui
```

Um möglichst kurze Latenzen und eine stabile Verbindung zu erhalten, sollte das Audiosystem optimiert werden. Die dafür notwendigen Schritte sind [hier](https://github.com/gisogrimm/ovbox/wiki/LinuxLatency_de) beschrieben.

Du findest die ovbox-Anwendung im Anwendungsmenü "Sound & Video". Um die ovbox manuell zu starten, öffne ein Terminal und schreibe:

```
ovbox
```

Du kannst die jack-Ports jetzt mit deiner bevorzugten Audiosoftware verwenden. Bitte beachte, dass die Ports nach der Konfiguration deines Systems über das Webinterface oder einer deiner Gegenstellen verschwinden und wieder auftauchen können. Um dauerhafte Port-Verbindungen zu gewährleisten, kannst du das Feld "extra ports Ports" in den "Experteneinstellungen" des Dialogs "Device settings" verwenden.


### Installation on Archlinux

`ov-client` is available through the arch user repository.
It can be installed using an AUR helper such as `yay` or `paru` as follows:

`yay ov-client` or `paru ov-client`

after installation, you will need to enable realtime privileges:

```
sudo usermod -a -G realtime $USER
```

Now after logging out and in again, you may start the `ov-client` 
by typing `ov-client` in a terminal.

for a minimal GUI, type `ovbox` instead.

Finally, proceed with claiming your device in the web frontend.

For the display of the web mixer, the package `node-js` is required.

<a name="macos"></a>
## MacOS

### Installation über homebrew

Die ovbox kann über das *homebrew* System installiert werden. Dazu muss zunächst, falls noch nicht installiert, homebrew auf Deinem Mac installiert sein. Folge dazu den Installationsanweisungen auf [https://brew.sh/](https://brew.sh/). Dann gebe im Terminal diese Befehle ein:

```
brew update
brew install gisogrimm/tap/ovbox
ovbox_homebrew_postinstall
```

Dadurch werden alle Abhängigkeiten automatisch installiert. Die Installation kann sehr lange dauern, je nach Internetverbindung und Leistungsfähigkeit des Computers auch über eine Stunde.

Um die ovbox zu starten, öffne ein Terminal und gib "ovbox" ein, oder wähle "ovbox" von den Anwendungen aus.


### Download der ovbox.app

Die ovbox wurde unter macOS 12 (monterey) bis macOS 15 (Sequioa) getestet. Frühere Versionen von macOS werden wahrscheinlich nicht funktionieren.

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



<a name="win"></a>
## Windows

Eine vorläufige Version für Windows gibt es hier:
[ov-client-0.27.1-206532d-windows.zip](https://github.com/gisogrimm/ov-client/releases/download/v0.27.1/ov-client-0.27.1-206532d-windows.zip)

Lade diese herunter und entpacke sie. Die ovbox kannst Du mit
Doppelklick auf `ovbox.bat` starten.

Bitte beachte, dass du die Jitter-Bufferlänge möglicherweise erhöhen
musst, um unter Windows zu arbeiten. Die Latenzzeit ist wahrscheinlich
viel höher als bei Verwendung eines Raspberry Pi. Ein einfacher Test
zeigte die beste Verzögerungsleistung bei Verwendung der `Windows
WDM-KS`-Audio-API.

Für weitere Installationsmöglichkeiten siehe [Englische
Seiten](https://github.com/gisogrimm/ovbox/wiki/Installation#option-2-install-with-installer-script).


----

Documentation and images [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

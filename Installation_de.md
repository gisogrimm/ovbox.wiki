# Installationsanleitung

Um die ovbox (oder den ov-client für Linux) zu nutzen, brauchst du
einen Zugang zur Webseite
[https://box.orlandoviols.com/](https://box.orlandoviols.com/). Am
besten legst du einen Account vor der Installation an, damit es später
einfacher ist, das Gerät mit dem Account zu verbinden.

März 2021: Aktuell gibt es leider Schwierigkeiten bei der Installation
(invalide SSL-Zertifikate beim ersten Boot), die dazu führen können,
dass eine Installation nicht durchläuft. Wenn dieses Problem auftritt,
dann bitte einfach das Gerät neu starten. Mit der unten verlinkten
neuesten Version sollte dieses Problem behoben sein.


## Option 1: Vorkonfiguriertes Installations-System für den Raspberry Pi herunterladen

Dies ist der einfachste Weg, eine ovbox zu installieren. Du brauchst
dazu einen Computer (egal ob Windows-PC, Apple oder Linux-Computer),
einen SD-Kartenleser und eine ovbox (also einen Raspberry Pi mit
USB-Soundkarte). Auf dem Computer musst du den Raspberry Pi imager
([https://www.raspberrypi.org/downloads/](https://www.raspberrypi.org/downloads/))
oder ein anderes Programm zum Beschreiben der SD-Karte installieren.

Lade das ovbox Installations-System auf den Computer:
[https://box.orlandoviols.com/2021-03-04-raspios-buster-armhf-lite-ovinstaller.zip](https://box.orlandoviols.com/2021-03-04-raspios-buster-armhf-lite-ovinstaller.zip).

Um die Integrität zu prüfen kann die md5sum berechnet werden, sie sollte diese sein:
````
ef59936aabcffb5b1e578c118ec92e13  2021-03-04-raspios-buster-armhf-lite-ovinstaller.zip
````

Jetzt öffne den Raspberry Pi imager, wähle das System aus, indem du
auf "CHOOSE OS" und dann "Use custom" (ganz unten in der Liste)
klickst. Wähle das vorher heruntergeladene
`2021-03-04-raspios-buster-armhf-lite-ovinstaller.zip`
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

Für weitere Installationsmöglichkeiten siehe [Englische
Seiten](https://github.com/gisogrimm/ovbox/wiki/Installation#option-2-install-with-installer-script).

# Optimierung des Linux-Betriebssystems

In Mehrbenutzer-Desktop-Systemen ist es wichtig, den Signalverarbeitungs-Threads der Audiosoftware Echtzeitpriorität zuzuweisen. Um dies auf dem System einzurichten, müssen Benutzer in der der Gruppe `audio` die Erlaubnis erhalten, Echtzeitpriorität zu verwenden und Speicher im RAM zu sperren. Dazu musst du die Datei `/etc/security/limits.conf` mit Superuser-Rechten bearbeiten:

```
sudo gedit /etc/security/limits.conf
```

Füge diese beiden Zeilen hinzu, falls sie nicht bereits vorhanden sind:

```
@audio - rtprio 99
@audio - memlock unbegrenzt
```

Füge nun deinen Benutzer zur Gruppe `audio` hinzu:

```
sudo adduser "${USER}" audio
```

Melde dich ab und melde dich wieder an (normalerweise ist kein Neustart erforderlich).


Wenn du eine niedrige Latenzzeit anstrebst, solltest du dein System weiter optimieren, indem du
einen Kernel mit niedriger Latenz und ein Tool zur Verwaltung der IRQ-Prioritäten installierst:

```
sudo apt install linux-lowlatency rtirq-init
```

Nach diesem Schritt ist ein Neustart erforderlich, um von der Optimierung zu profitieren.
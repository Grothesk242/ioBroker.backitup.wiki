Vorab: 
Es empfiehlt sich das NAS mit einem Linux-Dateisystem zu betreiben, dann fällt schon mal die Übersetzung der unix-Rechte weg. 
Hier ist allerdings für den Betrieb an der FritzBox ein Tweak für eine frisch mit ext4 formatierte Partition erforderlich: 

```
sudo tune2fs -O ^metadata_csum /dev/sdXY
sudo tune2fs -O ^64bit /dev/sdXY
```
(Die Gerätedatei /dev/sdXY muss passend ersetzt werden!) 

Wenn der Datenträger an die FritzBox gesteckt wurde legt man im FritzOS unter

System
FRITZ!Box-Benutzer

einen eigenen User wie z. B. 'iobrokerbackupper' oder etwas ähnliches an. Diesem User verpassen wir die Rechte: 
Zugang zu NAS-Inhalten

Unter 
http://fritz.box/nas#/files
legt man nun am besten einen eigenes Verzeichnis für die künftigen Backups an. 

In den Einstellungen des Backitup-Adapters stellt man folgendes ein: 

![grafik](https://user-images.githubusercontent.com/57298681/224140112-a0a99554-f9c1-4712-ae9f-4fb5a88c4ec4.png)

Den Pfad zum freigegebenen Verzeichnis in der letzten Zeile muss man noch mit der Datenträgerbezeichnug ergänzen. 
Diese kann man u. a. hier finden: 
http://fritz.box/#usbOv
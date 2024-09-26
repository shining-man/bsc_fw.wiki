# Handling einer vorprogrammierten Platine
Der Hersteller Lilygo versendet die Platinen mit einer speziellen Firmware, die beim Kunden auf die aktuelle Release gebracht werden muss.<br>
Die aktuellen Releases findet man [hier](https://github.com/shining-man/bsc_fw/releases).<br>
Beim ersten Start der Firmware stellt der BSC einen WLAN-Accesspoint mit dem Namen "ESP-*" zur Verfügung.<br>
Um dieses Release zu flashen verbinden Sie sich bitte mit dem BSC und rufen die Webadresse "http://192.168.4.1/update" auf.<br>
Falls Sie ein Smartphone verwenden könnte es sein, dass die Webadresse nicht aufgelöst werden kann. Wenn es zu diesem Problem kommen sollte, bitte die mobilen Daten des Smartphones für den Prozess aus schalten.

# Flashen des ESP32-Moduls einer unprogrammierten Platine
* Für die Erstinbetriebnahme einer unprogrammierten Platine müssen die vier herunterladbaren Dateien manuell geflasht werden.<br>
Die aktuellen Releases findet man [hier](https://github.com/shining-man/bsc_fw/releases).<br>
Bei der BSC-Hardware muss hierzu auf der dreipoligen Stiftleiste J2 (links oben auf dem Board; mit "Prog" beschriftet) ein USB-Seriell Konverter mit **3,3V-Pegel** angeschlossen werden.<br>
Ein 5V-Konverter kann den Controller schädigen.<br>

Bei den ESP32-Dev-Boards ist meistens direkt ein USB-Port vorhanden. Spätere Updates können über die Weboberfläche gemacht werden.
* Vor dem Flashen der Firmware muss das Board in den Download-Modus versetzt werden. Hierzu die Spannungsversorgung trennnen, dem Jumper J4 stecken und die Spannungsversorgung wieder einschalten. Nach erfolgreichem Flashen muss der Jumper J4 wieder entfernt werden, damit das Board normal anläuft.
* PCB Version >= V2.3: Der Jumper J6 darf während des Flashens nicht gesteckt werden, muss aber anschließend wieder gesteckt werden.
* Als Baudrate können Sie 921600baud verwenden. Wenn dies zu Problemen führt, kann diese auch auf 230400baud herab gesetzt werden
* Bitte löschen Sie den aktuellen Speicher des Moduls vor der Programmierung mit Hilfe der folgenden Tools.

## Flash-Möglichkeiten

### Nutzen des Hersteller-Download-Tools (only Windows)
* Die Software zum Flashen (Flash Download Tools) kann von der Hersteller-Webseite des ESP32 bezogen werden.<br>
Link: https://www.espressif.com/en/support/download/other-tools
  * Die Einstellungen in dem Download-Tool wie in den folgenden Screenshot zu sehen vornehmen:<br>
![bsc](https://github.com/shining-man/bsc_fw/blob/main/doc/ESP32_DOWNLOAD_TOOL_01.png?raw=true)<br>
![bsc](https://github.com/shining-man/bsc_fw/blob/main/doc/ESP32_DOWNLOAD_TOOL_02.png?raw=true)
  * Den Upload-Vorgang mit einem Klick auf "Start" starten

## Flashen mit dem esptool (Linux, Windows) inkl. zuvorigen Löschen
`esptool.py  --port /dev/ttyUSB0 --chip auto write_flash -e -ff 80m -fm dio 0x01000 bootloader.bin 0x08000 partitions.bin  0x0e000 boot_app0.bin 0x10000 firmware.bin`

## Flashen über den Browser
Bei Verwendung eines Chrome Browsers kann auch das durch Adafruit zu Verfügung gestelltes [Online-Tool](https://adafruit.github.io/Adafruit_WebSerial_ESPTool/) zum Flashen verwendet werden.<br>
<br>
Nach erfolgreicher Verbindung zu dem Controller können die 4 Dateien der aktuellen Firmware mit den passenden Zieladressen geflashed werden:

* bootloader.bin - 0x1000
* partitions.bin - 0x8000
* boot_app0.bin - 0xe000
* firmware.bin - 0x10000

## Beta-Versionen flashen
Für das Flashen von Beta-Versionen gibt es zwei Möglichkeiten:
1. Sie können das einzelne Beta-Firmware-File "firmware.bin" direkt über den Web-Browser und der OTA-Funktionalität innerhalb des BSC-Webfrontend flashen.<br>Diese finden Sie im Menü /Einstellungen/Update.
2. Andernfalls können Sie die jeweilige "firmware.bin" zusammen mit den drei weiteren Dateien aus dem Release hierzu verwenden.<br>Das weiter oben beschriebene Gesamt-Flash-Prozedere bleibt hierbei unverändert.

# Verbinden mit dem BSC bei einer programmierten Platine
* Beim ersten Start der Firmware stellt der BSC einen Accesspoint mit dem Namen "BSC" zur Verfügung.
* Nach dem Verbinden mit dem Accesspoint ist dieser unter der IP-Adresse 192.168.4.1 oder bsc.info erreichbar und kann konfiguriert werden.
* Zugangsdaten: 
   Benutzername: bsc
   Passwort: admin

# Funktionsprinzip der Überwachungsfunktionen
Für jeden zu überwachenden Wert, dies kann z.B. eine Temperatur, eine Spannung, ... sein, kann ein Trigger eingestellt werden, der im Gefahrenfall aktiv wird. Dieser Trigger löst erst einmal keine weitere Aktion aus. Es kann jetzt aber wiederum eingestellt werden, dass das Relais x schalten soll, wenn Trigger x aktiv wird, oder dass der Wechselrichter seinen Ladestrom auf 0 A einstellen soll, wenn Trigger x aktiv wird. Durch diese Logik lässt sich eine flexible Kombination von Trigger-Gebern und Trigger-Nehmern zu. Maximal stehen 10 interne Trigger zur Verfügung.

Ein Beispiel:
Wenn die Temperatursensoren 2 oder 3 eine Temperatur von 30 °C überschreiten, dann soll Trigger 1 aktiv werden. Für das Relais 1 wurde eingestellt, dass es schaltet, wenn Trigger 1 aktiv wird um einen Lüfter zu aktivieren. Gleichzeitig kann ich aber auch einstellen, dass bei Trigger 1 der Wechselrichter seinen Ladestrom reduziert, da er für die hohe Wärmebelastung verantwortlich ist.

# Web UI
## Allgemeines
Es gibt zwei Version des WebUI's. Das Classic WebUI und das WebUI V2. <br>
Im folgenden ist das WebUI V2 abgebildet, welches so aktuell nicht zur Verfügung steht. 

## Allgemeine Informationen zur Bedienung
**Speichern der Einstellungen**<br>
Das Speichern unterscheidet sich in den WebUI's.<br>

Classic WebUI:<br>
Die geänderten Einstellungen können mit dem „S"-Button, der in jeder Zeile der Einstellungen ist, gespeichert werden.
Zu beachten ist, dass auch nur die Einstellung in der jeweiligen Zeile des „S"-Button gespeichert wird.<br>

WebUI V2<br>
Hier können alle Änderungen über den "Save"-Button in der Headline gespeichert werden. Es muss nicht jeder Änderung einzeln gespeichert werden.

## Dashboard
Nach dem Aufrufen der Webseite über das integrierte WLAN-Modul (IP oder bsc.info) kommt als Startseite das Dashboard mit ein paar grundlegenden Informationen.<br>
Über das seitliche Menü kann man zu den jeweiligen Funktionen navigieren.

<img src="https://github.com/shining-man/bsc_fw/assets/35748555/3317b6be-4851-4805-8773-6b4946cb0428" width="950"><br><br>

| Kachel  | Beschreibung |
| ------------- | ------------- |
| System  | Solange auf der Kachel „running" steht, laufen die einzelnen Tasks fehlerfrei. <br>Sollte ein interner Task seine vorgegebene maximale Zykluszeit überschreiten <br>kommt hier ein Fehler mit der zugehörigen Tasknummer.  |
| MQTT  | Gibt an, ob eine Verbindung zu dem MQTT Broker besteht  |
| Free Heap  | Zeigt den freien Heap und den jemals niedrigsten freien Heap seit Systemstart an  |
| BT-Devices| Status der angeschlossenen BT-Geräte wie z.B. ein Neey Balancer; "c" bedeutet Connected|
| Trigger | Status der zehn möglichen Trigger; 0=kein Trigger, 1=Trigger |

## Livedaten
<img src="https://github.com/shining-man/bsc_fw/assets/35748555/9c815f0a-4fda-4262-9410-1671bd00741e" width="950"><br><br>
"FET state" beschreibt den aktuellen FET Lade-/Entladezustand.<br>

<img src="https://github.com/shining-man/bsc_fw/assets/35748555/6a37e885-0204-441d-b0f8-9c7f2bc87444" width="300">

## System
<img src="https://github.com/shining-man/bsc_fw/assets/109786660/704ad1b8-e9fe-4a54-9e89-704b112b3e8e" width="950">

Hier findet man alle System-Internen Einstellmöglichkeiten, wie z.B. Benutzernamen und Passwörter zu den WLAN und MQTT Logins.<br>
Bitte beachten Sie, dass das Tilde-Zeichen (~) derzeit als Passwort-Zeichen <u>nicht unterstützt</u> wird.<br>
<br>
Sobald MQTT aktiviert ist und die zugehörige IP-Adresse und der Port eingestellt ist, sendet der BSC zyklisch die Daten an den MQTT-Broker.<br>
<br>
Falls Sie einen externen NTP-Server verwenden und mit der Zeitsynchronisierung Probleme haben, können Sie auch den Router Ihres Netzwerkes hierzu verwenden - Dies funktioniert oft stabiler.<br>
Am Beispiel einer AVM FritzBox können Sie den Zeitserver im Menü unter Heimnetz/Netzwerk/Netzwerkeinstellungen aktivieren.<br>
Als Zeitserver können Sie beispielsweise folgendes definieren: "ntp1.t-online.de; 2.europe.pool.ntp.org".<br>
Im BSC muss dann dessen IP-Adresse angegeben werden.

## Schnittstellen
In den Schnittstellen Einstellungen wird eingestellt was an welcher Schnittstelle angeschlossen ist.<br>
Hier wird **nicht** eingestellt was z.B. mit den Daten von einem BMS oder Balancer passieren soll, oder wann der Relais-Ausgang 
schalten soll. Dies wird dann bei den Einstellungen zu den Alarmregeln oder dem Wechselrichter gemacht.

### Schnittstellen - Relaisausgänge
<img src="https://github.com/shining-man/bsc_fw/assets/35748555/2c46fd3f-c4f3-4658-b81a-c7ffabbacd17" width="950"><br>
Hier können die grundlegenden Einstellungen zu den Relaisausgängen vorgenommen werden.
* **Auslösung bei**
<br>Hier wird angegeben bei welchem kommenden Trigger das Relais schalten soll
* **Auslöseverhalten**
  * Permanent: Das Relais bleibt angezogen, solange der Trigger ansteht
  * Impuls: Das Relais schaltet für eine Dauer von x ms. Die Impulsdauer wird unter "Impulsdauer" eingestellt.
* **Impulsdauer**
<br>Hier wird die Impulsdauer eingestellt, wenn bei dem Auslöseverhalten "Impuls" eingestellt wurde.
* **Verzögerung**
<br>Gibt an um wie viel Sekunden das Schalten des Relais bei einem kommenden Trigger verzögert werden soll.

Die Logik mit den Triggern zieht sich durch das gesamte System. Es gibt Trigger-Geber, z.B. die Digitaleingänge<br>und es gibt Trigger-Nehmer, z.B. die Relaisausgänge.

### Schnittstellen - Digitaleingänge
<img src="https://github.com/shining-man/bsc_fw/assets/35748555/48764631-d52c-4876-99e6-6b27a0e525d0" width="950"><br>
Hier können die grundlegenden Einstellungen zu den Digitaleingängen vorgenommen werden.
* **Eingang invertieren**
<br>Hier kann der Eingang invertiert werden
* **Weiterleiten an**
<br>Hier kann der Trigger eingestellt werden, auf den der Eingang geht. <br>Wenn der Eingang High wird, dann wird der hier eingestellte Trigger aktiv.<br>Ist der Eingang invertiert, dann wird bei einem Low am Eingang der Trigger aktiv.
 
### Schnittstellen - Serial
<img src="https://github.com/shining-man/bsc_fw/assets/35748555/62a647b7-26d1-44f3-a008-5c57ce7ac8d9" width="950"><br>
Hier wird erst einmal nur eingestellt, was an welchem seriellen Port angeschlossen ist.<br>
Die Daten stehen dem System jetzt intern zur Verfügung und es kann z.B. bei den Alarmregeln darauf zugegriffen werden.<br>

**Zuordnung (Software => Hardware)**
* Serial 0 => U1
* Serial 1 => U2
* Serial 2 => U3

Alle weiteren dargestellten Schnittstellen sind nur mit angeschlossener Serial-Extension nutzbar.<br>

**Unterstütze Hardware<br>**
<img src="https://github.com/shining-man/bsc_fw/assets/35748555/c27dd43c-e649-454e-b0de-3b7c2cfa2663" width="400"><br>

#### Value Adjustment für SoC-Übermittlung an den Wechselrichter
<img src="https://github.com/user-attachments/assets/6bed1a2f-cfd4-4397-9245-71bf1145d45c" width="500"><br>
Der "Value Adjustment" ermöglicht es, dem Wechselrichter abhängig von der Zellspannung einen angepassten State of Charge (SoC) zu übermitteln. Dabei stehen zwei Betriebsmodi zur Verfügung, die unterschiedliche Anforderungen und Verhaltensweisen abdecken.<br>

##### Betriebsmodus 1: Feste SoC-Übermittlung bei definierter Zellspannung
In diesem Modus wird die Zellspannung definiert, bei der der Wechselrichter einen SoC von 100% erhalten soll. Wenn die Zellspannung den eingestellten Wert erreicht oder überschreitet, wird der SoC von 100% an den Wechselrichter übermittelt. Sobald die Zellspannung unter den eingestellten Wert fällt, wird der SoC wieder vom Batterie-Management-System (BMS) an den Wechselrichter gesendet.<br>

**Hinweis:** Für diesen Modus muss das Feld "Cellvoltage for SoC 0%" leer bleiben. Dies stellt sicher, dass nur die obere Schwelle (für 100% SoC) berücksichtigt wird und die Berechnung des SoC allein durch das BMS erfolgt, wenn die Zellspannung unter die festgelegte Schwelle sinkt.<br>

**Beispiel:**<br>
- Cellvoltage für SoC 100%: 3,5 V
  - Bei einer Zellspannung von 3,5 V oder höher wird dem Wechselrichter ein SoC von 100% übermittelt.
  - Fällt die Zellspannung unter 3,5 V, erfolgt die SoC-Übermittlung wieder regulär durch das BMS.

##### Betriebsmodus 2: Lineare SoC-Berechnung zwischen zwei Zellspannungsschwellen
In diesem Modus werden zwei Zellspannungsschwellen definiert: Eine obere Schwelle für 100% SoC und eine untere Schwelle für 0% SoC. Wenn die Zellspannung die obere Schwelle erreicht oder überschreitet, wird dem Wechselrichter ein SoC von 100% übermittelt. Erreicht oder unterschreitet die Zellspannung die untere Schwelle, wird ein SoC von 0% übermittelt. Für Zellspannungen zwischen diesen beiden Werten wird der SoC linear berechnet und entsprechend an den Wechselrichter gesendet.<br>

**Beispiel:**
- Cellvoltage für SoC 100%: 3,5 V
- Cellvoltage für SoC 0%: 2,9 V
  - Bei einer Zellspannung von 3,5 V oder höher wird dem Wechselrichter ein SoC von 100% übermittelt.
  - Bei einer Zellspannung von 2,9 V oder niedriger wird dem Wechselrichter ein SoC von 0% übermittelt.
  - Bei Zellspannungen zwischen 2,9 V und 3,5 V wird der SoC linear berechnet und an den Wechselrichter übermittelt.

Dieser Modus ist besonders nützlich für BMS-Systeme, die keinen eigenen SoC melden, da der SoC in Abhängigkeit von den Zellspannungen automatisch ermittelt wird.<br>

**Wichtiger Hinweis:** Stellen Sie sicher, dass die eingetragenen Zellspannungen den Spezifikationen des verwendeten Batteriesystems entsprechen, um eine optimale Funktion und Sicherheit zu gewährleisten.

### Schnittstellen - Onewire
<img src="https://github.com/shining-man/bsc_fw/assets/35748555/cda6f7c4-b102-43b3-aea1-22ac83b78e88" width="950"><br>
Hier werden die Adressen der Onewire Temperatursensoren festgelegt.<br><br>

Der Controller scannt, sobald diese Onewire- Konfigurationsseite aufgerufen ist, zyklisch den Bus nach Onewire-Devices und zeigt diese am  unteren Ende der Seite an.<br>
Die Fett dargestellten Devices am unteren Rand sind neue Devices, die noch nicht in der Onewire-Konfigurationsseite gespeichert sind.<br>
Dadurch lassen sich neu angeschlossene Sensoren leichter identifizieren.<br>

<img src="https://github.com/shining-man/bsc_fw/assets/35748555/c7d49d2b-5236-453a-b2ce-ea92aba0ad96" width="950"><br>

### Schnittstellen – Onewire II
<img src="https://github.com/shining-man/bsc_fw/assets/35748555/086cb1bb-1374-4271-86e5-d69fd3d084f9" width="950"><br>
Hier kann ein Offset zu den jeweiligen Onewire-Temperatursensoren eingestellt werden.

### Schnittstellen - Bluetooth
<img src="https://github.com/shining-man/bsc_fw/assets/35748555/1dc74a72-3997-4c42-b19e-4f5674ef5835" width="950"><br>
Hier können bis zu 7 Bluetooth Devices festgelegt werden, von denen der Controller Daten holt.<br>
Dazu muss der Device-Typ und die MAC-Adresse (in Kleinbuchstaben) eingestellt werden.<br>

Der Controller scannt, sobald diese Konfigurationsseite aufgerufen ist, zyklisch nach neuen BT-Devices <br>
und zeigt die letzten 5 gefundenen am unteren Ende der Seite an.<br>

**Unterstützte Hardware<br>**
<img src="https://github.com/shining-man/bsc_fw/assets/35748555/86ef95f1-2552-419d-9dd7-1c4cc6f75cf2" width="400"><br>

## Alarmregeln 
In den Alarmregeln kann jetzt eingestellt werden, welche Daten von welchen Devices überwacht werden sollen.<br>

**Allgemeine Informationen**<br>
Bluetooth 0 bis 6 sind die sieben Bluetooth-Devices.<br>
Serial 0 bis 10 sind die Seriellen-Devices. 0 bis 2 können direkt am BSC angeschlossen werden.<br>
Für Serial 3 bis 10 ist das Extension-Board notwendig.<br>

### Alarmregeln - BMS
<img src="https://github.com/shining-man/bsc_fw/assets/35748555/bc729346-b291-4ecf-8054-04cfee69ba9e" width="950"><br><br>
Hier können die Daten von den Bluetooth und Serial BMS/Balancer überwacht werden.<br>
Der jeweilige Spannungs-Trigger wird aktiv, wenn die Spannung unterhalb "Min", oder oberhalb "Max" ist. Eine zusätzlich einstellbare Hysterese um den Trigger "zu beruhigen" ist bei Bedarf definierbar.<br>
Folgende Überwachungsfunktionen sind vorhanden:<br><br>

| Überwachungsfunktion | Option | Beschreibung |
| :------------ | :------------ | :------------ |
| **Keine Daten vom BMS** |  |  |
|  | Trigger keine Daten | Aktivieren/Deaktivieren der Überwachungsfunktion |
|  | Aktion bei Trigger | Gibt an welcher Trigger ausgelöst werden soll |
|  | Trigger keine Daten | Wenn x Sekunden keine Daten kommen, dann wird Trigger ausgelöst  |
| **Spannungsüberwachung Zelle Min/Max** |  |  |
|  | Spg.-Überwachung | Aktivieren/Deaktivieren der Überwachungsfunktion |
|  | Aktion bei Trigger | Gibt an welcher Trigger ausgelöst werden soll |
|  | Anzahl Zellen Monitoring | Anzahl der Zellen die Überwacht werden sollen.<br>Es wird immer bei der ersten Zelle begonnen. |
|  | Zellspannung Min | Überwachungs-Untergrenze |
|  | Zellspannung Max | Überwachungs-Obergrenze |
| **Spannungsüberwachung Gesamt Min/Max** |  |  |
|  | Aktion bei Trigger | Gibt an welcher Trigger ausgelöst werden soll |
|  | Spannung Min | Überwachungs-Untergrenze |
|  | Spannung Max | Überwachungs-Obergrenze |

### Alarmregeln - Temperatur
<img src="https://github.com/shining-man/bsc_fw/assets/35748555/dead139d-b406-44e6-9ed0-415d80c91fd2" width="950"><br>
Hier können die Einstellungen für die Temperaturüberwachung der Onewire Temperatursensoren vorgenommen werden.<br>

| Option | Beschreibung |
| :------------ | :------------ |
| Sensornummer von<br>Sensornummer bis  | Hier kann der Bereich (von/bis) der Onewire-Sensoren eingegeben werden, die Überwacht werden sollen.<br>Die Sensornummern beziehen sich auf die Nummern der Onewire-Sensoren.  |
| Überwachung | Hier kann eine Überwachungsfunktion eingestellt werden.<br>Je nach Überwachungsfunktion haben die Felder Wert 1+2 eine andere Funktion |
| Referenzsensor <br>Wert 1<br>Wert 2 | Spezifische Funktion, je nach eingestellter Überwachung |
| Auslösung | Gibt an welcher Trigger ausgelöst werden soll.<br>Foraussetzung ist, dass eine Überwachungsfunktion ausgewählt wurde |

**Überwachungsfunktionen:**
* **nicht belegt**
Die Überwachung ist deaktiviert

* **Maximalwert-Überschreitung**
Es wird überwacht ob einer der Sensoren den maximal erlaubten Temperaturwert überschreitet.<br>
Die maximale erlaubte Temperatur wird mit dem "Wert 1" festgelegt.
  * Referenzsensor: -
  *  Wert 1: Maximal erlaubte Temperatur
  *  Wert 2: -

* **Maximalwert-Überschreitung (Referenz)**
Es wird überwacht ob einer der Sensoren den maximal erlaubten Temperaturwert überschreitet.<br>
Die maximale erlaubte Temperatur gibt der unter "Referenzsensor" festgelegte Sensor vor.
  * Referenzsensor:  Sensornummer des Onewire-Temperatursensors
  *  Wert 1: Maximal erlaubte Temperaturdifferenz
  *  Wert 2: -

* **Differenzwert-Überwachung**
Es wird die maximale Temperaturabweichung der Sensoren untereinander überwacht. <br>
Ist die Differenz zwischen dem Niedrigsten und höchsten Wert zu groß, wird der Trigger ausgelöst.
  * Referenzsensor: -
  *  Wert 1: Maximal erlaubte Temperaturdifferenz
  *  Wert 2: -

## Inverter
In dieser Sektion können Sie neben der Definierung des angeschlossenen Inverters, das Lade- und Entladehandling definieren.<br>
Alle prozentualen Limitierungen werden auf die in der Kategorie "Basisdaten" eingestellten Werte angewendet.<br>
<img src="https://github.com/user-attachments/assets/a34bbd24-42fa-471d-a1d1-025bf7a67f6b" width="950"><br>

### General
#### CANbus
Hier kann man das in Richtung Inverter zu nutzende Protokoll definieren.<br>
Das "Pylontech" genannte CAN-Bus-Protokoll wird bei vielen Invertern unterstützt und ist z.B. mit Deye, Growatt nutzbar.<br>
Die Einstellung "Send extended data" ist nur unter Umständen für eine angeschlossene Victron Anlage nutzbar. Weitere Informationen sind [hier](https://github.com/shining-man/bsc_fw/wiki/20-Wechselrichter#einstellungen-bsc) einsehbar.

#### Basisdaten

##### Absorption Ladespannung
Bei der Absorption Ladespannung handelt es sich um die Spannung, mit der die Akkus einen (nahezu) voll geladenen Zustand erreichen können.<br>
Diese Spannung sollte nicht dauerhaft anliegen, da man sonst Gefahr läuft, die Zellen zu überladen.<br>
<br>
Der richtige Zeitpunkt zum Abbruch der Ladung wird bei LiFePo4-Zellen mit 0,05C definiert. Was bei 280Ah Zellen 14A Ladestrom wären.<br>
Danach muss die Soll-Spannung der Akkus auf die niedrigere Float-Spannung gesetzt werden.<br>
Für dieses Prozedere gibt es die nachfolgende beschriebene Funktion "Charge-Current Cut-Off".<br>
Ohne diese aktivierte Einstellung wird der Akku immer auf der Absorption-Spannung verbleiben.

##### Float Ladespannung
Dieser Wert definiert die Spannung des Akkus im "offenen Zustand" (Open-Circuit Voltage (OCV)).<br>
Hierauf würden sich die Zellen selbstständig angleichen, wenn diese ohne jegliche Ladung oder Belastung unkontaktiert stehen würden.<br>

##### Batterypack Settings
Einen Lade- oder Entlade-Überstrom bei einzeln weg geschalteten Battery-Packs kann mit dieser Funktion verhindern werden.<br>
<br>
Das BSC kann einen zuvor definierten maximalen Lade- und Entladestrom an die Inverter senden.<br>
Dieser Strom ist von Ihnen, je nach Anzahl parallel angebundener Packs, zu definieren.<br>
Wenn nun ein BMS oder Schütz des Packs anschlägt und diesen vom Netz nimmt, würden die anderen Packs dessen Strom aufgeteilt je nach verbleibender Pack Anzahl erhalten und so möglicherweise in einen Überstrombereich gelangen.<br>
Um dies zu verhindern, können Sie mit dieser Einstellung einen maximalen Strom pro Pack definieren.<br>
Das BSC kümmert sich bei Abfall eines Packs dann automatisch darum, den maximal Strom auf die Summen der noch vorhandenen Packs zu begrenzen.<br>
<br>
Beispiel:<br>
Sie haben einen generellen maximalen Ladestrom von 180A eingestellt und haben drei Packs mit jeweils max. 100A definiert.<br>
Wenn nun ein Pack ausfallen würde, wären Sie mit den zulässigen 200A noch in einem gültigen Bereich.<br>
Ein weiterer Ausfall würde den Ladecontroller automatisch auf 100A limitieren, um für den noch verbleibenden Pack keinen Überstrom auszulösen.<br>

#### Trigger bei SoC
Mit dieser Funktion kann man beispielsweise externe Gerät je nach SoC-Wert schalten.<br>
<img src="https://github.com/shining-man/bsc_fw/assets/35748555/48b206df-fa1c-48c5-a2d3-371c1b5bc956" width="950"><br><br>

**Zwei Beispiele hierzu:**<br><br>
<img src="https://github.com/shining-man/bsc_fw/assets/35748555/93171dc3-2868-4f6f-8d68-969c1e9e1b85" width="450"><br>


Hier triggert...<br>

* Rule0 ein Relais für einen MPPT-Ladecontroller<br>
  * <= 89% einschalten
  * &gt;= 90% ausschalten

* Rule1 ein Relais für ein Ladegerät eines Offgrid-Systems<br>
  * <= 10% einschalten
  * &gt;= 25% ausschalten

Das Ladegerät geht bei 0% an, bis die 25% erreicht sind und schaltet dann aus. Erst bei 10% und kleiner wird es wieder gestartet.<br>
Somit hat man eine Hysterese von 15%.

### Charge
Beispiel eines Ladezyklus inkl. Balancing-, Float- und Absorption-Voltage mit Hilfe des BSC und einer Visualisierung über HomeAssistant/Grafana:<br>
<img src="https://github.com/user-attachments/assets/ebbe280d-56ad-45b3-acda-88c9e37cd277" width="1300"><br>

#### Ladestrom Zell-Spannungsabhängig drosseln
Diese Einstellungen ermöglichen es, den Ladestrom zu drosseln, wenn bestimmte Zellspannungen überschritten werden. Dies hilft, die Zellen vor Überladung zu schützen.
* **Ein/Aus:** Aktivieren oder Deaktivieren der Funktion.
* **Starten bei Zellspannung größer:** Gibt die Zellspannung an, bei der die Drosselung des Ladestroms beginnt.
* **Maximale Zellspannung:** Ab dieser Zellspannung wird nur noch mit dem Mindest-Ladestrom geladen.
* **Mindest-Ladestrom:** Der niedrigste Strom, der beim Laden verwendet wird.

#### Ladestrom reduzieren bei Zelldrift
Diese Funktion reduziert den Ladestrom basierend auf der Zellspannungsdifferenz (Drift), um eine gleichmäßige Ladung der Zellen sicherzustellen.
* **Ein/Aus:** Aktivieren oder Deaktivieren der Funktion.
* **Starten bei Zellspannung größer:** Zellspannung, ab der die Reduzierung des Ladestroms beginnt.
* **Starten bei Drift größer:** Die Spannungsdifferenz zwischen Zellen, bei der die Reduzierung startet.
* **Reduzierung pro weiterer mV-Abweichung um:** Stromreduktion für jede weitere mV-Abweichung an Zellspannungsunterschied gegenüber der gesetzten Startdefinition.

#### Ladestrom reduzieren - SoC
Der Ladestrom wird reduziert, wenn der Ladezustand (State of Charge, SoC) einen bestimmten Wert überschreitet.
* **Ein/Aus:** Aktivieren oder Deaktivieren der Funktion.
* **Reduzierung ab SoC:** Der Ladezustand (SoC), ab dem der Ladestrom reduziert wird.
* **Pro 1% um x A reduzieren:** Gibt an, um wie viel der Strom pro 1% SoC reduziert werden soll.
* **Mindest-Ladestrom:** Der niedrigste Strom, der beim Laden verwendet wird.

#### Dynamische Ladespannungsbegrenzung (Beta!) 
Diese experimentelle Funktion begrenzt die Ladespannung basierend auf der Zellspannung und dem Spannungsunterschied zwischen den Zellen.
* **Ein/Aus:** Aktivieren oder Deaktivieren der Funktion.
* **Start-Zellspannung:** Zellspannung, ab der die Begrenzung aktiv wird.
* **Spannungs-Delta Min/Max:** Der maximale Unterschied zwischen der niedrigsten und höchsten Zellspannung.

#### Autobalance
Das Autobalance-Feature übernimmt die vollständige Balancierung Ihrer Akkuzellen, um eine optimale Leistung und Lebensdauer des Akkus sicherzustellen. Im Folgenden werden die wichtigsten Einstellungen und Abläufe beschrieben:
<img src="https://github.com/user-attachments/assets/39a72900-de06-498a-8872-f713c382c00a" width="950"><br><br>

**Balance-Intervall** <br>
Mit dem Parameter Balance-Intervall kann festgelegt werden, in welchen zeitlichen Abständen ein Balancing der Akkuzellen durchgeführt werden soll. Dieser Wert bestimmt, wie häufig die Balancierung aktiviert wird, um die Zellspannungen anzugleichen.

**Startkriterien** <br>
Der Balancierungsprozess beginnt automatisch, wenn der definierte Balance-Intervall abgelaufen ist und im zweiten Schritt die Start-Zellspannung erreicht wurde. Diese Startbedingungen stellen sicher, dass das Balancing unter optimalen Bedingungen durchgeführt wird.

**Balance Mindest-Zeit** <br>
Der Parameter Balance Mindest-Zeit gibt an, wie lange das Balancing mindestens durchgeführt werden soll, unabhängig davon, ob die Zellspannungen bereits ausgeglichen sind. Dies verhindert eine zu kurze Balancierungsdauer und sorgt für eine gründliche Anpassung der Zellspannungen.

**Balance-Ladespannung** <br>
Für den Balancierungsprozess wird die Ladespannung des Systems auf die vorab definierte Balance-Ladespannung angehoben. Diese Spannung sorgt dafür, dass der Balancierungsvorgang effektiv durchgeführt werden kann.

**Balance-Zellspannung** <br>
Der Parameter Balance-Zellspannung gibt an, wie hoch die Spannung der einzelnen Zellen während des Balancing-Vorgangs maximal ansteigen darf. Dies verhindert eine Überladung der Zellen und schützt das Akkusystem vor Schäden.

**Beendigung des Balancierungsprozesses** <br>
Der Vorgang wird automatisch beendet, sobald die Differenz zwischen den Zellspannungen den eingestellten Wert erreicht oder unterschreitet. Dadurch wird sichergestellt, dass alle Zellen gleichmäßig geladen sind und keine übermäßige Disparität besteht.

**Timeout** <br>
Mit dem Parameter Timeout wird festgelegt, nach welcher maximalen Zeit der Balancierungsprozess automatisch abgebrochen wird, falls die Zellspannungen nicht innerhalb des vorgesehenen Zeitrahmens ausgeglichen werden konnten. Dies schützt das System vor endlosen Balancierungszyklen.

**Nach dem Balancing** <br>
Nach Abschluss des Balancierungsprozesses wird die Ladespannung auf das Floating-Niveau abgesenkt, um den Akku im geladenen Zustand zu halten, ohne ihn weiter zu belasten.

Dieses Autobalance-Feature bietet eine automatisierte Lösung, um die Akkuzellen regelmäßig zu balancieren und damit die Effizienz und Lebensdauer des Akkus zu maximieren. <br><br>

**Hinweise**
* Nach einem Neustart des BSC ist keine Wartezeit bis zum ersten Balancing. Erst nach dem ersten Balancing startet der eingestellte Balance-Interval.
* Wenn das BSC Abends um 22:00Uhr gestartet wurde und ein Intervall von fünf Tagen eingestellt ist, wird es nicht am Morgen des fünften Tages balancieren, sondern erst am nächsten, wenn die Sonne wieder auf geht!<br>Denn das Balancen würde erst am Abend des fünften Tages scharf geschaltet werden
* Für verschiedene BMS, z.B. dem Seplos, kann die einstellbare Mindestzeit genutzt werden, um den SoC 100 zu setzen <br>

Den genauen Ablauf des Balance-Vorgangs kann mit dem MQTT-Topic "/Inverter/autoBalState" visualisiert werden.<br>
Funktion der fünf verfügbaren States:<br>

0) Autobalancing ist deaktiviert
1) BSC wartet auf den nächsten Startzeitpunkt
2) Startzeitpunkt erreicht; BSC wartet auf die Start-Zellspannung
3) Start-Zellspannung erreicht; Autoblancing ist jetzt aktiv
4) Celldif. fertig wurde erreicht, aber die Balance-Ladespannung ist noch nicht erreicht
5) Balance-Ladespannung erreicht; warten bis Mindestzeit abgelaufen

#### Charge-Current Cut-Off
Diese Funktion unterbricht den Ladestrom, wenn er für eine bestimmte Zeitspanne unterhalb einem eingestellten Strom-Wert liegt.<br>
Nach diesem Abbruch wird die bisher verwendete Soll-Lade-Spannung von der Absorption-Spannung auf die Float-Spannung gesetzt.<br>
* **Ein/Aus:** Aktivieren oder Deaktivieren der Funktion.
* **Cut-Off Time:** Zeitspanne, in der der Ladestrom unter einem bestimmten Wert liegen muss, bevor er auf 0 A gesetzt wird.
* **Cut-Off Strom:** Der Ladestrom, unterhalb dessen die Cut-Off-Zeit zu zählen beginnt.
* **Start-Zellspannung:** Zellspannung, ab der die Cut-Off-Regelung aktiv wird.

#### SoC beim Unterschreiten der Zellspannung
Diese Funktion steuert das Nachladen der Zellen basierend auf der Zellspannung.
* **Ein/Aus:** Aktivieren oder Deaktivieren der Funktion.
* **Zellspannung Ladebeginn:** Zellspannung, bei der das Nachladen startet.
* **Zellspannung Ladeende:** Zellspannung, bei der das Nachladen endet.
* **SoC:** Ladezustand, der während des Nachladens an den Wechselrichter gesendet wird.
* **Sperrzeit zwischen zwei Nachladungen:** Zeit, die zwischen zwei Nachladungen vergehen muss.

### Derzeit aktive Inverter-Drosselung
Welche eingestellte Drosselung gerade aktiv ist, können Sie mit Hilfe der Restapi einsehen.<br>
Hierzu nach der IP-Adresse des BSC "/restapi" hinzufügen (z.B. 192.168.1.100/restapi).<br>

Die dargestellten "cc_"-Werte und "dcc_"-Werte stellen den durch die jeweilige Laderegelung limitierten Strom dar.

<img src="https://github.com/user-attachments/assets/d8424bb2-ef2e-481e-b3ff-971acc029f90" width="250"><br>

Falls es nicht möglich ist, bei dem Drosselungs-Event sich die Daten anzuschauen, kann man diese auch **temporär** mit z.B. HomeAssistant aufzeichnen lassen.<br>
Hierbei ist zu beachten, dass jede Abfrage *alle* verfügbaren Daten der RestAPI beinhaltet, was sehr viel Traffic und eine hohe Belastung für den BSC bedeutet.<br>
Für die Übertragung kann man mit 0,5 bis 1s pro Paket rechnen.<br>
Folgender YAML-Code ist für solch einen Sensor nutzbar - Hier als Beispiel für eine Anzeige von "setpoint_cc":

```yaml
platform: rest
name: bscapi_setpoint_cc
resource: http://192.x.x.x/restapi
value_template: "{{ value_json['inverter']['setpoint_cc'] }}"
unit_of_measurement: "A"
state_class: "measurement"
icon: "mdi:api"
```

## Firmware-Update
Ein Firmware-Update kann direkt über das Menü angestoßen werden.<br>
Informationen zum aktuellen Release-Stand, wie auch die dazu passende Beschreibung der Änderungen wird live angezeigt.<br>
Korrekt gesetztes Netzwerk-Gateway ist für die Live-Infos vorausgesetzt.

<img src="https://github.com/shining-man/bsc_fw/assets/35748555/f6311b09-9ecc-4579-940a-a114522ed133" width="400"><br>

## Serial Debugging
Bei schwierig nachvollziehbaren Fehlern können spezielle Firmware-Versionen zur Fehlersuche bereit gestellt werden.<br>
Diese Versionen geben über die am BSC verbaute Programmier-Schnittstelle erweiterte Informationen zur Fehlereingrenzung aus.<br>
Hierzu wird die Serial0 verwendet, an die bei dem Prozess kein externes Gerät über RS485 angeschlossen werden darf.<br>
Das interne, in der WebUI erreichbare Log, ist bei diesen Versionen deaktiv geschaltet und zeigt nur die vorherigen Events der Altversion an.<br>
<br>
Um diesen Datenstream zu erfassen ist ein UART/USB Konverter mit <u>3,3V Pegel</u> und ein PC-Programm von Nöten.<br>
Als Konverter können verschiedenste Hersteller genutzt werden, gut funktionierend haben sich Adapter mit einem FT232R-Chip erwiesen. Oft funktionieren auch Adapter mit einem CP340G Chip.<br>
Adapter, die nicht für 3,3V ausgelegt sind, können den Controller irreparabel schädigen!
<br>
Anzuschließen ist der Konverter über die dreipolige Stiftleiste "J2" neben dem Prozessor.<br>
Die jeweilige Signalbezeichnung der Pins ist an der linken oberen Ecke der Platine aufgedruckt.<br>
- TX kommt hierbei an RX
- RX an TX
- GND an GND
<br>
<img src="https://github.com/user-attachments/assets/62a1bf5e-adca-410c-8617-c08acad21b83" width="400"><br>
<br>
Als PC-Programm unter Windows hat sich "Putty", "YAT" und "HTERM" bewährt.<br>
Die serielle Schnittstelle wird als "COM-Port" bezeichnet. Die richtige Nummer derer finden Sie im Windows-Gerätemanager unter "Anschlüsse (COM & LPT)".<br>
Die Datenverbindungs-Parameter sind 115200baud, 8bit, keine Parität, Ein Stoppbit.<br>
Zum Testen der Verbindung kann das BSC einmal aus und wieder eingeschaltet werden. Dabei werden Informationen an den PC gesendet.<br>
<br>

Ein kurzes **Video** dazu findet Ihr im Übrigen [hier](https://github.com/user-attachments/assets/b0e6a512-3c26-46a9-8097-2b2dcc138b87).<br>
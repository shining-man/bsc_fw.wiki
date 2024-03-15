# Info-Videos zum BSC
[www.youtube.com/@shining-man](http://www.youtube.com/@shining-man)

# Hardware Voraussetzung 
Um alle Funktionen nutzen zu können ist die zum BSC zugehörige Hardware erforderlich:<br>
Links:<br>
* [BSC Hardware](https://github.com/shining-man/bsc_hw)<br>
* [Stromlaufplan](https://github.com/shining-man/bsc_hw/blob/main/circuit.pdf?raw=true "Stromlaufplan")

Zum erstmaligen Testen kann auch ein ESP32-Dev-Kit genutzt werden.<br>
NodeMCUs von verschiedenen Herstellern mit einem ESP32-DOWx (z.B. ESP-WROOM-32) Chipsatz wie z.B. "Berrybase NMCU-ESP32" sind kompatibel.<br>
Hierbei ist zu beachten, dass je nach Anschluss an externe Hardware evtl. passende Pegelwandler einzusetzen sind!<br>
-> Aus einem ESP32 kommt eine UART mit 3,3V Pegel - Kein RS485! Dies kann unter Umständen den Controller oder die Zielhardware zerstören.


## Techtalk über mögliche Anschlussmöglichkeiten
Zu finden über folgenden [Link](https://youtu.be/zwu_jJifkF4?si=2ktcM57JjkR39Dph).

## Stromversorgung
* Der Betrieb der BSC-Hardware 2.4 ist in der Auslieferung für 5V ausgelegt<br>
Bei Bedarf ist es möglich die Spannungsversorgung auf mehr als 5V zu erweitern (z.B. 12V / 24V).
* Die Spannungsversorgung kann redundant erfolgen.<br>
Hierzu gibt es zwei separate Eingänge.<br>
Um zu definieren welche Spannungsquelle die Primärspannungsquelle ist, sollte diese 0,1V/0,2V höher eingestellt werden.

### Folgende Bedingungen sind zu erfüllen
  * JP28[Versorgungsspannung für die BSC-Komponenten] ist gebrückt und muss für höhere Versorgungsspannungen größer 5V getrennt werden
  * JP29 [Relais-Spannungsversorgung]
    * beim Einsatz von 5V Relais ist keine Änderung an diesem Jumper notwendig
    * beim Einsatz von 12V Relais die Verbindung 2-1 trennen und 3-2 mit dem Lötkolben überbrücken<br>
      Hinweis: Beim BSC V2.3 ist die Beschriftung der Jumper von JP29 falsch! Aufgedruckt ist 1 links, aber 1 ist auf der rechten Seite.
  * U19 ist für eine höhere Versorgungsspannung größer 5V mit einem DC-DC Wandler zu bestücken 
    * bis 27V Eingangsspannung kann z.B. LMO78_05-1.0 verwendet werden. 
	* ansonsten ist ein passender DC-DC Wandler abhängig von der Eingangsspannung zu verwenden
	* Der viereckige Lötpunkt bei U19 ist der 5V Ausgang des DC/DC Wandlers. Auf Polarität achten!
    * Wenn 5V Relais verwendet werden, bitte beachten, dass diese durch den Spannungsregler U19 mitversorgt werden, daher >1A DC-DC Wandler verwenden
    * Hier ein Beispiel der U19 Bestückung:<br>
_<img src="https://github.com/shining-man/bsc_fw/assets/35748555/ddfbbd90-d21a-4aec-afb4-b1d45bc185b6" width="600">

  * **Hardware BSC 2.3**: Aufgrund eines Designproblems wurde CAN-GND nicht auf den Stecker X1 gelegt, nicht den 3,3V GND auf Pin1 von X1
    verwenden! Bitte CAN-GND von Pin3 des PS1 DC/DC Wandlers mittels angelötetem Kabel abgreifen. CAN-High und CAN-Low liegen auf X1 und können 
    dort angeschlossen werden.
![](https://github.com/SladeTheLeveller/BSC/blob/main/IMG_20240303_151940.jpg)


### Wie trennt man Lötjumper
Hierzu müssen teilweise die in der Auslieferung gesetzten Lötjumper mechanisch entfernt werden.<br>
Dies geschieht am Besten mit einem "Dremel", der nur an der Oberfläche die Kupferschicht entfernt.<br>
Vorsicht! Es gibt weitere Kupferschichten innerhalb der Platine, diese dürfen natürlich nicht verletzt werden.<br>
<img src="https://github.com/shining-man/bsc_fw/assets/35748555/1f0440d4-860c-4d35-8ceb-fcb451247c42" width="600">

# Flashen des ESP32-Modus
* Für die Erstinbetriebnahme muss das firmware.bin File manuell geflasht werden.<br>
Die aktuellen Releases findet man [hier](https://github.com/shining-man/bsc_fw/releases).<br>
Bei der BSC-Hardware muss hierzu auf der dreipoligen Stiftleiste J2 (links oben auf dem Board; mit "Prog" beschriftet) ein USB-Seriell Konverter mit **3,3V-Pegel** angeschlossen werden.<br>
Ein 5V-Konverter kann den Controller schädigen.<br>

Bei den ESP32-Dev-Boards ist meistens direkt ein USB-Port vorhanden. Spätere Updates können über die Weboberfläche gemacht werden.
* Vor dem Flashen der Firmware muss das Board in den Download-Modus versetzt werden. Hierzu die Spannungsversorgung trennnen, dem Jumper J4 stecken und die Spannungsversorgung wieder einschalten. Nach erfolgreichem Flashen muss der Jumper J4 wieder entfernt werden, damit das Board normal anläuft.
* Wenn PCB Version >= V2.3: Der Jumper J6 darf während des Flashens nicht gesteckt werden, muss aber anschließend wieder gesteckt werden.

## Nutzen des Hersteller-Download-Tools (only Windows)
* Die Software zum Flashen (Flash Download Tools) kann von der Hersteller-Webseite des ESP32 bezogen werden.<br>
Link: https://www.espressif.com/en/support/download/other-tools
  * Die Einstellungen in dem Download-Tool wie in den folgenden Screenshot zu sehen vornehmen:<br>
![bsc](https://github.com/shining-man/bsc_fw/blob/main/doc/ESP32_DOWNLOAD_TOOL_01.png?raw=true)<br>
![bsc](https://github.com/shining-man/bsc_fw/blob/main/doc/ESP32_DOWNLOAD_TOOL_02.png?raw=true)
  * Den Upload-Vorgang mit einem Klick auf "Start" starten

## Flashen mit dem esptool (Linux, Windows)
`esptool.py  --port /dev/ttyUSB0 --chip auto write_flash -ff 80m -fm dio 0x01000 bootloader.bin 0x08000 partitions.bin  0x0e000 boot_app0.bin 0x10000 firmware.bin`

## Verbinden mit dem BSC
* Nach dem Flashen der Firmware stellt der BSC einen Accesspoint mit dem Namen BSC zur Verfügung.
* Nach dem Verbinden mit dem Accesspoint ist der BSC unter der IP-Adresse 192.168.4.1 oder bsc.info erreichbar und kann konfiguriert werden.

# Funktionsprinzip der Überwachungsfunktionen
Für jeden zu überwachenden Wert, dies kann z.B. eine Temperatur, eine Spannung, ... sein, kann ein Trigger eingestellt werden, der im Gefahrenfall aktiv wird. Dieser Trigger löst erst einmal keine weitere Aktion aus. Es kann jetzt aber wiederum eingestellt werden, dass das Relais x schalten soll, wenn Trigger x aktiv wird, oder dass der Wechselrichter seinen Ladestrom auf 0 A einstellen soll, wenn Trigger x aktiv wird. Durch diese Logik lässt sich eine flexible Kombination von Trigger-Gebern und Trigger-Nehmern zu. Maximal stehen 10 interne Trigger zur Verfügung.

Ein Beispiel:
Wenn die Temperatursensoren 2 oder 3 eine Temperatur von 30 °C überschreiten, dann soll Trigger 1 aktiv werden. Für das Relais 1 wurde eingestellt, dass es schaltet, wenn Trigger 1 aktiv wird um einen Lüfter zu aktivieren. Gleichzeitig kann ich aber auch einstellen, dass bei Trigger 1 der Wechselrichter seinen Ladestrom reduziert, da er für die hohe Wärmebelastung verantwortlich ist.

# Web UI
## Allgemeines
Es gibt zwei Version des WebUI's. Das Standart WebUI und ein WebUI für Unterstützer. 
Das WebUI für Unterstützer kann in den Systemeinstellungen mit dem Hacken "Ich bin Unterstützer" aktiviert werden. Aber bitte auch nur aktivieren, wenn ihr Unterstützer seit.

![grafik](https://github.com/shining-man/bsc_fw/assets/109786660/d43fba32-99eb-4291-b4db-2313242acaaa)

Im weiteren ist das neue WebUI angebildet.

## Allgemeine Informationen zur Bedienung
**Speichern der Einstellungen**<br>
Das Speichern unterscheidet sich in den WebUI's.<br>

Standart WebUI:<br>
Die geänderten Einstellungen können mit dem „S"-Button, der in jeder Zeile der Einstellungen ist, gespeichert werden.
Zu beachten ist, dass auch nur die Einstellung in der jeweiligen Zeile des „S"-Button gespeichert wird.<br>

WebUI für Unterstützer:<br>
Hier können alle Änderungen über den "Save"-Button in der Headline gespeichert werden. Es muss nicht jeder Änderung einzeln gespeichert werden.

## Dashboard
Nach dem Aufrufen der Webseite (über die IP oder bsc.info) kommt als Startseite das Dashboard mit ein paar grundlegenden Informationen.<br>
Über das seitliche Menü kann man zu den jeweiligen Funktionen navigieren.<br>
Folgend sieht man das erweiterte Menü des BSC, das als "Unterstützer" erreichbar ist.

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
Sobald MQTT aktiviert ist und die zugehörige IP-Adresse und der Port eingestellt ist, sendet der BSC zyklisch die Daten an den MQTT-Broker.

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
Hier wird erst einmal nur eingestellt, was an welchem Serialen Port angeschlossen ist.<br>
Die Daten stehen dem System jetzt intern zur Verfügung und es kann z.B. bei den Alarmregeln darauf zugegriffen werden.<br>

**Zuordnung (Software => Hardware)**
* Serial 0 => U1
* Serial 1 => U2
* Serial 2 => U3

Alle weiteren dargestellten Schnittstellen sind nur mit angeschlossener Serial-Extension nutzbar.<br>

**Unterstütze Hardware<br>**
<img src="https://github.com/shining-man/bsc_fw/assets/35748555/c27dd43c-e649-454e-b0de-3b7c2cfa2663" width="400"><br>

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
<img src="https://github.com/shining-man/bsc_fw/assets/35748555/bc729346-b291-4ecf-8054-04cfee69ba9e" width="950"><br>
Hier können die Daten von den Bluetooth und Serial BMS/Balancer überwacht werden. Folgende Überwachungsfunktionen sind vorhanden:<br>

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
<img src="https://github.com/shining-man/bsc_fw/assets/35748555/8cd0fb75-0360-4da1-af3e-84b9b319aa38" width="950"><br>

In dieser Sektion können Sie neben der Definierung des angeschlossenen Inverters, das Lade- und Entladehandling definieren.<br>
Alle prozentualen Limitierungen werden auf die in der Kategorie "Basisdaten" eingestellten Werte angewendet.<br>
Das "DEYE" genannte CAN-Bus-Protokoll ist kompatibel mit allen Pylontech kompatiblen Geräten wie z.B. auch Growatt.<br>
Weiterhin kann mit der Funktion "Trigger bei SoC" externe Gerät je nach SoC-Wert geschalten werden.<br>

Welche eingestellte Drosselung gerade aktiv ist, können Sie mit Hilfe der Restapi einsehen.<br>
Hierzu nach der IP-Adresse des BSC "/restapi" hinzufügen (z.B. 192.168.1.100/restapi).<br>

Die Werte "setpointcc" (Ladestrom) und "setpoint_dcc" (Entladestrom) sind in mA dargestellt und müssen für auf Ampere zu kommen durch 10 geteilt werden.<br>
Die dargestellten "cc_"-Werte und "dc_"-Werte stellen den durch die jeweilige Laderegelung limitierten Strom dar.

<img src="https://github.com/shining-man/bsc_fw/assets/35748555/80e138f7-1811-4c1f-a88c-5052e01e40eb" width="350"><br>

### Trigger bei SoC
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

## Firmware-Update
Ein Firmware-Update kann direkt über das Menü angestoßen werden.<br>
Informationen zum aktuellen Release-Stand, wie auch die dazu passende Beschreibung der Änderungen wird live angezeigt.<br>
Korrekt gesetztes Netzwerk-Gateway ist für die Live-Infos vorausgesetzt.

<img src="https://github.com/shining-man/bsc_fw/assets/35748555/f6311b09-9ecc-4579-940a-a114522ed133" width="400"><br>
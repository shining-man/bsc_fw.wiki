# Hardware Voraussetzung 
Um alle Funktionen nutzen zu können ist die zum BSC zugehörige Hardware erforderlich:<br>
Links:<br>
* [BSC Hardware](https://github.com/shining-man/bsc_hw)<br>
* [Stromlaufplan](https://github.com/shining-man/bsc_hw/blob/main/circuit.pdf?raw=true "Stromlaufplan")

Zum Testen kann aber auch ein ESP32-Dev-Kit (z.B. ein NodeMCU mit einem ESP-WROOM-32) genutzt werden.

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
![dc-dc-wandler](https://github.com/shining-man/bsc_fw/assets/28876168/d739e27c-02e6-4883-984e-d27cd2ce8513)

### Wie trennt man Lötjumper
Hierzu müssen teilweise die in der Auslieferung gesetzten Lötjumper mechanisch entfernt werden.<br>
Dies geschieht am Besten mit einem "Dremel", der nur an der Oberfläche die Kupferschicht entfernt.<br>
Vorsicht! Es gibt weitere Kupferschichten innerhalb der Platine, diese dürfen natürlich nicht verletzt werden.
![loetjumper](https://github.com/shining-man/bsc_fw/assets/35748555/1f0440d4-860c-4d35-8ceb-fcb451247c42)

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
## Allgemeine Informationen zur Bedienung
**Speichern der Einstellungen**
Die geänderten Einstellungen können mit dem „S"-Button, der in jeder Zeile der Einstellungen ist, gespeichert werden.
Zu beachten ist, dass auch nur die Einstellung in der jeweiligen Zeile des „S"-Button gespeichert wird.

## Dashboard
Nach dem Aufrufen der Webseite (über die IP oder bsc.info) kommt als Startseite das Dashboard mit ein paar grundlegenden Informationen.

![bsc](https://github.com/shining-man/bsc_fw/blob/main/doc/01_main.png?raw=true)<br><br>

| Kachel  | Beschreibung |
| ------------- | ------------- |
| System  | Solange auf der Kachel „running" steht, laufen die einzelnen Tasks fehlerfrei. <br>Sollte ein interner Task seine vorgegebene maximale Zykluszeit überschreiten <br>kommt hier ein Fehler mit der zugehörigen Tasknummer.  |
| MQTT  | Gibt an, ob eine Verbindung zu dem MQTT Broker besteht  |
| Free Heap  | Zeigt den freien Heap und den jemals niedrigsten freien Heap seit Systemstart an  |
| Trigger | Status der Trigger; 0=kein Trigger, 1=Trigger |
| Einstellungen  | Hier geht es zu den Einstellungen  |

## Einstellungen
![bsc](https://github.com/shining-man/bsc_fw/blob/main/doc/02_settings.png?raw=true)

## System
![bsc](https://github.com/shining-man/bsc_fw/blob/main/doc/03_settings_system.png?raw=true)<br>

Sobald MQTT aktiviert ist und die zugehörige IP-Adresse und der Port eingestellt ist, sendet der BSC zyklisch die Daten an den MQTT-Broker.

## Schnittstellen
In den Schnittstellen Einstellungen wird erst einmal nur eingestellt was an welcher Schnittstelle angeschlossen ist.
Hier wird **nicht** eingestellt was z.B. mit den Daten von einem BMS oder Balancer passieren soll, oder wann der Relais-Ausgang 
schalten soll. Dies wird dann bei den Einstellungen zu den Alarmregeln oder dem Wechselrichter gemacht.

![bsc](https://github.com/shining-man/bsc_fw/blob/main/doc/04_settings_interfaces.png?raw=true)

### Schnittstellen - Digitalausgänge
![bsc](https://github.com/shining-man/bsc_fw/blob/main/doc/05_settings_interfaces_do.png?raw=true)<br>
Hier können die grundlegenden Einstellungen zu den Digitalausgängen vorgenommen werden.
* **Auslösung bei**
<br>Hier wird angegeben bei welchem kommenden Trigger das Relais schalten soll
* **Auslöseverhalten**
  * Permanent: Das Relais bleibt angezogen, solange der Trigger ansteht
  * Impuls: Das Relais schaltet für eine Dauer von x ms. Die Impulsdauer wird unter "Impulsdauer" eingestellt.
* **Impulsdauer**
<br>Hier wird die Impulsdauer eingestellt, wenn bei dem Auslöseverhalten "Impuls" eingestellt wurde.
* **Verzögerung**
<br>Gibt an um wie viel Sekunden das Schalten des Relais bei einem kommenden Trigger verzögert werden soll.

Die Logik mit den Triggern zieht sich durch das gesamte System. Es gibt Trigger-Geber, z.B. die Digitaleingänge<br>und es gibt Trigger-Nehmer, z.B. die Digitalausgänge.

### Schnittstellen - Digitaleingänge
![bsc](https://github.com/shining-man/bsc_fw/blob/main/doc/06_settings_interfaces_di.png?raw=true)<br>
Hier können die grundlegenden Einstellungen zu den Digitaleingängen vorgenommen werden.
* **Eingang invertieren**
<br>Hier kann der Eingang invertiert werden
* **Weiterleiten an**
<br>Hier kann der Trigger eingestellt werden, auf den der Eingang geht. <br>Wenn der Eingang High wird, dann wird der hier eingestellte Trigger aktiv.<br>Ist der Eingang invertiert, dann wird bei einem Low am Eingang der Trigger aktiv.
 
### Schnittstellen - Serial
![bsc](https://github.com/shining-man/bsc_fw/blob/main/doc/07_settings_interfaces_serial.png?raw=true)<br>
Hier wird erst einmal nur eingestellt, was an welchem Serialen Port angeschlossen ist.<br>
Die Daten stehen dem System jetzt intern zur Verfügung und es kann z.B. bei den Alarmregeln darauf zugegriffen werden.<br>

Zuordnung (Software => Hardware):
* Serial 0 => U1
* Serial 1 => U2
* Serial 2 => U3


Unterstütze Hardware:
* JBD BMS (IN)

Das (IN) gibt an, dass er sich um einen Eingang handelt, d.h. der Controller holt sich die Daten vom angeschlossenen Device.

### Schnittstellen - Onewire
![bsc](https://github.com/shining-man/bsc_fw/blob/main/doc/08_settings_interfaces_ow.png?raw=true)<br>
Hier werden die Adressen der Onewire Temperatursensoren festgelegt.<br>
Der Controller scannt, sobald diese Onewire- Konfigurationsseite aufgerufen ist, zyklisch den Bus nach Onewire-Devices <br>
und zeigt diese am  unteren Ende der Seite an. Die Fett dargestellten Devices sind neue Devices, die noch nicht <br>
in der Onewire-Konfigurationsseite gespeichert sind. Dadurch lassen sich neu angeschlossene Sensoren leichter identifizieren.<br>

![bsc](https://github.com/shining-man/bsc_fw/blob/main/doc/09_settings_interfaces_ow2.png?raw=true)

### Schnittstellen – Onewire II
![bsc](https://github.com/shining-man/bsc_fw/blob/main/doc/10_settings_interfaces_ow3.png?raw=true)<br>
Hier kann ein Offset zu den jeweiligen Onewire-Temperatursensoren eingestellt werden.

### Schnittstellen - Bluetooth
![bsc](https://github.com/shining-man/bsc_fw/blob/main/doc/11_settings_interfaces_bt.png?raw=true)<br>
Hier können bis zu 5 Bluetooth Devices festgelegt werden, von denen der Controller Daten holt.<br>
Dazu muss der Device-Typ und die MAC-Adresse (in Kleinbuchstaben) eingestellt werden.<br>

Der Controller scannt, sobald diese Konfigurationsseite aufgerufen ist, zyklisch nach neuen BT-Devices <br>
und zeigt die letzten 5 gefundenen am unteren Ende der Seite an.<br>

Unterstützte Hardware:
* NEEY Balancer 4A

## Alarmregeln 
In den Alarmregeln kann jetzt eingestellt werden, welche Daten von welchen Devices überwacht werden sollen.<br>

**Allgemeine Informationen**<br>
BMS 0 bis 4 sind die fünf Bluetooth-Devices.<br>
BMS 5 bis 7 sind die drei Seriellen-Devices.<br>
Die Zählung bleibt immer gleich, egal ob alle Devices belegt sind.<br>
<br>
![bsc](https://github.com/shining-man/bsc_fw/blob/main/doc/12_settings_alarmrules.png?raw=true)

### Alarmregeln - BMS
![bsc](https://github.com/shining-man/bsc_fw/blob/main/doc/13_settings_alarmrules_bms.png?raw=true)<br>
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
![bsc](https://github.com/shining-man/bsc_fw/blob/main/doc/14_settings_alarmrules_temp.png?raw=true)<br>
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
![bsc](https://github.com/shining-man/bsc_fw/blob/main/doc/15_settings_inverter.png?raw=true)<br>

In dieser Sektion können Sie neben der Definierung des angeschlossenen Inverters, das Lade- und Entladehandling definieren.<br>
Alle prozentualen Limitierungen werden auf die in der Kategorie "Basisdaten" eingestellten Werte angewendet.

## Update 
![bsc](https://github.com/shining-man/bsc_fw/blob/main/doc/16_settings_update.png?raw=true)<br>
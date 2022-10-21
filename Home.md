# Hardware Voraussetzung 
Um alle Funktionen nutzen zu können ist die zum BSC zugehörige Hardware erforderlich:<br>
Link zur BSC Hardware: https://github.com/shining-man/bsc_hw <br>
[Stromlaufplan](https://github.com/shining-man/bsc_hw/blob/main/circuit.pdf?raw=true "Stromlaufplan")

Zum Testen kann aber auch ein ESP32-Dev-Kit (z.B. ein NodeMCU mit einem ESP-WROOM-32) genutzt werden.

# Inbetriebnahme
* Für die Erstinbetriebnahme muss das firmware.bin File manuell geflasht werden. Bei der BSC-Hardware muss hierzu auf der dreipoligen Stiftleiste J2 (links oben auf dem Board; mit "Prog" beschriftet) ein USB-Seriell Konverter angeschlossen werden. Bei den ESP32-Dev-Boards ist meistens direkt ein USB-Port vorhanden. Spätere Updates können über die Weboberfläche gemacht werden.
* Die Software zum Flashen (Flash Download Tools) kann von der Hersteller-Webseite des ESP32 bezogen werden.<br>
Link: https://www.espressif.com/en/support/download/other-tools
  * Die Einstellungen in dem Download-Tool wie in den folgenden Screenshot zu sehen vornehmen:<br>
![bsc](https://github.com/shining-man/bsc_fw/blob/main/doc/ESP32_DOWNLOAD_TOOL_01.png?raw=true)<br>
![bsc](https://github.com/shining-man/bsc_fw/blob/main/doc/ESP32_DOWNLOAD_TOOL_02.png?raw=true)
  * Den Upload-Vorgang mit einem Klick auf "Start" starten

* Nach dem Flashen stellt der BSC einen Accesspoint mit dem Namen BSC zur Verfügung.
* Nach dem Verbinden mit dem Accesspoint ist der BSC unter der IP-Adresse 192.168.4.1 oder bsc.info erreichbar und kann konfiguriert werden.

# Funktionsprinzip der Überwachungsfunktionen
Für jeden zu überwachenden Wert, dies kann z.B. eine Temperatur, eine Spannung, ... sein, kann ein Alarm eingestellt werden, der im Gefahrenfall aktiv wird. Dieser Alarm löst erst einmal keine weitere Aktion aus. Es kann jetzt aber wiederum eingestellt werden, dass das Relais x schalten soll, wenn Alarm x aktiv wird, oder dass der Wechselrichter seinen Ladestrom auf 0 A einstellen soll, wenn Alarm x aktiv wird. Durch diese Logik lässt sich eine flexible Kombination von Alam-Gebern und Alarm-Nehmern zu. Maximal stehen 10 interne Alarme zur Verfügung.

Ein Beispiel:
Wenn die Temperatursensoren 2 oder 3 eine Temperatur von 30 °C überschreiten, dann soll Alarm 1 aktiv werden. Für das Relais 1 wurde eingestellt, dass es schaltet, wenn Alarm 1 aktiv wird um einen Lüfter zu aktivieren. Gleichzeitig kann ich aber auch einstellen, dass bei Alarm 1 der Wechselrichter seinen Ladestrom reduziert, da er für die hohe Wärmebelastung verantwortlich ist.

# Dashboard 
Nach dem Aufrufen der Webseite (über die IP oder bsc.info) kommt als Startseite das Dashboard mit ein paar grundlegenden Informationen.

![bsc](https://github.com/shining-man/bsc_fw/blob/main/doc/01_main.png?raw=true)

Kacheln:
* System: Solange auf der Kachel „running“ steht, laufen die einzelnen Tasks fehlerfrei. Sollte ein interner Task seine vorgegebene maximale Zykluszeit überschreiten kommt hier ein Fehler mit der zugehörigen Tasknummer.
* MQTT: Gibt an, ob eine Verbindung zu dem MQTT Broker besteht
* Free Heap: Zeigt den freien Heap und den jemals niedrigsten freien Heap seit Systemstart an
* Alarme: Status der Alarme; 0=kein Alarm, 1=Alarm
* Einstellungen: Hier geht es zu den Einstellungen

# Konfiguration
![bsc](https://github.com/shining-man/bsc_fw/blob/main/doc/02_settings.png?raw=true)

**Speichern der Einstellungen**
Die geänderten Einstellungen können mit dem „S“-Button, der in jeder Zeile der Einstellungen ist, gespeichert werden. Zu beachten ist, dass auch nur die Einstellung in der jeweiligen Zeile des „S“-Button gespeichert wird.

## System 
![bsc](https://github.com/shining-man/bsc_fw/blob/main/doc/03_settings_system.png?raw=true)

Sobald MQTT aktiviert ist und die zugehörige IP-Adresse und der Port eingestellt ist, sendet der BSC zyklisch die Daten an den MQTT-Broker.

## Schnittstellen 
![bsc](https://github.com/shining-man/bsc_fw/blob/main/doc/04_settings_interfaces.png?raw=true)

### Schnittstellen - Digitalausgänge
![bsc](https://github.com/shining-man/bsc_fw/blob/main/doc/05_settings_interfaces_do.png?raw=true)

### Schnittstellen - Digitaleingänge
![bsc](https://github.com/shining-man/bsc_fw/blob/main/doc/06_settings_interfaces_di.png?raw=true)

### Schnittstellen - Serial
![bsc](https://github.com/shining-man/bsc_fw/blob/main/doc/07_settings_interfaces_serial.png?raw=true)

### Schnittstellen - Onewire
![bsc](https://github.com/shining-man/bsc_fw/blob/main/doc/08_settings_interfaces_ow.png?raw=true)

Der BSC scannt, sobald diese Konfigurationsseite aufgerufen ist, zyklisch den Bus nach ow-Devices und zeigt diese am  unteren Ende der Seite an. Die Fett dargestellten Devices sind neue Devices, die noch nicht im BSC gespeichert sind.

![bsc](https://github.com/shining-man/bsc_fw/blob/main/doc/09_settings_interfaces_ow2.png?raw=true)

### Schnittstellen – Onewire II
![bsc](https://github.com/shining-man/bsc_fw/blob/main/doc/10_settings_interfaces_ow3.png?raw=true)

### Schnittstellen - Bluetooth
![bsc](https://github.com/shining-man/bsc_fw/blob/main/doc/11_settings_interfaces_bt.png?raw=true)

Der BSC scannt, sobald diese Konfigurationsseite aufgerufen ist, zyklisch nach neuen BT-Devices und zeigt die letzten 5 am unteren Ende der Seite an.

## Alarmregeln 
![bsc](https://github.com/shining-man/bsc_fw/blob/main/doc/12_settings_alarmrules.png?raw=true)
![bsc](https://github.com/shining-man/bsc_fw/blob/main/doc/13_settings_alarmrules_bms.png?raw=true)
![bsc](https://github.com/shining-man/bsc_fw/blob/main/doc/14_settings_alarmrules_temp.png?raw=true)


## Wechselrichter 
![bsc](https://github.com/shining-man/bsc_fw/blob/main/doc/15_settings_inverter.png?raw=true)


## Update 
![bsc](https://github.com/shining-man/bsc_fw/blob/main/doc/16_settings_update.png?raw=true)











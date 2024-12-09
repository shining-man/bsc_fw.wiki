# Info-Videos zum BSC

[www.youtube.com/@shining-man](http://www.youtube.com/@shining-man)   

# Systemüberblick

Der BSC ist eine frei konfigurierbarer Controller, welcher eine Schnittstelle zwischen den verschiedenen Komponenten eines DIY Batteriesystems realisiert. Er kann eine Vielzahl an Kontroll- und Überwachungsaufgaben übernehmen, unter anderem die zentrale Ladesteuerung des Speichersystems oder die Realisierung einer zweiten Sicherheitsebene neben des BMS.

![image](https://github.com/user-attachments/assets/2d774ade-1c84-4e55-8f24-91bdaff608ad)

**Dargestellte Komponenten:**
* **BSC:** das Gerät besteht aus einer Platine und der darauf laufenden Software. Er besitzt verschiedenste Schnittstellen, um mit den externen Komponenten kommunizieren zu können (WLAN, Bluetooth, RS485, CAN-Bus, Onewire, digitale Ein- und Ausgänge, sowie einen Analogeingang)
* **Display:** optional kann an den BSC ein Display angeschlossen werden, welches über einen I2C-Bus mit dem BSC kommuniziert. Weitere Informationen finden sich unter https://github.com/shining-man/bsc_fw/wiki/02-Hardware#display-nutzung. Es bietet sich an, BSC und Display im folgenden Gehäuse zu betreiben: https://bsc-shop.com/produkt-kategorie/gehaeuse/
* **Serial Extension:** der BSC besitzt 3 RS485 Schnittstellen für den Anschluss von BMS. Falls weitere benötigt werden, kann das Serial Extension Board an den BSC angeschlossen werden um 8 weitere RS485 Schnittstellen zu erhalten. Siehe https://github.com/shining-man/bsc_extension_serial 
* **BMS:** Verschiedene BMS können über RS485, CAN, oder Bluetooth verbunden werden. Von diesen werden dann aktuelle Zustandsinformationen der Batterien, wie Zellspannungen, SOC oder Temperaturen abgerufen. Siehe https://github.com/shining-man/bsc_fw/wiki/21-BMS
* **Temperatursensoren:** Es können zusätzliche Temperatursensoren über Onewire oder Digital- bzw. Analogeingänge angeschlossen werden, welche die Informationen des angeschlossenen BMS ergänzen. Siehe TODO
* **Balancer:** Balancer von NEEY können vom BSC angesteuert werden, inklusive Abruf der aktuellen Zustandsinformationen und Steuerung des Balancers. Siehe TODO
* **Inverter:** Der BSC kommuniziert mit verschiedenen Wechselrichtern über CAN-Bus, wie z.B. Victron, Solis oder DEYE. Dabei kann der aktuelle Batteriezustand gemeldet werden, und auch Konfigurationsparameter, wie z.B. zur Ladesteuerung, gesetzt werden. Siehe https://github.com/shining-man/bsc_fw/wiki/20-Wechselrichter
* **MQTT Broker:** Alle Zustandsdaten können zusätzlich über WLAN an einen MQTT Broker gesendet werden, um diese langfristig zu speichern und zu visualisieren (z.B. über Grafana). Siehe https://github.com/shining-man/bsc_fw/wiki/30-MQTT

**Verfügbare Schnittstellen:**
* **WLAN:** Zugriff auf das BSC-Webinterface, Übertragung von MQTT-Daten
* **Bluetooth:** Abruf von BMS-Daten (JK), Kommunikation mit NEEY-Balancer
* **RS485:** Abruf von BMS-Daten
* **CAN Bus:** Abruf von BMS-Daten, Kommunikation mit Wechselrichtern
* **Onewire:** Abruf von Sensordaten, wie z.B. Temperatursensoren
* **Digitale Eingänge:** Empfang von digitalen Sensordaten über einen galvanisch getrennten Eingang
* **Analoger Eingang:** Empfang von analogen Sensordaten  über einen galvanisch getrenten Eingang
* **Digitale Ausgänge:** Steuerung von externen Geräten über Relais


# Inhalt des Wikis
Für erste Informationen und die Inbetriebnahme zuerst folgende Kapitel lesen:   
[02 Hardware](https://github.com/shining-man/bsc_fw/wiki/02-Hardware)   
[03 Software](https://github.com/shining-man/bsc_fw/wiki/03-Software)
<br>
<br>
Wer die BSC Software ohne orginale Hardware testen möchte, sollte das Kapitel 
[40 BSC-Test ohne orig. Hardware](https://github.com/shining-man/bsc_fw/wiki/40-BSC%E2%80%90Test-ohne-orig.-Hardware) lesen.
<br>
<br>
Hochrüstungen oder häufige Probleme sind im Kapitel [10-Troubleshooting](https://github.com/shining-man/bsc_fw/wiki/10-Troubleshooting) beschrieben.

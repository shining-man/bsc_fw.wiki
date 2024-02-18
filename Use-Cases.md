Auf dieser Seite beschreibe ich ein paar Anwendungsfälle. Dies soll die ersten Schritte mit dem Controller erleichtern.

# Daten von einem Bluetooth BMS/Balancer per MQTT senden
In den Einstellungen (Einstellungen → System) muss MQTT aktivieren werden. Hierfür muss in das Feld „MQTT Server IP“ die Server des MQTT Brokers und in das Feld „MQTT Port“ der Port des MQTT Brokers, eingetragen werden. Anschließend „MQTT enable“ aktivieren. Die Einstellungen jeweils mit dem S-Button speichern.

Anschließend muss noch ein Bluetooth Gerät dem System hinzugefügt werden, von dem die Daten gesendet werden sollen. Prinzipiell ist es so, dass jedes verbundene Bluetooth Gerät seine Daten automatisch über MQTT versendet, wenn MQTT aktiviert wurde.<br>
Um ein BT-Device zu verbinden, muss es in den Einstellungen (Einstellungen → Schnittstellen → Bluetooth) festgelegt werden.<br>
Sobald die Einstellungsseite (Einstellungen → Schnittstellen → Bluetooth) aufgerufen wird, wird automatisch nach Bluetooth Geräten in der Umgebung gesucht. Die gefundenen Geräte werden am Ende der Einstellungsseite angezeigt.
Wenn das Gerät, das verbunden werden soll, gefunden wurde, die MAC Adresse von diesem im Feld „MAC-Adresse“ eingeben und in der Combobox „Bluetooth“ den gewünschten Gerätetyp auswählen. Die Einstellungen jeweils wieder mit dem S-Button speichern.<br>
Nach dem Speichern der Daten wird das Gerät automatisch verbunden.

Jetzt sollte sich der Controller mit dem MQTT-Broker verbinden, was dann auch auf dem Dashboard angezeigt wird. Sobald die Verbindung zum MQTT-Broker besteht, sollte der Controller automatisch die Daten zum MQTT-Broker senden.

Kurzfassung:
* MQTT aktivieren (Einstellungen → System)
  * MQTT Server IP und Port festlegen
  * „MQTT enable“ aktivieren
* Bluetooth Gerät festlegen (Einstellungen → Schnittstellen → Bluetooth)
  * MAC-Adresse eintragen
  * Geräte-Typ auswählen
* Wenn die Verbindung zum MQTT-Broker nicht automatisch aufgebaut wird, den Controller neu starten (Einstellungen → Reboot)

Troubleshooting:<br>
Wenn keine Verbindung zum MQTT-Broker zustande kommt, dann hilft es in den Einstellungen mit „Reboot“ den Controller neu zu starten.

# Seplos BMS (Anschlussmöglichkeiten)

Der BSC unterstützt sowohl den Anschluss eines einzigen Seplos Gerätes als auch die Seplos Daisy-Chain, in der mehrere Systeme parallel geschaltet werden können. Dabei wird nur ein serieller Anschluss am BSC verbraucht. 

Bedingungen / Tipps:
* In der Seplos Software ist die automatische Adressierung deaktiviert (Upload Parameter -> auf der rechten Seite ganz nach unten)
* Bei Verwendung einer Daisy-Chain sind die DIP Switch auf RS485 Konfiguration zu schalten
* Bei Verwendung einer Daisy-Chain muss serial2 am BSC verwendet werden.
  * HW 2.3: PINs X2.6, X2.7 und X2.8 benutzen
  * HW 2.4: Hierzu den RJ45 Port oder die PINs X2.7, X2.8 und X2.9 benutzen
* J6 am BSC stecken (brücken)
* Jedes Seplos Pack erhält eine fortlaufende Nummer beginnend mit serial2(Pack1), serial3(Pack2) und so weiter.

Nachfolgend werden die Anschlussmöglichkeiten grafisch dargestellt:

![BSC-Seplos-Single-Config](https://github.com/shining-man/bsc_fw/assets/28876168/b2f719eb-5827-44ff-917c-3366956a5262)

![BSC-Seplos-Multi-Config](https://github.com/shining-man/bsc_fw/assets/28876168/10e42f84-4c3d-47b4-b7b1-71515bf6e921)

# Sylcin BMS

Anschluss von mehreren Akkus über Serial 2 vom BSC ist möglich. 

* Die Adressierung 1 aufwärts (ohne lücken) über die Dipschalter einstellen. 
* BSC mit der Schnittstelle RS485-1 (nicht RS485-2) verbinden. 
* Jeder weitere Akku muss auch parallel an den jeweiligen RS485-1 angeklemmt werden. 
* Beim RS485-1 wird immer Pin 4 und 5 verwendet. 
* Beim RS485 Anfang und Ende des Bus mit einem 120Ohm Widerstand terminieren. 
* J6 am BSC stecken (brücken)
* Einstellen des Sylcin BMS unter Serial 2
* Anzahl der Packs in den Einstellungen festlegen (siehe Bilder Seplos BMS)

Danach ist jedes Pack im BSC zu finden. Akku 1 -> BMS(2), Akku 2 -> BMS(3), ...


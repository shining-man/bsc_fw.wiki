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
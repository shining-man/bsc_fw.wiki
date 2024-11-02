# Virtual Trigger

Es gibt 10 virtuelle Trigger (vTrigger) die per MQTT gesteuert werden können. Die virtuellen Trigger Daten gehen 1:1 auf die normalen Trigger über.<br>
Um einen vTrigger "speichernd" zu erhalten, also über einen Reboot des BSC hinaus, kann dieser als "retain" an das BSC gesendet werden.<br>
Sobald das BSC wieder am Broker angemeldet wurde, wird der Trigger-Zustand dadurch direkt wieder mit dem BSC aktualisiert.<br>
<br>
## Beispiel
Wird der vtrigger 1 aktiviert, dann wird auch Trigger 1 aktiv.

`{Device Name}/input/vtrigger/{Trigger Nummer}`

{Device Name}: Der Device Name aus den System-Settings<br>
{Trigger Nummer}: Triggernummer von 1 bis 10

Payload:<br>
0 -> Trigger Low<br>
1 -> Trigger High

# MQTT in Home-Assistant integrieren
Um die Übersichtlichkeit der configuration.yaml zu wahren, können getrennte MQTT-Config-Dateien genutzt werden.<br>
Sinnvoll ist es z.B. pro angebundener Hardware eine Datei zu generieren.<br>

Folgende Programmzeile ist in der "config/configuration.yaml" zu hinterlegen:

```yaml

mqtt:
  - sensor: !include_dir_merge_list mqtts/

```
Die einzelnen MQTT-Konfigurationen werden dann in einem Unterverzeichnis namens "mqtts" hinterlegt.
Dieses muss händisch erstellt werden.

![grafik](https://github.com/shining-man/bsc_fw/assets/35333262/23cb4f79-14d4-471c-9add-150e599788b1)

Nun müssen die .yaml Dateien an dieser Stelle abgelegt werden.
HomeAssistant wird jede der Dateien beim Boot einlesen und auswerten.

## Beispielkonfigurationen
Folgend findet Ihr Beispielkonfigurationen für verschiedene Hardware:
* BSC intern
* BMS
* Inverter
* Neey-Balancer

Die Dateien müssen zur Integration statt ".txt" in ".yaml" umbenannt werden.
Leider unterstützt Github .yaml nicht.<br>

Innerhalb der Dateien gibt es pro Sensorwert eine UniqueID welche von jedem definiert werden muss.<br>
Generieren kann man diese beispielsweise mit der "Version 1" auf https://www.uuidgenerator.net/version1 .

Alternativ kann man sehr komfortabel über das Addon namens "Visual Studio Code Server" innerhalb Home-Assistant alle zu ersetzende UUIDs auf einmal ändern.
Die selbe Vorgehensweise funktioniert über VisualStudioCode mit dem Addon "UUID Generator von netcorext".

- Markieren des temporären Strings "xxxxx-xxx-xxx-xxx-xxxxx"
- Rechtsklick -> "Change all Occurrences"

![3](https://github.com/user-attachments/assets/97b4313b-02fd-469d-856b-6d48b0bbd462)
- Rechtsklick -> "Generate UUID at Cursor"

![4](https://github.com/user-attachments/assets/ceafaa12-6c28-424c-988b-a58430900ed1)
<br>➜<br>

![5](https://github.com/user-attachments/assets/2acdfea5-d7b0-49ec-8f14-0448da1482d7)
- Speichern

### Dateien

[BSC-Internal.txt](https://github.com/user-attachments/files/17188589/BSC-Internal.txt)

[BSC-Inverter.txt](https://github.com/user-attachments/files/17188590/BSC-Inverter.txt)

[BSC-BMS1_serial2.txt](https://github.com/user-attachments/files/17188588/BSC-BMS1_serial2.txt)

[BSC-Neey1_BLE.txt](https://github.com/user-attachments/files/17188586/BSC-Neey1_BLE.txt)

## Vorhandene MQTT-Konfiguration in neuem Verzeichnis integrieren
Wenn im Vorhinein eine dedizierte mqtt.yaml im Config-Hauptverzeichnis verwendet wurde, kann diese einfach in das soeben erzeugte Verzeichnis kopiert und genutzt werden.<br>
Hierbei ist zu beachten, dass in den ausgegliederten Konfigurationsdateien der Befehl "sensor:" nicht mehr vorhanden sein darf.<br>
Weiterhin müssen die Definitionen nun eine Tabulatorstelle nach links gerückt werden.<br>
```yaml
#### BSC Inverter

    - state_topic: bsc/inverter/chargeCurrentSoll
      name: DC-Ladestrom Soll
      unique_id: xxxxx-xxx-xxx-xxx-xxxxxxx
      state_class: measurement      
      device_class: current
      icon: mdi:current-dc
      unit_of_measurement: "A"
      device:
        {
          identifiers: ["BSC-Inverter"],
          manufacturer: "BSC",
          model: "BSC",
          name: "BSC-Inverter",
        }

    - state_topic: bsc/inverter/dischargeCurrentSoll
      name: DC-Entladestrom Soll
      unique_id: xxxxx-xxx-xxx-xxx-xxxxxxx
      state_class: measurement      
      device_class: current
      icon: mdi:current-dc
      unit_of_measurement: "A"
      device:
        {
          identifiers: ["BSC-Inverter"],
          manufacturer: "BSC",
          model: "BSC",
          name: "BSC-Inverter",
        }
```

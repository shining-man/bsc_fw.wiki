MQTT in Homeassitant integrieren:

Mir wurde meine mqtt.yaml zu groß und unübersichtlich.
Es gibt die Möglichkeit die mqtts in mehrere Dateien aufzuteilen 

in der configuration.yaml 

![grafik](https://github.com/shining-man/bsc_fw/assets/35333262/805b49cf-47d0-4b96-bb8a-09464494db08)




dann im config verzeichniss ein unterverzeichniss mqtts erstellen

das mqtts verzeichniss sieht bei mir so aus: 


![grafik](https://github.com/shining-man/bsc_fw/assets/35333262/23cb4f79-14d4-471c-9add-150e599788b1)








jede der yaml Dateien wird eingelesen 
Hatte man vorher eine mqtt.yaml in dem config Verzeichnis und hat das per include eingelesen,
muss der Eintrag "sensor:" weg !
In den yaml Dateien darf kein „sensor:“  mehr stehen
Die restlichen zeilen müssen um eine stelle nach links gerückt werden.

anfang meiner bsc-inverter.yaml 




![grafik](https://github.com/shining-man/bsc_fw/assets/35333262/803e6bcd-530c-4248-ab16-d7d4a0bed276)
















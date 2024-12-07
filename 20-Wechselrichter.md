# Unterstützte Wechselrichter (getestet)
| BMS | Bemerkung |
| ------------ | ------------ |
| Deye SUN-12K-SG04LP3-EU |  |
| Solis RHI 5G |  |
| Solis S5-EH1P |  |
| Victron |  |
| Growatt SPF5000ES |  |
| Goodwe GW5048ES |  |

# Anbindungs-Beispiele

## Victron MP2 48/5000/70 
**Andere Typen des Wechselrichters sind vermutlich im gleichen Stil anzubinden.**

### Physische Verbindung der Komponenten

* Victron Intern<br>
MP2 <-> MK3-USB-Adapter <-> VenusOS (z.B. RaspberryPi+CAN,RS485-Shild) <br>

* BSC<br>
BSC (CAN) <-> RaspberryPi+CAN-Shild <br> <br>

#### CAN-Verbindung
* H auf H
* L auf L
* GND auf GND <br>

|CAN|[Victron VE.Can Port](https://www.victronenergy.com/live/battery_compatibility:can-bus_bms-cable)|
|---|---|
|CAN-GND|Pin 3|
|CAN-L|Pin 8|
|CAN-H|Pin 7|<br>

### Einstellungen BSC
Einstellungen -> Wechselrichter & Laderegelung (Inverter) -> Allgemein<br>
![image](https://github.com/user-attachments/assets/5ebcd617-b483-4c9a-a8a7-ca8ee6cbd27c)
<br>
Die Option "Send extended data" hat nur in Verbindung mit dem [dbus-bsc-can](https://github.com/shining-man/dbus-bsc-can) eine Funktion.<br>
In Verbindung mit einem CerboGX ist die Option **nicht zu empfehlen**, da diese Hardware zu wenig Performance hat und es dadurch zu Problemen kommen kann.<br>
* Bei gesetzter Funktion wird in seltenen Fällen ein SOC von 0% für ca. 30s übermittelt, hier hilft es "send extended Data" auszuschalten. 

### Einstellungen VenusOs
Menü -> Settings -> Services -> can[0,1,2,3,...] -> Can Bus-Profile<br>
![image](https://github.com/user-attachments/assets/deb8e405-e795-4172-9880-f21d2bdc643b)
<br><br>
Network status wenn alles klappt<br>
![image](https://github.com/user-attachments/assets/1fbc7993-e73e-4d0a-8910-dbff73f8036a)
<br><br>
Alles wird erkannt<br>
![image](https://github.com/user-attachments/assets/25bb9ec6-0239-40a2-bb57-666fadc6f0b4)

### BSC Log-Ausgabe wenn Inverter erkannt wurde
![image](https://github.com/user-attachments/assets/65ed5992-ad5b-44f8-bcee-043cabfab5e4)

### Bekannte Besonderheiten
#### Akku wird in das Netz entladen
Der SoC erreicht 100% und wird beim Wechsel auf die Float-Voltage wieder entladen.<br>
Grund: Dies ist ein vom **BSC unabhängiges Verhalten**. Wenn in den Victron Einstellungen die Option „Gleichstromgekoppelte PV-Einspeisung von Überschuss“ mit ESS aktiviert ist, versucht das Victron System die Spannung durch Entladen auf die Float-Voltage abzusenken.<br>
~~Abhilfe: z.B. Die Spannungsdifferenz zwischen Float- & Absorptionvoltage auf 0.4V absenken. Um ein ständiges Laden und Entladen über den Tag zu verhindern, sollte die Einstellung für "Float Ladespannung SoC" im BSC nicht zu hoch eingestellt werden, da sonst auf die Absorption Spannung gewechselt wird und der Vorgang von vorne beginnt.~~

#### Die Ladestrombegrenzung (CCL) wird ignoriert
Wenn der BSC von Absorption- auf Float-Voltage wechselt, wird die Ladestrombegrenzung auf 0A gesetzt. Das Victron System ignoriert diese Einstellung unter bestimmten Umständen.<br>
Grund: Wenn die Option „Gleichstromgekoppelte PV-Einspeisung von Überschuss“ mit ESS aktiviert ist, wendet das DVCC-System die DVCC-Ladestrombegrenzung von der PV-Anlage zur Batterie nicht an. Dieses Verhalten ist notwendig, um den Export zu ermöglichen. Es gelten weiterhin Grenzwerte für die Ladespannung.<br>
Quelle: [Victron](https://www.victronenergy.com/media/pg/CCGX/de/dvcc---distributed-voltage-and-current-control.html#UUID-0cda63b2-c80b-e81b-e174-f6a91ca5f848)


## Growatt SPF5000ES

Anbindung erfolgt über CAN-Bus.<br>
Als CAN-Protokoll im BSC muss das Pylontech-Protokoll definiert werden (Deye...).<br>
Die Checkbox "Send extendet data" muss nicht aktiviert werden.<br>

Protokolleinstellung am Inverter über Prg 005: "LI".<br>
Dann bestätigen und im darauf folgenden PRG 36: "L52" definieren.<br>

Nun sollte der SOC usw. abrufbar sein.

![Growarr merge](https://github.com/shining-man/bsc_fw/assets/35748555/a7c893e3-5a5a-4356-957a-5c6bb4d5a2b1)


##  Goodwe GW5048ES

Anbindung BSC <> Wechselrichter über CAN-Bus<br><br>
CANbus Inverter-Protokoll im BSC: "Deye"<br>

Akku Einstellung am Wechselrichter: "Goodwe 3x Secu-A5.4L"<br> 
Eine Protokolleinstellung am Wechselrichter ist nicht nötig.

BMS:<br>
2x Seplos V2 konfiguriert auf Pylontech Protokoll.<br>
Angeschlossen an BSC über Serial2 Schnittstelle.


## Solis S5-EH1P

### CAN-Verbindung
* H auf H
* L auf L
* GND gibt es beim Solis nicht

Belegung CAN Anschluss Solis<br>

| Signal  | Anschluss | Aderfarbe RJ45 |
| ------------- | ------------- | ------------- |
| CAN-L  | Pin 5  | Blau/Weiß |
| CAN-H  | Pin 4  | Blau |
| CAN-GND  | ?  | ? |

### Einstellungen BSC
Einstellungen -> Wechselrichter & Laderegelung (Inverter) -> Allgemein<br>
Canbus -> Solis RHI auswählen -> Save<br>
BMS Canbus enable -> aktiveren -> Save<br>

### Einstellungen Solis
Advanced Settings -> Storage Energy Set -> Battery Select -> Battery Module -> Pylon auswählen<br>

## Deye SUN-12K-SG04LP3-EU

Anbindung BSC <> Wechselrichter über CAN-Bus am "BMS Port" siehe Manual Seite 10 erfolgt über ein Netzwerkkabel mit RJ45 Stecker<br><br>
![DeyePorts](https://github.com/user-attachments/assets/9f816f01-8389-45df-8d83-0020c3daedcc)


Einstellung am Wechselrichter: "Bat Set 1: Batt Mode "Lithium", Bat Set 3: "Lithium Mode 00"<br> 
![SystemSetup](https://github.com/user-attachments/assets/b6d0a950-7b8d-4ba3-b32f-684c434cc2a3)
![BatterySettings](https://github.com/user-attachments/assets/2f70e1e6-abbc-4a79-ad54-8c51b0ccd489)
![BatterySettings3](https://github.com/user-attachments/assets/398d36da-6e6d-41e0-9f4f-f55d02535e3f)

### Einstellungen BSC
Einstellungen -> Wechselrichter & Laderegelung (Inverter) -> Allgemein<br>
CANbus Inverter-Protokoll im BSC: "Pylontech Protocol"<br>

![BSC-Settings](https://github.com/user-attachments/assets/c1ca485e-3d67-4823-8c2c-b1914cd17e9d)

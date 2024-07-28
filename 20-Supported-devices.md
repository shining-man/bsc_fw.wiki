# Serial BMS
##  Jiabaida/JBD
| Typ | HW-Version | SW-Version |
| ------------ | ------------ | ------------ |
| JBD-DP24S002 | ? | ? |

## JK
| Typ | HW-Version | SW-Version |
| ------------ | ------------ | ------------ |
| JK-B2A20S20P | V11.XW | 11.25H |
| JK-B2A24S20P | V10.XW | V10.09 |

##  Seplos
| Typ | HW-Version | SW-Version |
| ------------ | ------------ | ------------ |
| Seplos       | 10C |  |
| Seplos       | 10E | 16.4 |
| Seplos V3    |  |  |

##  Sylcin (z.B. Taico Akku)
| Typ | HW-Version | SW-Version |
| ------------ | ------------ | ------------ |
| Sylcin       | ? | ? |

##  Gobel
| Typ | HW-Version | SW-Version |
| ------------ | ------------ | ------------ |
| GP-SR1-RN150 | ? | |
| GP-SR1-PC200<br>(needs testing) | ? | | 

##  DALY
| Typ | HW-Version | SW-Version |
| ------------ | ------------ | ------------ |
|  |  | |

# Bluetooth Devices
| Typ | HW-Version | SW-Version |
| ------------ | ------------ | ------------ |
| NEEY Balancer 4A | 2.8.0 | 1.2.1 |
| NEEY Balancer 4A | 2.8.0 | 1.2.3 |

# Wechselrichter (CAN)
| BMS | Bemerkung |
| ------------ | ------------ |
| Deye SUN-12K-SG04LP3-EU |  |
| Solis RHI 5G |  |
| Solis S5-EH1P |  |
| Victron |  |
| Growatt SPF5000ES |  |
| Goodwe GW5048ES |  |

## Victron MP2 48/5000/70 (Die anderen vermutlich auch?)

### Physische Verbindung der Komponenten
MP2 <-> MK3-USB-Adapter <-> VenusOS (z.B. RaspberryPi+CAN,RS485-Shild) <br>
BSC (CAN) <-> RaspberryPi+CAN-Shild <br> <br>
Bei CAN: H auf H, L auf L, GND auf GND <br>

|CAN|[Victron VE.Can](https://www.victronenergy.com/live/battery_compatibility:can-bus_bms-cable)|
|---|---|
|CAN-GND|Pin 3|
|CAN-L|Pin 8|
|CAN-H|Pin 7|
<br>

Bei RJ45 Steckern gibt es 2 relevante [Standards](https://de.wikipedia.org/wiki/TIA-568A/B)<br>

|Pin|Paarnummer-568A|Paarnummer-568B|
|---|---|---|
|1|3|2|
|2|3|2|
|3|2|3|
|4|1|1|
|5|1|1|
|6|2|3|
|7|4|4|
|8|4|4|
<br>

### Einstellungen BSC
Einstellungen -> Wechselrichter&Laderegelung (Inverter) -> Allgemein <br>
![image](https://github.com/user-attachments/assets/5ebcd617-b483-4c9a-a8a7-ca8ee6cbd27c) <br>
Die Option "Send extended data" hat nur in Verbindung mit dem [dbus-bsc-can](https://github.com/shining-man/dbus-bsc-can) eine Funktion. <br>
In Verbindung mit einem CerboGX ist die Option nicht zu empfehlen, da er zu wenig Performance hat. <br>

### Einstellungen VenusOs
Menü -> Settings -> Services -> can[0,1,2,3,...] -> Can Bus-Profile <br>
![image](https://github.com/user-attachments/assets/deb8e405-e795-4172-9880-f21d2bdc643b) <br>
Network status wenn alles klappt <br>
![image](https://github.com/user-attachments/assets/1fbc7993-e73e-4d0a-8910-dbff73f8036a) <br>
siehe da <br>
![image](https://github.com/user-attachments/assets/25bb9ec6-0239-40a2-bb57-666fadc6f0b4)

### BSC Log wenn Inverter erkannt wurde
![image](https://github.com/user-attachments/assets/65ed5992-ad5b-44f8-bcee-043cabfab5e4)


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
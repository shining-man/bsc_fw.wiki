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
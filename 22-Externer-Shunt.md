# Unterstützte externe Shunts

## Victron SmartShunt

Der SmartShunt wird aktuell nur auf den ersten beiden Serial Ports (Serial 0 und Serial 1) des BSC unterstützt.

### Hardwareverbindung

Damit die Verbindung vom SmartShunt zum BSC hergestellt werden kann, muss zwischen den VE.Direct Port (RS232/TTL) und dem BSC (RS485) ein entsprechender Wandler verwendet werden. Dazu empfehlen wir einen galvanisch getrennten zu verwenden.

Der Konnektor ist vom Typ: JST PH 4Pin 2.0mm 

![image](https://github.com/user-attachments/assets/a01849d1-83ad-4d7f-aeca-aeb6b36d52c9)

Aderfarben eines original VE.Direct Kabels. (Keine Gewähr das es immer so ist!)<br>
1.	rot<br>
2.	grün<br>
3.	weiß <br>
4.	schwarz<br>

![image](https://github.com/user-attachments/assets/92366dd1-29cc-4c15-ad20-3e6f6244f31c)

| SmartShunt | Adapter TTL Seite | Adapter RS485 Seite | BSC (Serial 0) |
| ------------ | ------------ | ------------ | ------------ |
| Pin1(GND) | GND | GND | S0 GND |
| Pin2(Rx) | RxD | A+ | S0 Rx/A |
| Pin3(Tx) | TxD | B- | S0 Tx/B |
| Pin4(3V3) | VCC |  |  |

Es hat sich herausgestellt, dass der SmartShunt nicht alle Typen von TTL/RS485 Wandler mit Strom versorgen kann. Sollte das der Fall sein, dann muss der Wandler extern mit Spannung versorgt werden!

### Einstellungen BSC

![image](https://github.com/user-attachments/assets/99c79d94-177b-4f6b-b5c6-ff0cd326ed5e)

Einstellungen -> Schnittstellen -> Serial -> Auswahl des Victron SmartShunt

![image](https://github.com/user-attachments/assets/a5367809-97a3-464d-9429-d99d8ee7ba1f)

Einstellungen sind zu finden wie folgt
- Einstellungen -> Wechselrichter & Laderegelung -> Allgemein -> Valuehandling Multi-BMS -> SoC<br>Selektion: BMS<br>

- Einstellungen -> Wechselrichter & Laderegelung -> Allgemein -> Valuehandling Multi-BMS -> BMS für SOC<br>Selektion: Auswahl der Schnittstelle, wo der Smartshunt angeschlossen ist.<br>

Hierdurch wird nur noch der SoC des SmartShunt genutzt und an den Wechselrichter weiter geleitet.
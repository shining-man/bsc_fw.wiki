# Wichtiger Hinweis! Zuerst lesen!
Die hier aufgeführten Einstellungen und Konfigurationsvorschläge basieren auf Erfahrungswerten von Anwendern und sind speziell für LiFePo4-basierte Zellen entwickelt. Sie dienen lediglich als Orientierungshilfe und stellen einen **Erstentwurf** für eine mögliche Konfiguration mit den beschriebenen Geräten dar.<br>

Bitte beachten Sie, dass wir keine Gewährleistung oder Garantie für die Richtigkeit, Vollständigkeit oder Anwendbarkeit der bereitgestellten Informationen übernehmen können. Die korrekte Anpassung dieser Einstellungen an Ihr spezifisches System erfordert fundiertes technisches Fachwissen. Es liegt in Ihrer Verantwortung, die bereitgestellten Informationen sorgfältig zu überprüfen, zu verstehen und gegebenenfalls anzupassen, bevor Sie diese in Ihrem System implementieren.<br>

Wir raten dringend davon ab, die dargestellten Einstellungen unreflektiert zu übernehmen. Nehmen Sie sich die notwendige Zeit, die vorgeschlagenen Konfigurationen in ihrer Gesamtheit zu verstehen und sicherzustellen, dass sie für Ihre individuellen Anforderungen und Systeme geeignet sind. Eine unsachgemäße Anwendung kann zu Schäden an den Geräten, den Batterien oder sogar zur Gefährdung Ihrer Sicherheit führen.<br>

**Hinweis:** Die Nutzung der hier aufgeführten Informationen erfolgt auf eigenes Risiko. Wir übernehmen keine Haftung für direkte oder indirekte Schäden, die aus der Anwendung der bereitgestellten Einstellungen entstehen könnten.<br>

# Konfigurations-Beispiele
## 5x JK-InverterBMS 200A (16S); 2x Victron Multiplus 5000

### BSC - Einstellungen Serielle Schnittstelle

<img src="https://github.com/user-attachments/assets/3c0941fc-ed40-40ff-8dae-0a9f067826f4" width="450">


### BSC - Einstellungen Inverter
#### Allgemein
Serial 6 wurde hier als Datenquelle (Master) BMS gesetzt, da hier durch die höchste Position im Stack, die höchsten Temperaturen auftreten.<br>
Diese Temperatur wird genutzt für die Übertragung der "Batterie Temperatur" an Venus OS. Sensor Nummer 1 hatte in dieser Umgebung in der Regel die höchste Temperatur.
<br>
<img src="https://github.com/user-attachments/assets/ec5343b1-ef16-4d15-81cd-b96920a3ae09" width="450"><br>

<img src="https://github.com/user-attachments/assets/2a96ac28-7539-4491-9e8f-388b13ea31ca" width="450">

#### Laden
<img src="https://github.com/user-attachments/assets/f2004b3a-0d15-4a46-b536-9fd8519f7709" width="450">
<img src="https://github.com/user-attachments/assets/d986241d-c8f3-4376-8cbe-1df5d0c58193" width="450">


#### Entladen
<img src="https://github.com/user-attachments/assets/efb7d52f-a8bf-4981-b30a-9e8082a95eca" width="450">

### BMS
#### Settings
<img src="https://github.com/user-attachments/assets/df3680a7-4ae8-49ee-99a6-34b194e81cce" width="350">
<img src="https://github.com/user-attachments/assets/2264ee2f-b3ea-4a7d-be84-148e5d9c8bb0" width="350">
<img src="https://github.com/user-attachments/assets/eea528ea-7637-4a9a-9dd9-ffb1b56d5628" width="350">
<img src="https://github.com/user-attachments/assets/f0fcd9c5-4623-4f10-b0b2-93efd18db2f2" width="350">

#### Control
<img src="https://github.com/user-attachments/assets/8aba75f0-57b8-43f0-9cde-2f878411a5f3" width="350">


## 1x Seplos 10E 200A (16S); 3x Growatt SPF5000ES

### BSC - Einstellungen Inverter
#### Allgemein
<img src="https://github.com/user-attachments/assets/91b271a0-e6f7-4c9b-92c7-bd9033da75c9" width="1050">

#### Laden
<img src="https://github.com/user-attachments/assets/f06202e3-ce51-4fcd-8f69-df5137bb2b38" width="1050">

#### Entladen
<img src="https://github.com/user-attachments/assets/b7e762d4-34fb-4553-b7f3-12be9980868e" width="350">

### BMS
#### Parameter
<img src="https://github.com/user-attachments/assets/b7e78c48-0b65-46d8-b5bb-ae2d0107ed4d" width="1050">

#### Switches
<img src="https://github.com/user-attachments/assets/c4075fc0-ef1b-483d-9b38-dca8c92adc75" width="1050">
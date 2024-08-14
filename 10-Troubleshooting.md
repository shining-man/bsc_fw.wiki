# Kommunikation in Verbindung mit dem BSC funktioniert nicht
Bitte prüfen Sie nochmals alle angeschlossenen Verbindungen.<br>
Jeder Stecker hat eine **auf der Leiterplatte aufgedruckte** Pin1 Markierung.<br>
Diese muss mit der abgedruckten Signal-Information und der angeschlossenen Leitung überein stimmen!

# CAN-Kontaktierung prüfen
**1)**<br>
Bei einer CAN-Verbindung sollte zwischen beiden Datenleitungen (L / H) pro angeschlossener Seite ein Widerstand von 120Ohm zu messen sein.<br>
Dies kann man überprüfen, in dem man die Geräte beider Seiten stromlos schaltet und ohne angeschlossener Verbindung mit einem Multimeter den Widerstand zwischen CAN_L und CAN_H pro Seite misst.<br>

Ab und an gibt es Geräte ohne diesen eingebauten Widerstand, dann misst man nur auf der BSC-Seite 120Ohm.<br>
Hier sollte man jedoch hellhörig werden und die Pinbelegung nochmals akribisch checken, da dies untypisch ist.<br>

Wenn beidseitig 120Ohm vorhanden sind, kann man beide Geräte miteinander verbinden und im stromlosen Zustand den Widerstand an den Signalleitungen nochmals messen.<br>
Nun sollten am Multimeter 60Ohm angezeigt werden.<br>

**2)**<br>
Bei einer CAN-Schnittstelle müssen immer "CAN_H mit der Gegenseite CAN_H" und "CAN_L mit der Gegenseite CAN_L" angeschlossen werden.
Dies ist zu prüfen.<br>
Weiterhin ist das GND-Signal beidseitig zu kontaktieren.

# Serial 2 ohne Funktion
Bitte schauen Sie, ob der Jumper J6 auf der Platine gesetzt wurde.<br>
Dieser Kontakt ist nur für einen kompletten Flash-Vorgang von Nöten und sollte sonst geschlossen sein.

# Sporadische CRC Fehler an den seriellen Schnittstellen (HW2.3 und HW2.4)
Aufgrund fehlender Pullups an den RX-Signalen der seriellen Schnittstellen, kann es zu einem Floaten des Signals kommen. Abhilfe schafft hierbei das Einfügen von 10kOhm Pullup-Widerständen.<br>
<br>
Bezüglich der Baugrößen verwendbarer Widerstände kommt es sehr auf das eigene Können des Lötens an.<br>
- Zwischen den Pins ist 0603 beispielweise passend. 0805 ist aber auch möglich
- Vertikal zu dem Lötpad würde 1206 sehr gut funktionieren, 0805 ist aber auch möglich
- Zwischen den THT-Pins von J3 funktioniert 0805 genau so wie 1206

## HW2.3
**Serial 0+1+2**<br>
Bei Serial 0, 1, 2 muss der 10kOhm Widerstand an U4, U5 und U6 jeweils zwischen Pin 7 und 8 eingelötet werden.<br>
Für einfacheres Löten kann bei allen ICs die Kontaktierung etwas weiter oben genutzt werden.<br>
<br>
Platinenansicht von unten:<br>
<img src="https://github.com/shining-man/bsc_fw/assets/35748555/78287c93-c232-4a0a-b1ab-9cdab02c42a8" width="800">

## HW2.4
**Serial 0+1**<br>
Bei Serial 0 und 1 muss der 10kOhm Widerstand an U4 und U6 jeweils zwischen Pin 7 und 8 eingelötet werden.<br>
Bei U4 ist es evtl. einfacher dies wie im Bild zu kontaktieren.

**Serial 2**<br>
Bei Serial 2 muss der 10kOhm Widerstand zwischen Pin 6 und Pin 7 des Steckers J3 eingesetzt werden. <br>
Dies lässt sich auch ganz gut mit einem bedrahteten Widerstand (THT) tätigen.<br>
<br>
Platinenansicht von unten:<br>
<img src="https://github.com/shining-man/bsc_fw/assets/35748555/7046d77f-21c3-4e2c-b8e2-ca2489624c6a" width="800">

# CAN_GND Kontaktierung (HW2.3)
Über die Schraubklemmen der Hardware ist CAN_L & CAN_H kontaktierbar.<br>
Der dazugehörige CAN_GND fehlt hier und muss daher auf der Leiterplatten-Unterseite über die Pins des Spannungsreglers abgegriffen werden.<br>
<br>
Platinenansicht von unten:<br>
<img src="https://github.com/shining-man/bsc_fw/assets/35748555/5dd8e222-6edb-42fa-8755-beee38f0874d" width="800">

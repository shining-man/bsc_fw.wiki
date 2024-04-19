# Sporadische CRC Fehler an den seriellen Schnittstellen (HW2.3 und HW2.4)
Aufgrund fehlender Pullups an den RX-Signalen der seriellen Schnittstellen, kann es zu einem Floaten des Signals kommen. Abhilfe schafft hierbei das Einfügen einen 10kOhm Pullup-Widerstands.

Für Serial 2 muss der 10kOhm Widerstand zwischen Pin 6 und Pin 7 des Steckers J3. <br>
Dies lässt sich auch ganz gut mit einem bedrahteten Widerstand (THT) machen. <br>
Die Position des Widerstandes ist für HW2.3 und HW2.4 so gültig.
![grafik](https://github.com/shining-man/bsc_fw/assets/109786660/92d7ce48-d882-49a4-a915-f141531b0e02)




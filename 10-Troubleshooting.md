# Sporadische CRC Fehler an den seriellen Schnittstellen (HW2.3 und HW2.4)
Aufgrund fehlender Pullups an den RX-Signalen der seriellen Schnittstellen, kann es zu einem Floaten des Signals kommen. Abhilfe schafft hierbei das Einfügen eines 10kOhm Pullup-Widerstands.
 
## HW2.3
**Serial 0+1+2**<br>
Bei Serial 0, 1, 2 muss der 10kOhm Widerstand an U4, U5 und U6 jeweils zwischen Pin 7 und 8 eingelötet werden.<br>
Für einfacheres Löten kann bei allen ICs die Kontaktierung etwas weiter oben genutzt werden.<br>

<img src="https://github.com/shining-man/bsc_fw/assets/35748555/78287c93-c232-4a0a-b1ab-9cdab02c42a8" width="800">


## HW2.4
**Serial 0+1**<br>
Bei Serial 0 und 1 muss der 10kOhm Widerstand an U4 und U6 jeweils zwischen Pin 7 und 8 eingelötet werden.<br>
Bei U4 ist es evtl. einfacher dies wie im Bild zu kontaktieren.

**Serial 2**<br>
Bei Serial 2 muss der 10kOhm Widerstand zwischen Pin 6 und Pin 7 des Steckers J3 eingesetzt werden. <br>
Dies lässt sich beispielweise ganz gut mit einem bedrahteten Widerstand (THT) machen.<br>
<br>
<br>
Platinenansicht von unten:
<br>
(GRAFIK FOLGT)
![Grafik](h_WRONG_GRAPH_ttps://github.com/shining-man/bsc_fw/assets/109786660/c876558c-a079-408f-8b10-ce8cee8ed88b)






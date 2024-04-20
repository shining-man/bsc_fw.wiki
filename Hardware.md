# Hardware Voraussetzung 
Um alle Funktionen nutzen zu können ist die zum BSC zugehörige Hardware erforderlich:<br>
Links:<br>
* [BSC Hardware](https://github.com/shining-man/bsc_hw)<br>
* [Stromlaufplan](https://github.com/shining-man/bsc_hw/blob/main/circuit.pdf?raw=true "Stromlaufplan")

Zum erstmaligen Testen kann auch ein ESP32-Dev-Kit genutzt werden.<br>
Weitere Infos hierüber finden Sie über folgenden [Link](https://github.com/shining-man/bsc_fw/wiki/BSC%E2%80%90Test-ohne-orig.-Hardware).

## Techtalk über mögliche Anschlussmöglichkeiten
Zu finden über folgenden [Link](https://youtu.be/zwu_jJifkF4?si=2ktcM57JjkR39Dph).

## Stromversorgung
* Der Betrieb der BSC-Hardware 2.4 ist in der Auslieferung für 5V ausgelegt<br>
Bei Bedarf ist es möglich die Spannungsversorgung auf mehr als 5V zu erweitern (z.B. 12V / 24V).
* Die Spannungsversorgung kann redundant erfolgen.<br>
Hierzu gibt es zwei separate Eingänge.<br>
Um zu definieren welche Spannungsquelle die Primärspannungsquelle ist, sollte diese 0,1V/0,2V höher eingestellt werden.

### Folgende Bedingungen sind zu erfüllen
  * JP28[Versorgungsspannung für die BSC-Komponenten] ist gebrückt und muss für höhere Versorgungsspannungen größer 5V getrennt werden
  * JP29 [Relais-Spannungsversorgung]
    * beim Einsatz von 5V Relais ist keine Änderung an diesem Jumper notwendig
    * beim Einsatz von 12V Relais die Verbindung 2-1 trennen und 3-2 mit dem Lötkolben überbrücken<br>
      Hinweis: Beim BSC V2.3 ist die Beschriftung der Jumper von JP29 falsch! Aufgedruckt ist 1 links, aber 1 ist auf der rechten Seite.
  * U19 ist für eine höhere Versorgungsspannung größer 5V mit einem DC-DC Wandler zu bestücken 
    * bis 27V Eingangsspannung kann z.B. LMO78_05-1.0 verwendet werden. 
	* ansonsten ist ein passender DC-DC Wandler abhängig von der Eingangsspannung zu verwenden
	* Der viereckige Lötpunkt bei U19 ist der 5V Ausgang des DC/DC Wandlers. Auf Polarität achten!
    * Wenn 5V Relais verwendet werden, bitte beachten, dass diese durch den Spannungsregler U19 mitversorgt werden, daher >1A DC-DC Wandler verwenden
    * Hier ein Beispiel der U19 Bestückung:<br>
_<img src="https://github.com/shining-man/bsc_fw/assets/35748555/ddfbbd90-d21a-4aec-afb4-b1d45bc185b6" width="600">

  * **Hardware BSC 2.3**: Aufgrund eines Designproblems wurde CAN-GND nicht auf den Stecker X1 gelegt, nicht den 3,3V GND auf Pin1 von X1
    verwenden! Bitte CAN-GND von Pin3 des PS1 DC/DC Wandlers mittels angelötetem Kabel abgreifen. CAN-High und CAN-Low liegen auf X1 und können 
    dort angeschlossen werden.
![](https://github.com/SladeTheLeveller/BSC/blob/main/IMG_20240303_151940.jpg)


### Wie trennt man Lötjumper
Hierzu müssen teilweise die in der Auslieferung gesetzten Lötjumper mechanisch entfernt werden.<br>
Dies geschieht am Besten mit einem "Dremel", der nur an der Oberfläche die Kupferschicht entfernt.<br>
Vorsicht! Es gibt weitere Kupferschichten innerhalb der Platine, diese dürfen natürlich nicht verletzt werden.<br>
<img src="https://github.com/shining-man/bsc_fw/assets/35748555/1f0440d4-860c-4d35-8ceb-fcb451247c42" width="600">

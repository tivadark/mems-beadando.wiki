**Raspberry alapú időjárás állomás és élőkép közvetítő rendszer.**

A rendszer egy sense HAT bővítő panelből és kamerából áll. Rögzíti az aktuális értékeket (légnyomás,hőmérséklet,páratartalom) és ezeket egy MySQL adatbázisba rögzíti a szenzor által mért adatot(adatokat), és ezt egy weboldalon megjeleníti grafikonnal mellékelve.
Illetve ezen a weboldalon elérhető a raspberry-hez csatlakoztatott kamera által közvetített valós idejű felvétel is megtekintheto.

A rendszer megadott időközönként a LED panelon megjeleniti az aktualisan mert légnyomás,hőmérséklet,páratartalom -ertekeket.


Az eszközön fut a MySQL szerver, az apache webszerver. (+ssh, samba, vnc).

![ScreenShot](https://github.com/tivadark/mems-beadando/blob/master/kepek/kesz.png)



**led.py**: hely: \root\program\uj\led.py

Megjeleniti percenkent az aktualis ertekeket a led matrixon.
crontab -e paranccsal tudjuk modositani a megjelenes gyakorisagat.

**sensor.py**: hely: \root\program\uj\sensor.py

Kapcsolodik a MySQL adatbazishoz es rogziti az aktualis ertekeket. 
crontab -e paranccsal tudjuk modositani szinten az ertekek rogzitesenek gyakorisagat.


![ScreenShot](https://github.com/tivadark/mems-beadando/blob/master/kepek/grafikon.PNG)
![ScreenShot](https://github.com/tivadark/mems-beadando/blob/master/kepek/kepkamera.png)
![ScreenShot](https://github.com/tivadark/mems-beadando/blob/master/kepek/phpmyadm.png)

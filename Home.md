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

Kapcsolodik a MySQL adatbazishoz, majd kiolvassa az aktulais ertekeket amiket egy valtozoban tarol, es ezeket beszurja
az adatbazisba uj rekordkent. 
crontab -e paranccsal tudjuk modositani szinten az ertekek rogzitesenek gyakorisagat.

**index.php** hely: hely:\var\www\html\index.php
PHP(7) resz kapcsolodik a MySQL adatbazishoz, amibol az adatokat kiolvasva felolt egy 2 dimenzios tombot. A HTML resz magaert az adatok megjeleniteseert, a grafikonert felel. $dateTemp[] tombbol kiolvasott adatokat (homersekletet) jeleniti meg.


**motion.conf** hely: \etc\motion\motion.conf
(Motion) Kamera kep kozvetitessel kapcsolatos konfiguracios beallitasok talalhatoak meg itt.
peldaul: 
stream_port 8082 - ezen a porton lesz elerheto a http szerver altal kozvetitett kep
framerate 100 - masodpercenkent rogzitett kepkockak szama
rotate 180 - kamera kep fogban megadott elforgatasa


![ScreenShot](https://github.com/tivadark/mems-beadando/blob/master/kepek/grafikon.PNG)
![ScreenShot](https://github.com/tivadark/mems-beadando/blob/master/kepek/kepkamera.png)
![ScreenShot](https://github.com/tivadark/mems-beadando/blob/master/kepek/phpmyadm.png)

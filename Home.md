**Raspberry alapú időjárás állomás és élőkép közvetítő rendszer.**
A rendszer egy sense HAT bővítő panelből és kamerából áll. Rögzíti az aktuális értékeket (légnyomás,hőmérséklet,páratartalom) és ezeket egy .csv fájlba menti időponttal és grafikonnal mellékelve,az értékeket megjeleníti a LED kijelzőn, illetve megadott időközönként egy időképet készít amit feltölt egy tárhelyre.

_Update:_

A rendszer megadott időközönként egy MySQL adatbázisba rögzíti a szenzor által mért adatot(adatokat), és ezt egy weboldalon megjeleníti grafikonnal mellékelve, illetve ezen a weboldalon elérhető a raspberry-hez csatlakoztatott kamera által közvetített valós idejű felvétel.

Magán a raspberry eszközön fut a MySQL szerver, az apache webszerver, ssh, vnc is.



while.py --- home\pi\program python while.py

[[https://github.com/tivadark/mems-beadando/phpmyadmin_kivagott.png|alt=octocat]]

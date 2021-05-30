## Instal·lació
Per fer el seguiment de satèl·lits mitjançant Windows, ens descarregarem el següent software i l'instal·larem:
* [WX to IMG](https://wxtoimgrestored.xyz/downloads/)
* [SDR Sharp amb plugins](https://airspy.com/?ddownload=5544)
* [Orbitron](http://www.stoff.pl/downloads.php)
* [VB Audio Cable](https://vb-audio.com/Cable/)
* [DDE Tracker](http://rtl-sdr.ru/uploads/download/ddetracker.zip)

## Ús
### Orbitron
Un cop instal·lat, es possible que s'executi en pantalla completa. Fent servir `Alt + Enter` en podrem sortir. 
#### Sel·lecció de satèl·lits a seguir
A la llista de satèl·lits de la dreta, en la part inferior, farem click en el botó `Abrir TLE`, i de la llista escollirem l'arxiu que es diu `noaa.txt`.
Es possible que ens pregunti si volem actualitzar la llista de TLE, i li respondrem que `Si`. 

![](https://i.imgur.com/jyxr7CE.png)

D'aquesta llista, marcarem `NOAA-15`, `NOAA-18` i `NOAA-19`.
#### Introduïr la nostra posició
En la part inferior de la pantalla, anirem a la pestanya `Ubicación`

![](https://i.imgur.com/IVCR4fb.png)

A la part dreta, escriurem en el camp de text la nostra ubicació, i la sel·leccionarem fent doble click. En la imatge superior podeu veure com les dades de l'esquerra s'han canviat a les de `Barcelona`.

### SDR Sharp
A l'hora d'instal·lar SDR Sharp, executarem l'instal·lador i un cop ens pregunti, dins de l'apartat `Desde rtl-sdr.ru`, desactivarem aquells que començen per `DSD` per un bug:

![](https://i.imgur.com/LUQShKg.png)

Un cop finalitzat, si en executar el software ens indica que necessitem el software `.NET`, el descarregarem e instal·larem. 

### Zadig
Per tal que Windows reconeixi el dispositiu RTL-SDR, farem servir Zadig. A la carpeta de SDRSharp que hem descarregat, podem trobar un arxiu que es diu `install-rtlsdr.bat`. En executar-lo, ens descarregarà el software Zadig a la mateixa carpeta. Un cop executat, farem click en el botó `Install WCID Driver`. 

![](https://i.imgur.com/ioY586b.png)
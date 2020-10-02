# Instal·lar el programari per processar les dades
El programa a instal·lar és el [noaa-apt](https://github.com/martinber/noaa-apt), el qual no està integrat en cap repositori. Per aquest motiu haurem de fer la instal·lació directament de la seva web de desenvolupament. Seguiu els pròxims passos per completar la instal·lació:

1. Descarregar el binari de la pàgina principal: https://github.com/martinber/noaa-apt/releases/download/v1.2.0/noaa-apt_1.2.0-1_amd64.deb​
2. Instal·lar el binari a través del terminal:​
  ```bash 
  sudo dpkg –i ~/Downloads/noaa-apt_1.2.0-1_amd64.deb​
  ```
3. Un cop instal·lat, pots obrir el programa des del menú d’aplicacions buscant pel nom de "noaa-apt".

# Finestra principal del programa
Sempre que obrim el programa apareix la finestra principal. Aquesta finestra es caracteritza per tenir tres menús que permeten realitzar diferentes funcions:​
  * El menú `Decoding` permet descodificar un fitxer .wav​ (audio). Aquest fitxer ha de ser prèviament generat pel programa [Gqrx](https://github.com/nanosatlab/experiment-noaa/wiki/Programa-Gqrx).
  * El menú `Processing` permet processar les dades del fitxer descodificat per generar la imatge resultat. En aquest menú es pot també visualitzar aquesta imatge resultant.
  * El menú `Saving` permet enregistrar la imatge resultant amb el format PNG dins de l'ordinador.​

<p align="center">
  <img src="https://i.imgur.com/PqM9CYr.png">
</p>

# Generar i enregistrar una imatge desde un fitxer audio
Mitjançant el programa Gqrx disposarem d'un fitxer .wav (audio) que correspon a les dades rebudes del satèl·lit. Per poder processar aquest fitxer i aconseguir la imatge resultant, heu de seguir les següents instruccions:
    
1. Afegir un fitxer .wav generat prèviament amb el Gqrx, indicant el fitxer en `Input file` en el mení de `Decoding`.
2. Premeu el botó `Decode` per descodificar el fitxer audio. Aquesta instrucció necara no genera la imatge resultant.​
3. Entreu al menú `Processing` i sel·leccioneu el satèl·lit de qui corresponen les dades rebudes (e.g. NOAA-18, NOAA-19, etc.). 
4. Premeu el botó `Process` per generar la imatge resultant. Aquesta imatge es presentarà a la dreta de la finestra.
5. El menú `Processing` permet configurar altres paràmetres, com ara representar les fronteres. Probeu d'ajustar els seus valors per experimentar els seus resultats.
6. Per enregistrar la imatge resultant, entreu en el menú `Saving`. A dins, podreu indicar el nom i la localització del fitxer resultant, i realitzar l'acció prement al botó de confirmació.

# Alternatives a noaa-apt
Existeix un gran nombre de programari que permet processar els fitxers rebuts dels satèl·lits per generar una imatge. Entre aquests el més conegut és [WxtoImg](https://wxtoimgrestored.xyz/) qui ofereix moltes prestacions per generar les imatges (e.g. aplicar color). Una altra alternativa més sencilla de fer funcionar és [aptdec](https://github.com/Xerbo/aptdec). Actualment no hi han manuals escrits en aquest repositori per aquests programes, però estem treballant per a que en disposeu.
# Instal·lar el programari per observar la senyal
El programa a instal·lar és el [GQRX](https://gqrx.dk/), i en sistemes operatius com Ubuntu es troba en els seus propis repositoris. Així que per instal·lar-lo només cal executar la següent comanda en un terminal:

```bash
sudo apt install gqrx-sdr –y
```

Recordeu que podeu obrir un terminal mitjançant el menú d'aplicacions, o en el cas d'Ubuntu prement les tecles ```Ctrl+T```

# Connectar el programa Gqrx al RTL-SDR de Nooelec
Per poder dur a terme aquesta acció, es requereix que prèviament hagueu instal·lat el driver del RLT-SDR de Nooelec. Si no ho heu fet encara, podeu trobar el procediment per fer-ho en la [següent pàgina](https://github.com/nanosatlab/experiment-noaa/wiki/Drivers-del-RTL-SDR-de-Nooelec). Si ja el teniu instal·lat, heu de seguir les següents instruccions per a que el Gqrx llegeixi les dades a través del RTL-SDR de Nooelec:

   1. Connecteu el dispositiu RTL-SDR Nooelec al USB del vostre ordinador. Verifiqueu que podeu accedir correctament a aquest executant la següent comanda en el terminal:
  ```bash
  rtl_test
  ```
  Si apareix per pantalla un missatge indicant que s'està llegint dades, llavors teniu tot preparat per rebre dades des del RTL-SDR. Si no fos el cas, potser no teniu els drivers ben instal·lats (mirar aquesta [pàgina](https://github.com/nanosatlab/experiment-noaa/wiki/Drivers-del-RTL-SDR-de-Nooelec)).

   2. Obriu un terminal i executeu `rtl_tcp` (no tanqueu finestra).
   3. Obriu el programa Gqrx a través del menú d’aplicacions.
   4. Aquesta és la pàgina principal de Gqrx (imatge inferior), on podem distingir diferents parts importants:
      * `(a)` Espectre de la senyal 
      * `(b)` Panell de control de recepció 
      * `(c)` Panell de senyal àudio 
      * `(d)` Selecció de dispositiu 
      * `(e)` Guardar la senyal rebuda 

<p align="center">
  <img src="https://i.imgur.com/UJ5pGem.png">
</p>

5. Obriu la selecció d’un dispositiu amb el botó `(d)` de la imatge. 
6. Dins de la nova pestanya, seleccioneu `RTL-SDR Spectrum Server` en l’opció `Device`.
7. Doneu-li al botó `OK`.
8. En la vista de l’espectre hauríeu de començar a veure la senyal d’arribada a la freqüència seleccionada.
9. Per configurar el receptor entreu en el “Panell de control de recepció”, presentada com l'opció `(b)` de la imatge. 
10. Indiqueu el valor de la freqüència desitjada en el camp `Frequency` de la pestanya "Receiver options". 
11. Per definir l’ample de banda, podeu aplicar el valor desitjat en el camp `Filter width` de la mateixa pestanya.
12. Per definir el guany en recepció, heu d'indicar el seu valor en el camp "LNA gain" dins de la pestanya "Input controls".
13. Recordeu que en la [pàgina principal](https://github.com/nanosatlab/experiment-noaa/wiki) del repositori podeu trobar un llistat de satèl·lits i la configuració necessària del receptor per rebre les seves senyals.
14. Un cop definida la configuració, podeu començar a rebre dades prement el botó "Play". 

# Enregistrar dades binaries (raw)
12. Per guardar la senyal rebuda, cliqueu al botó “Guardar la senyal rebuda” (`(e)` a la imatge). Indiqueu el nom del fitxer i premeu el botó `Rec` per començar a gravar. Torneu a clicar a `Rec` per deixar de gravar.

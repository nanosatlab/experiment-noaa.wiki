# Instal·lar el programari per observar la senyal
El programa a instal·lar és el [GQRX](https://gqrx.dk/).

```bash
sudo apt install gqrx-sdr –y
```

## Connectar el programa GQRX al RTL-SDR de Nooelec
   1. Després d’instal·lar els drivers del RTL-SDR de Nooelec, tenir connectat el dispositiu al USB, i instal·lar el programa GQRX, podem conectar tots dos. 
   2. Obriu un terminal i executeu `rtl_tcp` (no tanqueu finestra).
   3. Obriu el programa GQRX a través del menú d’aplicacions.
   4. Aquesta és la pàgina principal de GQRX (imatge inferior), on podem distingir diferents parts importants:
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
9. Per definir una nova freqüència, entreu en el `Receiver Options` del “Panell de control de recepció” fent servir el botó `(b)` de la imatge. 
10. Indiqueu el valor de la freqüència desitjada en el camp `Frequency`.
11. Per definir l’ample de banda, podeu aplicar el valor desitjat en el camp `Filter width` de la mateixa pestanya.
12. Per guardar la senyal rebuda, cliqueu al botó “Guardar la senyal rebuda” (`(e)` a la imatge). Indiqueu el nom del fitxer i premeu el botó `Rec` per començar a gravar. Torneu a clicar a `Rec` per deixar de gravar.

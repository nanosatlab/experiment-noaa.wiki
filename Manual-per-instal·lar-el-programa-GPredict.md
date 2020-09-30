# Instal·lació i configuració de Gpredict

Per poder preveure els satèl·lits necessitem un predictor. Hi han molts predictors, però nosaltres farem servir el Gpredict.

1. Per instal·lar el Gpredict, obre un terminal i executa la següent comanda:

```bash
sudo apt install gpredict –y
```

2. Obriu el Gpredict fent servir el menú d’aplicacions. La pàgina principal de Gpredict està presentada en la imatge:
   * `(a)` Trajectòria del satèl·lit
   * `(b)` Vista del cel des de la nostra localització
   * `(c)` Dades de la passada actual
   * `(d)` Futurs passes de satèl·lits

<p align="center">
  <img src="https://i.imgur.com/PqM9CYr.png">
</p>

3. Per afegir una localització, entreu en “Preferències” del menú `Edit`. 
4. Dins, seleccioneu `Ground Stations` i premeu el botó `Add new`.
5. Per afegir un satèl·lit, entreu en `File > New module`. Indiqueu el nom que ha de tenir el satèl·lit i la `Ground Station` que heu creat abans. 
6. En el camp `Satellites`, indiqueu l’identificador del satèl·lit que voleu preveure. En el nostre cas, són `NOAA 15`, `NOAA 18` i `NOAA 19`. Per seleccionar els satèl·lits, cliqueu la fletxa cap a la dreta per afegir-los en el camp `Selected Satellites`.

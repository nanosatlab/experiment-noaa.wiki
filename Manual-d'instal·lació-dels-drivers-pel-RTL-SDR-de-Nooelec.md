# Instal·lar els drivers per RTL-SDR de Nooelec
1. Obriu un terminal a través del menú d’aplicacions
2. Actualitzeu el software actual (si es requereix): 
```bash
sudo apt update && sudo apt upgrade –y
```
3. Connecteu el RTL-SDR Nooelec al port USB de l’ordinador

4. Detecteu si s’ha connectat escrivint (Una entrada ha de ser de la marca “Realtek”):
```bash
lsusb
```

<p align="center">
  <img src="https://i.imgur.com/wYLk2p2.png">
</p>
5. Detecteu si els drivers per defecte estan carregats (Si apareix l’opció “dvb_usb_rtl28xxu”, teniu els drivers per defecte carregats. Els hem de treure):

```bash
lsmod | grep dvb
```

<p align="center">
  <img src="https://i.imgur.com/ctQniNy.png">
</p>

6. Si estan carregats els drivers per defecte, els podem desactivar afegint una línia en el fitxer `/etc/modprobe.d/blacklist-dvb.conf` aixi:

```bash
sudo echo "blacklist dvb_usb_rtl28xxu" >> /etc/modprobe.d/blacklist.conf
```

7. Instal·lem el driver correcte de Nooelec:

```bash
sudo apt install rtl-sdr –y
```

8. Verifiquem que tot ha estat correctament instal·lat executant la comanda:

```bash
rtl_test
```

<p align="center">
  <img src="https://i.imgur.com/dAkwkS5.png">
</p>
Si el resultat es com en la imatge superior, llavors teniu tot preparat per fer funcionar el RTL-SDR de Nooelec!
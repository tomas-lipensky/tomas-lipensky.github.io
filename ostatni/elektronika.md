---
title: elektronika
---

## Weby

[robodoupe.cz](http://robodoupe.cz) ... Web o robotice a elektronice  

## Chytrá domácnost

[https://iot.tuya.com/](https://iot.tuya.com/) ... Tuya  
[https://www.reddit.com/r/smartlife/comments/gj5ixd/smart_life_web_interface/](https://www.reddit.com/r/smartlife/comments/gj5ixd/smart_life_web_interface/) ... Python skript pro Tuyapy  
<https://www.openhab.org/> ... Platforma na ovládání chytré domácnosti na lokálním zařízení - nutné/možné ladění  
<https://www.iobroker.com/> ... Jako OpenHab  
<https://homey.app/en-cz/>  ... platforma na ovládání chytré domácnosti v lokálním zařízení - více uživatelsky příjemné  
<https://www.home-assistant.io/> ... Jako Homey  

### Elektro součástky

[Barevné označení rezistoru (odporu)](http://nearbus.net/wiki/index.php?title=File:Resistor_color_codes.jpg)

#### Řídící jednotky/mikropočítače

Raspberry Pi  
Arduino  
AVR Atmel atmegaXXX  

#### Elektro zařízení

[vlhkostat](http://www.elektrobock.cz/cs/cidlo-vlhkosti/product.html?id=68) na elektrobock.cz  
[EShop snalshop](http://www.snailshop.cz/)  
ges  
[GM electronic](https://www.gme.cz)  

#### I2C

[I2C](http://cs.wikipedia.org/wiki/I%C2%B2C) na cz.wikipedia.org  
[I2C teplotní čidlo](http://www.amaterskaelektronika.cz/file/teplota-vlhkost-sht11-assembler) na amaterskaelektronika.cz  

#### 433

[Lekce jak na 433](http://arduino8.webnode.cz/news/lekce-20-arduino-a-vyuziti-433-92-mhz/)  
[nákup 433](http://arduino-shop.cz/arduino/1003-arduino-433mhz-vysilac-prijimac-1427821401.html)
[jiný nákup 433](http://robotstore.cz/obchod/arduino/433mhz-vysilac-a-prijimac-sada-arduino-modulu/)  

#### ATMega

[gotronik.pl](http://www.gotronik.pl/zestawyuruchomieniowe/mod_avr_atmega16v1.html)

## Raspberry Pi

[Popis extension slotu Raspberry Pi A i B +, GPIO specifikace](http://elinux.org/RPi_Low-level_peripherals)  
[Ovládání GPIO z shellu Linuxu](http://luketopia.net/2013/07/28/raspberry-pi-gpio-via-the-shell/)  
[piGPIO](https://www.npmjs.com/package/pigpio) - Knihovna pro nodeJs na ovládání GPIO  
[Raspbian a Node-Red](https://nodered.org/docs/hardware/raspberrypi) - návod na instalaci Node-Red na Raspbianu  
[GPIOd](https://www.npmjs.com/package/node-red-node-pi-gpiod) - ovládání GPIO sběrnice na Raspberry na [Node-RED](../dev/node-red.html). V případě "nrgpio python command not working" je problém nejspíše s právy k pinům, zkusit pod rootem.  
[Kodi](https://www.raspberrypi.org/documentation/usage/kodi/) ... multimediální centrum pro Raspberry Pi  
[Yatse](https://play.google.com/store/apps/details?id=org.leetzone.android.yatsewidgetfree&hl=en_US) ... Dálkový ovladač pro Kodi na Androidu  

### Příklady

[Zapojení diody na linuxsoft.cz](http://www.linuxsoft.cz/article.php?id_article=1953)  
[Jednoduché zapojení diody a čidla pohybu](http://www.raspi.cz/2012/06/prvni-experimenty-gpio-svitime-led-diodou-detekujeme-pohyb/)  
[Ovládání GPIO z shellu (Raspbian Wheezy)](https://sites.google.com/site/semilleroadt/raspberry-pi-tutorials/gpio)  
[Zapojení přepínače](https://www.linuxexpres.cz/hardware/raspberry-pi-vstup-vystup-gpio)
[Zapojení Relé](https://www.linuxexpres.cz/hardware/inteligentni-domacnost-s-raspberry-pi-3?highlightWords=Raspberry)  

### Příkazy Raspbian Wheezy

echo 11 > /sys/class/gpio/export  ... aktivuje GPIO port 11 (vytvoří soubor /sys/class/gpio/gpio11)  
echo out > /sys/class/gpio/gpio11/direction ... Aktivuje na GPIO portu 11 režim In/Out  
cat /sys/class/gpio/gpio11/value ... ukáže hodnotu GPIO portu  
echo 0 > /sys/class/gpio/gpio11/value ... vypne port 11  
echo 11 > /sys/class/gpio/unexport ... deaktivuje port 11

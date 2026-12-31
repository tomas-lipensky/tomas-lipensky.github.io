---
title: registry
---

Bit, vyjádření, popis

8, 0x0101 ... break disabled  
6, 0x0040 ... ignoruje data v NVRAM  
7, 0x0080 OEM bit  
10, 0x0400 ... IP broadcast se samými nulami  
5, 11, 12, 0x0800-0x1000 ... rychlost konzole  
13, 0x2000 Spustí systém z ROM, pokud image selže  
14, 0x4000 IP broadcast nemá čísla sítě  
15, 0x8000 Diagnostické zprávy, ignoruje NVRAM  

0-3:  
00 ... výzva rommon>, příkazy b (confreg 0x2142, reset)  
01 ... spustí IOS z ROM  
0x...2-F ... router použije bootovací příkazy z NVRAM  

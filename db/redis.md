---
title: Redis
---

Redis patří mezi nerelační (NoSQL) databáze, tedy databáze dvojic - (klíč, hodnota). Couch DB je databáze, která běží jako služba, tedy typu Server - Klient.
Výchozí port pro Couch DB je 6349. Redis komunikuje přes Redis klienta, nebo pomocí knihoven (např. pro Ruby). Redis má silnou stránku v RAM cachingu, tedy dosahuje velmi dobré rychlosti. Díky cachování zápisu je to rychlá DB i na zápis, hrozí však riziko ztráty dat havárií.

## Externí odkazy

[code.google.com/p/redis](http://code.google.com/p/redis) - domovské stránky  

## Start/stop/status

/usr/local/bin/redis-server /etc/redis.conf ... start/stop databáze  
redis-cli ... redis klient  

## Konfigurace

/etc/redis.conf:  
save 900 1 ... uloží po 900 sekundách na disk, pokud je 1 či více změn  

## redis-cli

SET name Tomas ... uloží do klíče name text Tomas  
GET name ... zobrazí hodnotu textu u klíče name  
GET Name ... case sensitive, pokud nenajde, vrání (nil)  
setnx Name Tomas ... pokud klíč neexistuje, vytvoří jej a přiřadí hodnotu, jinak žádná akce  

set counter 10 ... přiřadí číslo do klíče counter  
incr counter ... zvýší číslo o 1  
decr counter ... sníží číslo o 1  

lpush seznam Chleba ... přidá zleva do seznamu text Chleba  
rpush seznam Rohlík ... přidá zprava do seznamu text Rohlík  
lrange seznam 0 -1 ... vypíše seznam od 1. prvku do posledního  
lindex seznam 1 ... ukáže druhý prvek  
lpop seznam ... vrátí a smaže prvek zleva  
rpop seznam ... vrátí a smaže prvek zprava  

sadd množina prvekA ... přidá do klíče množina prvekA  
sadd množina prvekA ... nepřidá do klíče množina prvekA, protože tam už je  
smembers množina ... ukáže množinu všech prvků klíče množina  
scard množina ... (cardinality) počet prvků v množině  

## Analyza exportu Redis

choco install python ## Install python  
git clone https://github.com/sripathikrishnan/redis-rdb-tools ## Download rdb-tools  
cd redis-rdb-tools; python setup.py install ## install rdb-tools  
choco install vcbuildtools ## Install Microsoft Visual C++ 14.0/build tools (required by python-lzf)  
pip install python-lzf   ## Install python-lzf  
rdb --command json soubor.rdb > soubor.json ... převede rdb na json
